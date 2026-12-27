# Test Plan
Phạm vi M1–M5: luồng chính, lỗi, biên, quyền và AI fallback; không kiểm thử tải production kỳ 1.
| Loại | Công cụ dự kiến | Tiêu chí |
|---|---|---|
| Prototype BC1 | Trình duyệt, checklist thủ công | Các luồng chính bấm được, trạng thái lỗi/rỗng |
| Unit BC2 | Vitest | 100% test nghiệp vụ thiết yếu đạt |
| Integration BC2 | Next.js Route Handlers, Supabase test | Quyền, CRUD, status, SLA và rollback đúng |
| E2E BC2 | Playwright | Luồng 5 module và fallback chạy được |
| AI BC2 | ≥20 tình huống thực tế có expected | ≥80% đúng cả category/priority, 100% fallback/không tự gửi |
Môi trường BC1 offline mock; BC2 database test riêng, secret server, dữ liệu giả. Mỗi AC có trường hợp đúng và sai; BC2 mỗi module ≥8 case có kết quả thật. Bug log: ID, bước, expected, actual, mức độ, owner, trạng thái. Không đánh dấu Pass nếu chưa chạy.
