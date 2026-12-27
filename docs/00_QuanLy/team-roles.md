# Phân vai và trách nhiệm – Nhóm 04

Theo phân công môn học (S01/S03), mỗi sinh viên sở hữu một vai trò chung và một module xuyên suốt phân tích, thiết kế, code, test. Vai trò dưới đây là vai trò nhóm sinh viên, không phải quyền của người sử dụng TicketFlow.

| Thành viên / MSSV | Vai trò chung | Module | Đầu ra BC1 | Đầu ra BC2 |
| --- | --- | --- | --- | --- |
| Đoàn Thị Minh Hiếu – 241121514216 | VT1 PM | M1 – Login, users, roles, nhóm hỗ trợ | Charter, kế hoạch 6 tuần, bảng công việc, phân vai, context, biên bản/decision log; 3 US M1 và prototype | Release Note, tiến độ plan/actual, traceability chung; FS/code/test M1 |
| Nguyễn Thị Thanh Huyền – 241121505113 | VT2 BA | M2 – Tạo/theo dõi yêu cầu | AS-IS/TO-BE, yêu cầu, business rules, chuẩn ID và US/AC M2, prototype M2 | Hoàn thiện yêu cầu; FS/code/test M2 |
| Nguyễn Thị Mỹ Lan – 241121514227 | VT3 UI/UX + Frontend | M3 – Phân công và SLA | Design System, prototype chung; US/AC/prototype M3 | UI tích hợp và FS/code/test M3 |
| Nguyễn Hồ Xuân Linh – 241121514229 | VT4 Backend + DevOps | M4 – KB/dashboard | Kiến trúc, ERD, API và khung Next.js/Supabase; US/AC/prototype M4 | Khởi tạo project, DB, auth dùng chung, deploy; FS/code/test M4 |
| Cao Tố Loan – 241121514231 | VT5 QA + AI Engineer | M5 – AI phân loại, ưu tiên, gợi ý trả lời | US/AC/prototype M5, xác định cách đánh giá AI, phối hợp rà AC | Test Plan/Cases/Report/Bug List, bộ đánh giá AI; FS/code/test M5 |

## Trách nhiệm và bàn giao

| Đầu ra | Chịu trách nhiệm chính | Phối hợp / đầu vào | Người sử dụng kết quả |
| --- | --- | --- | --- |
| Phạm vi, deadline, điểm kiểm soát | Hiếu | Cả nhóm; đề tài/lịch chính thức | Cả nhóm |
| REQ, BR, workflow | Huyền | Hiếu xác nhận M1; Lan M3; Linh M4; Loan M5 | Cả nhóm viết FS/AC |
| Mô hình quyền và nhóm M1 | Hiếu | Huyền đối chiếu BR; Linh xác nhận DB/auth; Lan xác nhận người được giao | M2–M5 |
| Giao diện và điều hướng chung | Lan | Prototype riêng từng người, thống nhất quyền | Cả nhóm tích hợp |
| Kiến trúc/DB/API/khởi tạo dự án | Linh | REQ/BR, hợp đồng dữ liệu từng module | Cả nhóm code không trùng nền tảng |
| Kiểm thử và tiêu chí AI | Loan | AC từng người, BR và KB | Hiếu tổng hợp, mọi người chạy test cá nhân |
| Nộp bài chung và kiểm soát phiên bản | Hiếu | Mỗi người tự nộp/bàn giao đúng thư mục | Giảng viên |

Hiếu điều phối và quản lý phạm vi; Huyền chuẩn hóa yêu cầu, Linh khởi tạo nền tảng, Lan hoàn thiện prototype chung, Loan điều phối kiểm thử. Hiếu chịu trách nhiệm kết nối, kiểm tra phạm vi và đóng gói bằng chứng. Mỗi thành viên tự kiểm tra sản phẩm và nhật ký AI của mình; PM chỉ xác nhận hoàn thành khi có đầu ra.

## Ranh giới trách nhiệm ở các tình huống liên module

| Tình huống | Chủ trì | Phối hợp | Tiêu chí xác nhận |
| --- | --- | --- | --- |
| QT muốn khóa kỹ thuật viên có ticket đang mở | Hiếu | Lan, Linh | Không để ticket đang mở không có người xử lý; chuyển trước, lưu lịch sử |
| NV mở lại yêu cầu | Huyền | Lan, Linh | IN_PROGRESS, giữ deadline và lịch sử; dashboard không tính đã giải quyết khi đang mở |
| QL xác nhận gợi ý AI | Lan | Loan, Huyền | QL xác nhận category/priority hợp lệ; AI không tự ghi |
| Thay đổi trạng thái KB | Linh | Loan | Draft không đến IT/AI, nguồn có ID/version |
| Nghiệm thu toàn luồng | Hiếu | Loan và các chủ module | Kịch bản kịch bản chính và ngoại lệ, không báo Pass nếu chưa chạy thực tế |

## Ma trận chịu trách nhiệm (RACI)

R = thực hiện; A = chịu trách nhiệm điều phối/chấp nhận đầu ra; C = phối hợp kiểm tra; I = nhận thông tin. R/A cùng người nếu họ sở hữu đầu ra.

| Đầu ra chung | Hiếu | Huyền | Lan | Linh | Loan |
| --- | --- | --- | --- | --- | --- |
| Charter, Context, kế hoạch, bảng công việc | R/A | C | C | C | C |
| AS-IS/TO-BE, REQ, BR | C | R/A | C | C | C |
| Design System và prototype chung | C | C | R/A | C | C |
| Kiến trúc, ERD, API, nền tảng dùng chung | C | C | C | R/A | C |
| Test Plan, AI design & AI eval | C | C | C | C | R/A |
| Kiểm tra truy vết, Release Note, nộp bài | R/A | C | C | C | C |
| Module M1 | R/A | C | C | C | C |
| Module M2 | C | R/A | C | C | C |
| Module M3 | C | C | R/A | C | C |
| Module M4 | C | C | C | R/A | C |
| Module M5 | C | C | C | C | R/A |
