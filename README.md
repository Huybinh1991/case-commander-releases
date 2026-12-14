<p align="center"><img src="logo.png" width="140" alt="Logo CASE COMMANDER"></p>

# CASE COMMANDER – Bản cài đặt và cập nhật

Kho này **chỉ chứa bộ cài** của CASE COMMANDER (phần mềm Windows hỗ trợ quản lý vụ án, công việc, thời hạn, lịch công tác).
Kho **không** chứa mã nguồn, **không** chứa dữ liệu vụ án hay dữ liệu cá nhân nào.

## Cài lần đầu
1. Mở mục **Releases** (bên phải trang này) → chọn phiên bản mới nhất (**Latest**).
2. Tải file **`CaseCommander-<phiên bản>-Setup.exe`**.
3. Bấm đúp để cài. Bộ cài chưa có chữ ký số nên Windows có thể cảnh báo **"Windows protected your PC"** → bấm **More info** → **Run anyway**.
4. Cài theo người dùng (không cần quyền quản trị) vào `%LOCALAPPDATA%\Programs\CASE_COMMANDER`.

Kiểm tra file tải về không bị sửa đổi: so mã SHA-256 trong `SHA256SUMS.txt` với kết quả lệnh
`Get-FileHash .\CaseCommander-<phiên bản>-Setup.exe` (PowerShell).

## Bật nhận cập nhật trong ứng dụng
1. Vào **Cài đặt → Cập nhật phần mềm**.
2. **Kho GitHub (chủ / tên kho)**: nhập `Huybinh1991` / `case-commander-releases`.
3. Ô **Token chỉ-đọc**: **để trống** (kho công khai, không cần token).
4. Bấm **Lưu**, rồi **Kiểm tra cập nhật ngay**.

## Nguyên tắc cập nhật – NOTIFY & USER CONFIRM
- Ứng dụng chỉ **thông báo** khi có bản mới, kèm hai nút **CẬP NHẬT NGAY** / **ĐỂ SAU**.
- Chỉ tải và cài khi bạn bấm **CẬP NHẬT NGAY**: kiểm tra SHA-256 → sao lưu dữ liệu → hỏi trước khi đóng → thay chương trình → hỏi trước khi mở lại. Lỗi thì tự quay về bản cũ.
- **Không bao giờ** tự tải, tự cài, tự đóng ứng dụng, tự khởi động lại máy hay xóa dữ liệu.
- Dữ liệu (database, sao lưu, nhật ký) nằm ở `%LOCALAPPDATA%\CASE_COMMANDER` và **không** bị đụng tới khi cập nhật hoặc gỡ cài đặt.

## Quyền riêng tư
Xem [Chính sách quyền riêng tư](privacy.md) (Privacy Policy).
