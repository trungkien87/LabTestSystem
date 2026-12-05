# Sheet: Nikon

Nguồn: `SEEV-SSG_Lab_Test_System_LogicLog-20261111.xlsx` · sheet 10/15 · 34 dòng có dữ liệu · ảnh nhúng bị lược: 6

| Với các request cần đo tại máy Nikon |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Đặt vấn đề: |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Công đoạn bao gồm các nội dung khai báo trên hệ thống như sau |  |  |  |  |  |  |  |  | STT | Nội dung | Số pcs |  |  |  |  |  |  |  |  |  |  |  |  |
| Trong đó: |  |  |  |  |  |  |  |  | 1 | FAI24 | 16 |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  | 2 | FAI25 |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  | 3 | FAI53-1 |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  | 4 | FAI53-2 |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Thao tác số 1 | Công nhân thực hiện đo các nội dung trong request trên pcs |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Sau khi đo, máy đo trả về file bao gồm các nội dung đo của các pcs |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Nội dung logfile |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Các pcs |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Các giá trị đo được theo nội dung của các pcs |  |  |
|  |  |  | Các nội dung đo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Thao tác số 2 | Xử lý dữ liệu đo thành file báo cáo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Hiện tại công nhân sau khi thực hiện đo xong sẽ sử dụng VBA để tổng hợp kết quả đo thành báo cáo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Logic fill kết quả đo vào báo cáo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Với mỗi dòng là 1 nội dung đo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Mỗi cột sau LowerTol là giá trị đo của 1pcs |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Các giá trị đo của pcs theo nội dung được fill tương ứng như ảnh bên dưới |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Khi khai báo trên hệ thống |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Có thể áp dụng cách khai báo theo trường hợp của máy Tking theo hướng ngang (trường hợp 1) nhưng sẽ có 1 số thay đổi để áp dụng được cho Nikon |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Hoặc có thể áp dụng khai báo theo Template, quan trọng đúng nội dung + hướng đọc + ô lấy dữ liệu |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Theo từng loại Content IPQC |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Đường dẫn thư mục: Vị trí của file CSV cần tổng hợp (nếu chia đo Side A và Side B) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Tên file: Tên chính xác của file chứa dữ liệu hệ thống cần lấy |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Định dạng file: Mặc định CSV |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Ô bắt đầu: Vị trí bắt đầu quét dữ liệu trong file xlsx, nhập cột-dòng, ví dụ: G2 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Hướng: Hướng quét dữ liệu của hệ thống |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Hướng ngang: đọc từ trái sang phải |  |  |  | Log Nikon áp dụng hướng đọc này |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Bước nhảy (Step): Vì các pcs được bố trí theo hàng ngang, liền kề nhau |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | người dùng có thể nhập bước nhảy = 1 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | Khi service quét dữ liệu, đến khi đủ theo số lượng pcs đã tạo yêu cầu -> dừng |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Các nội dung theo từng loại hàng sẽ có thứ tự khác nhau |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Người dùng config theo ItemCode để dữ liệu có thể đúng nhất |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
