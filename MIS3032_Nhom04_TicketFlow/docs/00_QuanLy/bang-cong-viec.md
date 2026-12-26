# Bảng công việc – TicketFlow

Bảng công việc chung lưu trong repository, cập nhật thủ công; nhóm không sử dụng GitHub Projects để phân công. Ngày bắt đầu theo kế hoạch: các module triển khai song song từ 26/12, không chờ hoàn tất module khác. Trạng thái là ghi nhận từ thông tin hiện có, không phải kết quả tự động.

| ID | Công việc | Phụ trách | Hạn nội bộ | Đầu ra / điều kiện Done | Phụ thuộc | Trạng thái ghi nhận |
| --- | --- | --- | --- | --- | --- | --- |
| PM-01 | Khởi tạo repo | Hiếu | 22/12 | Link truy cập được | — | Có repo |
| PM-02 | Charter, vai trò, context, kế hoạch | Hiếu | 26/12 | Đủ mục, nguồn & giả định rõ | Đề bài | Đã chuẩn bị, chờ Hiếu đưa lên repo |
| PM-06 | Phát hành baseline và đối chiếu REQ/BR | Hiếu + cả nhóm | 27/12 | Đối chiếu D02–D15, REQ/BR theo context | PM-02 | Baseline đã chuẩn bị để gửi nhóm |
| BA-01 | AS-IS/TO-BE, REQ/BR cơ sở | Huyền | 27/12 | Quy tắc/tác nhân, nguồn, ID đồng nhất | Đề bài | Kế hoạch – chưa ghi nhận bàn giao |
| M1-01 | US/AC, role matrix | Hiếu | 28/12 | 3 US, AC chính/ngoại lệ | BA-01 | Dự thảo |
| M2-01 | US/AC và prototype M2 | Huyền | 29/12 | Luồng gửi/theo dõi, trạng thái lỗi | BA-01 | Kế hoạch – chưa ghi nhận bàn giao |
| M3-01 | US/AC và prototype M3 | Lan | 29/12 | Phân công IT, SLA | BA-01, M1-01 | Kế hoạch – chưa ghi nhận bàn giao |
| M4-01 | US/AC và prototype M4 | Linh | 29/12 | KB/dashboard | BA-01 | Kế hoạch – chưa ghi nhận bàn giao |
| M5-01 | US/AC và prototype M5 | Loan | 29/12 | AI gợi ý, căn cứ, lỗi thiếu dữ liệu | BA-01, M4-01 | Kế hoạch – chưa ghi nhận bàn giao |
| UI-01 | Design System và ghép prototype | Lan | 29/12 | Điều hướng chung, trạng thái lỗi/rỗng | Các prototype | Kế hoạch – chưa ghi nhận bàn giao |
| ARCH-01 | Kiến trúc, ERD, API | Linh | 29/12 | Dữ liệu dùng chung, hợp đồng module | BA-01, M1-01 | Kế hoạch – chưa ghi nhận bàn giao |
| M1-02 | Prototype M1 | Hiếu | 29/12 | Login, role, user, nhóm có tương tác | M1-01, UI-01 | Dự thảo |
| QA-01 | Rà soát AC/thiết kế đánh giá AI | Loan | 30/12 | Liệt kê ca chính/ngoại lệ, nguồn KB | Các US | Kế hoạch – chưa ghi nhận bàn giao |
| PM-03 | Kiểm tra hồ sơ, trace, báo cáo | Hiếu | 30/12 | Bảng kiểm tất cả đầu ra và link | Tất cả | Kế hoạch – chưa ghi nhận bàn giao |
| TEAM-01 | Nhật ký AI, hiểu bài toán, báo cáo cá nhân | Mỗi thành viên | 30/12 | File cá nhân, minh chứng thật | Công việc cá nhân | Kế hoạch – chưa ghi nhận bàn giao |
| PM-04 | Nộp BC1 | Hiếu | 31/12 | Khóa hồ sơ 18:00, Drive đúng quyền, nộp trước 23:59 | PM-03 | Chưa nộp |
| DEV-01 | Khởi tạo nền tảng dùng chung | Linh | 08/01 | Repo, DB, auth dùng chung chạy thử | ARCH-01, góp ý BC1 | Kế hoạch |
| DEV-02 | FS, code và test M1–M5 | Chủ từng module | 15/01 | FS khớp AC, code tích hợp, ca test | DEV-01 | Kế hoạch |
| QA-02 | Test tổng hợp và AI eval | Loan | 19/01 | Kết quả thực tế, bug list | DEV-02 | Kế hoạch |
| PM-05 | Release, trace, nộp BC2 | Hiếu | 21/01 | Link chạy, tài liệu, minh chứng | QA-02 | Kế hoạch |

### Quy trình cập nhật bảng công việc

Khi bắt đầu, người phụ trách đặt In Progress; khi cần đầu vào chưa có, ghi “Blocked: [ID task/người phụ trách]” ở dòng công việc thay vì đợi không báo. Bản nháp vẫn có thể làm từ context; chỉ chuyển Done khi đã kiểm tra quy tắc chung. Link commit/file/prototype ở dòng công việc, người kiểm tra chéo phản hồi. PM rà bảng mỗi ngày; nếu trễ hạn 27/12 thì tiếp tục dùng baseline và đánh dấu bản nháp chưa kiểm tra, ưu tiên luồng chính, không thêm tính năng ngoài phạm vi.

Quy ước trạng thái: Todo = chưa làm; In Progress = đang thực hiện; Done = có file/commit/link và đã kiểm tra. Người phụ trách tự cập nhật, PM kiểm tra bằng chứng. Không chuyển Done chỉ vì có khung thư mục.

## Căn cứ kiểm tra tiến độ của PM

| Công việc | Minh chứng hiện có hoặc đầu ra cần kiểm tra |
|---|---|
| PM-01 | [Repository TicketFlow](https://github.com/Minhhieu1609/MIS3032_Nhom04_TicketFlow) |
| PM-02 / PM-06 | [Charter](project-charter.md), [Context](project-context.md), [Decision Log](decision-log.md), [Kế hoạch](ke-hoach.md); bản local đã chuẩn bị |
| BA-01 | 01_PhanTich – quy trình, requirements, business rules và user stories của nhóm |
| M1–M5 / UI-01 / ARCH-01 / QA-01 | Tài liệu và prototype theo vai trò/module trong 01_PhanTich, 02_ThietKe và 04_Test |
| TEAM-01 / PM-03 / PM-04 | Nhật ký AI, hiểu bài toán, báo cáo, hồ sơ Drive đúng quyền và minh chứng nộp |

Đường dẫn thư mục dự kiến không đồng nghĩa tệp đã được thành viên tải lên; PM kiểm tra file/commit trước khi chuyển Done.
