# Business Rules – TicketFlow

| Mã | Quy tắc |
|---|---|
| BR-01 | Đăng nhập bằng email/mật khẩu do QT cấp; chỉ tài khoản active mới đăng nhập; kiểm tra role và quyền tại server. |
| BR-02 | Email/tên nhóm duy nhất; mỗi tài khoản một role; nhóm có ít nhất một IT active. Khóa thay vì xóa. Không loại IT cuối hoặc IT đang có ticket chưa giải quyết trước khi bố trí người/chuyển việc (D11). |
| BR-03 | Title 5–100, description 10–1000 ký tự sau trim. Tự sinh mã, lấy creator từ phiên, lưu thời điểm tạo. Sai dữ liệu không lưu. |
| BR-04 | NV chỉ xem phiếu của mình; IT chỉ xử lý phiếu được giao; QL điều phối; QT quản trị tài khoản/nhóm. |
| BR-05 | Chuyển trạng thái hợp lệ theo mục 4, kết quả xử lý và lý do mở lại không rỗng. |
| BR-06 | Mỗi ticket có một IT được giao; IT phải active và thuộc nhóm. QL chuyển người có lý do, giữ lịch sử và thời hạn. |
| BR-07 | Tính SLA theo mục 6; QL xác nhận priority, không reset hạn do giao/chuyển IT. |
| BR-08 | QL tạo/sửa/duyệt KB; IT và AI chỉ dùng APPROVED. Bài đã duyệt khi sửa cần duyệt lại. |
| BR-09 | Dashboard dùng dữ liệu ticket, lọc theo ngày tạo; công thức mục 6. |
| BR-10 | AI gợi ý category/priority và lý do; QL xác nhận hoặc chọn thủ công. |
| BR-11 | AI sinh nháp từ KB approved, kèm nguồn. IT được giao kiểm tra/sửa/hủy; chỉ gửi khi IT xác nhận. Thiếu nguồn hoặc AI lỗi → xử lý tay. |
| BR-12 | Lưu lịch sử thay đổi; không đưa dữ liệu cá nhân thật, mật khẩu hoặc API key lên repo/prompt. |


## Chi tiết SLA và thống kê


| Priority | Tiêu chí | SLA của mô hình |
|---|---|---:|
| Critical | Gián đoạn dịch vụ thiết yếu diện rộng, không có cách thay thế | 4h |
| High | Nhiều người/phòng ban không làm được việc | 8h |
| Medium | Một NV bị ảnh hưởng công việc | 24h |
| Low | Yêu cầu thông thường, ảnh hưởng thấp | 48h |

- NEW dùng Medium tạm. Deadline = created_at + SLA (24/7); QL đổi priority trước giải quyết thì tính lại từ created_at, có lý do.
- Còn >25%: đúng tiến độ; >0 đến 25%: sắp hạn; chưa giải quyết khi now ≥ due_at: quá hạn. RESOLVED/CLOSED đúng hạn nếu resolved_at ≤ due_at. Mở lại giữ deadline, xóa resolved_at hiện hành và giữ lịch sử.
- Dashboard lọc theo created_at, category, status; tổng đếm ticket duy nhất; mở = NEW + ASSIGNED + IN_PROGRESS, chờ xác nhận = RESOLVED, hoàn tất = CLOSED. Tỷ lệ đúng hạn = số phiếu RESOLVED/CLOSED đúng hạn / số phiếu RESOLVED/CLOSED có đủ mốc thời gian ×100%; mẫu số 0 → N/A.

Ví dụ: High tạo 08:00, hạn 16:00, 14:00 sắp hạn; giải quyết 15:00 đúng hạn.
