# Sheet: TKing_TH1

Nguồn: `SEEV-SSG_Lab_Test_System_LogicLog-20261111.xlsx` · sheet 6/15 · 47 dòng có dữ liệu · ảnh nhúng bị lược: 8

| Với các request cần đo tại máy T-King (1) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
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
| Trường hợp 1: File có toàn bộ nội dung đo của nhiều pcs dữ liệu trình bày theo hướng ngang |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Thao tác số 1 | Công nhân thực hiện đo các nội dung trong request trên pcs |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Sau khi đo, máy đo trả về file gồm các nội dung đo của các pcs |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Nếu nội dung thực hiện đo 2 mặt, sinh ra 2 folder MA - MB tương ứng với mặt A và mặt B của sản phẩm |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Trong folder chứa file kết quả đo, định dạng xlsx |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Nội dung file đo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Các giá trị đo của các PCS được bố trí thành hàng ngang |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | Số lượng giá trị đo = Số lượng Pcs * Số lượng content |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | 4 cột nội dung liên tiếp tương ứng với 4 nội dung đo của 1 PCS |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | Như hình ảnh minh họa sẽ hiển thị giá trị liên tiếp của 6 pcs |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Thao tác số 2 | Xử lý dữ liệu đo thành file báo cáo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Hiện tại, công nhân đang copy thủ công giá trị đo từ file đo vào file báo cáo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | File báo cáo hiện tại |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Logic fill kết quả đo vào báo cáo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | 1pcs có 4 nội dung đo, công nhân sẽ copy gom nhóm 4 nội dung bắt đầu từ trái sang phải |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Paste kết quả vào report theo thứ tự từ trên xuống dưới |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Hiện tại chỉ quan tâm số lượng giá trị phải đủ = Số lượng nội dung đo * Số lượng pcs cần đo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Nội dung file đo |  |  |  |  |  |  |  |  |  |  |  |  | File báo cáo kết quả đo |  |  |
| Khi khai báo trên hệ thống |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Theo từng loại Content IPQC |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Đường dẫn thư mục: Vị trí của file CSV cần tổng hợp (nếu chia đo Side A và Side B) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Tên file: Tên chính xác của file chứa dữ liệu hệ thống cần lấy |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Định dạng file: Mặc định XLSX |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Ô bắt đầu: Vị trí bắt đầu quét dữ liệu trong file xlsx, nhập cột-dòng, ví dụ: C14 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Hướng: Hướng quét dữ liệu của hệ thống |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Hướng ngang: đọc từ trái sang phải |  |  |  | Trường hợp 1 áp dụng hướng đọc này |  |  |  |  |  |  |  |  |  |  |
|  |  | Hướng dọc: đọc từ trên xuống dưới |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Hướng dọc - ngang: |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Bước nhảy (Step): Vì có 4 nội dung đo được bố trí liên tiếp, |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | nên để nhận biết giá trị bắt đầu của pcs tiếp theo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | người dùng dựa vào số lượng nội dung để nhập bước nhảy tương ứng |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  | Vị trí nội dung X1 của pcs đầu tiên |  |  |  | Hết 4 nội dung đo của pcs 1 -> nội dung đo pcs 2 |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Lấy vị trí của PCS đầu tiên làm mốc 0, sau đó hệ thống sẽ nhảy các bước tương ứng để lấy giá trị đọc vào |
