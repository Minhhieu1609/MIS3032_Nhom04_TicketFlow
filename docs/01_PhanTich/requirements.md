# Requirements
| Mã | Yêu cầu chức năng | Ưu tiên | Module | Nguồn |
|---|---|---|---|---|
| REQ-M1-01 | Người dùng nội bộ có thể đăng nhập bằng tài khoản được cấp | Cao | M1 | Đề bài + đề xuất nghiệp vụ |
| REQ-M1-02 | QT có thể thêm, sửa và khóa tài khoản, gán vai trò | Cao | M1 | Đề bài + đề xuất nghiệp vụ |
| REQ-M1-03 | QT có thể tạo và sửa nhóm hỗ trợ, gán thành viên IT | Cao | M1 | Đề bài + đề xuất nghiệp vụ |
| REQ-M2-01 | NV có thể tạo ticket mô tả sự cố | Cao | M2 | Đề bài + đề xuất nghiệp vụ |
| REQ-M2-02 | NV có thể xem và lọc danh sách yêu cầu của mình | Cao | M2 | Đề bài + đề xuất nghiệp vụ |
| REQ-M2-03 | NV có thể xem chi tiết, trao đổi và xác nhận kết quả | Cao | M2 | Đề bài + đề xuất nghiệp vụ |
| REQ-M3-01 | QL có thể phân công hoặc chuyển ticket cho kỹ thuật viên thuộc nhóm hỗ trợ | Cao | M3 | Đề bài + đề xuất nghiệp vụ |
| REQ-M3-02 | IT có thể cập nhật tiến độ và ghi kết quả xử lý | Cao | M3 | Đề bài + đề xuất nghiệp vụ |
| REQ-M3-03 | QL có thể xem hạn SLA, cảnh báo và lọc ticket quá hạn | Cao | M3 | Đề bài + đề xuất nghiệp vụ |
| REQ-M4-01 | QL có thể tạo, chỉnh sửa và lưu nháp và duyệt bài kiến thức | Cao | M4 | Đề bài + đề xuất nghiệp vụ |
| REQ-M4-02 | IT có thể tìm kiếm bài kiến thức đã duyệt | Cao | M4 | Đề bài + đề xuất nghiệp vụ |
| REQ-M4-03 | QL có thể xem dashboard theo trạng thái, danh mục và SLA | Cao | M4 | Đề bài + đề xuất nghiệp vụ |
| REQ-M5-01 | QL có thể nhận đề xuất danh mục và mức ưu tiên từ AI | Cao | M5 | Đề bài + đề xuất nghiệp vụ |
| REQ-M5-02 | IT có thể nhận câu trả lời nháp dựa trên bài KB đã duyệt | Cao | M5 | Đề bài + đề xuất nghiệp vụ |
| REQ-M5-03 | IT có thể chỉnh sửa và xác nhận nháp AI trước khi gửi | Cao | M5 | Đề bài + đề xuất nghiệp vụ |
## Phi chức năng
| Mã | Nội dung | Kiểm tra |
|---|---|---|
| NFR-01 | Tạo ticket chuẩn ≤ 60 giây | Đo thử khi demo |
| NFR-02 | Giao diện tiếng Việt, responsive, trạng thái lỗi/rỗng | Test UI |
| NFR-03 | Phân quyền server theo vai trò và sở hữu; mật khẩu băm, secret server | Test 401/403 |
| NFR-04 | AI timeout 5 giây, fallback thủ công | Test lỗi giả lập |
| NFR-05 | Log thay đổi phân công, trạng thái, mức ưu tiên | Test lịch sử |
| NFR-06 | Không dùng dữ liệu thật/secret trong prototype | Review |
