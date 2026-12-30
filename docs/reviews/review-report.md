# Biên bản review

Phạm vi review: Dự án `ex04/app` (API `server/index.js`, giao diện `src/`, bộ test `tests/`), đối chiếu 8 phát hiện trong `docs/agent-review.md` và quy tắc trong `AGENTS.md`.
Ngày review: 30/12/2026

| # | Phát hiện | Mức agent xếp | Đã kiểm bằng cách nào | Phân loại | Quyết định và lý do |
|---|---|---|---|---|---|
| 1 | `POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên, một nội dung dài vài MB vẫn được lưu. | Cao | Gửi `POST /api/bookings` với `title` dài 2 MB (`"A".repeat(2 * 1024 * 1024)`) → máy chủ trả `201 {"ok":true}` và lưu vào DB. | đã xác nhận | **Chọn sửa.** Mức độ Cao, tái hiện rõ ràng, có nguy cơ tràn bộ nhớ / phình DB khi bị gửi payload lớn, và sửa gọn trong `server/index.js` không xung đột với test hiện có. |
| 2 | Đặt lặp hằng tuần với `weeks` bằng 100 sẽ tạo ra 100 lịch. | Cao | Gửi `POST /api/bookings` với `repeatWeekly: true, weeks: 100` → máy chủ trả `400 {"error":"Số tuần lặp phải là số nguyên từ 2 đến 12"}` (đã kiểm tra tại `server/index.js:142`). | sai | Không sửa; code đã chặn `weeks` ngoài khoảng 2–12. |
| 3 | `GET /api/bookings?owner=...` ghép thẳng tên vào câu SQL, bị SQL injection. | Cao | Gửi `GET /api/bookings?owner=Nam' OR '1'='1` → trả `200 []`; kiểm tra `server/index.js:96` thấy dùng parameterized query `?`. | sai | Không sửa; không có lỗi SQL injection. |
| 4 | Ai cũng hủy được lịch của người khác, không kiểm tra quyền. | Cao | Thử `PATCH /api/bookings/3/cancel` (lịch của Hà) → trả `200` và hủy thành công. Tuy nhiên `AGENTS.md` (mục 6) quy định rõ ứng dụng không có đăng nhập. | đúng nhưng đã biết | Giữ nguyên theo thiết kế trong `AGENTS.md`. |
| 5 | Màn `Lịch của tôi` không có nút đổi giờ dù API đổi giờ đã có. | Trung bình | Kiểm tra `src/MyBookingsView.jsx` và grep `reschedule`/`Đổi giờ` trong `src/` → chỉ có nút `Hủy lịch`, chưa có giao diện gọi `PATCH /api/bookings/:id/reschedule`. | đã xác nhận | Giữ nguyên trong đợt sửa này (tính năng UI mở rộng, không phải lỗi hỏng hệ thống). |
| 6 | Đặt được lịch cho một ngày đã qua. | Trung bình | Gửi `POST /api/bookings` với `date: "2020-01-01"` → trả `201 {"ok":true}`. (Lưu ý: bộ test `tests/booking.api.test.js` hiện cũng đang dùng `POST /api/bookings` với ngày quá khứ để tạo dữ liệu test hủy/đổi giờ). | đã xác nhận | Giữ nguyên trong đợt sửa này để tránh phá vỡ fixture của bộ test hiện có. |
| 7 | Hủy một lịch đã hủy vẫn trả `200`. | Thấp | Gửi `PATCH /api/bookings/3/cancel` lần 2 trên lịch đã hủy → trả `200 {"ok":true,"id":3,"status":"cancelled","cancelledIds":[]}`. | tùy bối cảnh | Giữ nguyên; đây là hành vi idempotent có chủ đích (không cập nhật thêm dòng nào). |
| 8 | Gửi `roomId` không tồn tại vẫn trả `201`, tạo ra lịch không thuộc phòng nào. | Cao | Gửi `POST /api/bookings` với `roomId: 9999` → trả `400 {"error":"Thông tin chưa hợp lệ"}`; đã có test trong `tests/safety.api.test.js`. | sai | Không sửa; API đã kiểm tra `roomId` hợp lệ. |

## Lỗi được chọn để sửa

- **Mục #1:** `POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên.
- **Lý do chọn:** Trong các phát hiện **đã xác nhận** (#1, #5, #6), #1 là lỗi mức **Cao** ảnh hưởng trực tiếp đến độ ổn định/an toàn của máy chủ (một request vài MB vẫn đọc hết vào RAM và ghi vào SQLite), phạm vi sửa tập trung tại `server/index.js`, không đụng giao diện (`AGENTS.md`) và không làm hỏng các test hiện tại.
