# User Stories – M1

Đoàn Thị Minh Hiếu – VT1/PM. 3 User Stories và tiêu chí chấp nhận. Xem [phân tích M1](phan-tich-M1.md).

## US-M1-01 – Đăng nhập

Là người dùng nội bộ, tôi muốn đăng nhập bằng email và mật khẩu để truy cập đúng không gian làm việc theo vai trò của mình.

**Căn cứ:** F01/F03, A01/A02 → REQ-M1-01, BR-01 → UI-M1-01.

| AC | Given | When | Then |
| --- | --- | --- | --- |
| AC-01 | Có tài khoản hoạt động của từng vai trò NV/IT/QL/QT | Nhập email và mật khẩu đúng, bấm Đăng nhập | Đăng nhập thành công, hiển thị đúng vai trò; QT thấy menu quản lý, ba vai trò còn lại không thấy menu QT |
| AC-02 | Tài khoản hoạt động | Nhập sai mật khẩu hoặc email không tồn tại | Thông báo đăng nhập không hợp lệ; không tạo phiên |
| AC-03 | Tài khoản đã bị khóa | Nhập đúng email, mật khẩu | Từ chối, không tạo phiên; thông báo không thể đăng nhập |
| AC-04 | Người dùng đăng nhập thành công | Bấm Đăng xuất | Trở về login, phiên kết thúc; yêu cầu bảo vệ tiếp theo bị từ chối |
| AC-05 | Chưa có phiên hợp lệ | Truy cập URL/API bảo vệ (BC2) | Không trả dữ liệu bảo vệ; yêu cầu đăng nhập |

## US-M1-02 – Quản lý người dùng và phân quyền

Là QT, tôi muốn quản lý hồ sơ tài khoản, trạng thái và vai trò để đảm bảo chỉ người phù hợp có quyền tương ứng.

**Căn cứ:** F03, A01/A02/A03 → REQ-M1-02, BR-01/BR-02 → UI-M1-02/03.

| AC | Given | When | Then |
| --- | --- | --- | --- |
| AC-01 | QT đã đăng nhập, email chưa tồn tại | Điền họ tên/email hợp lệ, role IT, mật khẩu demo hợp lệ và lưu | Có đúng 1 tài khoản mới, role IT, trạng thái hoạt động |
| AC-02 | Email đã tồn tại | Tạo tài khoản bằng cùng email khác hoa thường | Báo email trùng; số tài khoản không đổi |
| AC-03 | Một tài khoản NV hoạt động | Đổi role sang IT và lưu | Role hiển thị IT; các yêu cầu quyền sau đó dùng role mới |
| AC-04 | Tài khoản NV hoạt động | QT khóa rồi thử đăng nhập bằng mật khẩu đúng | Trạng thái khóa; đăng nhập bị từ chối; mở khóa cho phép đăng nhập lại |
| AC-05 | NV/IT/QL đã đăng nhập | Truy cập UI quản lý user hoặc gửi yêu cầu quản trị (BC2) | Không có chức năng quản trị, phía server từ chối thao tác, không thay đổi dữ liệu |
| AC-06 | Danh sách có tài khoản | Tìm kiếm chuỗi không có trong tên/email | Hiển thị “Không tìm thấy tài khoản”, không xóa dữ liệu |
| AC-07 | IT là thành viên cuối của ít nhất một nhóm | QT khóa hoặc đổi IT sang role khác | Từ chối thao tác và yêu cầu bổ sung IT thay thế; role/trạng thái/thành viên giữ nguyên |

## US-M1-03 – Quản lý nhóm hỗ trợ

Là QT, tôi muốn tổ chức IT vào nhóm chuyên môn để M3 phân công yêu cầu cho người có năng lực và đang hoạt động.

**Căn cứ:** F03/F04, A03 → REQ-M1-03, BR-02 → UI-M1-04.

| AC | Given | When | Then |
| --- | --- | --- | --- |
| AC-01 | Có 2 IT hoạt động | Tạo nhóm Thiết bị, chọn cả hai và lưu | Nhóm mới xuất hiện, số thành viên bằng 2 |
| AC-02 | Có nhóm Hạ tầng | Tạo nhóm tên “ hạ tầng ” | Báo tên trùng, không lưu nhóm mới |
| AC-03 | Có NV, QL, QT, IT khóa và IT hoạt động | Mở danh sách chọn thành viên | Chỉ IT hoạt động được chọn; dữ liệu sai quyền bị từ chối ở backend |
| AC-04 | Không chọn thành viên | Nhập tên nhóm chưa trùng, bấm lưu | Báo cần ít nhất một IT, không tạo nhóm |
| AC-05 | Nhóm có 2 IT hoạt động | Bỏ 1 thành viên rồi lưu | Còn đúng 1 thành viên, tên/ID nhóm giữ nguyên |
| AC-06 | IT thuộc nhóm có từ 2 thành viên hoạt động | Khóa IT hoặc đổi vai trò khác | IT không còn trong danh sách nhóm có thể phân công; nhóm còn IT thay thế |

Các AC cần kiểm thử server là tiêu chí nghiệm thu BC2; mockup BC1 chỉ minh họa hành vi UI và dữ liệu demo. Không đánh dấu pass khi chưa chạy code tích hợp.

- **Ràng buộc:** Khi IT còn ticket chưa giải quyết, QT không khóa/đổi role hoặc loại khỏi nhóm đang phụ trách trước khi QL chuyển ticket; không làm mất liên kết lịch sử.
