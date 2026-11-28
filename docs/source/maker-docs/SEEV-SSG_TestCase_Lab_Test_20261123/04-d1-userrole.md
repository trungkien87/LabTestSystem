# Sheet: D1_UserRole

Nguồn: `SEEV-SSG_TestCase_Lab_Test_20261123.xlsx` · sheet 4/14 · 30 dòng có dữ liệu · ảnh nhúng bị lược: 26

| STT | Tên trường hợp kiểm thử | Các bước thực hiện | Dữ liệu kiểm tra | Đầu ra mong muốn | Kết quả | Yêu cầu thay đổi | Hình ảnh thực tế |
|---|---|---|---|---|---|---|---|
| D | Cài đặt hệ thống - System Setting |  |  |  |  |  |  |
| I | Cài đặt Vai trò - User Role Setting |  |  |  |  |  |  |
| D1_001 | Kiểm tra giao diện của chức năng | 1. Truy cập màn hình Cài đặt Vai trò<br>2. Kiểm tra giao diện theo yêu cầu:<br> - Hiển thị đầy đủ các vai trò truy cập hệ thống đã khai báo<br> - Kích thước các control, label căn chỉnh đúng<br> - Nội dung đúng chính tả, đúng font<br> - Title trang đúng yêu cầu | OperatorID: 00000<br>Password: 1 | 2. Hiển thị đúng yêu cầu đề ra | PASS |  |  |
| D1_002 | Kiểm tra hiển thị theo các tài khoản phân quyền khác nhau | 1. Truy cập bằng tài khoản được phân quyền | OperatorID: 01711<br>Password: 1 | 1. Hiển thị các chức năng được phân quyền | PASS |  |  |
| D1_003 | Kiểm tra nhập Tên nhóm không có dữ liệu | 1. Nhập Tên nhóm không tồn tại<br>2. Nhấn Tìm kiếm | Mã máy: Check Role | 2. Không có bản ghi trùng khớp | PASS |  |  |
| D1_004 | Kiểm tra nhập Tên nhóm gần đúng | 1. Nhập Tên nhóm<br>2. Nhấn Tìm kiếm | Tên nhóm: Operator | 2. Hiển thị các bản ghi trùng khớp | PASS |  |  |
| D1_005 | Kiểm tra nhập Tên nhóm chính xác | 1. Nhập Tên nhóm<br>2. Nhấn Tìm kiếm | Tên nhóm: Administrator | 2. Hiển thị đúng bản ghi | PASS |  |  |
| D1_006 | Kiểm tra khi nhấn Đặt lại | 1. Thực hiện tìm kiếm<br>2. Nhấn Đặt lại |  | 2. Hiển thị màn hình mặc định, các trường thông tin được xóa | PASS |  |  |
| I.1 | Insert - Chức năng Thêm mới |  |  |  |  |  |  |
| D1_007 | Kiểm tra giao diện của chức năng | 1. Truy cập màn hình Thêm mới<br>2. Kiểm tra giao diện theo yêu cầu:<br> - Hiển thị đủ các thông tin cần nhập<br>- Thông tin bắt buộc hiển thị thêm dấu *<br> - Kích thước các control, label căn chỉnh đúng<br> - Nội dung đúng chính tả, đúng font<br> - Title trang đúng yêu cầu |  | 2. Hiển thị đúng yêu cầu đề ra | PASS | Thay đổi text button Thêm mới > Lưu (đồng nhất các màn hình) |  |
| D1_008 | Thêm mới khi trống Tên nhóm | 1. Bỏ trống các thông tin<br>2. Nhấn Lưu |  | 2. Yêu cầu nhập dữ liệu | PASS |  |  |
| D1_009 | Thêm mới khi trùng Tên nhóm | 1. Nhập Tên nhóm trùng<br>2. Nhấn Lưu | Tên nhóm: Administrator | 2. Thông báo trùng, yêu cầu nhập lại | PENDING | 1. Sửa thông báo sang tiếng Việt: "Tên nhóm đã tồn tại!" |  |
| D1_010 | Thêm mới khi Tên nhóm hợp lệ | 1. Nhập Tên nhóm<br>2. Nhấn Lưu | Tên nhóm: Test Role | 2. Lưu thông tin thành công, hiển thị trong danh sách dữ liệu | PASS |  |  |
| I.2 | Update/Edit - Chức năng Cập nhật |  |  |  |  |  |  |
| D1_011 | Kiểm tra giao diện của chức năng | 1. Truy cập màn hình Cập nhật bằng icon tại dòng cần cập nhật<br>2. Kiểm tra giao diện theo yêu cầu:<br>- Dữ liệu được fill vào các trường thông tin chính xác<br> - Hiển thị đủ các thông tin cần nhập<br>- Thông tin bắt buộc hiển thị thêm dấu *<br> - Kích thước các control, label căn chỉnh đúng<br> - Nội dung đúng chính tả, đúng font<br> - Title trang đúng yêu cầu |  | 2. Hiển thị đúng yêu cầu đề ra | PASS | Thay đổi text button Cập nhật > Lưu (đồng nhất các màn hình) |  |
| D1_012 | Thêm mới khi trống Tên nhóm | 1. Bỏ trống các thông tin<br>2. Nhấn Lưu |  | 2. Yêu cầu nhập dữ liệu | PASS |  |  |
| D1_013 | Thêm mới khi trùng Tên nhóm | 1. Nhập Tên nhóm trùng<br>2. Nhấn Lưu | Tên nhóm: Administrator | 2. Thông báo trùng, yêu cầu nhập lại | PENDING | 1. Sửa thông báo sang tiếng Việt: "Tên nhóm đã tồn tại!" |  |
| D1_014 | Thêm mới khi Tên nhóm hợp lệ | 1. Nhập Tên nhóm<br>2. Nhấn Lưu | Tên nhóm: Test Role 001 | 2. Lưu thông tin thành công, hiển thị trong danh sách dữ liệu | PASS |  |  |
| I.3 | Delete - Chức năng Xóa |  |  |  |  |  |  |
| D1_015 | Kiểm tra hiển thị khi nhấn nút Xóa | 1. Nhấn Icon Xóa tại dòng cần xóa<br>2. Kiểm tra hiển thị | Tên nhóm: Test Role 001 | 2. Hiển thị hộp thoại xác nhận | PASS |  |  |
| D1_016 | Kiểm tra khi Hủy thao tác | 1. Nhấn Icon Xóa tại dòng cần xóa<br>2. Nhấn Hủy | Tên nhóm: Test Role 001 | 2. Hệ thống đóng hộp thoại và không xóa bản ghi đã chọn | PASS |  |  |
| D1_017 | Kiểm tra khi Xác nhận xóa | 1. Nhấn Icon Xóa tại dòng cần xóa<br>2. Nhấn Xác nhận | Tên nhóm: Test Role 001 | 2. Xóa thành công, trong bảng dữ liệu không hiển thị | PASS |  |  |
| I.4 | Permission - Phân quyền truy cập theo từng nhóm |  |  |  |  |  |  |
| D1_018 | Kiểm tra giao diện của chức năng | 1. Truy cập chức năng phân quyền bằng cách nhấn icon Key tại nhóm cần cập nhật<br>2. Kiểm tra giao diện theo yêu cầu:<br>- Permission map hiển thị đầy đủ các thao tác<br>- Các chức năng phân quyền hiển thị đầy đủ<br>- Các quyền thao tác đã lưu được hiển thị lại chính xác |  | 2. Hiển thị đúng yêu cầu đề ra | PENDING | 1. Dịch tên các chức năng tại cột danh sách |  |
| D1_019 | Kiểm tra các tài khoản chỉ phân quyền View/Xem | 1. Đăng nhập bằng tài khoản chỉ phân quyền xem |  | 2. Chỉ hiển thị màn hình, các nút thao tác được ẩn đi | PASS |  |  |
| D1_020 | Kiểm tra các tài khoản chỉ phân quyền Add/Thêm | 1. Thực hiện phân quyền View<br>2. Phân quyền Add<br>3. Đăng nhập bằng tài khoản phân quyền View+Add |  | 2. Hiển thị màn hình và nút thêm mới, các nút thao tác khác được ẩn | PASS |  |  |
| D1_021 | Kiểm tra các tài khoản chỉ phân quyền  Edit/Sửa | 1. Thực hiện phân quyền View<br>2. Phân quyền Edit<br>3. Đăng nhập bằng tài khoản phân quyền View+Edit |  | 2. Hiển thị màn hình và nút chỉnh sửa, các nút thao tác khác được ẩn | PASS |  |  |
| D1_022 | Kiểm tra các tài khoản chỉ phân quyền Delete/Xóa | 1. Thực hiện phân quyền View<br>2. Phân quyền Delete<br>3. Đăng nhập bằng tài khoản phân quyền View+Delete |  | 2. Hiển thị màn hình và nút xóa, các nút thao tác khác được ẩn | PASS |  |  |
| D1_023 | Kiểm tra các tài khoản chỉ được truy cập 1 số chức năng | 1. Cài đặt phân quyền toàn bộ thao tác 1 màn chức năng<br>2. Đăng nhập bằng tài khoản được phân quyền |  | 2. Hệ thống chỉ hiển thị các chức năng mà nhóm quyền được phân quyền | PASS |  |  |
