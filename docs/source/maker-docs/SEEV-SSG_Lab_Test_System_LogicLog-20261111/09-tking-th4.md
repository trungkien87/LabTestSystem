# Sheet: TKing_TH4

Nguồn: `SEEV-SSG_Lab_Test_System_LogicLog-20261111.xlsx` · sheet 9/15 · 57 dòng có dữ liệu · ảnh nhúng bị lược: 8

| Với các request cần đo tại máy T-King (4) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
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
| Trường hợp 4: File gồm nhiều nội dung đo và nhiều pcs nhưng cần chuyển đổi, kết hợp đọc 2 chiều |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Thao tác số 1 | Công nhân thực hiện đo các nội dung trong request trên pcs |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Sau khi đo, máy đo trả về file gồm các nội dung đo của các pcs |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Nếu nội dung thực hiện đo 2 mặt, sinh ra 2 folder MA - MB tương ứng với mặt A và mặt B của sản phẩm |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Trong folder chứa file kết quả đo, định dạng xlsx, mỗi content tương ứng 1 file kết quả |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Nội dung file đo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | File được trình bày do đây là nội dung đo 6 PCS trên 2 sheet khác nhau |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  | 1 pcs sẽ lấy giá trị như sau |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  | Số nội dung đo = Số cột bắt đầu từ trái sang phải |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  | các giá trị đo của pcs sẽ nằm trên cùng 1 dòng |  |  |  |  |  |  |  |  |  |  |  |
| Thao tác số 2 | Xử lý dữ liệu đo thành file báo cáo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Hiện tại, công nhân đang copy thủ công giá trị đo từ file đo vào file báo cáo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | File báo cáo hiện tại |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Logic fill kết quả đo vào báo cáo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | File bao gồm các nội dung đo và kết quả đo từ các pcs |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Không cần quan tâm thứ tự PCS, chỉ cần đủ các giá trị = Số lượng pcs * số lượng nội dung đo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Bước 1: Công nhân chuyển đổi các giá trị đo các nội dung theo nhóm như ảnh theo thứ tự cần cop vào file báo cáo |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Bước 2: công nhân copy kết quả đo của từng PCS vào báo cáo |
| Khi khai báo trên hệ thống (hệ thống sẽ thực hiện đọc dần từ trái sang phải, từ trên xuống dưới) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Theo từng loại Content IPQC |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Đường dẫn thư mục: Vị trí của file CSV cần tổng hợp (nếu chia đo Side A và Side B) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Tên file: Tên chính xác của file chứa dữ liệu hệ thống cần lấy |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Định dạng file: Mặc định XLSX |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Ô bắt đầu: Vị trí bắt đầu quét dữ liệu trong file đo của nội dung, nhập cột-dòng, ví dụ: C14 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Hướng: Hướng quét dữ liệu của hệ thống |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Hướng ngang: đọc từ trái sang phải |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Hướng dọc: đọc từ trên xuống dưới |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Hướng dọc - ngang: |  |  |  | Trường hợp 4 áp dụng hướng đọc này |  |  |  |  |  |  |  |  |  |  |
|  |  |  | Lấy giá trị theo hướng dọc, tìm giá trị theo hướng ngang |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | Khi chọn hướng đọc này, hệ thống sẽ thực hiện đọc giá trị từ trên xuống dưới trước |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | Khi không thấy giá trị nào nữa |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  | Quay lại ô tìm giá trị bắt đầu nhảy theo hàng ngang sang cột có bước nhảy tương ứng |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  | Tiếp tục đọc theo hướng từ trên xuống |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  | Cho đến khi đủ số lượng giá trị đọc thì dừng |  |  |  |  |  |  |  |  |  |  |  |
|  | Bước nhảy ngang (chỉ để tìm vị trí đọc dữ liệu tiếp theo) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  | người dùng có thể nhập bước nhảy từ trái sang phải (từ Ô lấy dữ liệu) = 4 (vì có 4 nội dung đo) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  | Bước nhảy dọc (Lấy giá trị của các ô) |  |  |  |  |  |  |  |  |  |  |  | Ví dụ nội dung X1 | Vị trí bắt đầu đọc dữ liệu là ô C14 |  |  |
|  |  | Cần lấy các giá trị từ trên xuống |  |  |  |  |  |  |  |  |  |  |  | Số lượng các pcs đọc theo thứ tự từ trên xuống dưới |  |  |
|  |  | vì chỉ cách 1 dòng nên nhập Bước nhảy dọc = 1 |  |  |  |  |  |  |  |  |  |  |  |  | Khi đến ô C16 không có dữ liệu |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Hệ thống sẽ quay lại ô C14 |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Nhảy sang cột thứ 4 để tiếp tục đọc dữ liệu |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Tại cột được xác định vị trí |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | hệ thống tiếp tục lấy dữ liệu từ trên xuống |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Cho đến khi lấy đủ các giá trị |
