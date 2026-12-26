# Quy trình AS-IS / TO-BE
## AS-IS (mô hình hóa từ đề bài, không phải khảo sát thật)
```mermaid
flowchart TD
 A[NV gặp sự cố] --> B[NV nhắn Zalo cho IT]
 B --> C[IT đọc tin, hỏi thêm]
 C --> D[IT tự phân loại và chia việc]
 D --> E[IT xử lý]
 E --> F[NV hỏi tiến độ qua Zalo]
 F --> G[IT phản hồi]
 G --> H[Không có hồ sơ tập trung để tổng hợp]
```
Điểm đau: trôi tin nhắn; không có mã, người phụ trách minh bạch; khó theo dõi SLA và tổng hợp.
## TO-BE đề xuất
```mermaid
flowchart TD
 A[NV đăng nhập M1] --> B[Tạo ticket M2]
 B --> C[AI đề xuất danh mục và ưu tiên M5]
 C --> D{AI có đủ tin cậy?}
 D -- Không --> E[QL phân loại thủ công M3]
 D -- Có --> F[QL xác nhận M3]
 E --> G[QL phân công IT M3]
 F --> G
 G --> H[IT cập nhật xử lý và theo dõi SLA M3]
 H --> I[Tra cứu KB M4 và tạo nháp AI M5]
 I --> J[IT duyệt hoặc tự viết phản hồi]
 J --> K[IT xác nhận đã giải quyết]
 K --> L{NV xác nhận?}
 L -- Chưa --> H
 L -- Có --> M[Đóng ticket M2]
 M --> N[Dashboard M4]
```
## Nghiên cứu đề xuất
Hỏi NV: báo lỗi thế nào, mất bao lâu, theo dõi thế nào? Hỏi IT: chia việc, lỗi thường gặp, cách sử dụng KB? Hỏi QL: SLA và cách đo? Ghi nhận câu trả lời thực tế sau phỏng vấn; không tự tạo bằng chứng khảo sát.
