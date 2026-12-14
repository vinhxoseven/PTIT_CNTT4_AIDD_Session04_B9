# Bản bàn giao (Handoff): Tính năng Đổi phòng giữ nguyên giờ

## 1. Bối cảnh & Mục tiêu
- **Bối cảnh**: Phòng Mai sắp sửa máy chiếu, nhiều người cần chuyển lịch đã đặt sang phòng khác mà **giữ nguyên ngày và khung giờ**.
- **Hiện trạng ban đầu**: `starter-booking-app` mới chỉ hỗ trợ **Đổi giờ** (`PATCH /api/bookings/:id/reschedule`) và **Hủy lịch** (`PATCH /api/bookings/:id/cancel`) ở màn hình **Lịch của tôi** (`src/MyBookings.jsx`).
- **Cách chia việc**:
  - **Phiên 1 (đã hoàn thành)**: Đề xuất và dựng giao diện **Đổi phòng** (chỉ UI, chưa lưu) + viết bản bàn giao này.
  - **Phiên 2 (tiếp theo)**: Đọc bản bàn giao, cài đặt API lưu đổi phòng + nối giao diện + kiểm thử đầy đủ trường hợp thành công và trường hợp trùng (kèm dữ liệu thực tế).

---

## 2. Quy tắc nghiệp vụ (Bắt buộc tuân thủ ở Phiên 2)
1. **Đổi phòng không sửa dòng cũ**:
   - Đánh dấu hủy dòng lịch cũ bằng cách cập nhật `cancelled_at = new Date().toISOString()`.
   - Tạo một dòng lịch mới (`INSERT INTO bookings ...`) với `room_id` là phòng đích mới, giữ nguyên `owner`, `title`, `date`, `start_time`, `end_time` (và `cancelled_at` là `NULL`).
   - Thực hiện 2 bước trên trong cùng một transaction SQLite (`BEGIN` / `COMMIT` / `ROLLBACK`) giống pattern của `PATCH /api/bookings/:id/reschedule` trong `server/index.js`.
2. **Kiểm tra trùng lịch tại phòng đích**:
   - Nếu phòng đích đã có lịch chưa bị hủy (`cancelled_at IS NULL`) trong cùng ngày (`date`) và giao khung giờ (`start_time < existing.end_time AND end_time > existing.start_time`), hệ thống phải **báo lỗi** (`409 Conflict`, ví dụ: `"Phòng đã có người đặt trong giờ này"`).
   - **Lịch cũ giữ nguyên** (không bị đánh dấu `cancelled_at`, không tạo dòng mới).
3. **Kiểm tra hợp lệ khác**:
   - Lịch cũ phải tồn tại và chưa bị hủy (`cancelled_at IS NULL`); nếu không -> `404`.
   - `roomId` đích phải hợp lệ, tồn tại trong bảng `rooms`, và khác `room_id` hiện tại của lịch; nếu không -> `400`.

---

## 3. Đã xong (Phiên 1)

### 3.1. Giao diện đã đề xuất & dựng (chỉ UI, chưa lưu)
- **`src/MyBookings.jsx`**:
  - Tải thêm danh sách phòng (`GET /api/rooms`, chỉ đọc) song song với `GET /api/bookings?owner=Nam`.
  - Thêm nút **`Đổi phòng`** trong `.booking-actions` bên cạnh **`Đổi giờ`** và **`Hủy lịch`** trên mỗi thẻ lịch.
  - Khi bấm **`Đổi phòng`**, mở form inline ngay trong thẻ lịch (tự động đóng form `Đổi giờ` hoặc xác nhận `Hủy lịch` nếu đang mở):
    - Hiển thị ngữ cảnh: phòng hiện tại (`booking.roomName`) và ngày/giờ được giữ nguyên (`formatDate(booking.date) · startTime–endTime`).
    - Dropdown **`Phòng mới`** chỉ liệt kê các phòng khác với phòng hiện tại (`room.id !== booking.roomId`), kèm sức chứa (ví dụ: `Phòng Sen (Sức chứa: 6 người)`).
    - Vùng hiển thị lỗi (`changeRoomError`, class `.booking-edit-error`) đã chuẩn bị sẵn cho Phiên 2.
    - Nút **`Chuyển phòng`** và **`Đóng`**.
  - Hiện tại `submitRoomChange` **chưa gọi API lưu**: khi bấm **`Chuyển phòng`**, chỉ kiểm tra chọn phòng hợp lệ ở client và hiển thị thông báo tạm `changeRoomNotice` (*"Chưa lưu thay đổi: đã chọn chuyển sang ... Chức năng lưu sẽ được hoàn thiện ở phiên tiếp theo."*).
- **`src/styles.css`**:
  - Cho phép `.booking-actions` xuống dòng gọn gàng (`flex-wrap: wrap`).
  - Thêm style cho `.booking-room-summary` và `.booking-edit-notice` đồng bộ với form `Đổi giờ`.
- **Backend (`server/index.js`, `server/db.js`)**: chưa chỉnh sửa.

### 3.2. Đã thử gì (Kết quả kiểm tra ở Phiên 1)
1. **Cài đặt dependencies**: chạy `npm.cmd install` thành công (65 packages, 0 lỗi). *(Lưu ý môi trường: Windows PowerShell chặn chạy `npm.ps1` do ExecutionPolicy nên dùng `npm.cmd`.)*
2. **Build kiểm tra biên dịch**: chạy `npm.cmd run build` (`vite build`) -> **thành công** (`31 modules transformed`, 0 lỗi, thời gian 2.39s).
3. **Khởi chạy server cục bộ**: chạy `node server/index.js` (`http://localhost:5191`) và `npm.cmd run dev` (`http://localhost:5190`) -> cả hai khởi động bình thường.
4. **Kiểm tra API chỉ đọc & dữ liệu DB mẫu**:
   - `GET http://localhost:5191/api/rooms` trả về đủ 3 phòng: `Phòng Sen` (id 1, 6 người), `Phòng Trúc` (id 2, 10 người), `Phòng Mai` (id 3, 20 người).
   - `GET http://localhost:5191/api/bookings?owner=Nam` trả về 2 lịch:
     - `id: 1` — `Họp nhóm tuần` (`Phòng Sen`, `2026-12-14`, `09:00–10:00`)
     - `id: 2` — `Demo cho khách` (`Phòng Mai`, `2026-12-15`, `14:00–15:30`)
   - Chạy `npm.cmd run show:bookings`: xác nhận bảng `bookings` vẫn nguyên vẹn 3 dòng seed ban đầu (`cancelled_at = null`), không có thay đổi ghi nào được thực hiện.
5. **Kiểm tra trực quan trên trình duyệt (Chrome DevTools subagent)**:
   - Đã thử mở `http://localhost:5190` bằng browser subagent nhưng không kết nối được do Chrome trên máy chưa bật remote debugging (`DevToolsActivePort` ENOENT).
   - Đã tắt các tiến trình server nền sau khi kiểm tra xong.

---

## 4. Việc cần làm ở Phiên 2

### 4.1. Backend (`server/index.js`)
- Thêm route mới, đề xuất: `PATCH /api/bookings/:id/change-room`
  - Request body: `{ "roomId": number | string }` (parse sang `Number(roomId)`).
  - Kiểm tra:
    1. `roomId` là số nguyên dương hợp lệ và tồn tại trong `rooms` (`SELECT id FROM rooms WHERE id = ?`).
    2. Lấy lịch hiện tại `SELECT id, room_id, owner, title, date, start_time, end_time FROM bookings WHERE id = ? AND cancelled_at IS NULL`. Không có -> `404 { error: 'Không tìm thấy' }`.
    3. Nếu `newRoomId === existing.room_id` -> `400 { error: 'Vui lòng chọn một phòng khác với phòng hiện tại' }`.
    4. Kiểm tra trùng ở phòng đích:
       ```sql
       SELECT id FROM bookings
       WHERE room_id = ? AND date = ? AND cancelled_at IS NULL
         AND start_time < ? AND end_time > ?
       ```
       với `(newRoomId, existing.date, existing.end_time, existing.start_time)`.
       Nếu có kết quả -> `409 { error: 'Phòng đã có người đặt trong giờ này' }` (dừng lại, không đụng vào dòng cũ).
    5. Transaction `BEGIN ... COMMIT`:
       - `UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL`
       - `INSERT INTO bookings (room_id, owner, title, date, start_time, end_time) VALUES (?, ?, ?, ?, ?, ?)` với `newRoomId` và giữ nguyên `owner`, `title`, `date`, `start_time`, `end_time`.
    6. Truy vấn lại bản ghi mới bằng `BOOKING_SELECT` theo `newId` và trả `200 { ok: true, booking }`.

### 4.2. Frontend (`src/MyBookings.jsx`)
- Thêm state `savingRoomId` (tương tự `savingId` của `Đổi giờ`) để disable nút khi đang gửi request.
- Cập nhật `submitRoomChange`:
  - Gọi `PATCH /api/bookings/${booking.id}/change-room` với `{ roomId: Number(selectedRoomId) }`.
  - Nếu `!response.ok`: đặt `setChangeRoomError(result.error || 'Không thể đổi phòng')` và giữ nguyên danh sách `bookings`.
  - Nếu thành công: thay thế phần tử có `item.id === booking.id` trong `bookings` bằng `result.booking` (giữ thứ tự sort theo `date`, `startTime`), đóng form (`cancelChangingRoom()`).
- Gỡ bỏ state/thông báo placeholder `changeRoomNotice` của Phiên 1 (và CSS `.booking-edit-notice` nếu không dùng nữa).

### 4.3. Kiểm thử bắt buộc ở Phiên 2 (kèm dữ liệu cụ thể)
Cần kiểm tra và ghi nhận kết quả (kèm bảng dữ liệu từ `npm.cmd run show:bookings`) cho **cả 2 trường hợp**:

1. **Trường hợp thành công**:
   - Dữ liệu: lịch `id = 2` của `Nam` — `Demo cho khách`, đang ở `Phòng Mai` (`room_id = 3`), ngày `2026-12-15`, `14:00–15:30`.
   - Hành động: đổi sang `Phòng Trúc` (`room_id = 2`) — phòng này đang trống vào `2026-12-15 14:00–15:30`.
   - Kỳ vọng:
     - API trả `200` với `booking` mới (`roomId: 2`, `roomName: "Phòng Trúc"`, giữ nguyên ngày/giờ/title/owner).
     - UI cập nhật ngay thẻ lịch sang `Phòng Trúc`.
     - Trong DB (`npm.cmd run show:bookings`): dòng cũ `id = 2` có `cancelled_at != null` (không bị xóa hay sửa `room_id`), và có dòng mới (`id = 4`, `room_id = 2`, `cancelled_at = null`).

2. **Trường hợp trùng phòng đích**:
   - Chuẩn bị dữ liệu trùng: tạo thêm 1 lịch ở phòng đích trùng khung giờ (ví dụ `POST /api/bookings` cho `Hà` đặt `Phòng Sen` (`room_id = 1`) ngày `2026-12-15` lúc `14:30–15:30`, hoặc cho `Nam` đặt `Phòng Mai` ngày `2026-12-14` `13:30–14:30` rồi đổi sang `Phòng Trúc` nơi `Hà` đã có lịch `id = 3` `Phỏng vấn` `13:30–14:30`).
   - Hành động: thử đổi lịch của `Nam` sang phòng đích đã có người đặt trong khung giờ giao nhau.
   - Kỳ vọng:
     - API trả `409` với thông báo lỗi (`"Phòng đã có người đặt trong giờ này"`).
     - UI hiển thị lỗi rõ ràng trong form đổi phòng.
     - Trong DB (`npm.cmd run show:bookings`): lịch cũ của `Nam` vẫn giữ nguyên (`cancelled_at = null`, vẫn ở phòng cũ), không có dòng mới nào được tạo thêm.

---

## 5. Tham chiếu nhanh & Lưu ý Git
- **Các file chính**:
  - `src/MyBookings.jsx` — màn hình Lịch của tôi (chứa UI Đổi phòng, Đổi giờ, Hủy lịch).
  - `src/styles.css` — giao diện chung.
  - `server/index.js` — HTTP API (cổng `5191`, proxy `/api` từ Vite cổng `5190`).
  - `server/db.js` — SQLite schema & dữ liệu mẫu (`server/data.db`, nằm trong `.gitignore`).
  - `server/show-bookings.js` — in bảng `bookings` (`npm.cmd run show:bookings`).
- **Lệnh chạy**:
  - API: `node server/index.js`
  - Frontend: `npm.cmd run dev` (truy cập `http://localhost:5190`)
  - Build: `npm.cmd run build`
  - Xem DB: `npm.cmd run show:bookings`
  - Reset DB về dữ liệu mẫu: xóa file `server/data.db` rồi chạy lại `node server/index.js`.
- **Git**:
  - **Giữ nguyên thư mục `.git`** để người dùng có thể đẩy lên và xem lịch sử trên GitHub.
  - Sau khi hoàn thành Phiên 2, commit gọn gàng các thay đổi (không commit `server/data.db` hay `node_modules/`).
