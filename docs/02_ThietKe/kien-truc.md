# Kiến trúc hệ thống – TicketFlow

```mermaid
flowchart LR
    NV[Nhân viên / IT / QL / QT] --> UI[Web Next.js TypeScript]
    UI --> API[Route Handlers - API server]
    API --> AUTH[Supabase Auth]
    API --> SVC[Ticket, SLA, KB và quyền]
    SVC --> DB[(Supabase PostgreSQL)]
    API --> AI[Dịch vụ AI phía server]
    AI --> DB
    AI --> GPT[OpenAI API]
```

| Thành phần | Trách nhiệm |
| --- | --- |
| Next.js App Router | Giao diện theo role; Route Handlers thực thi API |
| Supabase Auth | Đăng nhập email/mật khẩu, quản lý phiên |
| PostgreSQL | Users, nhóm, tickets, message, sự kiện, KB và gợi ý AI |
| Service nghiệp vụ | Xác thực quyền và sở hữu, chuyển trạng thái, tính SLA, giao dịch nguyên tử |
| OpenAI API | Phân loại và nháp phản hồi từ KB đã duyệt; con người xác nhận |

## Cấu trúc mã nguồn dự kiến

```text
src/
  app/            # Giao diện và api/
  components/     # UI dùng chung
  lib/            # Supabase, auth, nghiệp vụ, AI
supabase/         # Migration và dữ liệu seed
public/
tests/            # Unit, integration, e2e
docs/             # Hồ sơ dự án
.env.example
README.md
```

Secret chỉ ở server, kiểm tra quyền trong API và RLS, không dùng service key tại client. Dữ liệu demo tách riêng. Prototype BC1 chạy độc lập, không kết nối database/AI API.
