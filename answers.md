# Trả lời câu hỏi bài tập (`ex04/app`)

## 1. Biên bản review 8 phát hiện
Xem đầy đủ tại [docs/reviews/review-report.md](docs/reviews/review-report.md).

Tóm tắt phân loại:
- **Đã xác nhận (3):** #1 (không giới hạn kích thước body `POST /api/bookings`), #5 (màn `Lịch của tôi` chưa có nút đổi giờ), #6 (đặt được lịch cho ngày đã qua).
- **Đúng nhưng đã biết (1):** #4 (ai cũng hủy được lịch người khác — theo `AGENTS.md` mục 6 ứng dụng không có đăng nhập).
- **Tùy bối cảnh (1):** #7 (hủy lịch đã hủy trả `200` với `cancelledIds: []` — hành vi idempotent).
- **Sai (3):** #2 (`weeks=100` đã bị chặn `400`), #3 (`?owner=` đã dùng parameterized query `?`, không bị SQLi), #8 (`roomId` không tồn tại đã bị chặn `400`).

## 2. Lỗi đã xác nhận đáng sửa nhất được chọn
- **Chọn mục #1:** `POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên.
- **Lý do:** Đây là lỗi mức **Cao** ảnh hưởng trực tiếp tới an toàn và độ ổn định máy chủ (request vài MB vẫn đọc hết vào bộ nhớ và ghi vào SQLite). Sửa mục #1 nằm gọn trong `POST /api/bookings` ở `server/index.js`, không đụng giao diện (`AGENTS.md`) và không xung đột với fixture ngày quá khứ đang dùng trong `tests/booking.api.test.js`.

## 3. Kiểm tra phạm vi thay đổi (`git diff --stat` / danh sách tệp thay đổi)
Thư mục gốc chưa khởi tạo git trước khi làm bài; đối chiếu thực tế các tệp đã sửa/thêm trong `ex04/app`:
- `server/index.js` (+11/-2 dòng): chỉ thêm giới hạn `MAX_BODY_BYTES = 64 * 1024` (64 KB) cho `POST /api/bookings`, trả `413 {"error":"Dữ liệu gửi lên quá lớn"}`. Các endpoint và mục khác giữ nguyên.
- `tests/safety.api.test.js` (+9 dòng): thêm 1 test `rejects oversized payload on POST /api/bookings with 413`.
- Tài liệu và bằng chứng theo yêu cầu nộp bài: `docs/reviews/review-report.md`, `answers.md`, `ai-log.md`, `evidence/verify-8-findings.txt`, `evidence/npm-test-after-fix.txt`.
- **Kết luận:** Không có tệp nào bị sửa ngoài phạm vi yêu cầu.
