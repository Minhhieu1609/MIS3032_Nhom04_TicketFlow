# REST API – hợp đồng dự kiến BC2
| Method / path | Input | Output | Quyền | Lỗi |
|---|---|---|---|---|
| POST /auth/login | email,password | session,user | public | 400,401 |
| POST /auth/logout | — | ok | auth | 401 |
| GET /users | — | User[] | QT | 401,403 |
| POST /users | email,name,role,password | User | QT | 400,409,403 |
| PATCH /users/{id} | name,role,active | User | QT | 400,404,403 |
| GET /groups | — | Group[] | QT,QL | 401,403 |
| POST /groups | name,members[] | Group | QT | 400,409,403 |
| PATCH /groups/{id} | name,members[],active | Group | QT | 400,404,403 |
| POST /tickets | title,description | Ticket | NV | 400,401,403 |
| GET /tickets | status,category,query | Ticket[] scoped | NV,IT,QL | 401,403 |
| GET /tickets/{id} | — | Ticket,events,messages | scoped | 401,403,404 |
| POST /tickets/{id}/messages | body | Message | owner/assigned IT | 400,403,404 |
| PATCH /tickets/{id}/close | — | Ticket | owner | 403,409,404 |
| PATCH /tickets/{id}/reopen | reason | Ticket | owner | 400,403,409 |
| PATCH /tickets/{id}/assign | group_id,assignee_id,reason | Ticket | QL | 400,403,404,409 |
| PATCH /tickets/{id}/status | status,result | Ticket | assigned IT | 400,403,409 |
| PATCH /tickets/{id}/triage | category,priority,reason | Ticket | QL | 400,403,404 |
| GET /sla | filter | SLA tickets | QL | 403 |
| GET /kb | query,category | Article[] | IT,QL | 403 |
| POST /kb | title,body,category,status | Article | QL | 400,403 |
| PATCH /kb/{id} | title,body,category | Article | QL | 400,403,404 |
| GET /dashboard | from,to,status,category | counts,rate | QL | 400,403 |
| POST /ai/tickets/{id}/classify | — | suggestion | QL | 403,404; lỗi AI trả fallback |
| POST /ai/tickets/{id}/draft | — | draft,sources,status | assigned IT | 403,404; lỗi AI trả fallback |
| POST /ai/tickets/{id}/send | suggestion_id,edited_text | Message | assigned IT | 400,403,409 |
API đặt dưới /api. PATCH /kb/{id}/approve (QL) duyệt lại bài; cập nhật nội dung chuyển DRAFT. Lỗi JSON {error: {code, message}}; xác thực và phân quyền phía server. Các endpoint là thiết kế, chưa triển khai.
