# Sheet: IPQC Spec ItemCode_draft

Nguồn: `SEEV-SSG_User_Guide__Lab_Test_System_2026.xlsx` · sheet 19/23 · 38 dòng có dữ liệu · ảnh nhúng bị lược: 31

| HƯỚNG DẪN SỬ DỤNG CHỨC NĂNG QUẢN LÝ TIÊU CHUẨN IPQC CHO ITEM CODE<br>GUIDELINES FOR USING THE IPQC SPEC FOR ITEM CODE MANAGEMENT FUNCTION |  |  |  |  |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|
| VII, Hướng dẫn sử dụng chức năng IPQC > Quản lý Tiêu chuẩn IPQC cho Item Code |  |  |  |  |  |  |  |  |  |  |  |
| Bước<br>Step | Hướng dẫn<br>Instruction |  |  |  | Hình ảnh thao tác<br>Picture |  |  |  |  |  | Chú ý<br>Notes |
| 1 | Hiển thị màn hình IPQC Spec for ItemCode Management |  |  |  |  |  |  |  |  |  | Khai báo tiêu chuẩn đo cho các nội dung IPQC đã khai báo.<br>Khi tạo tiêu chuẩn tại màn Spec for ItemName, hệ thống tự động tạo các tiêu chuẩn cho các ItemCode thuộc ItemName.<br>Tag Common là các dữ liệu tạo bởi ItemName.<br>Tag Individual là các dữ liệu đã có chỉnh sửa. |
| 2. Tìm kiếm/Search |  |  |  |  |  |  |  |  |  |  |  |
| 2.1 | Chọn Stage Name để hệ thống hiển thị các thông tin |  |  |  |  |  |  |  |  |  |  |
| 2.2 | Nhập thêm thông tin tìm kiếm (không bắt buộc):<br>- Chọn Item Name (đã nhập tại màn quản lý Item)<br>- Chọn Item Code (khai báo theo Item Name) |  |  |  |  |  |  |  |  |  |  |
| 2.3 | Nhấn Clear > Hiển thị màn hình mặc định |  |  |  |  |  |  |  |  |  |  |
| 3. Xem chi tiết tiêu chuẩn IPQC cho ItemName/Detail IPQC Spec for ItemName |  |  |  |  |  |  |  |  |  |  |  |
| 3.1 | Chọn Stage Name tại màn quản lý |  |  |  |  |  |  |  |  |  |  |
| 3.2 | Nhấn Detail tại dữ liệu tiêu chuẩn cần xem |  |  |  |  |  |  |  |  |  |  |
| 3.3 | Hệ thống hiển thị chi tiết và fill các thông tin cũ chính xác |  |  |  |  |  |  |  |  |  |  |
|  | Có thể lọc thông tin cho dễ theo dõi:<br>- Chọn Location<br>- Chọn Equipment Type |  |  |  |  |  |  |  |  |  |  |
|  | Có thể chọn:<br>Expand All: Hiển thị toàn bộ Side A, Side B của các content<br>Collapse All: Thu gọn hiển thị của Side A, Side B |  |  |  |  |  |  |  |  |  |  |
| 3.4 | Nhấn Back để quay lại màn quản lý |  |  |  |  |  |  |  |  |  |  |
| 4. Cập nhật tiêu chuẩn IPQC cho ItemName/Updatel IPQC Spec for ItemName |  |  |  |  |  |  |  |  |  |  |  |
| 4.1 | Tại màn Detail, nhấn Edit để chỉnh sửa tiêu chuẩn |  |  |  |  |  |  |  |  |  |  |
| 4.2 | Màn hình Update fill các dữ liệu đã khai báo chính xác |  |  |  |  |  |  |  |  |  |  |
|  | Có thể chọn:<br>Expand All: Hiển thị toàn bộ Side A, Side B của các content<br>Collapse All: Thu gọn hiển thị của Side A, Side B |  |  |  |  |  |  |  |  |  |  |
|  | Có thể lọc thông tin cho dễ theo dõi:<br>- Chọn Location<br>- Chọn Equipment Type |  |  |  | e |  |  |  |  |  |  |
| 4.3.1 | Người dùng nhập các thông tin:<br>- Nhập Sequence<br>- Nhập Unit<br>- Nhập Leadtime: được tính bằng phút |  |  |  |  |  |  |  |  |  |  |
|  | Dữ liệu kết hợp: Stage name + ItemName + Sequence<br>+ Nếu thay đổi Sequence > Tạo thành tiêu chuẩn khác<br>+ Nếu giữ nguyên Sequence > Chỉ cập nhật thay đổi tiêu chuẩn hiện tại |  |  |  |  |  |  |  |  |  |  |
| 4.4.1 | Nhấn Active tại nội dung có tiêu chuẩn theo Equipment Type<br>-> Cho phép nhập tiêu chuẩn<br>-> Có thể nhập riêng Side A/B hoặc cả 2 Side |  |  |  |  |  |  |  |  |  |  |
| 4.5.1 | 1. Nhập các giá trị theo điều kiện:<br>X Spec: LL<LCL<CENTER<UCL<UL<br>R Spec: UCL<UL<br>2. Khi nhập LL/UL > hiển thị LCL/UCL tương ứng<br>3. Chỉ cần nhập UL hoặc LL khi Active<br>4. Có thể không nhập R Spec |  |  |  |  |  |  |  |  |  |  |
|  | Nếu có tiêu chuẩn Side B, thực hiện tương tự |  |  |  |  |  |  |  |  |  |  |
| 4.6.1 | Bắt buộc nhập Reason/Lý do thay đổi thông tin |  |  |  |  |  |  |  |  |  |  |
| 4.7.1 | Sau khi nhập đủ thông tin (active ít nhất 1 tiêu chuẩn content của equipment type, side bất kì) > Nhấn Save để lưu |  |  |  |  |  |  |  |  |  |  |
| 4.8.1 | Hộp thoại xác nhận hiển thị |  |  |  |  |  |  |  |  |  |  |
| 4.9.1.1 | Xác nhận > Nhấn OK<br> |  |  |  |  |  |  |  |  |  |  |
|  | [Tại màn hình quản lý]<br>Cập nhật thành công, ItemCode được cập nhật tại màn hình này sẽ có tag Individual<br>Khi update tại ItemName sẽ không bị ghi đè dữ liệu |  |  |  |  |  |  |  |  |  |  |
| 4.9.2.1 | Không lưu các khai báo này, cần chỉnh thêm > Nhấn Cancel |  |  |  |  |  |  |  |  |  |  |
| 4.3.2 | Nhấn Back để quay lại màn quản lý |  |  |  |  |  |  |  |  |  |  |
| 5. Xem lịch sử chỉnh sửa của tiêu chuẩn IPQC cho ItemName/History Record |  |  |  |  |  |  |  |  |  |  |  |
| 5.1 | Nhấn History Summary trên góc phải màn hình |  |  |  |  |  |  |  |  |  |  |
| 5.2 | Màn hình History Summary hiển thị |  |  |  |  |  |  |  |  |  |  |
| 5.3 | Người dùng có thể thực hiện tìm kiếm tương tự màn Quản lý tiêu chuẩn IPQC cho ItemName |  |  |  |  |  |  |  |  |  |  |
| 5.4 | Nhấn Detail tại Lịch sử cần xem |  |  |  |  |  |  |  |  |  |  |
| 5.5 | Hộp thoại chi tiết lịch sử hiển thị |  |  |  |  |  |  |  |  |  |  |
