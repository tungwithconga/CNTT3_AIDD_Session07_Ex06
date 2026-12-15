# Duyệt Plan: Tìm phòng trống (`ex06`)

Tài liệu đối chiếu giữa:
- Spec đã duyệt: [room-search.md](file:///c:/Users/Admin/Downloads/homework-session-07-bank/ex06/docs/specs/room-search.md)
- Plan cũ của agent: [room-search.md](file:///c:/Users/Admin/Downloads/homework-session-07-bank/ex06/docs/plans/room-search.md)

---

## 1. Bảng đối chiếu hành vi trong spec với task trong plan

| Điều trong spec | Task làm việc đó | Cách kiểm hiện tại | Vấn đề |
|---|---|---|---|
| **Hành vi 1:** Ở màn Phòng họp có bốn ô (ngày, giờ bắt đầu, giờ kết thúc, số người) và nút "Tìm phòng trống". | Task 1. Làm toàn bộ phần máy chủ và giao diện | chạy build | Gom chung toàn bộ UI + API vào 1 task quá to; không chỉ rõ file `src/Rooms.jsx`; `chạy build` chỉ kiểm tra đóng gói Vite, không kiểm tra màn Phòng họp có đủ 4 ô và nút hay không. |
| **Hành vi 2 & Tiêu chí 1, 2, 3:** Kết quả chỉ gồm phòng đủ sức chứa và không có lịch chưa hủy trùng giờ (`14/12 09:00-10:00, 4 người` không thấy Phòng Sen; `10:00-11:00, 4 người` thấy cả 3 phòng; `8 người` không thấy Phòng Sen). | Task 1. Làm toàn bộ phần máy chủ và giao diện | chạy build | Không tách riêng task API (`server/index.js`) và task hiển thị kết quả (`src/Rooms.jsx`); không có test case/dữ liệu kiểm chứng logic sức chứa, trùng giờ, và bỏ qua lịch đã hủy (`cancelled_at IS NOT NULL`). |
| **Hành vi 3:** Không phòng nào đạt thì hiện `"Không còn phòng phù hợp"`. | Task 1. Làm toàn bộ phần máy chủ và giao diện | chạy build | Không nêu thông báo cụ thể trong kết quả mong đợi; `chạy build` không kiểm tra trạng thái rỗng khi không có phòng đạt. |
| **Hành vi 4:** Bấm `"Đặt phòng này"` ở kết quả thì form có sẵn phòng, ngày, giờ đã tìm. | Task 1. Làm toàn bộ phần máy chủ và giao diện | chạy build | Không nêu các file cần truyền state (`src/Rooms.jsx`, `src/main.jsx`, `src/BookingForm.jsx`); `chạy build` không kiểm tra được việc điền sẵn dữ liệu sang form đặt phòng. |
| **Tiêu chí 4:** Giờ kết thúc không sau giờ bắt đầu thì báo lỗi. | Task 1. Làm toàn bộ phần máy chủ và giao diện | chạy build | Không nhắc đến validation giờ ở cả server lẫn UI; `chạy build` không kiểm tra được trường hợp nhập sai giờ. |
| *(Không có trong spec)* Lọc theo tầng và thiết bị | Task 2. Thêm bộ lọc theo tầng và thiết bị | chạy build | **Làm thừa ngoài spec:** Spec không yêu cầu lọc tầng/thiết bị; bảng `rooms` trong `server/db.js` cũng chỉ có `id, name, capacity`. |
| *(Không có trong spec)* Làm đẹp giao diện | Task 3. Làm đẹp giao diện | xem thấy ổn | **Làm thừa ngoài spec & cách kiểm mơ hồ:** Spec không yêu cầu thiết kế lại giao diện; `"đẹp hơn"` và `"xem thấy ổn"` không đo kiểm được. |

---

## 2. Trả lời bốn câu duyệt plan (Lesson 04)

1. **Mỗi hành vi và tiêu chí nghiệm thu trong spec đã có task làm riêng, rõ ràng chưa?**
   - **Chưa.** Plan cũ dồn toàn bộ 4 hành vi và 4 tiêu chí nghiệm thu vào một dòng duy nhất (`Task 1: Làm toàn bộ phần máy chủ và giao diện`). Vì không tách nhỏ theo từng phần việc độc lập (API tìm kiếm, form 4 ô + validation giờ, hiển thị kết quả/rỗng, truyền dữ liệu sang form đặt phòng), nếu có lỗi xảy ra sẽ không biết hỏng ở tầng nào hay hành vi nào.

2. **Có task nào làm điều spec không yêu cầu (làm thừa / vượt phạm vi) không?**
   - **Có.** `Task 2` (thêm bộ lọc theo tầng và thiết bị) và `Task 3` (làm đẹp giao diện) đều không có trong spec `room-search.md`. Đặc biệt `Task 2` còn đòi sửa `server` dù dữ liệu phòng trong `starter-booking-app/server/db.js` không có thông tin tầng hay thiết bị.

3. **Mỗi task đã chỉ rõ file sẽ sửa và kết quả mong đợi cụ thể chưa?**
   - **Chưa.** `Task 1` và `Task 2` chỉ ghi `server, src` — không chỉ ra tệp cụ thể nào (`server/index.js`, `src/Rooms.jsx`, `src/main.jsx`, `src/BookingForm.jsx`). Phần `Kết quả mong đợi` cũng ghi chung chung (`có chức năng tìm phòng`, `lọc được nhiều hơn`, `đẹp hơn`), không gắn với thông báo lỗi, câu chữ chính xác (`"Không còn phòng phù hợp"`), hay tiêu chí nghiệm thu trong spec.

4. **Cách kiểm của từng task có cụ thể và làm được để chứng minh task chạy đúng không?**
   - **Không.** Ghi `chạy build` (`vite build`) chỉ kiểm tra mã nguồn đóng gói không lỗi cú pháp, hoàn toàn không chạy server Node.js, không gọi API, không kiểm tra logic trùng giờ/sức chứa/hủy lịch hay tương tác giao diện. Ghi `xem thấy ổn` ở `Task 3` thì mang tính cảm tính, hai người kiểm có thể cho hai kết quả khác nhau.
