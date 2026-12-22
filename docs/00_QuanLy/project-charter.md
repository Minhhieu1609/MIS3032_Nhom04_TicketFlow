# Project Charter – TicketFlow

| Mục | Nội dung |
| --- | --- |
| Tên dự án | TicketFlow – Hệ thống quản lý yêu cầu hỗ trợ IT |
| Khách hàng | Doanh nghiệp có 500 nhân viên và bộ phận IT gồm 6 người (bối cảnh đề tài) |
| Đại diện nghiệp vụ | Quản lý bộ phận IT |
| Nhóm thực hiện | Nhóm 04 – Đề tài 07 – MIS3032: Hiếu (PM), Huyền (BA), Lan (UI/UX), Linh (Backend), Loan (QA + AI) |
| Thời gian | 19/12/2026 – 30/01/2027 (6 tuần) |
| Phiên bản | 1.0 – 22/12/2026 |

## 1. Vấn đề

Bộ phận IT có 6 người phục vụ 500 nhân viên, tiếp nhận yêu cầu qua Zalo:

- Yêu cầu phân tán trong tin nhắn, khó theo dõi tiến độ và lịch sử xử lý.
- Khó phân công đúng người, xác định độ ưu tiên và giám sát thời hạn.
- Nhân viên phải hỏi lại IT để biết kết quả xử lý.
- Khó thống kê tình trạng ticket và tái sử dụng hướng dẫn xử lý sự cố.

## 2. Mục tiêu (đo khi nghiệm thu bản demo)

| Mã | Mục tiêu | Chỉ số | Đích |
| --- | --- | --- | --- |
| MT-01 | Quản lý yêu cầu tập trung | Ticket tạo thành công có mã, trạng thái và lịch sử | 100% |
| MT-02 | Gửi yêu cầu nhanh | Thời gian tạo một ticket hợp lệ | ≤ 60 giây |
| MT-03 | Giám sát SLA | Tỷ lệ trường hợp quá hạn được nhận diện đúng trong bộ test | 100% |
| MT-04 | Hỗ trợ phân loại bằng AI | Tỷ lệ phân loại đúng trên ít nhất 20 tình huống | ≥ 80% |

Đích trên là chỉ tiêu thiết kế, không phải số liệu khảo sát doanh nghiệp.

## 3. Phạm vi

**Trong phạm vi (v1.0):**

1. M1 – Đăng nhập, quản lý người dùng, phân quyền và nhóm hỗ trợ.
2. M2 – Tạo yêu cầu, xem danh sách, theo dõi và phản hồi ticket.
3. M3 – Phân công IT, cập nhật trạng thái, theo dõi SLA.
4. M4 – Quản lý kho kiến thức, tra cứu hướng dẫn, dashboard.
5. M5 – AI gợi ý danh mục, mức ưu tiên và câu trả lời từ kho kiến thức.

**Ngoài phạm vi:** Tích hợp Zalo thật, điều khiển thiết bị từ xa, quản lý tài sản, giám sát hạ tầng tự động.

## 4. Người dùng

| Vai trò | Thiết bị | Nhu cầu chính |
| --- | --- | --- |
| Nhân viên | Máy tính / điện thoại | Gửi yêu cầu, theo dõi và phản hồi |
| IT hỗ trợ | Máy tính | Tiếp nhận ticket được giao, xử lý, tìm hướng dẫn |
| Quản lý IT | Máy tính | Phân công, duyệt ưu tiên, theo dõi SLA, dashboard |
| Quản trị viên | Máy tính | Quản lý tài khoản, quyền và nhóm hỗ trợ |

## 5. Mốc thời gian

| Mốc | Ngày | Sản phẩm |
| --- | --- | --- |
| Khởi động | 19/12/2026 | Phân vai, đề tài |
| Hoàn thiện phân tích và thiết kế | 30/12/2026 | Charter, REQ, US, prototype, ERD, API, Test Plan |
| Nộp BC1 | 31/12/2026 – 23:59 | Bộ tài liệu BC1 |
| **Báo cáo lần 1** | 02/01/2027 | Điểm 1 + Điểm 2 |
| Báo cáo tiến độ | 09/01/2027 | Demo code |
| Hoàn thiện code | 15/01/2027 | Source code M1–M5 |
| Kiểm thử, deploy và nộp BC2 | 21/01/2027 – 23:59 | FS, Test Report, demo, Release Note |
| **Báo cáo lần 2** | 23/01/2027 | Điểm 3 |
| Demo Day | 30/01/2027 | Bản trình diễn |

## 6. Rủi ro

| Mã | Rủi ro | Khả năng | Ảnh hưởng | Cách giảm |
| --- | --- | --- | --- | --- |
| R-01 | Người dùng quen gửi yêu cầu qua Zalo | Cao | Trung bình | Form ticket đơn giản, ít thao tác |
| R-02 | AI phân loại hoặc gợi ý sai | Trung bình | Cao | IT/QL duyệt gợi ý; xử lý thủ công khi AI lỗi |
| R-03 | Truy cập sai quyền, lộ dữ liệu nội bộ | Trung bình | Cao | Kiểm quyền ở server, dùng dữ liệu demo |
| R-04 | Hết hạn mức API AI | Trung bình | Trung bình | Giới hạn lượt gọi, có phương án thủ công |
| R-05 | Trễ tiến độ hoặc lỗi tích hợp module | Cao | Cao | Chốt API sớm, review chéo, kiểm tra theo sprint |

## 7. Phê duyệt

| Vai trò | Người phụ trách |
| --- | --- |
| Đại diện nghiệp vụ | Quản lý IT (vai trò giả định trong đề tài) |
| Project Manager | Đoàn Thị Minh Hiếu |
