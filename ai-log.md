# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Kiểm và phân loại 8 phát hiện trong `docs/agent-review.md` thành 5 nhóm (`đã xác nhận`, `đúng nhưng đã biết`, `tùy bối cảnh`, `chưa kiểm`, `sai`) bằng cách tự chạy thử thực tế, lập `docs/reviews/review-report.md`. | Agent soạn script kiểm thử cả 7 endpoint case và kiểm tra `src/MyBookingsView.jsx` cho mục #5, phân loại đủ 8 mục vào `docs/reviews/review-report.md`. | Đọc trực tiếp log chạy thử (`evidence/verify-8-findings.txt`) và đối chiếu từng dòng code trong `server/index.js` và `src/MyBookingsView.jsx`. |
| 2 | Chỉ sửa duy nhất lỗi #1 (`POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên), viết test trượt trước (TDD) rồi mới sửa, giữ nguyên các mục khác. | Agent thêm test `rejects oversized payload on POST /api/bookings with 413` vào `tests/safety.api.test.js` (chạy `npm test` thấy trượt `201 !== 413`), sau đó thêm kiểm tra `MAX_BODY_BYTES = 64 * 1024` trong `server/index.js`. | Chạy `npm test` (28/28 test qua) và kiểm tra chỉ có `server/index.js` và `tests/safety.api.test.js` thay đổi về mặt mã nguồn. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Ban đầu cân nhắc chọn sửa mục #6 (đặt lịch ngày quá khứ), nhưng khi kiểm tra `tests/booking.api.test.js` phát hiện bộ test hiện có đang dùng `POST /api/bookings` với `pastDate` để tạo dữ liệu test hủy/đổi giờ.
- Phát hiện bằng cách nào: Đọc trước `tests/booking.api.test.js` (dòng 396–408 và 576–588) trước khi quyết định sửa.
- Đã xử lý và kiểm lại ra sao: Chuyển sang chọn sửa mục #1 (lỗi mức Cao, không xung đột với bộ test cũ) và ghi rõ lý do trong `docs/reviews/review-report.md` và `answers.md`.
