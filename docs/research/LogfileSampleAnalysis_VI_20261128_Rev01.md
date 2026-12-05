# Phân tích mẫu logfile thô và template của máy đo

**Version:** 20261128 Rev.01 · **Nguồn:** [docs/source/logfile-samples/](../source/logfile-samples/README.md) (đợt 3, nhận 2026-11-28) · **Ticket liên quan:** [#3](https://github.com/trungkien87/LabTestSystem/issues/3), [#17](https://github.com/trungkien87/LabTestSystem/issues/17), [#20](https://github.com/trungkien87/LabTestSystem/issues/20)

Đối chiếu: [`GLOSSARY.md`](../../GLOSSARY.md) (Result File Mapping, LogFile type), [SpecDraft §7.5](../spec/SpecDraft_VI_20261031_Rev01.md), research ticket #3 (nhánh `research/logfile-formats`), [LogicLog của maker](../source/maker-docs/SEEV-SSG_Lab_Test_System_LogicLog-20261111/01-summary.md), [readlog-vhx.md](../source/readlog/readlog-vhx.md). Gap tổng hợp: [MakerGapReport Rev03](MakerGapReport_VI_20261128_Rev03.md).

## 0. Cách đọc

| Nhãn | Nghĩa |
|---|---|
| **[Kiểm chứng]** | Đối chiếu từng giá trị giữa file thô và báo cáo đã điền bằng chương trình, trên mọi mẫu có dữ liệu. Ghi số mẫu khớp |
| **[Quan sát]** | Thấy trực tiếp trong file |
| **[Suy luận]** | Do người phân tích suy ra; cần phòng đo hoặc maker xác nhận |

**Giới hạn:**
- Mỗi thiết bị chỉ có **một** bộ mẫu (một lot, một lần đo). Kết quả chưa chứng minh được tính tổng quát cho Item khác.
- Chỉ **VHX, T-King, Stiffener** có cặp (file thô, báo cáo đã điền) để kiểm chứng. Laser, Roughness, Nikon, Force Gauge: template trống hoặc khác lot, nên mapping **chưa kiểm chứng**.
- **Không có mẫu** cho Mitutoyo, Force Gauge (file thô), Peeling, SEM.
- Chưa xem ảnh (48 ảnh VHX và ảnh nhúng trong Excel).

## 1. Kết luận

1. **Mapping của ba thiết bị có cặp đã kiểm chứng và khớp hoàn toàn:** VHX 6/6 mẫu, T-King 6/6 dòng SOW, Stiffener 32/32 dòng (theo thứ tự dòng). Cấu hình mà maker khai trong `readlog-vhx.md` (ví dụ `BVH NBS\DK` ô `C6`, công thức Taper `#3/#2`) và mô tả của LogicLog (Stiffener cột I và J; Laser không đo điểm 4) **khớp với dữ liệu thật**.
2. **Result File Mapping như GLOSSARY mô tả ("vị trí ô, hàng, cột và chiều lấy dữ liệu") không đủ** cho các mẫu này. Cần thêm ít nhất sáu năng lực (mục 5): giá trị **dẫn xuất bằng công thức**, **đổi hình dạng** dữ liệu, **khối theo bước nhảy**, **khoá theo nhãn dòng**, **khoá theo định danh mẫu**, **bỏ qua dòng không khai báo**.
3. **Stiffener: báo cáo gán số mẫu theo thứ tự dòng, không theo SN.** 26/32 mẫu khớp theo SN, 32/32 khớp theo dòng; 3 cặp đo đảo thứ tự (SN 13/14, 16/17, 22/23) nên **6 mẫu mang số mẫu sai** trong báo cáo [Kiểm chứng].
4. **Dung sai nằm ngay trong file hoặc báo cáo** (Nikon: `Nom.`, `UpperTol.`, `LowerTol.` mỗi dòng; T-King: "Chuẩn" X/Y nhập theo WI; Roughness: USL/LSL). Xung đột với nguyên tắc IPQC Spec là nguồn phán định duy nhất ([#7](https://github.com/trungkien87/LabTestSystem/issues/7)).
5. **File thô không mang Request, Item, Lot, Equipment hay Operator** (trừ tên file và thư mục). Mã hoá, dấu thập phân và định dạng ngày khác nhau theo từng máy (mục 2).
6. **Mẫu chưa sạch:** PTH/DK của VHX là dữ liệu năm 2024 và không được báo cáo dùng; hai template Stiffener trùng từng byte; file Nikon nằm trong thư mục Roughness; raw log Roughness trùng byte với template; Laser raw và template khác lot.

## 2. So sánh các thiết bị

| Thiết bị | File thô | Mã hoá, số | Thời gian trong file | Một đơn vị file hoặc dòng là | Cách biết mẫu nào | Dung sai trong file | Giá trị dẫn xuất ở báo cáo |
|---|---|---|---|---|---|---|---|
| **VHX** | CSV `n.csv` (kèm `n.jpg`, `nS.jpg`) | ISO-8859-1, CRLF; dấu chấm | `"Date saved","9/10/2026","3:58 AM"` (M/D/YYYY h:mm AM/PM) | **Một pcs một file** | Tên file `n` = pcs n; thư mục = loại lỗ × nội dung | Không | Taper, Base Cu |
| **Laser Microscope** | 2 CSV (`B_Profile`, `B_Plane(Point height)`) | ASCII, CRLF; **dấu phẩy thập phân** trong chuỗi có nháy | Không có | **72 dòng** = 6 nhóm điểm × 12 pcs; mỗi file một loại nội dung | Nhãn dòng `B<điểm>-<pcs>` | Không | Etching factor (theo LogicLog) |
| **T-King** | Excel `Book1.xlsx` xuất từ phần mềm | xlsx; số | Ô datetime ở cột A | **Một dòng = một lần quét** có 12 giá trị = 3 nhóm × (X1, Y1, X2, Y2) + `OK` | Không có; chỉ theo thứ tự | Trống trong file; "Chuẩn" X/Y nhập tay ở báo cáo | Không (chỉ đổi hình dạng) |
| **Roughness** | `.xls`, 36 dòng `Sample 1…36` | xls; số | Không có | **Một dòng = một điểm đo** của một pcs | Chỉ số chạy; nhãn điểm (A1, A2…) nằm ở báo cáo | USL/LSL trong báo cáo | Công thức chọn ô theo khối 6 dòng/pcs |
| **Nikon** | CSV `NikonLog.csv` | ASCII, CRLF; dấu chấm | Không có | **Một dòng = một nội dung (FAI)**, 16 cột = 16 pcs | Nhãn dòng `FAIxx`; cột `1…16` | **Có**: `Nom.`, `UpperTol.`, `LowerTol.` | Báo cáo "CPK Data Sheet" (11 750 công thức) |
| **Stiffener** | CSV `4S0310-00002-1.csv` | CRLF; dấu chấm | `Time` = `YYYYMMDD_hh:mm:ss` | **Một dòng = một pcs**, cột `SN` | Cột `SN` (dòng 1 đầy đủ, các dòng sau chỉ số) | Không | Không; có thêm kích thước nhập từ nguồn khác |

Ba kiểu ngày/giờ khác nhau (VHX, T-King, Stiffener); Laser, Roughness và Nikon không có thời gian trong file. Số và mã hoá cũng không thống nhất (dấu chấm hoặc dấu phẩy thập phân; ISO-8859-1, ASCII). Ngày dạng `9/10/2026` không phân biệt được 10/9 hay 9/10 nếu không biết locale của máy [Quan sát].

## 3. Chi tiết từng thiết bị

### 3.1 VHX (RTR Copper Plating, cross-cut lỗ BVH và PTH)

**Bộ mẫu [Quan sát]:** 24 CSV (6 pcs × 4 thư mục) và báo cáo `4M0024-00144_62449-RR14-OK.xlsx`. Mỗi CSV có ba mục: `[ Main ]` (bảng `No.`, `Measure`, `Result`, `Unit` đơn vị `µm`), `[ XY Measure ]` (rỗng), `[ Area ]` (bằng 0). Số dòng đo ở `[ Main ]`: `BVH NBS/DK` 2, `BVH NBS/DODAY` 8, `PTH/DK` 1, `PTH/DODAY` 11. `BVH BS` chỉ có thư mục rỗng.

**Mapping BVH, mặt không có Bonding Sheet [Kiểm chứng 6/6 mẫu].** Báo cáo khối "Non BDS side", hàng 116–121:

| Cột báo cáo | Nội dung | Nguồn |
|---|---|---|
| F | Via size Top | `BVH NBS/DK/n.csv` ô **C6** |
| G | Via size Bottom | `DK/n.csv` ô **C7** |
| E | Taper = Bottom/Top (≥ 80%) | **Công thức G/F** |
| H | Plated Cu từ lớp đồng trái | `BVH NBS/DODAY/n.csv` ô **C6** |
| I | Plated Cu từ lớp đồng phải | `DODAY` ô **C7** |
| J | Plated Cu từ lớp PI | `DODAY` ô **C8** |
| L | Total Cu thickness | `DODAY` ô **C9** |
| M | Minimum point | `DODAY` ô **C10** |
| P | Etching back | `DODAY` ô **C11** |
| Q | Minimum plated Cu | `DODAY` ô **C12** |
| R | Etching downbase Cu | `DODAY` ô **C13** |
| O | Base Cu | **Công thức L − Q** (Total Cu − Minimum plated Cu) |
| K, N, S, T | adhesive, Center hole, protrusion, dimple | Không đo, báo cáo ghi `-` |

**Mapping PTH [Kiểm chứng 6/6 mẫu].** Hàng 224–229. **Toàn bộ lấy từ `PTH/DODAY/n.csv`**, ô C6 đến C16: E Via size Top ← C6; G–J (2.1–2.4) ← C7–C10; K PI ← C11; L Total Cu ← C12; M Etch back ← C13; N Minimum plated ← C14; O Base Cu top ← C15; P Base Cu bottom ← C16. F (Via size Bottom) không đo.

**Điểm đáng chú ý:**
- [Kiểm chứng] Mapping theo **vị trí dòng trong CSV** (C6, C7…), không theo cột `Measure` (`2 Points`, `Parallel`). Thứ tự vẽ phép đo trên máy quyết định giá trị vào ô nào.
- [Kiểm chứng] Hai giá trị **dẫn xuất** (Taper = G/F, Base Cu = L − Q) không có trong file thô. Công thức Taper có trong `readlog-vhx.md` (`#3/#2`); công thức Base Cu **chưa thấy tài liệu nào mô tả**, chỉ suy ra từ dữ liệu.
- [Quan sát] `PTH/DK` **không được báo cáo dùng**: 6 file có ngày lưu `12/23/2024` (các mẫu khác `9/10/2026`), mỗi file một dòng đo, hai file (`4.csv`, `5.csv`) trùng từng byte. `readlog-vhx.md` nói PTH "tương tự BVH NBS" (có DK và DODAY) nhưng báo cáo lấy đường kính PTH từ DODAY.
- [Quan sát] Báo cáo có 6 khối (BVH mặt BS ×2, BVH mặt không BS ×2, PTH ×2); chỉ khối BVH không BS và PTH có dữ liệu. Mỗi khối có hàng thống kê `UCL`, `LCL` (thực chất là giới hạn spec), `Maximum`, `Minimum`, `Average`, `Judgement` từng nội dung, `Final judge`.
- [Quan sát] Báo cáo có cột **nhập tay**: "Có xuất hiện lỗi bất thường?" (Y/N), "Mode lỗi", kiểm tra smear (Y/N; nếu Y thì Taper ≥ 0.8 mới tính, nếu N thì không tính Taper). Ghi chú ở cuối khối: "kết quả ngoài chuẩn phải báo ngay: công nhân → Leader → Staff → QA manager".
- [Quan sát] Báo cáo chỉ còn giá trị cứng, không còn công thức. Theo `readlog-vhx.md`, phòng đo dùng VBA để tổng hợp; công thức nằm trong VBA, không có trong file.

### 3.2 Laser Microscope (RTR Etching, đo mạch)

**Bộ mẫu [Quan sát]:** `B_Profile.csv` (3 cột: nhãn, `Profile`, `Perp.1` đơn vị µm) và `B_Plane(Point height).csv` (cột giá trị có chỉ số điểm `2`, `3`, `4`, µm). Mỗi file 72 dòng dữ liệu: nhóm `B1, B2, B3, B5, B6, B7` × chỉ số `1…12`.

**Điểm đáng chú ý:**
- [Kiểm chứng] **Không có nhóm `B4`**, khớp LogicLog ("chưa đo các điểm số 4"). Thứ tự dòng không đơn điệu (`B1-1`, `B3-1`, `B2-1`, `B1-2`…), nên phải khoá theo **nhãn dòng**, không theo vị trí.
- [Kiểm chứng] Nhóm `B3` chỉ có 2 giá trị ở file Plane (ô thứ 3 để trống); các nhóm khác có 3. File Profile có 1 giá trị mỗi dòng.
- [Kiểm chứng] Giá trị dùng **dấu phẩy thập phân** trong chuỗi có nháy (`"10,243"`), khác VHX.
- [Suy luận, theo LogicLog] Circuit height lấy từ `B_Profile`; Top, Bottom của B và Bottom của C lấy từ `B_Plane`; **Etching factor tính bằng công thức**. File thô không chứa công thức.
- [Kiểm chứng] Template `Báo cáo đo mạch.xlsx` là **báo cáo sản xuất hàng ngày máy Etching** (`BÁO CÁO SẢN XUẤT HÀNG NGÀY MÁY ETCHING`), một hàng mỗi lot, hơn 1 500 cột, kèm Điều kiện Etching, LAZER NO. Trong 2 208 ô số của template chỉ 10 ô trùng một giá trị raw (khả năng ngẫu nhiên), nên **raw và template không cùng lot, mapping chưa kiểm chứng**.

### 3.3 T-King (CL sau bóc, đo TD-MD)

**Bộ mẫu [Quan sát]:** `Book1.xlsx` (tên mặc định, xuất tay) và báo cáo `4M0024-757-CL SAU BOC.xls`, cùng workbook `Format kết quả đo 10 block (CL)-OK.xls` có sheet "Các bước thực hiện".

**Cấu trúc raw [Quan sát]:** hàng 3 là tiêu đề `Distance from the two round` (12 cột C–N, ô O trống); hàng 4–13 là thống kê (Standard value, The tolerance, Max, Min, Average, Ca, Cp, Cpk, Range; Standard và tolerance **để trống**); từ hàng 14: cột A datetime, C–N 12 giá trị, cột O `OK`. Mẫu có 2 dòng đo.

**Mapping sang báo cáo [Kiểm chứng 6/6 dòng SOW].** Mỗi dòng raw chứa 3 nhóm 4 giá trị (X1, Y1, X2, Y2). Báo cáo xếp theo thứ tự:

| SOW (báo cáo) | Dòng raw | Nhóm cột raw |
|---|---|---|
| 1, 2 | 14, 15 | **K–N** |
| 3, 4 | 14, 15 | **G–J** |
| 5, 6 | 14, 15 | **C–F** |

Tức xếp theo nhóm (K–N trước, C–F sau), trong mỗi nhóm theo dòng. Khớp sheet "Các bước thực hiện" của maker: "cắt dãy giá trị thứ 2 rồi paste vào dãy đầu tiên; cắt dãy 3 và 4, paste nối tiếp". Cột `KẾT LUẬN` `OK` khớp quy tắc "X1, X2 trong [233.841; 234.482] và Y1, Y2 trong [181.873; 182.22]" (6/6). Giới hạn chuẩn X/Y nhập tay theo WI của từng Item.

**Điểm đáng chú ý:**
- Raw không có khoá mẫu; số SOW suy ra từ vị trí theo quy tắc hoán vị trên. Ba nhóm trong một dòng ứng với ba vị trí nào trên mẫu: [Suy luận] chưa được tài liệu nào nói.
- So với mô tả cũ ở ticket #3 (T-King Guide hole: **16 giá trị** `C..R`, "chưa có cách quy đổi sang đường kính"): mẫu này có **12 giá trị** và quy đổi chỉ là **đổi hình dạng**, không tính toán. Mẫu thô của Guide hole (16 giá trị) **chưa có** trong đợt này.
- LogicLog có bốn trường hợp bố cục T-King (hàng ngang, cột dọc, một nội dung nhiều pcs, nhiều nội dung và nhiều pcs cần chuyển đổi); mẫu này thuộc trường hợp thứ tư.

### 3.4 Roughness meter (ACF roughness)

**Bộ mẫu [Quan sát]:** `RoughnessLogfile.xls` (trùng từng byte với file raw `4M0024-00367-75528-OK 2 SHIFT-4D-6PT-N0.6.xls`): cột `Sample`, `Sa (µm)`, `Sq (µm)`, `Sz (µm)`, `Sdr`, 36 dòng `Sample 1…36`. `RoughnessReport` có **7 form** (8 sheet, kể cả `RoughnessLog` chứa bản sao log) theo số điểm trên mỗi pcs × số pcs: 1 điểm (6 và 32 pcs), 2 điểm (6 pcs), 4 điểm (6 và 32 pcs), 6 điểm (6 và 32 pcs).

**Cách báo cáo lấy dữ liệu [Quan sát công thức]:** báo cáo là template **trống** có công thức Excel. Ví dụ form 6 điểm × 6 pcs: `K7 = C7` (A1-Sa), `L7 = D7` (A1-Sq), `M7 = F8` (A2-Sdr), `N7 = C9` (B1-Sa), `K8 = C13` (pcs 2, A1-Sa). Mỗi pcs chiếm **6 dòng liên tiếp** của log (6 điểm), mỗi nội dung chọn một cặp (điểm, chỉ số): Sa và Sq lấy ở điểm lẻ, Sdr ở điểm chẵn. Nhãn điểm (A1, A2, B1, B2, C1, C2) nằm ở báo cáo, **không có trong log**. Với 36 dòng này là 6 pcs × 6 điểm (khớp, [Suy luận]). Chưa có báo cáo đã điền nên **chưa kiểm chứng được**.

**Điểm đáng chú ý:**
- Khoá là **bước nhảy** (số điểm mỗi pcs), phụ thuộc form chọn, tức phụ thuộc Item.
- [Quan sát] Tiêu chuẩn ghi trong template **không nhất quán**: "Sq < 0.75um" ở khung Content nhưng USL của Sq ở hàng 14 là `0.425`. Đơn vị `um` ghi cho Sdr (không thứ nguyên).
- [Suy luận] Tên file raw `4M0024-00367-75528-OK 2 SHIFT-4D-6PT-N0.6` có vẻ mã hoá Item code, Lot, ca, số điểm; quy ước không được ghi.
- Maker/LogicLog gọi thiết bị này là "Roughness Metter"; research ở ticket #3 gọi "Zygo". [Suy luận] hai tên chỉ cùng một nhóm vì cùng template "ACF ROUGHNESS RESULT"; cần xác nhận.

### 3.5 Nikon (nằm trong thư mục Roughness)

**Bộ mẫu [Quan sát]:** `NikonLog.csv` và `NikonLog.xlsx` (cùng nội dung), `NikonReport.xlsx` (sheet `FAI-1`, `NikonLog`).

**Cấu trúc [Kiểm chứng]:** tiêu đề `,,,Nom.,UpperTol.,LowerTol.,1…16`; **47 dòng nội dung** (`FAI24`, `FAI25`, `FAI53-1`…), mỗi dòng đủ 16 giá trị (16 pcs), cột 2 là tên đặc trưng của máy (`52.Distance(Point to Point)`, `56.Circle`, `181.Arc`, `…Intersec(Line to Line)`), cột 3 là kích thước (`DLT_Y`, `DistX`, `R`, `Ang`).

**Điểm đáng chú ý:**
- LogicLog khai **4 nội dung** (`FAI24`, `FAI25`, `FAI53-1`, `FAI53-2`, 16 pcs): cả 4 nhãn có mặt trong log, nhưng log có 47 dòng. Mapping phải **chọn theo nhãn** và bỏ qua phần còn lại (LogicLog: "người dùng config theo ItemCode để dữ liệu đúng nhất").
- **Dung sai nằm trong log:** `Nom.` ± `UpperTol.`/`LowerTol.` (thường ±0.2; góc ±1.5). Theo chính dung sai này có **3 giá trị ngoài chuẩn**: `FAI53-1` pcs 12 và 13, `FAI22` pcs 10 [Kiểm chứng]. Nếu hệ thống chỉ dùng IPQC Spec thì dung sai trong log bị bỏ qua; nếu hai bên khác nhau thì phán định có thể khác nhau.
- `NikonReport` là "Apple CPK Data Sheet" với 11 750 công thức (CPK, Mean shift, USL/LSL đề xuất), template trống nên chưa kiểm chứng. Các công thức không tham chiếu sheet `NikonLog`; dữ liệu được dán vào khung.

### 3.6 Stiffener test (và Force Gauge)

**Bộ mẫu [Quan sát]:** `4S0310-00002-1.csv` (32 dòng, 11 cột; cột cuối không có tên, giá trị `1`) và báo cáo `StiffenerTest Report.xlsx` (sheet `Sheet1` kèm sheet chép raw). Cột raw: `Time`, `SN`, `LaserNum`, `StartFrequency`, `StopFrequency`, `FrequencyGap`, `Amplitude`, `Duration`, **`Maxamplitude`**, **`Natural Frequency`**.

**Mapping sang báo cáo [Kiểm chứng 32/32 theo thứ tự dòng]:** `Maxamplitude` → "Displacement (mm)" (1st test), `Natural Frequency` → "Natural Frequency (Hz)". Khớp LogicLog (cột I và J).

**Sai lệch khoá mẫu [Kiểm chứng]:** báo cáo xếp **theo thứ tự dòng của file**, không theo `SN`. Trong raw, ba cặp bị đo đảo thứ tự: SN **14 trước 13**, **17 trước 16**, **23 trước 22**. Kết quả: theo SN chỉ khớp 26/32, theo dòng khớp 32/32; **6 mẫu (13, 14, 16, 17, 22, 23) trong báo cáo mang số mẫu sai** so với SN.

**Điểm đáng chú ý:**
- `SN` dòng đầu là `4S0310-00002-1` (đầy đủ), các dòng sau chỉ là số `2…32`: không đồng nhất. Định dạng `4S0310-00002-1` **không khớp hai mẫu regex Indication number** trong [SpecDraft §5.4](../spec/SpecDraft_VI_20261031_Rev01.md) (hàng sản xuất 12 ký tự + 5 số lot; hàng test 7+1+2 ký tự, `-`, 3 số) [Quan sát]. Báo cáo ghi nó là `Lot No`.
- Báo cáo có **kích thước đo từ nguồn khác** (A: Length, B: Width, C: Thickness-1/2, Outer BR, trước và sau lần test thứ hai): 32/32 mẫu có số, **không có trong raw**; cột "2nd test" để trống [Kiểm chứng]. LogicLog chỉ khai 2 nội dung cho Stiffener.
- Raw không có đơn vị (báo cáo ghi mm, Hz).
- **Force Gauge:** chỉ có báo cáo `ForceGague Report.xlsx` (8 sheet `C1`, `D1`, `C3`, `R3`, `D2`, `R1`, `R2`, `U1`, đúng 8 nội dung LogicLog), chủ yếu là ảnh; sheet chứa vài giá trị dạng `1-1120`, `2-1225`. **Chưa có file thô.**

## 4. Đối chiếu với hồ sơ

| Hồ sơ nói | Mẫu thực tế cho thấy | Hệ quả |
|---|---|---|
| **Result File Mapping:** "vị trí ô, hàng, cột và chiều lấy dữ liệu"; mỗi cặp Equipment model × IPQC Content đúng một mapping ([GLOSSARY](../../GLOSSARY.md)) | Cần thêm công thức dẫn xuất (VHX, Laser), đổi hình dạng (T-King), khối bước nhảy (Roughness), nhãn dòng (Laser, Nikon), khoá SN (Stiffener) | Mở rộng định nghĩa Result File Mapping (mục 5) |
| **LogFile type** = Template / VHX / Laser / Manual Input, 4 giá trị | Ít nhất **6 dạng cấu trúc** khác nhau: CSV mỗi pcs (VHX), ma trận nhãn dòng (Laser), Excel nhiều nhóm một dòng (T-King), khối xếp chồng (Roughness), mỗi dòng một nội dung kèm dung sai (Nikon), mỗi dòng một pcs (Stiffener). Maker có 8 Kiểu LogType | Chưa kết luận được cách ánh xạ 6 dạng này vào 4 hoặc 8 kiểu; quyết định danh mục ở [#3](https://github.com/trungkien87/LabTestSystem/issues/3) |
| Ticket #3: T-King 16 giá trị, "chưa có cách quy đổi sang đường kính" | Mẫu mới 12 giá trị, quy đổi là hoán vị theo nhóm; 16 giá trị (Guide hole) chưa có mẫu thô | Cần mẫu Guide hole |
| Ticket #3: Nikon, Zygo không có mẫu | Nay có `NikonLog`; Roughness có `RoughnessLogfile` (Zygo: [Suy luận]) | Cập nhật fog "Logfile ngoài MVP" |
| [SpecDraft §7.5](../spec/SpecDraft_VI_20261031_Rev01.md): "đọc theo Result File Mapping của Equipment model × IPQC Content"; một file có thể hoàn tất nhiều bước | Một Request VHX đọc từ **nhiều thư mục** (`DK`, `DODAY`, mỗi cái nhiều file); một file Nikon chứa 47 nội dung; Laser chia nội dung ra hai file | Đơn vị đọc là (nội dung × pcs), không phải một file |
| IPQC Spec là nguồn phán định, lấy bản mới nhất lúc phán định ([#7](https://github.com/trungkien87/LabTestSystem/issues/7)) | Nikon log có `Nom./UpperTol./LowerTol.`; T-King "Chuẩn" nhập tay; Roughness USL/LSL trong template (có chỗ mâu thuẫn Sq 0.425 và 0.75) | Cần quyết định xử lý dung sai trong file |
| Identification mẫu qua Sample ID, Request ([#20](https://github.com/trungkien87/LabTestSystem/issues/20)) | Raw không có Request/Item/Lot/Operator; liên kết chỉ qua thư mục, tên file, hoặc `SN` | Mapping cần cách gắn dữ liệu với mẫu và phát hiện lệch |
| Quy trình NG: Operator Chốt NG, Leader Verify, escalation ([#11](https://github.com/trungkien87/LabTestSystem/issues/11)) | Báo cáo VHX ghi quy trình hiện tại: công nhân → Leader → Staff → QA manager; có Leader/trưởng ca "double check" (T-King) | Khớp hướng của #11 |
| Maker (LogicLog, readlog): các điểm đối chiếu được | Khớp dữ liệu thật: VHX `C6`/`C7`/`C9`…, Taper `#3/#2`; Stiffener cột I và J; Laser điểm 4; Nikon 4 nhãn × 16 pcs | Tin cậy hơn với phần còn lại của LogicLog |

## 5. Năng lực đề xuất cho Result File Mapping

**Đề xuất của người phân tích, chờ quyết định ở ticket #3 (mở lại) và #13.** Mỗi mục đo được bằng một mẫu trong thư mục này.

| # | Năng lực | Mẫu chứng minh |
|---|---|---|
| R1 | Chọn giá trị theo (thư mục hoặc mẫu tên file, sheet, địa chỉ ô); tên file có thể mang chỉ số pcs (`n.csv`) | VHX |
| R2 | Gán pcs theo **file**, **dòng**, **cột**, **nhãn** (`B1-3`) hoặc **khối bước nhảy** | VHX, Stiffener, Nikon, Laser, Roughness |
| R3 | Đổi hình dạng: một dòng nhiều nhóm → nhiều pcs theo thứ tự khai báo | T-King (K–N, G–J, C–F) |
| R4 | **Giá trị dẫn xuất bằng công thức** từ các nội dung khác, khai báo trong mapping (Taper = Bottom/Top; Base Cu = Total Cu − Minimum plated Cu; Etching factor) | VHX, Laser |
| R5 | Khoá theo **định danh mẫu trong file** khi có (`SN`); phát hiện thứ tự không khớp thứ tự dự kiến và cảnh báo | Stiffener |
| R6 | **Bỏ qua** dòng, cột, file không khai báo; chọn theo nhãn | Nikon (4/47), VHX (`PTH/DK`) |
| R7 | Khai báo mã hoá, dấu thập phân, định dạng ngày theo từng mapping (ISO-8859-1; `"10,243"`; ba kiểu ngày) | VHX, Laser, Stiffener |
| R8 | Nội dung **không đo** để trống (không phải 0) và không tính vào Judgement | VHX (`-`) |
| R9 | Dung sai trong file **không phán định**; nếu khác IPQC Spec thì cảnh báo (cần quyết định) | Nikon |

Ngoài mapping nhưng ảnh hưởng thiết kế (xem gap trong MakerGapReport Rev03): trường nhập tay đi kèm phép đo (lỗi bất thường Y/N, mode lỗi, smear Y/N, kích thước Stiffener, người đo, double check).

## 6. Còn thiếu và câu hỏi

**Mẫu cần xin thêm** (cho ticket #17): file thô của **Mitutoyo**, **Force Gauge**, **Peeling**, **SEM**, T-King **Guide hole** (16 giá trị); **cặp (file thô, báo cáo đã điền) cùng một lot** cho Laser, Roughness, Nikon; VHX `BVH BS` (rỗng) và PTH/DK hiện hành.

**Câu hỏi cho phòng đo hoặc maker:**
1. Công thức chính thức của Base Cu (VHX), Etching factor (Laser) và mọi nội dung dẫn xuất khác?
2. VHX PTH: vì sao "Via size Top" lấy từ `DODAY` ô C6, còn `DK` là gì?
3. T-King: ba nhóm cột K–N, G–J, C–F ứng với ba vị trí nào? Vì sao thứ tự K–N đầu tiên?
4. Stiffener: báo cáo gán số mẫu theo dòng hay theo SN? Cột cuối không có tên là gì? Kích thước A/B/C lấy từ máy nào?
5. Roughness: quy ước tên file; nhãn điểm A1…C2 ứng với thứ tự đo nào; Sq USL là 0.425 hay 0.75?
6. Nikon: vì sao file nằm trong thư mục Roughness; dung sai trong log lấy từ đâu?
7. Có cách nào để file thô mang Request No hoặc Lot, hoặc chỉ dựa vào thư mục và tên file?
