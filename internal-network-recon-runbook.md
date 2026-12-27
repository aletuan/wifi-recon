# Internal Network Recon Runbook (reusable)

Playbook recon mạng **nội bộ do chính bạn sở hữu/quản lý** — công ty, quán cafe/nhà hàng của bạn. Parameterized để chạy trên bất kỳ mạng nào trong số đó; phần cuối giữ 1 ví dụ thật (`192.168.1.0/24`).

---

## ⚠ Authorization & scope — ĐỌC TRƯỚC

- Chỉ dùng trên mạng **bạn sở hữu / toàn quyền quản lý**. Active scanning (ping sweep, nmap) trên mạng bên thứ ba là **bất hợp pháp** (VN: Luật An ninh mạng / An toàn TTM; US: CFAA; UK: CMA) — "chỉ scan chưa exploit" không miễn trừ.
- Mỗi lần chạy, điền **Scope log** (bảng cuối file): tên mạng, chủ sở hữu/ủy quyền, ngày, subnet, host thực thi.
- Nếu là mạng cho khách (cafe/nhà hàng): bạn sở hữu hạ tầng ⇒ OK. Nhưng **không** scan thiết bị cá nhân của khách đang kết nối nếu không cần — giới hạn vào thiết bị hạ tầng của bạn (AP, router, camera, POS, NAS).

---

## 0. Môi trường thực thi

- Chạy từ **host NẰM TRONG mạng cần đánh giá** (đã kết nối WiFi/LAN đó), có `nmap`.
- **macOS**: chạy qua Terminal / Desktop Commander. KHÔNG dùng Linux-VM shell (interface khác, không thấy `en0` thật).
- Cài tool: `brew install nmap` (macOS) · `sudo apt install -y nmap arp-scan` (Linux).

---

## Parameterize — đặt biến đầu mỗi phiên

Tự động lấy interface / gateway / subnet (không hard-code):

```bash
# ===== macOS =====
IFACE=$(route -n get default 2>/dev/null | awk '/interface:/{print $2}')
GW=$(route -n get default 2>/dev/null | awk '/gateway:/{print $2}')
MYIP=$(ipconfig getifaddr "$IFACE")
SUBNET=$(echo "$MYIP" | awk -F. '{print $1"."$2"."$3".0/24"}')
echo "IFACE=$IFACE  GW=$GW  MYIP=$MYIP  SUBNET=$SUBNET"

# ===== Linux (thay tương ứng) =====
# IFACE=$(ip route get 1.1.1.1 | awk '{print $5; exit}')
# GW=$(ip route get 1.1.1.1 | awk '{print $3; exit}')
# MYIP=$(ip route get 1.1.1.1 | awk '{print $7; exit}')
# SUBNET=$(echo "$MYIP" | awk -F. '{print $1"."$2"."$3".0/24"}')
```

> Giả định LAN là `/24`. Nếu netmask khác (xem bước 1), sửa `$SUBNET` cho đúng (vd `/23`, `/16`).

---

## Step 1 — Network config (xác định mạng thật)

**Lý do:** Biết chính xác subnet/gateway/interface trước khi scan; xác nhận bạn đang ở đúng mạng định đánh giá.

```bash
# macOS
ifconfig | awk '/^[a-z0-9]+:/{i=$1} /inet /{print i, $2, "nm", $4}'
route -n get default | grep -E 'interface|gateway'
networksetup -getinfo Wi-Fi 2>/dev/null | head -8
# Linux: ip -o -4 addr show ; ip route
```
**Bắt:** IP của bạn, netmask (⇒ CIDR), gateway. Ghi vào Scope log.

---

## Step 2 — Host discovery (liệt kê host sống)

**Lý do:** Parallel ping sweep để populate ARP (không cần sudo), rồi đọc ARP lấy IP+MAC. ARP bắt cả host không reply ICMP.

```bash
# Ping sweep /24  (macOS: ping -W tính bằng ms; Linux: -W tính bằng giây → dùng -W1)
BASE=$(echo "$MYIP" | awk -F. '{print $1"."$2"."$3}')
for i in $(seq 1 254); do (ping -c1 -W1000 "$BASE.$i" >/dev/null 2>&1 && echo "$BASE.$i up") & done; wait

# IP + MAC từ ARP
arp -an | grep "$BASE" | grep -v incomplete | awk '{print $2, $4}' | tr -d '()' | sort -t. -k4 -n

# (tùy chọn, chính xác hơn, cần sudo) ARP scan L2:
# sudo nmap -sn -PR "$SUBNET"      # hoặc: sudo arp-scan --interface="$IFACE" --localnet
```
**Đọc:** MAC byte đầu kết thúc **2/6/A/E** = locally-administered (private/randomized MAC — điện thoại khách). 2 IP cùng 1 MAC = đổi IP (DHCP lease cũ) hoặc ARP anomaly → soi.

---

## Step 3 — Gateway/router deep scan (priority)

**Lý do:** Router/gateway kiểm soát toàn mạng ⇒ target ưu tiên số 1.

```bash
nmap -sV -T4 --top-ports 200 "$GW"
```
**Red flag:** `21 ftp`, `23 telnet` (cleartext mgmt), `1723 pptp` (VPN yếu), admin web lộ (80/443/8080), service lạ (vd `515 LPD`).

---

## Step 4 — Fast port discovery toàn /24 (phase 1)

**Lý do:** `-sV` từng host quá chậm. Phase 1: chỉ tìm open port (nhanh) → phase 2 mới `-sV` host đáng chú ý.

```bash
nmap -F --open -T4 --exclude "$MYIP,$GW" "$SUBNET" | grep -E 'Nmap scan report|open'
```
**Nhận cụm nhanh:** `80+554` ⇒ IP camera/NVR · `53` ⇒ thiết bị chạy DNS/forwarder · `22` ⇒ có SSH (priority) · `445/139` ⇒ SMB (Windows/NAS) · `3389` ⇒ RDP · `9100` ⇒ máy in · `8006/5000/...` ⇒ NAS/hypervisor.

---

## Step 5 — Service/version ID (phase 2, nhắm mục tiêu)

**Lý do:** Định danh make/model các host đáng chú ý (không-camera + 1 camera mẫu).

```bash
# Thay danh sách host + port theo kết quả phase 1. Dùng shorthand octet, KHÔNG dùng list full-IP phân cách bằng phẩy (lỗi parse).
nmap -sV --version-light -T4 -p 22,53,80,443,554 "$BASE".10,18,19,39,23
```
**Đọc banner:** `Server:` header (vd `ZTE web server`), `OpenWrt uHTTPd`, `Dropbear`, logo/title trong HTML ⇒ suy ra vendor/thiết bị + đời firmware.

---

## Candidate findings — checklist generic (mạng nội bộ)

| Loại | Dấu hiệu | Hành động |
|---|---|---|
| Cleartext mgmt | Telnet(23), FTP(21), HTTP admin | Tắt / ép HTTPS+SSH |
| VPN yếu | PPTP(1723) | Chuyển WireGuard/IPsec |
| Firmware cũ | Banner năm cũ, model EOL | Tra CVE, update |
| Default creds | Camera/AP/POS web login | Đổi mật khẩu mạnh |
| RTSP hở | 554 không auth | Bật auth, tách VLAN camera |
| Exposed services | SMB/RDP/DB mở rộng LAN | Giới hạn, segment |

> Mọi mục chỉ là **giả thuyết từ fingerprint** cho tới khi **verify trên thiết bị**. Bước verify (test credential, exploit) là active attack — chỉ làm trên mạng của bạn, có chủ đích.

---

## Scope log — điền mỗi lần chạy

| Network | Chủ sở hữu / ủy quyền | Ngày | Subnet | Host thực thi | Ghi chú |
|---|---|---|---|---|---|
| Nhà | Tôi (owner) | 2026-12-27 | 192.168.1.0/24 | MacBook (en0) | ví dụ dưới |
| Công ty | | | | | |
| Cafe/Nhà hàng | | | | | |

---

## Ví dụ kết quả thật — `192.168.1.0/24` (2026-12-27, mạng nhà)

Giữ nguyên làm mẫu "một phiên recon trông như thế nào".

**Mạng:** `en0` = 192.168.1.85 /24, gateway 192.168.1.1. ~27 host sống. nmap 7.993 trên macOS.

**Device inventory:**

| IP | Thiết bị (từ fingerprint) | Port mở | Rủi ro |
|---|---|---|---|
| .1 | DrayTek Vigor router (gateway) | 21,22,23,80,443,515,1723,8080 | Telnet/FTP cleartext, PPTP yếu |
| .10 | ZTE modem/ONT (`web server ...2015`) | 53,80,443 | firmware cũ, admin web lộ |
| .18 | ZTE modem/ONT | 53,80,443 | như trên |
| .19 | FPT OpenWrt AP (uHTTPd, `logo-fpt`) | 53,80,443 | WAP |
| .39 | FPT OpenWrt AP + Dropbear SSH | 22,53,80,443 | SSH lộ — priority |
| .13 .23 .25 .26 .27 .28 .29 .31 .34 .44 .55 .61 .108 | IP camera (RTSP) | 80,554 | default creds / unauth RTSP |
| .85 | macOS (operator) | — | self |

**Candidate findings (chưa verify):** DrayTek Telnet/FTP/PPTP · .39 Dropbear SSH lộ · ZTE firmware 2015 · ~13 camera RTSP. 

**Quan sát:** nhiều MAC randomized (điện thoại); `.44`/`.108` trùng MAC `1c:4d:89:27:eb:ee`.

---

## Appendix — command đã dùng trong ví dụ (raw, không param)

```bash
# 1. Network config
ifconfig | awk '/^[a-z0-9]+:/{i=$1} /inet /{print i, $2, "nm", $4}'
route -n get default; networksetup -getinfo Wi-Fi; arp -an | grep -v incomplete

# 2. Host discovery
for i in $(seq 1 254); do (ping -c1 -W1000 192.168.1.$i >/dev/null 2>&1 && echo "192.168.1.$i up") & done; wait
arp -an | grep '192.168.1' | grep -v incomplete | awk '{print $2, $4}' | tr -d '()' | sort -t. -k4 -n

# 3. Router deep scan
nmap -sV -T4 --top-ports 200 -Pn 192.168.1.1

# 4. Fast /24 discovery
nmap -F --open -T4 --exclude 192.168.1.1,192.168.1.85 192.168.1.0/24

# 5. Service/version ID
nmap -sV --version-light -T4 -p 22,53,80,443,554 192.168.1.10,18,19,39,23
```
