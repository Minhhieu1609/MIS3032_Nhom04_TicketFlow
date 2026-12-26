# Hiểu bài toán – Cao Tố Loan – M5

Doanh nghiệp có 6 IT hỗ trợ 500 NV, dùng Zalo tiếp nhận sự cố. **Vấn đề module:** Phân loại và phản hồi thủ công tốn thời gian.

**Phần giải quyết:** AI phân loại, mức ưu tiên và gợi ý câu trả lời.

**Luồng:** Đề xuất AI → QL duyệt → IT chỉnh/gửi nháp.

**Đo thành công (đề xuất, chưa đo):** AI đạt ≥80% trên 20 case BC2.

Ví dụ: Mô tả mất mạng toàn phòng → đề xuất Network/High kèm lý do; AI lỗi, dữ liệu mơ hồ hoặc confidence dưới 0,7 → đánh dấu cần duyệt tay, không tự phân công.

**Thông tin cần xác nhận:** vai trò thực tế, loại sự cố, chính sách thời hạn, quyền người dùng. 
