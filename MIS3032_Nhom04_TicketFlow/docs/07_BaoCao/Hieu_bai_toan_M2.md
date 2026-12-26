# Hiểu bài toán – Nguyễn Thị Thanh Huyền – M2

Doanh nghiệp có 6 IT hỗ trợ 500 NV, dùng Zalo tiếp nhận sự cố. **Vấn đề module:** Tin nhắn rời rạc, không theo dõi được.

**Phần giải quyết:** Tạo và theo dõi yêu cầu.

**Luồng:** Tạo ticket → theo dõi → phản hồi → xác nhận đóng.

**Đo thành công (đề xuất, chưa đo):** Tạo ticket chuẩn ≤60 giây.

Ví dụ: Tiêu đề 5–100 ký tự và mô tả 10–1000 ký tự → tạo mã duy nhất, trạng thái Mới; Thiếu hoặc không hợp lệ → báo lỗi, không lưu.

**Thông tin cần xác nhận:** vai trò thực tế, loại sự cố, chính sách thời hạn, quyền người dùng. 
