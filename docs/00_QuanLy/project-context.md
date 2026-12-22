# project-context.md – Ngữ cảnh dự án cho AI

Sử dụng ngữ cảnh này khi phân tích, thiết kế, lập trình và hỏi AI về TicketFlow.

## Doanh nghiệp

Phòng IT gồm 6 người hỗ trợ 500 nhân viên. Yêu cầu hiện được gửi qua Zalo dẫn đến khó theo dõi, phân công, kiểm soát SLA và thống kê.

## Người dùng

- NV: tạo ticket, xem và trao đổi trên yêu cầu của mình.
- IT: xử lý ticket được giao, ghi kết quả, tra cứu kho kiến thức.
- QL: phân công nhóm/IT, duyệt ưu tiên, theo dõi SLA và dashboard.
- QT: quản lý tài khoản, phân quyền và nhóm hỗ trợ.

## Thuật ngữ

| Thuật ngữ | Nghĩa |
| --- | --- |
| Ticket | Một yêu cầu hỗ trợ IT có mã duy nhất |
| Nhóm hỗ trợ | Nhóm IT có chuyên môn xử lý yêu cầu |
| SLA | Thời hạn cam kết xử lý ticket |
| KB | Kho kiến thức gồm bài hướng dẫn đã duyệt |
| AI suggestion | Gợi ý danh mục, ưu tiên hoặc câu trả lời |

## Trạng thái ticket

Mới → Đã giao → Đang xử lý → Đã giải quyết → Đã đóng.

Nếu chưa đóng, nhân viên có thể yêu cầu mở lại ticket đã giải quyết.

## Quy tắc nghiệp vụ chính

| Mức ưu tiên | SLA đề xuất |
| --- | --- |
| Critical – Khẩn cấp | 4 giờ |
| High – Cao | 8 giờ |
| Medium – Trung bình | 24 giờ |
| Low – Thấp | 48 giờ |

SLA tính từ thời điểm tạo ticket. Quản lý duyệt ưu tiên; AI không tự phân công hoặc gửi phản hồi. IT chỉ sử dụng gợi ý từ KB đã duyệt và kiểm tra trước khi gửi.

## Công nghệ

Phương án dự kiến: React/Vite, FastAPI và PostgreSQL.

## Quy ước

Giao diện tiếng Việt; mã REQ, BR, US, UI và TC thống nhất giữa các module. API kiểm tra quyền tại server. Prototype và demo dùng dữ liệu giả định, không lưu secret trong GitHub.
