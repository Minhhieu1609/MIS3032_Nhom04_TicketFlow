# Project Context – TicketFlow

**Nhóm 04 · Đề tài 07 · MIS3032 · Đoàn Thị Minh Hiếu (PM)**



## 1. Doanh nghiệp

TicketFlow là hệ thống Helpdesk IT nội bộ. Theo đề bài, phòng IT có 6 người phục vụ 500 nhân viên; các yêu cầu gửi qua Zalo nên khó theo dõi. Hệ thống tập trung yêu cầu thành ticket có mã, người gửi, người xử lý, trạng thái, thời hạn và lịch sử.

Mô hình demo thống nhất: 1 quản lý IT và 5 kỹ thuật viên; một IT kiêm quản trị bằng tài khoản riêng. Không thêm nhân sự ngoài 6 người IT.

| Nhóm hỗ trợ | Thành viên mẫu | Chuyên môn |
|---|---|---|
| Hạ tầng | IT01, IT02 | Mạng |
| Thiết bị | IT03, IT04 | Phần cứng |
| Ứng dụng và tài khoản | IT02, IT05 | Phần mềm, tài khoản |

## 2. Người dùng

| Vai trò | Quyền hạn |
|---|---|
| NV – Nhân viên | Tạo, xem, trao đổi, xác nhận đóng hoặc mở lại ticket của mình |
| IT – Kỹ thuật viên | Xử lý ticket được giao, cập nhật tiến độ, ghi kết quả, tra cứu KB, duyệt nháp AI phản hồi |
| QL – Quản lý IT | Xem hàng đợi, xác nhận phân loại/ưu tiên, giao/chuyển IT, theo dõi SLA, quản lý KB và dashboard |
| QT – Quản trị viên | Cấp tài khoản, quản lý role, khóa/mở khóa và nhóm hỗ trợ; không mặc nhiên được đọc hoặc phân công ticket |

## 3. Thuật ngữ và phạm vi

| Thuật ngữ | Nghĩa |
|---|---|
| Ticket | Một yêu cầu hỗ trợ có mã duy nhất (VD: TF-000001) |
| Nhóm hỗ trợ | Tập hợp IT theo chuyên môn; một IT có thể thuộc nhiều nhóm |
| Assignee | IT chịu trách nhiệm xử lý ticket tại một thời điểm |
| Category | Danh mục sự cố: Network, Hardware, Software, Account, Other |
| Priority | Mức độ ưu tiên do QL xác nhận |
| SLA | Thời hạn xử lý theo mức ưu tiên |
| KB | Kho kiến thức, bài có trạng thái DRAFT/APPROVED |
| AI suggestion | Gợi ý phân loại/nháp phản hồi, chờ người có quyền xác nhận |

| Module | Phụ trách | Phạm vi |
|---|---|---|
| M1 | Hiếu | Đăng nhập, người dùng, phân quyền, nhóm hỗ trợ |
| M2 | Huyền | Tạo, theo dõi, trao đổi, đóng/mở lại ticket |
| M3 | Lan | Phân loại, phân công, xử lý, SLA |
| M4 | Linh | Kho kiến thức và dashboard |
| M5 | Loan | AI phân loại, đề xuất ưu tiên và nháp phản hồi từ KB |

Ngoài phạm vi bản đầu: tích hợp Zalo thật, quản lý tài sản, app mobile riêng, đăng ký công khai, tự động giao/xử lý bằng AI, lịch SLA theo ca và thông báo đa kênh.

## 4. Luồng nghiệp vụ và trạng thái

QT cấp tài khoản/nhóm → NV tạo ticket → QL xác nhận category/priority (AI tùy chọn) → QL giao IT → IT xử lý, tra KB/nháp AI nếu cần → IT ghi kết quả → NV xác nhận → QL theo dõi dashboard xuyên suốt.

| Trạng thái | Hành động đưa vào trạng thái |
|---|---|
| NEW – Mới | NV tạo ticket |
| ASSIGNED – Đã giao | QL xác nhận và giao IT hợp lệ |
| IN_PROGRESS – Đang xử lý | IT được giao bắt đầu |
| RESOLVED – Đã giải quyết | IT được giao ghi kết quả |
| CLOSED – Đã đóng | NV sở hữu xác nhận |

RESOLVED → IN_PROGRESS khi NV chưa hài lòng và nhập lý do. QL chuyển người lúc IN_PROGRESS → ASSIGNED. CLOSED chỉ đọc; sự cố tái diễn tạo phiếu mới. Không cho nhảy bước trái quyền.

## 5. Quy tắc nghiệp vụ dùng chung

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

## 6. Priority, SLA và thống kê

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

## 7. Dữ liệu chung và công nghệ

| Module chủ | Dữ liệu chia sẻ |
|---|---|
| M1 | User ID, role, active, group ID, thành viên |
| M2 | Ticket ID, creator, title, description, created_at, message |
| M3 | Category, priority, assignee, group, status, due_at, resolved_at, history |
| M4 | KB ID, nội dung, version, status; thống kê từ ticket |
| M5 | Gợi ý, mã KB nguồn, trạng thái duyệt |

Công nghệ: Next.js (App Router, TypeScript), Supabase (PostgreSQL và Auth email/mật khẩu). Frontend và API server dùng chung một project Next.js; API gọi dịch vụ AI từ server, không để key phía client. Tính năng AI BC2 dùng OpenAI API (mô hình GPT); Loan cấu hình API key phía server và chọn model phù hợp với quyền truy cập, không ghi key vào repo. Tài khoản ChatGPT dùng soạn tài liệu, còn ứng dụng gọi API riêng. Linh khởi tạo kiến trúc/ERD/API/auth chung trước khi code. Không tạo bảng user hoặc ticket riêng cho từng module; ID và quyền dùng thống nhất. Giao diện tiếng Việt, mã REQ/BR/US/UI/TC nhất quán, có trạng thái lỗi/rỗng.

## 8. Kịch bản demo chung

NV01 báo mất mạng cả phòng lúc 08:00 → QL xác nhận gợi ý Network/High → giao IT01 thuộc Hạ tầng → IT01 bắt đầu, xem KB-001 approved, kiểm tra nháp AI nếu cần → giải quyết 15:00 → NV01 đóng → QL xem kết quả đúng SLA. CA ngoại lệ: sai quyền, dữ liệu rỗng, IT khóa/sai nhóm, AI thiếu nguồn, ticket mở lại và dashboard rỗng.

## 9. Nguồn và giả định

- S01/S02: DOCX yêu cầu MIS3032 và Excel Plan Master, đề tài 07 (bối cảnh và 5 module).
- S03/S04: Excel Plan Master (thành viên, lịch và rubric); S05/S06: giáo trình và tài liệu tham khảo; S07: thiết kế nghiệp vụ TicketFlow; S08: repository dự án.
- F01/F02: quy mô và Zalo; F03/F04/F05: M1 nhóm/quyền, M3 phân công/SLA, M5 AI từ KB; F06/F07: vai trò thành viên và đầu ra BC1/BC2.

Các giả định áp dụng cho mô hình triển khai: A01/A02/A04 (4 role, cấp tài khoản và quyền); A03/A11 (nhóm, khóa IT); A05 (stack); A06/A09/A10 (trạng thái, mở lại, SLA); A07/A08 (dữ liệu demo và cơ cấu IT); A12 (duyệt KB). Các giá trị SLA và dữ liệu demo là giả định thiết kế.
