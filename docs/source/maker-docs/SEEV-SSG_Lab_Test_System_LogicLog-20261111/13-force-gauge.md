# Sheet: Force Gauge

Nguồn: `SEEV-SSG_Lab_Test_System_LogicLog-20261111.xlsx` · sheet 13/15 · 37 dòng có dữ liệu · ảnh nhúng bị lược: 6

| Với các request cần đo tại máy Force Gauge |  |  |  |  |  |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Đặt vấn đề: |  |  |  |  |  |  |  |  |  |  |  |  |
| Công đoạn bao gồm các nội dung khai báo trên hệ thống như sau |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Đo tổng cộng 8 nội dung |  |  |  |  | STT | Content | PCS |  |  |  |  |
|  | trên 6 pcs |  |  |  |  | 1 | C1 | 6 |  |  |  |  |
|  |  |  |  |  |  | 2 | D1 |  |  |  |  |  |
|  |  |  |  |  |  | 3 | C3 |  |  |  |  |  |
|  |  |  |  |  |  | 4 | R3 |  |  |  |  |  |
|  |  |  |  |  |  | 5 | D2 |  |  |  |  |  |
|  |  |  |  |  |  | 6 | R1 |  |  |  |  |  |
|  |  |  |  |  |  | 7 | R2 |  |  |  |  |  |
|  |  |  |  |  |  | 8 | U1 |  |  |  |  |  |
| Thao tác số 1 | Công nhân thực hiện đo các nội dung trong request trên pcs |  |  |  |  |  |  |  |  |  |  |  |
|  | Sau khi đo, máy đo trả về các file sau: |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Folder theo từng nội dung đo chứa ảnh của PCS |  |  |  |  |  |  |  |  |  |  |
|  |  | File kết quả đo các pcs |  |  |  |  |  |  |  |  |  |  |
|  |  |  | Hệ thống sẽ xử lý file này |  |  |  |  |  |  |  |  |  |
|  | Nội dung logfile |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  | Các kết quả đo được của các pcs |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | Các nội dung đo được chia thành các sheet khác nhau |  |  |  |  |
| Thao tác số 2 | Xử lý dữ liệu đo thành file báo cáo |  |  |  |  |  |  |  |  |  |  |  |
|  | Hiện tại chưa ghi nhận có file báo cáo |  |  |  |  |  |  |  |  |  |  |  |
| Logic check kết quả đo |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Trong file chứa n sheet |  |  |  |  |  |  |  |  |  |  |  |
|  | Mỗi sheet là kết quả đo n pcs của 1 nội dung |  |  |  |  |  |  |  |  |  |  |  |
|  | Ví dụ: | PCS 1 có giá trị 1120 |  |  |  |  |  |  |  |  |  |  |
|  |  | Tại nội dung đo C1 |  |  |  |  |  |  |  |  |  |  |
| Khi khai báo trên hệ thống |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Máy Stiffener Test có thể sử dụng logType là template |  |  |  |  |  |  |  |  |  |  |  |
|  | Theo từng loại Content IPQC |  |  |  |  |  |  |  |  |  |  |  |
|  | Đường dẫn thư mục: Vị trí của file CSV cần tổng hợp (nếu chia đo Side A và Side B) |  |  |  |  |  |  |  |  |  |  |  |
|  | Tên file: Tên chính xác của file chứa dữ liệu hệ thống cần lấy, nếu bỏ trống hệ thống sẽ lấy toàn bộ |  |  |  |  |  |  |  |  |  |  |  |
|  | Định dạng file: Mặc định XLSX |  |  |  |  |  |  |  |  |  |  |  |
|  | Sheet Name: Tên chính xác của sheet nằm trong file |  |  |  |  |  |  |  |  |  |  |  |
|  | Cột lấy giá trị: Hệ thống dựa vào tên cột để lấy giá trị đo của các pcs |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  | Dữ liệu được đọc từ trên xuống |
|  |  |  |  |  |  |  |  |  |  |  |  | tại cột A |
