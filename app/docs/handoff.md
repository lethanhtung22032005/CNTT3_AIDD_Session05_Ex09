# Bàn giao: tính năng "Đổi phòng"

## Mục tiêu
Người dùng chuyển một lịch sang phòng khác, giữ nguyên ngày và giờ (ví dụ vì Phòng Mai sửa máy chiếu).

## Quy tắc nghiệp vụ (bắt buộc)
1. Đổi phòng **không sửa dòng cũ**: đánh dấu hủy dòng cũ (ghi `cancelled_at`) và **tạo lịch mới** ở phòng đích, cùng chủ, tiêu đề, ngày, giờ.
2. Phòng đích đã có người trong giờ đó (lịch chưa hủy, giờ chồng nhau) thì **báo lỗi 409**, **lịch cũ giữ nguyên** (không hủy, không tạo mới).
3. Không được `DELETE` dòng nào. Lịch đã hủy không hiện trong danh sách.

## Đã xong (hội thoại 1)
- Giao diện trong `src/MyBookings.jsx`: nút "Đổi phòng" trên mỗi thẻ → khung chọn phòng (danh sách lấy từ `GET /api/rooms`, bỏ phòng hiện tại), dòng "Giữ nguyên <ngày> · <giờ>", nút "Lưu phòng", "Đóng".
- Hàm `saveRoomChange` hiện **chỉ hiện thông báo "Chưa lưu"**, chưa gọi API. Biến liên quan: `movingId`, `targetRoomId`, `moveNotice`, `rooms`.
- Đã thử (có ảnh/dữ liệu trong `evidence/01..04`):
  - Bấm "Đổi phòng" → khung mở, phòng hiện tại bị loại khỏi danh sách chọn.
  - Bấm "Lưu phòng" khi chưa chọn phòng → báo "Vui lòng chọn phòng mới."
  - Chọn Phòng Trúc rồi "Lưu phòng" → báo "Chưa lưu", `npm run show:bookings` cho thấy dữ liệu không đổi (3 dòng, `cancelled_at` đều null).
  - `npm run build` sạch.
- Chưa thử: trường hợp lỗi từ server (vì chưa có API).

## Còn lại (hội thoại 2)
1. Thêm API `PATCH /api/bookings/:id/reschedule-room`, body `{roomId}`:
   - 400 nếu thiếu/sai `roomId` hoặc phòng không tồn tại, hoặc trùng phòng hiện tại.
   - 404 nếu lịch không tồn tại hoặc đã hủy.
   - 409 nếu phòng đích trùng giờ (kiểm lịch chưa hủy), lịch cũ giữ nguyên.
   - 200 `{ok: true, booking}`: trong một transaction, hủy dòng cũ + chèn dòng mới (mẫu: route `/reschedule` trong `server/index.js`).
2. Nối `saveRoomChange` vào API: thành công thì thay thẻ bằng `booking` mới; lỗi thì hiện `error` của server ngay trong khung, thẻ cũ giữ nguyên.
3. Kiểm hai trường hợp, kèm dữ liệu `npm run show:bookings`: thành công (Phòng Sen → Phòng Trúc lúc 14/12 09:00–10:00, trống) và trùng (xem "Dữ liệu mẫu" bên dưới).

## Dữ liệu mẫu để thử
- Lịch 1: Nam, Phòng Sen, 14/12 09:00–10:00. Lịch 3: Hà, Phòng Trúc, 14/12 13:30–14:30.
- Thành công: chuyển lịch 1 sang Phòng Trúc (09:00–10:00 trống).
- Trùng: tạo lịch Nam ở Phòng Sen 14/12 13:30–14:30, rồi chuyển sang Phòng Trúc → 409.

## Chạy dự án
`npm install`, `npm run server`, `npm run dev` (web: http://localhost:5190). Xóa `server/data.db` để về dữ liệu mẫu.

---

## Cập nhật sau hội thoại 2 (đã xong phần "Còn lại")
- API `PATCH /api/bookings/:id/reschedule-room` trong `server/index.js` (transaction `BEGIN IMMEDIATE`: kiểm trùng, hủy dòng cũ, chèn dòng mới). `saveRoomChange` đã nối API, lỗi hiện ngay trong khung.
- Đã thử (xem `evidence/05..08`): thành công 200 (dòng cũ có `cancelled_at`, dòng mới ở Phòng Trúc); trùng 409 (lịch cũ không đổi, không có dòng mới); phòng không tồn tại 400; cùng phòng 400; lịch đã hủy 404; thiếu `roomId` 400; thử trên giao diện cả hai ca; build sạch.
- Chưa thử: hai người đổi phòng đồng thời (transaction `BEGIN IMMEDIATE` đã có nhưng chưa kiểm tải).
