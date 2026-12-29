# Quy trình Xử lý Trang & Bản Giả Mạo TelKey™ / Anti-Fake & Takedown Protocol

> [!WARNING]
> **CHỈ CÓ DUY NHẤT MỘT NGUỒN TẢI CHÍNH THỨC:** **[`https://github.com/HugoNguyenAn/TelKey/releases`](https://github.com/HugoNguyenAn/TelKey/releases)**
>
> **TelKey™ KHÔNG có bất kỳ website tải riêng nào** (không `.com`, `.vn`, `.net`, `.io`, landing page hay trang tải hộ). Mọi website, blog, video hoặc kho lưu trữ khác cung cấp bộ cài TelKey™ đều là **trái phép / nghi giả mạo** và có thể chứa mã độc, adware hoặc thu phí lừa đảo.

---

## Tiếng Việt

### 1. Cách xác minh bản TelKey™ chính chủ trong 15 giây
1. Kiểm tra thanh địa chỉ trình duyệt phải đúng chính xác: **`https://github.com/HugoNguyenAn/TelKey/...`** (kiểm tra kỹ từng chữ `HugoNguyenAn` và `TelKey` — tránh domain/username gần giống).
2. Đối chiếu mã **`SHA-256`** của file tải về với tệp **`SHA256SUMS.txt`** ngay trên trang Release:
   ```powershell
   Get-FileHash .\TelKeySetup-v3.1.3.exe -Algorithm SHA256
   ```
3. Trong ứng dụng **TelKey → Thông tin & Quyền riêng tư**, xác nhận:
   - Mục **Live OS Socket Audit** báo **`0` kết nối mạng hoạt động**.
   - Mã `SHA-256` khớp với bản gốc trên GitHub Releases.

---

### 2. Báo cáo nhanh khi phát hiện trang / bản giả mạo
- **Cách nhanh nhất (trong app):** Mở **TelKey → Thông tin & Quyền riêng tư → Báo cáo trang / bản giả mạo nhanh** → dán URL nghi ngờ → bấm **Báo ngay lên GitHub** (không gửi dữ liệu ngầm).
- **Trực tiếp trên GitHub:** Mở mẫu **[Báo cáo trang / bản giả mạo](https://github.com/HugoNguyenAn/TelKey/issues/new?template=fake-site-report.yml)** (gắn nhãn `security`, `fake-site`).
- **Báo cáo riêng tư** (nếu liên quan mã độc nguy hiểm hoặc có dữ liệu nhạy cảm): tab **Security → Advisories → Report a vulnerability** trên repo này, hoặc qua **[Google Form chính thức](https://docs.google.com/forms/d/e/1FAIpQLSfDXeFNISxD6xQRvgOCSa7WI3XZI6mOh6XFr5U9irfyv3cuYg/viewform)**.

> **Lưu ý an toàn:** Không tải hay chạy thử file nghi giả mạo trên máy tính chính. Khi chia sẻ URL độc hại trong bài viết công khai, hãy viết dạng `hxxps://...` hoặc bọc trong backtick để tránh người khác bấm nhầm.

---

### 3. Kênh báo cáo chặn & gỡ bỏ chính thức (Takedown & Blocklist Channels)

| Kênh | Mục đích | Đường dẫn chính thức |
| :--- | :--- | :--- |
| **Google Safe Browsing (Phishing)** | Gắn cảnh báo đỏ trên Chrome, Firefox, Safari, Android | https://safebrowsing.google.com/safebrowsing/report_phish/ |
| **Google Safe Browsing (Malware)** | Chặn URL phát tán file cài giả / mã độc | https://safebrowsing.google.com/safebrowsing/report_badware/ |
| **Microsoft Defender SmartScreen** | Gắn cảnh báo đỏ trên Microsoft Edge & Windows Defender | https://www.microsoft.com/en-us/wdsi/support/report-unsafe-site-guest |
| **Cloudflare Abuse** | Gỡ/chặn site đứng sau CDN Cloudflare (Phishing / Malware / DMCA) | https://www.cloudflare.com/abuse/ |
| **GitHub Abuse & Impersonation** | Gỡ repo/tài khoản GitHub hoặc GitHub Pages mạo danh | https://github.com/contact/report-abuse |
| **Tín Nhiệm Mạng (NCSC / VN)** | Cảnh báo website lừa đảo tại Việt Nam | https://tinnhiemmang.vn/website-lua-dao |
| **Chống Lừa Đảo (VN)** | Đưa domain lừa đảo vào bộ lọc cộng đồng & trình duyệt | https://chongluadao.vn/ |

*Ngoài ra:* tra cứu DNS/WHOIS/ASN của domain giả (vd `whois`, `lookup.icann.org`) để gửi email **abuse@<nhà-đăng-ký-tên-miền>** và **abuse@<nhà-cung-cấp-hosting>**.

---

### 4. Quy trình xử lý sự cố 5 bước dành cho chủ sở hữu (`HugoNguyenAn`)

| Bước | Thời gian mục tiêu | Hành động cụ thể |
| :--- | :--- | :--- |
| **1. Tiếp nhận & Ghi nhận bằng chứng** | **T+0 – T+2 giờ** | Kiểm tra URL **trong môi trường cô lập** (không chạy `.exe` trên máy thật). Chụp màn hình, lưu domain/IP/WHOIS/registrar/hosting. Nếu có hash file lạ, tra trên VirusTotal và so với `SHA256SUMS.txt`. |
| **2. Báo cáo lên các bộ lọc trình duyệt** | **T+2 giờ** | Gửi ngay URL vào **Google Safe Browsing** (Phish & Badware), **Microsoft SmartScreen**, **Tín Nhiệm Mạng** và **Chống Lừa Đảo** để chặn tiếp cận người dùng nhanh nhất. |
| **3. Gửi yêu cầu gỡ bỏ (Takedown / DMCA)** | **T+24 giờ** | Gửi **Abuse Report** (kèm mẫu ở mục 6) tới: Cloudflare (nếu có), Hosting provider, Domain Registrar, GitHub Support (nếu trên GitHub) và nền tảng MXH/video (Facebook, TikTok, YouTube) kèm bằng chứng nguồn gốc (`LICENSE.txt`, [`proof/`](../proof/), release timestamp). |
| **4. Cảnh báo công khai người dùng** | **T+24 giờ** | Ghim (pin) Issue cảnh báo trên repo `HugoNguyenAn/TelKey`, bổ sung domain đã xác nhận giả mạo vào **Danh sách cảnh báo** ở mục 7 bên dưới, và nhắc lại chỉ tải tại GitHub Releases. |
| **5. Theo dõi & Đóng hồ sơ** | **T+3 – T+14 ngày** | Kiểm tra định kỳ trạng thái site (đã sập/gỡ hoặc đã bị trình duyệt gắn cảnh báo đỏ). Lưu bằng chứng phản hồi rồi mới đóng Issue `fake-site`. |

---

### 5. Nếu bạn lỡ tải hoặc chạy phải bản giả mạo
1. **Ngắt kết nối Internet** ngay (tắt Wi-Fi / rút cáp mạng) nếu nghi máy đã chạy file lạ.
2. Gỡ/xóa file đã tải (không mở lại), sau đó chạy **Microsoft Defender Offline Scan** (hoặc phần mềm diệt virus uy tín).
3. Nếu đã lỡ nhập mật khẩu hoặc đăng nhập tài khoản trên máy nghi nhiễm: **dùng một thiết bị sạch khác** để đổi mật khẩu (email, ngân hàng, GitHub, Facebook...), đăng xuất mọi phiên cũ và bật **2FA**.
4. Nếu cần cài lại TelKey™ thật: chỉ tải từ [`github.com/HugoNguyenAn/TelKey/releases/latest`](https://github.com/HugoNguyenAn/TelKey/releases/latest) và kiểm tra `SHA-256` trước khi chạy.

---

### 6. Mẫu báo cáo gỡ bỏ (Abuse / Takedown Template — copy dùng ngay)

```text
Subject: Abuse / Impersonation / Unauthorized Malware Repack Report — TelKey™ (<FAKE_DOMAIN>)

Hello Abuse / Trust & Safety Team,

I am HugoNguyenAn, the sole creator and copyright owner of TelKey™ (Windows Vietnamese typing utility).
Official & ONLY legitimate distribution channel: https://github.com/HugoNguyenAn/TelKey/releases
(TelKey™ has NO standalone download website anywhere.)

The following URL is unauthorizedly impersonating TelKey™ and/or distributing unofficial/potentially malicious files:
- Infringing URL: <PASTE_FAKE_URL>
- First observed (UTC): <YYYY-MM-DD HH:MM>
- Evidence / behavior: <e.g., fake download page, adware/malware repack, mismatched SHA-256, phishing>
- Official SHA-256 reference: https://github.com/HugoNguyenAn/TelKey/releases/latest/download/SHA256SUMS.txt
- Proof of ownership & prior timestamps: https://github.com/HugoNguyenAn/TelKey/tree/main/proof
- License / EULA: https://github.com/HugoNguyenAn/TelKey/blob/main/LICENSE.txt

Please review and take appropriate action (remove/suspend the infringing content and/or warn users) to protect the public from counterfeit software.

Thank you,
HugoNguyenAn
GitHub: https://github.com/HugoNguyenAn/TelKey
```

---

### 7. Danh sách tên miền / nguồn giả mạo đã xác nhận (Confirmed Fake Watchlist)

> *Hiện chưa có tên miền giả mạo nào được xác nhận và công bố. Nếu bạn phát hiện, hãy gửi báo cáo qua [mẫu Fake Site Report](https://github.com/HugoNguyenAn/TelKey/issues/new?template=fake-site-report.yml).*

| Ngày ghi nhận | Tên miền / URL (defanged) | Hành vi | Trạng thái |
| :--- | :--- | :--- | :--- |
| — | *(Chưa có mục nào)* | — | — |

---

## English Summary

- **Sole Official Download Source:** **`https://github.com/HugoNguyenAn/TelKey/releases`** — there is **NO** standalone official TelKey™ website anywhere on the web.
- **Quick Fake-Site Report:** Use the in-app **About & Privacy → Quick Fake-Site Report** box or open **[`.github/ISSUE_TEMPLATE/fake-site-report.yml`](https://github.com/HugoNguyenAn/TelKey/issues/new?template=fake-site-report.yml)**.
- **Immediate Owner Protocol:**
  1. Triage safely (never execute suspicious binaries on host) & capture screenshots/WHOIS/SHA-256/VirusTotal links (**T+2h**).
  2. Submit to **Google Safe Browsing** (phish/badware), **Microsoft Defender SmartScreen**, and local Vietnam portals (`tinnhiemmang.vn/website-lua-dao`, `chongluadao.vn`) (**T+2h**).
  3. File **Abuse / DMCA takedown** with Cloudflare, hosting provider, domain registrar, and GitHub Abuse using the template in Section 6 (**T+24h**).
  4. Pin a public warning Issue and update the Confirmed Fake Watchlist (**T+24h**).
  5. Track until suspended or flagged, then archive and close.
- **If you ran a fake build:** disconnect from the internet, run **Microsoft Defender Offline Scan**, and rotate passwords/tokens from a clean device with 2FA enabled.
- **Legal basis:** Vietnam IP Law, Berne Convention/TRIPS, and DMCA (17 U.S.C. § 512). See [`LICENSE.txt`](../LICENSE.txt) and [`SECURITY.md`](../SECURITY.md).
