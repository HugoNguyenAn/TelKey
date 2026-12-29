# Hướng dẫn sử dụng TelKey™ v3.1.4

> [!WARNING]
> **Chỉ tải bản gốc chính thức tại [`github.com/HugoNguyenAn/TelKey/releases`](https://github.com/HugoNguyenAn/TelKey/releases).** TelKey™ **KHÔNG** có bất kỳ website tải riêng nào. Nếu gặp trang giả mạo, báo nhanh tại **[Fake Site Report](https://github.com/HugoNguyenAn/TelKey/issues/new?template=fake-site-report.yml)** (quy trình xử lý: [`FAKE_SITE_PROTOCOL.md`](FAKE_SITE_PROTOCOL.md)).

Tài liệu này hướng dẫn đầy đủ từ khâu cài đặt, gỡ cài đặt, chuyển dữ liệu từ UniKey, hệ thống phím tắt đến cách dùng các Preset và chế độ Telex giản lược trên **TelKey™ v3.1.4**.

---

## 1. Cài đặt & Gỡ cài đặt

### Cài đặt chuẩn (Khuyên dùng)
1. Chạy **`TelKeySetup-v3.1.4.exe`**.
2. Chọn thư mục cài đặt (mặc định `%LOCALAPPDATA%\Programs\TelKey`).
3. Chọn các tùy chọn:
   - **Tạo lối tắt ở Start Menu**
   - **Tạo lối tắt ngoài Desktop**
   - **Tự động khởi động cùng Windows**
   - **Chế độ Portable**: Chỉ tích nếu bạn muốn lưu cấu hình & từ điển ngay trong thư mục cài đặt (tạo tệp `portable.flag`). Nếu bỏ trống, dữ liệu cá nhân được lưu tại `%APPDATA%\TelKey` và **không bị ghi đè** khi bạn cài đè bản mới để nâng cấp.
4. Bấm **Cài đặt**, sau đó bấm **Khởi chạy TelKey ngay**.

### Cài đặt im lặng (Command Line / Doanh nghiệp)
- Cài đặt mặc định không hiện giao diện:
  ```cmd
  TelKeySetup-v3.1.4.exe --silent
  ```
- Chỉ định thư mục và chế độ Portable:
  ```cmd
  TelKeySetup-v3.1.4.exe --silent --dir="D:\Tools\TelKey" --portable
  ```

### Gỡ cài đặt
- Mở **Windows Settings → Apps → Installed apps → TelKey → Uninstall**, hoặc chạy trực tiếp `Uninstall.exe` trong thư mục cài đặt.
- Hỗ trợ gỡ im lặng qua dòng lệnh:
  ```cmd
  Uninstall.exe --uninstall --silent
  ```
- Trình gỡ cài đặt sẽ xóa sạch tệp chương trình, lối tắt Start Menu/Desktop và khóa Registry của TelKey, đồng thời **giữ lại an toàn** dữ liệu cá nhân trong `%APPDATA%\TelKey` phòng khi bạn cài lại.

---

## 2. Chuyển dữ liệu từ UniKey

Nếu bạn đang dùng bảng gõ tắt hoặc thói quen từ UniKey:
1. Mở cửa sổ **Cài đặt TelKey** (nhấp vào biểu tượng TelKey ở khay hệ thống / System Tray).
2. Vào mục quản lý **Bảng gõ tắt / Quy tắc cá nhân**.
3. Sử dụng nút **Nhập (Import)** để nạp tệp danh sách cặp từ/gõ tắt định dạng `.tsv` / `.csv` hoặc `.txt` đã xuất từ UniKey.
4. Các cặp từ được nạp sẽ lưu cục bộ trong `%APPDATA%\TelKey` (hoặc thư mục chứa `portable.flag` nếu dùng bản Portable).

---

## 3. Hệ thống phím tắt mặc định

Bạn có thể xem và tùy chỉnh lại toàn bộ phím tắt trong cửa sổ Cài đặt TelKey:

| Phím tắt | Chức năng |
| :--- | :--- |
| **`Ctrl + Shift`** (nhấn thả nhanh) | Bật / Tắt chuyển đổi nhanh **Tiếng Việt ↔ Tiếng Anh** |
| **`Alt + Z`** | Bật / Tắt nhanh chế độ gõ Tiếng Việt |
| **`Alt + Space`** | Chuyển nhanh trạng thái Tiếng Việt / Tiếng Anh |
| **`Alt + /`** | **Sửa nhanh (Quick Fix)** từ vừa gõ khi bị nhận sai |
| **`Alt + .`** | **Thêm nhanh cặp từ (Quick Add Pair)** vào từ điển cá nhân |
| **`Tab`** hoặc **`` ` ``** | Chấp nhận gợi ý chính trên **Chip Tab** đang nổi |
| **`Alt + 1` / `Alt + 2` / `Alt + 3`** | Chọn nhanh phương án 1, 2 hoặc 3 trên **Chip Tab** |
| **`Esc`** | Ẩn nhanh **Chip Tab** đang hiển thị |

---

## 4. Preset tình huống & Telex giản lược thông minh

### Telex giản lược thông minh là gì?
Thay vì ép bạn phải gõ đúng thứ tự cứng nhắc cho mọi âm tiết, TelKey kết hợp bộ phân tích âm vị Tiếng Việt với từ điển cục bộ để:
- Tự động khôi phục/sửa dấu hợp lý khi gõ nhanh.
- Bảo toàn từ Tiếng Anh phổ biến và từ khóa kỹ thuật không bị biến dạng thành Tiếng Việt.
- Khi bạn nhấn **`Backspace`** để sửa một phần chữ đang gõ, **Companion thông minh** sẽ tự tái hợp lại phần âm tiết còn lại ngay lập tức thay vì làm mất dấu hoặc để lại ký tự lỗi.

### 5 Preset tình huống & *"Thi thoảng code"*
Trong cửa sổ Cài đặt, bạn có thể chọn nhanh **5 Preset tình huống** tùy theo công việc (gõ văn bản hành chính, chat nhanh hàng ngày, viết lách tự do, làm việc song ngữ, lập trình chuyên sâu) và bật thêm tùy chọn **"Thi thoảng code"**:
- Khi bật **"Thi thoảng code"**, TelKey tăng độ nhạy nhận diện thuật ngữ lập trình, camelCase, snake_case và tên biến, giúp bạn gõ bình luận Tiếng Việt xen lẫn tên hàm/từ khóa Tiếng Anh mà không cần tắt bộ gõ liên tục.

### 5 mức tần suất Chip Tab
Chip Tab là thẻ gợi ý nhỏ gọn hiển thị cạnh con trỏ khi có đề xuất sửa dấu hoặc hoàn thành từ. Bạn có thể chọn **5 mức tần suất** từ tắt/tối giản (chỉ hiện khi thực sự cần) đến chủ động gợi ý thường xuyên để tối ưu tốc độ gõ theo thói quen riêng.

---

## 5. Bảo vệ mật khẩu & Quyền riêng tư

- **Password Guard:** Tự động phát hiện ngữ cảnh nhập mật khẩu để không can thiệp vào chuỗi ký tự mật khẩu của bạn.
- **Zero-Network & Live Socket Monitor:** Xem hướng dẫn kiểm chứng chi tiết tại [`PRIVACY_VERIFICATION.md`](PRIVACY_VERIFICATION.md).

---
<sub>© 2026 HugoNguyenAn · TelKey™ — Proprietary Freeware ([`LICENSE.txt`](../LICENSE.txt)) · All Rights Reserved.</sub>
