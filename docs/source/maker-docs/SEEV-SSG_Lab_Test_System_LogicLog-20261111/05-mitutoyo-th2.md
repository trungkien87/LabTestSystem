# Sheet: Mitutoyo_TH2

Nguồn: `SEEV-SSG_Lab_Test_System_LogicLog-20261111.xlsx` · sheet 5/15 · 63 dòng có dữ liệu · ảnh nhúng bị lược: 11

| Với các request cần đo tại máy Mitutoyo (2) |  |  |  |  |  |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tại máy Mitutoyo có 2 trường hợp đọc file: |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Trường hợp 1: Các PCS chung 1 file |  |  |  |  |  |  |  |  |  |  |  |
|  | Trường hợp 2: Các PCS nằm tại nhiều file |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Số lượng các file được người dùng setup trước khi thực hiện đo |  |  |  |  |  |  |  |  |  |  |
| Đặt vấn đề: |  |  |  |  |  |  |  |  | STT | Nội dung | PCS | Block |
| Công đoạn bao gồm các nội dung khai báo trên hệ thống như sau |  |  |  |  |  |  |  |  | 1 | TH-Pattern-DX | 36 | 6 |
|  | tùy thuộc vào loại hàng, người dùng sẽ đo số pcs tương ứng |  |  |  |  |  |  |  | 2 | TH-Pattern-DY |  |  |
|  |  | Loại hàng NPI |  |  |  |  |  |  | 3 | Bán Kính TH |  |  |
|  |  | Loại hàng Mass |  |  |  |  |  |  | 4 | SR-Pattern-DX |  |  |
|  | Khi đó: |  |  |  |  |  |  |  | 5 | SR-Pattern-DY |  |  |
|  | Trường hợp 2: Tổng số lượng giá trị đo trong các file = số lượng khai báo theo loại hàng |  |  |  |  |  |  |  | 6 | Bán Kính SR\Pattern |  |  |
|  |  | Như tại đây, công đoạn cần đo tại 6 block |  |  |  |  |  |  | 7 | Độ Lệch TH-SR-X |  |  |
|  |  | Máy đo sẽ sinh ra 6 file tương ứng |  |  |  |  |  |  | 8 | Độ Lệch TH-SR-Y |  |  |
|  |  | Mỗi file gồm 6 pcs |  |  |  |  |  |  | 9 | MẠCH-DX |  |  |
|  |  |  |  |  |  |  |  |  | 10 | MẠCH-DY |  |  |
|  |  |  |  |  |  |  |  |  | 11 | Bán Kính Mạch |  |  |
|  |  |  |  |  |  |  |  |  | 12 | SR-MACH-DX |  |  |
|  |  |  |  |  |  |  |  |  | 13 | SR-MACH-DY |  |  |
|  |  |  |  |  |  |  |  |  | 14 | Bán Kính SR\Mạch |  |  |
|  |  |  |  |  |  |  |  |  | 15 | Độ Lệch SR\MẠCH-X |  |  |
|  |  |  |  |  |  |  |  |  | 16 | Độ Lệch SR\MẠCH-Y |  |  |
| Trước khi bắt đầu thực hiện đo, cần thực hiện setup số lượng file máy trả về |  |  |  |  |  |  |  |  |  |  |  |  |
| Trường hợp 2: Các nội dung chung file nhưng pcs chia thành nhiều file đo; setup file chứa psc = n (n là số nguyên dương) |  |  |  |  |  |  |  |  |  |  |  |  |
| Thao tác số 1 | Công nhân thực hiện đo các nội dung trong request trên pcs |  |  |  |  |  |  |  |  |  |  |  |
|  | Sau khi đo, máy đo trả về các file gom nhóm các pcs đã đo |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Nếu nội dung thực hiện đo 2 mặt, sinh ra 2 folder MA - MB tương ứng với mặt A và mặt B của sản phẩm |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  | Các file trong các folder có bố cục tương tự nhau, chỉ khác dữ liệu đo được |  |  |
|  |  | Trong folder bao gồm các file csv |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  | Tại đây, item 4M0024 công đoạn SR SHIFT |  |
|  |  |  |  |  |  |  |  |  |  |  |  | Cần đo 6 Block -> 6 file tương ứng |
|  |  |  |  |  |  |  |  |  |  |  |  | trong mỗi file chứa 6 pcs và các nội dung đo tương ứng |
|  |  |  |  |  |  |  |  |  |  |  |  | Nội dung trong 1 file đo nếu tìm theo nội dung Mạch DX |
|  | Nội dung trong 1 file bao gồm (áp dụng cho tất cả các file) |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Các nội dung đo |  |  |  |  |  |  |  |  |  |  |
|  |  | Mỗi nội dung thực hiện đo cho 6 pcs |  |  |  |  |  |  |  |  |  |  |
|  |  | → Dựa vào các setup khác nhau: sẽ sinh ra các file * số pcs trong file = tổng số pcs của công đoạn cần đo |  |  |  |  |  |  |  |  |  |  |
|  |  |  | file cuối cùng có thể sẽ thừa hoặc thiếu một số pcs nếu pcs cần đo không chia hết (32pcs/6block = 5 file 6 pcs và 1 file 2 pcs) |  |  |  |  |  |  |  |  |  |
|  | Nội dung trong file csv MA |  |  | Các file còn lại tương tự |  |  |  |  |  |  |  |  |
|  | Trong file khi thực hiện đo, cần để ý 1 số thông tin sau |  |  |  |  |  |  |  |  |  |  |  |
|  | FeatureLabel bao gồm nội dung đo |  |  |  |  |  |  |  |  |  |  |  |
|  | OutputItem trục đo |  |  |  |  |  |  |  |  |  |  |  |
|  | Để lấy được ra kết quả đo, cần dựa vào FeatureLabel + OutputItem |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Như hiển thị trong file bên cạnh |  |  |  |  |  |  |  |  |  |  |
|  | Khi dữ liệu kết hợp đúng, MACH + DX |  |  |  |  |  |  |  |  |  |  |  |
|  |  | → Lấy giá trị đo tại cột Actual thỏa điều kiện kết hợp |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  | Kết hợp dữ liệu tại 2 cột này -> Lấy được kết quả đo của các PCS |  |  |  |  |  |
| Thao tác số 2 | Xử lý logfile raw để thành file báo cáo |  |  |  |  |  |  |  |  |  |  |  |
|  | Hiện tại công nhân sau khi thực hiện đo xong sẽ sử dụng VBA để tổng hợp kết quả đo thành báo cáo |  |  |  |  |  |  |  |  |  |  |  |
|  | Logic fill kết quả đo vào báo cáo |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Để lấy được ra kết quả đo, cần dựa vào FeatureLabel + OutputItem |  |  |  |  |  |  |  |  |  |  |
|  |  | Kết quả đo của 32pcs đã khai báo được tổng hợp tại các file CSV, giá trị lấy tại cột Actual |  |  |  |  |  |  |  |  |  |  |
|  |  |  | Lấy giá trị đo 6 pcs của block 1 tại file 1.csv |  |  |  |  |  |  |  |  |  |
|  |  |  | Lấy giá trị đo 6 pcs của block 2 tại file 2.csv |  |  |  |  |  |  |  |  |  |
| Khi khai báo trên hệ thống |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Theo từng loại Content IPQC |  |  |  |  |  |  |  |  |  |  |  |
|  | Đường dẫn thư mục: Vị trí của file CSV cần tổng hợp (nếu chia đo Side A và Side B) |  |  |  |  |  |  |  |  |  |  |  |
|  | Số file = Số lượng file lấy dữ liệu; trường hợp này tất cả các PCS đều chung file = 1 |  |  |  |  |  |  |  |  |  |  |  |
|  | Tên file = [x]: Tên file thuộc kí tự số, tương ứng với các file chứa các kết quả đo pcs |  |  |  |  |  |  |  |  |  |  |  |
|  | Định dạng file: Mặc định CSV |  |  |  |  |  |  |  |  |  |  |  |
|  | LogContent1: Cần điền chuỗi của nội dung đo tại cột FeatureLabel |  |  |  |  |  |  |  |  |  |  |  |
|  | LogContent2: Cần điền chuỗi kết hợp với FeatureLabel tại cột OutputItem |  |  |  |  |  |  |  |  |  |  |  |
|  | Cột lấy dữ liệu: Định vị vị trí cột Actual trong file CSV |  |  |  |  |  |  |  |  |  |  |  |
