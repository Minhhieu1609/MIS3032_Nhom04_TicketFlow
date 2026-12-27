# Phân tích module M1 – Đăng nhập, người dùng, phân quyền và nhóm hỗ trợ

Đoàn Thị Minh Hiếu – VT1/PM. Dự thảo BC1; xem [nguồn và giả định](../00_QuanLy/project-context.md).

## 1. Đầu vào và vấn đề riêng của M1

Đề bài xác định 500 nhân viên, 6 người IT, việc nhận yêu cầu qua Zalo thiếu khả năng theo dõi. Khi chuyển sang nền tảng ticket, mọi thao tác cần biết ai tạo, ai xử lý và ai được điều phối. Nếu không có M1, M2 không xác định được chủ ticket, M3 không biết người nhận việc có hợp lệ không, M4/M5 khó giới hạn truy cập. M1 là module nền tảng, không trực tiếp xử lý sự cố.

| Đầu vào | Yêu cầu hình thành | Mã |
| --- | --- | --- |
| Nhiều nhân viên gửi yêu cầu, cần định danh (F01/F02) | Xác thực tài khoản hoạt động, tạo phiên làm việc và điều hướng theo quyền | REQ-M1-01 |
| Người dùng khác nhiệm vụ, cần truy trách nhiệm (F03) | QT quản lý tài khoản, gán một vai trò, khóa thay vì xóa | REQ-M1-02 |
| IT ít người, M3 cần điều phối theo chuyên môn (F04) | QT quản lý nhóm hỗ trợ và IT thuộc nhóm; M3 sử dụng danh sách hợp lệ | REQ-M1-03 |

Không có thông tin xác nhận doanh nghiệp hiện có tài khoản nội bộ, phòng ban hay cơ chế đăng nhập cụ thể. Email/mật khẩu là thiết kế đề xuất (A02), không phải hiện trạng khảo sát.

## 2. Ma trận phân quyền đề xuất

| Chức năng | NV | IT | QL | QT |
| --- | --- | --- | --- | --- |
| Đăng nhập/đăng xuất (tài khoản hoạt động) | Có | Có | Có | Có |
| Tạo, xem ticket của mình | Có | Không mặc định | Không mặc định | Không mặc định |
| Xem, xử lý ticket được giao | Không | Có, chỉ ticket được giao | Xem để quản lý | Không mặc định |
| Xem hàng đợi, giao việc, quyết định ưu tiên/SLA | Không | Không | Có theo phạm vi IT | Không |
| Tra cứu KB để xử lý | Không mặc định | Có | Có | Không mặc định |
| Xem dashboard quản lý | Không | Không mặc định | Có | Không mặc định |
| Tạo/sửa/khóa tài khoản, gán role | Không | Không | Không | Có |
| Tạo/sửa nhóm hỗ trợ | Không | Không | Không | Có |
| AI gợi ý phục vụ phân loại/xử lý | Không mặc định | Gợi ý trả lời ticket được giao | Gợi ý phân loại/ưu tiên | Không mặc định |

Quyền KB/AI chi tiết cần M4/M5 đối chiếu. Quyền thấy menu chỉ là biểu hiện giao diện, phải kiểm soát ở backend/DB; yêu cầu sai quyền không được chỉnh sửa dữ liệu dù biết URL/API. Một QT không được tự khóa hoặc tự đổi role trong prototype; backend cần kiểm tra quyền hiện hành ở mỗi yêu cầu. Giảng viên có quyền xem repo/Drive không đồng nghĩa là QT trong ứng dụng.

## 3. Dữ liệu và vòng đời

| Thực thể | Dữ liệu tối thiểu dự kiến | Ràng buộc |
| --- | --- | --- |
| User | user_id, họ tên, email, role, trạng thái | Email duy nhất sau trim/lowercase; role hợp lệ; active/locked; không lưu mật khẩu rõ trong DB thật |
| Role | role_code, tên vai trò, danh sách quyền cố định | NV/IT/QL/QT; một vai trò chính/account ở bản đầu |
| SupportGroup | group_id, tên nhóm | Tên duy nhất bỏ khoảng trắng đầu/cuối và không phân biệt hoa thường |
| GroupMember | group_id, user_id | Không trùng cặp; chỉ IT hoạt động; mỗi nhóm ít nhất 1 IT |

Tài khoản: tạo → hoạt động → khóa → mở khóa; không xóa cứng để bảo toàn lịch sử. Khi một IT đổi vai hoặc bị khóa, loại khỏi các nhóm nếu còn IT hoạt động; nếu là IT cuối của một nhóm, yêu cầu bổ sung người thay trước. Không làm mất lịch sử ticket đã giao từ trước. Chi tiết xử lý ticket đang mở cần thống nhất M3 trước khi code, không tự động chuyển ticket trong M1.

## 4. Luồng nghiệp vụ

**Đăng nhập:** nhập email/mật khẩu → kiểm tra → nếu hợp lệ và hoạt động thì điều hướng theo vai trò → nếu sai/khóa thì không tạo phiên. Đăng xuất kết thúc phiên. Không có đăng ký công khai trong phạm vi bản đầu.

**Quản lý người dùng:** QT mở danh sách → tìm kiếm hoặc thêm tài khoản → nhập họ tên/email/role/thông tin xác thực → kiểm tra dữ liệu → tạo hoặc cập nhật → hiển thị kết quả. Khóa/mở khóa là thao tác thay đổi trạng thái, có kiểm tra nhóm và quyền. Khi role thay đổi, truy cập chức năng phải dựa trên role mới.

**Nhóm hỗ trợ:** QT nhập tên → chọn IT hợp lệ → kiểm tra tên trùng, thành viên rỗng/không đúng vai trò → lưu nhóm → M3 có thể lấy group ID và danh sách thành viên còn hiệu lực. QT không giao ticket thay QL.

## 5. Quy tắc và điểm phối hợp

BR-01: Chỉ tài khoản hoạt động được xác thực; phiên và quyền phải được kiểm tra phía server. BR-02: chỉ QT được quản lý user/role/group theo quyền; email, tên nhóm duy nhất; bảo toàn lịch sử và nhóm có ít nhất một IT hợp lệ. Đây là chi tiết đề xuất nối với ID BR trong bản nháp nhóm, chưa xác nhận là số hiệu chính thức của BA.

| Module liên quan | M1 bàn giao | Cần xác nhận |
| --- | --- | --- |
| M2 Huyền | user_id/role để gắn người gửi và giới hạn xem ticket | NV chỉ xem của mình; trạng thái tài khoản |
| M3 Lan | support group ID, danh sách IT active | Phân công, ticket đang mở khi khóa/đổi role |
| M4 Linh | định danh/quyền, hợp đồng xác thực | Mô hình DB, auth và truy cập KB/dashboard |
| M5 Loan | định danh/quyền truy cập gợi ý | Không cho AI gán role/đổi ticket; kiểm thử quyền |
 
File [US_M1.md](US_M1.md) diễn đạt các yêu cầu ở dạng US/AC; [truy-vet.md](../00_QuanLy/truy-vet.md) liên kết sang kiểm thử. Tên trường và API cụ thể cần Linh xác nhận.
