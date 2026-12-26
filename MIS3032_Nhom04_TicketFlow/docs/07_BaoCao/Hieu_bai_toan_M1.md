# Hiểu bài toán – Đoàn Thị Minh Hiếu – M1

Doanh nghiệp có 6 IT hỗ trợ 500 NV, dùng Zalo tiếp nhận sự cố. **Vấn đề module:** Không có quyền và nhóm rõ ràng.

**Phần giải quyết:** Đăng nhập, người dùng, phân quyền, nhóm hỗ trợ.

**Luồng:** Đăng nhập → quản lý tài khoản → gán vai trò → nhóm.

**Đo thành công (đề xuất, chưa đo):** 100% test sai quyền bị chặn.

Ví dụ: Tài khoản còn hoạt động, nhập đúng thông tin → vào trang tương ứng vai trò; Sai mật khẩu hoặc tài khoản bị khóa → báo lỗi, không tạo phiên.

**Thông tin cần xác nhận:** vai trò thực tế, loại sự cố, chính sách thời hạn, quyền người dùng. 
