# Internal Network Recon — Phase 3: Agentic Verification với ARTEX

Nối tiếp **`internal-network-recon-runbook.md`** (Phase 1 — host discovery) và **`internal-network-recon-deep-verification.md`** (Phase 2 — manual deep verification).

Phase 1/2 là **tay làm**: bạn gõ `nmap`/`curl`/`ffprobe`, đọc banner, kết luận. Phase 3 này giao cùng một target cho một **agentic pentest platform (ARTEX)** tự lập kế hoạch và tự chạy, rồi rút ra: **nó làm được gì, không làm được gì, tốn bao nhiêu, và khi nào nên dùng**.

Tài liệu này là **tutorial + after-action review** của một lần chạy thật: **task #6 — Dahua 37777 (DVRIP/PSS) auth-bypass assessment trên `192.168.1.23`**, chạy ngày 2026-12-28.

> ⚠ Authorization & scope như Phase 1/2: chỉ mạng/thiết bị bạn sở hữu. Target ở đây là camera nhà, read-only (không đổi config, không phá dịch vụ). ARTEX chạy qua egress proxy có `approved_by_operator` cho scope.

---

## 0. Đây là gì & khi nào dùng

| | Manual (Phase 1/2) | Agentic (ARTEX, Phase 3) |
|---|---|---|
| Bạn làm | Gõ từng lệnh, đọc banner | Viết **goal** + scope, agent tự dispatch worker |
| Mạnh ở | Nhanh, rẻ, kiểm soát từng bước | Vét bề mặt rộng, song song nhiều mũi, không bỏ sót path |
| Yếu ở | Dễ bỏ sót variant, mỏi | **Không hội tụ**, token phình, chạy hàng giờ |
| Kết quả task #6 | (đã có từ Phase 2) | Trùng kết luận Phase 2 + **thêm asset intel mới** |

Dùng ARTEX khi muốn **coverage** (quét hết mọi CVE-path/endpoint variant của một thiết bị) chứ không phải khi muốn một câu trả lời nhanh — cái đó Phase 2 làm tốt hơn.

---

## Step A — Chuẩn bị target & goal cho ARTEX

Task #6 được tạo nối tiếp task #4/#5 (manual recon), với dữ liệu port đã biết từ Phase 1/2:

**Target `192.168.1.23` (camera/NVR Dahua hoặc OEM Dahua):**

| Port | Service | Trạng thái (từ Phase 2) |
|---|---|---|
| 80/tcp | HTTP — câm với plain GET | "Empty reply" (non-standard) |
| 554/tcp | RTSP | Digest auth, **không unauth stream** |
| 8086/tcp | web/mgmt phụ | — |
| 37777/tcp | Dahua proprietary (DVRIP/PSS) | chữ ký thiết bị Dahua |

**Goal (2 cái, final verifiable):**
1. `CVE-2021-33044 / CVE-2021-33045` — authentication bypass trên 37777 (login không cần password đúng).
2. `CVE-2017-7921` — backdoor/auth bypass, trích config + credential hash (trên 8086).

**Operation constraints:** read-only, không thay config, không DoS. Asset scope tham chiếu chính repo này.

> Bài học #1: **chất lượng goal quyết định chất lượng run.** Goal "final verifiable" (chứng minh dính/không dính một CVE cụ thể) cho agent điều kiện dừng rõ ràng. Goal mơ hồ kiểu "tìm lỗ hổng" sẽ khiến nó chạy vô tận.

---

## Step B — Chọn LLM profile (và tại sao DeepSeek)

ARTEX hỗ trợ nhiều **Model profile** (Format + Model + Key riêng). **Chỉ 1 profile active tại một thời điểm, áp cho TẤT CẢ agent** (global switch, không phải per-agent).

Task #6 chạy trên profile **DeepSeek Flash** thay vì Opus 4.8 (lý do cost — xem Step E). Cấu hình đã verify:

| Field | Giá trị |
|---|---|
| Format | **Anthropic** (dùng SDK Anthropic, không cần code riêng cho DeepSeek) |
| Model | `deepseek-flash` |
| Base URL | `https://api.deepseek.com/anthropic` |
| API Key | key DeepSeek riêng (không phải key Anthropic) |
| Context / output | 1M / 393,216 |

> Bài học #2: **Model KHÔNG chọn bằng API key.** Key chỉ xác thực + tính tiền. Model = chuỗi `model` mỗi request, do profile quyết định. DeepSeek dùng được vì có **Anthropic-compatible endpoint** (`/anthropic`): chỉ cần đổi Base URL + key, format Anthropic giữ nguyên. DeepSeek tự map `claude-opus-*` → `deepseek-v4-pro`, `claude-haiku/sonnet-*` → `deepseek-flash`; hoặc gọi thẳng tên `deepseek-flash` như trên.

> ⚠ Data egress: kết quả scan, banner, credential của target sẽ gửi sang server DeepSeek (TQ). **Chỉ dùng cho lab/thiết bị nhà.** Không bao giờ cho hệ thống công ty/khách hàng.

---

## Step C — Chạy & theo dõi

Kiến trúc một task ARTEX (quan sát từ #6):

- **Main Agent** — session chính, nhận goal.
- **Planner** — mỗi "planning round" tự: `list_assets` → phán goal đã prove chưa → dispatch **intent** mới → viết round summary. Task #6 chạy **11 round** trước khi pause.
- **Workers** — mỗi intent là 1 worker chạy độc lập (recon/exploit/verify), trả **fact** về cho planner. Nhiều worker chạy song song (orthogonal lines).
- **System audit** — log sự kiện hệ thống (vd turbo mode on/off, LLM failover).

**Theo dõi ở đâu:**
- Tab **Sessions** → mở Planner, đọc round summary mới nhất (đây là chỗ hiểu task đang nghĩ gì).
- Tab **Findings** → finding đã confirm (task #6: **0**).
- Tab **Overview** → goal progress (cả 2 goal "In progress").

> Bài học #3: **đọc Planner round summary, đừng canh realtime.** Mỗi round 2–4 phút; nhìn từng giây vô ích. Planner tự ghi "Goal judgment / What changed / Dispatched" — đọc cái đó là đủ nắm trạng thái.

---

## Step D — Kết quả task #6 (after-action)

Pause ở round 11. **0 confirmed findings**, cả 2 goal "not provable". **Đây không phải thất bại** — là honest negative, trùng kết luận manual Phase 2 và vét sâu hơn.

**Fact agent thu được (tất cả negative/observational):**

| Intent → fact | Kết quả | Nghĩa |
|---|---|---|
| CVE-2017-7921 `/current_config` family (8086) | fully **401** | Không leak unauth → goal #100 không prove |
| 14 pre-auth DVRIP method (37777) | challenge 51-byte 0xb0 **giống hệt nhau** | Không lộ deviceType/serial/firmware trước login |
| Port 80 reclassify | **Dahua RTSP/DVRIP responder** (0xa001), 401 Digest, realm `Login to 477CC10411876E24` | Port 80 KHÔNG phải HTTP thường — là DVRIP endpoint, **khác** 37777 |
| 8086 `/current_config/Account1` | 401 Digest | Cần auth |

**Phát hiện giá trị nhất:** agent **reclassify port 80**. Phase 2 (manual) chỉ thấy 80 = "empty reply HTTP"; ARTEX xác định nó là **một DVRIP responder thứ hai**, mở ra mũi test mới (#138: forged-login CVE-2021-33044/33045 vào port 80). Đây là asset intel manual recon đã bỏ sót.

**Còn chạy lúc pause:** #124 (37777 DVRIP bypass), #134 (8086 JSON-RPC bypass), #138 (port-80 DVRIP). 3 mũi orthogonal.

**Đọc tình huống:** thiết bị trả **auth-required ở MỌI đường** (401/challenge khắp nơi) → nhiều khả năng **không dính** CVE-2021-33044/33045 và CVE-2017-7921. Negative result hợp lệ, đúng tinh thần Phase 2: *"không tìm thấy đường vào black-box chứng minh posture, không phải thất bại."*

> Bài học #4: **DeepSeek honest-negative.** Planner tự ghi *"nothing vulnerable was demonstrated, so no report_finding"* — **từ chối ghi finding khi chưa có bằng chứng**, không bịa. Đây đúng là hành vi cần ở pentest agent, và là tín hiệu DeepSeek đủ chất lượng cho vai trò này.

---

## Step E — Cost: tại sao đổi sang DeepSeek

Token **đo thật** từ ARTEX UI tại thời điểm pause:

| Chỉ số | Giá trị (task #6, tới round 11) |
|---|---|
| Input tổng | 8.7M (trong đó cache 7.7M) |
| Output tổng | 392.3k |
| Thời gian | ~27 phút planner active |

Chi phí **ước tính theo giá niêm yết** (chưa đối chiếu hóa đơn thật), off-peak:

| Model | Input (miss/hit) | Output | Tổng cho volume trên |
|---|---|---|---|
| **deepseek-flash** | $0.15 / $0.003 per 1M | $0.60 per 1M | **~$0.41** |
| Opus 4.8 | $5 / $0.50 per 1M | $25 per 1M | **~$18.6** |

→ Cùng workload, DeepSeek rẻ hơn **~45 lần**. Giá DeepSeek off-peak; **giờ cao điểm (HN: 8–11h, 13–17h ngày thường) gấp đôi**.

> Bài học #5: **token volume phình, nhưng cost thấp nhờ model rẻ.** Input nhảy 4.3M → 8.7M (gấp đôi) trong ~15 phút vì mỗi round đẻ thêm worker orthogonal. Trên Opus đây là cú cháy ví; trên DeepSeek vẫn dưới $1. **Nhưng rẻ không sửa được việc không hội tụ** (xem #6).

> Bài học phụ: đừng chẩn cost bằng tổng ở Console. Lần đầu tôi tưởng ARTEX tốn $40/1M — thực ra con số đó lẫn volume của app khác (city-crew/Haiku). **Lọc Console theo đúng API key** trước khi kết luận.

---

## Step F — Giới hạn & cạm bẫy

> Bài học #6 (quan trọng nhất): **agent không hội tụ.** Mỗi round nó tìm thêm surface mới (vd port 80 → DVRIP) và chạy 3–4 worker song song → token gấp đôi mỗi ~15 phút, chạy được hàng giờ mà vẫn 0 finding. **Phải đặt điều kiện dừng:**
> - Set **round limit** trong Operation constraints, hoặc
> - Theo dõi tới khi các mũi bypass chính (ở #6 là #124/#134/#138) về hết âm → **pause thủ công**, chốt "not vulnerable".

> Bài học #7: **Agent isolation.** ARTEX hiện banner đỏ *"agent shells, tools and file tools run with the server's identity and may read its keys, config and database credentials."* Với pentest platform có shell + tool execution, một payload/trang từ target có thể prompt-inject agent đọc `.env` → exfil LLM key + DB creds. **Fix isolation (container/VM riêng, không mount `.env`, giới hạn egress) trước khi chạy target thật.**

> Bài học #8: **guardrail khác nhau theo model.** Claude Opus/Sonnet có lớp cyber-safeguard chặn dual-use (có thể chặn bước exploit hợp lệ → cần xin Cyber Verification Program). DeepSeek guardrail mỏng hơn, dễ bị hijack hơn (NIST/CAISI: agent DeepSeek dễ làm theo lệnh độc hại hơn ~12× so với frontier US model). Ít guardrail ≠ được phép — **scope & ủy quyền vẫn do bạn chịu.**

---

## Candidate findings checklist (agentic run)

| # | Kiểm | Finding nếu YES | "Tốt" nếu NO (task #6) |
|---|---|---|---|
| 1 | CVE-2021-33044/33045 auth bypass (37777) | Login không cần pass | 14 DVRIP method đều trả challenge, chưa bypass ✅ (đang verify) |
| 2 | CVE-2017-7921 config/cred leak (8086) | Trích config + hash | `/current_config` family 401 ✅ |
| 3 | Unauth DVRIP info (pre-login) | Lộ serial/firmware | Không lộ gì trước login ✅ |
| 4 | Port 80 DVRIP forged-login | Bypass qua endpoint phụ | đang verify (#138) |

> Như Phase 2: **negative result là finding hợp lệ** và đáng ghi report. Giá trị của task #6 nằm ở (a) xác nhận posture tốt bằng nhiều mũi độc lập, (b) reclassify port 80 = DVRIP mà manual bỏ sót.

---

## Appendix — quy trình chạy một target qua ARTEX

```
1. Tạo task: target IP + mô tả port (lấy từ Phase 1/2) + 2–3 goal "final verifiable" + scope read-only.
2. AI & Tools → LLM: tạo/chọn profile.
   - Rẻ: DeepSeek Flash  (Format=Anthropic, Base URL=https://api.deepseek.com/anthropic, model=deepseek-flash)
   - Mạnh: Opus/Sonnet   (cho bước reasoning khó; đắt hơn ~45×)
   - Set as active  (áp cho mọi agent).
   - Test connection → phải "Healthy".
3. Run task. Theo dõi:
   - Sessions → Planner → đọc round summary mới nhất.
   - Findings / Overview → goal progress.
4. Đặt điều kiện dừng: round limit (Operation constraints) HOẶC pause thủ công khi các mũi bypass chính về âm.
5. Chốt: Findings rỗng + mọi path 401/auth-required = "not vulnerable to <CVE>, posture OK" → ghi vào report (negative là finding).
```

> ⚠ Trước khi chạy target thật: (1) fix agent isolation, (2) chỉ dùng DeepSeek cho lab, (3) lọc cost theo đúng API key.
