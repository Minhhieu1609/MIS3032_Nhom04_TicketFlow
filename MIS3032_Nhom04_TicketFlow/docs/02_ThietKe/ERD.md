# ERD – bản thiết kế PostgreSQL
```mermaid
erDiagram
 USER ||--o{ GROUP_MEMBER : joins
 SUPPORT_GROUP ||--o{ GROUP_MEMBER : has
 USER ||--o{ TICKET : requests
 USER ||--o{ TICKET : assigned_to
 SUPPORT_GROUP ||--o{ TICKET : owns
 TICKET ||--o{ MESSAGE : contains
 USER ||--o{ MESSAGE : sends
 TICKET ||--o{ TICKET_EVENT : logs
 USER ||--o{ TICKET_EVENT : acts
 USER ||--o{ KB_ARTICLE : authors
 TICKET ||--o{ AI_SUGGESTION : receives
 AI_SUGGESTION ||--o{ AI_SOURCE : cites
 KB_ARTICLE ||--o{ AI_SOURCE : appears_in
```
| Bảng | Trường chính và ràng buộc |
|---|---|
| USER | id PK, email UNIQUE, name, auth_user_id UNIQUE tham chiếu Auth, role ENUM NV/IT/QL/QT, active |
| SUPPORT_GROUP | id PK, name UNIQUE, active |
| GROUP_MEMBER | group_id FK, user_id FK, PK ghép; role IT |
| TICKET | id PK, code UNIQUE, requester_id FK, group_id FK nullable, assignee_id FK nullable, title, description, category, priority, status, created_at, due_at, resolved_at |
| MESSAGE | id PK, ticket_id FK, sender_id FK, body, created_at |
| TICKET_EVENT | id PK, ticket_id FK, actor_id FK, action, old_value, new_value, created_at |
| KB_ARTICLE | id PK, author_id FK, title, body, category, status DRAFT/APPROVED, version, updated_at |
| AI_SUGGESTION | id PK, ticket_id FK, kind, category, priority, confidence, reason, draft, status, created_at |
| AI_SOURCE | suggestion_id FK, article_id FK, article_version, PK ghép |
Quyền và valid transition phải kiểm tra phía service; danh mục và trạng thái theo BR. Không chứa dữ liệu thật.

- Email và tên nhóm chuẩn hóa để UNIQUE; khóa thay vì xóa user.
- Kiểm tra IT active và thuộc nhóm; khóa/đổi role/xóa membership trong transaction khi không còn ticket mở và không làm nhóm rỗng.
- TICKET_EVENT lưu lý do, giá trị trước/sau; khi mở lại xóa resolved_at hiện hành, không xóa sự kiện.
- AI_SUGGESTION lưu trạng thái PENDING/SENT/CANCELLED/FALLBACK, nguồn và phiên bản KB; kiểm tra lại quyền và nguồn khi gửi.
