# Sheet: TKing_TH3

Nguồn: `SEEV-SSG_Lab_Test_System_LogicLog-20261111.xlsx` · sheet 8/15 · 44 dòng có dữ liệu · ảnh nhúng bị lược: 8

| Với các request cần đo tại máy T-King (3) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tại máy T-King có 4 dạng file cần đọc |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Trường hợp 1: File có toàn bộ nội dung đo của nhiều pcs dữ liệu trình bày theo hướng ngang |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Trường hợp 2: File có toàn bộ nội dung đo của nhiều pcs dữ liệu trình bày theo hướng dọc |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Trường hợp 3: File có một nội dung đo của nhiều pcs |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Trường hợp 4: File gồm nhiều nội dung đo và nhiều pcs nhưng cần chuyển đổi |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Đặt vấn đề: |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Công đoạn bao gồm các nội dung khai báo trên hệ thống như sau |  |  |  |  |  |  |  |  |  |  |  | STT | Content | NPI Pcs | Mass Pcs |  |
|  | tùy thuộc vào loại hàng, người dùng sẽ đo số pcs tương ứng |  |  |  |  |  |  |  |  |  |  | 1 | X1 | 32 | 6 |  |
|  |  | Loại hàng NPI |  |  |  |  |  |  |  |  |  | 2 | Y1 | 32 | 6 |  |
|  |  | Loại hàng Mass |  |  |  |  |  |  |  |  |  | 3 | X2 | 32 | 6 |  |
|  | Khi đó: |  |  |  |  |  |  |  |  |  |  | 4 | Y2 | 32 | 6 |  |
|  | Trường hợp 1: File có toàn bộ nội dung đo của nhiều pcs dữ liệu trình bày theo hướng ngang |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Item của công đoạn cần đo giá trị của 6 pcs |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Trường hợp 3: File có một nội dung đo của nhiều pcs |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Thao tác số 1 | Công nhân thực hiện đo các nội dung trong request trên pcs |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Sau khi đo, máy đo trả về file gồm các nội dung đo của các pcs |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Nếu nội dung thực hiện đo 2 mặt, sinh ra 2 folder MA - MB tương ứng với mặt A và mặt B của sản phẩm |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Trong folder chứa file kết quả đo, định dạng xlsx, mỗi content tương ứng 1 file kết quả |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Nội dung file đo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Các pcs được bố trí trên cùng 1 dòng, thứ tự các pcs được xếp từ trái sang phải |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | Các file của nội dung đo khác bố trí tương tự |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Thao tác số 2 | Xử lý dữ liệu đo thành file báo cáo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Hiện tại, công nhân đang copy thủ công giá trị đo từ file đo vào file báo cáo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | File báo cáo hiện tại |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Logic fill kết quả đo vào báo cáo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Mỗi một file là một nội dung đo, trong file sẽ bao gồm số lượng giá trị = số lượng pcs cần đo nội dung này |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Paste kết quả vào report của từng file vào đúng cột nội dung |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Lấy giá trị từ trái sang phải |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Điền giá trị vào báo cáo từ trên xuống dưới |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Nội dung file đo |  |  |  |  |  |  |  |  |  |  |  |  | File báo cáo kết quả đo |  |  |
| Khi khai báo trên hệ thống |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Theo từng loại Content IPQC |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Đường dẫn thư mục: Vị trí của file CSV cần tổng hợp (nếu chia đo Side A và Side B) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Tên file: Tên chính xác của file theo content, nếu nhập nhầm tên file hệ thống lấy sai kết quả đo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Định dạng file: Mặc định XLSX |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Ô bắt đầu: Vị trí bắt đầu quét dữ liệu trong file xlsx của nội dung, nhập cột-dòng, ví dụ: C14 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Hướng: Hướng quét dữ liệu của hệ thống |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Hướng ngang: đọc từ trái sang phải |  |  |  | Trường hợp 3 áp dụng hướng đọc này |  |  |  |  |  |  |  |  |  |  |
|  |  | Hướng dọc: đọc từ trên xuống dưới |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Hướng dọc - ngang: |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Bước nhảy (Step): Vì các giá trị đo của các pcs được bố trí hàng ngang và liên tiếp nhau |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | người dùng có thể nhập bước nhảy từ trái sang phải (từ Ô lấy dữ liệu) = 1 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | File nội dung đo X1 |
