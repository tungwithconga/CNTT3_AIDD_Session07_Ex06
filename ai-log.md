# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Hãy đối chiếu `ex06/docs/specs/room-search.md` với `ex06/docs/plans/room-search.md`, trả lời 4 câu duyệt plan Lesson 04, rồi dựa trên cấu trúc `starter-booking-app` lập lại plan chi tiết (mỗi task có file sửa, kết quả mong đợi, cách kiểm làm được, không làm thừa ngoài spec) và tự kiểm tra 1 task theo mục cách kiểm (chỉ viết các bước và dữ liệu, không viết code). | Agent trả về bảng đối chiếu 7 dòng, 4 câu trả lời duyệt plan, bản plan mới gồm 4 task bám sát `server/index.js`, `src/Rooms.jsx`, `src/main.jsx`, `src/BookingForm.jsx`, và phần hướng dẫn kiểm tra chi tiết cho Task 1 kèm dữ liệu từ `server/db.js`. | Đối chiếu từng dòng của `ex06/docs/specs/room-search.md` (4 hành vi, 4 tiêu chí nghiệm thu) và `starter-booking-app/AGENTS.md` với plan mới; kiểm tra lại tên file, cột DB, và dữ liệu mẫu trong `starter-booking-app/server/db.js` để chắc chắn bước kiểm tra Task 1 khớp dữ liệu thật. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Plan cũ có Task 2 (lọc tầng, thiết bị) và Task 3 (làm đẹp giao diện) | Loại bỏ hoàn toàn cả hai task này khỏi plan mới | Spec `room-search.md` không yêu cầu; `server/db.js` không có cột tầng hay thiết bị; `AGENTS.md` đã có quy chuẩn giao diện sẵn. |
| Mức độ chia nhỏ Task trong plan mới | Chia thành 4 task: (1) API `GET /api/rooms/available`, (2) Form 4 ô + validation giờ ở `Rooms.jsx`, (3) Kết nối API & hiển thị kết quả / `"Không còn phòng phù hợp"`, (4) Truyền sẵn phòng, ngày, giờ sang `BookingForm.jsx` | Mỗi task gắn với file cụ thể và cách kiểm độc lập, dễ khoanh vùng lỗi nếu một phần không chạy. |
| Chọn task để kiểm tra thử mục "Cách kiểm" | Chọn Task 1 (API `GET /api/rooms/available`) | Bao phủ trực tiếp cả 4 tiêu chí nghiệm thu trong spec bằng dữ liệu mẫu sẵn có ở `server/db.js`. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Không phát hiện chỗ làm lệch hoặc làm thừa ngoài spec trong bản plan mới; tuy nhiên cần lưu ý bản thân bài tập yêu cầu "Không viết code" nên các bước kiểm tra ở Task 1 mới dừng ở mức thiết kế test case và đối chiếu dữ liệu mẫu trên giấy chứ chưa chạy thực tế trên server.
- Phát hiện bằng cách nào: Đọc lại từng file `ex06/docs/specs/room-search.md`, `ex06/docs/plans/room-search.md`, `starter-booking-app/server/db.js`, `starter-booking-app/server/index.js`, `starter-booking-app/src/Rooms.jsx`, `starter-booking-app/src/BookingForm.jsx`, `starter-booking-app/src/main.jsx` và `starter-booking-app/AGENTS.md`.
- Đã xử lý và kiểm lại ra sao: Đã rà soát lại tất cả tên file, tên trường dữ liệu (`room_id`, `cancelled_at`, `start_time`, `end_time`, `capacity`) và 3 dòng dữ liệu mẫu trong `server/db.js` để bảo đảm mọi bước kiểm tra trong `kiem-tra-task.md` đều chính xác.
