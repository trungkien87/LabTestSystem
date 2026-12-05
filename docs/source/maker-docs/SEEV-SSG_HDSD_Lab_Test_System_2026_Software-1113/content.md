<!-- Nguồn: SEEV-SSG_HDSD_Lab_Test_System_2026_Software-1113.docx. Ảnh lược, vị trí ảnh ghi [ảnh]. -->

|  |
|
|  |
| LAB TEST SYSTEM<br>Hạng mục: Phần mềm tại phòng đo |
|  |

# Khởi động phần mềm
Tại các máy tổng hợp kết quả đo, sau khi thực hiện đo các nội dung IPQC cho các pcs, người dùng nhấn vào phần mềm đọc log trên màn hình.
[ảnh]

# Màn hình chính và kết quả đo
[ảnh]
Tại màn hình chính, người dùng sử dụng để thực hiện thao tác nhận yêu cầu và nhập kết quả sau khi đo lên hệ thống.
Các yêu cầu được phân bổ đến máy đo này sẽ hiển thị ngay tại mục Pending (chờ đo) của giao diện.
[ảnh]
Các yêu cầu đã hoàn thành các nội dung đo và tổng hợp kết quả sẽ nằm tại phần Finished (Hoàn thành).
[ảnh]
Các yêu cầu tại đây sẽ hiển thị cả các giá trị đo và phán định kết quả đo từ phần mềm. Để xem chi tiết các giá trị đo, click đúp chuột vào dòng yêu cầu cần xem.
[ảnh]
Màn hình hiển thị kết quả đo hiển thị:
[ảnh]
Các yêu cầu đã thực hiện đo nhiều lần, người dùng nhấn vào lần đo cần xem, màn hình hiển  thị các giá trị đo được tại các lần đo tương ứng.
[ảnh]
Để xem chi tiết các nội dung đo được kết quả nào, nhấn vào nội dung tại mục chi tiết yêu cầu của Side cần xem, hệ thống hiển thị giá trị đo tương ứng:
[ảnh]
Đối với các loại máy khác nhau, phần mềm sẽ có cách tổng hợp lại các log tương ứng với logic lấy kết quả đo vào báo cáo.
Để thay đổi loại máy, người dùng cần thực hiện cấu hình cho phần mềm trên máy.
Thao tác được hướng dẫn tại mục 3. Cấu hình cho phần mềm (Truy cập nhanh bằng cách giữ phím Ctrl trên bàn phím và Click chuột).

# Cấu hình cho phần mềm (Dành cho quản trị/quản lý)
Nhấn vào mục Cài đặt góc phải dưới của màn hình.
[ảnh]
Màn hình cấu hình cho phần mềm xuất hiện:
Quản trị viên (Người thực hiện cài đặt phần mềm có account quản trị hoặc quản lý) cần lưu ý các thông tin sau để cấu hình hệ thống.
[ảnh]
Lưu ý: các thông tin Location + Equipment Type + Equipment đều phải được nhập trước trên website, nếu không sẽ không hiển thị tại phần mềm.
Location: Vị trí của máy hiện tại
Equipment Type: Loại máy đo hiện tại đang thuộc loại nào
Equipment: Mã máy đo hiện tại thực hiện các thao tác nhận và tổng hợp kết quả

# Nhận mẫu đo và thực hiện đo
Sau khi thực hiện nhận mẫu trên website của hệ thống Lab Test.
Công nhân mang mẫu đo kèm mã QR của yêu cầu (QR Code Request NO) đến máy thực hiện đo và tổng hợp kết quả đo.
Bước 1: Nhấn chuột vào ô Mã yêu cầu, thực hiện scan mã QR.
[ảnh]
Bước 2: Sau khi Scan thành công Mã yêu cầu, người dùng tiếp tục Scan Mã nhân viên của người thực hiện đo mẫu này.
[ảnh]
Bước 3: Scan mã nhân viên thành công, hệ thống hiển thị trạng thái của Request được nhận là đang đo
[ảnh]
Bước 4: Nhấn  sẽ mở trực tiếp vị trí cần lưu logfile/file dữ liệu cần xử lý thành báo cáo.
[ảnh]
- Có thể config vào vị trí folder máy đo xuất log/kết quả đo vào đó.
- Hệ thống có thể tự động tạo các folder tương ứng theo cài đặt cấu hình log trên web.
Ví dụ: Nội dung của công đoạn RTR Etching được đo tại QA Lab – F5 bằng máy VHX được config như sau:
[ảnh]
Tại cột Đường dẫn thư mục có điền tên thư mục chứa file, hệ thống tự động tạo các folder tương ứng:
[ảnh]
Người dùng lưu các file data vào các thư mục này, bao gồm file dữ liệu và các file liên quan.
[ảnh]
Nút  có 2 trường hợp sử dụng:
[ảnh]
Trường hợp 1: Khi đang đo 1 yêu cầu bất kì, nhấn nút này sẽ đưa yêu cầu đó về trạng thái nhận mẫu, coi như chưa đo.
Trường hợp 2: Khi mới scan mã yêu cầu nhưng cần đo yêu cầu khác trước có thể nhấn nút này để nhập lại mã yêu cầu mới.
Bước 5: Service thực hiện tổng hợp kết quả đo
Nút  chỉ sáng khi trong thư mục (theo nút ) đã có file dữ liệu và các tệp liên quan.
[ảnh]
[ảnh]
Nhấn nút này hệ thống tiến hành tìm dữ liệu theo các thông tin đã config. Sau khi tìm dữ liệu thành công, hệ thống bắt đầu tổng hợp theo các logic của từng loại máy.
Trong khi hệ thống đang tổng hợp, người dùng cần đo yêu cầu khác trước hoặc bổ sung thêm file, có thể nhấn nút  để dừng tiến trình đo.
[ảnh]
[ảnh]

# Logic tổng hợp kết quả đo
Với mỗi một loại thiết bị được sử dụng để đo các nội dung trong hệ thống sẽ có một logic tổng hợp kết quả khác nhau.

## Logic tổng hợp kết quả đo của VHX
Lấy ví dụ: Công đoạn RTR Etching cần đo các nội dung
