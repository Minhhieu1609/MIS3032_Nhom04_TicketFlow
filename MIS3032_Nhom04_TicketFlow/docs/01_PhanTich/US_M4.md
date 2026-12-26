# User Stories M4 – Nguyễn Hồ Xuân Linh

## US-M4-01 – Quản lý kho kiến thức
**Là QL, tôi muốn tạo, chỉnh sửa và lưu bài kiến thức đã duyệt, để chuẩn hóa giải pháp.**
Truy vết: REQ-M4-01; BR-08; UI-M4-01.

- AC1: **Given** QL có quyền KB, tiêu đề và nội dung hợp lệ. **When** QL lưu bài và chọn Đã duyệt. **Then** Lưu bài, danh mục và thời gian cập nhật.
- AC2: **Given** QL nhập nội dung trống hoặc NV gửi yêu cầu chỉnh sửa. **When** Người dùng bấm Lưu. **Then** Từ chối và không thay đổi dữ liệu.

- AC3: **Given** Bài đã duyệt. **When** QL sửa nội dung. **Then** Bài về DRAFT và không xuất hiện trong kết quả IT/AI đến khi được duyệt lại.

## US-M4-02 – Tra cứu kho kiến thức
**Là IT, tôi muốn tìm kiếm bài kiến thức đã duyệt, để xử lý sự cố nhanh.**
Truy vết: REQ-M4-02; BR-08; UI-M4-02.

- AC1: **Given** Kho có bài đã duyệt về máy in và một bài nháp trùng từ khóa. **When** IT tìm máy in. **Then** Chỉ hiển thị bài đã duyệt.
- AC2: **Given** Không có bài khớp từ khóa. **When** IT tìm từ khóa không tồn tại. **Then** Hiện Không tìm thấy kết quả.

## US-M4-03 – Dashboard
**Là QL, tôi muốn xem dashboard theo trạng thái, danh mục và SLA, để đánh giá tải và kết quả xử lý.**
Truy vết: REQ-M4-03; BR-09; UI-M4-03.

- AC1: **Given** Có 10 ticket đã giải quyết có hạn, 8 ticket trong hạn. **When** QL mở Dashboard cho kỳ chứa 10 ticket. **Then** Tỷ lệ đúng hạn 80% và số đếm khớp.
- AC2: **Given** Kỳ lọc không có ticket đã giải quyết. **When** QL xem Dashboard. **Then** Tỷ lệ hiển thị Chưa có dữ liệu.

- AC3: **Given** Có ticket NEW, ASSIGNED, IN_PROGRESS, RESOLVED và CLOSED trong kỳ. **When** Lọc ngày tạo. **Then** Mỗi ticket được đếm một lần; mở = ba trạng thái đầu, chờ xác nhận = RESOLVED, hoàn tất = CLOSED.
