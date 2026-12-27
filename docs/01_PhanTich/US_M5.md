# User Stories M5 – Cao Tố Loan

## US-M5-01 – AI phân loại
**Là QL, tôi muốn nhận đề xuất danh mục và mức ưu tiên từ AI, để giảm thao tác phân loại.**
Truy vết: REQ-M5-01; BR-10; UI-M5-01.

- AC1: **Given** Ticket mô tả mất mạng toàn phòng. **When** QL bấm đề xuất AI. **Then** Nhận Network/High cùng lý do, cần QL xác nhận.
- AC2: **Given** AI timeout quá 5 giây hoặc confidence <0,7. **When** Hệ thống yêu cầu AI phân loại. **Then** Báo cần duyệt tay, không tự phân công.

## US-M5-02 – AI gợi ý
**Là IT, tôi muốn nhận câu trả lời nháp dựa trên bài KB đã duyệt, để rút ngắn thời gian phản hồi.**
Truy vết: REQ-M5-02; BR-11; UI-M5-02.

- AC1: **Given** IT được giao ticket máy in và có KB-01 đã duyệt phù hợp. **When** IT bấm tạo nháp AI. **Then** Hiển thị nháp kèm KB-01, chưa có tin nhắn mới.
- AC2: **Given** Không có bài KB phù hợp hoặc AI lỗi. **When** IT bấm tạo nháp. **Then** Báo xử lý thủ công, không bịa nguồn.

## US-M5-03 – Duyệt AI
**Là IT, tôi muốn chỉnh sửa và xác nhận nháp AI trước khi gửi, để kiểm soát nội dung phản hồi.**
Truy vết: REQ-M5-03; BR-04; BR-11; UI-M5-03.

- AC1: **Given** IT được giao ticket và có nháp AI. **When** IT chỉnh nội dung rồi bấm Xác nhận gửi. **Then** Ghi tin nhắn đúng nội dung chỉnh sửa.
- AC2: **Given** IT hủy nháp hoặc không được giao ticket. **When** IT thử gửi nháp. **Then** Không có tin nhắn mới.

- AC3: **Given** Ticket đã CLOSED hoặc nguồn nháp không còn được duyệt. **When** IT gửi nháp. **Then** Không gửi, yêu cầu xử lý lại theo quyền và nguồn hợp lệ.
