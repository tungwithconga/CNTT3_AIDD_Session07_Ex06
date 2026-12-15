# Plan: Tìm phòng trống (Bản sửa theo spec trên `starter-booking-app`)

- **Spec tham chiếu:** `ex06/docs/specs/room-search.md`
- **Quy ước dự án tham chiếu:** `starter-booking-app/AGENTS.md`
  - Giao diện và thông báo lỗi bằng tiếng Việt; tên biến, hàm, file bằng tiếng Anh.
  - Nút chính màu `#b3121b`, bo góc `8px` (`className="btn-primary"`).
  - API và CSDL dùng ngày `YYYY-MM-DD`; danh sách phòng trình bày bằng thẻ (không dùng bảng).
  - Lịch đã hủy (`cancelled_at IS NOT NULL`) không giữ chỗ.

---

| Task | File sẽ sửa | Kết quả mong đợi | Cách kiểm |
|---|---|---|---|
| **1. Tạo API tìm phòng trống `GET /api/rooms/available`** | `starter-booking-app/server/index.js` | - Đọc query `date` (`YYYY-MM-DD`), `startTime` (`HH:MM`), `endTime` (`HH:MM`), `capacity` (số nguyên > 0).<br>- Nếu thiếu tham số, `capacity <= 0`, hoặc `endTime <= startTime`: trả HTTP `400` với JSON `{"error": "Giờ kết thúc phải sau giờ bắt đầu"}` (hoặc thông báo tiếng Việt hợp lệ khi thiếu/sai dữ liệu).<br>- Nếu hợp lệ: trả HTTP `200` mảng các phòng có `capacity >= requestedCapacity` và không có dòng nào trong `bookings` thỏa `room_id = rooms.id AND date = ? AND cancelled_at IS NULL AND start_time < endTime AND end_time > startTime`. | 1. Chạy `npm run server` với DB gốc (`server/db.js`).<br>2. Gọi `GET http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=09:00&endTime=10:00&capacity=4` -> HTTP 200, chỉ có `Phòng Trúc` và `Phòng Mai` (không có `Phòng Sen`).<br>3. Gọi với `startTime=10:00&endTime=11:00&capacity=4` cùng ngày -> HTTP 200, đủ cả 3 phòng.<br>4. Gọi với `startTime=10:00&endTime=11:00&capacity=8` -> HTTP 200, không có `Phòng Sen`.<br>5. Gọi với `startTime=10:00&endTime=09:00&capacity=4` -> HTTP 400 có `error` tiếng Việt. |
| **2. Thêm 4 ô tìm kiếm, nút "Tìm phòng trống" và kiểm tra giờ hợp lệ trên màn Phòng họp** | `starter-booking-app/src/Rooms.jsx` | - Màn `Phòng họp` có 4 ô nhập: Ngày (`type="date"`), Từ giờ (`type="time"`), Đến giờ (`type="time"`), Số người (`type="number"`, `min="1"`), cùng nút `"Tìm phòng trống"` dùng `.btn-primary`.<br>- Khi bấm `"Tìm phòng trống"` với `endTime <= startTime` (ví dụ `10:00` đến `10:00` hoặc `10:00` đến `09:00`), hiển thị thông báo lỗi tiếng Việt ngay dưới form và không hiển thị kết quả sai. | 1. Chạy `npm run server` và `npm run dev`, mở `http://localhost:5190`.<br>2. Tại màn `Phòng họp`, kiểm tra có đủ 4 ô và nút `"Tìm phòng trống"`.<br>3. Nhập `2026-12-14`, `Từ = 10:00`, `Đến = 09:00`, `Số người = 4`, bấm `"Tìm phòng trống"`.<br>4. Xác nhận thấy dòng báo lỗi tiếng Việt (ví dụ `"Giờ kết thúc phải sau giờ bắt đầu"`) và giao diện không lỗi. |
| **3. Kết nối tìm kiếm và hiển thị kết quả / trạng thái không có phòng** | `starter-booking-app/src/Rooms.jsx` | - Khi bấm `"Tìm phòng trống"` với dữ liệu hợp lệ, gọi `GET /api/rooms/available?...` và cập nhật danh sách thẻ phòng đúng dữ liệu API trả về.<br>- Khi API trả về mảng rỗng `[]`, màn hình hiển thị đúng dòng `"Không còn phòng phù hợp"`. | 1. Mở `http://localhost:5190` tại màn `Phòng họp`.<br>2. Tìm `2026-12-14`, `09:00`–`10:00`, `4` người -> chỉ hiện thẻ `Phòng Trúc` và `Phòng Mai`.<br>3. Tìm `2026-12-14`, `10:00`–`11:00`, `4` người -> hiện đủ 3 thẻ.<br>4. Tìm `2026-12-14`, `10:00`–`11:00`, `8` người -> không thấy `Phòng Sen`.<br>5. Tìm `2026-12-14`, `10:00`–`11:00`, `25` người -> hiện đúng chữ `"Không còn phòng phù hợp"`. |
| **4. Truyền sẵn phòng, ngày, giờ khi bấm "Đặt phòng này"** | `starter-booking-app/src/Rooms.jsx`, `starter-booking-app/src/main.jsx`, `starter-booking-app/src/BookingForm.jsx` | - Khi bấm `"Đặt phòng này"` trên một thẻ phòng sau khi tìm kiếm, chuyển sang màn `Đặt phòng họp` với các ô `Phòng`, `Ngày`, `Từ`, `Đến` được điền sẵn đúng phòng và khung giờ vừa tìm.<br>- Nếu vào màn `Đặt phòng` trực tiếp từ thanh điều hướng (không qua tìm kiếm), form vẫn giữ giá trị mặc định bình thường. | 1. Tại `http://localhost:5190` màn `Phòng họp`, tìm `2026-12-14`, `10:00`–`11:00`, `4` người.<br>2. Bấm `"Đặt phòng này"` ở thẻ `Phòng Trúc`.<br>3. Kiểm tra màn `Đặt phòng họp`: `Phòng = Phòng Trúc`, `Ngày = 2026-12-14`, `Từ = 10:00`, `Đến = 11:00`.<br>4. Tải lại trang, bấm tab `Đặt phòng` trực tiếp -> form vẫn hiển thị mặc định không lỗi. |

---

## Phạm vi không làm (giữ đúng spec)
- Không thêm bộ lọc theo tầng, thiết bị.
- Không thêm gợi ý giờ khác, tìm nhiều ngày, hoặc đặt phòng tự động.
- Không tạo task "làm đẹp giao diện" ngoài các quy ước sẵn có trong `AGENTS.md`.
