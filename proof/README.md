# Bằng chứng Dấu thời gian Mật mã / Cryptographic Prior-Art Proofs (`v3.1.1`)

`TelKey™` · `Copyright © 2026 HugoNguyenAn. All Rights Reserved.`

Thư mục này lưu giữ **bằng chứng tồn tại độc lập, miễn phí (0đ), không thể làm giả** theo chuẩn **RFC 3161** (DigiCert & FreeTSA) và **OpenTimestamps** (neo vào blockchain Bitcoin qua 2 calendar độc lập) cho bản phát hành **`v3.1.1`**, mà **không tiết lộ mã nguồn riêng**.

This directory stores **independent, zero-cost, tamper-evident cryptographic timestamp proofs** (RFC 3161 from DigiCert & FreeTSA + OpenTimestamps Bitcoin calendars) for **`v3.1.1`** without disclosing proprietary source code.

---

## Tệp cam kết / Commitment Digest

- **File:** [`v3.1.1-COMMITMENT.sha256`](v3.1.1-COMMITMENT.sha256)
- **SHA-256 của chính file cam kết (giá trị được đóng dấu thời gian):**
  ```text
  2683af4f585a3083ddff0e8994981edbb7dfe0f7d28710b5e52e30cf740ab7d3
  ```
- **Gồm 2 mã băm thành phần:**
  1. `4bbe4769a979f14cdf885d2a7032b4921b9ab6809dbed662944c5dd38fda1082` — `SHA256SUMS.txt` (khớp trực tiếp digest tài sản trên GitHub Release `v3.1.1`).
  2. `c9461b3a097eabc209023c00bf96266c47cf1d3c47aea0e12789ac63f05a3309` — bản nén mã nguồn tất định `TelKey-source-f73074c.tar` (lưu tại repo **Private** của tác giả; **0 byte mã nguồn** được gửi ra ngoài khi đóng dấu).

---

## Danh sách 4 bằng chứng độc lập (2026-12-29 UTC)

| Tệp | Chuẩn | Đơn vị cấp / Calendar | Thời điểm ghi nhận (UTC) | Trạng thái |
| :--- | :--- | :--- | :--- | :--- |
| [`v3.1.1-COMMITMENT.sha256.digicert.tsr`](v3.1.1-COMMITMENT.sha256.digicert.tsr) | RFC 3161 | DigiCert TSA (`timestamp.digicert.com`) | `2026-12-29 03:52:34Z` | `PKIStatus = 0` (Granted) |
| [`v3.1.1-COMMITMENT.sha256.freetsa.tsr`](v3.1.1-COMMITMENT.sha256.freetsa.tsr) | RFC 3161 | FreeTSA (`freetsa.org/tsr`) | `2026-12-29 03:52:33.667Z` | `PKIStatus = 0` (Granted) |
| [`v3.1.1-COMMITMENT.sha256.ots`](v3.1.1-COMMITMENT.sha256.ots) | OpenTimestamps v1 | `alice.btc.calendar.opentimestamps.org` | Submitted `2026-12-29` | Pending BTC block confirmation → upgradeable |
| [`v3.1.1-COMMITMENT.sha256.pool-b.ots`](v3.1.1-COMMITMENT.sha256.pool-b.ots) | OpenTimestamps v1 | `bob.btc.calendar.opentimestamps.org` | Submitted `2026-12-29` | Pending BTC block confirmation → upgradeable |

---

## Cách tự kiểm chứng / How to Verify Independently

### 1. Kiểm tra mã SHA-256 của tệp cam kết
```powershell
Get-FileHash .\v3.1.1-COMMITMENT.sha256 -Algorithm SHA256
# Expected: 2683AF4F585A3083DDFF0E8994981EDBB7DFE0F7D28710B5E52E30CF740AB7D3
```

### 2. Kiểm tra RFC 3161 (OpenSSL)
```bash
# DigiCert (fetch DigiCert Assured ID / Timestamping Root CA from DigiCert official site)
openssl ts -reply -in v3.1.1-COMMITMENT.sha256.digicert.tsr -text

# FreeTSA (fetch tsa.crt & cacert.pem from https://freetsa.org/index_en.php)
openssl ts -verify \
  -in v3.1.1-COMMITMENT.sha256.freetsa.tsr \
  -data v3.1.1-COMMITMENT.sha256 \
  -CAfile cacert.pem -untrusted tsa.crt
```

### 3. Nâng cấp & kiểm chứng OpenTimestamps (Bitcoin)
```bash
pip install opentimestamps-client
ots upgrade v3.1.1-COMMITMENT.sha256.ots
ots verify  v3.1.1-COMMITMENT.sha256.ots
```
*(Ghi chú: tệp `.ots` có thể xác minh và nâng cấp để nhúng Merkle proof của block Bitcoin sau vài giờ kể từ khi gửi lên calendar.)*

### 4. Đối chiếu mã nguồn gốc (chỉ dành cho tác giả / trọng tài tranh chấp)
Khi cần chứng minh quyền tác giả đối với commit `f73074ccbdf0f2fdb00198ceb471873cc136c3f2` trong kho Private:
```bash
git archive --format=tar f73074ccbdf0f2fdb00198ceb471873cc136c3f2 | sha256sum
# Phải khớp chính xác: c9461b3a097eabc209023c00bf96266c47cf1d3c47aea0e12789ac63f05a3309
```
