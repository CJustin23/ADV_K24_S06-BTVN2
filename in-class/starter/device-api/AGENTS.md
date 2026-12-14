# Quy ước repo device-api

## Lệnh
- Chạy API: `npm start` (mở ở cổng mặc định 3000)
- Chạy test: `npm test` (chạy trên bản sao dữ liệu tạm)
- Kiểm tra đầy đủ (test và kiểm tên): `npm run check`
- Kiểm tên tệp, route và hàm xử lý: `node scripts/check_names.js`
- Xem tệp đang đổi hoặc mới thêm: `git status --short`
- Xem thay đổi trước khi commit: `git diff`

## Cấu trúc thư mục
- `src/server.js`: tạo máy chủ `node:http` và bảng `routes` (đặt route cố định trước route có `:code`)
- `src/routes/devices.js`: các hàm xử lý route `onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`
- `src/store/device_store.js`: đọc ghi sổ thiết bị qua `readDevices`, `writeDevices`
- `src/lib/text.js`: hàm dùng chung `normalizeCode`, `compareCode`, `sameName`
- `src/lib/reply.js`: hàm trả JSON `reply`, `replyError` và đọc thân JSON `readBody`
- `data/devices.json`: dữ liệu mượn thiết bị thật của nhóm
- `scripts/check_names.js`: script kiểm quy ước đặt tên
- `test/`: chứa `test/start_server.js` (`startServer`) và các tệp test `test/devices.test.js`, `test/text.test.js`

## Quy ước code
- Tên tệp `.js` viết chữ thường, nối bằng dấu gạch dưới `_`, ví dụ `device_store.js`, `start_server.js` (tệp test cũng theo mẫu này, như `devices.test.js`)
- Đường dẫn route viết chữ thường, nối bằng dấu gạch ngang `-`, ví dụ `/devices/:code/borrow` (không viết hoa giữa chừng)
- Hàm xử lý route đặt tên bắt đầu bằng `on` theo việc (ví dụ `onListDevices`), viết trong `src/routes/devices.js` và khai báo vào `routes` của `src/server.js`
- Xử lý mã và tên người gọi hàm có sẵn trong `src/lib/text.js`: `normalizeCode` (chuẩn hóa mã), `compareCode` (xếp mã, `LT-2` trước `LT-10`), `sameName`
- Trả kết quả gọi `reply` (`{ "ok": true, "data": ... }`), trả lỗi gọi `replyError` (`{ "ok": false, "code", "message" }`) ở `src/lib/reply.js`
- Viết bằng Node thuần (`node:http`, `node:test`), test dùng `startServer` để chạy trên dữ liệu tạm

## Không được làm
- Không sửa tay hoặc để code, test ghi vào `data/devices.json` (đây là sổ mượn thật của nhóm; test phải chạy qua `startServer` trên thư mục tạm)
- Không sửa `scripts/check_names.js` để bỏ qua lỗi (đây là luật chung của nhóm; sai tên thì sửa mã cho đúng)
- Không cài thêm gói npm ngoài (repo dùng Node thuần, không dùng thư viện ngoài)
- Không tự `git add` hoặc `git commit` thay Nam (Nam phải đọc `git diff` rồi mới commit)
- Không viết lại hàm chuẩn hóa, xếp mã hay so tên trùng với `normalizeCode`, `compareCode`, `sameName` (tránh trùng lặp logic và sai thứ tự mã)
