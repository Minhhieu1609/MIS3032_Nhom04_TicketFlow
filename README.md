# MIS3032 – Nhóm 04 – TicketFlow
Đề tài 7 – Helpdesk IT: 6 nhân viên IT hỗ trợ 500 nhân viên; yêu cầu qua Zalo khó theo dõi.

ĐÂY LÀ BỘ KHUNG THƯ MỤC CHUNG, CHƯA PHẢI HỒ SƠ HOÀN CHỈNH HAY MÃ NGUỒN CHẠY ĐƯỢC.

## 1. Hồ sơ bắt buộc trong docs/ (mục 5 tài liệu môn học; GitHub theo mẫu WashGo)
| Thư mục | Sản phẩm |
|---|---|
| docs/00_QuanLy | team-roles, project-charter, project-context, ke-hoach 6 tuần, bien-ban-hop, decision-log, link bảng công việc; BC2 có bảng truy vết và tổng kết tiến độ |
| docs/01_PhanTich | AS-IS/TO-BE, REQ, BR, US/AC |
| docs/02_ThietKe | mockup, prototype-link, design-system, ERD, API; thiết kế AI |
| docs/03_FS | FS_M1–FS_M5 (BC2) |
| docs/04_Test | test-plan, test-cases (Google Sheet), test-report, bug-list, đánh giá AI |
| docs/05_Release | release-note, README, demo-URL, User Guide |
| docs/06_AI_Log | AI_Usage_Log của từng thành viên |
| docs/07_BaoCao | slide BC1, slide BC2, trang Hiểu bài toán của 5 thành viên |

## 2. Vai trò và module
- Minh Hiếu – PM – M1: đăng nhập, người dùng, phân quyền, nhóm hỗ trợ.
- Thanh Huyền – BA – M2: tạo và theo dõi yêu cầu.
- Mỹ Lan – UI/UX – M3: phân công và SLA.
- Xuân Linh – Backend + DevOps – M4: kho kiến thức và dashboard.
- Tố Loan – QA + AI – M5: phân loại, ưu tiên và gợi ý câu trả lời từ kho kiến thức.

## 3. Checklist BC1 (23:59 31/12/2026; báo cáo 02/01/2027)
- [ ] PM: Charter có mục tiêu đo được, người dùng, vấn đề, phạm vi, rủi ro; kế hoạch 6 tuần; bảng công việc có người phụ trách và hạn.
- [ ] BA: AS-IS/TO-BE (Mermaid), REQ, BR.
- [ ] UI/UX: prototype bấm được, link và design system v1.
- [ ] Backend: ERD, danh sách API (method, đường dẫn, input, output), repo có khung dự án.
- [ ] QA + AI: Test Plan, thiết kế AI (input, prompt, output mẫu, xử lý AI sai); 10 tình huống thử AI.
- [ ] Mỗi người: 2–4 US/module, >=2 AC Given/When/Then mỗi US; mockup bấm được có lỗi/rỗng; 1 trang Hiểu bài toán; AI Usage Log v1 ít nhất 3 dòng.

## 4. Checklist BC2 (23:59 21/01/2027; báo cáo 23/01/2027)
- [ ] PM: Release Note v1.0, bảng truy vết REQ–US–màn hình–test, tổng kết tiến độ.
- [ ] BA: REQ/US cuối, thay đổi so với BC1, User Guide.
- [ ] UI/UX: giao diện thật khớp design system, ảnh so sánh prototype và bản thật.
- [ ] Backend: URL demo deploy, README cài đặt, tài liệu API cuối.
- [ ] QA + AI: Test Report, bug list, đánh giá AI ít nhất 20 tình huống.
- [ ] Mỗi người: FS, code module chạy thật, >=8 test case có kết quả thực tế (cả lỗi và sai quyền), commit cá nhân, AI Usage Log cuối có ít nhất 1 lần AI sai và cách sửa.

## 5. Cấu trúc kỹ thuật (đề xuất)
docs, prisma, public, scripts, src, tests tham khảo WashGo. Tám thư mục hồ sơ được đặt bên trong docs/ giống trực tiếp file WashGo-du-an-mau.zip. Next.js + Prisma là một phương án, không phải bắt buộc. Tài liệu kiến trúc BC1 trước đây dự kiến React/Vite + FastAPI. Xuân Linh cần thống nhất công nghệ, cập nhật kiến trúc nếu thay đổi, khởi tạo khung chạy được và tạo cấu hình đúng. Các thư mục chưa chứa mã nguồn; không tạo giả package.json, schema hoặc test report.

## 6. Cách dùng
- Giải nén thành một thư mục gốc duy nhất. Lưu sản phẩm thật vào đúng thư mục.
- Google Drive: tải/đồng bộ đủ 8 thư mục 00–07 bên trong docs/ vào thư mục Drive gốc MIS3032_Nhom04_TicketFlow, chia sẻ quyền xem cho giảng viên; kiểm tra link.
- GitHub: Repository hiện có; tải phần mã nguồn và tài liệu kỹ thuật đã được kiểm tra. Nếu muốn đưa cả docs/00–07 lên GitHub, kiểm tra dữ liệu nội bộ/cá nhân và quyền xem trước; không công khai hồ sơ nhạy cảm. Không ghi đè file đã có. Không tải cả ZIP lên repository.
- Mỗi người dùng tài khoản cá nhân, nhánh riêng, pull request/review. PM quản lý trên GitHub Projects, không dùng Projects để lưu file.
- Không đưa API key, mật khẩu thật, file .env hoặc dữ liệu cá nhân lên repo.
