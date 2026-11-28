# Sheet: Stiffener test

Nguồn: `SEEV-SSG_Lab_Test_System_LogicLog-20261111.xlsx` · sheet 12/15 · 27 dòng có dữ liệu · ảnh nhúng bị lược: 6

| Với các request cần đo tại máy Stiffener Test |  |  |  |  |  |  |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Đặt vấn đề: |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Công đoạn bao gồm các nội dung khai báo trên hệ thống như sau |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Đo tổng cộng 2 nội dung |  |  |  |  | STT | Content | PCS |  |  |  |  |  |
|  | trên 32 pcs |  |  |  |  | 1 | Maxamplitude | 32 |  |  |  |  |  |
|  |  |  |  |  |  | 2 | Natural Frequency |  |  |  |  |  |  |
| Thao tác số 1 | Công nhân thực hiện đo các nội dung trong request trên pcs |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Sau khi đo, máy đo trả về file bao gồm các nội dung đo của các pcs |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Nội dung logfile |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Các dòng từ dòng thứ 2 trở đi là các pcs được đo |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Cột I: Giá trị đo của nội dung Maxamplitude |  |  |  |  |  | Dữ liệu được trình bày theo hàng dọc |  |  |  |  |  |
|  |  | Cột J: Giá trị đo của nội dung Natural Frequency |  |  |  |  |  |  |  |  |  |  |  |
| Thao tác số 2 | Xử lý dữ liệu đo thành file báo cáo |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Hiện tại công nhân sau khi thực hiện đo xong sẽ copy các giá trị đo được vào file template |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Paste vào vị trí chứa các giá trị |  |  |  |  |  |  |  |  |  |  |  |
| Logic fill kết quả đo vào báo cáo |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Với mỗi dòng là 1 pcs và 2 cột I và J là 2 nội dung cần đo của pcs |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Công nhân copy trực tiếp các giá trị này vào file report, theo đúng thứ tự pcs |  |  |  |  |  |  |  |  |  |  |  |
| Khi khai báo trên hệ thống |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Máy Stiffener Test có thể sử dụng logType là template |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Theo từng loại Content IPQC |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Định dạng file: Mặc định CSV |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Vị trí: Nhập ô lấy dữ liệu đầu tiên, sau đó hệ thống sẽ lấy giá trị từ ô đó đến hết chiều đọc |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | I2 = Pcs số 1 nội dung Maxamplitude |  |  |  |  |  |  |  |  |  |  |  |
|  | Hướng: Hướng quét dữ liệu của hệ thống |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Hướng dọc: đọc từ trên xuống dưới |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | Đọc từ trên xuống dưới |
