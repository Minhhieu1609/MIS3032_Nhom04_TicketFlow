# Kế hoạch 6 tuần – TicketFlow

Lịch căn cứ DOCX và Excel Plan Master. Hạn nội bộ là đề xuất quản lý, không phải hạn mới của thầy.

| Tuần | Thời gian | Mục tiêu | Đầu ra và điểm kiểm soát | Chủ trì |
| --- | --- | --- | --- | --- |
| 1 | 19–25/12 | Khởi động, xác định đầu vào | Đề tài, phân vai, repo, khung docs; draft Charter/context, danh sách vấn đề BA | Hiếu, Huyền |
| 2 | 26/12–01/01 | Hoàn thiện BC1 | 27/12 chốt draft phân tích; 28/12 US/AC; 29/12 thiết kế/prototype; 30/12 kiểm tra mối liên kết và minh chứng; 31/12 23:59 nộp | Cả nhóm |
| 3 | 02–08/01 | Báo cáo BC1 và chốt thay đổi | Báo cáo 02/01 13:35; ghi nhận góp ý; chuẩn hóa FS/REQ/BR; Linh khởi tạo Next.js/Supabase dùng chung | Hiếu, Linh |
| 4 | 09–15/01 | Xây dựng module | 09/01 nghỉ theo lịch học, tự kiểm tra tiến độ; auth, DB và giao diện chung; tích hợp M1–M5 theo hợp đồng | Cả nhóm |
| 5 | 16–22/01 | Tích hợp, kiểm thử và nộp BC2 | Test cá nhân ≥8, test tích hợp, AI eval, sửa bug, release, trace; 21/01 23:59 nộp | Loan, Linh, Hiếu |
| 6 | 23–30/01 | BC2, hoàn thiện và demo | BC2 23/01 13:35; sửa theo phản hồi; Demo Day 30/01 | Cả nhóm |

## Mốc chuẩn bị tuần 1 và tuần 2

| Ngày | Công việc quản lý | Kết quả/điều kiện bàn giao |
|---|---|---|
| 19/12 | Khởi động theo lịch môn học | Nắm đề tài, vai trò, mốc BC1/BC2 |
| 20–21/12 | Kế hoạch đọc yêu cầu và phân ranh module | Danh mục việc cần làm cho từng người |
| 22/12 | Chuẩn bị repository chung | Repo đã tạo; khung tài liệu và phân quyền truy cập |
| 23–25/12 | Kế hoạch chuẩn bị điều lệ, context, US và prototype | Tài liệu PM/M1 được soạn nháp; không coi là đã nghiệm thu |
| 26/12 | Chuẩn hóa baseline và giao việc | Bộ hồ sơ, quyền, workflow, SLA, Next.js/Supabase/OpenAI API |
| 27/12 | Rà chéo lần 1 (dự kiến 20:00) | REQ/BR khớp baseline; mỗi người triển khai độc lập theo module |

## Bàn giao BC1 (không phụ thuộc giờ online)

| Hạn nội bộ | Hiếu | Huyền | Lan | Linh | Loan |
| --- | --- | --- | --- | --- | --- |
| 27/12 | Bàn giao Charter và Context, rà quyền | AS-IS/TO-BE, mã REQ/BR dự thảo | Draft màn hình chung/luồng M3 | Khung Next.js/Supabase, ERD nháp | Test Plan nháp, hướng AI |
| 28/12 | 3 US/AC M1; rà quyền | US/AC M2, đối chiếu REQ/BR nhóm | US/AC M3 | US/AC M4 | US/AC M5, rà AC của cả nhóm |
| 29/12 | Prototype M1, trace sơ bộ, AI log | Mockup M2, phân tích | Mockup M3, Design System, ghép prototype | Mockup M4, ERD/API | Mockup M5, Test Plan, 10 tình huống AI mẫu |
| 30/12 | Rà hồ sơ & quyền nộp, báo cáo | Kiểm tra nghiệp vụ | Kiểm tra luồng/lỗi/rỗng | Kiểm tra ERD/API | Kiểm tra AC, kịch bản AI |
| 31/12 | Khóa hồ sơ lúc 18:00; nộp trước 23:59 | Xác nhận file cá nhân | Xác nhận file cá nhân | Xác nhận file cá nhân | Xác nhận file cá nhân |

Mỗi người có thể làm song song từ context: không đợi Huyền hoàn tất tất cả mới bắt đầu; các tài liệu trước khi xác nhận là bản nháp. Huyền cần bàn giao REQ/BR cơ sở sớm và mỗi người xác nhận nội dung liên module. Linh có thể làm kiến trúc/ERD/API nháp trước khi Lan hoàn chỉnh giao diện; điều kiện đóng task là đã kiểm tra hợp đồng dữ liệu từ context và bản BA. 30/12 dành rà chéo, không dồn tất cả việc sang ngày nộp.

## Điểm kiểm soát nghiệp vụ

Trước khi hoàn thiện prototype BC1, nhóm rà luồng kịch bản chính và ngoại lệ trong [project-context.md – mục 4 và 8](project-context.md). PM kiểm tra từng module có actor, input, output, rule và ngoại lệ; BA xác nhận ID; Linh/Lan kiểm tra hợp đồng dữ liệu và trạng thái; Loan kiểm tra tiêu chí. Nếu thiết kế lệch SLA, trạng thái hay quyền của context, sửa trước khi ghi Done. Khi thiết kế thay đổi, bổ sung Decision Log và cập nhật mọi file bị ảnh hưởng.

## Điều kiện qua mốc

- BC1: Charter đủ mục, bảng công việc có người phụ trách, 5 bộ US/AC và prototype, tài liệu vai trò, nhật ký AI cá nhân, hồ sơ đúng cấu trúc. Đối chiếu REQ/BR và quyền trước khi tổng hợp.
- Trước code: BA xác nhận quy tắc, Linh thiết lập project/DB/auth dùng chung; Lan thống nhất giao diện. Hiếu M1 phối hợp hợp đồng định danh/quyền.
- Trước BC2: chạy ứng dụng tích hợp, đối chiếu FS/AC/test; bug nghiêm trọng phải được xử lý hoặc công khai hạn chế. Không ghi pass nếu chưa chạy.
- Demo: dùng dữ liệu giả lập, tài khoản vai trò mẫu; có kịch bản chính và ngoại lệ.

## Theo dõi thực tế

| Mốc | Kế hoạch | Thực tế có căn cứ | Chênh lệch / xử lý |
| --- | --- | --- | --- |
| Repository | Tuần 1 | Repo đã tạo trong trao đổi trước | Kiểm tra quyền thành viên, cập nhật bảng công việc |
| Hồ sơ Hiếu/M1 | 30/12 | Bộ hồ sơ PM và bản nháp US/mockup M1 đã chuẩn bị | Cập nhật M1 theo BR-02/D11, kiểm tra prototype và đối chiếu BA |
| BC1 | 31/12 | Chưa xác nhận nộp | PM lưu link và giờ nộp sau khi nộp |
| BC2 | 21/01 | Chưa đến mốc | Cập nhật tại BC2 |
