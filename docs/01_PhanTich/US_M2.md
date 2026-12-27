# User Stories M2 – Nguyễn Thị Thanh Huyền

## US-M2-01 – Tạo ticket
**Là NV, tôi muốn tạo ticket mô tả sự cố, để gửi yêu cầu có mã theo dõi.**
Truy vết: REQ-M2-01; BR-03; UI-M2-01.

- AC1: **Given** NV đăng nhập và có tiêu đề ≥5, mô tả ≥10 ký tự. **When** NV bấm Gửi yêu cầu. **Then** Sinh mã duy nhất, lưu người tạo và trạng thái Mới.
- AC2: **Given** NV nhập tiêu đề 4 ký tự. **When** NV bấm Gửi yêu cầu. **Then** Hiển thị lỗi và không lưu ticket.

## US-M2-02 – Ticket của tôi
**Là NV, tôi muốn xem và lọc danh sách yêu cầu của mình, để theo dõi tiến độ.**
Truy vết: REQ-M2-02; BR-04; UI-M2-02.

- AC1: **Given** NV A có 2 ticket, NV B có 1 ticket. **When** NV A mở danh sách yêu cầu. **Then** Chỉ hiển thị 2 ticket của A và trạng thái tương ứng.
- AC2: **Given** NV lọc trạng thái không có ticket. **When** NV bấm Lọc. **Then** Hiển thị Không tìm thấy yêu cầu, không hiển thị ticket ngoài quyền.

## US-M2-03 – Chi tiết ticket
**Là NV, tôi muốn xem chi tiết, trao đổi và xác nhận kết quả, để đóng yêu cầu khi đã giải quyết.**
Truy vết: REQ-M2-03; BR-04; BR-05; UI-M2-03.

- AC1: **Given** Ticket của NV A đã giải quyết. **When** A mở chi tiết và xác nhận đóng. **Then** Trạng thái chuyển Đã đóng và ghi lịch sử.
- AC2: **Given** Ticket chưa giải quyết hoặc thuộc NV B. **When** NV A yêu cầu đóng. **Then** Từ chối, giữ nguyên trạng thái.

- AC3: **Given** Ticket của NV đang RESOLVED. **When** Nhập lý do mở lại. **Then** IN_PROGRESS, giữ hạn, xóa resolved_at hiện hành và ghi lịch sử.
- AC4: **Given** Ticket CLOSED. **When** NV cố gửi phản hồi hoặc mở lại. **Then** Từ chối và giữ dữ liệu.
