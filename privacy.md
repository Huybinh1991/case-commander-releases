---
title: Chính sách quyền riêng tư – CASE COMMANDER
---

# Chính sách quyền riêng tư – CASE COMMANDER

*Cập nhật: 14/12/2026 · English version below*

CASE COMMANDER là phần mềm chạy trên máy tính Windows của người dùng. Trang này mô tả cách ứng dụng xử lý dữ liệu, đặc biệt là dữ liệu từ tài khoản Google.

## 1. Dữ liệu được lưu ở đâu
- Mọi dữ liệu của ứng dụng (vụ án, công việc, lịch, cài đặt) được lưu **trên chính máy tính của người dùng**.
- Người phát triển **không có máy chủ** nhận dữ liệu của ứng dụng. Ứng dụng **không gửi** dữ liệu Google về cho người phát triển hay bên thứ ba nào.

## 2. Dữ liệu Google được dùng thế nào
Ứng dụng chỉ kết nối Google khi người dùng tự bấm **Kết nối tài khoản Google**, và chỉ xin những quyền người dùng chọn:
- **Email và tên tài khoản** (openid, email): để hiển thị tài khoản đã kết nối.
- **Google Calendar** (calendar.events, calendar.calendarlist.readonly): đọc danh sách lịch; tạo/cập nhật sự kiện cho lịch công tác người dùng bật đồng bộ. Mặc định nội dung gửi lên chỉ là **"Bận"**, không có tên vụ án hay công việc.
- **Gmail** (gmail.readonly, gmail.compose): chỉ **đọc** những email khớp bộ lọc người dùng chọn và **tạo bản nháp**. Ứng dụng **không có quyền gửi email**.

## 3. Mã đăng nhập
Mã đăng nhập (token) do Google cấp được **mã hóa** bằng Windows (DPAPI) và chỉ lưu trên máy người dùng. Ứng dụng không bao giờ thấy mật khẩu Google: người dùng chỉ nhập mật khẩu trên trang của Google.

## 4. Trợ lý AI
Mặc định AI chạy **trên máy** (không gửi dữ liệu ra ngoài). Chỉ khi người dùng tự bật AI trên mạng và xác nhận cho phép, nội dung mới được gửi đi – sau khi đã ẩn danh tên người, số điện thoại, email, số giấy tờ.

## 5. Chia sẻ dữ liệu
Ứng dụng **không bán, không chia sẻ** dữ liệu Google cho bất kỳ ai, và không dùng để quảng cáo. Việc sử dụng dữ liệu nhận từ Google API tuân thủ [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), bao gồm các yêu cầu Limited Use.

## 6. Thu hồi và xóa
- Trong ứng dụng: **Cài đặt → Kết nối và đồng bộ → Google → Ngắt kết nối** – mã đăng nhập bị xóa khỏi máy.
- Trên Google: <https://myaccount.google.com/permissions> → chọn CASE COMMANDER → Xóa quyền truy cập.
- Gỡ cài đặt ứng dụng không xóa dữ liệu trên máy; người dùng có thể tự xóa thư mục `%LOCALAPPDATA%\CASE_COMMANDER`.

## 7. Liên hệ
Gửi câu hỏi tại mục [Issues](https://github.com/Huybinh1991/case-commander-releases/issues) của trang này.

---

# Privacy Policy – CASE COMMANDER (English)

CASE COMMANDER is a Windows desktop application. All app data is stored **locally on the user's computer**; the developer operates **no server** that receives app data, and Google user data is **never sent** to the developer or any third party.

**Google data.** The app connects to Google only when the user clicks *Connect Google account*, requesting only the scopes the user selects: `openid`/`email` (show the connected account); Google Calendar `calendar.events` and `calendar.calendarlist.readonly` (list calendars; create/update events for schedules the user chooses to sync – by default only a "Busy" title); Gmail `gmail.readonly` and `gmail.compose` (read only messages matching user-chosen filters and create drafts – the app cannot send email).

**Tokens** are encrypted with Windows DPAPI and stored only on the user's computer. The app never sees the user's Google password.

**No sharing.** Google user data is not sold, shared, or used for advertising. CASE COMMANDER's use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

**Revocation.** Disconnect in the app (Settings → Connections → Google → Disconnect) or at <https://myaccount.google.com/permissions>.

**Contact:** [GitHub Issues](https://github.com/Huybinh1991/case-commander-releases/issues).
