## Lệnh

- `npm start` — Mở API ở cổng 3000 mặc định; xem danh sách bằng GET /devices.
- `npm test` — Chạy bộ test hành vi của API và các hàm dùng chung.
- `npm run check` — Chạy test và kiểm tên. Phải qua lệnh này trước khi báo xong; test xanh chưa đủ.

## Cấu trúc thư mục

- `src/server.js` chứa bảng `routes`; khai báo đường dẫn cố định trước đường dẫn có tham số như `:code`.
- `src/routes/devices.js` chứa các hàm xử lý route thiết bị; `src/store/device_store.js` phụ trách đọc và ghi dữ liệu.
- `src/lib/text.js` cung cấp `normalizeCode`, `compareCode` và `sameName`.
- `src/lib/reply.js` cung cấp `reply`, `replyError` và `readBody`.
- `test/` chứa test; `test/start_server.js` sao chép dữ liệu sang thư mục tạm và mở API trên cổng trống khi test.

## Quy ước code

- Tên tệp JavaScript trong `src/` và `test/` viết chữ thường, nối từ bằng dấu gạch dưới: `device_store.js`, `devices.test.js`.
- Đoạn cố định trong đường dẫn API viết chữ thường, nối từ bằng dấu gạch ngang; tên tham số viết chữ thường, như `:code` trong `/devices/:code/borrow`.
- Đặt tên hàm xử lý route bằng `on` rồi đến tên hành động bắt đầu bằng chữ hoa, như `onListDevices`; đăng ký hàm trong bảng `routes`.
- Dùng lại `normalizeCode` để chuẩn hóa mã, `compareCode` để xếp mã theo phần chữ rồi phần số và `sameName` để so tên người. Không viết lại các hàm này.
- Trả thành công bằng `reply` với các trường `ok: true` và `data`; trả lỗi bằng `replyError` với `ok: false`, `code` và `message`.

## Không được làm

- Không sửa tay hay ghi thử vào `data/devices.json` vì đó là sổ mượn thật; dùng bản sao tạm khi test.
- Không sửa `scripts/check_names.js` để bỏ qua lỗi vì đây là bộ kiểm chung của nhóm; nếu bị báo sai thì sửa tên trong mã.
- Không cài thêm gói npm vì API dùng thư viện có sẵn của Node.js và không cần phụ thuộc ngoài.
- Không tự commit thay người phụ trách vì họ cần đọc diff trước khi commit.
