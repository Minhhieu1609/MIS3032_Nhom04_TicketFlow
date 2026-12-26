# Project Charter – TicketFlow

| Thông tin | Nội dung |
| --- | --- |
| Dự án | TicketFlow – Hệ thống quản lý yêu cầu hỗ trợ IT |
| Nhóm | 04 – Đề tài 07 – MIS3032 |
| Trưởng nhóm | Đoàn Thị Minh Hiếu |
| Khách hàng giả định theo đề tài | Doanh nghiệp 500 nhân viên, phòng IT 6 người |
| Thời gian | 19/12/2026 đến 30/01/2027, sáu tuần triển khai |
| Mốc chính | BC1: nộp 31/12/2026, báo cáo 02/01/2027; BC2: nộp 21/01/2027, báo cáo 23/01/2027; Demo Day 30/01/2027 |

## 1. Vấn đề và cơ sở xác định

Theo bối cảnh đề tài 07 [S01, S02], sáu nhân sự IT hỗ trợ 500 nhân viên; yêu cầu được gửi qua Zalo nên khó theo dõi.  Tỷ lệ quy mô phục vụ trung bình là 500/6 ≈ 83 nhân viên trên một nhân sự IT; tỷ lệ này không phải số ticket thực tế.

| Vấn đề | Nguyên nhân suy luận từ bối cảnh | Hệ quả nghiệp vụ | Phương án xử lý của dự án |
| --- | --- | --- | --- |
| Khó xác định yêu cầu nào đã/đang xử lý | Tin nhắn rời rạc, không có hồ sơ ticket thống nhất | Nhân viên phải hỏi lại, IT có thể bỏ sót | M2 tạo mã ticket, trạng thái và lịch sử |
| Khó quy trách nhiệm | Chưa có cơ chế phân công tập trung trong bối cảnh nêu | Có thể trùng xử lý hoặc không ai tiếp nhận | M1 xác định tài khoản/nhóm, M3 giao người chịu trách nhiệm |
| Khó biết yêu cầu có trễ hạn | Không có mốc SLA tập trung | Quản lý khó ưu tiên và giám sát | M3 ghi thời hạn và cảnh báo quá hạn |
| Khó tổng hợp và tái sử dụng kinh nghiệm | Thông tin giải quyết phân tán | IT tốn thời gian tìm lại hướng dẫn | M4 dashboard và kho kiến thức; M5 hỗ trợ phân loại/gợi ý |
| Khó phân biệt quyền theo trách nhiệm | Cần giới hạn quyền khi chuyển sang hệ thống tập trung | Nguy cơ xem/sửa dữ liệu không thuộc phạm vi | M1 xác thực, phân quyền và quản lý nhóm |

Các hệ quả được phân tích từ bối cảnh đề tài; chưa có số liệu đo thực tế.

### Mô hình tổ chức của dự án mô phỏng

Doanh nghiệp giả định A có 500 nhân viên được phục vụ và phòng IT 6 người: 1 QL và 5 IT; một IT được giao tài khoản QT riêng để quản trị ứng dụng, không tính thêm nhân sự. Chia nhóm chuyên môn Hạ tầng, Thiết bị, Ứng dụng và tài khoản; một IT có thể thuộc nhiều nhóm. Mô hình này giúp triển khai đủ nghiệp vụ mà không phát sinh thêm vai trò/nhân sự ngoài đề. Xem [project-context.md – mục 4 và 8](project-context.md).

### Chi phí vấn đề

Khó theo dõi gây lãng phí thời gian tìm tin nhắn và hỏi tiến độ, tăng rủi ro trùng việc, chậm xử lý và khó thống kê. Nhóm chưa có số liệu để tính chi phí tiền hoặc mức tiết kiệm. Nếu thu thập được N ticket và số phút tiết kiệm trung bình t, thời gian tiết kiệm = N × t / 60 giờ; chỉ tính tiền khi có đơn giá lao động xác thực. Đây là phương pháp đo, không phải kết quả dự án.

## 2. Mục tiêu và tiêu chí thành công

| Mã | Mục tiêu đo được ở bản demo | Cách kiểm chứng | Mốc |
| --- | --- | --- | --- |
| OBJ-01 | 100% ticket tạo thành công trong bộ test có mã duy nhất, người gửi, thời điểm và trạng thái | QA đối chiếu dữ liệu ticket với kịch bản M2; số đạt / số ticket hợp lệ | BC2 |
| OBJ-02 | 100% ca kiểm thử phân quyền trái phép trong bộ test đã chốt bị từ chối; tài khoản bị khóa không đăng nhập được | M1/M3, kiểm tra cả UI và backend với tài khoản mẫu từng vai trò | BC2 |
| OBJ-03 | 100% ticket được giao trong bộ demo có người phụ trách hợp lệ và thời hạn; ca quá hạn được xác định theo quy tắc SLA đã chốt | M3 đối chiếu người xử lý, nhóm, deadline và trạng thái | BC2 |
| OBJ-04 | 100% 5 module có US/AC, thiết kế, liên kết test và người phụ trách; mỗi thành viên có ít nhất 8 test case cá nhân có kết quả ở BC2 | PM kiểm tra bảng truy vết và QA tổng hợp | BC1/BC2 |
| OBJ-05 | M5 chạy bộ đánh giá AI theo yêu cầu môn học; từng câu trả lời gợi ý có căn cứ hoặc ghi không đủ dữ liệu | Loan đối chiếu nguồn KB và ghi kết quả thực tế | BC2 |

Các tỷ lệ trên là mục tiêu nghiệm thu trong phạm vi bài tập có mẫu kiểm thử, không phải cam kết hiệu suất vận hành 500 người dùng đồng thời.

## 3. Bên liên quan và người dùng

| Vai trò nghiệp vụ | Nhu cầu | Trách nhiệm và giới hạn |
| --- | --- | --- |
| NV – Nhân viên | Gửi sự cố, theo dõi tiến độ, biết phản hồi | Tạo và xem yêu cầu của mình; không được xem phiếu của NV khác hoặc tự phân quyền |
| IT – Kỹ thuật viên | Nhận việc đúng chuyên môn, tra cứu và xử lý | Xem/xử lý phiếu được giao, cập nhật kết quả theo luồng được duyệt; không tự đổi quyền hay tự giao việc |
| QL – Quản lý IT | Điều phối 5 kỹ thuật viên, theo dõi SLA và tồn đọng | Xem hàng đợi nghiệp vụ, phân công, duyệt mức ưu tiên theo quy trình và xem dashboard; không mặc nhiên quản trị tài khoản |
| QT – Quản trị viên hệ thống | Quản lý vòng đời tài khoản và cấu hình nhóm | Thêm/sửa/khóa tài khoản, gán vai trò, duy trì nhóm hợp lệ; quyền QT không mặc nhiên cho phép đọc nội dung ticket |
| Giảng viên | Đánh giá học tập, truy vết, sản phẩm | Được xem đầu ra học tập qua Drive/repo theo quy định; không phải vai trò trong ứng dụng |

NV, IT, QL, QT là bốn vai trò logic được chọn; không có căn cứ kết luận doanh nghiệp tuyển thêm QL/QT ngoài sáu nhân sự IT. Phân vai sinh viên là một bảng khác trong [team-roles.md](team-roles.md).

## 4. Phạm vi sản phẩm

| Module | Trong phạm vi |
| --- | --- |
| M1 – Hiếu | Đăng nhập, đăng xuất, quản lý tài khoản, phân quyền theo vai trò, quản lý nhóm hỗ trợ |
| M2 – Huyền | Tạo yêu cầu, theo dõi trạng thái và lịch sử yêu cầu |
| M3 – Lan | Phân công nhóm/người xử lý, ưu tiên và SLA theo rule thống nhất, hỗ trợ cập nhật tiến độ |
| M4 – Linh | Kho kiến thức và dashboard; nền tảng kỹ thuật chung theo VT4 |
| M5 – Loan | AI gợi ý danh mục/mức ưu tiên và hướng dẫn trả lời dựa trên kho kiến thức; người có quyền kiểm tra trước khi sử dụng |

Ngoài phạm vi: tích hợp Zalo thật, SSO doanh nghiệp, quản lý tài sản IT chuyên sâu, app mobile riêng, tự động hóa xử lý sự cố/hệ thống sản xuất, AI tự quyết định quyền hoặc SLA. Mọi bổ sung cần kiểm tra ảnh hưởng tới kế hoạch và thống nhất nhóm.

### Luồng nghiệp vụ nằm trong phạm vi

Từ cấp tài khoản và cấu hình nhóm → NV tạo ticket → QL xác nhận danh mục/ưu tiên và giao IT → IT xử lý, sử dụng KB/AI nếu phù hợp → NV xác nhận đóng hoặc yêu cầu mở lại → QL giám sát SLA và dashboard. Mỗi luồng có dữ liệu đầu vào, quyền, kết quả và ngoại lệ; các kịch bản chính và ngoại lệ ở [project-context.md – mục 4 và 8](project-context.md) dùng làm kịch bản đối chiếu.

## 5. Điều kiện nghiệm thu

BC1: tài liệu phân tích và thiết kế đủ, đúng bối cảnh, xác định nguồn, có 2–4 US mỗi module và ít nhất 2 AC/US đo được, prototype có luồng tương tác chính và ngoại lệ, nhật ký AI cá nhân, hiểu bài toán, bảng công việc. BC2: ứng dụng tích hợp chạy được, FS từng module, kiểm thử thực tế, truy vết, hướng dẫn, Release Note và minh chứng triển khai theo đề.

### Tiêu chí chất lượng đầu ra và cách quản lý thay đổi

| Đầu ra | Điều kiện PM chấp nhận bàn giao | Người kiểm tra chéo |
| --- | --- | --- |
| REQ/BR | Có nguồn, mã duy nhất, actor, ngoại lệ; không mâu thuẫn giữa module | PM + BA và chủ module |
| US/AC | 2–4 US/module, tối thiểu 2 AC/story có phép thử được; liên kết REQ/BR | QA + BA |
| Prototype | Tương tác được luồng chính, có trạng thái lỗi/rỗng, đúng quyền | UI/UX + chủ module |
| ERD/API | Bao phủ dữ liệu/luồng của 5 module; khóa, liên kết, quyền và xử lý lỗi rõ | Backend + cả nhóm |
| Test Plan/AI design | Phạm vi, môi trường, điều kiện đạt; 10 tình huống AI mẫu ở BC1 | QA + PM |
| Sản phẩm BC2 | Chạy được trên bản deploy; từng module có FS/code/≥8 test case có kết quả thực tế; AI eval ≥20 | QA + Backend + PM |

Khi có yêu cầu thay đổi: ghi vấn đề và căn cứ → BA đánh giá ảnh hưởng → chủ module đề xuất → PM điều phối quyết định → ghi Decision Log → cập nhật REQ/BR/context, prototype, ERD/API và test liên quan. Không thêm tính năng ngoài phạm vi nếu làm chậm mốc môn học. Điều lệ này là phương án quản lý và thiết kế mô phỏng do Hiếu chọn để nhóm triển khai, không phải điều lệ đã ký với khách hàng thực.

## 6. Rủi ro và phương án quản lý

| Mã | Rủi ro | Khả năng/ảnh hưởng dự kiến | Phòng ngừa và xử lý | Phụ trách |
| --- | --- | --- | --- | --- |
| R01 | Yêu cầu/role mỗi người hiểu khác nhau | Cao/Cao | Chốt glossary, quyền và ID REQ/BR với BA; thay đổi ghi Decision Log | Hiếu, Huyền |
| R02 | Các module làm riêng, khó tích hợp | Cao/Cao | VT4 khởi tạo nền tảng và định danh chung, thống nhất hợp đồng dữ liệu trước khi code | Linh, cả nhóm |
| R03 | Chậm BC1/BC2 | Trung bình/Cao | Có hạn nội bộ trước hạn nộp; theo dõi bang-cong-viec.md; chuyển việc hỗ trợ có ghi nhận | Hiếu |
| R04 | AI đề xuất nghiệp vụ không có nguồn | Cao/Cao | Đối chiếu đề bài/BR/REQ; ghi giả định và AI log; không coi output AI là nguồn thực tế | Loan, cả nhóm |
| R05 | Lộ dữ liệu và cấp quyền sai | Trung bình/Cao | Dữ liệu demo, không gửi mật khẩu/API key lên repo; thử quyền trái phép ở backend | Hiếu, Linh, Loan |
| R06 | Không trùng giữa prototype và code/test | Trung bình/Cao | Mã UI/US/AC nhất quán; review trace trước demo và trước nộp | Hiếu, Lan, Loan |

Nguồn: [project-context.md – mục 9](project-context.md). Các quy tắc thiết kế là baseline mô phỏng do PM chọn, không phải yêu cầu đã được doanh nghiệp thực tế xác nhận.
