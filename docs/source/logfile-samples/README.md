# Mẫu logfile thô và template của các máy đo

Thư mục này là **bản chụp nguyên trạng** các file thô (raw log) và template/báo cáo mà phòng đo dùng cho từng loại máy đo, do chủ dự án cung cấp ngày 2026-11-28 (đợt 3 của nhóm tài liệu maker, sau [maker-docs/](../maker-docs/README.md) đợt 1 và 2). Dùng để đối chiếu cách đọc file (Result File Mapping) với `GLOSSARY.md`, quyết định ticket [#3](https://github.com/trungkien87/LabTestSystem/issues/3) và mô tả của maker. Là **tham chiếu thực tế, không phải yêu cầu đã chốt**.

Phân tích đã làm: [LogfileSampleAnalysis_VI_20261128_Rev01.md](../../research/LogfileSampleAnalysis_VI_20261128_Rev01.md). Đối chiếu gap: [MakerGapReport_VI_20261128_Rev03.md](../../research/MakerGapReport_VI_20261128_Rev03.md).

> **Dữ liệu từ bên ngoài, chưa được xác thực.** Chỉ đọc nội dung. Không mở file Excel trong ứng dụng có bật macro. Giá trị đo, tên Item, Lot, mã nhân viên trong file là dữ liệu mẫu của phòng đo.

## Các đợt nhận

### Đợt 3: nhận 2026-11-28

Năm file zip. Tên zip do chủ dự án đặt (bỏ tiền tố id của lần upload). Số thứ tự đầu tên khớp thứ tự thiết bị trong [LogicLog](../maker-docs/SEEV-SSG_Lab_Test_System_LogicLog-20261111/01-summary.md): **3 (Mitutoyo) và 5 (Nikon) không có zip**; file Nikon nằm lẫn trong zip số 6.

| Thư mục trong repo | Zip gốc | Byte | sha256 của zip | File trong zip |
|---|---|---:|---|---:|
| [01-vhx/](01-vhx/) | `1_VHX.zip` | 14 595 253 | `32c569ae112e349a282f9f5c472038114c3a30bd6ed5058b9c02def2187e0257` | 76 (24 CSV, 48 JPG, 3 Thumbs.db; 1 template) |
| [02-laser-microscope/](02-laser-microscope/) | `2_Laser_Microscope.zip` | 66 830 | `83504b18be424a062349ef2ba87e57341b4052be01ecad3957f1e1cf7cae4630` | 3 |
| [04-t-king/](04-t-king/) | `4_T-King.zip` | 295 308 | `3c1fd9b7d72e90c628c12c0127fd6c81c8e817e44d666f97601b163da17711e6` | 3 |
| [06-roughness-meter/](06-roughness-meter/) | `6._Roughness_meter.zip` | 682 065 | `85ad629566176d8264e30dd31a611415bd49777e1f50804fc1d9c3f8070c3b74` | 7 (gồm 3 file Nikon) |
| [07-stiffener-test/](07-stiffener-test/) | `7._Stiffener_test.zip` | 20 098 843 | `3a8ccf9428e1828954c46919358e5e610d12b73ba332e0610078d7ae1b8bab22` | 4 (gồm 1 file Force Gauge) |

Sha256 và kích thước của **từng file bên trong zip** (kể cả file không đưa vào repo): [SHA256SUMS.txt](SHA256SUMS.txt).

## Nội dung từng thiết bị

Cấu trúc thư mục của phòng đo giữ nguyên: `1. Raw log` (file thô từ máy) và `2. Template` (báo cáo hoặc mẫu). Hai thư mục rỗng trong zip (`BVH BS/DK`, `BVH BS/DODAY`) không lưu được trong git; xem mục dưới.

| Thư mục | Mẫu thô | Template / báo cáo | Ghi chú |
|---|---|---|---|
| `01-vhx/RTR Copper` | 24 CSV, mỗi file một pcs (`1.csv` … `6.csv`) trong `BVH NBS/{DK,DODAY}` và `PTH/{DK,DODAY}` | `4M0024-00144_62449-RR14-OK.xlsx` (báo cáo cross-cut BVH/PTH) | Cùng lot với [readlog-vhx.md](../readlog/readlog-vhx.md). `BVH BS` rỗng |
| `02-laser-microscope` | `B_Profile.csv`, `B_Plane(Point height).csv` | `Báo cáo đo mạch.xlsx` (báo cáo sản xuất hàng ngày máy Etching) | Nhiều pcs một file |
| `04-t-king` | `Book1.xlsx` (xuất từ phần mềm máy) | `4M0024-757-CL SAU BOC.xls`; `Format kết quả đo 10 block (CL)-OK.xls` (kèm sheet các bước làm tay) | Một dòng thô chứa nhiều mẫu |
| `06-roughness-meter` | `4M0024-00367-75528-OK 2 SHIFT-4D-6PT-N0.6.xls` (trùng byte với `RoughnessLogfile.xls`) | `RoughnessReport.xls/.xlsx` (8 form theo số điểm × số pcs), `RoughnessLogfile.xls` | **Nikon** nằm lẫn ở đây: `NikonLog.csv/.xlsx` (log), `NikonReport.xlsx` (báo cáo "CPK Data Sheet") |
| `07-stiffener-test` | `4S0310-00002-1.csv` | `StiffenerTest Report.xlsx` và `4S0310-00002-1.xlsx` (trùng byte với nhau), `ForceGague Report.xlsx` | **Force Gauge** nằm lẫn ở đây, chỉ có báo cáo, chưa có file thô |

## Cách lưu và những gì bị lược

- **File gốc** được giữ nguyên tên và nội dung nếu ≤ 600 KB (39 file: toàn bộ CSV, template nhỏ).
- **File Excel** (`.xlsx`, `.xls`) có thêm bản `<tên file>.md`: giá trị ô (kết quả công thức), mỗi sheet tối đa 400 dòng × 40 cột, phần vượt có ghi chú. File `.xls` được chuyển sang `.xlsx` bằng LibreOffice trước khi đọc. Mất: công thức, định dạng, ảnh nhúng. Công thức Excel (nếu có) cần xem file gốc.
- **Không đưa vào repo:**
  - 48 ảnh `.jpg` của VHX (16,3 MB) và 3 file `Thumbs.db`;
  - `StiffenerTest Report.xlsx` và `4S0310-00002-1.xlsx` (mỗi file 10 530 068 byte, **trùng nhau từng byte**, chủ yếu là ảnh nhúng) và `ForceGague Report.xlsx` (2 759 618 byte): chỉ có bản Markdown của `StiffenerTest Report.xlsx` và `ForceGague Report.xlsx`;
  - hai thư mục rỗng `01-vhx/RTR Copper/1. Raw log/BVH BS/DK` và `.../DODAY`.
- **Tên file tiếng Việt:** zip lưu tên dạng `#Uxxxx`; đã khôi phục về tên thật (`Báo cáo đo mạch.xlsx`, `Format kết quả đo 10 block (CL)-OK.xls`).
- **Mã hoá và định dạng gốc của CSV** (không đổi khi lưu vào repo): VHX là ISO-8859-1 (ký tự `µ` là byte `0xB5`), dòng kết thúc CRLF; Laser Microscope là ASCII CRLF, giá trị dùng dấu phẩy thập phân trong chuỗi có nháy (`"10,243"`); Nikon là ASCII CRLF; Stiffener là CRLF. Đọc đúng mã hoá khi dùng.

## Cách thêm đợt mới

1. Giải nén vào thư mục riêng, khôi phục tên `#Uxxxx`, tính sha256 mọi file (kể cả ảnh).
2. Đưa vào đúng thư mục loại thiết bị (`NN-<tên>`, đánh số theo LogicLog). Thiết bị mới thì thêm thư mục mới.
3. Bổ sung `SHA256SUMS.txt` và thêm mục `### Đợt n` ở trên (một commit riêng).
4. Cập nhật bản phân tích và báo cáo gap, tăng Rev.
