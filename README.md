# KEY SYSTEM – bản khởi đầu

## Chạy thử
1. Cài Node.js 20+ trên máy tính hoặc môi trường host hỗ trợ Node.
2. Giải nén ZIP, mở terminal trong thư mục dự án.
3. Chạy `npm install`.
4. Sao chép `.env.example` thành `.env`, đổi `JWT_SECRET` và `ADMIN_PASSWORD`.
5. Chạy `npm start`, mở `http://localhost:3000`.

## Có gì
- Admin đăng nhập, tạo key theo ngày/tuần/tháng/vĩnh viễn, gán user, giới hạn thiết bị.
- Khóa/mở khóa key, xem người dùng, đơn hàng và nhật ký.
- API xác thực key: `POST /api/validate` với JSON `{ "key":"KEY-...", "deviceId":"device-001" }`.
- Trang người dùng, tạo đơn hàng và xem key.
- Dữ liệu SQLite lưu trong `keys.sqlite`.

## Lưu ý quan trọng trước khi đưa lên Internet
Đây là bộ khung chạy thử, chưa phải hệ thống bán hàng production:
- Đăng nhập người dùng hiện chỉ là demo username; cần bổ sung mật khẩu băm, xác minh email, đặt lại mật khẩu và chống dò tài khoản.
- Thanh toán hiện tạo đơn pending; chưa kết nối VietQR/ngân hàng/cổng thanh toán. Chỉ duyệt đơn sau khi xác minh tiền thực nhận qua webhook có chữ ký.
- Cần HTTPS, sao lưu SQLite, đổi thông tin admin mặc định, giới hạn quyền, kiểm thử bảo mật và giám sát.
- Không nhúng admin secret hoặc JWT secret vào mã ứng dụng client.
