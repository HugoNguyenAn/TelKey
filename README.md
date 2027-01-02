<p align="center">

  <a href="README.md"><img src="https://img.shields.io/badge/Ng%C3%B4n%20ng%E1%BB%AF-Ti%E1%BA%BFng%20Vi%E1%BB%87t-0067C0?style=flat-square" alt="Tiếng Việt" /></a>
  <a href="README.en.md"><img src="https://img.shields.io/badge/Language-English-555555?style=flat-square" alt="English" /></a>
</p>

# TelKey™ v4.5.1 - Powerful Telex Companion

> **v4.5.1:** Lõi sạch ưu tiên tiếng Việt mặc định (`sex → sẽ`, `cow → cơ`), học thói quen thông minh tự dọn rác, chống trượt chỉ gợi ý `[Tab]` an toàn, cải thiện cứu lỗi trễ `Space` (`cuarm ình → của mình`, `cuart ao → của tao`, `truownfgh owpj → trường hợp`).


[![Windows 10/11](https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--bit)-0078D4?logo=windows)](https://github.com/HugoNguyenAn/TelKey/releases/latest)
[![Offline](https://img.shields.io/badge/Network-0%20Connections%20(Offline)-107C10)](#chứng-minh-100-offline--không-thu-thập-dữ-liệu)
[![License](https://img.shields.io/badge/License-Freeware%20EULA%20(%C2%A9%20HugoNguyenAn)-blue)](LICENSE.txt)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/hugonguyenan)

**TelKey™** là **bộ gõ duy nhất bạn có thể set it & forget it — hiểu bạn như một companion.** Chỉ cần gõ **3 ngày** để TelKey tự học thói quen tại máy, bạn sẽ không còn lo phải bấm chuyển qua `EN` hay sợ bộ gõ bỏ dấu sai nữa — **vẫn gõ tiếng Anh chuẩn ngay trong chế độ `V`**, kèm **Chip `[Tab]` thông minh**, **Thống kê gõ phím & Heatmap 12 tuần** cục bộ, **giao diện Tết Việt Nam (Xuân Đinh Mùi 2027)** và **hoạt động 100% offline tại máy người dùng**.

> [!NOTE]
> **TelKey™** được phát hành miễn phí cho cá nhân, học tập và công việc hằng ngày bởi **HugoNguyenAn** (xem thêm [`LICENSE.txt`](LICENSE.txt)). Nếu thấy hữu ích, ủng hộ một ly cà phê ở bên dưới nhé!

> [!WARNING]
> **CHỈ CÓ DUY NHẤT MỘT NGUỒN TẢI CHÍNH THỨC: [`github.com/HugoNguyenAn/TelKey/releases`](https://github.com/HugoNguyenAn/TelKey/releases)**
> **TelKey™ KHÔNG có bất kỳ website tải riêng nào** (không `.com`, `.vn`, `.net`, `.io`, blog hay trang tải hộ). Mọi tệp tải từ nơi khác đều là trái phép / nghi giả mạo và có thể chứa mã độc.
> 🚨 Gặp trang giả mạo? **[Báo cáo nhanh trên GitHub](https://github.com/HugoNguyenAn/TelKey/issues/new?template=fake-site-report.yml)** · **[Quy trình xử lý & gỡ bỏ (`docs/FAKE_SITE_PROTOCOL.md`)](docs/FAKE_SITE_PROTOCOL.md)**

---

## Live Demo

![TelKey v4.5.1 Showcase Hero (Full HD)](docs/showcase-hero.png)

### Minh họa gõ song ngữ song song (tham chiếu UniKey 4.6 RC2)

![Live Demo minh họa gõ song ngữ](docs/showcase-live-demo.gif)

*Bản tương tác đầy đủ (bàn phím cơ ảo, đổi sáng/tối, âm phím, 6 kịch bản, biểu đồ radar): tải/mở offline file [`TelKey_Showcase.html`](TelKey_Showcase.html) (100% offline, 0 CDN ngoài).*

---

## Điểm khác biệt: Gõ song ngữ mượt & Tự học tại máy

[![Gõ song ngữ & Tự học thông minh — Full HD](docs/showcase-autolearn.png)](docs/showcase-autolearn.png)

> **Để chế độ `V` vẫn gõ chuẩn tiếng Anh.** Dù đang chat xen Anh–Việt (`đang review code xong deploy`), gõ tên biến hay email công việc, TelKey tự hiểu ngữ cảnh để giữ đúng từ tiếng Anh mà **giảm tối đa số lần phải bấm chuyển `V ↔ E`**.

| Cơ chế | Trải nghiệm thực tế (100% trên máy bạn) |
|---|---|
| 🌐 **Gõ song ngữ liền mạch** | Giữ nguyên chế độ `V` vẫn gõ tiếng Anh / thuật ngữ kỹ thuật mượt, không biến dạng chữ. |
| 🧠 **Bộ nhớ cụm từ cá nhân** | Tự nhớ cụm từ bạn hay dùng; tùy ý **Ghim / Duyệt / Xóa** và sao lưu gọn qua **`.telkeydb`**. |
| ✨ **Điền dấu & sửa cụm 2–3 từ** | Gõ lướt thiếu dấu hoặc lỡ sai dấu nhẹ vẫn tự hiểu ngữ cảnh câu để khôi phục tự nhiên. |
| ⌨️ **Chip `[Tab]` & Backspace thông minh** | Xóa lùi sửa chữ hay gặp từ dễ nhầm sẽ bung gợi ý đổi nhanh với **5 mức tần suất**. |
| 🎛️ **Kịch bản 1 chạm & theo App** | Đổi nhanh giữa Cân bằng, Tối giản, Chat, Văn bản, Lập trình; đặt luật riêng cho từng ứng dụng. |
| 🛡️ **Tự lọc riêng tư & tự quên** | Tự bỏ qua mật khẩu, URL, email, mã số; cụm lâu không dùng tự phai để bộ nhớ luôn sạch nhẹ. |
| 🧩 **Tự ngắt ngữ cảnh theo dấu câu (`.` / `,`)** | Hiểu ranh giới câu và vế câu để **tránh bỏ dấu nhầm lan sang cả câu sau**, kèm chống nháy dấu khi gõ tiếng Anh và bảo vệ câu **IN HOA**. |

---

### Giao diện trên Windows từ v4.2.0 (Sáng, Tối & Tết Việt Nam · Thống kê & Heatmap · Tự học · 0 kết nối mạng)

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/app-general-dark.png"><img src="docs/app-general-dark.png" alt="TelKey v4.2.0 Giao diện Tối" width="100%" /></a><br/>
      <sub><b>Tổng quan &amp; Chung — Dark Mode</b> · Nút <b>Thiết lập nhanh</b> ngay đầu trang</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/app-general-light.png"><img src="docs/app-general-light.png" alt="TelKey v4.2.0 Giao diện Sáng" width="100%" /></a><br/>
      <sub><b>Tổng quan &amp; Chung — Light Mode</b> · Bấm ảnh để xem Full HD</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="docs/app-habits-dark.jpg"><img src="docs/app-habits-dark.jpg" alt="TelKey v4.2.0 Tab Tự học &amp; Thói quen" width="100%" /></a><br/>
      <sub><b>Tự học &amp; Thói quen (dữ liệu mẫu):</b> Kịch bản gõ, tần suất Chip <code>[Tab]</code>, Bộ nhớ cá nhân &amp; <code>.telkeydb</code></sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/app-privacy-dark.png"><img src="docs/app-privacy-dark.png" alt="Kiểm chứng 0 kết nối mạng hoạt động" width="100%" /></a><br/>
      <sub><b>Thông tin &amp; Riêng tư:</b> Kiểm chứng trực tiếp <b>0 kết nối TCP/UDP</b> + SHA-256 + bảo vệ ô mật khẩu</sub>
    </td>
  </tr>
</table>

### Đo chuẩn kỹ thuật v4.2.0 (642 case & Win32 SendInput — tham chiếu UniKey 4.6 RC2)

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/showcase-benchmark.png"><img src="docs/showcase-benchmark.png" alt="Biểu đồ Benchmark v4.2.0 & Radar 7 hạng mục" width="100%" /></a><br/>
      <sub><b>Benchmark 642 case (v4.2.0): 87.56/100</b> (+8.25 vs UniKey-Simple 79.31 · Core VN <b>40/40</b> · giảm <b>57%</b> lần sửa tay: 49 → 21)</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/showcase-matrix.png"><img src="docs/showcase-matrix.png" alt="Bảng so sánh tính năng & RAM thực tế v4.2.0" width="100%" /></a><br/>
      <sub><b>Đối chiếu tính năng &amp; RAM đo thật:</b> Live <code>SendInput</code> <b>46/54 (85.2%)</b> · tham chiếu UniKeyNT.exe <b>14/54 (25.9%)</b> · Khay nền: ~39–52 MB WS (nén ~33.2 MB) · Mở Cài đặt: <b>193.4 MB</b> (CPU 0.1%, Net 0 Mbps)</sub>
    </td>
  </tr>
</table>

| Bài kiểm tra (30/12/2026) | Tham chiếu UniKey 4.6 RC2 *(Build 230919)* | **TelKey v4.2.0** | Ghi chú minh bạch |
|---|---:|---:|---|
| **Tổng điểm 642 case (lõi production)** | 79.31 / 100 | **87.56 / 100** *(+8.25)* | Tăng từ 86.86 ở v2.10 (`Default`: 87.46) |
| **Test gõ live Win32 `SendInput` (54 case)** | 14 / 54 *(25.9%)* | **46 / 54 *(85.2%)*** | Đo tuần tự trên cùng máy thật, không bật song song hook |
| **Từ EN trong chế độ `V`** | 427/469 *(91.0%)* | **450/469 *(95.9%)*** | **18/19** từ còn sót bung sẵn Chip `[Tab]` |
| **Tiếng Việt thuần (`aaa/eee/ooo/ddd`...)** | 37/40 model *(live pass 4 phím thoát)* | **40/40 *(100%)*** | Tăng từ 37/40 ở v2.10 |
| **Số lần phải sửa tay (811 đơn vị)** | 49 | **21 *(−57%)*** | Giảm sâu hơn v2.10 (24 lần) |
| **Hậu tố số nhiều `-s` & Pattern EN–VI** | 12/23 *(52.2%)* | **20/23 *(87.0%)*** | Bảo vệ `rests`, `resets`, `hers`, `rusts` |
| **Tự sửa cụm 2–3 tiếng** | 6/40 *(15%)* | **14/40 *(35%)*** | Hoàn tác 1 phím `Backspace` |
| **Độ trễ full-hook / RAM nền thật** | **14.9 MB WS / 3.0 MB Priv** | avg **18.89 µs/phím** · nền **31.0 MB WS / 49.4 MB Priv** | Mở cửa sổ UI WPF: ~147–209 MB |

#### Benchmark song ngữ 17,849 từ (v4.2.0 — 30/12/2026 vs tham chiếu mã nguồn mở)

> **1,937/1,937 unit tests PASS** · `TinyAI v2`: **39.7 ns/lookup** · `TinyAI v3`: **1.11 µs/call** · Xử lý 17,849 từ: **99.69%** *(giảm thêm **7 lỗi** so với v4.0.0: `62 → 55` lỗi · **`−32.9%` lỗi** so với tham chiếu `82` lỗi)*

| Bộ test (số từ) | **TelKey v4.2.0** | Bộ gõ song ngữ mã nguồn mở *(ref.)* | Chênh lệch chính xác |
|---|---:|---:|---:|
| `vi_standard_spoken` (4,713) | **99.98%** *(1 lỗi)* | 99.92% *(4 lỗi)* | **+0.06%** |
| `en_single_words` (2,998) | **99.83%** *(5 lỗi)* | 99.37% *(19 lỗi)* | **+0.46%** |
| `hard_cs_stress` (336) | **98.81%** *(4 lỗi)* | 98.81% *(4 lỗi)* | **0.00%** |
| `vsec_real_vi` (6,120) | **99.44%** *(34 lỗi)* | 99.36% *(39 lỗi)* | **+0.08%** |
| `community_telex` (177) | **96.05%** *(7 lỗi)* | 92.09% *(14 lỗi)* | **+3.96%** |
| `mixed_anh_viet_heldout` (1,087) | **99.72%** *(3 lỗi)* | 99.91% *(1 lỗi)* | −0.19% |
| `en_sentences` (2,418) | **99.96%** *(1 lỗi)* | 99.96% *(1 lỗi)* | **0.00%** |
| **TỔNG (17,849 từ)** | **99.69% *(55 lỗi · 3.08/1k)*** | 99.54% *(82 lỗi · 4.59/1k)* | **−32.9% lỗi** |

> **Quy mô & phương pháp đo:** `1,458` mẫu test (`17,849` từ: câu 2–21 từ có dấu câu/tên riêng, văn bản đời thực VSEC, chuyển mã Anh–Việt & case cộng đồng), chạy **xác định (deterministic, seed cố định, reset trạng thái sạch sau mỗi câu)** trực tiếp trên engine production Windows 64-bit cùng máy thật. Ví dụ câu test: *“tôi vừa deploy server mới lên cloud xong”*, *“anh cho em xin deadline của Teams với”*, *“lúc 10:30, bà cụ và ca sĩ gói 25 bộ ấm chén… ở Bình Định”*. *(Riêng `vi_standard_spoken` gộp `240` câu chuẩn + `242` câu giao tiếp tự nhiên = `4,713` từ, chỉ sai `1` từ.)*

> *Ghi chú:* **UniKey** (tác giả **Phạm Kim Long**, `unikey.org`) là bộ gõ C++ thuần nên RAM nhẹ hơn rõ rệt — hai sản phẩm hướng tới scope khác nhau. TelKey hoàn toàn độc lập, không liên kết và không thay thế thương hiệu UniKey.

---

## Cài 1 chạm

[![Tải TelKeySetup v4.5.1](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F_T%E1%BA%A3i_b%E1%BA%A3n_c%C3%A0i_%C4%91%E1%BA%B7t_TelKeySetup--v4.5.1.exe-0067C0?style=for-the-badge)](https://github.com/HugoNguyenAn/TelKey/releases/latest/download/TelKeySetup-v4.5.1.exe)

1. Bấm nút xanh ở trên để tải trực tiếp **`TelKeySetup-v4.5.1.exe`** (không cần giải nén).
2. Nhấp đúp file vừa tải để cài đặt.
   > [!IMPORTANT]
   > **Nếu Windows hiện màn hình xanh SmartScreen ("Windows protected your PC"):** Do bản cộng đồng chưa mua chứng thư số thương mại, bạn chỉ cần bấm **More info** (Thông tin thêm) → **Run anyway** (Vẫn chạy).
3. Chọn các tùy chọn mặc định (Start Menu, khởi động cùng Windows) → bấm **Cài đặt** → **Khởi chạy TelKey ngay**. Gõ `TelKey` trong Windows Search là mở lại được ngay.

---

## Portable & Kiểm chứng SHA-256

- **Bản Portable (`.zip`, hỗ trợ auto-updater 1 chạm):** [`TelKey-v4.5.1-full-win64.zip`](https://github.com/HugoNguyenAn/TelKey/releases/latest/download/TelKey-v4.5.1-full-win64.zip)
- **Tất cả phiên bản Releases:** [github.com/HugoNguyenAn/TelKey/releases](https://github.com/HugoNguyenAn/TelKey/releases)
- **File kiểm chứng toàn vẹn:** [`SHA256SUMS.txt`](https://github.com/HugoNguyenAn/TelKey/releases/latest/download/SHA256SUMS.txt)

Kiểm tra nhanh mã SHA-256 bằng PowerShell trước khi chạy:

```powershell
Get-FileHash .\TelKeySetup-v4.5.1.exe -Algorithm SHA256
# Đối chiếu trực tiếp với SHA256SUMS.txt tại trang Release
```

---

## 💬 Báo lỗi & Góp ý

- 👉 **[Gửi góp ý / Báo lỗi qua Google Form](https://docs.google.com/forms/d/e/1FAIpQLSfDXeFNISxD6xQRvgOCSa7WI3XZI6mOh6XFr5U9irfyv3cuYg/viewform)**
- 👉 **[Mở GitHub Issues (Bug / Feature)](https://github.com/HugoNguyenAn/TelKey/issues/new/choose)**
- 🚨 **[Báo cáo trang / bản giả mạo nhanh (Fake Site Report)](https://github.com/HugoNguyenAn/TelKey/issues/new?template=fake-site-report.yml)** · xem quy trình xử lý tại **[`docs/FAKE_SITE_PROTOCOL.md`](docs/FAKE_SITE_PROTOCOL.md)**
- 🔒 **Báo lỗ hổng bảo mật / vi phạm bản quyền (riêng tư):** xem [`SECURITY.md`](SECURITY.md)

*Mẹo:* Trong app TelKey → **Thông tin & Riêng tư**, có sẵn nút **Sao chép & Mở Form góp ý** giúp copy nhanh phiên bản Windows/TelKey.

---

## ☕ Ủng hộ em ly cà phê nhaa <3 

TelKey được phát hành **miễn phí** cho cá nhân. Nếu bạn thấy hữu ích, có thể mời **HugoNguyenAn** ly cà phê để có thêm động lực duy trì và phát triển:

<table>
  <tr>
    <td align="center" width="220">
      <img src="docs/donate_qr.jpg" alt="QR Ủng hộ TelKey (Việt Nam)" width="170" /><br/>
      <sub><b>Việt Nam:</b> Quét QR ủng hộ · <b>Quốc tế:</b> Ủng hộ qua Ko-fi!</sub>
    </td>
    <td valign="top">
      <p><b>Foreign Users:</b> Ủng hộ qua PayPal / thẻ quốc tế:</p>
      <p>
        <a href="https://ko-fi.com/hugonguyenan" target="_blank">
          <img src="https://img.shields.io/badge/Ko--fi-Support%20Hugo%20Nguyen%20An-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support on Ko-fi" />
        </a>
      </p>
      <p><i>Link trực tiếp: <a href="https://ko-fi.com/hugonguyenan">ko-fi.com/hugonguyenan</a> — Cảm ơn bạn đã tiếp thêm động lực cho các bản cập nhật TelKey &amp; các ứng dụng sắp tới!</i></p>
    </td>
  </tr>
</table>

---

## Điểm nổi bật trên TelKey™ v4.5.1

- **🇻🇳 Ưu tiên tiếng Việt mặc định rõ ràng (`v4.5.1`):** Các cặp chưa học luôn mặc định tiếng Việt (`sex → sẽ`, `cow → cơ`, `car → cả`), bấm `[Tab]` để đổi sang tiếng Anh bất cứ lúc nào; vẫn giữ các từ tiếng Anh phổ biến trùng âm Việt hiếm (`air`, `host`, `her`, `SaaS`).

- **🧠 Học thói quen sạch hơn & tự dọn rác (`v4.5.1`):** Xóa ngay trong 3 giây sau khi gõ xong sẽ tự hủy ghi nhận để không học nhầm lỗi; thói quen cũ lâu không dùng tự nguội dần; gợi ý `[Tab]` bị bỏ qua nhiều lần tự ngừng làm phiền; từ bị từ chối hoặc gõ lỗi không còn tự học lại.

- **🛡️ Chống trượt an toàn & cứu trễ `Space` (`v4.5.1`):** Gợi ý chống trượt chỉ hiện chip `[Tab]` (không tự ghi đè chữ đúng), cứu rộng hơn các lỗi bấm trễ dấu cách (`cuarm ình → của mình`, `cuart ao → của tao`, `truownfgh owpj → trường hợp`, `vojngh ay → vọng hay`), hỗ trợ gõ đảo `chwo → chơ`, `thwo → thơ`, `nhwo → nhơ`, `trwo → trơ`.

- **⚡ Khôi phục bộ bắt phím siêu nhanh (`v4.4.10`):** Tự phát hiện và nối lại ngay trong dưới 1 giây (trước đây 8–23 giây) nếu hệ thống tạm ngưng bộ bắt phím — không còn khoảng "mất bàn phím" khiến cả câu rơi thành tiếng Anh thô; có kiểm tra sống/chết trước khi nối lại để không cắt ngang từ đang gõ và bỏ gọn từ dở dang thay vì ghép nửa vời.

- **🛡️ Không tự sửa chữ thành từ sai (`v4.4.9`):** Gợi ý sửa lỗi gõ nhanh chỉ hiện chip `[Tab]` để bạn chủ động chọn; các từ đúng như `được`, `chứ`, `gõ`, `lại` không còn bị tự thay thành `uược`, `hứ`, `gox`, `laji` khi bấm `Space`.

- **⌨️ Gõ ổn định, không còn “lúc được lúc không” (`v4.4.9`):** Tối ưu bộ bắt phím để không bị bỏ sót giữa chừng khi gõ nhanh; các từ thông dụng như `không`, `gõ`, `nguyễn`, `chẳng`, `gì`, `được` được xử lý đều tay.

- **🇻🇳 Giữ đúng Telex rõ ràng, không bị tự sửa nhầm (`v4.4.7`):** `chaa → châ`, `chaajm → chậm`, `CHAAJM → CHẬM` được giữ nguyên kể cả khi bấm `Space`, không còn tự đổi sang `cha`, `chà`, `chân`… Thói quen cũ không thể ghi đè một chuỗi Telex đã rõ ràng, trong khi các ca sửa lỗi gõ nhanh hữu ích như `hieju → hiệu` vẫn hoạt động.

- **⌨️ Hấp thụ trượt phím liền kề `c↔x` & `f↔d` với `[Tab]` đảo 2 chiều (`v4.4.5`):** Gõ nhanh chạm nhẹ phím kế cận không còn bật thành chuỗi chữ thô (`goxc/gocx → gõ`, `hojcx/hojxc → học`, `mafd/madf → mà`, `bafd → bà`, `gafd → gà`, `vafd → và`, `lafmd → làm`, `chuwcx → chữ`, `sawnxc → sẵn`, `truwowcsx → trước`, `giowfd → giờ`), luôn bấm **`[Tab]`** để đảo qua lại 2 chiều về chữ gốc.

- **🇻🇳 Gõ đảo thứ tự `gi + w + o → giơ` & không mất chữ `k` khi hụt `Space` (`v4.4.6`):** Cả `giowis`, `giowsi`, `giwois`, `giwosi` đều ra **`giới`** (`giwof → giờ`, `giwor → giở`, `giwox → giỡ`, `giwoj → giợ`, `giwoif/giwofi → giời`). Ưu tiên tách không phá hủy trước khi tự sửa (`dduowjck → được k`, `dudowjck → được k`, `dduowjck o → được ko`, `dduowjcko → được ko`), cứu lỗi trễ phím `Space` (`cuarm ình → của mình`, vẫn đảo `[Tab]` được) và bật đầy đủ sửa lỗi gõ nhanh ngay trong khung chat Antigravity (cũng hỗ trợ mặc định ở VS Code/Terminal).

- **🔄 Hết lỗi `[Tab]` + gõ tiếp & `Esc` giữ vùng nhớ cũ (`v4.4.3`):** Đổi từ tiếng Việt sang tiếng Anh bằng `[Tab]` (vd `mã → max`) rồi gõ tiếp luôn giữ đúng chữ Anh (`max+TAB+imum → maximum`, hết sạch `mãimum` và đảo chữ). Bấm `Esc` đóng chip cũng reset sạch vùng nhớ gõ.

- **🇻🇳 Hỗ trợ gõ đảo thứ tự `ua + w → ưa` & tách khi lỡ hụt phím `Space` (`v4.4.3`):** Cả `chuwa` lẫn `chuaw` đều ra **`chưa`** (`muaw→mưa`, `xuaw→xưa`, `dduaw→đưa`, giữ nguyên `quawng→quăng`). Tự tách chuẩn các cặp dính liền giữa từ tiếng Việt có dấu và viết tắt/từ nối (`dduowjcko → được ko`, `dudowjcko → được ko`, `dduowjckhoong → được không`, `dduowcjchuwa → được chưa`, `dduowcjdc → được đc`), không đụng từ tiếng Anh (`black`, `check`, `tokyo`). Ổn định hook bàn phím khi máy khựng nhẹ thoáng qua và chặn học nhầm cặp 2 ký tự rủi ro (`oc → có`).

- **🇻🇳 Gõ mượt vần `-uêch` & `-uych` (`v4.4.2`):** Sửa dứt điểm lỗi gõ các từ như `nguệch ngoạc`, `tuếch`, `khuếch`, `huếch`, `chuệch`, `xuệch`, `quếch`, `huỵch`, `uỵch`, `huých`, `quých` theo mọi thứ tự phím (`ngueecjh`, `ngueejch`, `ngueechj`, `nguejech`, `nguechej`...) — vẫn giữ nguyên 100% các từ tiếng Anh (`tycoon`, `mycroft`, `sycamore`, `guest`, `dude`, `queue`).

- **🤝 Nguyên tắc không ép buộc & Gõ tắt Telex an toàn (`v4.4.3`):** Các từ viết tắt/tiếng Anh ngắn không có dấu (`agy`, `obj`, `ast`, `lofi`...) không bao giờ bị tự ghi đè im lặng — chỉ gợi ý tùy chọn qua `[Tab]` và luôn tôn trọng từ người dùng đã chọn. Sửa dứt điểm lỗi bung dấu ngược khi bấm Backspace/click sửa giữa chừng (`trươnfng`), trả lại tự nhiên `chow→chơ`, siết chặt tự học tránh lưu nhầm rác, và hỗ trợ gõ tắt an toàn mặc định: `nhw→như`, `nhwng→nhưng`, `nhwxng`/`nhwngx→những`, `twngf→từng`, `cxng→cũng` (giữ nguyên `two`, `twitter`, `with`, `cx`).

- **🛡️ Chặn tận gốc lỗi tự học lệch làm kẹt Telex (`v4.3.6`):** Ngừng tự động ghi nhận nhầm từ gõ nhanh/lỗi phím thành quy tắc giữ tiếng Anh hay cộng điểm ngược cho cặp từ trùng. Bảo vệ trọn vẹn các từ tiếng Việt phổ biến (`bản`, `là`, `đã`, `mà`, `hệ`, `trường`, `mã`, `sét`, `bút`...), tự dọn sạch quy tắc rác khi khởi động và giữ nguyên đầy đủ tùy chọn cá nhân khi tự lưu.

- **🔤 Sửa dứt điểm gõ chữ hoa `DD`→`Đ` và giữ đúng mạch tiếng Việt (`v4.3.5`):** Không còn kẹt chữ `DD` thành `DD` hay `AA`→`AA` khi bật CapsLock / đầu câu (kể cả lỗi thả Shift trễ `dD`→`đ`), đồng thời chặn tình trạng từ kỹ thuật đứng trước (`git push`...) lấn sang các từ tiếng Việt phổ biến (`có`, `gì`, `sẽ`, `bên`, `thêm`, `tên`, `quên`, `cả`, `cơ`, `thê`, `hán`...) và dừng tự tăng điểm tiếng Anh khi bỏ qua `[Tab]`.

- **🧠 Cụm động từ tiếng Anh thuần chính xác ngay lần đầu (`v4.3.4`):** Sửa dứt điểm lỗi `have bên` / `has bên` / `had bên` khi lịch sử đếm toàn cục tiếng Việt cao (`bên trái`, `bên dưới`) — giờ tự chốt đúng tiếng Anh ngay lần đầu mà vẫn giữ nguyên `nhiều bên` / đứng riêng `bên`.

- **🔁 Bỏ dấu mũ muộn & quay lại sửa từ trước sau khi đã gõ từ thứ 2 (`v4.3.4`):** Gõ thẳng hoặc quay lại bằng mũi tên/chuột đều bỏ dấu chuẩn trên phụ âm cuối 2 chữ `ng`/`nh`/`ch` (vd: `khongo→không`, `khong lam` + quay lại + `o→không lam`, `khongso→khống`, `benhe→bênh`, `vanga→vâng`, `lechej→lệch`), hỗ trợ `d→đ` không liền kề khi click chuột (`dong|` + `d→đong`), giữ lịch sử từ trước sau khi tự sửa/`Tab`, và không làm lệch ký tự bên phải con trỏ.
- **🇻🇳 Ưu tiên chuẩn từ & họ tiếng Việt phổ biến (`v4.3.2`):** Các từ/họ tiếng Việt quen thuộc (`lê`, `thê`, `hán`, `ngó`) luôn mặc định tiếng Việt khi đứng riêng hoặc trong câu tiếng Việt (vẫn bấm `Tab` đổi sang tiếng Anh bất cứ lúc nào), và áp dụng ngay ngữ cảnh từ ghép đã học khi bấm `Space`.
- **✨ Cải thiện sửa trượt phím & điều hướng đa từ (`v4.3.0–v4.3.1`):** Gợi ý sửa lỗi trượt phím QWERTY thông minh (1 chiều qua `Tab`), không chạm từ tiếng Anh hợp lệ.

- **🧧 Giao diện Tết Việt Nam (Xuân Đinh Mùi 2027):** Bấm vào chữ **`(i)`** trong thẻ *Chúc mừng năm mới 2027!* để bật/tắt ngay chủ đề sơn mài đỏ thẫm + vàng mai hoàng gia.
- **📊 Thống kê gõ phím & Heatmap 12 tuần (100% cục bộ):** Đếm số từ mỗi ngày, số lần bấm `[Tab]` chấp nhận gợi ý, từ gõ nhiều nhất (Top 8), chuỗi ngày gõ và biểu đồ nhiệt 84 ngày (bật/tắt **Đếm** & **Heatmap** tùy ý, bỏ qua hoàn toàn ô mật khẩu/email/URL/số).
- **🛡️ Bảo vệ tiếng Việt bất đối xứng (giảm ma sát `quên/queen`, `tên/teen`, `bên/been`...):** Ưu tiên giữ đúng tiếng Việt trong chế độ `V` khi không phải cụm tiếng Anh dài (giảm tổng lỗi benchmark `17,849` từ từ `62` xuống **`55` lỗi — `99.69%`**, `−32.9%` so với bản tham chiếu!). Lật sang tiếng Anh bằng 1 phím `[Tab]` vẫn cực nhẹ.
- **🧩 Telex thông minh theo dấu `.` và `,` (tránh bỏ dấu nhầm cả câu):** Tự nhận diện ranh giới vế câu (`,`) và hết câu (`.` / `!` / `?`) để làm mới ngữ cảnh đúng lúc, không kéo sai ngôn ngữ hay lỗi bỏ dấu từ câu trước sang cả câu sau.
- **⚡ Phân xử ngữ cảnh siêu nhanh & chống nháy dấu (100% offline):** Gõ xen Anh–Việt mượt tự nhiên, không bị nháy dấu khó chịu khi đang gõ dở từ tiếng Anh — xử lý tức thì ngay trên máy.
- **🔠 Bảo vệ câu IN HOA tiếng Việt & khôi phục dấu tự nhiên:** Gõ câu tiếng Việt viết hoa toàn bộ (vd `ĐANG VIẾT HOA NÓ`) không bị nhận nhầm thành viết tắt tiếng Anh; cụm từ gõ lướt thiếu dấu được điền dấu tự nhiên theo ngữ cảnh.

- **Chip `[Tab]` chuẩn cho mọi cặp EN–VI điển hình & bảo vệ hậu tố `-s` (v4.2.0):** Các cặp quen thuộc như **`rest ↔ rét`**, **`reset ↔ rết`**, **`es ↔ é`**, **`test ↔ tét`**, **`der ↔ dẻ`**, **`her ↔ hẻ`**, **`air ↔ ải`**, **`vis ↔ ví`**, **`list ↔ lít`**, **`most ↔ mót`**, **`cost ↔ cót`**, **`room ↔ rôm`**, **`seen ↔ sên`**, **`sense ↔ sến`**, **`tree ↔ trê`**, **`host ↔ hót`**, **`chips ↔ chíp`**, **`bits ↔ bít`**... và mọi từ EN trùng từ Việt có nghĩa thật đều hiện **chip `[Tab]`** ngay cả ở chế độ *Thông minh / Vừa / Ít* (chỉ ẩn âm không phải từ Việt như `să`/`ră`/`lă`); giữ chip sống sau **`Space`** & tự học ngay khi bấm **`Tab`**; nhận diện pattern gõ Anh (`reset` `e-s-e`) vs Việt (`reest`/`reets` → `rết`, `chân rết`); bảo vệ số nhiều tiếng Anh (`rests`, `resets`, `hers`, `rusts`).
- **Thanh bên gọn mới, cỡ chữ Đầy đủ / Đơn giản 1.2× & Thiệp Xuân Đinh Mùi 2027 (v3.2.1):** Đưa công tắc **Đầy đủ / Đơn giản** ra hàng ngang cùng **`Sáng/Tối`** và **`VI/EN`** (thứ tự: **Tìm cài đặt / từ đã thêm** → **`Sáng/Tối` | `Đầy đủ/Đơn giản` | `VI/EN`** → **`Hướng dẫn` | `Cập nhật`**); nâng cỡ chữ **Đầy đủ** bằng cỡ Đơn giản cũ (`1.06×`) và tích hợp **lăn chuột chỉnh Thu phóng `100%–150%` (bước `2%`)** lưu riêng cho cả **Đầy đủ** (`100%`) và **Đơn giản** (`112%`) ngay trên nút; thiệp năm mới **nền xanh ngọc – chữ vàng kim** kèm **bao lì xì**, **con dê** vector sắc nét & **glow ánh vàng dịu theo chuột** (không chói mắt); sửa đồng bộ phiên bản kiểm tra cập nhật.
- **Gõ song ngữ Anh–Việt & Tự học trực quan (v3.2.0):** Bổ sung sơ đồ Full HD `showcase-autolearn.png`, ảnh demo sạch tab *Tự học & Thói quen*, sửa lỗi phím tắt **`Ctrl + Shift`** (bấm trực tiếp hoặc dùng nút nhanh đều hoạt động cho mọi ô `#1`, `#2`, `#3`), đưa nút **Thiết lập nhanh** lên ngay đầu *Tổng quan & Chung*, hiện đầy đủ nhãn 3 tùy chọn trong *Tự học & Thói quen*, gọn nhẹ câu chữ thân thiện và đóng gói tài nguyên tích hợp gọn hơn (**~1.0 MB**).
- **Chống giả mạo & Báo cáo nhanh (v3.1.3):** Thêm cảnh báo rõ **chỉ tải chính thức tại GitHub (không có website tải riêng)** trong app, bộ cài, Thiết lập nhanh, README & tài liệu; thêm ô **Báo cáo trang / bản giả mạo nhanh** ngay trong app (không gửi ngầm), mẫu Issue **`fake-site-report.yml`** và quy trình xử lý/gỡ bỏ đầy đủ tại [`docs/FAKE_SITE_PROTOCOL.md`](docs/FAKE_SITE_PROTOCOL.md).

- **Smart Telex Companion:** Tự học thói quen gõ, bỏ dấu linh hoạt, xử lý thông minh khi gõ xen kẽ tiếng Anh kỹ thuật.
- **5 Preset tình huống + kết hợp *"Thi thoảng code"* & *"Ưu tiên chính tả chuẩn"*:** Chuyển nhanh giữa Chat nhanh, Văn bản chuẩn, Lập trình, Gõ song ngữ...
- **5 mức tần suất Chip `[Tab]` & Backspace Companion:** Khi xóa lùi (`Backspace`) sửa chữ hoặc kẹt rule cũ, TelKey bung Chip `[Tab]` gợi ý sửa ngay.
- **RAM đo thật & Ko-fi (v3.1.x–v4.2.0):** Nén bộ nhớ sau khi nạp từ điển (khay nền live: **39–52 MB WS / 47–64 MB Private**, nén sâu **~33.2 MB WS / 46.4 MB Private**); **thực tế Task Manager khi mở cửa sổ Cài đặt**: **193.4 MB RAM** (WS 251.5 / Priv 246.6 MB), **CPU 0.1%**, **Disk 0 MB/s**, **Network 0 Mbps**. *(Đo đối chiếu trực tiếp `UniKeyNT.exe`: 14.9 MB WS / 3.0 MB Private.)* Tích hợp nút góp ý Google Form (0 phím gõ) và cổng Donate Ko-fi chính thức.
- **Giao diện Fluent Windows 11 (Light/Dark & Per-Monitor DPI v2):** Tự đồng bộ sáng/tối theo Windows, sắc nét trên mọi độ phân giải.

---

## Chứng minh 100% Offline & Không thu thập dữ liệu

TelKey xử lý toàn bộ hook bàn phím và từ điển hoàn toàn trên máy cá nhân, **tuyệt đối không gửi phím gõ hay dữ liệu cá nhân ra Internet**:

- **Live OS Socket Audit ngay trong ứng dụng:** Mở **Thông tin & Riêng tư** để xem trực tiếp bảng TCP/UDP của tiến trình `TelKey.exe` (**0 kết nối mạng hoạt động**).
- **Công tắc Zero-Network:** Khóa cứng toàn bộ hoạt động mạng (kể cả kiểm tra cập nhật).
- **Password Guard:** Tự động tạm ngưng can thiệp/học từ khi con trỏ nằm trong ô mật khẩu.
- **Tự kiểm chứng độc lập:** Kiểm tra bằng Windows Resource Monitor (`resmon`), Windows Firewall, `netstat` hoặc xem [`docs/PRIVACY_VERIFICATION.md`](docs/PRIVACY_VERIFICATION.md) và [`docs/GUIDE.md`](docs/GUIDE.md).

---

## Bản quyền, Thương hiệu & Bằng chứng thời điểm

- **Chủ sở hữu & Bản quyền:** **`Copyright © 2026 HugoNguyenAn. All Rights Reserved.`** (`TelKey™` — Proprietary Freeware, **không** phải mã nguồn mở).
- **Thỏa thuận EULA đầy đủ (Việt–Anh):** [`LICENSE.txt`](LICENSE.txt) — miễn phí cho cá nhân/học tập/văn phòng; cấm bán lại, thương mại hóa, reup/repack, dịch ngược, xóa bản quyền hoặc mạo danh.
- **Ghi nhận thành phần bên thứ ba:** [`NOTICE.txt`](NOTICE.txt) · **Chính sách bảo mật & báo vi phạm DMCA:** [`SECURITY.md`](SECURITY.md).
- **Bằng chứng dấu thời gian mật mã (0đ):** [`proof/`](proof/) — xác thực **RFC 3161** (DigiCert & FreeTSA) và **OpenTimestamps** (Bitcoin) mà không lộ mã nguồn.

---

## Câu hỏi thường gặp (FAQ)

- **Có bản cho macOS không?**
  Hiện TelKey hỗ trợ **Windows 10/11 (64-bit)**. Bản cho macOS cần viết lại riêng + chứng chỉ Apple Developer và nằm trong kế hoạch khi có đủ nguồn lực/ủng hộ từ cộng đồng.
- **TelKey được phát triển như thế nào?**
  Phát triển theo hướng **AI-assisted / vibe-coding**, kiểm soát chất lượng bằng **1,937 bài kiểm thử tự động**, kiểm toán **0 kết nối mạng thực tế** trên Windows và sử dụng hằng ngày trên máy thật.

---

<sub>🌐 Prefer English? Read the full English documentation in **[`README.en.md`](README.en.md)**.</sub>
