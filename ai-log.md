# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (hội thoại 1) | Dựng giao diện "Đổi phòng" trong Lịch của tôi, tự đề xuất bố cục, chỉ giao diện, chưa lưu, chưa gọi API. | Nút "Đổi phòng" → khung chọn phòng đích (bỏ phòng hiện tại), dòng "Giữ nguyên ngày · giờ", nút "Lưu phòng" chỉ báo "Chưa lưu". | Bấm thử: khung mở; chưa chọn → báo lỗi; chọn rồi lưu → "Chưa lưu"; `show:bookings` dữ liệu không đổi (evidence/01–04). |
| 2 | Cùng viết docs/handoff.md: có quy tắc nghiệp vụ, mục "đã xong" ghi đã thử gì, mục "còn lại", dữ liệu mẫu để thử. | `app/docs/handoff.md`. | Đọc lại: đủ 3 quy tắc, liệt kê các ca đã thử và chưa thử. |
| 3 (hội thoại 2) | Đọc docs/handoff.md rồi làm tiếp. | API `PATCH /api/bookings/:id/reschedule-room` (transaction), nối vào giao diện, cập nhật handoff. | Kiểm ca thành công và ca trùng bằng curl + `show:bookings` + giao diện (evidence/05–08). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Lúc kiểm lần đầu, chính tôi (người kiểm) dùng nhầm id: sau khi đổi phòng, lịch mới mang id mới (4) nên lệnh "ca trùng" nhắm sai dòng, cho kết quả 400 thay vì 409; và một lệnh "cùng phòng" thật ra đổi phòng thành công. Điều này đúng quy tắc "tạo lịch mới", nhưng làm kịch bản kiểm sai.
- Phát hiện bằng cách nào: đọc bảng `show:bookings` sau từng lệnh, thấy mã trả về không khớp kỳ vọng.
- Đã xử lý và kiểm lại ra sao: reset `data.db`, chạy lại với id đúng (lịch 5 cho ca trùng); kết quả cuối trong evidence/05: thành công 200, trùng 409 với lịch cũ giữ nguyên. Đã bổ sung dữ liệu mẫu rõ ràng trong handoff.

Ghi chú trung thực: hai "hội thoại" được thực hiện trong cùng một phiên làm việc; hội thoại 2 chỉ dựa vào docs/handoff.md làm nguồn yêu cầu. Chữ "Hà" hiển thị lỗi trong vài bảng dữ liệu là do curl trên Windows gửi sai mã hóa khi tạo dữ liệu thử, không phải lỗi ứng dụng.
