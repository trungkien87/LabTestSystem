# Sheet: E1_Stage

Nguồn: `SEEV-SSG_TestCase_Lab_Test_20261126.xlsx` · sheet 6/15 · 41 dòng có dữ liệu · ảnh nhúng bị lược: 46

| STT | Tên trường hợp kiểm thử | Các bước thực hiện | Dữ liệu kiểm tra | Đầu ra mong muốn | Kết quả | Yêu cầu thay đổi | Hình ảnh thực tế |
|---|---|---|---|---|---|---|---|
| E | MASTER DATA |  |  |  |  |  |  |
| I | Quản lý Công đoạn - Stage Management |  |  |  |  |  |  |
| E1_001 | Kiểm tra giao diện của chức năng | 1. Truy cập màn hình Quản lý Công đoạn<br>2. Kiểm tra giao diện theo yêu cầu:<br> - Hiển thị đủ các Stage<br> - Kích thước các control, label căn chỉnh đúng<br> - Nội dung đúng chính tả, đúng font<br> - Title trang đúng yêu cầu | OperatorID: 00000<br>Password: 1 | 2. Hiển thị đúng yêu cầu đề ra | PASS |  |  |
| E1_002 | Kiểm tra hiển thị theo các tài khoản phân quyền khác nhau | 1. Truy cập bằng tài khoản được phân quyền | OperatorID: 01711<br>Password: 1 | 1. Hiển thị các chức năng được phân quyền | PASS |  |  |
| E1_003 | Kiểm tra khi ẩn/hiện thông tin tìm kiếm | 1. Tại màn hình Quản lý Công đoạn<br>2. Nhấn icon |  | 2. Hiển thị/Ẩn thông tin tìm kiếm | PASS |  |  |
| E1_004 | Kiểm tra khi nhập Tên công đoạn gần đúng | 1. Nhập Tên công đoạn<br>2. Nhấn Search | Tên công đoạn: AOI | 2. Hiển thị đúng các bản ghi | PASS |  |  |
| E1_005 | Kiểm tra khi nhập chính xác Tên công đoạn | 1. Nhập Tên công đoạn<br>2. Nhấn Search | Tên công đoạn: VIA_ Verify AOI | 2. Hiển thị đúng các bản ghi | PASS |  |  |
| E1_006 | Kiểm tra khi nhấn Đặt lại | 1. Thực hiện tìm kiếm<br>2. Nhấn Đặt lại |  | 2. Hiển thị màn hình mặc định, các trường thông tin được xóa | PASS |  |  |
| I.1 | Insert - Chức năng Thêm mới |  |  |  |  |  |  |
| E1_007 | Kiểm tra giao diện của chức năng | 1. Truy cập màn hình Thêm mới<br>2. Kiểm tra giao diện theo yêu cầu:<br> - Hiển thị đủ các thông tin cần nhập<br>- Thông tin bắt buộc hiển thị thêm dấu *<br> - Kích thước các control, label căn chỉnh đúng<br> - Nội dung đúng chính tả, đúng font<br> - Title trang đúng yêu cầu |  | 2. Hiển thị đúng yêu cầu đề ra | PASS |  |  |
| E1_008 | Thêm mới khi thiếu Tên công đoạn | 1. Bỏ trống tên công đoạn<br>2. Chọn Dạng mẫu<br>3. Nhấn Lưu |  | 3. Yêu cầu nhập tên công đoạn | PASS |  |  |
| E1_009 | Thêm mới khi không chọn loại mẫu | 1. Nhập Tên công đoạn<br>2. Bỏ chọn Dạng mẫu<br>3. Nhấn Lưu | Công đoạn: Test 1 | 3. Yêu cầu chọn Dạng mẫu | PASS |  |  |
| E1_010 | Thêm mới khi trùng Tên Công đoạn | 1. Nhập trùng Tên công đoạn<br>2. Chọn Dạng mẫu<br>3. Nhấn Lưu | Công đoạn: AOI | 3. Thông báo trùng, yêu cầu nhập lại | FAIL | Sửa thông báo sang tiếng Việt: "Tên công đoạn đã tồn tại!" |  |
| E1_011 | Thêm mới khi chọn loại mẫu Sheet | 1. Nhập Tên công đoạn<br>2. Chọn Dạng mẫu = Sheet<br>3. Nhấn Lưu | Công đoạn: Test 1 | 3. Lưu thành công, cột dạng mẫu hiển thị Sheet | PASS |  |  |
| E1_012 | Thêm mới khi chọn loại mẫu Block | 1. Nhập Tên công đoạn<br>2. Chọn Dạng mẫu = Block<br>3. Nhấn Lưu | Công đoạn: Test 2 | 3. Lưu thành công, cột dạng mẫu hiển thị Block | PASS |  |  |
| E1_013 | Thêm mới khi chọn loại mẫu Pcs | 1. Nhập Tên công đoạn<br>2. Chọn Dạng mẫu =Pcs<br>3. Nhấn Lưu | Công đoạn: Test 3 | 3. Lưu thành công, cột dạng mẫu hiển thị Pcs | PASS |  |  |
| E1_014 | Thêm mới khi nhập Mô tả | 1. Nhập Tên công đoạn<br>2. Chọn Dạng mẫu<br>3. Nhập mô tả<br>4. Nhấn Lưu | Công đoạn: Test 4 | 4. Hiển thị đầy đủ thông tin trong danh sách dữ liệu, bao gồm mô tả | PASS |  |  |
| I.2 | Update/Edit - Chức năng Cập nhật |  |  |  |  |  |  |
| E1_015 | Kiểm tra giao diện của chức năng | 1. Truy cập màn hình Cập nhật bằng icon tại dòng cần cập nhật<br>2. Kiểm tra giao diện theo yêu cầu:<br>- Dữ liệu được fill vào các trường thông tin chính xác, Stage Code khóa lại không cho người dùng thao tác<br> - Hiển thị đủ các thông tin cần nhập<br>- Thông tin bắt buộc hiển thị thêm dấu *<br> - Kích thước các control, label căn chỉnh đúng<br> - Nội dung đúng chính tả, đúng font<br> - Title trang đúng yêu cầu |  | 2. Hiển thị đúng yêu cầu đề ra | PASS |  |  |
| E1_016 | Cập nhật khi thiếu Tên công đoạn | 1. Bỏ trống tên công đoạn<br>2. Chọn Dạng mẫu<br>3. Nhấn Lưu |  | 3. Yêu cầu nhập tên công đoạn | PASS |  |  |
| E1_017 | Cập nhật khi không chọn loại mẫu | 1. Nhập Tên công đoạn<br>2. Bỏ chọn Dạng mẫu<br>3. Nhấn Lưu | Công đoạn: Test 1 | 3. Yêu cầu chọn Dạng mẫu | PASS |  |  |
| E1_018 | Cập nhật khi thiếu Lý do | 1. Nhập Tên công đoạn<br>2. Chọn Dạng mẫu<br>3. Bỏ trống Lý do<br>4. Nhấn Lưu |  | 4. Yêu cầu nhập lý do thay đổi | PASS |  |  |
| E1_019 | Cập nhật khi trùng Tên Công đoạn | 1. Nhập trùng Tên công đoạn<br>2. Chọn Dạng mẫu<br>3. Nhập Lý do <br>4. Nhấn Lưu | Công đoạn: AOI | 4. Thông báo trùng, yêu cầu nhập lại | FAIL | Sửa thông báo sang tiếng Việt: "Tên công đoạn đã tồn tại!" |  |
| E1_020 | Cập nhật khi chọn loại mẫu Sheet | 1. Nhập Tên công đoạn<br>2. Chọn Dạng mẫu = Sheet<br>3. Nhập Lý do<br>4. Nhấn Lưu | Công đoạn: Test 4 | 4. Lưu thành công, cột dạng mẫu hiển thị Sheet | PASS |  |  |
| E1_021 | Cập nhật khi chọn loại mẫu Block | 1. Nhập Tên công đoạn<br>2. Chọn Dạng mẫu = Block<br>3. Nhập Lý do<br>4. Nhấn Lưu | Công đoạn: Test 4 | 4. Lưu thành công, cột dạng mẫu hiển thị Block | PASS |  |  |
| E1_022 | Cập nhật khi chọn loại mẫu Pcs | 1. Nhập Tên công đoạn<br>2. Chọn Dạng mẫu = Pcs<br>3. Nhập Lý do<br>4. Nhấn Lưu | Công đoạn: Test 4 | 4. Lưu thành công, cột dạng mẫu hiển thị Pcs | PASS |  |  |
| E1_023 | Cập nhật khi nhập Mô tả | 1. Nhập Tên công đoạn<br>2. Chọn Dạng mẫu<br>3. Nhập mô tả<br>4. Nhấn Lưu | Công đoạn: Test 4 | 4. Hiển thị đầy đủ thông tin trong danh sách dữ liệu, bao gồm mô tả | PASS |  |  |
| I.3 | Delete - Chức năng Xóa |  |  |  |  |  |  |
| E1_024 | Xóa công đoạn không sử dụng và không nhập lý do | 1. Nhấn Icon Xóa tại dòng cần xóa<br>2. Kiểm tra hiển thị<br>3. Nhấn Lưu |  | 2. Cho phép thực hiện thao tác tiếp theo<br>3. Yêu cầu nhập Lý do | PENDING | Thiếu icon thông báo |  |
| E1_025 | Xóa công đoạn không sử dụng và nhập Lý do | 1. Nhấn Icon Xóa tại dòng cần xóa<br>2. Nhập Lý do<br>3. Nhấn Lưu |  | 3. Xóa thành công, trong bảng dữ liệu không hiển thị | PENDING | Thiếu icon thông báo |  |
| E1_026 | Không cho xóa công đoạn đang được Machine sử dụng | 1. Nhấn Icon Xóa |  | 2. Thông báo Công đoạn đang có dữ liệu Machine | PENDING | Thiếu icon thông báo |  |
| E1_027 | Không cho xóa công đoạn đang được IPQC Content sử dụng | 1. Nhấn Icon Xóa |  | 2. Thông báo Công đoạn đang có dữ liệu IPQC Content | PENDING | Thiếu icon thông báo |  |
| E1_028 | Không cho xóa khi đồng thời có Machine và IPQC Content | 1. Nhấn Icon Xóa |  | 2. Thông báo Công đoạn đang có dữ liệu Machine | PENDING | Thiếu icon thông báo |  |
| E1_029 | Hủy thao tác xóa | 1. Nhấn Icon Xóa<br>2. Nhấn ra ngoài hộp thoại |  | 2. Hệ thống đóng hộp thoại và không xóa bản ghi đã chọn | PASS |  |  |
| I.4 | History - Kiểm tra lịch sử thao tác |  |  |  |  |  |  |
| E1_030 | Kiểm tra lịch sử từng công đoạn | 1. Nhấn nút Lịch sử tại 1 công đoạn |  | 1. Hiển thị hộp thoại lịch sử toàn bộ các thao tác của công đoạn | PASS |  |  |
| E1_031 | Kiểm tra màn Lịch sử tổng | 1. Nhấn nút Lịch sử tổng quát góc trên phải màn hình<br>2. Kiểm tra hiển thị:<br>- Hiển thị đủ các Stage<br>- Thứ tự các thao tác được hiển thị từ gần nhất đến cũ nhất<br>- Kích thước các control, label căn chỉnh đúng<br>- Nội dung đúng chính tả, đúng font<br>- Title trang đúng yêu cầu<br>- Thời gian mặc định 7 ngày gần nhất |  | 2. Hiển thị đúng yêu cầu đề ra | PASS |  |  |
| E1_032 | Kiểm tra khi chọn 1 công đoạn cụ thể | 1. Chọn Công đoạn<br>2. Nhấn Tìm kiếm | Công đoạn: AOM | 2. Hiển thị các bản ghi trùng khớp | PASS |  |  |
| E1_033 | Kiểm tra khi nhập Lý do | 1. Nhập Lý do<br>2. Nhấn Tìm kiếm | Lý do: 1 | 2. Hiển thị các bản ghi trùng khớp | PASS |  |  |
| E1_034 | Kiểm tra theo khoảng thời gian không hợp lệ | 1. Nhập khoảng thời gian Đến < Từ<br>2. Nhấn Tìm kiếm |  | 2. Không có bản ghi trùng khớp | PASS |  |  |
