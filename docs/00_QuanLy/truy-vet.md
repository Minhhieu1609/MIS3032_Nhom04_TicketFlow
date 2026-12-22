# Bảng truy vết REQ → User Story → Màn hình/API → Test

Người phụ trách: Đoàn Thị Minh Hiếu (PM). Bản thiết kế sơ bộ dựa trên REQ và User Stories dự thảo; hoàn thiện test và kết quả ở BC2.

| REQ | User Story | Màn hình / API | Business Rule | Test case dự kiến | Kết quả |
| --- | --- | --- | --- | --- | --- |
| REQ-M1-01 | US-M1-01 | UI-M1-01: Đăng nhập; POST /auth/login | BR-01 | TC-M1-01-A/B | — |
| REQ-M1-02 | US-M1-02 | UI-M1-02 Người dùng, UI-M1-03 Phân quyền; POST /users; PATCH /users/{id} | BR-01; BR-02 | TC-M1-02-A/B | — |
| REQ-M1-03 | US-M1-03 | UI-M1-04 Nhóm hỗ trợ; POST /groups; PATCH /groups/{id} | BR-02 | TC-M1-03-A/B | — |
| REQ-M2-01 | US-M2-01 | UI-M2-01: Tạo ticket; POST /tickets | BR-03 | TC-M2-01-A/B | — |
| REQ-M2-02 | US-M2-02 | UI-M2-02: Ticket của tôi; GET /tickets | BR-04 | TC-M2-02-A/B | — |
| REQ-M2-03 | US-M2-03 | UI-M2-03: Chi tiết ticket; GET /tickets/{id}; PATCH /tickets/{id}/close | BR-04; BR-05 | TC-M2-03-A/B | — |
| REQ-M3-01 | US-M3-01 | UI-M3-01: Phân công; PATCH /tickets/{id}/assign | BR-06 | TC-M3-01-A/B | — |
| REQ-M3-02 | US-M3-02 | UI-M3-02: Chi tiết xử lý; PATCH /tickets/{id}/status | BR-05; BR-06 | TC-M3-02-A/B | — |
| REQ-M3-03 | US-M3-03 | UI-M3-03: SLA; GET /sla | BR-07 | TC-M3-03-A/B | — |
| REQ-M4-01 | US-M4-01 | UI-M4-01: Quản lý kho kiến thức; POST /kb; PATCH /kb/{id} | BR-08 | TC-M4-01-A/B | — |
| REQ-M4-02 | US-M4-02 | UI-M4-02: Tra cứu kho kiến thức; GET /kb | BR-08 | TC-M4-02-A/B | — |
| REQ-M4-03 | US-M4-03 | UI-M4-03: Dashboard; GET /dashboard | BR-09 | TC-M4-03-A/B | — |
| REQ-M5-01 | US-M5-01 | UI-M5-01: AI phân loại; POST /ai/tickets/{id}/classify; PATCH /tickets/{id}/triage | BR-10 | TC-M5-01-A/B | — |
| REQ-M5-02 | US-M5-02 | UI-M5-02: AI gợi ý; POST /ai/tickets/{id}/draft | BR-11 | TC-M5-02-A/B | — |
| REQ-M5-03 | US-M5-03 | UI-M5-03: Duyệt AI; POST /ai/tickets/{id}/send | BR-04; BR-11 | TC-M5-03-A/B | — |
