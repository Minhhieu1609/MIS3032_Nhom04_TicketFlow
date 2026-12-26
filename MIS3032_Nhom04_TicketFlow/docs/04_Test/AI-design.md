# AI Feature Spec – M5
Dịch vụ: OpenAI API gọi từ server.

Mục tiêu: đề xuất danh mục/ưu tiên ngay sau khi tạo ticket và gợi ý nháp khi IT yêu cầu. Không tự gửi, không tự giao việc.
## Triage
Input: tiêu đề, mô tả đã bỏ thông tin nhạy cảm. Prompt: “Chỉ phân loại sự cố IT theo danh mục Network, Hardware, Software, Account, Other; mức Critical, High, Medium, Low. Trả JSON category, priority, confidence (0–1), reason. Nếu thiếu dữ kiện, confidence <0.7. Không thực hiện hành động.” Ví dụ: {"category":"Network","priority":"High","confidence":0.91,"reason":"Mất mạng toàn phòng"}.
Validation enum, confidence; timeout 5 giây; sai JSON hoặc confidence dưới 0,7 → cần QL phân loại tay.
## Gợi ý
Input: ticket + các bài KB đã duyệt có liên quan. Prompt: “Trả nháp hướng dẫn IT chỉ dựa vào KB được cung cấp. Ghi mã bài. Không tự gửi. Nếu không đủ nguồn trả no_match.” Output: {"status":"ok","draft":"...","source_ids":["KB-01"]}. Không tìm bài → no_match; IT tự xử lý. IT được giao chỉnh sửa và xác nhận gửi.
## Chất lượng
10 case BC1 là bộ dữ liệu dự kiến; BC2 thêm ít nhất 10 case và chạy AI thật, ghi actual, latency, pass/fail. Không bỏ API key vào frontend/repo.
