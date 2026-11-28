# Sheet: Roughness

Nguồn: `SEEV-SSG_Lab_Test_System_LogicLog-20261111.xlsx` · sheet 11/15 · 50 dòng có dữ liệu · ảnh nhúng bị lược: 7

| Với các request cần đo tại máy Roughness Metter |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Đặt vấn đề: |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Công đoạn bao gồm các nội dung khai báo trên hệ thống như sau |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Đo tổng cộng 6 nội dung |  |  |  |  | STT | Content | PCS |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | trên 6 pcs |  |  |  |  | 1 | A1-Sa | 6 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  | 2 | A1-Sq |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  | 3 | A2-Sdr |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  | 4 | B1 -Sa |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  | 5 | B1-Sq |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  | 6 | B2-Sdr |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Thao tác số 1 | Công nhân thực hiện đo các nội dung trong request trên pcs |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Sau khi đo, máy đo trả về file bao gồm các nội dung đo của các pcs |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Nội dung logfile |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Với các cột từ cột B = các nội dung đo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Với các dòng tại cột A từ dòng thứ 2 = các pcs |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Thao tác số 2 | Xử lý dữ liệu đo thành file báo cáo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| B1 | Hiện tại công nhân sau khi thực hiện đo xong sẽ copy các giá trị đo được vào file template |  |  |  |  |  |  |  |  |  |  | B2 | Sau khi copy, công nhân sử dụng VBA để fill các giá trị đo vào các ô báo cáo tương ứng |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Paste vào vị trí chứa các giá trị |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Logic fill kết quả đo vào báo cáo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Như trong ảnh được bôi màu, mỗi cột là 1 nội dung đo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Để lấy chính xác các giá trị đo của từng PCS, cần kết hợp thêm thông tin điểm đo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Vì vậy theo dõi trong thông tin kết quả đo Roughness, cần lấy giá trị của Điểm đo - Nội dung đo nào |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Tại đây, có kết quả đo của 6 pcs, mỗi pcs có 4 điểm đo khác nhau |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Như trong ảnh: |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Nội dung đo A1-Sa |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | Được lấy từ nội dung Sa, điểm đo A1 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Pt No = 1 | Lấy tại Pcs số 1 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | → Giá trị lấy được = 0.111 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Khi khai báo trên hệ thống |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Có thể áp dụng cách khai báo theo trường hợp của máy Tking theo hướng dọc (trường hợp 2) nhưng sẽ có 1 số thay đổi để áp dụng được cho Roughness Metter |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Theo từng loại Content IPQC |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Đường dẫn thư mục: Vị trí của file CSV cần tổng hợp (nếu chia đo Side A và Side B) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Tên file: Tên chính xác của file chứa dữ liệu hệ thống cần lấy |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Định dạng file: Mặc định CSV |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Ô bắt đầu: Vị trí bắt đầu quét dữ liệu trong file CSV, nhập cột-dòng, ví dụ: B2 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | B2 = Pcs số 1 đo điểm A1 nội dung Sa |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Hướng: Hướng quét dữ liệu của hệ thống |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Hướng dọc: đọc từ trên xuống dưới |  |  |  | Log Roughness áp dụng hướng đọc này |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Bước nhảy (Step): Khi đọc tại 1 cột nội dung, các pcs được xếp từ trên xuống dưới |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | và vị trí cách nhau 4 điểm đo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | nên để nhận biết giá trị bắt đầu của pcs tiếp theo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | người dùng có thể nhập bước nhảy từ dòng trên xuống dòng dưới = 4 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | Có thể dựa vào số điểm đo/pcs để điền step |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | PCS 1 | Điểm đo A1 |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Điểm đo A2 |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Điểm đo B1 |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Điểm đo B2 |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | PCS 2 |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Đọc hướng từ trên xuống dưới |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Vì vị trí lấy PCS tiếp theo cách nhau 4 đơn vị nên điền Step = 4 |  |
