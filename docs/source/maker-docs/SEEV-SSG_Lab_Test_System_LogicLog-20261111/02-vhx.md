# Sheet: VHX

Nguồn: `SEEV-SSG_Lab_Test_System_LogicLog-20261111.xlsx` · sheet 2/15 · 53 dòng có dữ liệu · ảnh nhúng bị lược: 7

| Với các request cần đo tại máy VHX |  |  |  |  |  |  | STT | Loại lỗ cần đo | Nội dung cần đo |
|---|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  | 1 | BVH | Taper=Bottom/ Top |
| Đặt vấn đề: |  |  |  |  |  |  | 2 |  | Đường kính lỗ (Top)/ Via size Top |
| Công đoạn bao gồm các nội dung khai báo trên hệ thống như sau |  |  |  |  |  |  | 3 |  | Đường kính lỗ (Bottom)/ Via size Bottom |
| Trong đó: |  |  |  |  |  |  | 4 |  | Tổng độ dày đồng bề mặt/ Total Cu thicknes |
|  | Các nội dung từ 2->3 là nội dung đo Đường kính |  |  |  |  |  | 5 |  | Độ dày đồng thành lỗ từ lớp đồng bên trái/ Plated Cu thickness from top Base Cu left |
|  | Các nội dung còn lại của lỗ BVH đo độ dày |  |  |  |  |  | 6 |  | Độ dày đồng thành lỗ từ lớp đồng bên phải/ Plated Cu thickness from top Base Cu right |
|  |  |  |  |  |  |  | 7 |  | Độ dày đồng thành lỗ từ lớp PI/ Plated Cu thickness from PI |
|  | Các nội dung lỗ PTH được do tương tự |  |  |  |  |  | 8 |  | Độ dày đồng thành lỗ từ lớp chất dính/ Plated Cu thickness from adhesive |
|  |  |  |  |  |  |  | 9 |  | Độ dày đồng đáy lỗ (Minimum point)/ Plated Cu thickness from bottom Base Cu |
|  |  |  |  |  |  |  | 10 |  | Độ dày đồng đáy lỗ (Center hole position)/ Plated Cu thickness from bottom Base Cu |
|  |  |  |  |  |  |  | 11 |  | Độ dày đồng nguyên liệu/ Base Cu |
|  |  |  |  |  |  |  | 12 |  | Etching back PI, bonding sheet/ Ahesive etch back |
|  |  |  |  |  |  |  | 13 |  | Độ dày đồng được mạ/ Minimum plated Cu thickness from top base Cu |
|  |  |  |  |  |  |  | 14 |  | Etching downbase cu thickness/ Etching downbase cu thickness |
|  |  |  |  |  |  |  | 15 |  | Độ lồi của lỗ mạ/ The protrusion of plated hole |
|  |  |  |  |  |  |  | 16 |  | Độ lõm của lỗ mạ/ The dimple of plated hole |
|  |  |  |  |  |  |  | 17 | PTH | Đường kính lỗ (Top)/ Via size Top |
|  |  |  |  |  |  |  | 18 |  | Đường kính lỗ (Bottom)/ Via size Bottom |
|  |  |  |  |  |  |  | 19 |  | Độ dày đồng thành lỗ từ lớp đồng bên trên (trái)/ Plated Cu thickness from top Base Cu top |
|  |  |  |  |  |  |  | 20 |  | Độ dày đồng thành lỗ từ lớp đồng bên trên (trái)/ Plated Cu thickness from top Base Cu bottom |
|  |  |  |  |  |  |  | 21 |  | Độ dày đồng thành lỗ từ lớp đồng bên trên (phải)/ Plated Cu thickness from top Base Cu top |
|  |  |  |  |  |  |  | 22 |  | Độ dày đồng thành lỗ từ lớp đồng bên dưới (phải)/ Plated Cu thickness from top Base Cu bottom |
|  |  |  |  |  |  |  | 23 |  | Độ dày đồng thành lỗ từ lớp PI/ Plated Cu thickness from PI |
|  |  |  |  |  |  |  | 24 |  | Tổng độ dày đồng bề mặt/ Total Cu thickness |
|  |  |  |  |  |  |  | 25 |  | Etching back PI,bonding sheet/ Ahesive etch back |
|  |  |  |  |  |  |  | 26 |  | Độ dày đồng được mạ/ Minimum plated Cu thickness from top base Cu |
|  |  |  |  |  |  |  | 27 |  | Độ dày đồng nguyên liệu dưới/ Base Cu bottom (1) |
|  |  |  |  |  |  |  | 28 |  | Độ dày đồng nguyên liệu dưới/ Base Cu bottom (2) |
| Thao tác số 1 | Khi thực hiện đo, công nhân tạo các folder tương ứng với lỗ đo |  |  |  |  |  |  |  |  |
|  | Với lỗ BVH NBS (BVH NonBondingSheet), bên trong thư mục chứa 2 thư mục con tương ứng với 2 nội dung chính cần đo là Đường kính và Độ dày |  |  |  |  |  |  |  |  |
|  | Trong các folder chứa ảnh, thông tin đo; mỗi một file = một PCS, được đặt tên file bằng số |  |  |  |  |  |  |  |  |
|  |  | Tùy theo từng loại hàng, trong folder bắt buộc chứa số lượng ảnh, số lượng ảnh đo, số lượng file kết quả gốc = số lượng pcs |  |  |  |  |  |  |  |
|  |  | Ví dụ: Loại hàng chỉ yêu cầu đo 6 pcs |  |  |  |  |  |  |  |
|  |  | 1 PCS bao gồm: |  |  |  |  |  |  |  |
|  |  |  | 1. File ảnh gốc |  |  |  |  |  |  |
|  |  |  | 2. File ảnh đo, đặt tên số thứ tự + kí tự S |  |  |  |  |  |  |
|  |  |  | 3. File csv giá trị đo được -> Hệ thống cần xử lý file này |  |  |  |  |  |  |
|  | Với lỗ BVH BS và PTH, bên trong thư mục chứa 2 thư mục con cũng chứa các nội dung chính tương tự BVH NBS |  |  |  |  |  |  |  |  |
| Thao tác số 2 | Xử lý logfile raw để thành file báo cáo |  |  |  |  |  |  |  |  |
|  | Hiện tại công nhân sau khi thực hiện đo xong sẽ sử dụng VBA để tổng hợp kết quả đo thành báo cáo |  |  |  |  |  |  |  |  |
| Logic fill kết quả đo vào báo cáo |  |  |  |  |  |  |  |  |  |
|  | Nội dung đo lỗ BVH NonBonding, đo thông tin đường kính |  |  |  |  |  |  |  |  |
|  |  | Đường kính lỗ (Top)/ Via size Top |  |  |  | được lấy từ vị trí C6 trong file (do bên phòng đo quy định) |  |  |  |
|  |  | Đường kính lỗ (Bottom)/ Via size Bottom |  |  |  | được lấy từ vị trí C7 trong file (do bên phòng đo quy định) |  |  |  |
|  | Nội dung file CSV |  |  |  |  |  |  |  | Fill kết quả đo vào báo cáo |
| Khi khai báo trên hệ thống: |  |  |  |  |  |  |  |  |  |
|  | Theo từng loại Content IPQC |  |  |  |  |  |  |  |  |
|  | Đường dẫn thư mục: Vị trí của file CSV cần tổng hợp |  |  |  |  |  |  |  |  |
|  | Tên file = [x]: Tên file thuộc kí tự số, tương ứng với các pcs |  |  |  |  |  |  |  |  |
|  | Định dạng file: Mặc định CSV |  |  |  |  |  |  |  |  |
|  | Ô lấy giá trị: Vị trí cần lấy giá trị trong file |  |  |  |  |  |  |  |  |
|  | Các nội dung khác khai báo tương tự, tùy thuộc quy định của các thiết bị đo thuộc từng phòng đo đối với các công đoạn khác nhau |  |  |  |  |  |  |  |  |
