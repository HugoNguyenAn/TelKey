# Kiểm chứng 100% Offline & Quyền riêng tư (TelKey™ v3.1.4)

> [!WARNING]
> **Chỉ tải bản gốc chính thức tại [`github.com/HugoNguyenAn/TelKey/releases`](https://github.com/HugoNguyenAn/TelKey/releases).** TelKey™ **KHÔNG** có website tải riêng ở bất cứ đâu. Báo cáo trang giả mạo tại **[Fake Site Report](https://github.com/HugoNguyenAn/TelKey/issues/new?template=fake-site-report.yml)** · Xem **[`FAKE_SITE_PROTOCOL.md`](FAKE_SITE_PROTOCOL.md)**.

Vì TelKey sử dụng cơ chế hook bàn phím ở mức hệ thống (`WH_KEYBOARD_LL`) để hỗ trợ gõ Tiếng Việt trên mọi ứng dụng Windows, việc minh bạch và cho phép người dùng **tự kiểm chứng hoàn toàn độc lập** rằng phần mềm không gửi phím gõ ra Internet là ưu tiên hàng đầu.

Tài liệu này hướng dẫn bạn 4 cách tự kiểm tra trực tiếp trên máy của mình.

---

## 1. Kiểm tra trực tiếp trong app: Live Socket Monitor & Zero-Network

Ngay trong cửa sổ **Cài đặt TelKey**, mở tab **Thông tin & Riêng tư**:

1. **Live Socket Monitor:** Hiển thị danh sách kết nối TCP/UDP đang mở của tiến trình `TelKey.exe` theo thời gian thực. Ở trạng thái sử dụng bình thường, danh sách kết nối mạng ra ngoài luôn trống (**0 kết nối**).
2. **Công tắc Zero-Network:** Bật công tắc này để khóa cứng mọi tác vụ mạng ở cấp ứng dụng (kể cả kiểm tra phiên bản mới từ GitHub Releases). Khi **Zero-Network** đang bật, TelKey vận hành như một tiến trình thuần túy không bao giờ khởi tạo yêu cầu mạng.
3. **Password Guard:** Luôn được bật để tự động nhả bộ gõ khi bạn nhập liệu vào trường mật khẩu.

---

## 2. Tự kiểm chứng bằng Windows Resource Monitor (`resmon`)

Bạn có thể dùng công cụ có sẵn của Windows để giám sát `TelKey.exe` trong lúc gõ văn bản:

1. Nhấn **`Win + R`**, gõ `resmon` rồi nhấn **Enter**.
2. Chọn tab **Network** (Mạng).
3. Ở mục **Processes with Network Activity** và **TCP Connections**, tìm `TelKey.exe`.
4. Gõ thử liên tục trong Notepad, Word, trình duyệt hoặc bất kỳ ứng dụng nào: bạn sẽ thấy `TelKey.exe` **không phát sinh lưu lượng gửi/nhận mạng** (`0 B/sec`).

---

## 3. Tự kiểm chứng bằng `netstat` và Windows Firewall

### Kiểm tra bằng PowerShell / Command Prompt
Lấy PID của `TelKey.exe` và kiểm tra socket đang mở:

```powershell
$p = Get-Process TelKey -ErrorAction SilentlyContinue
if ($p) {
    netstat -ano | Select-String ("\s+" + $p.Id + "$")
}
```

Kết quả bình thường: **không có bất kỳ kết nối `ESTABLISHED` hay `SYN_SENT` nào ra địa chỉ IP bên ngoài**.

### Chặn hẳn mạng Outbound bằng Windows Firewall (Khuyên thử)
Bạn có thể tạo quy tắc chặn 100% kết nối ra ngoài cho `TelKey.exe` trong **Windows Defender Firewall** (hoặc chạy PowerShell với quyền Admin):

```powershell
New-NetFirewallRule -DisplayName "TelKey Block Outbound Test" `
  -Direction Outbound `
  -Program "$env:LOCALAPPDATA\Programs\TelKey\TelKey.exe" `
  -Action Block
```

Sau khi chặn 100% mạng:
- Bộ gõ Tiếng Việt, Telex giản lược, Preset, Chip Tab và từ điển cá nhân **vẫn hoạt động đầy đủ 100%** vì mọi xử lý đều diễn ra cục bộ trên RAM/ổ cứng máy bạn.

---

## 4. Kiểm tra tính toàn vẹn tệp bằng SHA-256

Trước khi chạy bộ cài đặt hoặc bản Portable tải từ [GitHub Releases](https://github.com/HugoNguyenAn/TelKey/releases/latest), hãy đối chiếu mã băm SHA-256 của tệp bạn tải về với tệp **`SHA256SUMS.txt`** đi kèm trên trang Release:

```powershell
Get-FileHash .\TelKeySetup-v3.1.4.exe -Algorithm SHA256
```

So sánh chuỗi `Hash` in ra với giá trị tương ứng trong `SHA256SUMS.txt`. Nếu khớp 100%, tệp bạn đang giữ giống hệt bản đóng gói gốc và chưa từng bị chỉnh sửa trên đường truyền.

---
<sub>© 2026 HugoNguyenAn · TelKey™ — Proprietary Freeware ([`LICENSE.txt`](../LICENSE.txt)) · All Rights Reserved.</sub>
