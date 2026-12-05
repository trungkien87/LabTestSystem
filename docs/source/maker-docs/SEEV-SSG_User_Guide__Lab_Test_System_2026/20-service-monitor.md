# Sheet: Service Monitor

Nguồn: `SEEV-SSG_User_Guide__Lab_Test_System_2026.xlsx` · sheet 20/23 · 32 dòng có dữ liệu · ảnh nhúng bị lược: 29

| HƯỚNG DẪN SỬ DỤNG CHỨC NĂNG ĐỌC FILE KẾT QUẢ ĐO<br>GUIDELINES FOR READING MEASUREMENT RESULT FILES |  |  |  |  |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|
| VIII, Service đọc dữ liệu > Chức năng đọc file kết quả đo |  |  |  |  |  |  |  |  |  |  |  |
| Bước<br>Step | Hướng dẫn<br>Instruction |  |  |  | Hình ảnh thao tác<br>Picture |  |  |  |  |  | Chú ý<br>Notes |
| 1 | Khởi động Service được cài tại thiết bị, màn hình Service hiển thị |  |  |  |  |  |  |  |  |  |  |
|  | Có thể truy cập các chức năng khác bằng cách nhấn vào các ô tương ứng trên thanh Menu bên trái |  |  |  |  |  |  |  |  |  |  |
| 2. Các thông tin hiển thị trên màn hình |  |  |  |  |  |  |  |  |  |  |  |
| 2.1 | Khu vực thông tin và thực hiện thao tác chính, bao gồm:<br>1. Thông tin cài đặt của service, trạng thái kết nối<br>2. Các ô nhận thông tin (Mã yêu cầu, Mã nhân viên)<br>3. Các nút thao tác (được trình bày chi tiết trong các bước sau)<br> |  |  |  |  |  |  |  |  |  |  |
| 2.2 | Danh sách yêu cầu: Các yêu cầu đo tại Location + Equipment Type được hiển thị |  |  |  |  |  |  |  |  |  |  |
| 2.3 | Nhật kí thực thi: Lưu lại các thay đổi/thao tác/lỗi trong quá trình đọc file |  |  |  |  |  |  |  |  |  |  |
| 3. Thực hiện đọc file kết quả đo và phán định/Read file and Judgment |  |  |  |  |  |  |  |  |  |  |  |
| 3.1 | Scan Mã yêu cầu bằng mã QR Request No của yêu cầu cần đo<br>Lưu ý: chỉ nhận được các Request đã thực hiện nhận mẫu |  |  |  |  |  |  |  |  |  |  |
| 3.2 | Scan Mã nhân viên bằng ID của người thực hiện đo<br>→ Hệ thống tự động tạo thư mục chứa các file |  |  |  |  |  |  |  |  |  |  |
| 3.3 | Request được scan sẽ cập nhật trạng thái trên web<br>→ màn hình hiển thị mã yêu cầu đang đo |  |  |  |  |  |  |  |  |  |  |
| 3.4 | Nhấn Thư mục để mở folder hệ thống |  |  |  |  |  |  |  |  |  |  |
| 3.5 | Lưu file kết quả đo và các folder/file liên quan vào folder hiển thị trên màn hình |  |  |  |  |  |  |  |  |  |  |
| 3.6 | Trong folder có file và các folder > Nút Đọc tệp hiển thị |  |  |  |  |  |  |  |  |  |  |
| 3.7 | Nhấn Đọc tệp để hệ thống thực hiện đọc tệp + Copy các tệp có trong link Local sang link Server |  |  |  |  |  |  |  |  |  |  |
| 3.8.1 | Khi đọc file thành công hệ thống hiển thị thông báo > Nhấn Đồng ý để xác nhận và đóng hộp thoại<br>1. Request được xóa khỏi danh sách đo<br>2. Trạng thái được cập nhật Hoàn thành/Completed<br>3. Copy các tệp có trong link Local sang link Server |  |  |  |  |  |  |  |  |  |  |
| 3.8.2 | Trong quá trình đọc file thất bại<br>1. Hệ thống thông báo lỗi tại mục Nhật ký thực thi<br>2. Request vẫn ở trạng thái Đang đo/Measuring |  |  |  |  |  |  |  |  |  |  |
| 4. Thực hiện đo lại và đọc file kết quả lần đo lại/Remeasure and Read file result |  |  |  |  |  |  |  |  |  |  |  |
| 4.1 | Scan Mã yêu cầu bằng mã QR Request No của yêu cầu cần đo lại<br>Lưu ý: chỉ nhận được các Request đã thực hiện nhận mẫu |  |  |  |  |  |  |  |  |  | Số lần được đo lại của các Request phụ thuộc vào số lần đã cấu hình tại màn Cài đặt |
| 4.2 | Nếu Request đã được đo thành công trước đó > Hệ thống hiển thị hộp thoại xác nhận đo lại |  |  |  |  |  |  |  |  |  |  |
| 4.3.1 | Xác nhận đo lại > Nhấn Đồng ý |  |  |  |  |  |  |  |  |  |  |
| 4.4.1 | Service xác nhận đo lại, hiển thị ô Scan Mã nhân viên, người dùng scan ID người thực hiện tại đây |  |  |  |  |  |  |  |  |  |  |
| 4.5.1 | Danh sách yêu cầu hiển thị lại thông tin của Request đo lại, số lần đã thực hiện đo và kết quả lần đo trước đó |  |  |  |  |  |  |  |  |  |  |
| 4.3.2 | Đóng hộp thoại/Không đo lại Request > Nhấn Bỏ qua |  |  |  |  |  |  |  |  |  |  |
| 5. Làm mới yêu cầu/Refresh Request |  |  |  |  |  |  |  |  |  |  |  |
| 5.1 | Khi đang thực hiện đo request > Nhấn Làm mới |  |  |  |  |  |  |  |  |  |  |
| 5.2 | Hộp thoại xác nhận làm mới hiển thị |  |  |  |  |  |  |  |  |  |  |
| 5.3.1 | Xác nhận > Nhấn Đồng ý |  |  |  |  |  |  |  |  |  |  |
| 5.4.1 | Trạng thái của Request cập nhật thành Received |  |  |  |  |  |  |  |  |  |  |
| 5.3.2 | Vẫn tiếp tục đo > Nhấn Bỏ qua |  |  |  |  |  |  |  |  |  |  |
