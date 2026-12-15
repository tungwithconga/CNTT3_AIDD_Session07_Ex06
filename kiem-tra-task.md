# Tự kiểm tra theo mục "Cách kiểm" (Không viết code)

- **Task được chọn:** Task 1 — Tạo API tìm phòng trống `GET /api/rooms/available`
- **Mục tiêu kiểm tra:** Thử làm theo đúng các bước và dữ liệu trong cột `Cách kiểm` của Task 1 xem có thực hiện được dứt điểm, không mơ hồ và đối chiếu được với `ex06/docs/specs/room-search.md` hay không.

---

## 1. Dữ liệu nền sẵn có trong `starter-booking-app/server/db.js`

Khi khởi động `npm run server` lần đầu (chưa có `server/data.db`), hệ thống tự tạo sẵn:

**Bảng `rooms`:**
| `id` | `name` | `capacity` |
|---|---|---|
| 1 | Phòng Sen | 6 |
| 2 | Phòng Trúc | 10 |
| 3 | Phòng Mai | 20 |

**Bảng `bookings`:**
| `id` | `room_id` | `owner` | `title` | `date` | `start_time` | `end_time` | `cancelled_at` |
|---|---|---|---|---|---|---|---|
| 1 | 1 (Phòng Sen) | Nam | Họp nhóm tuần | `2026-12-14` | `09:00` | `10:00` | `NULL` |
| 2 | 3 (Phòng Mai) | Nam | Demo cho khách | `2026-12-15` | `14:00` | `15:30` | `NULL` |
| 3 | 2 (Phòng Trúc) | Hà | Phỏng vấn | `2026-12-14` | `13:30` | `14:30` | `NULL` |

---

## 2. Các bước thực hiện theo mục "Cách kiểm" của Task 1

### Bước 1: Chuẩn bị môi trường chạy server
1. Mở terminal tại thư mục dự án (`starter-booking-app` hoặc bản sao).
2. Nếu đã từng chạy thử trước đó, xóa tệp `server/data.db` để đảm bảo dữ liệu quay về đúng 3 phòng và 3 lịch đặt mặc định.
3. Chạy lệnh:
   ```text
   npm run server
   ```
4. Xác nhận terminal in ra: `API: http://localhost:5191`.

### Bước 2: Kiểm tra Tiêu chí 1 (Trùng lịch ở Phòng Sen)
- **Đầu vào:**
  `GET http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=09:00&endTime=10:00&capacity=4`
- **Đối chiếu dữ liệu:**
  - Cả 3 phòng đều có `capacity >= 4` (6, 10, 20).
  - Phòng Sen (`id = 1`) có booking `id = 1` ngày `2026-12-14`, `09:00`–`10:00`, `cancelled_at = NULL` -> trùng giờ (`09:00 < 10:00` và `10:00 > 09:00`).
  - Phòng Trúc (`id = 2`) có booking lúc `13:30`–`14:30` -> không trùng.
  - Phòng Mai (`id = 3`) có booking ngày `2026-12-15` -> không trùng.
- **Kết quả cần thấy:** HTTP `200`, JSON chỉ gồm 2 phòng: `Phòng Trúc` (10) và `Phòng Mai` (20); **không có** `Phòng Sen`.

### Bước 3: Kiểm tra Tiêu chí 2 (Khung giờ trống ngay liền kề)
- **Đầu vào:**
  `GET http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=10:00&endTime=11:00&capacity=4`
- **Đối chiếu dữ liệu:**
  - Booking của Phòng Sen kết thúc lúc `10:00`. Với điều kiện giao nhau `start_time < endTime AND end_time > start_time` (`09:00 < 11:00` đúng, nhưng `10:00 > 10:00` sai) -> **không** tính là trùng.
- **Kết quả cần thấy:** HTTP `200`, JSON gồm đủ **3 phòng**: `Phòng Sen`, `Phòng Trúc`, `Phòng Mai`.

### Bước 4: Kiểm tra Tiêu chí 3 (Lọc theo sức chứa)
- **Đầu vào:**
  `GET http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=10:00&endTime=11:00&capacity=8`
- **Đối chiếu dữ liệu:**
  - Phòng Sen có `capacity = 6 < 8` -> bị loại.
  - Phòng Trúc (`10 >= 8`) và Phòng Mai (`20 >= 8`) -> đạt.
- **Kết quả cần thấy:** HTTP `200`, JSON gồm `Phòng Trúc` và `Phòng Mai`; **không có** `Phòng Sen`.

### Bước 5: Kiểm tra Tiêu chí 4 (Giờ kết thúc không sau giờ bắt đầu)
- **Đầu vào:**
  - Trường hợp bằng nhau: `GET http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=10:00&endTime=10:00&capacity=4`
  - Trường hợp nhỏ hơn: `GET http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=10:00&endTime=09:00&capacity=4`
- **Kết quả cần thấy:** Cả 2 trường hợp trả HTTP `400` với JSON `{"error": "Giờ kết thúc phải sau giờ bắt đầu"}` (tiếng Việt).

### Bước 6: Kiểm tra bổ sung — Lịch đã hủy không giữ chỗ (Quy tắc `AGENTS.md` & Hành vi 2)
- **Đầu vào:**
  1. Gọi `PATCH http://localhost:5191/api/bookings/1/cancel` (hủy lịch `09:00`–`10:00` của Phòng Sen).
  2. Gọi lại `GET http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=09:00&endTime=10:00&capacity=4`.
- **Kết quả cần thấy:** Bước 1 trả HTTP `200`; Bước 2 trả HTTP `200` và **Phòng Sen xuất hiện trở lại** trong danh sách phòng trống.

---

## 3. Kết luận đánh giá mục "Cách kiểm"
Cách kiểm của Task 1 **làm được hoàn toàn** vì:
- Có lệnh chạy rõ ràng (`npm run server`), đường dẫn và tham số cụ thể.
- Dữ liệu kiểm thử bám sát 100% dữ liệu mẫu có sẵn trong `server/db.js`, không cần tự bịa dữ liệu phức tạp.
- Mỗi bước đều nêu rõ đầu vào và kết quả mong đợi cụ thể (HTTP status + danh sách phòng chính xác), giúp phát hiện ngay nếu sai công thức trùng giờ (`<=` thay vì `<`), sai lọc sức chứa, hay quên lọc `cancelled_at IS NULL`.
