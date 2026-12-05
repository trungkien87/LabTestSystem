# Sheet: E3_Category

Nguồn: `SEEV-SSG_TestCase_Lab_Test_20261123.xlsx` · sheet 8/14 · 31 dòng có dữ liệu · ảnh nhúng bị lược: 25

| STT | Tên trường hợp kiểm thử | Các bước thực hiện | Dữ liệu kiểm tra | Đầu ra mong muốn | Kết quả | Yêu cầu thay đổi | Hình ảnh thực tế |
|---|---|---|---|---|---|---|---|
| E | MASTER DATA |  |  |  |  |  |  |
| III | Quản lý Danh mục thiết bị - Equipment Category Management |  |  |  |  |  |  |
| E3_001 | Kiểm tra giao diện của chức năng | 1. Truy cập màn hình Quản lý Danh mục thiết bị<br>2. Kiểm tra giao diện theo yêu cầu:<br> - Hiển thị đủ các máy đã khai báo<br> - Kích thước các control, label căn chỉnh đúng<br> - Nội dung đúng chính tả, đúng font<br> - Title trang đúng yêu cầu | OperatorID: 00000<br>Password: 1 | 2. Hiển thị đúng yêu cầu đề ra | PASS |  |  |
| E3_002 | Kiểm tra hiển thị theo các tài khoản phân quyền khác nhau | 1. Truy cập bằng tài khoản được phân quyền | OperatorID: 01711<br>Password: 1 | 1. Hiển thị các chức năng được phân quyền | PASS |  |  |
| E3_003 | Kiểm tra khi ẩn/hiện thông tin tìm kiếm | 1. Tại màn hình Quản lý Danh mục thiết bị<br>2. Nhấn icon |  | 2. Hiển thị/Ẩn thông tin tìm kiếm | PASS |  |  |
| E3_004 | Kiểm tra nhập Danh mục thiết bị không có dữ liệu | 1. Nhập Danh mục thiết bị không tồn tại<br>2. Nhấn Tìm kiếm | Danh mục: Test | 2. Không có bản ghi trùng khớp | PASS |  |  |
| E3_005 | Kiểm tra nhập Danh mục thiết bị gần đúng | 1. Nhập Danh mục thiết bị<br>2. Nhấn Tìm kiếm | Danh mục thiết bị: Kiểm tra | 2. Hiển thị các bản ghi trùng khớp | PASS |  |  |
| E3_006 | Kiểm tra nhập Danh mục thiết bị chính xác | 1. Nhập Danh mục thiết bị<br>2. Nhấn Tìm kiếm | Danh mục thiết bị: Máy nén | 2. Hiển thị đúng bản ghi | PASS |  |  |
| E3_007 | Kiểm tra khi nhấn Đặt lại | 1. Thực hiện tìm kiếm<br>2. Nhấn Đặt lại |  | 2. Hiển thị màn hình mặc định, các trường thông tin được xóa | PASS |  |  |
| III.1 | Insert - Chức năng Thêm mới |  |  |  |  |  |  |
| E3_008 | Kiểm tra giao diện của chức năng | 1. Truy cập màn hình Thêm mới<br>2. Kiểm tra giao diện theo yêu cầu:<br> - Hiển thị đủ các thông tin cần nhập<br>- Thông tin bắt buộc hiển thị thêm dấu *<br> - Kích thước các control, label căn chỉnh đúng<br> - Nội dung đúng chính tả, đúng font<br> - Title trang đúng yêu cầu |  | 2. Hiển thị đúng yêu cầu đề ra | PASS |  |  |
| E3_009 | Thêm mới khi bỏ trống Danh mục thiết bị | 1. Bỏ trống Danh mục thiết bị<br>2. Nhấn Lưu |  | 2. Yêu cầu nhập Danh mục thiết bị | PASS |  |  |
| E3_010 | Thêm mới khi trùng Danh mục thiết bị | 1. Nhập Danh mục thiết bị trùng<br>2. Nhấn Lưu | Danh mục thiết bị trùng: Máy đo | 2. Thông báo trùng, yêu cầu nhập lại | PASS |  |  |
| E3_011 | Thêm mới khi Danh mục thiết bị hợp lệ, không trùng thông tin nào | 1. Nhập Danh mục thiết bị<br>2. Nhấn Lưu | Danh mục thiết bị: Checking Category | 2. Lưu toàn bộ thông tin thành công | PASS |  |  |
| E3_012 | Thêm mới khi nhập Mô tả | 1. Nhập Danh mục thiết bị<br>2. Nhập Mô tả<br>3. Nhấn Lưu | Danh mục thiết bị: Checking Category | 3. Lưu thành công, cột Mô tả view đúng thông tin đã nhập | PASS |  |  |
| III.2 | Update/Edit - Chức năng Cập nhật |  |  |  |  |  |  |
| E3_013 | Kiểm tra giao diện của chức năng | 1. Truy cập màn hình Cập nhật bằng icon tại dòng cần cập nhật<br>2. Kiểm tra giao diện theo yêu cầu:<br>- Dữ liệu được fill vào các trường thông tin chính xác, Mã danh mục khóa lại không cho người dùng thao tác<br> - Hiển thị đủ các thông tin cần nhập<br>- Thông tin bắt buộc hiển thị thêm dấu *<br> - Kích thước các control, label căn chỉnh đúng<br> - Nội dung đúng chính tả, đúng font<br> - Title trang đúng yêu cầu |  | 2. Hiển thị đúng yêu cầu đề ra | PASS |  |  |
| E3_014 | Cập nhật khi bỏ trống Danh mục thiết bị | 1. Bỏ trống Danh mục thiết bị<br>2. Nhấn Lưu |  | 2. Yêu cầu nhập Danh mục thiết bị | PASS |  |  |
| E3_015 | Cập nhật khi bỏ trống Lý do | 1. Nhập Danh mục thiết bị<br>2. Bỏ trống Lý do<br>3. Nhấn Lưu | Danh mục thiết bị trùng: Máy đo | 3. Yêu cầu nhập Lý do | PASS |  |  |
| E3_016 | Cập nhật khi trùng Danh mục thiết bị | 1. Nhập Danh mục thiết bị trùng<br>2. Nhập Lý do<br>3. Nhấn Lưu | Danh mục thiết bị trùng: Máy đo | 3. Thông báo trùng, yêu cầu nhập lại | PASS |  |  |
| E3_017 | Cập nhật khi Danh mục thiết bị hợp lệ, không trùng thông tin nào | 1. Nhập Danh mục thiết bị<br>2. Nhập Lý do<br>3. Nhấn Lưu | Danh mục thiết bị: Checking Category 1 | 3. Lưu toàn bộ thông tin thành công | PASS |  |  |
| E3_020 | Cập nhật khi nhập Mô tả | 1. Nhập Danh mục thiết bị<br>2. Nhập Mô tả<br>3. Nhập Lý do<br>4. Nhấn Lưu | Danh mục thiết bị: Checking Category 1 | 4. Lưu thành công, cột Mô tả view đúng thông tin đã nhập | PASS |  |  |
| III.3 | Delete - Chức năng Xóa |  |  |  |  |  |  |
| E3_021 | Xóa danh mục đang sử dụng | 1. Nhấn Icon Xóa tại dòng cần xóa<br>2. Nhập Lý do<br>3. Nhấn Lưu |  | 3. Thông báo dữ liệu đang được sử dụng, không cho xóa | PASS |  |  |
| E3_022 | Xóa danh mục không sử dụng và không nhập lý do | 1. Nhấn Icon Xóa tại dòng cần xóa<br>2. Kiểm tra hiển thị<br>3. Nhấn Lưu | Danh mục thiết bị: Checking Category 1 | 2. Cho phép thực hiện thao tác tiếp theo<br>3. Yêu cầu nhập Lý do | PASS |  |  |
| E3_023 | Xóa danh mục không sử dụng và nhập Lý do | 1. Nhấn Icon Xóa tại dòng cần xóa<br>2. Nhập Lý do<br>3. Nhấn Lưu | Danh mục thiết bị: Checking Category 1 | 3. Xóa thành công, trong bảng dữ liệu không hiển thị | PASS |  |  |
| E3_024 | Hủy thao tác xóa | 1. Nhấn Icon Xóa<br>2. Nhấn ra ngoài hộp thoại | Danh mục thiết bị: Checking Category 1 | 2. Hệ thống đóng hộp thoại và không xóa bản ghi đã chọn | PASS |  |  |
| III.4 | History - Kiểm tra lịch sử thao tác |  |  |  |  |  |  |
| E3_025 | Kiểm tra lịch sử từng danh mục | 1. Nhấn nút Lịch sử tại 1 danh mục |  | 1. Hiển thị hộp thoại lịch sử toàn bộ các thao tác của danh mục | PASS |  |  |
| E3_026 | Kiểm tra màn Lịch sử tổng | 1. Nhấn nút Lịch sử tổng quát góc trên phải màn hình<br>2. Kiểm tra hiển thị:<br>- Hiển thị đủ các danh mục đã khai báo trên hệ thống<br>- Thứ tự các thao tác được hiển thị từ gần nhất đến cũ nhất<br>- Kích thước các control, label căn chỉnh đúng<br>- Nội dung đúng chính tả, đúng font<br>- Title trang đúng yêu cầu |  | 2. Hiển thị đúng yêu cầu đề ra | PASS |  |  |
