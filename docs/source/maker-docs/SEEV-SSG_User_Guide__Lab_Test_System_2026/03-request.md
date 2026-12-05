# Sheet: Request

Nguồn: `SEEV-SSG_User_Guide__Lab_Test_System_2026.xlsx` · sheet 3/23 · 44 dòng có dữ liệu · ảnh nhúng bị lược: 38

| HƯỚNG DẪN SỬ DỤNG CHỨC NĂNG QUẢN LÝ YÊU CẦU ĐO<br>GUIDELINES FOR USING THE MEASUREMENT REQUEST MANAGEMENT FUNCTION |  |  |  |  |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|
| II, Hướng dẫn sử dụng các màn hình Monitor > Quản lý Yêu cầu đo |  |  |  |  |  |  |  |  |  |  |  |
| Bước<br>Step | Hướng dẫn<br>Instruction |  |  |  | Hình ảnh thao tác<br>Picture |  |  |  |  |  | Chú ý<br>Notes |
| 1 | Hiển thị màn hình Request<br>Request No. được tự động tạo theo định dạng RYYMMDD_XXXX, trong đó<br>+ YY là 2 số cuối của năm<br>+ MM là tháng<br>+ DD là ngày<br>+ XXXX là số thứ tự Request trong ngày.<br>Ví dụ: Request thứ 12 ngày 01/07/2026 → R260701_0012 |  |  |  |  |  |  |  |  |  |  |
| 2. Tìm kiếm/Search |  |  |  |  |  |  |  |  |  |  |  |
| 2.1 | Nhấn vào Search Filter để hiển thị các thông tin tìm kiếm |  |  |  |  |  |  |  |  |  |  |
| 2.2 | Có thể nhập thông tin tìm kiếm:<br>- Nhập Request No<br>- Chọn Stage Name<br>- Chọn Machine ID theo công đoạn<br>- Nhập Indi Number<br>- Chọn Item Code<br>- Chọn Status<br>- Chọn ngày From - To nếu không chọn mặc định 7 ngày gần nhất |  |  |  |  |  |  |  |  |  |  |
| 2.3 | Nhấn Search > Hiển thị các thông tin trùng khớp |  |  |  |  |  |  |  |  |  |  |
| 2.4 | Nhấn Clear > Hiển thị màn hình mặc định |  |  |  |  |  |  |  |  |  |  |
| 3. Tạo yêu cầu/Create Request |  |  |  |  |  |  |  |  |  |  |  |
| 3.1 | Nhấn Create Request trên góc phải màn hình |  |  |  |  |  |  |  |  |  |  |
| 3.2 | Màn hình Create Request hiển thị |  |  |  |  |  |  |  |  |  |  |
|  | Có thể nhấn View Detail để xem các nội dung đo và tiêu chuẩn được cài đặt cho Stage Name + Item Code + Sequence khi tạo yêu cầu |  |  |  |  |  |  |  |  |  |  |
| 3.3.1 | Nhấn chọn vào Machine ID > Scan Machine ID |  |  |  |  |  |  |  |  |  |  |
| 3.4.1 | Scan thành công, hệ thống tự động lấy được dữ liệu Machine Name và Stage Name |  |  |  |  |  |  |  |  |  |  |
| 3.5.1 | Scan Indication Number tại ô nhập tương ứng |  |  |  |  |  |  |  |  |  |  |
| 3.6.1 | Scan thành công, hệ thống tự động lấy được dữ liệu:<br>+ Item Name: Check từ Item Code<br>+ Item Code: Cắt từ Indication Number<br>+ Lot No: Cắt từ Indication Number<br>+ Build: Được nhập theo Item Code (đã nhập tại màn Quản lý Item) |  |  |  |  |  |  |  |  |  |  |
| 3.7.1 | Dựa trên thông tin Stage Name + Item Code > Hệ thống hiển thị danh sách Sequence (đã khai báo tại IPQC Spec) |  |  |  |  |  |  |  |  |  |  |
| 3.8.1 | Chọn Sequence cần tạo Request |  |  |  |  |  |  |  |  |  |  |
| 3.9.1 | Dựa trên nhóm dữ liệu Stage Name + ItemCode + Sequence, hệ thống lấy dữ liệu như sau:<br>1. Stage Name → Nội dung đo / Thiết bị / Vị trí<br>2. Stage Name + ItemCode + Sequence → Tiêu chuẩn / Leadtime<br>3. Deadline = Thời điểm chọn Sequence + Leadtime (phút) |  |  |  |  |  |  |  |  |  |  |
| 3.10.1 | Có thể nhập Comment hoặc bỏ trống |  |  |  |  |  |  |  |  |  |  |
| 3.11.1 | Kiểm tra các thông tin hiển thị > Nhấn Save để tạo Request<br>Lưu ý: Nếu Stage + IndiNumber + Sequence này đã được tạo Request trước đấy (trừ các request đã Cancel) → hệ thống sẽ chặn không cho tạo lại |  |  |  |  |  |  |  |  |  |  |
| 3.12.1 | Yêu cầu được tạo thành công, có trạng thái Requested |  |  |  |  |  |  |  |  |  |  |
| 3.11.2 | Nhấn Clear để xóa các thông tin nhanh chóng |  |  |  |  |  |  |  |  |  |  |
| 3.3.2 | Nhấn Back để quay lại màn hình theo dõi yêu cầu |  |  |  |  |  |  |  |  |  |  |
| 4. In mã yêu cầu đính kèm mẫu đo/Print QR Code |  |  |  |  |  |  |  |  |  |  |  |
| 4.1 | Tại màn Request, tích vào ô vuông ☐ bên trái Request cần tạo QR Code |  |  |  |  |  |  |  |  |  |  |
| 4.2 | Nhấn Print QR Code để thực hiện in mã QR của Request |  |  |  |  |  |  |  |  |  |  |
| 4.3 | Hệ thống hiển thị hộp thoại in trên trình duyệt FireFox |  |  |  |  |  |  |  |  |  |  |
| 4.3 | Hệ thống hiển thị hộp thoại in trên trình duyệt Microsoft Edge |  |  |  |  |  |  |  |  |  |  |
| 4.5.1 | Kiểm tra các thông tin  > Nhấn Print tại máy có kết nối tới máy in QR |  |  |  |  |  |  |  |  |  |  |
| 4.5.2 | Nếu người dùng không in nữa, hoặc bổ sung thêm QR để in > Nhấn Cancel và thực hiện chọn lại |  |  |  |  |  |  |  |  |  |  |
| 5. Xem thông tin chi tiết của yêu cầu và các trạng thái hiển thị/Detail and Status |  |  |  |  |  |  |  |  |  |  |  |
| 5.1 | Có thể thực hiện tìm kiếm để có thể rút gọn số lượng hiển thị trên màn hình |  |  |  |  |  |  |  |  |  |  |
| 5.2 | Nhấn Detail tại request cần xem thông tin |  |  |  |  |  |  |  |  |  |  |
| 5.3 | Hộp thoại thông tin chi tiết hiển thị<br>1 Location + 1 Equipment Type = 1 Detail của Request |  |  |  |  |  |  |  |  |  |  |
| 5.4 | Với Request mới tạo yêu cầu, chưa nhận mẫu tại Location nào sẽ hiển thị Requested<br>Hiển thị nút Cancel Request cho phép người dùng hủy yêu cầu |  |  |  |  |  |  |  |  |  |  |
| 5.5 | Request Detail đã nhận mẫu, chưa thực hiện đo hiển thị Received |  |  |  |  |  |  |  |  |  |  |
| 5.6 | Request Detail đã được scan tại Service để thực hiện đo hiển thị Measuring:<br>+ Equipment ID: Mã của thiết bị đã scan mẫu<br>+ Operator ID: Của người thực hiện đo<br>+ Error Log: Nếu quá trình đọc file bị lỗi sẽ hiển thị |  |  |  |  |  |  |  |  |  |  |
| 5.7 | Request Detail đã hoàn thành đo, có kết quả trả về hiển thị Finished:<br>+ Equipment ID: Mã của thiết bị đo<br>+ Operator ID: của người thực hiện đo cuối cùng<br>+ Judgment: Kết quả khi đọc file thành công |  |  |  |  |  |  |  |  |  |  |
| 5.8 | Thời điểm hiện tại > Deadline, Request chuyển sang Delayed → Nhấn Cancel Request để hủy |  |  |  |  |  |  |  |  |  |  |
| 5.9.1 | Nhấn ngoài hộp thoại > Hệ thống đóng hộp thoại Detail |  |  |  |  |  |  |  |  |  |  |
| 5.9.2 | Nhấn Detail tại cột Action để xem chi tiết kết quả đo |  |  |  |  |  |  |  |  |  |  |
| 5.10.2 | Màn hình Request Detail Content hiển thị:<br>+ Hiển thị các thông tin của Request<br>+ Nội dung đo của Request<br>+ Các giá trị đo và kết quả phán định (nếu đã thực hiện đo) |  |  |  |  |  |  |  |  |  |  |
