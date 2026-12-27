# User Stories M3 – Nguyễn Thị Mỹ Lan

## US-M3-01 – Phân công
**Là QL, tôi muốn phân công hoặc chuyển ticket cho kỹ thuật viên thuộc nhóm hỗ trợ, để đảm bảo có người chịu trách nhiệm.**
Truy vết: REQ-M3-01; BR-06; UI-M3-01.

- AC1: **Given** Ticket Mới, IT đang hoạt động thuộc nhóm Hạ tầng. **When** QL chọn nhóm và IT rồi bấm Phân công. **Then** Ghi group_id, assignee_id, trạng thái Đã giao và lịch sử.
- AC2: **Given** IT không thuộc nhóm hoặc đã khóa. **When** QL bấm Phân công. **Then** Từ chối, giữ nguyên phân công.

## US-M3-02 – Chi tiết xử lý
**Là IT, tôi muốn cập nhật tiến độ và ghi kết quả xử lý, để minh bạch tiến độ.**
Truy vết: REQ-M3-02; BR-05; BR-06; UI-M3-02.

- AC1: **Given** IT được giao ticket đang Đã giao. **When** IT bấm Bắt đầu rồi nhập kết quả và bấm Đã giải quyết. **Then** Lưu lần lượt Đang xử lý, Đã giải quyết, resolved_at và lịch sử.
- AC2: **Given** IT không được giao hoặc ticket Mới. **When** IT yêu cầu chuyển thẳng Đã giải quyết. **Then** Từ chối, giữ nguyên trạng thái.

## US-M3-03 – SLA
**Là QL, tôi muốn xem hạn SLA, cảnh báo và lọc ticket quá hạn, để ưu tiên xử lý đúng cam kết.**
Truy vết: REQ-M3-03; BR-07; UI-M3-03.

- AC1: **Given** Ticket High tạo 08:00, chưa giải quyết. **When** QL mở SLA lúc 14:00 cùng ngày. **Then** Hạn 16:00; hiển thị Sắp hạn.
- AC2: **Given** Ticket High tạo 08:00, chưa giải quyết. **When** QL mở SLA sau 16:00 cùng ngày. **Then** Hiển thị Quá hạn; ticket đã giải quyết trước hạn vẫn Đúng hạn.

- AC3: **Given** Ticket chưa giải quyết đang IN_PROGRESS. **When** QL chuyển IT hợp lệ có lý do. **Then** ASSIGNED, giữ deadline và lịch sử.
- AC4: **Given** Ticket tạo 08:00, Medium, QL đổi High có lý do. **When** Xác nhận. **Then** Hạn 16:00 cùng ngày; nếu chưa giải quyết tại 16:00 thì quá hạn.
