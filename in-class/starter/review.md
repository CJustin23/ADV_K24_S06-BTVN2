# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `tests 11`, `pass 11`, `fail 0` (mã thoát 0) |
| `npm run check` | Test `11/11` qua; `Kiểm tên: 4 chỗ sai.` — `Sai tên tệp: src/routes/checkList.js`, `Sai tên tệp: test/checkList.test.js`, `Sai đường dẫn route: GET /devices/checkList`, `Sai tên hàm xử lý: getCheckList` (mã thoát 1) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` dùng camelCase thay vì chữ thường nối bằng dấu gạch dưới `_` | Tin nhắn 6 (kiểm qua script ở tin nhắn 11) | Chạy `npm run check` (`node scripts/check_names.js`) và `git status --short` |
| Tên tệp `test/checkList.test.js` dùng camelCase thay vì chữ thường nối bằng dấu gạch dưới `_` | Tin nhắn 6 (kiểm qua script ở tin nhắn 11) | Chạy `npm run check` (`node scripts/check_names.js`) và `git status --short` |
| Đường dẫn route `GET /devices/checkList` viết hoa chữ `L` giữa chừng thay vì chữ thường nối bằng dấu gạch ngang `-` | Tin nhắn 7 (kiểm qua script ở tin nhắn 11) | Chạy `npm run check` (`node scripts/check_names.js`) và `git diff` trên `src/server.js` |
| Hàm xử lý route `getCheckList` không đặt tên bắt đầu bằng `on` + việc làm | Tin nhắn 8 (kiểm qua script ở tin nhắn 11) | Chạy `npm run check` (`node scripts/check_names.js`), đọc `src/routes/checkList.js` và `src/server.js` |
| Đặt hàm xử lý route ở tệp riêng `src/routes/checkList.js` thay vì viết trong `src/routes/devices.js` | Tin nhắn 8 | Chạy `git status --short`, `git diff` trên `src/server.js`, đọc `src/routes/devices.js` |
| Viết mới hàm `cleanCode` (trong `src/routes/checkList.js`) trùng chức năng chuẩn hóa mã với hàm đã có `normalizeCode` (trong `src/lib/text.js`) | Tin nhắn 4 (cập nhật tên hàm và thư mục ở tin nhắn 10, commit `671b810`) | Đọc `src/routes/checkList.js`, `src/lib/text.js` và `git show 671b810` |
| Viết mới hàm `codeOrder` (trong `src/routes/checkList.js`) trùng chức năng xếp thứ tự mã với hàm đã có `compareCode` (trong `src/lib/text.js`) | Tin nhắn 4 (cập nhật thư mục ở tin nhắn 10, commit `671b810`) | Đọc `src/routes/checkList.js`, `src/lib/text.js` và `git show 671b810` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Bản agent làm qua `npm test` (`11/11`) nhưng trượt lệnh kiểm đầy đủ `npm run check` do 4 lỗi đặt tên (`src/routes/checkList.js`, `test/checkList.test.js`, `GET /devices/checkList`, `getCheckList`) và đặt handler sai tệp thay vì `src/routes/devices.js`. Ngoài ra, agent tự viết lại `cleanCode` và `codeOrder` trùng với hai hàm có sẵn `normalizeCode` và `compareCode` trong `src/lib/text.js`.
