<!-- Nguồn: SEEV-SSG_HDSD_Lab_Test_System_2026_Website-1114.docx. Ảnh lược, vị trí ảnh ghi [ảnh]. -->

|  |
|
|  |
| LAB TEST SYSTEM<br>Hạng mục: Website quản lý |
|  |

# Truy cập và đăng nhập hệ thống
Truy cập hệ thống: http://10.212.9.242:8082/signin
[ảnh]
Người dùng thực hiện đăng nhập bằng tài khoản được cấp, nhập các thông tin sau:
Nhập Mã nhân viên
Nhập Password: Mật khẩu bảo mật của tài khoản này
Sau khi nhập đầy đủ các thông tin, nhấn
[ảnh]
Tài khoản có quyền đăng nhập hệ thống, hệ thống sẽ dựa vào phân quyền của tài khoản để hiển thị các menu chức năng phù hợp.
[ảnh]

# Master data cho yêu cầu

## Quản lý công đoạn/Stage
Chức năng được sử dụng để quản lý các Công đoạn cần đo nội dung IPQC.
Màn hình danh sách công đoạn
[ảnh]
Để tìm kiếm, nhấn  để hiển thị ô nhập tìm kiếm
[ảnh]
Nhập Tên công đoạn và nhấn  để lọc danh sách.
[ảnh]
[ảnh]
Nhấn  để xóa điều kiện tìm kiếm.
[ảnh]
Chọn  để tạo công đoạn.
[ảnh]
Chọn  bên cạnh nút thêm mới để xem lịch sử chỉnh sửa của tất cả các công đoạn.
[ảnh]
Tại cột Thao tác:
- Nhấn biểu tượng  để chỉnh sửa
[ảnh]
- Nhấn biểu tượng  để xóa
[ảnh]
- Nhấn biểu tượng  để xem lịch sử của bản ghi.
[ảnh]

### Thêm mới công đoạn
[ảnh]
1. Nhập Tên công đoạn
2. Chọn Dạng mẫu (Block / Sheet / Pcs).
3. Nhập Mô tả nếu cần, sau đó nhấn .
[ảnh]
[ảnh]
Lưu ý: Tên công đoạn và Dạng mẫu là bắt buộc. Hệ thống không cho lưu nếu tên bị trùng hoặc thiếu thông tin bắt buộc.

### Chỉnh sửa công đoạn
Nhấn biểu tượng  tại công đoạn cần cập nhật.
[ảnh]
[ảnh]
1. Nhập Tên công đoạn cần thay đổi thành
2. Chọn Dạng mẫu (Block / Sheet / Pcs)
3. Nhập Lý do thay đổi, để khi tìm kiếm thông tin lịch sử thay đổi của dữ liệu được chi tiết nguyên nhân vì sao cần thay đổi
4. Nhập Mô tả nếu cần, sau đó nhấn
[ảnh]
[ảnh]
Lưu ý: Tên mới không được trùng với công đoạn khác. Dạng mẫu và Lý do là thông tin bắt buộc. Stage Code không chỉnh sửa.

### Xóa công đoạn
Chọn biểu tượng xóa tại công đoạn cần xóa và xác nhận thao tác nếu hệ thống yêu cầu.
[ảnh]
Chỉ xóa được khi công đoạn không có Machine và không có IPQC Content liên kết. Nếu còn một trong hai loại dữ liệu liên kết, hệ thống từ chối xóa.
Khi được phép xóa, người dùng nhập Lý do xóa, nhấn  để lưu thay đổi.
[ảnh]
[ảnh]

### Lịch sử thay đổi
Nhấn biểu tượng  tại dòng công đoạn. Màn hình chỉ hiển thị lịch sử của công đoạn đó.
[ảnh]
[ảnh]
Lịch sử thay đổi của một công đoạn
[ảnh]

### Lịch sử tổng quát
Lịch sử tổng quát tra cứu toàn bộ thay đổi công đoạn trên hệ thống. Có thể lọc theo Tên công đoạn, Lý do và khoảng thời gian.
[ảnh]
Thông tin lịch sử gồm: Stage Code, Tên công đoạn, Dạng mẫu, Mô tả, Thao tác, Lý do, Mã nhân viên và Ngày tạo.

## Quản lý máy/Machine
Chức năng được sử dụng để quản lý các máy sẽ được tạo yêu cầu cho công đoạn cần đo nội dung IPQC.
Màn hình danh sách máy
[ảnh]
Để tìm kiếm, nhấn  để hiển thị ô nhập tìm kiếm
[ảnh]
Nhập thông tin tìm kiếm và nhấn  để lọc danh sách.
[ảnh]
[ảnh]
Nhấn  để xóa điều kiện tìm kiếm.
[ảnh]
Chọn  để thêm máy.
[ảnh]
Chọn  bên cạnh nút thêm mới để xem lịch sử chỉnh sửa của tất cả các máy.
[ảnh]
Tại cột Thao tác:
- Nhấn biểu tượng  để chỉnh sửa
[ảnh]
- Nhấn biểu tượng  để xóa
[ảnh]
- Nhấn biểu tượng  để xem lịch sử của bản ghi.
[ảnh]

### Thêm mới máy
[ảnh]
1. Chọn Tên công đoạn
2.Chọn Tên nhà máy (F1/F2/F3/F4/F5)
3. Nhập Mã máy là Machine ID
4. Nhập Tên máy là Machine Name
5. Nhập Mô tả nếu cần; nhấn  để tạo máy.
[ảnh]
[ảnh]
Lưu ý: Các trường có dấu * bắt buộc nhập.
Hệ thống không cho lưu nếu cặp Mã máy + Tên máy đã tồn tại.

### Chỉnh sửa máy
Nhấn biểu tượng  tại máy cần cập nhật.
[ảnh]
[ảnh]
1. Chọn Tên công đoạn
2.Chọn Tên nhà máy (F1/F2/F3/F4/F5)
3. Nhập Mã máy là Machine ID
4. Nhập Tên máy là Machine Name
5. Nhập Lý do thay đổi, để khi tìm kiếm thông tin lịch sử thay đổi của dữ liệu được chi tiết nguyên nhân vì sao cần thay đổi
6. Nhập Mô tả nếu cần; nhấn  để tạo máy.
[ảnh]
[ảnh]
Lưu ý: Machine Code không chỉnh sửa. Cặp Mã máy + Tên máy sau cập nhật không được trùng với máy khác; các trường có dấu * bắt buộc nhập.

### Xóa máy
Chọn biểu tượng xóa tại máy cần xóa và xác nhận thao tác nếu hệ thống yêu cầu.
[ảnh]
Chỉ xóa được máy khi không có Request nào đang sử dụng máy. Nếu còn Request liên kết, hệ thống không cho phép xóa..
Khi được phép xóa, người dùng nhập lý do xóa, nhấn  để lưu thay đổi.
[ảnh]
[ảnh]

### Lịch sử thay đổi
Nhấn biểu tượng  tại dòng máy. Màn hình chỉ hiển thị lịch sử của máy đó.
[ảnh]
[ảnh]
Lịch sử thay đổi của một máy
[ảnh]

### Lịch sử tổng quát
Lịch sử tổng quát xem toàn bộ thay đổi máy trên hệ thống; có thể lọc theo nhà máy, công đoạn, MachineID, tên máy, lý do và khoảng thời gian.
[ảnh]

## Quản lý loại thiết bị/Equipment Type
Chức năng được sử dụng để quản lý các thiết đo nội dung IPQC tại các vị trí đo khác nhau.
Màn hình danh sách Loại thiết bị
[ảnh]
Để tìm kiếm, nhấn  để hiển thị ô nhập tìm kiếm
[ảnh]
Chọn Vị trí hoặc nhập Loại thiết bị và nhấn  để lọc danh sách.
[ảnh]
[ảnh]
Nhấn  để xóa điều kiện tìm kiếm.
[ảnh]
Chọn  để tạo công đoạn.
[ảnh]
Chọn  bên cạnh nút thêm mới để xem lịch sử chỉnh sửa của tất cả các công đoạn.
[ảnh]
Tại cột Thao tác:
- Nhấn biểu tượng  để chỉnh sửa
[ảnh]
- Nhấn biểu tượng  để xóa
[ảnh]
- Nhấn biểu tượng  để xem lịch sử của bản ghi.
[ảnh]

### Thêm mới loại thiết bị
[ảnh]
1. Nhập Loại thiết bị
2.Chọn Kiểu Logfile.
3. Chọn Vị trí có loại thiết bị này.
4. Nhập Đường dẫn Server sử dụng để lưu các file khi đo thành công lên server.
5. Nhập số lần Đo lại tối đa.
6. Nhập Mô tả nếu cần, sau đó nhấn .
[ảnh]
[ảnh]
Lưu ý: Các thông tin được đánh số trong ảnh là bắt buộc. Hệ thống không cho lưu nếu tên bị trùng hoặc thiếu thông tin bắt buộc.

### Chỉnh sửa thông tin loại thiết bị
Nhấn biểu tượng  tại loại thiết bị cần cập nhật.
[ảnh]
[ảnh]
1. Nhập Loại thiết bị
2.Chọn Kiểu Logfile.
3. Chọn Vị trí có loại thiết bị này.
4. Nhập Đường dẫn Server sử dụng để lưu các file khi đo thành công lên server.
5. Nhập số lần Đo lại tối đa.
6. Nhập Lý do thay đổi, để khi tìm kiếm thông tin lịch sử thay đổi của dữ liệu được chi tiết nguyên nhân vì sao cần thay đổi
7. Nhập Mô tả nếu cần, sau đó nhấn .
[ảnh]
[ảnh]
Lưu ý: Loại thiết bị không được trùng với loại thiết bị khác. Các thông tin được đánh số là thông tin bắt buộc. Mã loại không chỉnh sửa.

### Xóa loại thiết bị
Chọn biểu tượng xóa tại loại thiết bị cần xóa và xác nhận thao tác nếu hệ thống yêu cầu.
[ảnh]
Chỉ xóa được khi loại thiết bị không có thiết bị đo liên kết. Nếu còn dữ liệu liên kết, hệ thống từ chối xóa.
Khi được phép xóa, người dùng nhập lý do xóa, nhấn  để lưu thay đổi.
[ảnh]
[ảnh]

### Lịch sử thay đổi
Nhấn biểu tượng  tại dòng loại thiết bị. Màn hình chỉ hiển thị lịch sử của loại thiết bị đó.
[ảnh]
[ảnh]
Lịch sử thay đổi của một loại thiết bị
[ảnh]

### Lịch sử tổng quát
Lịch sử tổng quát tra cứu toàn bộ thay đổi của loại thiết bị trên hệ thống. Có thể lọc theo các thông tin có trên màn hình và khoảng thời gian.
[ảnh]
Thông tin lịch sử gồm: Mã loại thiết bị, Tên loại thiết bị, Mô tả, Thao tác, Lý do, Mã nhân viên và Ngày tạo.

## Thông tin các Kiểu Logfile (cần viết lại)
Kiểu logfile sẽ quyết định đến việc cấu hình logfile và các logic tổng hợp dữ liệu dưới phần mềm.
Hiện tại hệ thống đang ghi nhận có các kiểu logfile sau:
1. Kiểu Template: được đọc dữ liệu từ form mẫu, báo cáo đã được tạo bao gồm nội dung và dữ liệu. Hệ thống cần được đẩy lên một file mẫu để khi thực hiện đo thành công người dùng sẽ nhập kết quả vào và đẩy kết quả lên web bằng phần mềm.
2. Kiểu VHX: Mỗi file là kết quả đo của 1 pcs, trong đó bao gồm kết quả đo của các nội dung.
3. Kiểu Laser Microscope: File gồm nhiều nội dung đo được chia thành nhiều cột lưu giá trị, các giá trị đo tại các điểm trên PCS được trình bày thành cột dọc.
4. Kiểu Mitutoyo: file có nội dung đo được chia thành 2 cột, cần kết hợp lại để lấy được giá trị chính xác của PCS.
Có 2 trường hợp file:
Trường hợp 1: Các PCS chung 1 file nhưng nội dung đo chia thành nhiều file; setup file chứa psc = 1
Trường hợp 2: Các nội dung chung file nhưng pcs chia thành nhiều file đo; setup file chứa psc = n (n là số nguyên dương)
5. Kiểu Tking: là loại file có nhiều trường hợp nhất được ghi nhận đến thời điểm hiện tại. Có tổng cộng 4 trường hợp:
Trường hợp 1: File có toàn bộ nội dung đo của nhiều pcs dữ liệu trình bày theo hướng ngang
Trường hợp 2: File có toàn bộ nội dung đo của nhiều pcs dữ liệu trình bày theo hướng dọc
Trường hợp 3: File có một nội dung đo của nhiều pcs
Trường hợp 4: File gồm nhiều nội dung đo và nhiều pcs nhưng cần chuyển đổi
6. Kiểu Manual Input: Khi chọn kiểu logfile này, hệ thống sẽ tạo 1 màn hình nhập kết quả đo trực tiếp trên web cho người dùng nhập dữ liệu từ bàn phím hoặc copy vào.

## Quản lý thiết bị đo/Equipment
Chức năng quản lý các thiết bị được sử dụng để đo các nội dung tại các vị trí (phòng đo) trên hệ thống.
Màn hình danh sách thiết bị đo
[ảnh]
Để tìm kiếm, nhấn  để hiển thị ô nhập tìm kiếm
[ảnh]
Chọn Vị trí, chọn Loại thiết bị, nhập Mã thiết bị hoặc nhập Tên thiết bị và nhấn  để lọc danh sách.
[ảnh]
[ảnh]
Nhấn  để xóa điều kiện tìm kiếm.
[ảnh]
Chọn  để thêm thiết bị đo mới.
[ảnh]
Chọn  bên cạnh nút thêm mới để xem lịch sử chỉnh sửa của tất cả các thiết bị.
[ảnh]
Tại cột Thao tác:
- Nhấn biểu tượng  để chỉnh sửa
[ảnh]
- Nhấn biểu tượng  để xóa
[ảnh]
- Nhấn biểu tượng  để xem lịch sử của bản ghi.
[ảnh]

### Thêm thiết bị đo mới
[ảnh]
1. Nhập Mã thiết bị đang được quản lý, mã định danh của thiết bị đo
2. Nhập Tên thiết bị đang được quản lý, tên của thiết bị được đặt
3. Chọn Vị trí đang sử dụng thiết bị này
4. Chọn Loại thiết bị để xác định thiết bị này đo loại log nào
5. Nhập Hạn sử dụng (Calib Date), nếu thiết bị hết hạn sử dụng thì hệ thống sẽ chặn không cho phép đo yêu cầu nào tại thiết bị này.
6. Nhập Mô tả nếu cần, sau đó nhấn .
[ảnh]
[ảnh]
Lưu ý: Các thông tin được đánh số trong ảnh là bắt buộc. Hệ thống không cho lưu nếu mã thiết bị + tên thiết bị bị trùng hoặc thiếu thông tin bắt buộc.

### Chỉnh sửa thông tin thiết bị đo
Nhấn biểu tượng  tại thiết bị cần cập nhật.
[ảnh]
[ảnh]
1. Nhập Mã thiết bị đang được quản lý, mã định danh của thiết bị đo
2. Nhập Tên thiết bị đang được quản lý, tên của thiết bị được đặt
3. Chọn Vị trí đang sử dụng thiết bị này
4. Chọn Loại thiết bị để xác định thiết bị này đo loại log nào
5. Nhập Hạn sử dụng (Calib Date), nếu thiết bị hết hạn sử dụng thì hệ thống sẽ chặn không cho phép đo yêu cầu nào tại thiết bị này.
6. Nhập Lý do thay đổi, để khi tìm kiếm thông tin lịch sử thay đổi của dữ liệu được chi tiết nguyên nhân vì sao cần thay đổi
7. Nhập Mô tả nếu cần, sau đó nhấn .
[ảnh]
[ảnh]
Lưu ý: Loại thiết bị không được trùng với loại thiết bị khác. Các thông tin được đánh số là thông tin bắt buộc. Mã thiết bị không chỉnh sửa.

### Xóa loại thiết bị
Chọn biểu tượng xóa tại loại thiết bị cần xóa và xác nhận thao tác nếu hệ thống yêu cầu.
[ảnh]
Khi được phép xóa, người dùng nhập lý do xóa, nhấn  để lưu thay đổi.
[ảnh]
[ảnh]

### Lịch sử thay đổi
Nhấn biểu tượng  tại dòng loại thiết bị. Màn hình chỉ hiển thị lịch sử của loại thiết bị đó.
[ảnh]
[ảnh]
Lịch sử thay đổi của một loại thiết bị
[ảnh]

### Lịch sử tổng quát
Lịch sử tổng quát tra cứu toàn bộ thay đổi của loại thiết bị trên hệ thống. Có thể lọc theo các thông tin có trên màn hình và khoảng thời gian.
[ảnh]
Thông tin lịch sử gồm: Equipment Code (được tạo bởi hệ thống), Mã thiết bị (mã định danh được quản lý tại các phòng đo), Tên thiết bị, Loại thiết bị, Vị trí, Hạn sử dụng, Mô tả, Thao tác, Lý do, Mã nhân viên và Ngày tạo.

# Quản lý nội dung IPQC/IPQC Content
Chức năng quản lý các nội dung IPQC thực hiện đo theo công đoạn và các thiết bị cần sử dụng để đo nội dung.
Màn hình quản lý nội dung IPQC
[ảnh]
Để màn hình hiển thị các nội dung IPQC đã khai báo, vui lòng chọn Tên công đoạn tương ứng để hiển thị:
[ảnh]
Nhấn  để xóa điều kiện tìm kiếm và hiển thị màn hình mặc định.
[ảnh]
Chọn  để thêm nội dung IPQC mới theo công đoạn.
[ảnh]
Chọn  bên cạnh nút thêm mới để xem lịch sử chỉnh sửa của tất cả các nội dung IPQC.
[ảnh]
Tại cột Thao tác:
- Nhấn biểu tượng  để chỉnh sửa
[ảnh]
- Nhấn biểu tượng  để tạo bản sao thông tin của nội dung IPQC được nhấn
[ảnh]
- Nhấn biểu tượng  để xóa
[ảnh]
- Nhấn biểu tượng  để xem lịch sử của bản ghi.
[ảnh]
Có thể thao tác thay đổi thứ tự hiển thị của các nội dung đo bằng cách kéo thả biểu tượng  ngay cột đầu tiên của các nội dung.
[ảnh]
[ảnh]

### Thêm nội dung đo mới
[ảnh]
1. Nhập IPQC Content tiếng Việt (VI) và tiếng Anh (EN) đang được quản lý cho công đoạn đã chọn
2. Chọn Loại thiết bị được sử dụng để đo nội dung này
- Có thể nhấn để thêm nhiều thiết bị phân bổ đo cho nội dung.
[ảnh]
- Nhấn  để xóa bớt các thiết bị thực hiện đo nội dung này
[ảnh]
3. Chọn Vị trí đang sử dụng thiết bị này
4. Nhập Quantity NPI là số lượng pcs cần đo của nội dung này nếu là hàng NPI
5. Nhập Quantity Mass là số lượng pcs cần đo của nội dung này nếu là hàng Mass
6. Nhập Mô tả nếu cần, sau đó nhấn
[ảnh]
Bên cạnh đó, người dùng có thể nhập thêm Đơn vị giá trị đo của nội dung; nhập Order vị trí của nội dung trong báo cáo; chọn SPC Rule để kiểm soát các nội dung.
[ảnh]
Lưu ý: Các thông tin được đánh số trong ảnh là bắt buộc.
Hệ thống không cho lưu nếu:
- Nội dung đo bị trùng.
- Người dùng khai báo trùng loại thiết bị nhưng khác phòng ban cho một nội dung đo.
- Thiếu các nội dung bắt buộc.

### Chỉnh sửa nội dung đo
Nhấn biểu tượng  tại nội dung cần cập nhật.
[ảnh]
[ảnh]
1. Nhập IPQC Content tiếng Việt (VI) và tiếng Anh (EN) đang được quản lý cho công đoạn đã chọn
2. Chọn Loại thiết bị được sử dụng để đo nội dung này
- Có thể nhấn để thêm nhiều thiết bị phân bổ đo cho nội dung.
[ảnh]
- Nhấn  để xóa bớt các thiết bị thực hiện đo nội dung này
[ảnh]
3. Chọn Vị trí đang sử dụng thiết bị này
4. Nhập Quantity NPI là số lượng pcs cần đo của nội dung này nếu là hàng NPI
5. Nhập Quantity Mass là số lượng pcs cần đo của nội dung này nếu là hàng Mass
6. Nhập Lý do thay đổi, để khi tìm kiếm thông tin lịch sử thay đổi của dữ liệu được chi tiết nguyên nhân vì sao cần thay đổi
7. Nhập Mô tả nếu cần, sau đó nhấn .
[ảnh]
Bên cạnh đó, người dùng có thể nhập thêm Đơn vị giá trị đo của nội dung; nhập Order vị trí của nội dung trong báo cáo; chọn SPC Rule để kiểm soát các nội dung.
[ảnh]
Lưu ý: Các thông tin được đánh số trong ảnh là bắt buộc.
Hệ thống không cho lưu nếu:
- Nội dung đo bị trùng.
- Người dùng khai báo trùng loại thiết bị nhưng khác phòng ban cho một nội dung đo.
- Thiếu các nội dung bắt buộc.

### Copy nội dung đo
Chọn  tại nội dung cần sao chép thông tin đã khai báo.
[ảnh]
[ảnh]
Hệ thống tạo bản sao của nội dung được chọn, IPQC content thêm đuôi _Copy.
Có thể lưu trực tiếp hoặc chỉnh sửa như mục 2.1.2. Chỉnh sửa nội dung đo.

### Xóa nội dung đo của công đoạn
Chọn biểu tượng  tại nội dung đo cần xóa và xác nhận thao tác nếu hệ thống yêu cầu.
[ảnh]
[ảnh]
Chỉ xóa được khi nội dung đo không kích hoạt tiêu chuẩn đo. Nếu nội dung được sử dụng (Active) tại màn khai báo tiêu chuẩn (Spec) sẽ chặn không cho xóa.
Khi được phép xóa, người dùng nhập lý do xóa, nhấn  để lưu thay đổi.
[ảnh]
[ảnh]

### Lịch sử thay đổi
Nhấn biểu tượng  tại dòng nội dung đo. Màn hình chỉ hiển thị lịch sử của nội dung IPQC đó.
[ảnh]
[ảnh]
Lịch sử thay đổi của một nội dung đo
[ảnh]

### Lịch sử tổng quát (đang lỗi hiển thị)
Lịch sử tổng quát tra cứu toàn bộ thay đổi của nội dung đo thuộc các công đoạn. Có thể lọc theo các thông tin có trên màn hình và khoảng thời gian.

# Khai báo và quản lý tiêu chuẩn theo Item Name
Chức năng quản lý tiêu chuẩn các nội dung đo IPQC theo các Item Name cho từng công đoạn.
Màn hình quản lý tiêu chuẩn theo Item Name
[ảnh]
Để màn hình hiển thị các tiêu chuẩn của các Item đã khai báo theo công đoạn, vui lòng chọn Tên công đoạn tương ứng để hiển thị:
[ảnh]
Các trạng thái cài đặt tiêu chuẩn của Item Name:
: Item Name chưa được cài đặt tiêu chuẩn, ưu tiên hiển thị lên trên
[ảnh]
: Item Name đã cài đặt tiêu chuẩn và lưu lại thông tin trên hệ thống
[ảnh]
Nhấn  để xóa điều kiện tìm kiếm và hiển thị màn hình mặc định.
[ảnh]
Chọn  bên phải phía trên màn hình để xem lịch sử chỉnh sửa của tất cả các tiêu chuẩn.
[ảnh]
Tại cột Thao tác hiển thị theo trạng thái của Item Name
Trạng thái :
[ảnh]
- Nhấn biểu tượng  để thực hiện cài đặt tiêu chuẩn cho Item Name được chọn
[ảnh]
Trạng thái :
[ảnh]
- Nhấn biểu tượng  để xóa các cài đặt
[ảnh]
- Nhấn biểu tượng  để xem thông tin chi tiết của Tiêu chuẩn
[ảnh]

## Cài đặt tiêu chuẩn IPQC theo Item Name
Khi người dùng nhấn  tại Item Name có trạng thái Not Set, màn hình thêm mới hiển thị:
[ảnh]
[ảnh]

### Các thao tác liên quan đến hiển thị
- Chọn Loại thiết bị để lọc các công đoạn đo bằng thiết bị này:
[ảnh]
- Nhập Nội dung IPQC để lọc các nội dung trùng:
[ảnh]
- Thu gọn/Mở rộng thông tin của 1 mặt (Side):
[ảnh]
Ngay trên tiêu đề Thông số theo mặt:
+ Nếu nút mũi tên hướng lên, khi nhấn vào sẽ thu gọn thông tin của mặt đó (Như side A trong ảnh)
+ Nếu nút mũi tên hướng xuống, khi nhấn vào sẽ hiển thị toàn bộ thông tin của mặt đó (Như side B trong ảnh)
- Thu gọn/Mở rộng thông tin của cả 2 mặt:
Nhấn , thông số cả 2 mặt A và B thu gọn như ảnh dưới
[ảnh]
[ảnh]
Nhấn , thông số cả 2 mặt A và B hiển thị toàn bộ như ảnh dưới
[ảnh]
[ảnh]

### Các thao tác khai báo mới
[ảnh]
1. Thông tin Tên công đoạn và Item Name được truyền dữ liệu từ màn hình trước.
[ảnh]
2. Nhập Thứ tự kiểm tra/Sequence của Item chạy công đoạn này
[ảnh]
Có thể nhập thêm
- Đơn vị: Khi tạo yêu cầu, gợi ý số lượng mẫu cần lấy cho loại hàng chạy công đoạn này
- Thời gian thực hiện (Phút): Được sử dụng để tính Thời hạn = Thời điểm tạo + Thời gian thực hiện
- Số lượng lỗ/Pcs: Một số loại hàng khi thực hiện đo cần đục lỗ để đo, đây là số lượng gợi ý cho các loại hàng đó
[ảnh]
3. Cài đặt tiêu chuẩn cho nội dung nào, nhấn tích chọn ô tại cột Hoạt động
[ảnh]
Khi đó các ô nhập tiêu chuẩn sẽ hiển thị cho người dùng nhập.
4. Nhập tiêu chuẩn X Spec:
- Bắt buộc nhập LL hoặc UL
- Các đường LCL chỉ hiển thị khi nhập LL; Các đường UCL chỉ hiển thị khi nhập UL
- Target: Đường kiểm soát đạt chuẩn theo yêu cầu của khách hàng
- Center Line: Đường trung bình của các giá trị tính được trong tháng trước dựa trên 2 đường kiểm soát
- Thứ các tiêu chuẩn nhập từ bé nhất đến lớn nhất:
LL < LCL < CenterLine và Target < UCL < UL
- Các tiêu chuẩn cho phép nhập số thập phân đến 2 chữ số sau dấu phẩy, không nhập số âm
Tiêu chuẩn R Spec hoặc tiêu chuẩn CPK sẽ được nhập nếu có yêu cầu.
[ảnh]
5. Cuộn xuống cuối màn hình hoặc nhấn Thu gọn tất cả, nhấn
[ảnh]
[ảnh]
6. Hệ thống hiển thị hộp thoại xác nhận như sau:
[ảnh]
Nhấn  để lưu các thay đổi cài đặt liên quan đến tiêu chuẩn.
[ảnh]
Nhấn  sẽ đóng hộp thoại và người dùng tiếp tục thao tác nhập tiêu chuẩn.
[ảnh]
7. Khi lưu thành công, tiêu chuẩn của Item Name thuộc công đoạn đã cài đặt sẽ được đặt trạng thái là Set.
[ảnh]

# Khai báo và quản lý tiêu chuẩn theo Item Code

# Quản lý yêu cầu
Chức năng được sử dụng để theo dõi các yêu cầu đo hàng tới các phòng ban tương ứng. Màn hình chính hiển thị:
[ảnh]
Thẻ trạng thái của các yêu cầu:
[ảnh]
Khi người dùng nhấn vào trạng thái bất kì, màn hình hiển thị các yêu cầu tương ứng.
[ảnh]

## Tìm kiếm yêu cầu trên hệ thống
Khi người dùng nhấn  trên màn hình, hệ thống hiển thị các ô nhập thông tin tìm kiếm.
[ảnh]
[ảnh]
Các thông tin tìm kiếm người dùng có thể nhập:
Nhập Mã yêu cầu
Chọn Tên công đoạn
Chọn Mã máy
Nhập Indi Number
Chọn Item Code
Chọn Trạng thái
Chọn Mức ưu tiên
Nhập Khoảng thời gian From – To
Nhấn  để hệ thống tìm kiếm yêu cầu khớp với điều kiện tìm kiếm.
[ảnh]
Nhấn  để xóa điều kiện tìm kiếm.
[ảnh]
Các dữ liệu trong bảng:
| Tên cột | Ý nghĩa |
|---|---|
| Trạng thái | Trạng thái hiện tại của Yêu cầu |
| Kết quả đo | Khi hoàn thành yêu cầu, hệ thống trả về kết quả đo<br>OK: Kết quả đo không có bất thường<br>NG: Kết quả đo bị lỗi, cần điều tra nguyên nhân |
| Mã yêu cầu | Mã yêu cầu được tạo theo format: RYYMMDD_XXXX, trong đó:<br>YY: Đuôi của năm tạo yêu cầu<br>MM: Tháng tạo yêu cầu<br>DD: Ngày tạo yêu cầu, với các ngày 1, 2, 3, … hiển thị dạng 01, 02, 03, …<br>XXXX: Số thứ tự của yêu cầu được tạo trong ngày |
| Tên công đoạn | Công đoạn chạy hàng tạo yêu cầu |
| Mã máy | Máy chạy hàng tạo yêu cầu |
| Indi Number | Mã Indi của hàng tạo yêu cầu |
| Item Name | Tên hàng tạo yêu cầu |
| Item Code | Mã hàng tạo yêu cầu |
| Lot No | Lô hàng yêu cầu |
| Sequence | Mã Sequence |
| Ngày tạo | Ngày tạo yêu cầu |
| Thời hạn | Thời hạn hoàn thành yêu cầu |
| Mức ưu tiên | Mức độ ưu tiên đo của yêu cầu, hiện tại đang có 3 cấp độ<br>1-Thấp, 2-Trung bình, 3-Cao<br>Cấp độ càng cao, yêu cầu đó càng cần được thực hiện sớm để trả lại kết quả. |

## In QR Code
Tại cột đầu tiên của danh sách yêu cầu, có các ô tích chọn, người dùng chọn các yêu cầu cần in mã QR
[ảnh]
Sau đó nhấn  > Hệ thống hiển thị một cửa sổ in trực tiếp từ trình duyệt
[ảnh]
[ảnh]
Người dùng xác nhận thông tin và nhấn
-  để in ra (cần check Printer trước khi thực hiện in)
[ảnh]
-  để hủy thao tác in, đóng cửa sổ in mã
[ảnh]

## Tạo yêu cầu
Nhấn  tại góc trên bên phải màn hình (dưới account)
[ảnh]
[ảnh]
Màn hình tạo yêu cầu hiển thị:
[ảnh]
Bước 1: Người dùng Scan mã máy (Machine ID) vào ô Mã máy
[ảnh]
Khi mã máy được scan thành công, hệ thống lấy được dữ liệu:
Tên máy: Khai báo theo mã máy
Tên Công đoạn: Công đoạn sử dụng máy này
Bước 2: Người dùng Scan Indication Number vào ô Indi Number
[ảnh]
Khi mã Indication được scan thành công, hệ thống lấy được dữ liệu:
Item Name: Tên Item của loại hàng cần tạo yêu cầu đo.
Item Code: Mã Item của loại hàng cần tạo yêu cầu đo.
Lot No: Được cắt chuỗi từ Indication Number (bắt đầu từ sau kí tự B).
Build: Tự động link dựa vào dữ liệu Item Code, dựa vào Build hệ thống sẽ xác nhận Indication này thuộc loại hàng nào (NPI/Mass) để thực hiện đo số lượng pcs tương ứng.
Bước 3: Chọn Sequence:
[ảnh]
Mã Sequence được kết hợp từ tên Công đoạn + Item Code được PE set tại màn Quản lý Tiêu chuẩn
[ảnh]
Sau khi chọn Sequence có thể nhấn  để xem các nội dung cần thực hiện đo của yêu cầu này.
[ảnh]
[ảnh]
Từ tổ hợp Tên công đoạn + Item Code + Sequence, hệ thống lấy được các thông tin sau:
[ảnh]
Gợi ý Số lượng mẫu: Số mẫu cần lấy để mang đi đo
Thời gian đo (ước tính) của số mẫu đó
Thời hạn hoàn thành và trả lại kết quả
Các nội dung cần đo cho Item chạy Công đoạn đã nhập, lưu ý:
Các nội dung đo cho từng thiết bị thuộc các phòng ban khác nhau
Tiêu chuẩn mà kết quả đo cần đạt
Số lượng pcs cần đo để lấy kết quả (dựa vào Build của Item)
Bước 4: Sau khi kiểm tra các thông tin, nhấn  để gửi thông tin yêu cầu.
[ảnh]
Người dùng có thể nhập thêm Mô tả để ghi chú cho yêu cầu này.
[ảnh]
Lưu ý: Với mỗi tổ hợp Mã máy + Indi Number → chỉ được tạo 1 lần duy nhất
Nếu yêu cầu với tổ hợp đã tạo bị Hủy thì có thể thực hiện tạo lại.
Khi tạo yêu cầu thành công, yêu cầu được hiển thị trong bảng danh sách yêu cầu:
[ảnh]
Yêu cầu mới tạo sẽ có trạng thái Đã yêu cầu.

## Xem thông tin chi tiết của yêu cầu
Tại màn quản lý Yêu cầu, nhấn vào trạng thái hiển thị link tại cột trạng thái ví dụ như .
[ảnh]
[ảnh]
Chi tiết yêu cầu hiển thị:
[ảnh]
Nếu cần Hủy yêu cầu, nhấn nút  trên góc phải hộp thoại.
[ảnh]
Nhấn vào trạng thái hiển thị link tại dòng trạng thái để xem trạng thái của tất cả các thiết bị đo kết quả.
[ảnh]
Màn chi tiết yêu cầu tổng hiển thị:
[ảnh]
Hoặc nhấn vào trạng thái của cột trong bảng chia vị trí đo và thiết bị bên dưới để vào chi tiết của kết quả đo:
[ảnh]
Màn chi tiết kết quả đo hiển thị:
[ảnh]
Người dùng có thể nhấn  tại mục Đường dẫn thư mục máy chủ để copy đường dẫn chứa file thực hiện đo.
[ảnh]
Nhấn vào link tại cột Kết quả đo để xem chi tiết kết quả đo nội dung của các pcs.
Kết quả đo hiện tại hiển thị sẽ là kết quả đo gần nhất của các nội dung.
[ảnh]
Chi tiết các dữ liệu đo được hiển thị, nếu có nhiều hơn 1 lần đo hệ thống sẽ hiển thị các lần đo, người dùng chỉ cần nhấn vào lần đo để xem kết quả đo của lần ấy.
[ảnh]

# Tiếp nhận yêu cầu
Chức năng được sử dụng để nhận và quản lý các yêu cầu thuộc các vị trí đo khác nhau.
Người dùng được phân vào phòng ban nào sẽ chỉ chọn được các vị trí đo thuộc phòng ban đó.
[ảnh]

## Nhận yêu cầu và phân bổ vị trí đặt mẫu
Bước 1: Chọn Vị trí đo
[ảnh]
Hệ thống hiển thị các yêu cầu được gửi tới vị trí đo này.
Bước 2: Scan mã yêu cầu được gửi tới trên mẫu đo
[ảnh]
Bước 3: Khi scan thành công, hệ thống hiển thị hộp thoại xác nhận.
[ảnh]
Nhấn  để thực hiện nhận mẫu và nhận yêu cầu đo.
[ảnh]
Nhấn  để scan yêu cầu khác trước.
[ảnh]
Bước 4: Khi xác nhận nhận mẫu, nhận mẫu thành công trong trường hợp:
Trong vị trí đo có kệ chứa mẫu phù hợp với yêu cầu:
+ Nhận mẫu của công đoạn gửi yêu cầu
+ Kệ nhận nhận loại mẫu yêu cầu gửi tới
+ Vị trí chứa trên kệ còn trống
Yêu cầu được gửi tới đúng phòng ban
[ảnh]
Hệ thống báo thành công khi nhận mẫu thành công, hệ thống cũng tự động gợi ý vị trí đặt mẫu phù hợp cho yêu cầu.
Sau khi nhận mẫu thành công, có thể điều chỉnh mức độ ưu tiên thực hiện yêu cầu bằng cách:
Nhấn link trạng thái  để hiển thị chi tiết yêu cầu đo:
[ảnh]
[ảnh]
Hộp thoại thông tin chi tiết hiển thị, người dùng chọn Mức ưu tiên phù hợp cho yêu cầu:
[ảnh]
Khi thực hiện thay đổi mức ưu tiên, hệ thống hiển thị một hộp thoại xác nhận:
[ảnh]
Nhấn  để thay đổi mức ưu tiên của yêu cầu.
[ảnh]
Nhấn  thì yêu cầu vẫn giữ mức ưu tiên cũ.
[ảnh]

## Xem chi tiết yêu cầu
Tại màn Tiếp nhận, nhấn vào trạng thái hiển thị link tại cột trạng thái ví dụ như  .
[ảnh]
[ảnh]
Chi tiết yêu cầu hiển thị:
[ảnh]
Nhấn vào trạng thái hiển thị link tại dòng trạng thái để xem trạng thái của tất cả các thiết bị đo kết quả.
[ảnh]
Màn chi tiết yêu cầu tổng hiển thị:
[ảnh]
Hoặc nhấn vào trạng thái của cột trong bảng chia vị trí đo và thiết bị bên dưới để vào chi tiết của kết quả đo:
[ảnh]
Màn chi tiết kết quả đo hiển thị:
[ảnh]
Người dùng có thể nhấn  tại mục Đường dẫn thư mục máy chủ để copy đường dẫn chứa file thực hiện đo.
[ảnh]
Nhấn vào link tại cột Kết quả đo để xem chi tiết kết quả đo nội dung của các pcs.
Kết quả đo hiện tại hiển thị sẽ là kết quả đo gần nhất của các nội dung.
[ảnh]
Chi tiết các dữ liệu đo được hiển thị, nếu có nhiều hơn 1 lần đo hệ thống sẽ hiển thị các lần đo, người dùng chỉ cần nhấn vào lần đo để xem kết quả đo của lần ấy.
[ảnh]

# Các trạng thái của yêu cầu
Các trạng thái của yêu cầu và các chi tiết bên trong được hiển thị lần lượt như ảnh dưới.
[ảnh]
Nếu cần Hủy yêu cầu thì có thể nhấn Hủy khi yêu cầu đang ở trạng thái Đã yêu cầu.
