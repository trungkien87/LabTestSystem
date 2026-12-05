# Sheet: D2_User

Nguồn: `SEEV-SSG_TestCase_Lab_Test_20261124.xlsx` · sheet 5/14 · 62 dòng có dữ liệu · ảnh nhúng bị lược: 1

| STT | Tên trường hợp kiểm thử | Các bước thực hiện | Dữ liệu kiểm tra | Đầu ra mong muốn | Kết quả | Yêu cầu thay đổi | Hình ảnh thực tế |
|---|---|---|---|---|---|---|---|
| D | Cài đặt hệ thống - System Setting |  |  |  |  |  |  |
| II | Cài đặt người dùng - User Setting |  |  |  |  |  |  |
| D2_001 | Kiểm tra giao diện của chức năng | 1. Truy cập màn hình Quản lý Máy<br>2. Kiểm tra giao diện theo yêu cầu:<br> - Hiển thị đủ các máy đã khai báo<br> - Kích thước các control, label căn chỉnh đúng<br> - Nội dung đúng chính tả, đúng font<br> - Title trang đúng yêu cầu | OperatorID: 00000<br>Password: 1 | 2. Hiển thị đúng yêu cầu đề ra |  |  |  |
| E2_002 | Kiểm tra hiển thị theo các tài khoản phân quyền khác nhau | 1. Truy cập bằng tài khoản được phân quyền | OperatorID: 01711<br>Password: 1 | 1. Hiển thị các chức năng được phân quyền |  |  |  |
| E2_003 | Kiểm tra khi ẩn/hiện thông tin tìm kiếm | 1. Tại màn hình Quản lý Máy<br>2. Nhấn icon |  | 2. Hiển thị/Ẩn thông tin tìm kiếm |  |  |  |
| E2_004 | Kiểm tra chọn Nhà máy không có dữ liệu | 1. Chọn Nhà máy chưa khai báo máy<br>2. Nhấn Tìm kiếm | Nhà máy: F3 | 2. Không có bản ghi trùng khớp |  |  |  |
| E2_005 | Kiểm tra chọn Nhà máy có dữ liệu | 1. Chọn Nhà máy đã khai báo<br>2. Nhấn Tìm kiếm | Nhà máy: F2 | 2. Hiển thị các bản ghi trùng khớp |  |  |  |
| E2_006 | Kiểm tra chọn Tên công đoạn không có dữ liệu | 1. Chọn Tên công đoạn chưa nhập máy<br>2. Nhấn Tìm kiếm | Tên công đoạn: Stage Test 1609 | 2. Không có bản ghi trùng khớp |  |  |  |
| E2_007 | Kiểm tra chọn Tên công đoạn có dữ liệu | 1. Chọn Tên công đoạn đã có máy<br>2. Nhấn Tìm kiếm | Tên công đoạn: DFR Lamination Vacuum | 2. Hiển thị các bản ghi trùng khớp |  |  |  |
| E2_008 | Kiểm tra nhập Mã máy không có dữ liệu | 1. Nhập Mã máy không tồn tại<br>2. Nhấn Tìm kiếm | Mã máy: TEMC001 | 2. Không có bản ghi trùng khớp |  |  |  |
| E2_009 | Kiểm tra nhập Mã máy gần đúng | 1. Nhập Mã máy<br>2. Nhấn Tìm kiếm | Mã máy: 001 | 2. Hiển thị các bản ghi trùng khớp |  |  |  |
| E2_010 | Kiểm tra nhập Mã máy chính xác | 1. Nhập Mã máy<br>2. Nhấn Tìm kiếm | Mã máy: ETER003 | 2. Hiển thị đúng bản ghi |  |  |  |
| E2_011 | Kiểm tra nhập Tên máy không có dữ liệu | 1. Nhập Tên máy không tồn tại<br>2. Nhấn Tìm kiếm | Tên máy: Machine | 2. Không có bản ghi trùng khớp |  |  |  |
| E2_012 | Kiểm tra nhập Tên máy gần đúng | 1. Nhập Tên máy<br>2. Nhấn Tìm kiếm | Tên máy: RTR Etching | 2. Hiển thị các bản ghi trùng khớp |  |  |  |
| E2_013 | Kiểm tra nhập Tên máy chính xác | 1. Nhập Tên máy<br>2. Nhấn Tìm kiếm | Tên máy: RTR Copper #10H | 2. Hiển thị đúng bản ghi |  |  |  |
| E2_014 | Kiểm tra tìm kiếm kết hợp thông tin | 1. Chọn Nhà máy<br>2. Chọn Tên công đoạn<br>3. Nhập Mã máy<br>4. Nhập Tên máy<br>5. Nhấn Tìm kiếm | Nhà máy: F1<br>Tên công đoạn: STS Copper Plating<br>Mã máy: CPSS01<br>Tên máy: 11 | 5. Hiển thị dữ liệu trùng điều kiện tìm kiếm |  |  |  |
| E2_015 | Kiểm tra khi nhấn Đặt lại | 1. Thực hiện tìm kiếm<br>2. Nhấn Đặt lại |  | 2. Hiển thị màn hình mặc định, các trường thông tin được xóa |  |  |  |
| II.1 | Insert - Chức năng Thêm mới |  |  |  |  |  |  |
| E2_016 | Kiểm tra giao diện của chức năng | 1. Truy cập màn hình Thêm mới<br>2. Kiểm tra giao diện theo yêu cầu:<br> - Hiển thị đủ các thông tin cần nhập<br>- Thông tin bắt buộc hiển thị thêm dấu *<br> - Kích thước các control, label căn chỉnh đúng<br> - Nội dung đúng chính tả, đúng font<br> - Title trang đúng yêu cầu |  | 2. Hiển thị đúng yêu cầu đề ra |  |  |  |
| E2_017 | Thêm mới khi bỏ trống thông tin | 1. Bỏ trống các thông tin<br>2. Nhấn Lưu |  | 2. Yêu cầu nhập dữ liệu |  |  |  |
| E2_018 | Thêm mới khi bỏ trống Tên công đoạn | 1. Bỏ trống Tên công đoạn<br>2. Các thông tin khác nhập đầy đủ<br>3. Nhấn Lưu | Nhà máy: F1<br>Mã máy: TCMC001<br>Tên máy: TestCase Machine #001 | 3. Yêu cầu chọn công đoạn |  |  |  |
| E2_019 | Thêm mới khi bỏ trống Nhà máy | 1. Bỏ trống Nhà máy<br>2. Các thông tin khác nhập đầy đủ<br>3. Nhấn Lưu | Tên công đoạn: 2DID<br>Mã máy: TCMC001<br>Tên máy: TestCase Machine #001 | 3. Yêu cầu chọn nhà máy |  |  |  |
| E2_020 | Thêm mới khi bỏ trống Mã máy | 1. Bỏ trống Mã máy<br>2. Các thông tin khác nhập đầy đủ<br>3. Nhấn Lưu | Tên công đoạn: 2DID<br>Nhà máy: F1<br>Tên máy: TestCase Machine #001 | 3. Yêu cầu nhập mã máy |  |  |  |
| E2_021 | Thêm mới khi bỏ trống Tên máy | 1. Bỏ trống Tên máy<br>2. Các thông tin khác nhập đầy đủ<br>3. Nhấn Lưu | Tên công đoạn: 2DID<br>Nhà máy: F1<br>Mã máy: TCMC001 | 3. Yêu cầu nhập tên máy |  |  |  |
| E2_022 | Thêm mới khi trùng Mã máy | 1. Nhập Mã máy trùng<br>2. Các thông tin khác nhập đầy đủ<br>3. Nhấn Lưu | Mã máy trùng: ETER004 | 3. Thông báo trùng, yêu cầu nhập lại |  |  |  |
| E2_023 | Thêm mới khi trùng các thông tin khác | 1. Nhập Mã máy mới<br>2. Các thông tin khác nhập trùng<br>3. Nhấn Lưu | Tên công đoạn: 2DID<br>Nhà máy: F1<br>Mã máy khác: RGAM003-T<br>Tên máy: Auto Marking #3 | 3. Lưu thành công |  |  |  |
| E2_024 | Thêm mới khi Mã máy hợp lệ, không trùng thông tin nào | 1. Chọn Nhà máy<br>2. Chọn Tên công đoạn<br>3. Nhập Mã máy<br>4. Nhập Tên máy<br>5. Nhấn Lưu | Tên công đoạn: 2DID<br>Nhà máy: F1<br>Mã máy: TCMC001<br>Tên máy: TestCase Machine #001 | 5. Lưu toàn bộ thông tin thành công |  |  |  |
| E2_025 | Thêm mới khi nhập Mô tả | 1. Nhập các thông tin đầy đủ<br>2. Nhập Mô tả<br>3. Nhấn Lưu | Tên công đoạn: 2DID<br>Nhà máy: F1<br>Mã máy: TCMC002<br>Tên máy: TestCase Machine #002 | 3. Lưu thành công, cột Mô tả view đúng thông tin đã nhập |  |  |  |
| II.2 | Update/Edit - Chức năng Cập nhật |  |  |  |  |  |  |
| E2_026 | Kiểm tra giao diện của chức năng | 1. Truy cập màn hình Cập nhật bằng icon tại dòng cần cập nhật<br>2. Kiểm tra giao diện theo yêu cầu:<br>- Dữ liệu được fill vào các trường thông tin chính xác, Machine Code khóa lại không cho người dùng thao tác<br> - Hiển thị đủ các thông tin cần nhập<br>- Thông tin bắt buộc hiển thị thêm dấu *<br> - Kích thước các control, label căn chỉnh đúng<br> - Nội dung đúng chính tả, đúng font<br> - Title trang đúng yêu cầu |  | 2. Hiển thị đúng yêu cầu đề ra |  |  |  |
| E2_027 | Cập nhật khi bỏ trống thông tin | 1. Bỏ trống các thông tin<br>2. Nhấn Lưu |  | 2. Yêu cầu nhập dữ liệu |  |  |  |
| E2_028 | Cập nhật khi bỏ trống Tên công đoạn | 1. Bỏ trống Tên công đoạn<br>2. Các thông tin khác nhập đầy đủ<br>3. Nhấn Lưu | Nhà máy: F1<br>Mã máy: TCMC001<br>Tên máy: TestCase Machine #001 | 3. Yêu cầu chọn công đoạn |  |  |  |
| E2_029 | Cập nhật khi bỏ trống Nhà máy | 1. Bỏ trống Nhà máy<br>2. Các thông tin khác nhập đầy đủ<br>3. Nhấn Lưu | Tên công đoạn: 2DID<br>Mã máy: TCMC001<br>Tên máy: TestCase Machine #001 | 3. Yêu cầu chọn nhà máy |  |  |  |
| E2_030 | Cập nhật khi bỏ trống Mã máy | 1. Bỏ trống Mã máy<br>2. Các thông tin khác nhập đầy đủ<br>3. Nhấn Lưu | Tên công đoạn: 2DID<br>Nhà máy: F1<br>Tên máy: TestCase Machine #001 | 3. Yêu cầu nhập mã máy |  |  |  |
| E2_031 | Cập nhật khi bỏ trống Tên máy | 1. Bỏ trống Tên máy<br>2. Các thông tin khác nhập đầy đủ<br>3. Nhấn Lưu | Tên công đoạn: 2DID<br>Nhà máy: F1<br>Mã máy: TCMC001 | 3. Yêu cầu nhập tên máy |  |  |  |
| E2_032 | Cập nhật khi bỏ trống Lý do | 1. Các thông tin khác nhập đầy đủ<br>2. Bỏ trống Lý do<br>3. Nhấn Lưu |  | 3. Yêu cầu nhập Lý do |  |  |  |
| E2_033 | Cập nhật khi trùng Mã máy | 1. Nhập Mã máy trùng<br>2. Các thông tin khác nhập đầy đủ<br>3. Nhấn Lưu | Mã máy trùng: TCMC002 | 3. Thông báo trùng, yêu cầu nhập lại |  |  |  |
| E2_034 | Cập nhật khi trùng các thông tin khác | 1. Nhập Mã máy mới<br>2. Các thông tin khác nhập trùng<br>3. Nhấn Lưu | Tên công đoạn: 2DID<br>Nhà máy: F1<br>Mã máy: TCMC001<br>Tên máy: TestCase Machine #002 | 3. Lưu thành công |  |  |  |
| E2_035 | Cập nhật khi Mã máy hợp lệ, không trùng thông tin nào | 1. Chọn Nhà máy<br>2. Chọn Tên công đoạn<br>3. Nhập Mã máy<br>4. Nhập Tên máy<br>5. Nhấn Lưu | Tên công đoạn: 2DID<br>Nhà máy: F1<br>Mã máy: TCMC001 >TCMC003<br>Tên máy: TestCase Machine #001 > #003 | 5. Lưu toàn bộ thông tin thành công |  |  |  |
| E2_036 | Cập nhật khi nhập Mô tả | 1. Nhập các thông tin đầy đủ<br>2. Nhập Mô tả<br>3. Nhấn Lưu | Tên công đoạn: 2DID<br>Nhà máy: F1<br>Mã máy: TCMC002<br>Tên máy: TestCase Machine #002 | 3. Lưu thành công, cột Mô tả view đúng thông tin đã nhập |  |  |  |
| II.3 | Delete - Chức năng Xóa |  |  |  |  |  |  |
| E2_037 | Xóa công đoạn không sử dụng và không nhập lý do | 1. Nhấn Icon Xóa tại dòng cần xóa<br>2. Kiểm tra hiển thị<br>3. Nhấn Lưu |  | 2. Cho phép thực hiện thao tác tiếp theo<br>3. Yêu cầu nhập Lý do |  |  |  |
| E2_038 | Xóa công đoạn không sử dụng và nhập Lý do | 1. Nhấn Icon Xóa tại dòng cần xóa<br>2. Nhập Lý do<br>3. Nhấn Lưu | Mã máy: TCMC002 | 3. Xóa thành công, trong bảng dữ liệu không hiển thị |  |  |  |
| E2_039 | Hủy thao tác xóa | 1. Nhấn Icon Xóa<br>2. Nhấn ra ngoài hộp thoại |  | 2. Hệ thống đóng hộp thoại và không xóa bản ghi đã chọn |  |  |  |
| II.4 | History - Kiểm tra lịch sử thao tác |  |  |  |  |  |  |
| E2_040 | Kiểm tra lịch sử từng công đoạn | 1. Nhấn nút Lịch sử tại 1 công đoạn |  | 1. Hiển thị hộp thoại lịch sử toàn bộ các thao tác của công đoạn |  |  |  |
| E2_041 | Kiểm tra màn Lịch sử tổng | 1. Nhấn nút Lịch sử tổng quát góc trên phải màn hình<br>2. Kiểm tra hiển thị:<br>- Hiển thị đủ các Máy đã khai báo trên hệ thống<br>- Thứ tự các thao tác được hiển thị từ gần nhất đến cũ nhất<br>- Kích thước các control, label căn chỉnh đúng<br>- Nội dung đúng chính tả, đúng font<br>- Title trang đúng yêu cầu<br>- Thời gian mặc định 7 ngày gần nhất |  | 2. Hiển thị đúng yêu cầu đề ra |  |  |  |
| E2_042 | Kiểm tra chọn Nhà máy không có dữ liệu | 1. Chọn Nhà máy chưa khai báo máy<br>2. Nhấn Tìm kiếm | Nhà máy: F3 | 2. Không có bản ghi trùng khớp |  |  |  |
| E2_043 | Kiểm tra chọn Nhà máy có dữ liệu | 1. Chọn Nhà máy đã khai báo<br>2. Nhấn Tìm kiếm | Nhà máy: F2 | 2. Hiển thị các bản ghi trùng khớp |  |  |  |
| E2_044 | Kiểm tra chọn Tên công đoạn không có dữ liệu | 1. Chọn Tên công đoạn chưa nhập máy<br>2. Nhấn Tìm kiếm | Tên công đoạn: CL Auto Pasting | 2. Không có bản ghi trùng khớp |  |  |  |
| E2_045 | Kiểm tra chọn Tên công đoạn có dữ liệu | 1. Chọn Tên công đoạn đã có máy<br>2. Nhấn Tìm kiếm | Tên công đoạn: Stage Test 1609 | 2. Hiển thị các bản ghi trùng khớp |  |  |  |
| E2_046 | Kiểm tra nhập Mã máy không có dữ liệu | 1. Nhập Mã máy không tồn tại<br>2. Nhấn Tìm kiếm | Mã máy: TCMC004 | 2. Không có bản ghi trùng khớp |  |  |  |
| E2_047 | Kiểm tra nhập Mã máy gần đúng | 1. Nhập Mã máy<br>2. Nhấn Tìm kiếm | Mã máy: TCMC | 2. Hiển thị các bản ghi trùng khớp |  |  |  |
| E2_048 | Kiểm tra nhập Mã máy chính xác | 1. Nhập Mã máy<br>2. Nhấn Tìm kiếm | Mã máy: TCMC003 | 2. Hiển thị đúng bản ghi |  |  |  |
| E2_049 | Kiểm tra nhập Tên máy không có dữ liệu | 1. Nhập Tên máy không tồn tại<br>2. Nhấn Tìm kiếm | Tên máy: Machine Check | 2. Không có bản ghi trùng khớp |  |  |  |
| E2_050 | Kiểm tra nhập Tên máy gần đúng | 1. Nhập Tên máy<br>2. Nhấn Tìm kiếm | Tên máy: CL Full Lami | 2. Hiển thị các bản ghi trùng khớp |  |  |  |
| E2_051 | Kiểm tra nhập Tên máy chính xác | 1. Nhập Tên máy<br>2. Nhấn Tìm kiếm | Tên máy: RTR Copper #10H | 2. Hiển thị đúng bản ghi |  |  |  |
| E2_052 | Kiểm tra tìm kiếm kết hợp thông tin | 1. Chọn Nhà máy<br>2. Chọn Tên công đoạn<br>3. Nhập Mã máy<br>4. Nhập Tên máy<br>5. Nhấn Tìm kiếm | Nhà máy: F1<br>Tên công đoạn: 2DID<br>Mã máy: 001<br>Tên máy: 12 | 5. Hiển thị dữ liệu trùng điều kiện tìm kiếm |  |  |  |
| E2_053 | Kiểm tra khi nhập Lý do | 1. Nhập Lý do<br>2. Nhấn Tìm kiếm | Lý do: Cập nhật | 2. Hiển thị các bản ghi trùng khớp |  |  |  |
| E2_054 | Kiểm tra khi nhấn Đặt lại | 1. Thực hiện tìm kiếm<br>2. Nhấn Đặt lại |  | 2. Hiển thị màn hình mặc định, các trường thông tin được xóa |  |  |  |
| E2_055 | Kiểm tra theo khoảng thời gian không hợp lệ | 1. Nhập khoảng thời gian Đến < Từ<br>2. Nhấn Tìm kiếm |  | 2. Không có bản ghi trùng khớp |  |  |  |
