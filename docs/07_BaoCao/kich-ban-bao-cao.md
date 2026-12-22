# Kịch bản báo cáo lần 1 – TicketFlow

**Nhóm 04 – Đề tài 07 – MIS3032**  
**Ngày báo cáo:** 02/01/2027 | **Thời gian:** 13:35–14:05  
**Hạn nộp:** 31/12/2026 – 23:59 | Điểm 1 (10%) + Điểm 2 (30%)

## 1. Thứ tự trình bày

| Thời gian | Thành viên | Vai trò / Module |
| --- | --- | --- |
| 13:35–13:40 | Đoàn Thị Minh Hiếu | VT1 – PM / M1 |
| 13:40–13:45 | Nguyễn Thị Thanh Huyền | VT2 – BA / M2 |
| 13:45–13:50 | Nguyễn Thị Mỹ Lan | VT3 – UI/UX + Frontend / M3 |
| 13:50–13:55 | Nguyễn Hồ Xuân Linh | VT4 – Backend + DevOps / M4 |
| 13:55–14:00 | Cao Tố Loan | VT5 – QA + AI / M5 |
| 14:00–14:05 | Cả nhóm | Giảng viên hỏi đáp |

Mỗi thành viên trình bày 5 phút: **30 giây giới thiệu, 90 giây tài liệu vai trò, 150 giây prototype module, 30 giây trải nghiệm sử dụng AI.**

## 2. Kịch bản từng thành viên

### Đoàn Thị Minh Hiếu – VT1 / M1: Đăng nhập, người dùng, phân quyền, nhóm hỗ trợ

| Thời lượng | Mở tài liệu / màn hình | Nội dung trình bày |
| --- | --- | --- |
| 30 giây | Hiểu bài toán M1 | Giới thiệu vai trò PM, M1 và vấn đề phòng IT có 6 người phục vụ 500 nhân viên qua Zalo. M1 cung cấp nền tảng tài khoản, quyền và nhóm IT. |
| 90 giây | project-charter.md, ke-hoach.md, GitHub Projects | Nêu mục tiêu nghiệm thu, phạm vi, kế hoạch 6 tuần; mở thẻ công việc có người phụ trách và hạn. Giải thích lý do cần phân quyền và quản lý nhóm hỗ trợ. |
| 150 giây | US_M1.md, prototype M1 | Demo đăng nhập đúng/sai; quản trị viên tạo tài khoản, gán vai trò, xử lý email trùng; tạo nhóm IT, chọn thành viên và kiểm tra giới hạn quyền. Dẫn chiếu US/AC tương ứng. |
| 30 giây | AI Usage Log của Hiếu | AI viết nội dung quản lý, ban đầu kế hoạch và biên bản có mốc chưa đồng nhất; Hiếu đối chiếu và phân biệt hạn bàn giao nháp với hạn hoàn thiện. |

### Nguyễn Thị Thanh Huyền – VT2 / M2: Tạo và theo dõi yêu cầu

| Thời lượng | Mở tài liệu / màn hình | Nội dung trình bày |
| --- | --- | --- |
| 30 giây | Hiểu bài toán M2 | Giới thiệu BA; giải thích vấn đề yêu cầu qua Zalo khó theo dõi, nhân viên phải hỏi lại tiến độ. |
| 90 giây | quy-trinh-AS-IS-TO-BE.md, requirements.md, business-rules.md | Mở sơ đồ AS-IS/TO-BE (Mermaid), nêu bước bất tiện và cách xử lý mới; giải thích 1–2 REQ/BR có ví dụ cụ thể. |
| 150 giây | User Stories M2, prototype M2 | Demo tạo ticket, kiểm tra dữ liệu thiếu hoặc sai, xem danh sách ticket của mình, xem chi tiết và theo dõi trạng thái. Đối chiếu với AC, giải thích trường hợp danh sách rỗng. |
| 30 giây | AI Usage Log của Huyền | Chọn một lần AI đề xuất REQ/BR chưa phù hợp, chỉ ra nội dung sai và cách thực tế đã sửa. |

### Nguyễn Thị Mỹ Lan – VT3 / M3: Phân công và SLA

| Thời lượng | Mở tài liệu / màn hình | Nội dung trình bày |
| --- | --- | --- |
| 30 giây | Hiểu bài toán M3 | Giới thiệu vai trò UI/UX + Frontend; giải thích khó khăn khi phân công và theo dõi thời hạn xử lý. |
| 90 giây | design-system.md, prototype chung | Mở quy chuẩn màu, font, nút, form và bảng; giải thích lý do lựa chọn thiết kế và cách tổ chức luồng chính thống nhất giữa các module. |
| 150 giây | User Stories M3, prototype M3 | Demo quản lý phân công ticket cho IT phù hợp, IT cập nhật trạng thái; xem SLA, nhận biết sắp hạn/quá hạn. Minh họa trường hợp không chọn được người phù hợp hoặc thiếu dữ liệu theo AC. |
| 30 giây | AI Usage Log của Lan | Chọn một lần AI hỗ trợ thiết kế giao diện; nêu điểm thiếu hoặc sai và thay đổi đã thực hiện. |

### Nguyễn Hồ Xuân Linh – VT4 / M4: Kho kiến thức và dashboard

| Thời lượng | Mở tài liệu / màn hình | Nội dung trình bày |
| --- | --- | --- |
| 30 giây | Hiểu bài toán M4 | Giới thiệu Backend + DevOps; nêu vấn đề hướng dẫn xử lý sự cố chưa tập trung và khó tổng hợp tình trạng ticket. |
| 90 giây | kien-truc.md, ERD.md, API.md, GitHub Repository | Giải thích kiến trúc đã thống nhất, một quan hệ dữ liệu quan trọng; mở API có method, đường dẫn, input, output; giới thiệu khung dự án trên GitHub. |
| 150 giây | User Stories M4, prototype M4 | Demo quản lý bài kiến thức, tra cứu bài đã duyệt, lọc dashboard theo trạng thái hoặc SLA; minh họa trạng thái rỗng khi không có kết quả. |
| 30 giây | AI Usage Log của Linh | Chọn một lần AI hỗ trợ ERD, API hoặc kiến trúc; giải thích lỗi đã phát hiện và cách sửa để phù hợp nghiệp vụ. |

### Cao Tố Loan – VT5 / M5: AI phân loại, ưu tiên và gợi ý phản hồi

| Thời lượng | Mở tài liệu / màn hình | Nội dung trình bày |
| --- | --- | --- |
| 30 giây | Hiểu bài toán M5 | Giới thiệu QA + AI; giải thích AI giúp giảm thao tác phân loại và hỗ trợ IT soạn phản hồi. |
| 90 giây | test-plan.md, AI-design.md, bộ 10 tình huống mẫu | Trình bày phạm vi, loại test, môi trường, tiêu chí đạt; giải thích input, prompt, output mẫu, cách xử lý khi AI sai hoặc không tìm được dữ liệu KB. |
| 150 giây | User Stories M5, prototype M5 | Demo AI gợi ý danh mục và ưu tiên; quản lý xác nhận; IT xem câu trả lời nháp từ KB, chỉnh sửa rồi gửi; minh họa trường hợp AI lỗi hoặc thiếu dữ liệu và xử lý thủ công. |
| 30 giây | AI Usage Log của Loan | Chọn một lần AI đưa ra kết quả sai hoặc thiếu ràng buộc; trình bày cách phát hiện và chỉnh sửa dựa trên nghiệp vụ. |

## 3. Chuẩn bị hỏi đáp

- Hiếu: Tại sao cần phân quyền? Mục tiêu dự án đo như thế nào?
- Huyền: Luồng TO-BE khác AS-IS ở đâu? Một Business Rule được kiểm tra ra sao?
- Lan: Tại sao chọn cách hiển thị trạng thái và SLA? Prototype thể hiện lỗi/rỗng thế nào?
- Linh: Quan hệ các bảng phục vụ User Story nào? API kiểm quyền như thế nào?
- Loan: Nếu AI phân loại sai hoặc không có bài KB phù hợp, hệ thống xử lý ra sao?

Mỗi cá nhân mở sẵn tài liệu thật, User Stories/AC, prototype tương tác và AI Usage Log. Các tình huống demo và đường dẫn tài liệu trong kịch bản cần đối chiếu sản phẩm cuối trước ngày báo cáo; trải nghiệm AI của Huyền, Lan, Linh và Loan lấy từ nhật ký thực tế của từng người.
