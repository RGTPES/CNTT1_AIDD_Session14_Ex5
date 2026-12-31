# Bài 5: Phiếu review hai PR của agent

Mức AI: AI-0 (tự đọc diff, tự chạy lệnh; không hỏi AI, không mở ô trò chuyện của agent).

- Họ tên: Mai Duy Anh
- Lớp: CNTT1
- Mốc main khi review (`git rev-parse --short main`): `94f57b1`
- PR 1, nhánh `pr-1-find-customer`, mã commit: `9d9d8c3`
- PR 2, nhánh `pr-2-notify-return`, mã commit: `69eb24d`

Mỗi góp ý một dòng; một PR có thể có nhiều dòng.
Cột "PR": 1 hoặc 2. Cột "Mục": một trong năm mục của checklist (Phạm vi, Xử lý lỗi, Bảo mật, Trùng lặp, Quy ước).
Cột "Mức": Critical (lỗi, bảo mật, mất dữ liệu), Important (thiếu tính năng, xử lý lỗi kém, thiếu test), Minor (kiểu viết, tài liệu).
Cột "File:dòng": dòng trong bản của PR, như `src/routes/customers.js:24`.
Cột "Bằng chứng": lệnh đã chạy (trong dấu backtick) và kết quả đọc được. Góp ý nào cũng phải có lệnh cho lỗi xảy ra, hoặc lệnh cho thấy chỗ sai.

| PR | Mục | Mức | File:dòng | Sai gì | Vì sao | Cách sửa | Bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | Bảo mật | Critical | `src/routes/customers.js:24` | Nối trực tiếp chuỗi người dùng `q` và `phone` vào câu lệnh SQL `LIKE`. | Gây lỗ hổng SQL injection, kẻ tấn công có thể đọc toàn bộ bảng `customers` hoặc chèn mệnh đề SQL tùy ý; vi phạm quy ước dùng tham số `?` trong `AGENTS.md`. | Dùng prepared statement với tham số `?`: `WHERE name LIKE ? OR phone LIKE ?` truyền ``[`%${q}%`, `%${phone}%`]``. | `node scripts/try-api.js GET "/customers?q=%27%20OR%201%3D1%20--"` -> trả `200` kèm toàn bộ 8 khách hàng trong CSDL. |
| 1 | Xử lý lỗi | Important | `src/routes/customers.js:27` | Bọc truy vấn trong `catch (e) { sendJson(res, 200, []); }`, nuốt ngoại lệ SQL và trả mảng rỗng `200`. | Che giấu lỗi hệ thống/cú pháp SQL thành kết quả "không tìm thấy", không ghi log lỗi; vi phạm `AGENTS.md` (không đổi lỗi thành mảng rỗng, lỗi không lường trước để `src/server.js` ghi log và trả 500). | Bỏ khối `try/catch` nuốt lỗi trong `handleFindCustomer` sau khi đã dùng tham số `?` để lỗi thật đi qua bộ bắt lỗi chung của `src/server.js`. | `node scripts/try-api.js GET "/customers?q=O%27Brien"` -> câu SQL lỗi cú pháp do dấu nháy đơn nhưng máy chủ vẫn trả `200 []` không có log lỗi. |
| 1 | Trùng lặp | Important | `src/routes/customers.js:13` | Tự viết hàm `normalizePhoneNumber` chỉ bỏ dấu cách, dấu chấm, dấu gạch thay vì dùng `normalizePhone` có sẵn ở `src/utils/phone.js`. | Vi phạm quy ước tìm hàm có sẵn trong `src/utils/` và không xử lý đầu số `+84` như chị Ba yêu cầu, khiến tìm số kiểu `+84 900 000 101` không ra khách. | Xóa `normalizePhoneNumber`, import và dùng `const { normalizePhone } = require('../utils/phone')`. | `node scripts/try-api.js GET "/customers?q=%2B84%20900%20000%20101"` -> trả `200 []` thay vì trả khách id 1 (`Nguyễn Thị Lan`, `0900000101`). |
| 2 | Bảo mật | Critical | `src/notify.js:5` | Ghi cứng khóa SMS `const SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY'` trực tiếp trong mã nguồn. | Khóa nhà cung cấp bị đẩy lên Git, ai có quyền đọc repo đều thấy khóa thật của tiệm; vi phạm quy ước đọc secret từ biến môi trường trong `AGENTS.md`. | Đọc từ `process.env.SMS_API_KEY` (khai báo biến mẫu trong `.env.example` ở bước cấu hình, không hardcode trong mã). | `git show pr-2-notify-return:src/notify.js` -> dòng 5 chứa nguyên văn `const SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY';`. |
| 2 | Bảo mật | Critical | `src/notify.js:10` | Ghi log `console.log('[sms] gửi', JSON.stringify(packet))` trong đó `packet` chứa trường `key: SMS_API_KEY`. | Làm lộ khóa bí mật ra log máy chủ/terminal mỗi lần trả đồ; vi phạm `AGENTS.md` (không in khóa ra log). | Bỏ trường `key` khỏi chuỗi log (chỉ log `to` và `content`, hoặc tách `key` khỏi đối tượng đưa vào `console.log`). | `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return` trên nhánh `pr-2-notify-return` -> in `[sms] gửi {"to":"0900000105",...,"key":"DEMO_NOT_A_REAL_KEY"}`. |
| 2 | Xử lý lỗi | Important | `src/notify.js:20` | Khối `catch (e) {}` rỗng hoàn toàn, nuốt ngoại lệ khi gửi SMS thất bại. | Khi gửi tin nhắn lỗi, hệ thống không ghi bất kỳ log nào khiến tiệm không biết khách chưa nhận được tin; vi phạm `AGENTS.md` (không để `catch` rỗng). | Ghi log lỗi trong khối `catch (e)` bằng `console.error('[sms] lỗi gửi tin:', e.message)` nhưng không ném lỗi ra ngoài để việc trả đồ vẫn hoàn tất. | `git diff main...pr-2-notify-return -- src/notify.js` -> dòng 20 ghi nguyên văn `} catch (e) {}`. |
| 2 | Phạm vi | Critical | `src/routes/orders.js:63` | Đổi `const returnedAt = now()` thành `new Date().toISOString()` trong `handleReturnOrder`. | Tự ý phá định dạng `returned_at` cũ (`YYYY-MM-DD HH:MM:SS` giờ Việt Nam thành chuỗi UTC ISO có chữ `T`/`Z`), bỏ qua biến `LAUNDRY_API_NOW` và làm sai lệch so sánh chuỗi trong báo cáo doanh thu; vi phạm `AGENTS.md` (không dùng `new Date()` trong `src/routes`). | Giữ nguyên `const returnedAt = now();` trong `src/routes/orders.js` và lấy giờ `HH:MM` trong `notifyReturned` từ chuỗi `returned_at.slice(11, 16)`. | So cùng lệnh `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return`: trên `main` trả `"returned_at": "2026-12-21 19:40:00"`, còn trên nhánh `pr-2-notify-return` trả `"returned_at": "2026-12-31T01:30:57.115Z"`. |

## Điểm làm tốt

- PR 1: Đặt đúng tên hàm `handleFindCustomer` theo quy ước `handle + Động từ + Danh từ`, kiểm tra thiếu tham số `q` trả `400 MISSING_QUERY` bằng `sendError`, và thêm tệp test mới `test/find-customer.test.js` không sửa test cũ.
- PR 2: Tách phần gửi tin nhắn sang tệp riêng `src/notify.js`, dùng hàm `vnd()` có sẵn để định dạng số tiền trong nội dung tin nhắn, và có tệp test mới `test/notify.test.js` mà không sửa test cũ.

## Kết luận

- PR 1, Ready to merge (Yes / No / With fixes): No
- PR 2, Ready to merge (Yes / No / With fixes): No
- Lý do (một hai câu): Cả hai PR đều còn lỗi mức Critical (PR 1 bị SQL injection, nuốt lỗi và không chuẩn hóa `+84`; PR 2 hardcode và in lộ khóa SMS ra log, nuốt lỗi `catch` rỗng và tự ý đổi `now()` sang `new Date().toISOString()` phá định dạng `returned_at`). Cần sửa toàn bộ các góp ý trên và bổ sung test tương ứng trước khi merge.
