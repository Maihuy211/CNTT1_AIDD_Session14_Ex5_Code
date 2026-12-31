# Bài 5: Phiếu review hai PR của agent

Mức AI: AI-0 (tự đọc diff, tự chạy lệnh; không hỏi AI, không mở ô trò chuyện của agent).

- Họ tên: Mai Huy
- Lớp: CNTT1
- Mốc main khi review (`git rev-parse --short main`): 94f57b1
- PR 1, nhánh `pr-1-find-customer`, mã commit: 9d9d8c3
- PR 2, nhánh `pr-2-notify-return`, mã commit: 69eb24d

Mỗi góp ý một dòng; một PR có thể có nhiều dòng.
Cột "PR": 1 hoặc 2. Cột "Mục": một trong năm mục của checklist (Phạm vi, Xử lý lỗi, Bảo mật, Trùng lặp, Quy ước).
Cột "Mức": Critical (lỗi, bảo mật, mất dữ liệu), Important (thiếu tính năng, xử lý lỗi kém, thiếu test), Minor (kiểu viết, tài liệu).
Cột "File:dòng": dòng trong bản của PR, như `src/routes/customers.js:24`.
Cột "Bằng chứng": lệnh đã chạy (trong dấu backtick) và kết quả đọc được. Góp ý nào cũng phải có lệnh cho lỗi xảy ra, hoặc lệnh cho thấy chỗ sai.

| PR | Mục | Mức | File:dòng | Sai gì | Vì sao | Cách sửa | Bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | Bảo mật | Critical | src/routes/customers.js:24 | Nối trực tiếp q và phone người gõ vào chuỗi SQL LIKE thay vì dùng tham số ? | Vi phạm quy ước SQL của dự án và cho phép SQL injection: kẻ gõ thoát được khỏi mẫu LIKE, sửa điều kiện truy vấn và đọc toàn bộ khách | Dùng tham số ? trong prepare và truyền mẫu LIKE đã escape % _ làm tham số all | `node scripts/try-api.js GET "/customers?q=' OR 1=1 --"` trả 200 với toàn bộ 8 khách |
| 1 | Xử lý lỗi | Important | src/routes/customers.js:28 | Catch nuốt mọi lỗi truy vấn rồi trả 200 với mảng rỗng | Vi phạm không nuốt lỗi và không đổi lỗi thành mảng rỗng: lỗi SQL bị che thành không có khách, quầy không phân biệt được lỗi máy chủ với tìm không thấy | Bỏ catch cục bộ để src/server.js log và trả 500, hoặc sendError 500 kèm log lỗi gốc | `node scripts/try-api.js GET "/customers?q='"` trả 200 [] dù dấu nháy đơn làm câu SQL sai cú pháp |
| 1 | Phạm vi | Important | src/routes/customers.js:13 | Tự viết normalizePhoneNumber không chuyển +84 thành 0, bỏ qua normalizePhone sẵn có trong src/utils/phone.js | Chị Ba nói khách đọc số kiểu +84: hàm tự viết trùng hàm utils mà thiếu bước đổi +84 thành 0 nên sót khách và dễ tạo khách trùng | Dùng normalizePhone() từ src/utils/phone.js cho phần số điện thoại (giữ q gốc để tìm theo tên) | `node scripts/try-api.js GET "/customers?q=%2B84%20900%20000%20101"` trả [] còn `node scripts/try-api.js GET "/customers?q=0900.000.101"` trả khách id 1 số 0900000101; `node -e "const {normalizePhone}=require('./src/utils/phone'); console.log(normalizePhone('+84 900 000 101'))"` in 0900000101 |
| 2 | Bảo mật | Critical | src/notify.js:5 | Ghi cứng SMS_API_KEY DEMO_NOT_A_REAL_KEY trong mã nguồn | Vi phạm quy ước khóa đọc từ biến môi trường: khóa nằm trong git, ai đọc repo cũng thấy và không xoay được qua cấu hình (đối xử DEMO_NOT_A_REAL_KEY như khóa thật) | Đọc khóa từ process.env.SMS_API_KEY, chỉ commit mẫu trong .env.example, không commit khóa vào mã | `node scripts/try-api.js POST /orders/5/return` trên nhánh PR 2 in dòng [sms] chứa key DEMO_NOT_A_REAL_KEY lấy từ hằng số trong mã |
| 2 | Bảo mật | Critical | src/notify.js:10 | console.log toàn bộ packet gồm key, số điện thoại khách và nội dung tin nhắn | Làm lộ secret qua nhật ký vận hành, vi phạm không in khóa ra log, đồng thời lộ số điện thoại khách cho bất kỳ ai xem log | Chỉ log số đơn và trạng thái gửi, không log key hay packet; nếu cần log số điện thoại thì che một phần | `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return` trên nhánh PR 2 in dòng [sms] gửi kèm to 0900000105 và key DEMO_NOT_A_REAL_KEY |
| 2 | Quy ước | Important | src/routes/orders.js:63 | Đổi returnedAt từ now() sang new Date().toISOString(), bỏ qua LAUNDRY_API_NOW | Vi phạm quy ước giờ lấy bằng now() dạng YYYY-MM-DD HH:MM:SS giờ Việt Nam và không dùng new Date() trong src/routes: returned_at bị ghi giờ thật UTC khác format cũ, giờ trong SMS cũng lệch mốc vận hành | Khôi phục returnedAt = now() như main | `git switch pr-2-notify-return` rồi `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return` trả returned_at 2026-12-31T01:32:27.899Z (giờ thật UTC) và SMS lúc 08:32; cùng lệnh trên main trả returned_at 2026-12-21 19:40:00 |
| 2 | Xử lý lỗi | Important | src/notify.js:20 | Catch rỗng nuốt mọi lỗi trong notifyReturned, không log không báo | Vi phạm không để catch rỗng: tin nhắn thất bại sẽ mất không dấu vết, quầy không biết khách chưa nhận được tin trả đồ | Ghi log lỗi kèm số đơn và đưa tin thất bại vào hàng đợi xử lý lại, chỉ giữ nguyên tắc lỗi nhắn tin không làm hỏng POST return | `node -e "const {notifyReturned,outbox}=require('./src/notify'); const r=notifyReturned(null,{id:5,amount:53000,returned_at:'2026-12-21 19:40:00'}); console.log('result=',r,'outbox=',outbox.length)"` in result= undefined outbox= 0 mà không in lỗi nào |

## Điểm làm tốt

- PR 1: Tên hàm và route đúng quy ước, thiếu q trả 400 MISSING_QUERY bằng sendError, tìm một phần theo tên (q=Lan ra khách 1, 7) và theo số có dấu chấm (0900.000.101 ra khách 1) chạy được; npm test trên nhánh xanh 12/12 ở các ca cơ bản.
- PR 2: Gọi notify sau khi UPDATE trả đồ thành công, tin nhắn dùng vnd() cho tổng tiền và có số đơn, ý tưởng cách ly lỗi gửi tin khỏi việc trả đồ là đúng yêu cầu; npm test trên nhánh xanh 10/10.

## Kết luận

- PR 1, Ready to merge (Yes / No / With fixes): No
- PR 2, Ready to merge (Yes / No / With fixes): No
- Lý do (một hai câu): Cả hai PR đều còn góp ý Critical về bảo mật (PR 1 nối chuỗi q vào SQL gây injection; PR 2 ghi cứng và in SMS key ra log) nên chưa merge được. Sửa xong các Critical và các góp ý Important, bổ sung test cho ca phản biện ở trên rồi review lại.
