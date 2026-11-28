# Sheet: Mitutoyo_TH1

Nguồn: `SEEV-SSG_Lab_Test_System_LogicLog-20261111.xlsx` · sheet 4/15 · 54 dòng có dữ liệu · ảnh nhúng bị lược: 8

| Với các request cần đo tại máy Mitutoyo (1) |  |  |  |  |  |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tại máy Mitutoyo có 2 trường hợp đọc file: |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Trường hợp 1: Các PCS chung 1 file |  |  |  |  |  |  |  |  |  |  |  |
|  | Trường hợp 2: Các PCS nằm tại nhiều file |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Số lượng các file được người dùng setup trước khi thực hiện đo |  |  |  |  |  |  |  |  |  |  |
| Đặt vấn đề: |  |  |  |  |  |  |  |  | STT | Nội dung | NPI PCS | Mass PCS |
| Công đoạn bao gồm các nội dung khai báo trên hệ thống như sau |  |  |  |  |  |  |  |  | 1 | FAI 11 | 32 | 32 |
|  | tùy thuộc vào loại hàng, người dùng sẽ đo số pcs tương ứng |  |  |  |  |  |  |  | 2 | FAI 14 | 32 | 32 |
|  |  | Loại hàng NPI |  |  |  |  |  |  | 3 | A-1 | 32 | 32 |
|  |  | Loại hàng Mass |  |  |  |  |  |  | 4 | A-2 | 32 | 32 |
|  | Khi đó: |  |  |  |  |  |  |  | 5 | A-3 | 32 | 32 |
|  | Trường hợp 1: Số lượng giá trị đo trong file = số lượng khai báo theo loại hàng |  |  |  |  |  |  |  | 6 | C-1 | 32 | 5 |
|  |  |  |  |  |  |  |  |  | 7 | C-2 | 32 | 5 |
| Trước khi bắt đầu thực hiện đo, cần thực hiện setup số lượng file máy trả về |  |  |  |  |  |  |  |  |  |  |  |  |
| Trường hợp 1: Các PCS chung 1 file nhưng nội dung đo chia thành nhiều file; setup file chứa psc = 1 |  |  |  |  |  |  |  |  |  |  |  |  |
| Thao tác số 1 | Công nhân thực hiện đo các nội dung trong request trên pcs |  |  |  |  |  |  |  |  |  |  |  |
|  | Sau khi đo, máy đo trả về các file bao gồm các nội dung được gom nhóm |  |  |  |  |  |  |  |  |  |  |  |
|  | Bố trí nội dung đo vào các file |  |  |  |  |  |  |  |  |  |  |  |
|  | STT | Lưu file | Nội dung | NPI | Mass |  |  |  |  |  |  |  |
|  | 1 | MB | FAI 11 | 32 | 32 |  |  |  |  |  |  |  |
|  | 2 |  | FAI 14 | 32 | 32 |  |  |  |  |  |  |  |
|  | 3 | MA | A-1 | 32 | 32 |  |  |  |  |  |  |  |
|  | 4 |  | A-2 | 32 | 32 |  |  |  |  |  |  |  |
|  | 5 |  | A-3 | 32 | 32 |  |  |  |  |  |  |  |
|  | 6 | C | C-1 | 32 | 5 |  |  |  |  |  |  |  |
|  | 7 |  | C-2 | 32 | 5 |  |  |  |  |  |  |  |
|  | Nội dung trong file csv MA |  |  | File MB và C tương tự |  |  |  |  |  |  |  |  |
|  | Trong file khi thực hiện đo, cần để ý 1 số thông tin sau |  |  |  |  |  |  |  |  |  |  |  |
|  | FeatureLabel bao gồm nội dung đo và vị trí thực hiện đo |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Ví dụ: A1[1,1] |  |  |  |  |  |  |  |  |  |  |
|  |  |  | A1 là nội dung thực hiện đo |  |  |  |  |  |  |  |  |  |
|  |  |  | [1,1] và vị trí của nội dung này |  |  |  |  |  |  |  |  |  |
|  | OutputItem trục đo |  |  |  |  |  |  |  |  |  |  |  |
|  | Để lấy được ra kết quả đo, cần dựa vào FeatureLabel + OutputItem |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Như hiển thị trong file bên cạnh |  |  |  |  |  |  |  |  |  |  |
|  | Khi dữ liệu kết hợp đúng, A1 + DY |  |  |  |  |  |  |  |  |  |  |  |
|  |  | → Lấy giá trị đo tại cột Actual thỏa điều kiện kết hợp |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  | Kết hợp dữ liệu tại 2 cột này -> Lấy được kết quả đo của các PCS |  |  |  |  |  |
| Thao tác số 2 | Xử lý logfile raw để thành file báo cáo |  |  |  |  |  |  |  |  |  |  |  |
|  | Hiện tại công nhân sau khi thực hiện đo xong sẽ sử dụng VBA để tổng hợp kết quả đo thành báo cáo |  |  |  |  |  |  |  |  |  |  |  |
|  | Logic fill kết quả đo vào báo cáo |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Để lấy được ra kết quả đo, cần dựa vào FeatureLabel + OutputItem |  |  |  |  |  |  |  |  |  |  |
|  |  | Kết quả đo của 32pcs đã khai báo được lấy tại cột Actual |  |  |  |  |  |  |  |  |  |  |
|  |  |  | Lấy giá trị đo 32 pcs nội dung A2 từ file MA |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | Lấy giá trị đo 32 pcs nội dung FAI11 từ file MB |  |  |  |  |
| Khi khai báo trên hệ thống |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Theo từng loại Content IPQC |  |  |  |  |  |  |  |  |  |  |  |
|  | Đường dẫn thư mục: Vị trí của file CSV cần tổng hợp (nếu cần) |  |  |  |  |  |  |  |  |  |  |  |
|  | Số file = Số lượng file lấy dữ liệu; trường hợp này tất cả các PCS đều chung file = 1 |  |  |  |  |  |  |  |  |  |  |  |
|  | Tên file: Tên file chứa các nội dung đo cần lấy toàn bộ giá trị đo |  |  |  |  |  |  |  |  |  |  |  |
|  | Định dạng file: Mặc định CSV |  |  |  |  |  |  |  |  |  |  |  |
|  | LogContent1: Cần điền chuỗi của nội dung đo tại cột FeatureLabel |  |  |  |  |  |  |  |  |  |  |  |
|  | LogContent2: Cần điền chuỗi kết hợp với FeatureLabel tại cột OutputItem |  |  |  |  |  |  |  |  |  |  |  |
|  | Cột lấy dữ liệu: Định vị vị trí cột Actual trong file CSV |  |  |  |  |  |  |  |  |  |  |  |
