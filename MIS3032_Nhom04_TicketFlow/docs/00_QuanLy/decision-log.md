# Nhật ký quyết định

Ngày 26/12/2026 · Phụ trách: Đoàn Thị Minh Hiếu

| ID | Nội dung | Căn cứ / phương án thay thế | Ảnh hưởng | Trạng thái |
| --- | --- | --- | --- | --- |
| D01 | Dùng repository chung; theo dõi việc trong bang-cong-viec.md, không quản lý bằng GitHub Projects | S08 và lựa chọn của Hiếu | Tập trung version, tiến độ cập nhật thủ công | Áp dụng |
| D02 | Vai trò NV/IT/QL/QT, mỗi account một vai trò | A01/A04; so với gán nhiều quyền tùy biến, dễ kiểm thử hơn | US-M1-02, UI-M1-03, M2/M3/M4 | Áp dụng |
| D03 | Khóa tài khoản thay vì xóa | A02; giữ liên kết lịch sử ticket | US-M1-02, M2/M3, DB | Áp dụng |
| D04 | Nhóm tên duy nhất, ít nhất 1 IT hoạt động; chặn loại IT cuối | A03; tránh nhóm không thể phân công | US-M1-03, M3 và DB | Áp dụng |
| D05 | Next.js App Router/TypeScript + Supabase PostgreSQL/Auth; OpenAI API (mô hình GPT) gọi từ server | A05; chọn một stack chung thay vì mỗi người làm riêng | Kiến trúc, DB, auth, deploy | Áp dụng |
| D06 | AI gợi ý, người có thẩm quyền quyết định | F05; tránh AI tự thay đổi trạng thái/quyền | M3/M5, test AI | Áp dụng |
| D07 | Phân biệt SLA giả định với số liệu thật, không bịa khảo sát | S01/A06 | BR, mục tiêu, test | Áp dụng |
| D08 | Cơ cấu giả định 1 QL + 5 IT, 3 nhóm, QT tài khoản riêng của 1 IT | A08, đủ 6 người | Context, dữ liệu demo, M1/M3 | Áp dụng |
| D09 | 5 trạng thái, NV đóng/mở lại, chuyển IT không reset deadline | A09, lịch sử rõ | M2/M3/M4 | Áp dụng |
| D10 | SLA 4/8/24/48h, 24/7 từ created_at | A10, đơn giản hóa kiểm thử biên | M3/M4/M5 | Áp dụng |
| D11 | Bảo toàn người phụ trách trước khi khóa/đổi role/chuyển nhóm IT | A11 | M1/M3, ERD và prototype phải đồng bộ | Áp dụng, cập nhật prototype M1/M3 |
| D12 | KB chỉ được dùng cho IT/AI khi APPROVED; chỉnh sửa cần duyệt lại | A12 | M4/M5 | Áp dụng |
| D13 | Dashboard lọc created_at; tỷ lệ SLA chỉ RESOLVED/CLOSED có đủ mốc | BR-09, tránh trộn kỳ/mẫu số 0 | M3/M4 API, TC | Áp dụng |
| D14 | Form ticket giới hạn title 5–100, mô tả 10–1000; không cần ảnh bắt buộc | BR-03, chống phạm vi quá rộng | M2, M3/M5 input | Áp dụng |
| D15 | Dùng 1 bộ mã REQ/BR/US/UI/TC; các thành viên được làm nháp song song từ context | S01, yêu cầu truy vết | 01–07, bảng công việc | Áp dụng |
