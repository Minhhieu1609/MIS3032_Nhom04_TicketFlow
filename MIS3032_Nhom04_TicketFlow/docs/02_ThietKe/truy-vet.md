# Ma trận truy vết dự kiến
| REQ | Story | BR | UI | API | Test dự kiến |
|---|---|---|---|---|---|
| REQ-M1-01 | US-M1-01 | BR-01 | UI-M1-01: Đăng nhập | POST /auth/login | TC-M1-01-A/B |
| REQ-M1-02 | US-M1-02 | BR-01; BR-02 | UI-M1-02: Người dùng | POST /users; PATCH /users/{id} | TC-M1-02-A/B |
| REQ-M1-03 | US-M1-03 | BR-02 | UI-M1-03: Nhóm hỗ trợ | POST /groups; PATCH /groups/{id} | TC-M1-03-A/B |
| REQ-M2-01 | US-M2-01 | BR-03 | UI-M2-01: Tạo ticket | POST /tickets | TC-M2-01-A/B |
| REQ-M2-02 | US-M2-02 | BR-04 | UI-M2-02: Ticket của tôi | GET /tickets | TC-M2-02-A/B |
| REQ-M2-03 | US-M2-03 | BR-04; BR-05 | UI-M2-03: Chi tiết ticket | GET /tickets/{id}; PATCH /tickets/{id}/close | TC-M2-03-A/B |
| REQ-M3-01 | US-M3-01 | BR-06 | UI-M3-01: Phân công | PATCH /tickets/{id}/assign | TC-M3-01-A/B |
| REQ-M3-02 | US-M3-02 | BR-05; BR-06 | UI-M3-02: Chi tiết xử lý | PATCH /tickets/{id}/status | TC-M3-02-A/B |
| REQ-M3-03 | US-M3-03 | BR-07 | UI-M3-03: SLA | GET /sla | TC-M3-03-A/B |
| REQ-M4-01 | US-M4-01 | BR-08 | UI-M4-01: Quản lý kho kiến thức | POST /kb; PATCH /kb/{id} | TC-M4-01-A/B |
| REQ-M4-02 | US-M4-02 | BR-08 | UI-M4-02: Tra cứu kho kiến thức | GET /kb | TC-M4-02-A/B |
| REQ-M4-03 | US-M4-03 | BR-09 | UI-M4-03: Dashboard | GET /dashboard | TC-M4-03-A/B |
| REQ-M5-01 | US-M5-01 | BR-10 | UI-M5-01: AI phân loại | POST /ai/tickets/{id}/classify; PATCH /tickets/{id}/triage | TC-M5-01-A/B |
| REQ-M5-02 | US-M5-02 | BR-11 | UI-M5-02: AI gợi ý | POST /ai/tickets/{id}/draft | TC-M5-02-A/B |
| REQ-M5-03 | US-M5-03 | BR-04; BR-11 | UI-M5-03: Duyệt AI | POST /ai/tickets/{id}/send | TC-M5-03-A/B |
