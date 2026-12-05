# Sheet: Login-Permission

Nguồn: `SEEV-SSG_TestCase_Lab_Test_20261126.xlsx` · sheet 3/15 · 9 dòng có dữ liệu · ảnh nhúng bị lược: 7

| STT | Tên trường hợp kiểm thử | Các bước thực hiện | Dữ liệu kiểm tra | Đầu ra mong muốn | Kết quả | Yêu cầu thay đổi | Hình ảnh thực tế |
|---|---|---|---|---|---|---|---|
| A | Đăng nhập - Phân quyền |  |  |  |  |  |  |
| A001 | Hiển thị màn hình | 1. Truy cập hệ thống<br>2. Giao diện hiển thị theo yêu cầu:<br>- Đủ các thành phần yêu cầu<br>- Các nội dung căn chỉnh hợp lý<br>- Các thông báo đúng chính tả | //10.212.9.242:8082 | 2. Hiển thị đúng yêu cầu | PENDING | Chụp lại |  |
| A002 | Kiểm tra khi không nhập dữ liệu | 1. Không nhập thông tin<br>2. Click Sign In |  | 2. Thông báo yêu cầu người dùng nhập ID và mật khẩu | PENDING | Chụp lại |  |
| A003 | Kiểm tra nhập thiếu trường thông tin Password | 1. Nhập OperatorID<br>2. Click Sign In | OperatorID: 00000 | 2. Thông báo yêu cầu người dùng nhập mật khẩu | PENDING | Chụp lại |  |
| A004 | Kiểm tra nhập thiếu trường thông tin OperatorID | 1. Nhập password<br>2. Click Sign In | Password: 123456 | 2. Thông báo yêu cầu người dùng nhập OperatorID | PENDING | Chụp lại |  |
| A005 | Kiểm tra nhập sai thông tin | 1. Nhập OperatorID sai<br>2. Nhập password sai<br>3. Click Sign In | OperatorID: 11111<br>Password: 123 | 3. Thông báo yêu cầu người dùng kiểm tra ID và pass | PENDING | Chụp lại |  |
| A006 | Kiểm tra khi nhập đủ và đúng dữ liệu | 1. Nhập OperatorID<br>2. Nhập pass<br>3. Click Đăng nhập | OperatorID: 00000<br>Password: 1 | 3. Đăng nhập thành công, điều hướng vào trang Yêu cầu | PASS |  |  |
| A007 | Kiểm tra khi đăng nhập bằng tài khoản có phân quyền khác Admin | 1. Nhập OperatorID<br>2. Nhập pass<br>3. Click Đăng nhập | OperatorID: 01711<br>Password: 1 | 3. Đăng nhập thành công, điều hướng vào trang chức năng được phân quyền | PASS |  |  |
