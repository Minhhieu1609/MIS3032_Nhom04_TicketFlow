# Hiểu bài toán – Module M1

**Sinh viên:** Đoàn Thị Minh Hiếu – 241121514216  
**Nhóm 04 – Đề tài 07:** TicketFlow – Helpdesk IT  
**Module M1:** Đăng nhập, quản lý người dùng, phân quyền và nhóm hỗ trợ.

## 1. Vấn đề của doanh nghiệp

Theo đề tài, phòng IT có 6 người hỗ trợ 500 nhân viên, tiếp nhận yêu cầu qua Zalo. Tin nhắn dễ bị bỏ sót, người gửi phải hỏi lại tiến độ và quản lý mất thời gian tổng hợp, phân công. Nếu không xác định rõ người gửi, người xử lý và quyền truy cập, việc kiểm soát trách nhiệm và bảo vệ thông tin nội bộ cũng trở nên khó khăn.

## 2. Giải pháp của module M1

M1 xây dựng nền tảng quản lý người dùng cho TicketFlow. Mỗi người có tài khoản riêng và được cấp quyền theo vai trò. Quản trị viên có thể tạo, chỉnh sửa, khóa tài khoản, phân quyền và tổ chức kỹ thuật viên thành các nhóm hỗ trợ theo chuyên môn. Nhờ đó, các module tiếp nhận và phân công ticket có thông tin người dùng thống nhất, hạn chế thao tác sai quyền và hỗ trợ xác định người chịu trách nhiệm xử lý.

| Người dùng | Nhu cầu sử dụng |
| --- | --- |
| Nhân viên (NV) | Đăng nhập, gửi và theo dõi yêu cầu của mình |
| IT hỗ trợ (IT) | Đăng nhập và tiếp nhận yêu cầu được giao |
| Quản lý IT (QL) | Phân công và giám sát tiến độ xử lý |
| Quản trị viên (QT) | Quản lý tài khoản, vai trò và nhóm hỗ trợ |

## 3. Quy trình và tình huống minh họa

Quản trị viên tạo tài khoản → Gán vai trò → Người dùng đăng nhập → Hệ thống kiểm tra quyền → Truy cập chức năng phù hợp.

Ví dụ: Một nhân viên gặp sự cố máy in và đăng nhập TicketFlow để gửi yêu cầu. Người này chỉ sử dụng các chức năng của nhân viên, không được chỉnh quyền hay tạo nhóm hỗ trợ. Quản trị viên có thể tạo nhóm Thiết bị gồm các kỹ thuật viên IT đang hoạt động; quản lý IT sử dụng nhóm đó để phân công ticket phù hợp. Khi tài khoản bị khóa, người dùng không thể tiếp tục đăng nhập.

## 4. Tiêu chí đánh giá thành công

| Chỉ số nghiệm thu | Mục tiêu đề xuất |
| --- | --- |
| Đăng nhập với tài khoản hợp lệ | 100% trường hợp thử hợp lệ đăng nhập thành công |
| Kiểm soát truy cập | 100% tình huống thử sai quyền bị chặn |
| Tính toàn vẹn dữ liệu | Không tạo tài khoản trùng email hoặc nhóm trùng tên |
| Quản lý nhóm IT | Chỉ tài khoản IT đang hoạt động được chọn vào nhóm |

M1 không trực tiếp xử lý sự cố hay tính SLA; module cung cấp nền tảng xác thực, phân quyền và nhóm hỗ trợ để M2–M5 vận hành nhất quán. Các chỉ tiêu trên được kiểm chứng bằng test case khi triển khai sản phẩm, không phải kết quả đã đo tại doanh nghiệp.
