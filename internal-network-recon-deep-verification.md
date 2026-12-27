# Internal Network Recon — Phase 2: Deep Service Verification

Bổ sung cho **`internal-network-recon-runbook.md`**. Phase 1 (host discovery + fast port scan) cho biết *host nào sống, port nào mở*. Phase 2 này đi sâu: **định danh chính xác thiết bị + xác minh từng service** (fingerprint → auth/creds → unauth access), và **phân biệt lỗi target vs lỗi mạng/proxy**.

> ⚠ Authorization & scope như Phase 1: chỉ mạng bạn sở hữu. Active testing (default-cred, auth probe) chỉ trên thiết bị của bạn, low-and-slow, không brute-force nặng (IoT dễ lock/crash).

Đặt biến đầu phiên: `T=192.168.1.23` (target đang kiểm).

---

## Step A — Service/version fingerprint

**Lý do:** biết chính xác vendor/model/firmware → quyết định CVE, default-cred, path đúng cho bước sau. Fingerprint sai → mọi bước sau bắn mò.

```bash
# Service/version qua TCP connect (an toàn, không raw)
nmap -sV --version-light -T4 -p <ports> "$T"

# HTTP: headers + Server banner + login title/realm
curl -sik -m10 "http://$T/" | head -40
curl -sik -m10 "http://$T/favicon.ico" -o /tmp/fav.ico   # hash favicon → map vendor (Shodan-style)

# SSL cert (CN có thể lộ model/serial)
echo | openssl s_client -connect "$T:443" 2>/dev/null | openssl x509 -noout -subject -issuer -dates

# SNMP public (info leak + model nếu community mặc định)
snmpget -v2c -c public -t2 -r1 "$T" 1.3.6.1.2.1.1.1.0
```

**Đọc:** `Server:` header, `WWW-Authenticate` realm, title/JS path, cert CN, sysDescr → suy ra hãng + đời firmware. `?` trong nmap `-sV` = có service nhưng không fingerprint nổi (thường gặp với IoT/proprietary).

---

## Step B — Router / gateway deep (priority #1)

**Lý do:** router kiểm soát toàn mạng. Soi mgmt service + default-cred.

```bash
# Deep port scan (router hay có nhiều service)
nmap -sV -T4 --top-ports 200 "$GW"

# Banner cleartext service
printf '' | nc -w4 "$GW" 21        # FTP banner
(sleep 2) | nc -w6 "$GW" 23        # Telnet (Account: prompt?)

# FTP misconfig + default-cred (ít lockout hơn web) — bắt đúng exit code của curl
curl -sv -m8 --user "anonymous:a@a.com" "ftp://$GW/" >/tmp/fa 2>&1; echo "anon exit=$?"
curl -sv -m8 --user "admin:admin"       "ftp://$GW/" >/tmp/fb 2>&1; echo "admin exit=$?"
grep -aE '< (220|331|230|530)' /tmp/fa /tmp/fb      # 230=login ok, 530=fail

# Known DrayTek/vendor RCE endpoint presence (benign HEAD, KHÔNG payload)
curl -sk -m6 -o /dev/null -w '%{http_code}\n' "http://$GW:8080/cgi-bin/mainfunction.cgi"
```

**Red flag:** Telnet(23)/FTP(21) cleartext, PPTP(1723), LPD(515). **Negative result cũng là finding:** `admin/admin` bị từ chối, anon FTP denied, SNMP public câm, RCE endpoint 404 → router tương đối cứng.

> ⚠ `curl ... | something; echo $?` bắt exit của lệnh cuối pipe, KHÔNG phải curl. Dùng `curl ... >file 2>&1; echo $?` để lấy đúng exit code curl (67=login denied, 124=timeout).

---

## Step C — IP camera / RTSP deep (black-box)

**Lý do:** camera là bề mặt lớn nhất trong mạng IoT. Thường HTTP(80) không chuẩn → **bề mặt thật là RTSP(554)**.

```bash
# 1) RTSP OPTIONS — banner vendor + methods (không auth)
printf 'OPTIONS rtsp://%s:554/ RTSP/1.0\r\nCSeq: 1\r\n\r\n' "$T" | nc -w6 "$T" 554 | head -20

# 2) Unauth stream test — DESCRIBE các path phổ biến
for p in "/" "/live" "/live.sdp" "/h264" "/stream1" "/ch0" \
         "/cam/realmonitor?channel=1&subtype=0" "/Streaming/Channels/101" "/11" "/0"; do
  echo "--- $p ---"
  printf 'DESCRIBE rtsp://%s:554%s RTSP/1.0\r\nCSeq: 2\r\nAccept: application/sdp\r\n\r\n' "$T" "$p" \
    | nc -w5 "$T" 554 | head -5
done

# 3) Default-cred qua RTSP Digest (ffprobe tự xử digest), low-and-slow
for cred in "admin:admin" "admin:" "admin:12345" "admin:123456" "root:root" "admin:888888"; do
  u="${cred%%:*}"; p="${cred#*:}"; echo "=== $cred ==="
  ffprobe -v error -rtsp_transport tcp -timeout 4000000 -i "rtsp://$u:$p@$T:554/" 2>&1 | head -3
  sleep 2
done

# 4) HTTP(80) chẩn đoán (camera hay câm với plain GET)
curl -sv -m20 "http://$T/" 2>&1 | head -20          # "Empty reply" = HTTP non-standard

# 5) (tùy chọn) ONVIF probe — HTTP câm với GET nhưng có thể trả lời SOAP POST
curl -s -m10 -X POST "http://$T/onvif/device_service" \
  -H 'Content-Type: application/soap+xml' \
  --data '<s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope"><s:Body><GetDeviceInformation xmlns="http://www.onvif.org/ver10/device/wsdl"/></s:Body></s:Envelope>' | head -30
```

**Đọc kết quả:**
- `RTSP/1.0 200` không cần auth → ⚠ **unauth stream (nghiêm trọng)**.
- `RTSP/1.0 401 ... WWW-Authenticate: Digest realm="..."` → cần auth (**posture tốt**). Realm thường lộ UID/model thiết bị.
- Default-cred → `401 authorization failed` = password không mặc định (tốt); nếu khác 401 = cred ăn (⚠ finding).
- HTTP "Empty reply from server" = service không chuẩn, bỏ hướng HTTP-admin.

---

## Step D — Phân biệt lỗi TARGET vs lỗi MẠNG/PROXY (kỹ thuật then chốt)

Khi một probe fail, phải biết lỗi do thiết bị hay do đường mạng (vd chạy qua proxy/sandbox như ARTEX). **Chạy song song direct (host trong LAN) và qua proxy:**

| Hiện tượng | Direct (Mac/en0) | Qua proxy | Kết luận |
|---|---|---|---|
| TCP connect | OK | OK (nmap "open") | mạng thông |
| HTTP | **Empty reply ~16s** | 502 Bad Gateway ~16s | **lỗi TARGET** (HTTP câm) — proxy chỉ relay |
| TCP connect fail | errno 101 / timeout | proxy 403 / no route | **lỗi MẠNG** (no route / out-of-scope) |

> Nguyên tắc: nếu **direct cũng fail giống hệt** → lỗi ở thiết bị, không phải hạ tầng. Đây là cách mình xác định camera `.23` trả 502 là do chính nó (empty-reply khi curl thẳng), không phải ARTEX proxy.

**Trong ARTEX cụ thể:** worker scan qua task egress proxy; tool đúng là **`nmap`** (shim, đọc `ALL_PROXY`), KHÔNG phải `artex-nmap`; curl tự dùng `HTTP_PROXY`. SOCKS reply code: `0x00`=open, `0x05`=closed, `0x02`=out-of-scope/denylisted, timeout=no route. Scope phải được **operator approve** (`approved_by_operator=true`, vd link company asset scope) thì proxy mới mở CONNECT.

---

## Candidate findings checklist (gồm negative results)

| # | Kiểm | Finding nếu YES | "Tốt" nếu NO |
|---|---|---|---|
| 1 | Telnet/FTP cleartext mở | MITM sniff creds | — |
| 2 | PPTP(1723) bật | VPN yếu (MS-CHAPv2) | — |
| 3 | Default-cred (web/FTP/RTSP) ăn | Full compromise | password non-default ✅ |
| 4 | Unauth RTSP stream | Xem lén video | RTSP ép auth ✅ |
| 5 | SNMP public mở | Info leak | câm ✅ |
| 6 | Known-CVE theo firmware | Exploit | firmware patched ✅ |

> **Negative result là finding hợp lệ** và đáng ghi vào report: "với scope cho phép, không tìm thấy đường vào black-box" chứng minh posture, không phải thất bại.

---

## Ví dụ thật (2026-12-27, mạng nhà `192.168.1.0/24`)

**Router `.1` (DrayTek Vigor):** Telnet/FTP cleartext + PPTP mở (hardening). Nhưng `admin/admin` FTP **bị từ chối**, anon FTP denied, SNMP public câm, `mainfunction.cgi` 404 → không có quick-win black-box.

**Camera `.23`:** RTSP 554 **ép Digest auth** (realm `"Login to 477CC10411876E24"`), **không có unauth stream**; **6 default-cred đều 401**; HTTP 80 empty-reply (non-standard). → **Không có lỗ hổng black-box dễ** — posture tốt. Direct curl cũng empty-reply → xác nhận lỗi do camera, không phải hạ tầng.

---

## Appendix — thứ tự lệnh đã dùng (raw)

```bash
T=192.168.1.23; GW=192.168.1.1
# A. fingerprint
nmap -sV --version-light -T4 -p80,554 "$T"
curl -sik -m10 "http://$T/" | head -40
# B. router
nmap -sV -T4 --top-ports 200 "$GW"
curl -sv -m8 --user "admin:admin" "ftp://$GW/" >/tmp/fb 2>&1; grep -aE '< (230|530)' /tmp/fb
# C. camera RTSP
printf 'OPTIONS rtsp://%s:554/ RTSP/1.0\r\nCSeq: 1\r\n\r\n' "$T" | nc -w6 "$T" 554
for cred in admin:admin admin: admin:12345 root:root; do u=${cred%%:*}; p=${cred#*:}; \
  ffprobe -v error -rtsp_transport tcp -timeout 4000000 -i "rtsp://$u:$p@$T:554/" 2>&1 | head -2; sleep 2; done
# D. diagnostic (direct vs proxy)
curl -sv -m20 "http://$T/" 2>&1 | head -20
```
