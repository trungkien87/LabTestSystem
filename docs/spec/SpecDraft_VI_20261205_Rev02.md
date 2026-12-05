# LAB Test System: Spec tạm thời

**Version:** 20261205 Rev.02 · **Trạng thái:** DRAFT, bản tạm thời để rà soát nội bộ. Chưa phải hồ sơ bàn giao cho maker, chưa dùng để chạy `/to-spec` hay `/to-tickets`.
**Thay thế:** [`SpecDraft_VI_20261031_Rev01.md`](SpecDraft_VI_20261031_Rev01.md) (giữ nguyên để so sánh). Thay đổi so với Rev01: xem mục 13; đối chiếu với tài liệu maker: mục 14.
**Map:** [Wayfinder: Bộ hồ sơ bàn giao LAB Test system cho maker](https://github.com/trungkien87/LabTestSystem/issues/1)

## 0. Cách đọc tài liệu

### 0.1 Nguồn tổng hợp

| Nguồn | Vị trí | Vai trò trong spec |
|---|---|---|
| System concept | [`docs/source/01-concept.md`](../source/01-concept.md) | Bối cảnh, output mong muốn theo vai trò, workflow ①–㉟ |
| System requirement (37 mục) | [`docs/source/02-requirements.md`](../source/02-requirements.md) | Mã truy vết `REQ-01` … `REQ-37` |
| IPQC master data | [`docs/source/03-ipqc-contents.md`](../source/03-ipqc-contents.md), [`docs/source/ref/`](../source/ref/) | Dữ liệu đầu vào cho khai báo, không phải tính năng |
| Glossary | [`GLOSSARY.md`](../../GLOSSARY.md) | Thuật ngữ chuẩn; spec dùng đúng các từ này. Từ Rev01 có thêm: Ad-hoc Request, Deadline, Estimated completion, Permission, Data Scope; Role cho phép nhiều Role |
| Resolution của ticket đã đóng | #2, #3, #5, #6, #7, #11 (link ở từng mục) | Business rule đã chốt |
| Design system | [`DESIGN_EN_20261027_Rev01.md`](../source/design-system/DESIGN_EN_20261027_Rev01.md) | Quy tắc UI cho Web và Service |
| Quality checklist Rev04 | [`docs/source/quality-checklist/`](../source/quality-checklist/README.md) | Điều kiện go-live, mã `A1` … `K2` |
| Demo của maker | [`MakerDemoReview_VI_20261028_Rev01.md`](../research/MakerDemoReview_VI_20261028_Rev01.md) | Chỉ để tham chiếu. Quyết định đã chốt thắng demo |
| Quy định quản lý SPC (**mới Rev02**) | [`docs/source/spc/`](../source/spc/README.md): `OPC-PE-FPC1-0003` Rev.002, hiệu lực 2026-07-30 | Nguồn cho SPC rule, công thức Control Limit, OCAP, danh sách tham số (mục 7.6.2). Chủ dự án chỉ định làm nguồn để quản lý SPC cho các nội dung đo của LAB |
| Tài liệu maker, đợt 1 và 2 (**mới Rev02**) | [`docs/source/maker-docs/`](../source/maker-docs/README.md); đối chiếu: [`MakerGapReport_VI_20261128_Rev03.md`](../research/MakerGapReport_VI_20261128_Rev03.md) | Mô tả hệ thống as-built (test case, User Guide, LogicLog, HDSD). **Không phải yêu cầu**; chỉ dùng làm bằng chứng và để phát hiện gap (mục 14) |
| Mẫu logfile thô và template máy đo (**mới Rev02**) | [`docs/source/logfile-samples/`](../source/logfile-samples/README.md); phân tích: [`LogfileSampleAnalysis_VI_20261128_Rev01.md`](../research/LogfileSampleAnalysis_VI_20261128_Rev01.md) | Dữ liệu thật để kiểm Result File Mapping (mục 7.5.1) |

### 0.2 Nhãn trạng thái

| Nhãn | Nghĩa |
|---|---|
| **[Chốt #n]** | Đã chốt trong resolution của ticket #n, ticket đã đóng |
| **[Đề xuất #n]** | Khuyến nghị đang chờ chủ dự án trả lời ở ticket #n. Có thể đổi |
| **[Mở #n]** | Chưa quyết định; ticket #n đang mở |
| **[Fog]** | Đã biết là cần làm nhưng chưa thành ticket (mục Not yet specified của map) |
| **[Nguồn]** | Lấy nguyên từ `docs/source`, chưa qua grilling |
| **[Nguồn SPC]** | Lấy nguyên từ tài liệu `OPC-PE-FPC1-0003` Rev.002; là quy định đang áp dụng ở sản xuất, **chưa** được chủ dự án chốt thành quy tắc của hệ thống này |
| **[Glossary]** | Đã ghi vào `GLOSSARY.md` sau grilling nhưng ticket gốc chưa đóng |
| **[Maker]** | Điều maker mô tả ở hệ thống as-built; không phải yêu cầu |
| **[Mẫu]** | Quan sát hoặc kiểm chứng trên mẫu logfile thật (đợt 3) |
| **[khác requirement]** / **[khác demo]** | Quyết định khác `docs/source` hoặc khác demo của maker |

Con số nào không có nguồn thì ghi rõ **(ước lượng)**.

---

## 1. Bối cảnh và mục tiêu

### 1.1 Vấn đề hiện tại [Nguồn: Concept I]

| Hiện tại | Vấn đề |
|---|---|
| Tiêu chuẩn IPQC khai trên Plus A | Khó thao tác |
| QA Lab tự quản lý tiêu chuẩn theo tài liệu PE | Tiêu chuẩn phân tán, khó kiểm soát |
| Phiếu yêu cầu đo bằng giấy | Ghi tay, dễ sai |
| QA Lab không biết trước Request nào sắp đến | Khó lập kế hoạch nguồn lực |
| PR không theo dõi được tình trạng đo | Mất thời gian liên hệ |
| Kết quả IPQC nhập tay vào WCS từ file kết quả | Dễ sai, tốn thời gian |

### 1.2 Mục tiêu hệ thống

Hệ thống quản lý yêu cầu đo IPQC giữa Production (PR), Process Engineering (PE) và Laboratory. Phạm vi gồm:
1. Khai báo tiêu chuẩn (IPQC Spec).
2. Tạo Request và theo dõi tiến độ.
3. Nhận mẫu và xếp mẫu lên giá.
4. Đọc kết quả từ file của thiết bị đo.
5. Đánh giá Judgement tự động.
6. Phát sinh Abnormal và theo dõi SPC.

---

## 2. Phạm vi

### 2.1 Lát cắt MVP [Mở #16]

Luồng **Request → Receive → Measure → Judge → Result** cho 4 Production Process có checkpoint:

| Production Process | IPQC Content (theo nguồn) | Equipment type / phương pháp | Laboratory Location (theo nguồn) |
|---|---|---|---|
| UV Laser (Laser drilling) | BVH Top, BVH Bottom, PTH Hole size (top) | Cross cut + VHX | In line |
| De-smear (Dry Desmear Plasma) | Etch back; Desmear amount / Etching Rate; Desmear uniformity | Cross cut + VHX; weighting loss | QA Lab; In line |
| DFR Development | Hole and button Misalignment | VHX | Đo mạch F1 |
| RR SS Etching | MD/TD trace width top/bottom, MD/TD space, Copper thickness, Etching factor, Registration MD & TD | Cross cut + VHX & Laser Microscope; Impedance | Đo mạch / QA Lab |

Bảng trên chép từ [`03-ipqc-contents.md`](../source/03-ipqc-contents.md) **[Nguồn]**; tên Laboratory Location trong nguồn chưa theo quy tắc `Factory – Floor – Room`. Ticket [Chốt lát cắt MVP và tiêu chí nghiệm thu](https://github.com/trungkien87/LabTestSystem/issues/16) còn phải chốt:
- MVP có gồm Abnormal, Abnormal Setting không.
- MVP có gồm kết nối Postgre Dashboard DB không.
- MVP có gồm luồng đo trong xưởng không.
- MVP có gồm Ad-hoc Request không.

Phần còn lại của 37 requirement được đặc tả đủ để không phá thiết kế.

**Mẫu logfile cho 4 Production Process MVP** (đợt 3, 2026-11-28) [Mẫu]: có mẫu VHX (cross-cut lỗ BVH và PTH) và Laser Microscope (đo mạch). Chưa thấy mẫu cho Impedance và weighting loss; Laser Microscope chưa có cặp (file thô, báo cáo đã điền) cùng lot nên mapping chưa kiểm chứng. Chi tiết ở mục 7.5.1; còn thiếu: [Mở #17].

### 2.2 Ngoài phạm vi [Chốt map]

- FAI Group 1/2 (dừng input/dừng line). Ràng buộc giữ lại: kết quả IPQC và Judgement phải truy vấn được theo Item code, Lot và Production Machine.
- Theo dõi việc xử lý hàng sau Abnormal (thuộc Abnormal Report của Plus A) [Chốt #11].

### 2.3 Đã biết nhưng chưa đặc tả [Fog]

- Logfile của Equipment type ngoài MVP: đã có mẫu thô cho Roughness, Nikon, Stiffener, T-King (đợt 3); chưa có Mitutoyo, Force Gauge (file thô), Peeling, SEM, XRF, T-King Guide hole. Phân tích ở mục 7.5.1.
- SPC control chart và báo cáo đầu ra (REQ-37, Concept "Cần viết Output thật kĩ"), cấu hình loại đồ thị và màu theo IPQC Content / Production Machine / Item name / Item code. Quy tắc SPC (rule, công thức, tần suất cập nhật, OCAP) đã có nguồn: mục 7.6.2.
- Xuất dữ liệu đo kết hợp 4M của Lot.
- Thông báo cho PR khi Request hoàn thành, Overdue hoặc NG.
- Dashboard và KPI theo cấp và Department; xuất dữ liệu; xuất ảnh đồ thị.
- Scan mã jig, nhập tên chương trình đo trên Service.

---

## 3. Người dùng

### 3.1 Department và Job Level [Chốt #2]

- **Department:** PE, PR, QA, SF.
- **Job Level:** Manager, Engineer, Leader, Operator.

Cả hai **chỉ là thông tin**, không quyết định quyền. Quyền thao tác chỉ do **Role** quyết định (mục 9). **[khác demo]** Demo dùng Department để giới hạn Vị trí + Công đoạn.

### 3.2 Nhu cầu theo vai trò [Nguồn: Concept II]

| Vai trò | Cần |
|---|---|
| PE Engineer / Operator | Khai IPQC Content, Piece quantity NPI/MP, Measurement points per piece, Equipment type; khai IPQC Spec Common và Individual |
| PE Leader | Đếm Item name / Item code đã khai IPQC Spec theo Production Process (Common/Individual); lọc, tìm |
| PR Engineer / Leader | Biết lúc đo xong để nhận hàng; đếm Lot/máy gặp sự cố; xuất dữ liệu kèm 4M; đếm Request theo Status; biểu đồ SPC theo Machine → Item name → Item code |
| PR Operator | Biết Lot/máy đã lấy mẫu chưa; thấy nội dung cần đo và số mẫu khi tạo Request; scan Machine ID và Indication number |
| LAB engineer | Khai Result File Mapping |
| LAB leader | Đếm Request theo Status; người nhận và thời điểm nhận; tổng số lỗ (hole) của mọi Request |

---

## 4. Kiến trúc mức thành phần [Mở #13]

Tech stack chưa chốt. Spec chỉ quy định thành phần và luồng dữ liệu, không chọn framework.

```mermaid
flowchart LR
    subgraph EXT["Hệ thống ngoài"]
        PA[("Plus A<br/>Item, Build, Machine,<br/>Split lot")]
        PG[("Postgre Dashboard DB<br/>Route, Process Sequence")]
        TR[("Training system<br/>người dùng")]
        WIP[("FPC WIP Movement /<br/>Bareflex WIP Status Serin<br/>Project Year")]
        ABR["Abnormal Report<br/>(Plus A)"]
        WCS[("WCS")]
    end
    subgraph LTS["LAB Test System"]
        WEB["Web<br/>khai báo, Request,<br/>nhận mẫu, theo dõi"]
        DB[("Database")]
        SVC["Service trên PC<br/>thiết bị đo"]
    end
    FS[("File server<br/>logfile, template")]
    PA --> WEB
    PG --> WEB
    TR --> WEB
    WIP --> WEB
    WEB <--> DB
    SVC <--> DB
    SVC --> FS
    WEB -- "CSV qua SFTP" --> ABR
    WEB -. "ghi ngược? [Mở #4]" .-> WCS
```

| Thành phần | Trách nhiệm | Trạng thái |
|---|---|---|
| Web | Master data, IPQC Spec, tạo Request, in phiếu, nhận mẫu, giá, theo dõi, Abnormal, báo cáo | [Nguồn] |
| Service trên PC thiết bị đo | Danh sách Request chờ theo Equipment type; scan Request No + mã nhân viên; tạo folder; đọc file; Judgement; copy file lên server; lịch sử tại máy | [Nguồn REQ-28–35] |
| File server | Lưu logfile, template theo cấu trúc REQ-34 | [Nguồn]; giữ nguyên cấu trúc hay không: [Mở #13] |
| Tích hợp | Plus A, Postgre Dashboard DB, Training system, Project Year, SFTP Abnormal Report, WCS, Calibration | [Mở #4] |

Câu hỏi kiến trúc đang mở [Mở #13]:
- Service nối thẳng DB hay qua API.
- Hành vi khi mất mạng (checklist I2).
- Judgement tính ở Service hay ở server.
- Một PC phục vụ một hay nhiều Equipment.

**Ràng buộc từ checklist** (chi tiết ở mục 11):
- **I1, I2:** log của Service đồng bộ lên hệ thống trung tâm; khi mất mạng thì lưu tạm và gửi lại.
- **C6:** chịu lỗi.
- **D3:** mã hoá khi lưu và khi truyền (demo đang chạy HTTP).
- **H8:** tách môi trường Dev / UAT / Production.

---

## 5. Data model (mức khái niệm)

Đủ để maker tự thiết kế DB schema. Tên entity theo `GLOSSARY.md`.

### 5.1 Sơ đồ quan hệ

```mermaid
erDiagram
    ITEM_NAME ||--o{ ITEM_CODE : has
    BUILD ||--o{ ITEM_CODE : groups
    ITEM_CODE ||--o{ LOT : produces
    LOT ||--o{ SPLIT_LOT : "cut into (multi-level)"
    ROUTE_SUFFIX_MAPPING ||--o{ ITEM_CODE : "derives Route"
    PRODUCTION_PROCESS ||--o{ PRODUCTION_MACHINE : "run by (n-n)"
    FACTORY ||--o{ PRODUCTION_MACHINE : hosts
    FACTORY ||--o{ LABORATORY_LOCATION : hosts
    EQUIPMENT_BRAND ||--o{ EQUIPMENT_MODEL : makes
    EQUIPMENT_TYPE ||--o{ EQUIPMENT_MODEL : classifies
    EQUIPMENT_MODEL ||--o{ EQUIPMENT : instance
    LABORATORY_LOCATION ||--o{ EQUIPMENT : hosts
    LABORATORY_LOCATION ||--o{ RACK : hosts
    RACK ||--o{ LAYER : has
    LAYER ||--o{ POSITION : has
    PRODUCTION_PROCESS ||--o{ IPQC_CONTENT : "declares"
    EQUIPMENT_TYPE ||--o{ IPQC_CONTENT : "measured by"
    EQUIPMENT_MODEL ||--o{ RESULT_FILE_MAPPING : "x IPQC Content"
    IPQC_SPEC ||--o{ IPQC_SPEC_LINE : contains
    IPQC_CONTENT ||--o{ IPQC_SPEC_LINE : "used in"
    IPQC_SPEC ||--o{ MEASUREMENT_ORDER : "0..n"
    REQUEST ||--o{ MEASUREMENT_STEP : contains
    MEASUREMENT_STEP ||--o{ MEASUREMENT_ATTEMPT : "1..n"
    MEASUREMENT_ATTEMPT ||--o{ MEASURED_VALUE : "per Side, piece, point"
    MEASUREMENT_STEP ||--o| ABNORMAL : "0..1"
    MEASUREMENT_STEP ||--o{ SPC_VIOLATION : records
    ABNORMAL_SETTING_ROW ||--o{ ABNORMAL : "suppresses"
```

### 5.2 Master data

| Entity | Khoá / định danh | Thuộc tính và ràng buộc chính | Nguồn dữ liệu | Trạng thái |
|---|---|---|---|---|
| Factory | F1 … F5 | Tên đầy đủ Factory 1 … 5 | Khai báo | [Chốt #2] |
| Production Process | Mã tự sinh | Tên; đúng một **Sample Form** (Worksheet / block / panel / piece) | Khai báo (REQ-04) | [Chốt #2] |
| Production Machine | Machine ID (vd `CPRR009`) | Tên; đúng một Factory; chạy 1..n Production Process | Plus A (REQ-05) | [Chốt #2]; kênh [Mở #4] |
| Item name | Chuỗi `[A-Z0-9]+` (vd `69DRCT`) | Project Year (từ hệ thống WIP) | Plus A | [Chốt #2, #11] |
| Build | Build Code + Build Phase | Build Type NPI/MP, do người dùng gán | Plus A + gán tay (REQ-06) | [Chốt #2] |
| Item code | 12 ký tự (sản xuất) hoặc 7 ký tự (test) | Đúng một Item name, đúng một Build (không đổi theo thời gian) | Plus A (REQ-07) | [Chốt #2] |
| Route suffix mapping | Đuôi 6 ký tự | `01000B` Front, `02000B` Back, `00000B` MI, `03000B` SECT; chỉ Role Admin sửa; sửa chỉ áp dụng cho Request sau | Khai báo | [Chốt #2] |
| Route / Process Sequence | Item code (+ Route) × Process Sequence `0000`–`9999` | Process Sequence ↔ Production Process | Postgre Dashboard DB, không tự tạo | [Chốt #2]; kênh [Mở #4] |
| Split lot relation | Split lot con → cha | Nhiều cấp; mã không cho biết cha | Plus A | [Chốt #2]; kênh [Mở #4] |
| Laboratory Location | Tên `Factory – Floor – Room` | Cờ **bật nhận mẫu**; không có tầng quản lý phía trên | Khai báo (REQ-08) | [Chốt #2, #6] **[khác requirement]** REQ-08 sinh tên = Factory + Department |
| Equipment type | Mã | Tên (vd OMM) | Khai báo (REQ-09) | [Chốt #2] |
| Equipment brand | Tên | Keyence, Nikon, Mitutoyo… | Khai báo | [Chốt #2] |
| Equipment model | Tên | Đúng một brand, một Equipment type; **LogFile type** (Template / VHX / Laser / Manual Input); **Max attempts** (mặc định hệ thống = 3) | Khai báo | [Chốt #2, #6] **[khác demo]** demo cài Max attempts theo máy. **Rev02:** maker có 8 Kiểu LogType (Template, Per File, Laser, Grid, Mitutoyo, By Sheet, Manual Input, Scan Input) [Maker, G-30]; mẫu thật cho thấy ít nhất 6 dạng cấu trúc [Mẫu]. Danh mục LogFile type: [Mở #3] (ticket cần mở lại) |
| Equipment | Equipment ID | Đúng một Equipment model, đúng một Laboratory Location | Khai báo (REQ-10) | [Chốt #2] |
| Rack / Layer / Position | `F1-RCK-0001`, `-01`, `-01.01` | Quy tắc chọn, sức chứa, FIFO, layout giá theo loại hàng | Khai báo (REQ-11–13) | [Mở #9] |
| IPQC Content | Mã | Tên (không dịch); đúng một Equipment type; tuỳ chọn danh sách Equipment model được phép | Khai báo (REQ-14) | [Chốt #2] |
| Result File Mapping | Equipment model × IPQC Content | Vị trí ô, hàng, cột, chiều lấy dữ liệu; dùng chung mọi Laboratory Location. **Rev02:** định nghĩa này **không đủ** cho mẫu thật; danh sách năng lực R1–R9 đề xuất ở mục 7.5.1 | Khai báo (REQ-15) | [Chốt #2] **[khác demo]**; mở rộng: [Mở #3] |
| IPQC Spec | Common: Item name × Route × Process Sequence; Individual: Item code × Process Sequence | Unit, Lead time (phút), danh sách IPQC Spec Line, trạng thái hiệu lực / Deactivated | Khai báo (REQ-16) | [Chốt #2, #7] |
| IPQC Spec Line | IPQC Spec × IPQC Content | Side A/B bật/tắt; Piece quantity NPI và MP; Measurement points per piece; Specification Limit (LL/UL, một hoặc hai phía) theo Side; Control Limit X và/hoặc R (LCL/CL/UCL) theo Side | Khai báo | [Chốt #2, #7] |
| Measurement Order | Thuộc một IPQC Spec | Danh sách IPQC Content có Step No 1..n; mỗi IPQC Content thuộc tối đa một Measurement Order | Khai báo bởi Lab | [Chốt #7] |
| Abnormal Setting row | ID | Reason, Action, phạm vi Item name / Item code / IPQC Content / Production Machine, hiệu lực từ–đến, lý do, người đề xuất, người phê duyệt, trạng thái | Khai báo | [Chốt #11] |
| Abnormal CSV template | Version | Cột, dấu phân cách, encoding, mẫu tên file | Khai báo | [Chốt #11] |

### 5.3 Dữ liệu giao dịch

| Entity | Định danh | Thuộc tính chính | Trạng thái |
|---|---|---|---|
| Request | Request No `RYYMMDD_NNNN` | Indication number (tách Item code, Revision, Part No, Lot/Split lot); Process Sequence; Route lúc tạo; Production Machine; người tạo; thời điểm tạo; Deadline; Comment; Status; Judgement; cờ Overdue; liên kết Request NG trước đó; lý do lấy mẫu lại; bản chụp IPQC Spec lúc tạo (mục 7.2.4) | [Chốt #2, #6, #7]; phần còn lại [Đề xuất #8] |
| Measurement Step | Request × IPQC Content | Step No (nếu trong Measurement Order); Status; Judgement; Laboratory Location nhận; Position | [Chốt #6, #7] |
| Measurement Attempt | Measurement Step × số 1, 2, 3… | Thời điểm, Operator ID, Equipment, file nguồn, Judgement, **bản chụp Specification Limit / Control Limit đã dùng** theo Side | [Chốt #6, #7] |
| Measured value | Attempt × Side × piece × point | Giá trị, đơn vị, Judgement từng giá trị | [Chốt #2, #11] |
| File read error | Measurement Step × thời điểm | Nguyên nhân; không tạo Attempt | [Chốt #6] |
| SPC Violation | Measurement Step × Side × SPC rule | Luôn ghi khi có Control Limit | [Chốt #11] |
| Abnormal | Measurement Step (tối đa 1) | Abnormal reason, Side NG, trạng thái, người Verify, file CSV và version template đã gửi | [Chốt #11] |
| Lịch sử theo trường | Entity × trường × thời điểm | Ai sửa, giá trị cũ → mới, Lý do bắt buộc | [Chốt #7]; phạm vi B4 [Mở #18] |

### 5.4 Nhận dạng Indication number [Chốt #2]

| Loại hàng | Regex | Ví dụ |
|---|---|---|
| Sản xuất | `^[A-Z0-9]{12}[0-9]{5}(-[0-9]{2})?$` | `4M002401000B00094`, `4M002401000B00094-02` |
| Test / prototype | `^[A-Z0-9]{7}[0-9][A-Z0-9]{2}-[0-9]{3}(-[0-9]{2})?$` | `26B07400V2-001-02` |

- Chữ thường tự đổi thành chữ hoa.
- Chuỗi không khớp mẫu nào → từ chối, cho nhập tay.
- Hàng sản xuất có đuôi Item code không có trong Route suffix mapping → từ chối.
- Revision và Part No không thuộc khoá IPQC Spec.
- **Chưa khớp với mẫu thật** [Mẫu]: báo cáo Stiffener ghi `Lot No` = `4S0310-00002-1`, không khớp hai regex trên. Chưa rõ đây là Indication number của hàng test hay mã khác. Maker cắt Lot bằng quy tắc "lấy chuỗi sau ký tự `B`" [Maker, G-09], đúng với hàng sản xuất nhưng không áp dụng được cho hàng test. Cần chủ dự án xác nhận `4S0310-00002-1` thuộc loại mã nào và regex hàng test có cần bổ sung không.

---

## 6. Quy tắc master data

### 6.1 IPQC Spec Common / Individual [Chốt #7]

1. **Individual là bản sao đầy đủ** của Common hiện hành tại lúc chuyển, gồm cả Measurement Order. Từ lúc đó, sửa Common không ảnh hưởng Item code này. Không có override từng trường **[khác demo]**.
2. **Sửa Common** chỉ áp dụng cho Item code còn Common. Trước khi lưu, hệ thống hiện số Item code bị ảnh hưởng và danh sách Item code Individual không bị ảnh hưởng.
3. **Chuyển Individual về Common** được phép, cần phê duyệt, có lịch sử.
4. **Item code mới** đồng bộ về tự động là Common nếu đã có Common cho khoá Item name × Route × Process Sequence.
5. **Hàng test/prototype** luôn dùng Individual.
6. **Không version, không xoá.** Lịch sử ghi theo trường, Lý do bắt buộc. Chỉ Deactivate:
   - Deactivate Common → Item code còn Common về Not set.
   - Deactivate Individual → Item code về Not set, không tự về Common.
7. **Phê duyệt hai người** cho mọi thao tác: tạo, sửa, chuyển Common↔Individual, Deactivate. Người tạo không tự duyệt.
8. **Nạp dữ liệu ban đầu:** maker nạp từ template; lịch sử ghi nguồn `Initial import` kèm tên file và thời điểm. Chủ dự án hoặc PE Leader ký xác nhận cả file. Sau go-live, mọi thay đổi chỉ qua web form.
9. **Số giá trị đo** của một IPQC Content cho mỗi Side = Piece quantity × Measurement points per piece.

### 6.2 Measurement Order [Chốt #7]

- **Tuỳ chọn.** Một IPQC Spec có 0..n Measurement Order. IPQC Content không thuộc Measurement Order nào là Measurement Step độc lập, không có Step No.
- **Người khai:** Role của Lab. Không cần phê duyệt; có lịch sử và Lý do; chỉ áp dụng cho Request tạo sau.
- IPQC Content mới được duyệt là bước độc lập, không tự vào Measurement Order.
- IPQC Content bị Deactivate tự rời Measurement Order; các Step No sau dồn lên.

### 6.3 Nhập Process Sequence [Chốt #2]

- **Cài đặt toàn hệ thống:** chỉ scan, hoặc scan + nhập tay. Chỉ Role Admin chỉnh. **[khác demo]** Demo chọn Process Sequence từ danh sách.
- **Từ chối khi:**
  - sai format (không đủ 4 chữ số); hoặc
  - Process Sequence không có trong Route của Item code (hàng sản xuất) hay trong Item code (hàng test).

---

## 7. Luồng nghiệp vụ

### 7.1 Tổng quan

```mermaid
flowchart LR
    A["PR tạo Request<br/>(REQ-18–21)"] --> B["In phiếu QR A5<br/>(REQ-22)"]
    B --> C["Mang mẫu tới<br/>Laboratory Location (REQ-23)"]
    C --> D["Lab scan nhận mẫu<br/>(REQ-25–26)"]
    D --> E["Xếp mẫu lên giá<br/>(REQ-27)"]
    E --> F["Service: scan Request No<br/>+ mã nhân viên (REQ-28–29)"]
    F --> G["Đo, đặt file vào folder<br/>(REQ-30–31)"]
    G --> H["Đọc tệp → Measurement Attempt<br/>→ Judgement (REQ-32–33)"]
    H -->|NG| I{"Đo lại hay<br/>Chốt NG?"}
    I -->|Đo lại| G
    I -->|Chốt NG| J["Step Done NG<br/>→ Abnormal (REQ-36)"]
    H -->|OK| K["Step Done OK"]
    H --> L["Copy file lên server<br/>(REQ-34)"]
```

### 7.2 Tạo Request (REQ-18–22)

#### 7.2.1 Trình tự nhập [Chốt #2]

1. **Machine ID:** bắt buộc scan hoặc nhập. Hệ thống kiểm tra máy tồn tại và thuộc đúng Factory. Machine ID chỉ dùng để truy vết và lọc báo cáo/SPC. **Không kiểm tra** Process Sequence có khớp với Production Machine không, vì một máy chạy được nhiều Production Process.
2. **Indication number:** scan hoặc nhập (mục 5.4). Hệ thống tự hiển thị Item name, Item code, Lot / Split lot, Build, Build Type.
3. **Process Sequence:** scan mã vạch 4 chữ số trên Traveller ticket (mục 6.3).
4. **Kiểm tra Request trùng** (mục 7.2.2).
5. **Hiển thị nội dung đo:**
   - Unit cần mang lên.
   - Danh sách IPQC Content, gồm Step No, Equipment type, Side A/B, Piece quantity theo Build Type, Specification Limit.
6. **Lưu** → sinh Request No. Request ở Status `Requested`.

#### 7.2.2 Request trùng (cùng Indication number + Process Sequence) [Chốt #2, #6]

| Request trước | Xử lý |
|---|---|
| `Requested` hoặc `Processing` (kể cả khi đã có bước NG) | Từ chối tạo |
| `Completed`, Judgement OK | Cảnh báo, bắt nhập lý do lấy mẫu lại, vẫn cho tạo |
| `Completed`, Judgement NG | Cho tạo, không cảnh báo; liên kết với Request NG trước đó |
| `Cancelled` | Không tính |

- Chỉ so đúng Indication number. Split lot tính riêng: `00094-02` không bị cảnh báo vì `00094` đã OK.
- **Khác maker, chưa rõ bản nào đúng** [Maker, G-01, G-18]: KB tháng 10 chặn theo Stage + Indi Number + Sequence; HDSD Website tháng 11 ghi tổ hợp **Mã máy + Indi Number chỉ tạo 1 lần, huỷ rồi mới tạo lại**, tức không có nhánh "cảnh báo, nhập lý do lấy mẫu lại". Cần maker xác nhận hệ thống đang chạy.
- Màn hình vẫn hiển thị kết quả của Lot và các Split lot cha để tham khảo.

#### 7.2.3 Điều kiện từ chối tạo Request

| Điều kiện | Trạng thái |
|---|---|
| Indication number, Process Sequence hoặc Machine ID không hợp lệ | [Chốt #2] |
| Trùng Request chưa có kết quả | [Chốt #2, #6] |
| Bước đầu tiên không có Laboratory Location nào bật nhận mẫu và có Equipment đúng Equipment type | [Chốt #6] |
| Build chưa được gán Build Type | [Đề xuất #8 Q7] |
| Request No trong ngày vượt 9999 | [Đề xuất #8 Q6] |

#### 7.2.4 Dữ liệu cố định lúc tạo [Chốt #7]

| Lấy lúc tạo Request (cố định) | Lấy lúc phán định |
|---|---|
| Danh sách IPQC Content, Measurement Order, Unit, Lead time / Deadline, Side, Piece quantity, Measurement points per piece, Route | Specification Limit, Control Limit: bản mới nhất **đã duyệt**, chép vào Measurement Attempt |

#### 7.2.5 IPQC Spec Not set [Chốt #7]

- Vẫn cho tạo Request; cảnh báo PR Operator lúc tạo.
- Lab vẫn nhận mẫu, ghi ở cấp Request (ai, lúc nào, Location nào), cảnh báo lúc nhận; được đưa mẫu lên giá.
- Service **không nhận** Request để đo cho tới khi IPQC Spec được duyệt.
- Khi Spec được duyệt, Measurement Step được sinh: bước cùng Location với nơi đã nhận bắt đầu ở `Received`, khác Location thì `Awaiting receipt`.
- Notify PE: mỗi khoá IPQC Spec Not set chỉ có **một** thông báo đang mở, kèm bộ đếm "N Request đang chờ"; tự đóng khi Spec được duyệt.

#### 7.2.6 Đang chờ chốt ở ticket Quy tắc tạo Request [Đề xuất #8]

| # | Chủ đề | Khuyến nghị hiện tại |
|---|---|---|
| Q2 | Người tạo | Lấy từ tài khoản đăng nhập; không có tài khoản dùng chung; không nhập tay mã nhân viên. Demo ghi `00000` |
| Q3 | Deadline | [Glossary] **Deadline** là mốc cam kết, tính trọn vòng từ phía sản xuất (chuyển mẫu, chờ Equipment, đo), đã đặt thì **không trôi theo hàng chờ**; khác **Estimated completion** (dự kiến theo hàng chờ thực tế, chỉ tham khảo, không sinh cờ). Deadline = thời điểm **lưu** Request + Lead time. Lead time là số nguyên phút > 0, bắt buộc trong IPQC Spec, tính theo lịch 24/7. **[khác demo]** Demo lấy mốc lúc chọn Sequence |
| Q4 | Cấp Deadline / Overdue | Chỉ cấp Request; Measurement Step không có Deadline |
| Q5 | Deadline khi Spec Not set | Để trống; khi Spec được duyệt thì Deadline = thời điểm duyệt + Lead time |
| Q6 | Bộ đếm Request No | Một bộ đếm toàn hệ thống; ngày theo giờ Việt Nam (UTC+7); reset 00:00 |
| Q7 | Build Type thiếu | Từ chối tạo |
| Q8 | Sửa Request | Không sửa được; sai thì Huỷ rồi tạo lại. Comment tuỳ chọn, ≤ 500 ký tự, chỉ nhập lúc tạo |
| Q9 | Phiếu A5 | Một phiếu cho mỗi Request; QR chỉ mã hoá Request No. Phiếu ghi Request No, Production Process, Machine ID, Indication number, Item code, Process Sequence, Unit, Created date, người tạo, Deadline, Comment. Nhãn trường in song ngữ VI/EN; in lại không giới hạn, có ghi lịch sử. **[khác requirement]** REQ-22 thiếu Indication number, Process Sequence, Deadline |
| Q10 | Tạo liên tiếp | Mỗi lần lưu tạo một Request; form giữ Machine ID |
| Q11–Q13 | **Ad-hoc Request** (đo bổ sung, tiêu chuẩn đặc biệt) [Glossary] | Một loại Request riêng, tạo trực tiếp tại Lab:<br>• Không áp IPQC Spec; người tạo tự chọn IPQC Content, Piece quantity, Side, Specification Limit (tuỳ chọn), điều kiện đo.<br>• Machine ID và Indication number tuỳ chọn.<br>• Dùng chung bộ đếm và state machine.<br>• Quyền cấp qua Role; bắt buộc lý do; không áp rule Request trùng.<br>• Không vào SPC, không tính Control Limit, không sinh Abnormal.<br>• Chỉ có Judgement khi đã nhập Specification Limit |
| — | Factory của Request | Câu từ ticket thuật ngữ #2, chưa hỏi. Khả năng: lấy Factory của Production Machine |

### 7.3 State machine [Chốt #6]

Có **ba trục độc lập**:
- **Status:** tiến độ, có ở Request và Measurement Step.
- **Judgement:** OK / NG.
- **Overdue:** cờ, không phải Status. **[khác demo]** Demo có trạng thái "Quá hạn".

#### 7.3.1 Status của Measurement Step

| Status | Vào khi |
|---|---|
| `Not started` | Tạo Request, trừ bước đầu |
| `Awaiting receipt` | Tạo Request (bước đầu); hoặc bước trước `Done` và bước này ở Location khác |
| `Received` | Scan Request No tại Location (REQ-26) |
| `On rack` | Scan Position khi đặt mẫu lên giá; hoặc bước trước `Done` ở cùng Location (giữ Position) |
| `Measuring` | Scan Request No + mã nhân viên trên Service (REQ-29) |
| `Done` | Attempt OK; hoặc Chốt NG |

- Status chỉ đi tiến.
- Trong một Measurement Order, bước n+1 chỉ bắt đầu khi bước n `Done`.
- Service chỉ hiện Request có bước hiện tại dùng đúng Equipment type của máy.
- **Làm mới** trên Service: chỉ khi bước chưa có Attempt nào; phải xác nhận; đưa `Measuring` → `On rack`.

> **[Mở #20]** Quy tắc cho Measurement Step **độc lập** (ngoài Measurement Order) và việc chia mẫu song song nhiều Equipment theo Sample ID chưa chốt. Cách hiểu "bước đầu tiên" ở bảng trên áp dụng cho chuỗi trong Measurement Order.

#### 7.3.2 Status của Request

| Status | Điều kiện |
|---|---|
| `Requested` | Chưa bước nào được nhận |
| `Processing` | Từ lúc bước đầu được nhận tới trước khi bước cuối `Done` |
| `Completed` | Mọi bước `Done`, hệ thống tự chuyển |
| `Cancelled` | Bị huỷ |

- Request không đi lùi.
- **[khác requirement]** Bỏ `Delayed` khỏi danh sách Status (REQ-17); Overdue là cờ.
- Màn LAB (REQ-24) hiện Status + bước hiện tại, ví dụ `Processing · Step 2/3 · On rack @ F5 – 1st Floor – Etching`.

**Huỷ Request:**
- Chỉ khi chưa bước nào tới `Measuring`.
- Quyền huỷ cấp qua Role; bắt buộc lý do.
- **[khác demo]** Demo (KB tháng 10) cho huỷ khi đã quá hạn. HDSD Website tháng 11 ghi chỉ huỷ được khi Request ở `Đã yêu cầu` [Maker, G-18]: hai tài liệu maker mâu thuẫn nhau; spec giữ quy tắc đã chốt ở #6.

#### 7.3.3 Ví dụ

Request có S1, S2 (VHX, QA Lab) và S3 (Laser Microscope, Etching), cùng một Measurement Order:

| # | Sự kiện | S1 | S2 | S3 | Request | Judgement Request |
|---|---|---|---|---|---|---|
| 1 | Tạo | Awaiting receipt | Not started | Not started | Requested | – |
| 2 | QA Lab nhận, đặt giá | On rack | Not started | Not started | Processing | – |
| 3 | S1 Attempt 1 OK | Done (OK) | On rack | Not started | Processing | – |
| 4 | S2 Attempt 1 NG | Done (OK) | Measuring | Not started | Processing | – |
| 5 | S2 Attempt 2 NG, Chốt NG | Done (OK) | Done (NG) | Awaiting receipt | Processing | NG |
| 6 | Etching nhận, S3 Attempt 1 OK | Done (OK) | Done (NG) | Done (OK) | Completed | NG |

### 7.4 Nhận mẫu và giá (REQ-24–27)

- **Laboratory Location của bước không cố định lúc tạo Request.** Location nào bật nhận mẫu và có Equipment đúng Equipment type của bước hiện tại thì nhận được. Location tắt nhận mẫu thì không scan nhận được. [Chốt #6]
- Quyền nhận mẫu tại Location cấp qua Role. [Chốt #2]
- Đổi Laboratory Location giữa hai bước thì phải nhận mẫu lại. [Chốt #6]
- **Phân bổ Rack/Layer/Position [Mở #9]**, gồm:
  - tiêu chí chọn giá;
  - "max Qty = 10" là số mẫu hay số Request;
  - một Request chiếm mấy Position;
  - lúc giải phóng Position;
  - xử lý khi hết chỗ;
  - chọn tay;
  - các bổ sung ngày 2026-10-31: tên giá, xếp FIFO, sắp xếp lại giá, layout theo loại hàng / kích cỡ.
- **Bằng chứng từ maker, không phải yêu cầu** [Maker, G-14, G-15]: nhận mẫu thành công khi (1) Rack nhận Stage của Request, (2) Rack nhận loại mẫu, (3) còn Position trống, (4) đúng phòng ban; hệ thống gợi ý Position; **không hoàn tác được** việc nhận mẫu; sức chứa mỗi Position đếm theo **Request** (không theo số mẫu); Request có Mức ưu tiên 3 cấp (Thấp, Trung bình, Cao), đổi được sau khi nhận mẫu. Hồ sơ chưa có thuật ngữ "Mức ưu tiên"; có giữ hay không: [Mở #9].

### 7.5 Đo trên Service (REQ-28–35)

| Chủ đề | Quy tắc | Trạng thái |
|---|---|---|
| Header | Trạng thái kết nối DB và đường dẫn file; xanh = Connected, đỏ = Disconnected; cảnh báo khi mất kết nối | [Nguồn REQ-28] |
| Danh sách chờ | Request có bước hiện tại đúng Equipment type của máy; tự cập nhật; cột Request No, Machine ID, Production Process, Indication number, Item name, Deadline, số Attempt, Status | [Nguồn REQ-28], [Chốt #6] |
| Bắt đầu đo | Scan Request No rồi scan mã nhân viên → bước `Measuring` | [Nguồn REQ-29], [Chốt #6] |
| Spec Not set | Từ chối nhận đo, hiển thị lý do theo ngôn ngữ đã chọn | [Chốt #7] |
| Folder local | Tự tạo folder tạm theo Request; tải template nếu có; báo lỗi nếu không có quyền | [Nguồn REQ-30] |
| Đọc tệp | Nút sáng khi đủ file; đọc theo Result File Mapping của Equipment model × IPQC Content. Mẫu thật cho thấy đơn vị đọc là (nội dung × pcs), không phải một file, và cần thêm năng lực R1–R9 (mục 7.5.1) | [Nguồn REQ-32], [Chốt #2]; mở rộng [Mở #3] |
| Đọc hợp lệ | Tạo **Measurement Attempt** n; lưu thời gian, Operator ID, Equipment, dữ liệu, Judgement và bản chụp limit | [Chốt #6, #7] |
| Đọc lỗi | Ghi lỗi + nguyên nhân; **không** tạo Attempt, **không** có Judgement; bước vẫn `Measuring`. **[khác requirement]** REQ-33 coi Error là một kết quả đánh giá | [Chốt #6] |
| Model không được phép | IPQC Content có danh sách Equipment model được phép thì từ chối kết quả từ model ngoài danh sách | [Chốt #2] |
| Attempt NG | Operator chọn **Đo lại** (Attempt mới) hoặc **Chốt NG** (bước `Done`, NG). Màn hình hiện "Attempt n: NG" | [Chốt #6] |
| Max attempts | Theo Equipment model, mặc định 3. Nếu các Attempt dùng Equipment khác model thì áp giới hạn của model ở Attempt mới nhất. Đạt giới hạn mà vẫn NG → bắt buộc Chốt NG | [Chốt #6] |
| Một file, nhiều bước | Một lần Đọc tệp hoàn tất được nhiều bước **liên tiếp** nếu cùng Equipment type và cùng Equipment; mỗi bước có Attempt và Judgement riêng | [Chốt #6] |
| NG không dừng chuỗi | Các bước còn lại vẫn đo | [Chốt #6] |
| Copy lên server | Sau Đọc tệp, chuyển file sang Local `...\YYYY\YYYY-MM\YYYY-MM-DD\Request No` và Server `...\YYYY\YYYY-MM\<Production Process>\<Item name>\<Item code>\<Item code>_<Lot>_<Machine ID>_<OP tạo>\<Equipment type>\<Datetime>_<OP đo>` | [Nguồn REQ-34]; giữ nguyên hay không [Mở #13] |
| Lịch sử tại máy | Mọi Attempt tại Equipment, lọc from/to, có đường dẫn file và event log | [Nguồn REQ-35] |
| Calibration gate | Chặn đo khi thiết bị chưa calibration OK? Nguồn trạng thái? Maker: Equipment có **Hạn sử dụng (Calib Date)** bắt buộc nhập, hết hạn thì chặn đo [Maker, G-12]; test case chỉ kiểm bắt buộc nhập, chưa kiểm hành vi chặn (G-28) | [Mở #12] |
| Định dạng logfile | VHX: CSV 1 pcs/file; Laser Microscope; Mitutoyo; T-King; Nikon; Roughness; Stiffener. Đợt 3 đã có mẫu thô cho VHX, Laser, T-King, Roughness, Nikon, Stiffener; chưa có Mitutoyo, Force Gauge (file thô), Peeling, SEM, Impedance, XRF | [Chốt #3] đã đóng nhưng **cần mở lại** vì mẫu thật vượt định nghĩa (mục 7.5.1); mẫu còn thiếu [Mở #17] |
| Đo lại sau Attempt OK | Spec Rev01 chỉ nêu `Đo lại` / `Chốt NG` sau Attempt NG, chưa cấm tường minh đo lại sau Attempt OK. Maker cho hỏi xác nhận đo lại cả Request đã đo thành công, giới hạn bởi số lần cài đặt [Maker, G-03] | [Đề xuất]: cấm; cần chốt (chưa có ticket) |
| Định danh người đo | Attempt lưu Operator ID. Maker chỉ **scan mã nhân viên**, không mật khẩu hay xác thực [Maker, G-04]. Yêu cầu xác thực và tự đăng xuất sau mỗi Measurement Step đang là đề xuất | [Mở #10] |
| Trường nhập tay đi kèm phép đo | Báo cáo thật có trường nhập tay: lỗi bất thường Y/N, mode lỗi, kiểm tra smear Y/N (quyết định có tính Taper hay không), kích thước Stiffener, người đo, "Chuẩn" theo WI, double check của trưởng ca [Mẫu, G-37] | [Mở] chưa có ticket |
| Jig, chương trình đo | Scan mã jig, tên chương trình đo | [Fog] |

#### 7.5.1 Result File Mapping: bằng chứng từ mẫu logfile thật [Mẫu]

Nguồn: [`LogfileSampleAnalysis_VI_20261128_Rev01.md`](../research/LogfileSampleAnalysis_VI_20261128_Rev01.md). Mỗi thiết bị chỉ có **một** bộ mẫu (một lot, một lần đo), nên chưa chứng minh được tính tổng quát.

| Thiết bị | Đơn vị file / dòng | Cách biết mẫu nào | Kiểm chứng |
|---|---|---|---|
| VHX | Một pcs một file `n.csv`; BVH lấy từ `NBS\DK` và `NBS\DODAY`, ô theo **vị trí dòng** (C6, C7…) | Tên file = số pcs | 6/6 mẫu khớp |
| Laser Microscope | 72 dòng = 6 nhóm điểm × 12 pcs, hai file (Profile, Plane); **dấu phẩy thập phân**; không có nhóm `B4` | Nhãn dòng `B<điểm>-<pcs>` | Mapping chưa kiểm chứng (raw và template khác lot) |
| T-King | Một dòng = một lần quét, 12 giá trị = 3 nhóm × (X1, Y1, X2, Y2) | Không có; theo thứ tự (K–N, G–J, C–F) | 6/6 dòng khớp |
| Roughness | Một dòng = một điểm đo; mỗi pcs chiếm 6 dòng liên tiếp (form 6 điểm) | Chỉ số chạy; nhãn điểm nằm ở báo cáo | Chưa kiểm chứng |
| Nikon | Một dòng = một nội dung (47 dòng, 16 pcs); chỉ cần 4 nhãn (`FAI24`, `FAI25`, `FAI53-1`, `FAI53-2`) | Nhãn dòng, cột `1…16` | Chưa kiểm chứng (template trống) |
| Stiffener | Một dòng = một pcs; cột `Maxamplitude`, `Natural Frequency` | Cột `SN` | 32/32 theo dòng; theo SN chỉ 26/32 |

**Kết luận cho spec:** định nghĩa Result File Mapping của GLOSSARY ("vị trí ô, hàng, cột, chiều lấy dữ liệu") không đủ. Năng lực cần có, **đề xuất của người phân tích, chờ quyết định ở #3 (cần mở lại) và #13**:

| # | Năng lực | Mẫu chứng minh |
|---|---|---|
| R1 | Chọn giá trị theo (thư mục hoặc mẫu tên file, sheet, ô); tên file có thể mang số pcs | VHX |
| R2 | Gán pcs theo file, dòng, cột, nhãn hoặc khối bước nhảy | VHX, Stiffener, Nikon, Laser, Roughness |
| R3 | Đổi hình dạng: một dòng nhiều nhóm thành nhiều pcs theo thứ tự khai báo | T-King |
| R4 | **Giá trị dẫn xuất bằng công thức** từ nội dung khác (Taper = Bottom/Top; Base Cu = Total Cu − Minimum plated Cu; Etching factor). Công thức Base Cu và Etching factor chưa có tài liệu nào mô tả | VHX, Laser |
| R5 | Khoá theo định danh mẫu trong file (`SN`); phát hiện thứ tự lệch thứ tự dự kiến và cảnh báo | Stiffener |
| R6 | Bỏ qua dòng, cột, file không khai báo | Nikon (4/47), VHX `PTH/DK` |
| R7 | Khai báo mã hoá, dấu thập phân, định dạng ngày theo từng mapping (ISO-8859-1; `"10,243"`; ba kiểu ngày giờ khác nhau) | VHX, Laser, Stiffener |
| R8 | Nội dung không đo để trống (không phải 0) và không vào Judgement | VHX (`-`) |
| R9 | Dung sai nằm trong file thì **không phán định**; nếu khác IPQC Spec thì cảnh báo (cần quyết định) | Nikon |

**Điểm cần quyết định**, mỗi điểm đều xung đột hoặc chưa có trong spec:
1. **Dung sai trong file thô** (Nikon `Nom.`, `UpperTol.`, `LowerTol.`; Roughness USL/LSL trong template, mâu thuẫn Sq 0.425 và 0.75) so với nguyên tắc **IPQC Spec là nguồn phán định duy nhất, lấy bản mới nhất lúc phán định** [Chốt #7]. Theo chính dung sai trong log Nikon có 3 giá trị ngoài chuẩn. [Mở, G-36]
2. **Báo cáo Stiffener gán số mẫu theo thứ tự dòng, không theo SN**: 6 mẫu (13, 14, 16, 17, 22, 23) mang số mẫu sai [Mẫu, G-35]. Liên quan truy vết theo Sample ID [Mở #20].
3. **File thô không mang Request, Item, Lot, Equipment hay Operator** ngoài tên file và thư mục [Mẫu, G-38]. Việc gắn dữ liệu với Request dựa vào folder do Service tạo (REQ-30); cần xác nhận tên file và thư mục đủ làm khoá.
4. **Danh mục LogFile type**: 4 giá trị của hồ sơ không bao quát 6 dạng cấu trúc đã thấy, maker có 8 [Maker, G-30]. [Mở #3]
5. Khoá Result File Mapping: hồ sơ là Equipment model × IPQC Content; maker nói cấu hình theo **Item code** với Nikon và SEM [Maker, G-08]. [Mở #3]

### 7.6 Judgement và SPC

#### 7.6.1 Judgement [Chốt #6, #11]

| Cấp | Quy tắc |
|---|---|
| Measured value | NG khi nằm ngoài Specification Limit của Side đó |
| Measurement Attempt | NG khi có ít nhất một giá trị NG, ở bất kỳ Side nào |
| Measurement Step | Có Judgement khi `Done`; lấy Judgement của Attempt cuối |
| Request | **NG** ngay khi có một bước `Done` NG và không đổi lại. **OK** chỉ khi `Completed` và mọi bước OK |

- Không có Judgement riêng theo Side; Abnormal ghi rõ Side NG.
- Bước đã `Done` giữ nguyên Judgement khi IPQC Spec đổi. Không có chức năng phán định lại.

#### 7.6.2 SPC

- X̄ = trung bình mọi giá trị đo của một Request cho một IPQC Content, theo từng Side. R = max − min. Biểu đồ R cho phép bỏ trống LCL. Center line là giá trị trung tâm thống kê, không phải mục tiêu. [Chốt #2]
- Khi bước `Done` và IPQC Content có Control Limit, hệ thống đánh giá **mọi** SPC rule trên Attempt cuối, riêng từng Side. Mỗi rule vi phạm tạo một **SPC Violation**, luôn được ghi. [Chốt #11]
- Rule đã chốt: **X̄ hoặc R vượt UCL/LCL** (trùng Rule 1 của tài liệu `OPC-PE-FPC1-0003`, mục 7.6.3).
- Danh sách rule đầy đủ và khoá gom chuỗi điểm: [Mở #19]. **Rev02:** tài liệu SPC đã cung cấp định nghĩa đầy đủ Rule 1–5 (mục 7.6.3); còn thiếu quyết định về khoá gom chuỗi điểm.
- Tự tính Control Limit (thời điểm tính, công thức, số mẫu tối thiểu, gộp dữ liệu): [Mở #21]. **Rev02:** tài liệu SPC cho công thức và quy tắc dữ liệu (mục 7.6.3) làm đầu vào.
- Biểu đồ SPC (REQ-37): [Fog].
- Maker đã có màn chọn một hoặc nhiều SPC Rule với chú giải từng Rule, mặc định Rule 1 [Maker, G-21]; chưa thấy định nghĩa Rule 1–8 và việc đánh giá.

#### 7.6.3 Quy định SPC theo tài liệu `OPC-PE-FPC1-0003` Rev.002 [Nguồn SPC]

Nguồn: [`docs/source/spc/`](../source/spc/README.md). **Đây là quy định đang áp dụng ở sản xuất, chưa phải quyết định của hệ thống này.** Tài liệu viết cho Process Engineering và bao gồm cả hạng mục ngoài phép đo của LAB (nồng độ hoá chất, tỷ lệ lỗi AOI/E-check). **Giả định:** chủ dự án chỉ định tài liệu làm nguồn để quản lý SPC cho các nội dung đo của LAB, nên chỉ phần liên quan tới IPQC Content mới đưa vào thiết kế; hạng mục khác ghi lại để quyết định có đưa vào phạm vi hay không [Mở #19].

**(a) Loại đồ thị theo tham số**

| Tham số | Trend chart | I-MR | X-bar & R | P-chart | Rule |
|---|---|---|---|---|---|
| Nồng độ hoá chất | ○ | ○ | | | Trend chart: Rule 5; SPC: Rule 1, 2, 3, 4 |
| Nhiệt độ | ○ | | | | Rule 5 |
| Độ bụi (particle count) | | ○ | | | Rule 1, 2, 3, 4 |
| Chất lượng trong công đoạn (IPQC) | | | ○ | | Rule 1, 2, 3, 4 |
| Tỷ lệ lỗi trong công đoạn | | | | ○ | Rule 1, 3 |

**(b) Công thức**

| Tham số | Công thức | Ghi chú |
|---|---|---|
| T (Target), a (dung sai) | Lấy từ spec khách hàng hoặc nhà cung cấp | |
| USL / LSL | USL = T + a; LSL = T − a | `2(EN)` ghi nhầm LSL thành `USL = T − a` |
| UCL / LCL (I-MR, X-bar R) | UCL = X̄ + 3σ; LCL = X̄ − 3σ | X̄ là trung bình giá trị thực tế, σ là sigma giá trị thực tế |
| R | I-MR: R = Data 2 − Data 1 (hai lần liên tiếp). X-bar R: R = max − min trong cùng nhóm | |
| UCL P-chart | UCL = X̄ + 3σ; không có LCL | |
| Chọn loại đồ thị theo năng lực công đoạn | **Cpk ≥ 1.33 → SPC chart; Cpk < 1.33 → Trend chart** | Danh sách Cpk: Attach 7 |

**(c) Rule**

| Rule | Điều kiện | Áp dụng | Xử lý theo tài liệu |
|---|---|---|---|
| 1 | Một điểm ngoài UCL/LCL | SPC | OCAP (mục 8 của tài liệu) |
| 2 | 9 điểm liên tiếp cùng một phía center line | SPC | OCAP. Chart có cả UCL và LCL: xét cả hai phía; chỉ có UCL: chỉ phía trên; chỉ có LCL: chỉ phía dưới |
| 3 | 6 điểm liên tiếp tăng hoặc giảm đều | SPC | OCAP. Cùng ba trường hợp một/hai phía như Rule 2 |
| 4 | 14 điểm liên tiếp lên xuống xen kẽ | SPC | OCAP |
| 5 | Một điểm ngoài UL/LL (spec) | Trend chart | Dừng sản xuất, họp Shutdown để tìm nguyên nhân và xử lý hàng |

- **Cấu hình theo tham số:** Attach 15 liệt kê 217 dòng (process, Machine ID, tank, hoá chất, đơn vị, tần suất, rule cho I chart và MR chart). Đếm từ bản chuyển đổi: 123 dòng I và MR đều Rule 1–4; 63 dòng I chart chỉ Rule 1 (hoá chất tăng hoặc giảm đều theo bản chất) và MR chart Rule 1–4; 3 dòng cả hai chỉ Rule 1; 12 dòng Trend chart Rule 5; 13 dòng `NA`; 3 dòng trống. Cột `Control` ghi hoá chất cần quản lý cả LCL và UCL.
- **Ngoại lệ không tính vi phạm:** hoá chất đang điều chỉnh nồng độ (sau pha mới, bảo trì, trước khi bắt đầu làm việc: chỉ ghi lại, không đưa lên chart); nồng độ Cu sau pha mới cho soft etching.
- **Dữ liệu tính UCL/LCL/σ:** dữ liệu tháng trước hoặc **tối thiểu 30 điểm gần nhất**, loại outlier. Hàng NPI dùng dữ liệu của item MP có cùng design. P-chart: lấy cả tháng trước, tối thiểu **25 lot**, loại giá trị > Q3 + 1.5 × IQR (Attach 11).
- **Tần suất:** Trend chart review hằng ngày, renew hằng năm; SPC renew UCL hằng tháng. Lịch cập nhật phải hoàn tất trước ngày hết hạn 5 ngày (Attach 5). Mỗi lần đổi giới hạn có form Hiện tại / Thay đổi, ba chữ ký chuẩn bị, kiểm tra, phê duyệt (Attach 4).
- **OCAP** (mục 8 của tài liệu, DRI theo từng bước là PR hoặc System):

| Nhánh | Hành động theo flowchart |
|---|---|
| Rule 1 (ngoài giới hạn) | Hàng: tiếp tục chạy, khoá chuyển các lot bị ảnh hưởng ở công đoạn an toàn gần nhất; khoá input WCS và lập abnormal report; điều chỉnh nồng độ hoá chất cho tới khi trong giới hạn; điều tra 4M; Manager PR/PE/QA duyệt abnormal report rồi mới mở khoá lot |
| Rule 2, 3, 4 | Tiếp tục chạy; ghi lại hành động và điều tra 4M trên checklist (flowchart ghi -013, danh sách attach ghi -012: xem (e) mục 6); Manager PR/PE/QA xem xét và đóng |
| IPQC và P-chart | Rule 1 vi phạm: khoá chuyển lot vi phạm, điều tra theo OCAP, lập FACA (Attach 13); Rule 2–4: tiếp tục chạy, ghi kết quả điều tra vào checklist (Attach 12). Rule 1: mở khoá và đóng; Rule 2–4: đóng |

  Flowchart là shape trong Excel; chữ đã trích ở [`03-ocap-flowcharts.md`](../source/spc/03-ocap-flowcharts.md), **mũi tên nối chưa được trích**, nên bảng trên là diễn giải từ chữ, cần đối chiếu với file gốc.

**(d) Ánh xạ sang hệ thống** (đề xuất của người soạn spec, chưa chốt)

| Khái niệm tài liệu | Khái niệm hệ thống | Nhận xét |
|---|---|---|
| X̄ của một Request cho một IPQC Content, theo Side | Điểm trên X chart (đã chốt [Chốt #2]) | Khớp "Xbar-R, R = max − min trong cùng nhóm" |
| R, MR | R của Request; hoặc MR giữa hai Request liên tiếp | Hệ thống hiện chỉ định nghĩa R trong Request. MR giữa hai lần đo liên tiếp (I-MR) **chưa có** trong glossary |
| USL/LSL, UL/LL, Rule 5 | Specification Limit, Judgement NG (**Spec NG**) | Rule 5 trùng Spec NG; việc "dừng sản xuất, họp Shutdown" nằm ngoài hệ thống |
| UCL/CL/LCL | Control Limit | Công thức X̄ ± 3σ là đầu vào cho [Mở #21] |
| Rule 1 | SPC rule "X̄ hoặc R vượt UCL/LCL" | Đã chốt [Chốt #11] |
| Rule 2, 3, 4 | Cần chuỗi điểm | Cần khoá gom chuỗi: IPQC Content × Side × (Production Machine? Item code? Item name?). Tài liệu gom theo máy / tank / hoá chất. [Mở #19] |
| Chọn SPC hay Trend chart theo Cpk | Chế độ kiểm soát của IPQC Content | Cần nơi lưu Cpk hoặc cờ chế độ; hồ sơ chưa có. [Mở #19, #21] |
| Chọn rule theo tham số (Attach 15) | "SPC Rule: tích chọn rule quản lý cho nội dung IPQC Content" (REQ-14) | Khớp REQ-14; maker đã có màn chọn rule với mặc định Rule 1 |
| Maverick lot, lock WCS, FACA, checklist điều tra | Xử lý hàng sau Abnormal | **Ngoài phạm vi** [Chốt #11, mục 2.2]; không mô hình hoá |
| Rule 1 sinh abnormal report; Rule 2–4 chỉ ghi và hành động | SPC Violation luôn ghi; Abnormal chỉ khi khớp dòng `Bật` của Abnormal Setting (mục 7.7.2) | Cần quyết định mặc định cho từng Rule |

**(e) Điểm chưa rõ hoặc không nhất quán trong tài liệu nguồn** (xem thêm [`docs/source/spc/README.md`](../source/spc/README.md))
1. **EN và VN lệch nhau** dù cùng Rev.002: `2VN` còn Adjust UL/LL = X̄ ± 2σ và ghi Rule 2, 3 "không cần dừng hàng hay dây chuyền"; `2(EN)` không còn dòng Adjust UL/LL. `His EN` chỉ ghi bỏ **Adjust LL** (Rev 16, 2020-04-03), không có dòng nào ghi bỏ Adjust UL. Cần PE xác nhận bản nào có hiệu lực.
2. **σ** không nói rõ ước lượng bằng độ lệch chuẩn mẫu hay MR̄/1.128; với X-bar R cũng không nói σ của X̄ hay của giá trị riêng. UCL/LCL phụ thuộc trực tiếp vào điểm này.
3. **UCL của R/MR chart:** có một dòng không nhãn `UCL = X + 3σ` đặt dưới dòng R; không có công thức riêng cho R chart.
4. "Loại outlier": chỉ P-chart có ngưỡng (Q3 + 1.5 × IQR). Với I-MR và X-bar R tài liệu không nêu ngưỡng.
5. Lỗi chép ở `2(EN)`: dòng LSL ghi `USL = T − a`.
6. Flowchart OCAP hoá chất ghi "Issue record checklist OPC-PE-FPC1-0003-**013**", trong khi danh sách attach ghi checklist điều tra vi phạm SPC là **012** và 013 là FACA Report. Chưa rõ nhầm số hay nhầm tên.
7. `His EN` Rev 26 (2025-03-25) ghi UCL/LCL **có thể nằm ngoài UL/LL**: hệ thống không được ép Control Limit nằm trong Specification Limit khi nhập.
8. `His EN` Rev 31 (2026-04-29) ghi bỏ Cpk cho hoá chất vì Trend chart không kiểm soát Cpk. Nhưng quy tắc "Cpk ≥ 1.33 dùng SPC" vẫn nằm ở mục 7.1: cần xác nhận quy tắc này áp dụng cho tham số nào.

### 7.7 Abnormal (REQ-36) [Chốt #11]

#### 7.7.1 Phát sinh

- **Mốc:** Measurement Step `Done` với NG (Chốt NG, hoặc bị buộc Chốt NG khi đạt Max attempts). Không phát sinh ở từng Attempt NG. Cách này gộp phương án 2 và 3 của REQ-36.
- **Tối đa một Abnormal** cho mỗi Measurement Step; gửi ngay khi bước `Done`, không chờ Request `Completed`.
- **Abnormal reason:** `Spec NG`, `SPC: <rule>`, hoặc cả hai.
- SPC Violation chỉ sinh Abnormal khi khớp dòng `Bật` trong Abnormal Setting. **[khác requirement]** REQ-36 chỉ nói NG.

#### 7.7.2 Abnormal Setting

- **Đánh giá:** điều kiện trong một dòng kết hợp AND; giữa các dòng là OR; **`Tắt` thắng `Bật`**.
- **Mặc định:**
  - `Spec NG` luôn sinh Abnormal, trừ khi khớp dòng `Tắt` còn hiệu lực.
  - `SPC: Rule n` và `Attempt NG notify`: không có dòng `Bật` thì không sinh gì.
- **Ràng buộc:**
  - Dòng `Spec NG / Tắt` bắt buộc có "đến ngày".
  - Thay đổi không hồi tố.
  - Phê duyệt hai người, người phê duyệt ≠ người đề xuất.
  - Vòng đời dòng: `Chờ phê duyệt` → `Hiệu lực` / `Bị từ chối` → `Hết hạn`. Không xoá dòng.
- **Rủi ro chủ dự án đã chấp nhận:** hai người có thể tắt toàn bộ Abnormal do NG trong nhiều năm bằng một dòng.

#### 7.7.3 Vòng đời Abnormal

| Trạng thái | Vào khi |
|---|---|
| `Awaiting verification` | Tạo và không bị dòng `Tắt` chặn; hoặc được Release |
| `Suppressed` | Khớp dòng `Tắt` còn hiệu lực; không notify, không gửi |
| `Sent` | Leader Verify, CSV gửi thành công |
| `Send failed` | Gửi lỗi sau 3 lần tự gửi lại, cách nhau 5 phút **(ước lượng)** |
| `Rejected` | Leader Reject, bắt buộc lý do; không đổi Judgement NG |

#### 7.7.4 Notify, escalation, CSV

- **Notify:** danh sách trên hệ thống có số đếm trên menu, kèm email tới người có quyền Verify.
- **Escalation:** nhiều cấp; mỗi cấp gồm số giờ X tính từ lúc tạo Abnormal (giờ lịch 24/7) và người nhận theo Role. Dừng khi Verify hoặc Reject.
- **Gửi:** mỗi Abnormal là một file CSV, gửi qua **SFTP** tới Abnormal Report của Plus A. **[khác requirement]** REQ-03 ghi "FTP".
- **CSV template** cấu hình được: cột, dấu phân cách, encoding (mặc định UTF-8), mẫu tên file. Danh mục biến do hồ sơ bàn giao quy định cố định. Template có version; thay đổi template qua phê duyệt hai người.
- **Báo cáo:** đếm số Lot riêng biệt vi phạm Spec NG / SPC theo rule × IPQC Content × Production Machine × Item name × Item code; xuất CSV.

### 7.8 Theo dõi Request (REQ-17, REQ-24)

| Màn | Nội dung | Ghi chú |
|---|---|---|
| PR (REQ-17) | Thanh trạng thái `Requested` / `Processing` / `Completed` / `Cancelled` + bộ đếm Overdue; lọc Request No, Production Process, Machine ID, Indication number, Item name, Item code, Status, khoảng thời gian (1 ngày / 1 tuần / 1 tháng); Detail theo Measurement Step và Attempt | [Chốt #6] **[khác requirement]** bỏ `Delayed` |
| LAB (REQ-24) | Bộ đếm Received / Measuring / NG tính theo bước hiện tại và Judgement; lọc Uncompleted / Completed; cột Rack, Position, Deadline; Detail gồm IPQC Content, LL, LCL, AVG, UCL, UL, Judgement, Qty, giá trị từng pcs | [Chốt #6] |
| Hiển thị giới hạn | Mọi màn hình, báo cáo, Abnormal đọc limit từ bản chụp trong Measurement Attempt, không đọc IPQC Spec hiện tại | [Chốt #7] |
| Phạm vi dữ liệu theo người dùng | [Glossary] **Data Scope** theo hai chiều: Laboratory Location và Production Process. Chức năng nào áp Data Scope và cách kết hợp với Role: [Mở #10]. Maker gắn phạm vi theo **Phòng ban** (module "Cài đặt Phòng ban", "Phân quyền theo phòng ban") [Maker, G-13], trái với quyết định Department chỉ là thông tin [Chốt #2] | [Mở #10] |

---

## 8. Phân quyền [Mở #10]

**Đã chốt** [Chốt #2]:
- Quyền chỉ do Role quyết định. Admin tạo và tuỳ biến Role. Có Role Admin.
- Department và Job Level không quyết định quyền.

**Đã ghi vào glossary sau grilling (2026-11-17), ticket #10 chưa đóng** [Glossary]:
- **Role** là tập Permission; một người dùng có thể giữ **nhiều Role** và có mọi Permission của các Role đó cộng lại.
- **Role Admin** đi kèm hệ thống, không xoá và không bớt Permission được.
- **Permission** là thao tác có tên lấy từ danh mục cố định do hệ thống định nghĩa (xem, thêm, sửa, xoá một loại dữ liệu, hoặc thao tác nghiệp vụ như Huỷ Request, Chốt NG, Verify Abnormal). Chỉ cho phép, **không có Permission cấm**.
- **Data Scope** theo hai chiều: Laboratory Location và Production Process.

**Danh sách quyền đã phát sinh**, gom từ các ticket. Mỗi quyền cấp qua Role:

| Nhóm | Quyền |
|---|---|
| Hệ thống | Sửa Route suffix mapping; chế độ nhập Process Sequence; cấu hình SFTP; cấu hình escalation |
| IPQC Spec | Khai IPQC Spec; Phê duyệt IPQC Spec; Khai Measurement Order; cấu hình cờ scan Sample ID |
| Request | Tạo Request; Tạo Ad-hoc Request (đề xuất); Huỷ Request |
| Lab | Nhận mẫu tại Laboratory Location; Chốt NG; Sửa Max attempts của Equipment model |
| Abnormal | Verify / Reject / Release; Đề xuất / Phê duyệt Abnormal Setting và CSV template; Nhận escalation cấp n |

**Còn mở** [Mở #10]:
- Data Scope áp dụng cho chức năng nào (xem, thêm, sửa, từng thao tác nghiệp vụ) và cách kết hợp khi người dùng có nhiều Role với Data Scope khác nhau.
- Danh sách Role mặc định.
- Giới hạn người nhận notify Abnormal theo Location.
- Kiểm tra quyền ở server cho mọi API (tiêu chí D2, Bắt buộc): maker mới kiểm **nút bị ẩn** ở giao diện [Maker, G-05].

**Ràng buộc checklist:** D1, D2, D6, D7, D8, D9 đều Bắt buộc. Tài khoản riêng hay SSO, MFA, chính sách mật khẩu theo OPC-SF-0024 (REQ-02 ghi 6 tháng/lần; demo dùng 180 ngày): [Mở #18].

---

## 9. Giao diện

### 9.1 Design system [Chốt map]

Mọi màn hình **Web và Service** theo [`DESIGN_EN_20261027_Rev01.md`](../source/design-system/DESIGN_EN_20261027_Rev01.md) (đã phê duyệt toàn bộ, kể cả phần [Derived]) và nhóm E của checklist.

| Hạng mục | Quy tắc chính |
|---|---|
| Màu | Neutral chiếm đa số; Primary Blue `#0067E6` chỉ cho tương tác; màu ấm (`#FCBF1D`, `#F57000`, `#F53C3C`) chỉ cho cảnh báo/lỗi và ≤ 5% bố cục; không gradient |
| Chữ trạng thái | Dùng bậc đậm: Success `#0D826F`, Warning `#754A00`, Caution `#A84100`, Error `#CF272D`. Không dùng Green-6/Red-6/Orange-6/Yellow-6/Gray-5 làm chữ nhỏ trên nền trắng |
| Tương phản | WCAG AA, 4.5:1 cho chữ < 18 pt |
| Font | Inter (có tiếng Việt); số trong bảng dùng tabular figures |
| Bảng dữ liệu | Header `#F5F5F5` 14px/600; hàng 48px (compact 40px); số căn phải; cuộn ngang trong container, không cuộn cả trang |
| Nút | Cao 40px (32px compact), radius 4px; một nút primary cho mỗi vùng; focus ring 2px `#5CB0FF` |
| Status chip | Info / Success / Warning / Caution / Error theo bảng tint của design system. Judgement OK = Success, NG = Error; cờ Overdue = Caution **(đề xuất ánh xạ, chưa chốt)** |
| Icon | Outline, nét 2px, đầu vuông, góc 2px, lưới 20/32/64px |
| Responsive | Breakpoint xs–xl; touch target ≥ 44×44px (màn scan dùng trên thiết bị cầm tay) |

### 9.2 Đa ngôn ngữ [Chốt 2026-10-27]

- **F1 Bắt buộc:** tối thiểu tiếng Việt và tiếng Anh, trên cả Web và Service.
- Áp dụng cho nhãn, menu, thông báo. **Không dịch** dữ liệu master: tên Laboratory Location, Item name, tên IPQC Content. [Chốt #2]
- Mức áp dụng F2–F10: [Mở #18].

### 9.3 Tiêu chí E Bắt buộc liên quan trực tiếp đến màn hình

| Mã | Áp dụng cụ thể trong hệ thống |
|---|---|
| E1 | Điều hướng, liên kết từ Item name sang danh sách Item code (REQ-16) |
| E6 | Kiểm tra đầu vào: regex Indication number, Process Sequence 4 chữ số, giới hạn Specification Limit |
| E7 | Xác nhận: Huỷ Request, Làm mới trên Service, Chốt NG, Deactivate IPQC Spec, Reject Abnormal |
| E8 | Chặn bấm Lưu hai lần khi tạo Request (tránh hai Request No) |
| E9 | Thông báo lỗi nêu lý do cụ thể, theo ngôn ngữ đã chọn |
| E20 | Bảng thống kê hiện số lượng (bộ đếm Status, Overdue, Abnormal) |
| E21 | Một timezone cho toàn hệ thống; lệch NTP ≤ 1 giây (ngưỡng mặc định của checklist); áp cho Deadline và thời gian đo |
| E22 | Hiển thị đơn vị đo cho mọi giá trị và limit |

### 9.4 Màn hình MVP [Mở #15]

Mockup chưa làm. Danh sách màn hình dự kiến:
- Tạo Request và in phiếu.
- Theo dõi Request (PR).
- Nhận mẫu và giá (LAB).
- Màn chính, danh sách chờ và lịch sử của Service.
- Khai IPQC Spec, màn phê duyệt và lịch sử theo trường.
- Measurement Order.
- Quản lý Abnormal và Abnormal Setting.

---

## 10. Truy vết requirement

| REQ | Chức năng | Mục spec | Trạng thái |
|---|---|---|---|
| 01 | Cài đặt vai trò | 8 | [Mở #10]; nhiều Role, Admin, Permission, Data Scope [Glossary] |
| 02 | Thông tin người dùng (từ Training system, mật khẩu OPC-SF-0024) | 8 | [Mở #4, #10, #18] |
| 03 | Máy chủ FTP | 7.7.4 | [Chốt #11] **[khác requirement]** SFTP |
| 04 | Production Process | 5.2 | [Chốt #2] |
| 05 | Production Machine (Plus A) | 5.2 | [Chốt #2], kênh [Mở #4] |
| 06 | Build name, Build Type | 5.2 | [Chốt #2] |
| 07 | Build + Item (Plus A) | 5.2 | [Chốt #2], kênh [Mở #4] |
| 08 | Laboratory Location | 5.2 | [Chốt #2] **[khác requirement]** |
| 09 | Equipment type, LogFile type | 5.2 | [Chốt #2]; LogFile type nằm ở Equipment model |
| 10 | Equipment | 5.2 | [Chốt #2] |
| 11–13 | Rack, Layer, Position | 5.2, 7.4 | [Mở #9] |
| 14 | IPQC Content | 5.2, 7.6.3 | [Chốt #2]; SPC rule [Mở #19], đầu vào: mục 7.6.3 |
| 15 | Layout → Result File Mapping | 5.2, 7.5.1 | [Chốt #2]; mở rộng [Mở #3] |
| 16 | IPQC Spec | 6.1 | [Chốt #7] |
| 17 | Theo dõi trạng thái (PR) | 7.8 | [Chốt #6] **[khác requirement]** |
| 18–21 | Tạo Request | 7.2 | Phần lớn [Chốt]; Deadline, người tạo, Request No [Đề xuất #8] |
| 22 | In mã yêu cầu | 7.2.6 | [Đề xuất #8] |
| 23 | Mang mẫu tới Lab | 7.1 | Thao tác tay |
| 24 | Theo dõi tại LAB | 7.8 | [Chốt #6] **[khác requirement]** |
| 25–26 | Location nhận, scan nhận mẫu | 7.4 | [Chốt #6] |
| 27 | Phân bổ Rack | 7.4 | [Mở #9] |
| 28–32 | Service: kết nối, scan, folder, đo, đọc tệp | 7.5, 7.5.1 | [Nguồn] + [Chốt #6]; kiến trúc [Mở #13]; Result File Mapping [Mở #3] |
| 33 | Đánh giá, đo lại | 7.5, 7.6 | [Chốt #6] **[khác requirement]** Error không phải Judgement |
| 34 | Copy lên server | 7.5 | [Nguồn]; [Mở #13] |
| 35 | Lịch sử tại máy | 7.5 | [Nguồn] |
| 36 | Abnormal | 7.7 | [Chốt #11] |
| 37 | SPC Control chart | 7.6.2, 7.6.3 | [Fog]; rule [Mở #19]; Control Limit tự tính [Mở #21]; đầu vào [Nguồn SPC] |
| — | Calibration gate (Concept III, biên bản 2026-10-09) | 7.5 | [Mở #12] |
| — | Ad-hoc Request (chủ dự án nêu 2026-10-31) | 7.2.6 | [Đề xuất #8] |

Quy ước mã requirement để maker lập RTM (A1, A5): [Mở #18]. Spec này tạm dùng `REQ-01` … `REQ-37`.

---

## 11. Yêu cầu chất lượng và điều kiện go-live

**Điều kiện go-live** [Nguồn checklist Rev04]:
- 100% tiêu chí **Bắt buộc** Đạt.
- Tiêu chí Khuyến nghị nên đạt ≥ 80%; phần chưa đạt cần kế hoạch khắc phục và phê duyệt ngoại lệ của Trưởng dự án.
- Checklist có 98 tiêu chí: 58 Bắt buộc, 40 Khuyến nghị.

| Nhóm | Bắt buộc | Khuyến nghị |
|---|---|---|
| A. Chức năng | A1–A5 | — |
| B. Toàn vẹn dữ liệu | B1–B5 | — |
| C. Hiệu năng, tin cậy | C1, C2, C5, C6, C7 | C3, C4, C8 |
| D. Bảo mật | D1–D9 | — |
| E. Giao diện | E1, E6–E9, E20–E22 | E2–E5, E10–E19 |
| F. Đa ngôn ngữ, trợ giúp | F1, F5 | F2–F4, F6–F10 |
| G. Tương thích | G1, G2, G4 | G3, G5–G7 |
| H. Bảo trì, tuân thủ | H1, H3, H6–H8, H10, H11, H13–H16 | H2, H4, H5, H9, H12 |
| I. Log, giám sát | I1–I4, I7, I8 | I5, I6, I9–I12 |
| J. Đào tạo, bàn giao | J1, J2 | — |
| K. Di chuyển dữ liệu, báo cáo | K1, K2 | — |

### 11.1 Ngưỡng dự án cần chốt [Mở #18]

| Mã | Chỉ số | Mặc định trong checklist | Giá trị dự án |
|---|---|---|---|
| C1 | Response time trang/chức năng chính | ≤ 3 s (hoặc theo SLA) | Chưa chốt |
| C2 | Số người dùng / trạm đo đồng thời, tỷ lệ lỗi | Tỷ lệ lỗi < 1% ở tải thiết kế | Chưa có số người dùng |
| C5 | Uptime | Ví dụ 99.5% | Chưa chốt |
| B5, C7 | RPO / RTO; diễn tập DR | DR 1–2 lần/năm | Chưa chốt |
| D6 | Thời gian hết phiên khi không hoạt động | Theo quy định | Chưa chốt |
| D7 | Độ dài và độ phức tạp mật khẩu, chu kỳ đổi | 8–12 ký tự, đủ 4 loại ký tự | OPC-SF-0024: đổi 6 tháng/lần [Nguồn REQ-02] |
| E21 | Lệch thời gian so với NTP | ≤ 1 s | Chưa chốt |
| I6 | Thời gian giữ log | Ví dụ 6–12 tháng | Chưa chốt |
| B4 | Dữ liệu trọng yếu phải có audit trail | — | Đã có: IPQC Spec (lịch sử theo trường), Abnormal Setting, Measurement Order, Route suffix mapping. Còn lại chưa chốt |
| K1 | Di chuyển dữ liệu (demo đang chạy dữ liệu thật) | — | N/A hay áp dụng: chưa chốt |
| H14, H15 | Chuẩn ngành / PII | — | N/A hay áp dụng: chưa chốt |
| G1 | Trình duyệt, hệ điều hành của PC thiết bị đo | — | Chưa chốt |

### 11.2 Lỗi đã thấy ở demo cần tránh [Chốt #5, tham chiếu]

- Web chạy HTTP, không mã hoá (D3).
- Dữ liệu test lẫn trong môi trường thật (H8).
- Đổi mật khẩu chọn được tài khoản khác, không hỏi mật khẩu hiện tại (D1, D2).
- Màn FTP hiện thông tin kết nối cho mọi người xem được màn (D9).
- Limit lệch đơn vị, ví dụ `R261022_0007`: LL = 81 so với 0.81 (A2, E22). Đã chặn bằng cách chép limit vào Measurement Attempt.

---

## 12. Việc còn mở

| Ticket | Nội dung chính | Bị chặn bởi |
|---|---|---|
| [#8 Quy tắc tạo Request](https://github.com/trungkien87/LabTestSystem/issues/8) | Q2–Q13 ở mục 7.2.6; Factory của Request | — (đang grill) |
| [#4 Tích hợp Plus A, Training, WCS, file server](https://github.com/trungkien87/LabTestSystem/issues/4) | Kênh, tần suất, chủ dữ liệu, hành vi khi nguồn ngừng; Postgre Dashboard DB; SFTP Abnormal Report; Project Year; Calibration | — |
| [#9 Rack/Layer/Position](https://github.com/trungkien87/LabTestSystem/issues/9) | Thuật toán phân bổ, FIFO, layout giá | 1 ticket |
| [#10 Phân quyền](https://github.com/trungkien87/LabTestSystem/issues/10) | Data Scope áp cho chức năng nào, Role mặc định (nhiều Role, Admin, Permission đã vào glossary) | — |
| [#12 Calibration gate](https://github.com/trungkien87/LabTestSystem/issues/12) | Chặn đo khi chưa calibration | 1 ticket |
| [#13 Kiến trúc](https://github.com/trungkien87/LabTestSystem/issues/13) | Service ↔ DB/API, offline, nơi tính Judgement | 3 ticket |
| [#14 Prototype state machine](https://github.com/trungkien87/LabTestSystem/issues/14) | Chạy thử mục 7.3 và 7.7.3 | 1 ticket |
| [#15 Mockup UI MVP](https://github.com/trungkien87/LabTestSystem/issues/15) | Mục 9.4 | 3 ticket |
| [#16 Lát cắt MVP và nghiệm thu](https://github.com/trungkien87/LabTestSystem/issues/16) | Acceptance criteria tham chiếu mã checklist | 10 ticket |
| [#17 Mẫu logfile thô còn thiếu](https://github.com/trungkien87/LabTestSystem/issues/17) | Đợt 3 đã có VHX và Laser; còn thiếu Impedance, weighting loss, Mitutoyo, Force Gauge (file thô), Peeling, SEM, T-King Guide hole, và **cặp (file thô, báo cáo đã điền) cùng lot** cho Laser, Roughness, Nikon | — |
| [#18 Ngưỡng non-functional](https://github.com/trungkien87/LabTestSystem/issues/18) | Mục 11.1 | 1 ticket |
| [#19 SPC rule](https://github.com/trungkien87/LabTestSystem/issues/19) | Danh sách rule (đầu vào: 7.6.3), khoá gom chuỗi điểm, chế độ SPC hay Trend chart theo Cpk, hạng mục nào của tài liệu SPC thuộc phạm vi | — |
| [#20 Chia mẫu song song, Sample ID](https://github.com/trungkien87/LabTestSystem/issues/20) | Measurement Run, Measurement Step độc lập | 1 ticket |
| [#21 Tự tính Control Limit](https://github.com/trungkien87/LabTestSystem/issues/21) | Thời điểm, công thức, số mẫu tối thiểu, gộp dữ liệu (đầu vào: 7.6.3: σ chưa rõ, ≥ 30 điểm, loại outlier) | #19 |

**Ticket đã đóng cần mở lại, chưa thực hiện:** [#3](https://github.com/trungkien87/LabTestSystem/issues/3) (định nghĩa Result File Mapping và danh mục LogFile type, mục 7.5.1). Báo cáo đối chiếu maker ghi rõ chưa comment lên ticket nào.

**Việc mở nhỏ** [Chốt #2, chờ chủ dự án bổ sung]:
- Nghĩa của ký tự `B` cuối Item code hàng sản xuất.
- Tên chính thức của MI route và SECT route.

---

## 13. Thay đổi so với Rev01

| Mục | Thay đổi | Nguồn |
|---|---|---|
| 0.1, 0.2 | Thêm 3 nguồn (tài liệu SPC, tài liệu maker, mẫu logfile) và 4 nhãn mới: **[Nguồn SPC]**, **[Glossary]**, **[Maker]**, **[Mẫu]** | Nhận ngày 2026-11-28 |
| 2.1, 2.3 | Tình trạng mẫu logfile cho 4 Production Process MVP; cập nhật Fog logfile và SPC | [`LogfileSampleAnalysis`](../research/LogfileSampleAnalysis_VI_20261128_Rev01.md) |
| 5.2, 5.4 | Equipment model và Result File Mapping: danh mục LogFile type và định nghĩa mapping cần mở lại; regex Indication number chưa khớp mẫu Stiffener | Đợt 3, G-09, G-30, G-34 |
| 7.2.2, 7.3.2 | Ghi chú maker mâu thuẫn về khoá Request trùng và điều kiện huỷ (hai tài liệu maker không khớp nhau); quy tắc spec giữ nguyên | G-01, G-18 |
| 7.2.6 | Deadline và Estimated completion; Ad-hoc Request đã vào glossary | `GLOSSARY.md` 2026-11-03 |
| 7.4 | Bằng chứng maker về nhận mẫu, Rack và Mức ưu tiên | G-14, G-15 |
| 7.5 | Calibration gate (maker có Calib Date); đo lại sau Attempt OK; định danh người đo; trường nhập tay | G-03, G-04, G-12, G-37 |
| 7.5.1 (mới) | Result File Mapping: bảng 6 thiết bị, năng lực R1–R9, 5 điểm cần quyết định | Đợt 3 |
| 7.6.2, 7.6.3 (mới) | SPC: Rule 1–5, công thức, dữ liệu tính Control Limit, OCAP, ánh xạ sang hệ thống, 8 điểm chưa rõ trong tài liệu nguồn | `OPC-PE-FPC1-0003` Rev.002 |
| 7.8, 8 | Role nhiều-Role, Admin, Permission, Data Scope vào glossary; còn mở: Data Scope áp cho chức năng nào, Role mặc định | `GLOSSARY.md` 2026-11-17 |
| 12 | Cập nhật ticket #10, #17, #19, #21; ghi #3 cần mở lại | Báo cáo đối chiếu maker Rev03 |
| 14 (mới) | Tóm tắt gap giữa hồ sơ và hệ thống maker | Báo cáo đối chiếu maker Rev03 |

**Không đổi:** mọi quyết định đã chốt (#2, #3, #5, #6, #7, #11), state machine, Judgement, Abnormal, data model. Tình trạng các ticket mở dựa trên bản chụp GitHub ngày 2026-12-05: #1, #4, #8, #9, #10, #12–#21 còn mở; chưa có ticket nào đóng thêm kể từ Rev01.

---

## 14. Đối chiếu với tài liệu maker (as-built, không phải yêu cầu)

Nguồn đầy đủ: [`MakerGapReport_VI_20261128_Rev03.md`](../research/MakerGapReport_VI_20261128_Rev03.md) (39 gap, G-01 đến G-39). Mục này chỉ giữ những gap **làm spec đổi hoặc buộc phải quyết định**. Mọi nhận định về hệ thống maker dựa trên **tài liệu** của maker (test case, User Guide, LogicLog, HDSD), **chưa kiểm trên hệ thống chạy thật**. Test case chỉ phủ master data, Nội dung IPQC và Quản lý Tủ; chưa có ca nào cho tạo Request, nhận mẫu, đo, Judgement, SPC, Abnormal (G-26). Mọi PASS của maker coi là tự khai (G-25).

### 14.1 Gap mức Cao cần quyết định

| ID | Chủ đề | Hồ sơ | Maker | Việc cần làm |
|---|---|---|---|---|
| G-01, G-18 | Khoá Request trùng | Indication number + Process Sequence; nhánh cảnh báo khi OK | Mã máy + Indi Number, chỉ tạo 1 lần; hai tài liệu maker còn mâu thuẫn nhau | Hỏi maker bản nào đúng với hệ thống chạy |
| G-02 | Giới hạn đo lại | Max attempts theo Equipment model, mặc định 3 | Hai nơi cấu hình (Web trên Loại thiết bị, mặc định 0; Service từng PC) | Quyết định nơi cấu hình duy nhất |
| G-03 | Đo lại sau OK | Chưa cấm tường minh | Cho đo lại cả khi đã đo thành công | Chốt tường minh (đề xuất: cấm) |
| G-04 | Định danh người đo | Truy được người đo; xác thực là đề xuất | Chỉ scan mã nhân viên | Thêm xác thực và tự đăng xuất theo bước; [Mở #10] |
| G-05 | Kiểm tra quyền | Mọi API kiểm tra ở server (D2) | Test case chỉ kiểm nút bị ẩn | Yêu cầu test ở tầng API (IDOR, leo thang quyền) |
| G-06 | Mô hình thiết bị | Equipment type > brand > model; Result File Mapping, Max attempts theo model | Danh mục > Nhóm thiết bị > Loại thiết bị > Thiết bị | Thống nhất mô hình |
| G-27 | Môi trường test | Tách Dev / UAT / Production (H8) | Test chạy cùng địa chỉ máy chủ có dữ liệu thật | Yêu cầu tách môi trường |
| G-34 | Result File Mapping | Ô, hàng, cột, chiều | Cần R1–R9 (mục 7.5.1) | [Mở #3] |
| G-35 | Khoá mẫu theo dòng, không theo SN | Truy vết theo định danh mẫu | 6/32 mẫu Stiffener mang số sai | [Mở #20] |
| G-19 | Abnormal | REQ-36, #11 | 5 file maker không nhắc Abnormal, SFTP, Plus A | Hỏi maker |

### 14.2 Gap mức Trung và Thấp, chọn lọc

| ID | Chủ đề | Tóm tắt |
|---|---|---|
| G-07 | Đơn vị dòng con | Maker: 1 Equipment Type = 1 Detail của Request; hồ sơ: Measurement Step theo IPQC Content |
| G-08 | Khoá mapping | Maker cấu hình theo Item code với Nikon, SEM; hồ sơ: Equipment model × IPQC Content |
| G-10 | Xoá cứng | Maker xoá thật (có lý do) với Rack, Nội dung IPQC; hồ sơ: IPQC Spec chỉ Deactivate, mở rộng cho master data khác là đề xuất chưa chốt |
| G-12 | Calibration | Maker có Calib Date chặn đo; chưa test hành vi chặn |
| G-13 | Phạm vi dữ liệu | Maker theo Phòng ban; hồ sơ: Data Scope theo Location và Production Process |
| G-14, G-33 | Ngoài hồ sơ | Mức ưu tiên 3 cấp; Sao chép Nội dung IPQC |
| G-20, G-22 | Không thấy trong tài liệu maker | Tích hợp Plus A, Training, WCS, Postgre Dashboard; Measurement Order, Ad-hoc Request, liên kết Split lot, thông báo cho PR |
| G-21 | SPC | Maker có chọn rule và chú giải, mặc định Rule 1; chưa thấy đánh giá rule |
| G-30 | LogFile type | 8 kiểu của maker so với 4 của hồ sơ |
| G-36, G-37 | Dung sai trong file; trường nhập tay | Mục 7.5.1, 7.5 |
| G-29, G-31, G-32 | Chất lượng tài liệu maker | Mã test case lặp và đánh số lại; lịch sử thay đổi thiếu trường; Bug Note không đồng bộ với tổng hợp |

### 14.3 Nguyên tắc áp dụng

- Quyết định đã chốt thắng tài liệu maker; điểm maker khác thì ghi **[khác demo]** hoặc **[Maker]**, không tự đổi spec.
- Điểm maker có mà hồ sơ chưa có (Mức ưu tiên, Sao chép Nội dung IPQC, Calib Date): chỉ vào spec khi chủ dự án quyết định giữ.
- Câu hỏi gửi maker: [`MakerGapReport` Rev03, mục 6.1](../research/MakerGapReport_VI_20261128_Rev03.md). Chưa gửi.

---

## Lịch sử phiên bản

| Version | Ngày | Thay đổi |
|---|---|---|
| 20261031 Rev.01 | 2026-10-31 | Bản tạm thời đầu tiên, tổng hợp từ nguồn và resolution các ticket #2, #3, #5, #6, #7, #11 |
| 20261205 Rev.02 | 2026-12-05 | Thêm quy định SPC (`OPC-PE-FPC1-0003` Rev.002), mẫu logfile thật, đối chiếu tài liệu maker, thuật ngữ mới trong glossary. Chi tiết: mục 13. Không có resolution ticket mới |
