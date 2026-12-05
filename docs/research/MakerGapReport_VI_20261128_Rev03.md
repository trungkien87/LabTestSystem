# Đối chiếu tài liệu maker (đợt 1 đến 3) với nguồn, quyết định đã chốt và hệ thống thực tế

**Version:** 20261128 Rev.03 · **Phạm vi:** đợt 1 và 2 (9 file, [docs/source/maker-docs/](../source/maker-docs/README.md)) và đợt 3 (5 zip mẫu logfile thô, [docs/source/logfile-samples/](../source/logfile-samples/README.md)), nhận 2026-11-28 · **Map:** [#1](https://github.com/trungkien87/LabTestSystem/issues/1)

Báo cáo này **sống**: mỗi lần có file mới từ maker, thêm dòng vào bảng gap, đổi trạng thái, tăng Rev và đổi ngày (mục 7). Bổ sung và sửa cho [MakerDemoReview_VI_20261028_Rev01.md](MakerDemoReview_VI_20261028_Rev01.md) [MakerGapReport_VI_20261128_Rev01.md](MakerGapReport_VI_20261128_Rev01.md) và [Rev02](MakerGapReport_VI_20261128_Rev02.md); phân tích riêng mẫu logfile: [LogfileSampleAnalysis_VI_20261128_Rev01.md](LogfileSampleAnalysis_VI_20261128_Rev01.md); các báo cáo cũ giữ nguyên, các chỗ sửa nằm ở mục 4.

## 0. Cách đọc

### 0.1 Ba lớp được đối chiếu

| Lớp | Là gì | Nguồn |
|---|---|---|
| **Hồ sơ** | Điều ta muốn: requirement `REQ-01…37`, Concept, và quyết định đã chốt | `docs/source/`, [`GLOSSARY.md`](../../GLOSSARY.md), resolution ticket #2, #3, #5, #6, #7, #11, [`SpecDraft`](../spec/SpecDraft_VI_20261031_Rev01.md) |
| **Tài liệu maker** | Điều maker **mô tả** về hệ thống | 9 file đợt 1 và 2 |
| **Mẫu thực tế của phòng đo** | **File thô và báo cáo thật** mà máy đo và phòng đo tạo ra (không phải mô tả) | 5 zip đợt 3 |
| **Hệ thống thực tế** | Điều hệ thống **làm thật** | **Vẫn chưa có.** Mẫu đợt 3 cho biết dữ liệu máy đo có hình dạng gì, không cho biết hệ thống đọc ra sao. Không có quyền truy cập web, Service hay database của maker (ticket [#5](https://github.com/trungkien87/LabTestSystem/issues/5)) |

**Giới hạn quan trọng:** "hệ thống thực tế" ở đây chỉ được suy ra từ tài liệu, test case và bug note do maker tự viết, tự chấm PASS/FAIL. Báo cáo này **chưa xác minh** hành vi nào bằng cách chạy hệ thống, và **chưa xem 2 754 ảnh** trong các file gốc của maker (1 350 ở đợt 1, 1 404 ở đợt 2) cùng 48 ảnh VHX của đợt 3. Mọi gap loại "hành vi" cần xác nhận lại với maker hoặc trên máy thật (mục 6).

### 0.2 Viết tắt nguồn

| Mã | File | Vị trí trích |
|---|---|---|
| **TC** | `TestCase_Lab_Test_` bốn bản `20261123`, `20261124`, `20261125`, `20261126`; mặc định trích bản **20261126** (mới nhất), ghi rõ bản khi khác | `Sheet / mã ca`, ví dụ `TC G1_004` |
| **BUG** | `Lab_Test_Bug_Note` (cập nhật 2026-11-27) | Mã bug, ví dụ `BUG_016` |
| **UG** | `User_Guide__Lab_Test_System_2026` | `Sheet / bước`, ví dụ `UG Receive 3.4.1` |
| **LL** | `Lab_Test_System_LogicLog-20261111` | `Sheet`, ví dụ `LL Nikon` |
| **SW** | `HDSD_..._Software-1113` | Mục |
| **WEB** | `HDSD_..._Website-1114` | Mục |
| **LOG** | Mẫu logfile thô và template, thư mục `logfile-samples/<thiết bị>` (đợt 3) | Đường dẫn trong thư mục, ví dụ `LOG 01-vhx` |
| **ANA** | [LogfileSampleAnalysis](LogfileSampleAnalysis_VI_20261128_Rev01.md) | Mục, ví dụ `ANA 3.6` |

### 0.3 Loại gap và mức độ

| Loại | Nghĩa | Khắc phục thuộc về |
|---|---|---|
| **A** | Tài liệu maker **khác quyết định đã chốt** | Maker đổi hệ thống (change request) |
| **B** | Maker có, **hồ sơ chưa có** quy tắc | Ta quyết định (ticket map) |
| **C** | Hồ sơ có, **không thấy** trong tài liệu maker | Maker bổ sung, hoặc xác nhận có |
| **D** | **Lỗi hoặc mâu thuẫn trong tài liệu** của maker | Maker sửa tài liệu |
| **E** | **Thiếu bằng chứng** để kết luận | Kiểm chứng (hỏi maker, chạy máy thật) |

| Mức | Tiêu chí |
|---|---|
| **Cao** | Ảnh hưởng tính đúng và khách quan của dữ liệu đo, truy vết người đo, hoặc tiêu chí Bắt buộc của checklist |
| **Trung** | Sai khác hành vi hoặc mô hình dữ liệu, có đường vòng nhưng sẽ gây sửa lại |
| **Thấp** | Tên gọi, trình bày |

## 1. Kết luận

1. **Tài liệu maker mô tả cả master data lẫn luồng Request → Receive → Service**, nhưng test case chỉ phủ master data, Nội dung IPQC và (từ bản 20261126) Quản lý Tủ (mục 2). Chưa có bằng chứng kiểm thử nào cho tạo Request, nhận mẫu, đo, Judgement, Abnormal.
2. **Có 9 gap loại A (G-01 đến G-09) cần quyết định hoặc change request.** Mức Cao (G-01 đến G-06): khoá trùng Request, giới hạn đo lại, đo lại sau khi đã OK, định danh người đo không xác thực, phân quyền chỉ kiểm ở giao diện, mô hình thiết bị không có Equipment model. Mức Trung (G-07 đến G-09): đơn vị dòng con, khoá Result File Mapping có Item code, cách cắt Lot.
3. **Đợt 2 làm rõ hoặc đổi ba nhận định của Rev01:**
   - Giới hạn đo lại cấu hình ở **hai nơi** (Web trên Loại thiết bị, mặc định 0, và Service từng PC), không chỉ ở Service (G-02).
   - Phạm vi dữ liệu nhiều khả năng gắn ở **Phòng ban**, không phải tài khoản: bản test case 20261126 có module "Cài đặt Phân quyền theo phòng ban" (G-13).
   - Ca đăng nhập `A001`–`A005` chuyển PASS → PENDING ở bản 20261126 chỉ kèm ghi chú "Chụp lại", không phải lỗi hồi quy.
4. **Điều mới đợt 2 cần quyết định:** danh mục Kiểu LogType của maker có 8 giá trị, hồ sơ có 4 (G-30). Dữ liệu cho ticket Rack: sức chứa mỗi Position đếm theo **Request** (G-15).
5. **Chất lượng tài liệu maker kém ổn định:** mã ca bị lặp và đánh số lại, lịch sử thay đổi (audit) thiếu trường và lỗi hiển thị, bug note không đồng bộ với tổng hợp (G-29, G-31, G-32).
6. **Maker tự mâu thuẫn ở ít nhất hai chỗ** giữa bản tháng 10 và tháng 11 (khoá trùng Request, điều kiện huỷ). Cần maker xác nhận bản nào đúng với hệ thống đang chạy.
7. **Đợt 3 (mẫu logfile thô) cho kết quả mạnh nhất vì là dữ liệu thật, không phải mô tả:**
   - Mapping của **VHX (6/6 mẫu), T-King (6/6 dòng), Stiffener (32/32 dòng)** đã kiểm chứng; cấu hình maker khai trong `readlog-vhx.md` và LogicLog **khớp dữ liệu thật** ở mọi điểm đối chiếu được.
   - Result File Mapping theo GLOSSARY **không đủ**: thiếu giá trị dẫn xuất bằng công thức, đổi hình dạng, khối bước nhảy, khoá theo nhãn và theo định danh mẫu (G-34).
   - Báo cáo Stiffener gán số mẫu **theo thứ tự dòng, không theo SN**: 6 mẫu mang số sai (G-35).
   - Dung sai nằm trong file thô (Nikon) và báo cáo, xung đột với IPQC Spec (G-36).
8. **Tài liệu cần sửa trong repo khi các gap này được chốt:** `SpecDraft` §7.2.2, §7.3, §7.5 và `MakerDemoReview` mục 3, 6 (mục 4).

## 2. Độ tin cậy của test case và bug note của maker

Mọi kết quả do maker **tự khai**.

### 2.1 Chuỗi bốn phiên bản test case

Đếm theo **dòng có mã ca**, không tính sheet `D2_User` và `Format` (hai sheet này chứa nội dung màn Máy, xem G-23). Đối chiếu giữa các bản theo (sheet, mã ca, tên ca).

| Bản | Dòng | PASS | FAIL | PENDING | N/A | Chưa điền | Thay đổi so với bản trước |
|---|---:|---:|---:|---:|---:|---:|---|
| 20261123 | 449 | 302 | 20 | 22 | 10 | 95 | Bản cũ nhất |
| 20261124 | 487 | 363 | 22 | 22 | 10 | 70 | Sheet `G1_IPQC_Content` mở rộng và đánh số lại: 84 ca thêm, 46 ca đổi số hoặc tên; không ca nào đổi kết quả |
| 20261125 | 508 | 377 | 26 | 22 | 23 | 60 | Thêm 22 ca Nội dung IPQC (Xoá, Lịch sử) và 1 ca Khu vực đo; 9 ca Sao chép chuyển sang PASS; bỏ 2 ca (`E9_026`, `G1_094`) không ghi lý do |
| 20261126 | 584 | 372 | 33 | 27 | 23 | 129 | Thêm sheet `F1_Rack` (76 ca: 7 FAIL, 69 chưa điền); 5 ca đăng nhập `A001`–`A005` PASS → PENDING, ghi chú "Chụp lại" |

**Đọc kết quả:** không tính 76 ca Rack mới, bản 20261126 có 508 ca, trong đó PASS 372, FAIL 26, PENDING 27, N/A 23, chưa điền 60. Chưa điền gần như toàn bộ là nhóm ca "Reference: dữ liệu liên kết và phân quyền" ở cuối mỗi sheet master data (`E2_056`–`E2_063`, `E4_034`–`E4_038`, `E5_043`–`E5_068` phần lặp mã, `E6_058`–`E6_067`, `E9_037`–`E9_043`, `G1_100`–`G1_105`): kiểm tra liên kết dữ liệu và phân quyền theo phạm vi (G-13) chưa được chạy ở sheet nào. Ba ca không phải dịch thuật nhưng là lỗi chức năng được ghi ở bản 20261126: `G1_106`, `G1_108`, `F1_042` (xem G-31).

**Sửa số liệu Rev01:** Rev01 báo "487 ca có mã" cho bản 20261124, đúng nếu đếm **dòng**, nhưng sheet `E5_EquipmentType` có **14 mã lặp** (`E5_042` đến `E5_055`) nên số mã duy nhất là 472 (PASS 351, FAIL 22, PENDING 19, N/A 10, chưa điền 70). Báo cáo này đếm theo dòng để so được giữa các bản.

**Module có test case ở bản 20261126:** Đăng nhập (A), Vai trò (D-I), Công đoạn, Máy, Danh mục, Nhóm thiết bị, Loại thiết bị, Thiết bị, Khu vực đo, Nội dung IPQC, **Tủ đựng (F-I, mới)**. Theo `Summary` bản 20261126, **chưa có test case:** Trang chủ; toàn bộ nhóm B (Yêu cầu, Tạo yêu cầu, Tiếp nhận, Chi tiết); C (Biểu đồ SPC); D-II đến D-VI (Phòng ban, **Phân quyền theo phòng ban**, Người dùng, Đổi mật khẩu, Cài đặt chung); Build, Item; F-II, F-III (Tầng, Vị trí); G-II đến G-XIV (Cấu hình IPQC theo Item name, Item code và **tám Kiểu LogType**, Spec); H (Service). `Summary` bản này đã bỏ cột Trạng thái của bản 20261124.

### 2.2 Bug Note

[BUG](../source/maker-docs/Lab_Test_Bug_Note/02-bug-note.md), cập nhật 2026-11-27: 19 bug, ngày ghi 25 đến 27/11, **tất cả ở trạng thái Open**.

| Loại | Số bug | Ghi chú |
|---|---:|---|
| Lỗi giao diện | 16 | Phần lớn là dịch nhãn, thông báo, đồng nhất placeholder (F1) |
| Góp ý cải tiến | 2 | `BUG_008` (số thứ tự không tự sắp xếp lại sau khi xoá, hiện 32 → 34), `BUG_019` (ẩn nút Tìm kiếm vì hệ thống đã tự lọc) |
| Lỗi chức năng | 1 | `BUG_002`: cập nhật Order của một nội dung không cập nhật lại toàn danh sách |

Sheet `Summary` của chính file này đếm **0 bug** cho mọi module và **không điền Mức độ** (Critical, Major, Minor, Trivial có trong danh mục), nên chưa dùng được làm chỉ số chất lượng (G-32).

### 2.3 Điểm cần lưu ý (từ đợt 1, vẫn còn ở bản mới nhất)

- Sheet `D2_User` (55 ca) và `Format` (55 ca) mang mã `E2_*` và nội dung của màn **Máy**; màn Người dùng chưa có test case thật.
- `TC E5_033` (phân quyền Khu vực khác) ghi **PASS** nhưng ghi chú "Chưa thực hiện", giữ nguyên ở cả bốn bản.
- Ca phạm vi theo tài khoản `G1_100` đến `G1_105` (và `F1_075`, `F1_076`, `E9_037`, `E9_038`) **chưa có kết quả ở bản nào**. Từ bản 20261125, mã `G1_100` đến `G1_105` còn bị dùng cho hai ca khác nhau (phạm vi và Xoá), xem G-29.
- 38/43 yêu cầu thay đổi (bản 20261124) là dịch nhãn và thông báo sang tiếng Việt. **Chưa thấy test cho giao diện tiếng Anh**, trong khi F1 yêu cầu cả hai.

### 2.4 Mẫu logfile thô (đợt 3)

Khác hẳn test case: đây là **dữ liệu thật** của máy đo và phòng đo. Chi tiết, số mẫu khớp và bảng mapping nằm ở [ANA](LogfileSampleAnalysis_VI_20261128_Rev01.md). Tóm tắt phạm vi:

| Thiết bị | Có cặp (file thô, báo cáo đã điền) để kiểm chứng | Kết quả |
|---|---|---|
| VHX (RTR Copper) | Có | 6/6 mẫu khớp |
| T-King (CL sau bóc) | Có | 6/6 dòng SOW khớp |
| Stiffener | Có | 32/32 khớp theo thứ tự dòng; 26/32 khớp theo SN |
| Laser Microscope | Không (template khác lot) | Chưa kiểm chứng |
| Roughness meter | Không (template trống) | Chưa kiểm chứng |
| Nikon | Không (template trống) | Chưa kiểm chứng |
| Mitutoyo, Force Gauge (file thô), Peeling, SEM | Không có mẫu | Chưa có |

Mỗi thiết bị chỉ một lot một lần đo, nên kết quả chưa chứng minh tính tổng quát.

## 3. Bảng gap

Trạng thái: **Mở** (chưa xử lý) · **Hỏi maker** (cần xác nhận) · **Chờ quyết định #n** (ticket đang mở) · **Đã chốt #n** · **Đã khắc phục**.

### 3.1 Khác quyết định đã chốt hoặc đang chốt (A)

| ID | Mức | Chủ đề | Hồ sơ nói | Tài liệu maker nói | Khắc phục | Ticket | Trạng thái |
|---|---|---|---|---|---|---|---|
| G-01 | Cao | Khoá trùng Request | Khoá = **Indication number + Process Sequence**. Request trước `Completed` OK thì cảnh báo, bắt nhập lý do lấy mẫu lại, vẫn cho tạo; `Completed` NG thì cho tạo; `Cancelled` không tính ([SpecDraft §7.2.2](../spec/SpecDraft_VI_20261031_Rev01.md)) | WEB "Tạo yêu cầu": mỗi tổ hợp **Mã máy + Indi Number chỉ tạo 1 lần**, huỷ rồi mới tạo lại. Bản KB tháng 10 ghi khoá Stage + Indi + Sequence (xem G-18) | Maker đổi khoá và thêm đường lấy mẫu lại sau Completed theo SpecDraft §7.2.2; đưa thành acceptance criteria | [#2](https://github.com/trungkien87/LabTestSystem/issues/2), [#6](https://github.com/trungkien87/LabTestSystem/issues/6) | Hỏi maker |
| G-02 | Cao | Giới hạn đo lại | **Max attempts theo Equipment model**, mặc định 3, sửa bằng Permission trên Web, có audit ([#6](https://github.com/trungkien87/LabTestSystem/issues/6)) | **Hai nơi cấu hình.** (1) Web, màn Loại thiết bị: trường "Số lần đo tối đa", không bắt buộc, bỏ trống thì lưu "mặc định đo lại = 0" (TC `E5_022` đến `E5_027`, `E5_044`). (2) Service: UG `Service Configuration` bước 8, "Số lần đo lại tối đa" nhập ở từng PC. Chưa rõ nơi nào có hiệu lực khi hai giá trị khác nhau; nghĩa của giá trị 0 (không cho đo lại hay không giới hạn) chưa rõ | Một nguồn duy nhất trên Web ở mức Equipment model, Service chỉ đọc; mặc định 3 theo #6; maker nêu rõ nghĩa của 0 và thứ tự ưu tiên hiện tại. **Rev02 sửa:** Rev01 chỉ thấy cấu hình trên Service. Nếu Service ghi đè được thì ai có quyền cài trên PC đo đều nâng được giới hạn, không có audit | [#6](https://github.com/trungkien87/LabTestSystem/issues/6), [#10](https://github.com/trungkien87/LabTestSystem/issues/10) | Hỏi maker |
| G-03 | Cao | Đo lại sau khi đã OK | `Đo lại` và `Chốt NG` chỉ đưa ra **sau Attempt NG** ([SpecDraft §7.5](../spec/SpecDraft_VI_20261031_Rev01.md)). Chưa có câu cấm tường minh việc đo lại sau Attempt OK | UG `Service Monitor` 4.1 đến 4.3: Request **đã đo thành công** vẫn hiện hộp thoại xác nhận đo lại, giới hạn bởi số lần cài đặt | **Chốt tường minh** trong hồ sơ: đo lại sau OK có được không. Nếu không: maker chặn. Nếu có: cần lý do, Permission và ghi vết, vì đo tới khi OK làm phán định mất khách quan | [#6](https://github.com/trungkien87/LabTestSystem/issues/6) | Mở |
| G-04 | Cao | Định danh người đo ở Service | Mọi Attempt truy được người đo; đăng nhập cá nhân; log out sau mỗi Measurement Step (đề xuất Q10, Q15, đang chờ xác nhận) | SW bước 2, UG `Service Monitor` 3.2, 4.4.1: chỉ **scan Mã nhân viên**, không thấy mật khẩu hay xác thực | Thêm xác thực (thẻ + PIN/mật khẩu) và tự log out theo Measurement Step. Không có bước này, ai biết mã nhân viên cũng đo thay được, làm mất mục đích truy vết và không đáp ứng tinh thần tiêu chí D1 (xác thực) | [#10](https://github.com/trungkien87/LabTestSystem/issues/10) | Chờ quyết định #10 |
| G-05 | Cao | Kiểm tra quyền phía server | Mọi API kiểm tra Permission và Data Scope ở server; test IDOR và privilege escalation không ca nào thành công (đề xuất Q12, tiêu chí D2 Bắt buộc) | TC `D1_019` đến `D1_023`: chỉ kiểm tra **nút thao tác bị ẩn** theo quyền. Không có ca nào gọi trực tiếp URL/API hoặc đổi ID | Maker thêm test phân quyền ở tầng API; chạy pentest phần authorization. Ví dụ lỗi "chỉ ẩn nút ở UI" trong chính checklist D2 khớp trường hợp này | [#10](https://github.com/trungkien87/LabTestSystem/issues/10), [#18](https://github.com/trungkien87/LabTestSystem/issues/18) | Chờ quyết định #10 |
| G-06 | Cao | Mô hình thiết bị | Equipment **type > brand > model**; Result File Mapping, Max attempts và danh sách model được phép theo **Equipment model** ([GLOSSARY](../../GLOSSARY.md), #2, #3, #6) | Thứ bậc **Danh mục > Nhóm thiết bị > Loại thiết bị > Thiết bị**. WEB "Thiết bị đo" bước 4: "Chọn **Loại thiết bị** để xác định thiết bị này đo **loại log** nào". Ví dụ Loại thiết bị trong test: `Crosscut & VHX`, `Mitutoyo`, `VHX`, `Roughness Meter`. **Không thấy khái niệm brand hay model** trong 5 file | Quyết định ánh xạ "Loại thiết bị" của maker sang Equipment type, brand, model (một Loại của maker có thể là một model hoặc một cặp thiết bị + kiểu log); maker đề xuất cách chuyển | [#2](https://github.com/trungkien87/LabTestSystem/issues/2), [#3](https://github.com/trungkien87/LabTestSystem/issues/3), [#13](https://github.com/trungkien87/LabTestSystem/issues/13) | Hỏi maker |
| G-07 | Trung | Đơn vị dòng con và trạng thái | Dòng con của Request là **Measurement Step**, ứng một IPQC Content; Status Step 6 giá trị; Status Request 4 giá trị; Overdue là cờ ([#6](https://github.com/trungkien87/LabTestSystem/issues/6)) | UG `Receive` 4.3: "**1 Equipment Type = 1 Detail** của Request". UG `Receive` 3.5.1: nhận mẫu đổi Request `Requested → Received`. Service scan **Request No**, không chọn bước. Bản KB tháng 10: "Quá hạn" là trạng thái riêng | Thêm vào spec bảng ánh xạ Detail của maker ↔ Measurement Step; làm rõ Measurement Order và Attempt có biểu diễn được không. Acceptance criteria dùng thuật ngữ của hồ sơ | [#6](https://github.com/trungkien87/LabTestSystem/issues/6), [#14](https://github.com/trungkien87/LabTestSystem/issues/14) | Hỏi maker |
| G-08 | Trung | Khoá Result File Mapping | Mỗi cặp **Equipment model × IPQC Content** có đúng một Result File Mapping, dùng chung mọi Equipment cùng model ([GLOSSARY](../../GLOSSARY.md)) | LL `Nikon`: "Người dùng config theo **ItemCode** để dữ liệu có thể đúng nhất". LL `SEM`: "Theo từng loại Content IPQC **+ ItemCode** cần được định nghĩa vị trí lấy dữ liệu khác nhau". Test `E5_004` ghi chú giải Kiểu LogType chờ xác nhận. **Đợt 3:** mapping VHX trong `readlog-vhx.md` chỉ khai theo nội dung (thư mục, ô), không có Item code, và khớp dữ liệu thật; nhưng Roughness có **7 form** (số điểm × số pcs) tuỳ Item ([ANA 3.4](LogfileSampleAnalysis_VI_20261128_Rev01.md)), và Nikon log có 47 dòng trong khi một công đoạn chỉ khai 4 | Quyết định: khoá mapping có thêm Item code hay không, hay thêm một "tham số hình dạng" (số điểm mỗi pcs, số pcs) chọn theo Item. Hỏi maker lý do (vị trí ô đổi theo từng sản phẩm?) | [#3](https://github.com/trungkien87/LabTestSystem/issues/3), [#17](https://github.com/trungkien87/LabTestSystem/issues/17) | Hỏi maker |
| G-09 | Trung | Cắt Lot từ Indication number | Hai mẫu regex (hàng sản xuất, hàng test/prototype), có hậu tố Split lot `-NN` ([SpecDraft §5.4](../spec/SpecDraft_VI_20261031_Rev01.md)) | WEB "Tạo yêu cầu" bước 2: Lot No "cắt chuỗi từ Indication Number, **bắt đầu từ sau ký tự B**" | Quy tắc "sau ký tự B" đúng với hàng sản xuất như `4M002401000B00094`, nhưng không xử lý mẫu `26B07400V2-001-02` và hậu tố `-02` (suy luận từ một câu mô tả). Maker đổi theo regex đã chốt | [#2](https://github.com/trungkien87/LabTestSystem/issues/2) | Hỏi maker |
| G-10 | Trung | Xoá cứng và Deactivate | IPQC Spec: không xoá, chỉ Deactivate ([#7](https://github.com/trungkien87/LabTestSystem/issues/7)). Mở rộng cho mọi master data đang là đề xuất, chưa chốt (Q19) | TC `E2_037`, `E2_038`, `D1_015` đến `D1_017`, UG `Rack` 5.x: **xoá thật** có hộp thoại xác nhận và lý do. Nội dung IPQC: `G1_101` đến `G1_103` xoá thật có lý do, `G1_105` **chặn xoá khi đã khai Tiêu chuẩn (Spec)**. Tủ: `F1_037`, `F1_038` xoá được khi chưa có tầng hoặc không có tầng Active, `F1_039` chặn khi có tầng Active. Chặn xoá khi đang được dùng cũng có ở `E1_026`, `E1_027`, `E5_050`. Chưa rõ xoá Nội dung IPQC chưa có Spec nhưng đã nằm trong Request cũ | Chốt phạm vi Deactivate. Phần "chặn xoá khi đang được dùng" và "bắt buộc lý do" của maker là hành vi tốt, nên giữ; bổ sung kiểm tra Request cũ | [#7](https://github.com/trungkien87/LabTestSystem/issues/7), [#10](https://github.com/trungkien87/LabTestSystem/issues/10) | Chờ quyết định #10 |
| G-11 | Thấp | Tên gọi | Thuật ngữ chuẩn: Laboratory Location, Production Process, Process Sequence, Measurement Order… Danh sách "Avoid" trong [GLOSSARY](../../GLOSSARY.md) | Tài liệu và nhãn UI dùng: **Khu vực / Khu vực đo / Vị trí / Bộ phận (Phòng ban)** (cho Location), **Công đoạn / Stage**, **Loại thiết bị**, **Nội dung đo** (IPQC Content), **Yêu cầu** (Request), **Mức ưu tiên**. **Đợt 2:** `BUG_016`, `BUG_017` đề xuất dịch cột và label **Sequence → "Mã công đoạn"**, trong khi Process Sequence là số thứ tự 4 chữ số trong Route, còn mã công đoạn (ví dụ `S22`) là mã Production Process: hai khái niệm khác nhau, nhãn đề xuất sẽ lẫn. "Order" → "Vị trí sắp xếp" là thứ tự hiển thị IPQC Content (`BUG_002`, `BUG_008`), khác **Measurement Order** (thứ tự phép đo trên một mẫu). `BUG_018`: thông báo hiện mã (`S22`, `F1L05`) thay vì tên | Lập bảng ánh xạ nhãn UI ↔ thuật ngữ chuẩn trong hồ sơ bàn giao; ghi rõ Sequence ≠ mã công đoạn và Order ≠ Measurement Order để maker không đặt nhãn lẫn | [#2](https://github.com/trungkien87/LabTestSystem/issues/2) | Mở |
| G-35 | Cao | Khoá mẫu theo vị trí dòng thay vì SN | Truy vết theo định danh mẫu ([#20](https://github.com/trungkien87/LabTestSystem/issues/20)); mỗi Attempt lưu dữ liệu theo pcs | **LOG Stiffener:** raw có cột `SN`, nhưng báo cáo xếp **theo thứ tự dòng của file**. Raw có ba cặp đo đảo thứ tự (SN 14 trước 13, 17 trước 16, 23 trước 22) nên theo SN chỉ khớp 26/32, theo dòng khớp 32/32: **6 mẫu (13, 14, 16, 17, 22, 23) mang số mẫu sai** trong báo cáo ([ANA 3.6](LogfileSampleAnalysis_VI_20261128_Rev01.md)). Cũng thấy: `SN` dòng đầu đầy đủ (`4S0310-00002-1`), các dòng sau chỉ số; định dạng không khớp hai regex Indication number của SpecDraft §5.4 | Maker khoá theo định danh trong file khi có, và cảnh báo nếu thứ tự lệch; ghi vào acceptance criteria. Hỏi phòng đo ý nghĩa của `4S0310-00002-1` (Lot hay Indication number) | [#20](https://github.com/trungkien87/LabTestSystem/issues/20), [#2](https://github.com/trungkien87/LabTestSystem/issues/2) | Hỏi maker |

### 3.2 Maker có, hồ sơ chưa có (B)

| ID | Mức | Chủ đề | Tài liệu maker nói | Khắc phục | Ticket | Trạng thái |
|---|---|---|---|---|---|---|
| G-12 | Trung | Calibration gate tối thiểu | WEB "Thiết bị đo": Equipment có **Hạn sử dụng (Calib Date)**, bắt buộc nhập; "nếu thiết bị hết hạn sử dụng thì hệ thống sẽ **chặn không cho phép đo** yêu cầu nào tại thiết bị này". TC chỉ kiểm bắt buộc nhập (`E6_022`, `E6_033`), **không kiểm hành vi chặn** | Ticket Calibration gate nhận đây làm baseline. Cần hỏi: ai nhập Calib Date và nguồn; chặn ở Service hay cả Web; có lịch sử calibration; có nhắc trước hạn; hành vi khi đang đo thì hết hạn | [#12](https://github.com/trungkien87/LabTestSystem/issues/12) | Hỏi maker |
| G-13 | Trung | Phạm vi dữ liệu | Ba nguồn của maker nói theo **phòng ban**: bản KB tháng 10 (Cài đặt phòng ban gán Vị trí + Công đoạn), WEB "Tiếp nhận yêu cầu" ("người dùng được phân vào phòng ban nào sẽ chỉ chọn được vị trí đo thuộc phòng ban đó"), và **TC `Summary` bản 20261126** có module D-II "Cài đặt Phòng ban", D-III "**Cài đặt Phân quyền theo phòng ban**". Các ca test lại viết theo **tài khoản** (`G1_004`, `G1_005`, `G1_100`, `G1_101`, `E9_037`, `E9_038`, `F1_075`, `F1_076`); chỉ `G1_004`, `G1_005` có kết quả (PASS) **Hồ sơ (đề xuất Q3, Q7):** **Đề xuất** (Q3, Q7): Data Scope hai chiều Production Process × Laboratory Location gắn trên **tài khoản**; Department không quyết định quyền ([#2](https://github.com/trungkien87/LabTestSystem/issues/2)) | Nhiều khả năng scope gắn ở Department, người dùng thừa hưởng qua phòng ban của mình. Nếu đúng thì trái quyết định "Department chỉ là thông tin" (#2) và Q3, Q7. Hỏi maker để xác nhận, kèm: một user thuộc mấy phòng ban, đổi phòng ban có đổi scope không. **Rev02 sửa:** Rev01 nghiêng về "theo tài khoản" | [#10](https://github.com/trungkien87/LabTestSystem/issues/10) | Hỏi maker |
| G-14 | Trung | Mức ưu tiên | WEB "Quản lý yêu cầu": Mức ưu tiên 3 cấp (1 Thấp, 2 Trung bình, 3 Cao), lọc theo cấp; WEB "Nhận yêu cầu": đổi được sau khi nhận mẫu, có hộp thoại xác nhận | Hồ sơ chưa có thuật ngữ và quy tắc. Cần chốt: có giữ không; ai được đổi (Permission); có ghi vết; ưu tiên ảnh hưởng gì (thứ tự đo, vị trí Rack, Estimated completion) | [#8](https://github.com/trungkien87/LabTestSystem/issues/8), [#9](https://github.com/trungkien87/LabTestSystem/issues/9) | Mở |
| G-15 | Trung | Điều kiện nhận mẫu và Rack | WEB "Nhận yêu cầu": nhận thành công khi (1) Rack nhận Stage của Request, (2) Rack nhận loại mẫu, (3) còn Position trống, (4) đúng phòng ban; hệ thống gợi ý Position. UG `Receive` 3.4.1: **không thể hoàn tác** việc nhận mẫu. **Đợt 2, TC `F1_Rack` bản 20261126** (76 ca, 69 chưa chạy, nên là **thiết kế dự kiến**, chưa kiểm chứng): Tủ có Khu vực, Tên tủ (duy nhất trong cùng Khu vực), Mã hệ thống `F1-RCK-xxxx`, "Công đoạn được phép" chọn nhiều và **được lưu khi để trống** (`F1_022`); Position mã `<Mã tủ>-<Tầng>-<Dòng>.<Cột>`; **sức chứa Position đếm theo số Request** (ví dụ "0 / 1 Request", `F1_062`); sơ đồ tô màu theo tỷ lệ: Trống (0), Đang dùng (<80%), Gần đầy (≥80%), Đầy (100%); nhận mẫu xong thì số yêu cầu tại Position tăng 1 (`F1_068`) | Đầu vào cho ticket thuật toán Rack: (a) đơn vị sức chứa là Request (khớp một vế của câu hỏi "max Qty = 10 là số mẫu hay số Request"), nhưng ví dụ chỉ có sức chứa 1, chưa thấy giá trị 10 trong requirement; (b) tủ không khai Công đoạn được phép có nhận mẫu nào không; (c) vẫn chưa có mô tả khi **hết chỗ**, **chọn Position bằng tay**, **giải phóng Position**, FIFO và sắp xếp lại. "Không hoàn tác" cần so với việc nhận nhầm | [#9](https://github.com/trungkien87/LabTestSystem/issues/9) | Mở |
| G-16 | Trung | Logfile ngoài MVP | LL có 13 sheet logic cho 9 Equipment type: VHX, Laser Microscope, Mitutoyo (TH1, TH2), T-King (TH1 đến TH4), **Nikon**, Roughness, Stiffener test, Force Gauge, SEM; sheet Peeling chưa có nội dung. `LL Summary` liệt kê 21 dòng (Drop Gauge xuất hiện hai lần), 11 dòng chưa có sheet: Coating thickness gauge, FTIR, Press Bonding, Impedance, Drop Gauge (×2), Heat cycle, XRF, Hot oil, XPS, High speed ball shear. Một số loại hiện **công nhân tự xử lý** (Nikon dùng VBA; Stiffener copy vào file template; SEM ghi trực tiếp vào file report) | **Đợt 3 đã có mẫu thô** cho VHX, Laser Microscope, T-King, Roughness, **Nikon**, Stiffener (phân tích ở [ANA](LogfileSampleAnalysis_VI_20261128_Rev01.md)). Còn thiếu: Mitutoyo, Force Gauge (thô), Peeling, SEM, T-King Guide hole, và **cặp (thô, báo cáo điền) cùng lot** cho Laser, Roughness, Nikon (G-39). Cập nhật fog "Logfile ngoài MVP": Nikon đã có mẫu | [#17](https://github.com/trungkien87/LabTestSystem/issues/17), [#3](https://github.com/trungkien87/LabTestSystem/issues/3) | Mở |
| G-17 | Thấp | Số mẫu theo Build | WEB "Tạo yêu cầu" bước 2 và 3: Build xác định hàng NPI hay Mass, từ đó có "số pcs cần đo" | Khớp hướng đề xuất Build Type ([#8](https://github.com/trungkien87/LabTestSystem/issues/8) Q7); dùng làm bằng chứng khi chốt | [#8](https://github.com/trungkien87/LabTestSystem/issues/8) | Chờ quyết định #8 |
| G-30 | Trung | Danh mục Kiểu LogType | **Hồ sơ có 4:** Template, VHX, Laser, Manual Input ([GLOSSARY](../../GLOSSARY.md), [SpecDraft §5.2](../spec/SpecDraft_VI_20261031_Rev01.md)). **Maker có 8:** Template, Per File, Laser, Grid, Mitutoyo, By Sheet, Manual Input, **Scan Input** (TC `Summary` bản 20261126, mục G-V đến G-XII, mỗi LogType một màn Cấu hình IPQC riêng). Chú giải LogType (`E5_004`, `E5_017`, `E5_034`) còn PENDING "chờ xác nhận khi test đến màn Config" ở cả bốn bản. Kiểu LogType gắn ở **Loại thiết bị** | Quyết định danh mục LogFile type chuẩn và phép ánh xạ: Per File có phải "CSV 1 pcs/file" của VHX ([#3](https://github.com/trungkien87/LabTestSystem/issues/3))? Grid, By Sheet, Mitutoyo, Scan Input có thêm vào không? Xin maker chú giải từng kiểu. **Đợt 3:** mẫu thật có ít nhất 6 dạng cấu trúc khác nhau (CSV mỗi pcs, ma trận nhãn dòng, Excel nhiều nhóm một dòng, khối xếp chồng, mỗi dòng một nội dung kèm dung sai, mỗi dòng một pcs; [ANA 4](LogfileSampleAnalysis_VI_20261128_Rev01.md)); chưa thể ánh xạ chắc vào 4 hay 8 kiểu | [#3](https://github.com/trungkien87/LabTestSystem/issues/3), [#17](https://github.com/trungkien87/LabTestSystem/issues/17) | Hỏi maker |
| G-33 | Thấp | Chức năng ngoài hồ sơ | `TC G1_089` đến `G1_099`: **Sao chép** Nội dung IPQC (bản sao có đuôi `_Copy`, vị trí cuối, các trường giống bản gốc). `BUG_019`: bỏ nút Tìm kiếm vì hệ thống tự lọc khi chọn điều kiện | Hồ sơ chưa có. Quyết định giữ hay bỏ; nếu giữ thì ghi quyền (Permission) cho Sao chép (maker đã gắn vào quyền Thêm mới, `G1_099`) | [#10](https://github.com/trungkien87/LabTestSystem/issues/10) | Mở |
| G-34 | Cao | Result File Mapping thiếu năng lực | **Mẫu thật** cần thêm: (1) **giá trị dẫn xuất bằng công thức**: VHX Taper = G/F và Base Cu = L − Q (kiểm chứng 6/6; công thức Base Cu chưa có trong tài liệu nào), Laser Etching factor; (2) **đổi hình dạng**: T-King một dòng 3 nhóm × 4 giá trị, xếp theo thứ tự K–N, G–J, C–F (6/6); (3) **khối bước nhảy**: Roughness 6 dòng mỗi pcs; (4) **khoá theo nhãn dòng**: Laser `B1-3`, Nikon `FAIxx` (thứ tự dòng không đơn điệu); (5) **bỏ qua phần không khai**: Nikon 4/47 dòng, VHX `PTH/DK`. Maker có cột "Công thức" và "Ô lấy giá trị" (readlog-vhx) nên (1) được nhắc, (2) đến (5) không thấy mô tả **Hồ sơ hiện có:** Result File Mapping = "vị trí ô, hàng, cột và chiều lấy dữ liệu" ([GLOSSARY](../../GLOSSARY.md)); SpecDraft §7.5 "đọc theo Result File Mapping" | Mở rộng định nghĩa Result File Mapping theo R1–R9 ở [ANA 5](LogfileSampleAnalysis_VI_20261128_Rev01.md); hỏi maker hệ thống hiện hỗ trợ những kiểu nào; không có chúng thì mỗi thiết bị cần mã riêng, khó bảo trì | [#3](https://github.com/trungkien87/LabTestSystem/issues/3), [#13](https://github.com/trungkien87/LabTestSystem/issues/13) | Hỏi maker |
| G-36 | Trung | Dung sai nằm trong file và báo cáo | **Nikon log** có `Nom.`, `UpperTol.`, `LowerTol.` mỗi dòng; theo chính dung sai đó có 3 giá trị ngoài chuẩn (`FAI53-1` pcs 12, 13; `FAI22` pcs 10). T-King: "Chuẩn" X/Y nhập tay theo WI. Roughness: USL/LSL trong template, **mâu thuẫn** (Sq "< 0.75um" ở khung Content nhưng USL Sq = 0.425). VHX: hàng `UCL`/`LCL` trong báo cáo thực chất là giới hạn spec ([ANA 3.5](LogfileSampleAnalysis_VI_20261128_Rev01.md)) **Hồ sơ hiện có:** IPQC Spec là nguồn phán định, lấy bản mới nhất lúc phán định ([#7](https://github.com/trungkien87/LabTestSystem/issues/7)) | Quyết định: dung sai trong file không dùng để phán định; nếu khác IPQC Spec thì cảnh báo hay chặn. Hỏi phòng đo nguồn dung sai trong Nikon log. Tên "UCL/LCL" ở báo cáo VHX khác nghĩa Control Limit trong hồ sơ | [#7](https://github.com/trungkien87/LabTestSystem/issues/7), [#3](https://github.com/trungkien87/LabTestSystem/issues/3) | Mở |
| G-37 | Trung | Dữ liệu nhập tay đi kèm phép đo | Báo cáo VHX có "Có xuất hiện lỗi bất thường?" (Y/N), "Mode lỗi", kiểm tra smear Y/N (Y thì Taper ≥ 0.8 mới tính, N thì bỏ Taper); Stiffener có kích thước A/B/C/Outer BR (32/32 mẫu, không có trong file thô); T-King có người đo, "Chuẩn" theo WI, "Trưởng ca double check"; mọi báo cáo có Item, Lot, Date, Machine. Báo cáo VHX ghi quy trình NG hiện tại "công nhân → Leader → Staff → QA manager" **Hồ sơ hiện có:** Hồ sơ chưa có mô hình cho trường nhập tay gắn với Measurement Step; quy trình NG ở [#11](https://github.com/trungkien87/LabTestSystem/issues/11) | Quyết định: loại trường nhập tay, bắt buộc theo IPQC Content hay không, điều kiện (ví dụ smear Y quyết định tính Taper), ai nhập. "Double check" của trưởng ca tương ứng bước Verify (#11) | [#11](https://github.com/trungkien87/LabTestSystem/issues/11), [#6](https://github.com/trungkien87/LabTestSystem/issues/6) | Mở |

### 3.3 Hồ sơ có, không thấy trong tài liệu maker (C)

Chỉ có nghĩa là **5 file này không nhắc**. Bản KB tháng 10 đã ghi nhận phần lớn là chưa có; chưa xác nhận lại được với hệ thống thực.

| ID | Mức | Hạng mục | Hồ sơ | Ghi chú | Ticket | Trạng thái |
|---|---|---|---|---|---|---|
| G-19 | Cao | Abnormal (Verify, Reject, Release, CSV qua SFTP sang Plus A, Abnormal Setting, escalation) | REQ-36, [#11](https://github.com/trungkien87/LabTestSystem/issues/11) | 5 file không nhắc Abnormal, SFTP, Plus A. Muốn kiểm Q14 (Reject vì đo sai) thì cần có luồng này | [#11](https://github.com/trungkien87/LabTestSystem/issues/11) | Hỏi maker |
| G-20 | Trung | Tích hợp Plus A, Training, WCS; lấy Routing từ Postgre Dashboard | [#2](https://github.com/trungkien87/LabTestSystem/issues/2), [#4](https://github.com/trungkien87/LabTestSystem/issues/4) | Không nhắc. Chứng chỉ Operator gắn Equipment model (Q18) chưa có chỗ trong mô hình của maker | [#4](https://github.com/trungkien87/LabTestSystem/issues/4) | Hỏi maker |
| G-21 | Trung | Đánh giá SPC rule, SPC Violation | [#19](https://github.com/trungkien87/LabTestSystem/issues/19), REQ-37 | TC `G1_053` đến `G1_055`: chọn một hoặc nhiều SPC Rule và có **chú giải từng Rule** (PASS). UG `IPQC Content` 3.7.1: mặc định Rule 1. Không thấy định nghĩa Rule 1–8 và việc đánh giá. Xin nội dung chú giải để làm đầu vào cho [#19](https://github.com/trungkien87/LabTestSystem/issues/19) | [#19](https://github.com/trungkien87/LabTestSystem/issues/19) | Hỏi maker |
| G-22 | Trung | Measurement Order, Ad-hoc Request, liên kết Split lot, thông báo cho PR | [#7](https://github.com/trungkien87/LabTestSystem/issues/7), [#2](https://github.com/trungkien87/LabTestSystem/issues/2), fog | Không nhắc | | Hỏi maker |

### 3.4 Lỗi hoặc mâu thuẫn trong tài liệu maker (D) và thiếu bằng chứng (E)

| ID | Loại | Mức | Mô tả | Khắc phục | Trạng thái |
|---|---|---|---|---|---|
| G-18 | D | Cao | **Hai bản tài liệu của maker mâu thuẫn:** khoá trùng Request (Stage + Indi + Sequence ở KB tháng 10, Mã máy + Indi ở WEB tháng 11); điều kiện huỷ (SpecDraft ghi "demo cho huỷ khi đã quá hạn" từ KB; WEB: chỉ huỷ khi `Đã yêu cầu`) | Hỏi maker bản nào đúng với hệ thống đang chạy; hoặc kiểm trên máy thật | Hỏi maker |
| G-23 | D | Trung | `TC` sheet `D2_User` và `Format` là test case của màn Máy (mã `E2_*`); màn Người dùng chưa có test case thật. Bản 20261126 `Summary` liệt kê D-II đến D-VI (Phòng ban, Phân quyền theo phòng ban, Người dùng, Đổi mật khẩu, Cài đặt chung) nhưng **không có sheet test nào** cho các mục này | Maker bổ sung test case Người dùng, Phòng ban, Phân quyền theo phòng ban, gồm đổi và reset mật khẩu (Q6) | Hỏi maker |
| G-24 | D | Thấp | `LL` sheet `Peeling strengh` không khai nội dung đo và lặp lại mô tả Stiffener; câu "Máy Stiffener Test có thể sử dụng logType là template" lặp trong `Force Gauge`, `Peeling strengh`, `SEM` | Maker sửa; không dùng 3 sheet này làm nguồn logic. **Đợt 3:** Stiffener, Force Gauge, Peeling, SEM vẫn chưa có file thô riêng (Force Gauge chỉ có báo cáo; LogicLog cho Stiffener khớp dữ liệu thật nhưng ba sheet kia không kiểm được) | Hỏi maker |
| G-25 | D | Trung | `TC E5_033` ghi PASS nhưng ghi chú "Chưa thực hiện", giữ nguyên ở cả bốn bản. Ca `A001`–`A005` chuyển PASS → PENDING ở bản 20261126, ghi chú "Chụp lại" (chụp lại ảnh), không rõ nguyên nhân (suy luận: liên quan `BUG_014`, `BUG_015` về dịch trang đăng nhập) | Coi mọi PASS của maker là tự khai; không dùng làm bằng chứng nghiệm thu | Hỏi maker |
| G-26 | E | Trung | **Cỡ phủ kiểm thử** (mục 2): đến bản 20261126 vẫn không ca nào cho tạo Request, nhận mẫu, Service, Judgement, SPC, Abnormal; thêm sheet `F1_Rack` nhưng 69/76 ca chưa chạy | Yêu cầu maker lập test case cho luồng MVP, acceptance criteria tham chiếu mã tiêu chí checklist (A1, C1…) | Mở |
| G-27 | E | Cao | **Môi trường test:** TC `A001` truy cập `10.212.9.242:8082`, cùng địa chỉ máy chủ có dữ liệu thật ở bản KB tháng 10 (F-06 ghi dữ liệu test lẫn dữ liệu thật). **Đợt 2:** Bug Note ghi cùng môi trường; `TC F1_044` ghi lịch sử Tủ "hiển thị cả dữ liệu từ 09/2026" khi test tháng 11, tức cơ sở dữ liệu đang test tích luỹ từ tháng 9. Tài khoản test `00000`, `01711` dùng mật khẩu `1` và `123456` | Suy luận, chưa xác nhận. Hỏi maker: test chạy trên môi trường nào; mật khẩu `1` có trên môi trường chạy thật không (vi phạm D7, D8). Quy tắc mật khẩu bản KB: ≥8 ký tự | Hỏi maker |
| G-28 | E | Trung | Hành vi chặn đo khi hết Calib Date, chặn Spec Not set, chặn Request chưa nhận mẫu: chỉ có trong mô tả (WEB, UG `Service Monitor` 3.1), không có test case | Kiểm khi có quyền truy cập máy thật | Mở |
| G-29 | D | Trung | **Mã ca không ổn định:** `E5_EquipmentType` có 14 mã lặp (`E5_042` đến `E5_055`) ở cả bốn bản; `G1_100` đến `G1_105` bị dùng cho hai ca khác nhau (phạm vi theo tài khoản và Xoá) từ bản 20261125; bản 20261124 đánh số lại 46 ca của `G1`; bỏ `E9_026` và `G1_094` giữa các bản không ghi lý do | Yêu cầu mã ca ổn định, không dùng lại, ghi lý do khi bỏ ca; không dùng mã ca của maker làm khoá truy vết hay RTM (A1, A5) | Hỏi maker |
| G-31 | D | Trung | **Lịch sử thay đổi (audit) thiếu trường và lỗi hiển thị**, theo chính test case của maker: `G1_106` (lịch sử Nội dung IPQC thiếu Vị trí sắp xếp, Nội dung (EN), Đơn vị kết quả đo), `G1_108` (lịch sử không hiển thị), `F1_042`, `F1_044` (lịch sử Tủ thiếu Công đoạn được phép và Mô tả, cột Số lượng tầng hiện `999999`, giá trị Thao tác hiện `insert/update/delete`); WEB tiêu đề "Lịch sử tổng quát (đang lỗi hiển thị)". Hồ sơ yêu cầu lịch sử theo trường ([#7](https://github.com/trungkien87/LabTestSystem/issues/7)) | Acceptance criteria: lịch sử ghi đủ mọi trường, giá trị trước và sau, người, thời điểm, lý do; có test đối chiếu từng trường | Hỏi maker |
| G-32 | D | Thấp | **Bug Note không đồng bộ:** `Summary` đếm 0 bug cho mọi module trong khi sheet `Bug_Note` có 19; không điền Mức độ; mọi bug ở trạng thái Open; danh mục có loại "Lỗi phân quyền" nhưng chưa có bug nào ghi (mục 2.2) | Maker duy trì bug tracker có trạng thái, mức độ, ngày fix và retest; cung cấp bản cập nhật định kỳ để theo dõi G-01 đến G-33 | Hỏi maker |
| G-38 | E | Trung | **File thô không có định danh và không thống nhất định dạng** (LOG, [ANA 2](LogfileSampleAnalysis_VI_20261128_Rev01.md)): không file nào mang Request, Item, Lot, Equipment hay Operator ngoài tên file và thư mục (VHX `n.csv` = pcs n; Roughness tên file kiểu `4M0024-00367-75528-OK 2 SHIFT-4D-6PT-N0.6`, quy ước không ghi). Ba kiểu ngày/giờ (`9/10/2026 3:58 AM`, `20241225_12:08:58`, datetime Excel), hai dấu thập phân (Laser dùng dấu phẩy trong chuỗi có nháy), hai mã hoá (VHX ISO-8859-1). Ngày `9/10/2026` không phân biệt được 10/9 hay 9/10 | Ghi quy ước thư mục và tên file vào hồ sơ; mapping khai mã hoá, dấu thập phân, định dạng ngày (R7); Service ghi thời điểm đọc của hệ thống, không dựa vào ngày trong file | Hỏi maker |
| G-39 | E | Trung | **Mẫu thiếu hoặc không sạch** (LOG): VHX `PTH/DK` là dữ liệu năm 2024, báo cáo không dùng, hai file trùng byte; `BVH BS` rỗng; Roughness raw trùng byte với template; hai template Stiffener trùng byte (10,5 MB); **file Nikon nằm trong thư mục Roughness**; Laser raw và template khác lot (10/2 208 ô trùng); Roughness, Nikon template trống; zip số 3 (Mitutoyo) và 5 (Nikon) không có. Không có Mitutoyo, Force Gauge (thô), Peeling, SEM, T-King Guide hole | Xin cặp (thô, báo cáo điền) cùng lot cho Laser, Roughness, Nikon và các loại còn thiếu; xác nhận "Roughness meter" và "Zygo" là một | Mở |

## 4. Sửa báo cáo và spec trước đó

Không sửa file Rev cũ. Các chỗ sau cần cập nhật khi chốt. Ba dòng đầu là **sai sót của Rev01** do đợt 2 làm lộ ra; hai dòng cuối bảng là **cập nhật từ đợt 3**.

| Tài liệu | Chỗ | Đang ghi | Cần sửa |
|---|---|---|---|
| `MakerGapReport` Rev01, mục 2 | Số ca test | "487 ca có mã", PASS 363 | Đúng nếu đếm dòng; số mã duy nhất là 472 vì 14 mã `E5_*` lặp (mục 2.1) |
| `MakerGapReport` Rev01, G-02 | Giới hạn đo lại | Chỉ ở Service từng PC | Có thêm trường "Số lần đo tối đa" trên Web (Loại thiết bị), mặc định 0 |
| `MakerGapReport` Rev01, G-13 | Nơi gắn phạm vi | Nghiêng về theo tài khoản | Nhiều khả năng theo Phòng ban (TC `Summary` bản 20261126) |
| `MakerDemoReview` Rev01, mục 1 điểm 2 và mục 6 (#12) | Calibration gate | "Chưa có" | Có Calib Date chặn đo (G-12), chưa rõ nguồn và hành vi; theo [WEB](../source/maker-docs/SEEV-SSG_HDSD_Lab_Test_System_2026_Website-1114/content.md) mục "Quản lý thiết bị đo" |
| `MakerDemoReview` Rev01, mục 3 (REQ 18–21) | Chặn trùng | Stage + Indi + Sequence | Hai nguồn maker mâu thuẫn (G-01, G-18) |
| `MakerDemoReview` Rev01, mục 6 (#10) | Phạm vi theo phòng ban | "Phòng ban giới hạn Vị trí + Công đoạn" | Test case cho thấy phạm vi theo tài khoản (G-13); chưa rõ cái nào đúng |
| [SpecDraft](../spec/SpecDraft_VI_20261031_Rev01.md) §7.3 | `[khác demo]` "Demo cho huỷ khi đã quá hạn" | Từ KB tháng 10 | WEB tháng 11 nói chỉ huỷ khi `Đã yêu cầu` (G-02, G-18) |
| Fog trong map: "Logfile của các Equipment type ngoài MVP" | "Nikon (không có mẫu…)" | | Nikon đã có mô tả logic (G-16) và **mẫu thô** (đợt 3, G-39) |
| `MakerGapReport` Rev02, G-16 | Mẫu logfile | "LL chỉ mô tả, chưa kèm file mẫu" | Đợt 3 đã có mẫu thô cho 6 loại thiết bị |
| Research ticket #3 (`logfile-formats-by-equipment-type.md`) | T-King | "16 giá trị … chưa có cách quy đổi sang đường kính lỗ"; Nikon, Zygo "không có mẫu" | Mẫu CL sau bóc có 12 giá trị và quy đổi chỉ là đổi hình dạng (K–N, G–J, C–F); 16 giá trị (Guide hole) vẫn chưa có mẫu thô; Nikon có `NikonLog` |

## 5. Điểm khớp (đã đối chiếu, không có gap)

| Chủ đề | Hồ sơ | Tài liệu maker |
|---|---|---|
| Mã Request | `RYYMMDD_XXXX`, tối đa 9999 mỗi ngày ([SpecDraft §7.2.3](../spec/SpecDraft_VI_20261031_Rev01.md)) | WEB "Tìm kiếm yêu cầu": đúng định dạng này |
| Bắt đầu đo | Scan Request No rồi Mã nhân viên | SW bước 1, 2; UG `Service Monitor` 3.1, 3.2 (khớp REQ-29; xem G-04 về xác thực) |
| Chỉ nhận Request đã nhận mẫu | REQ-28 | UG `Service Monitor` 3.1 |
| Đọc lỗi | Không tạo Attempt, bước vẫn `Measuring` ([#6](https://github.com/trungkien87/LabTestSystem/issues/6)) | UG `Service Monitor` 3.8.2 |
| Làm mới đưa về `Received` | Có, kèm xác nhận | SW bước 4; UG `Service Monitor` 5.4.1 |
| Cờ "Nhận mẫu" theo Location | Location bật nhận mẫu mới nhận được | TC `E9_019`, `E9_020` |
| Xem kết quả các lần đo trước | Mọi Attempt được giữ | SW; UG `History Result` 4.4.1; WEB "Xem thông tin chi tiết" |
| Lý do thay đổi và lịch sử theo bản ghi | Có audit | WEB (mọi màn master data): bắt buộc "Lý do", có lịch sử gồm Mã nhân viên và Ngày tạo |
| Cấu trúc thư mục server | REQ-34 | UG `Service Monitor` 3.7 (đọc tệp sao chép từ Local sang Server) |
| Chặn xoá khi đang được dùng | Không để lại dữ liệu mồ côi | TC `G1_105` (Nội dung IPQC đã khai Spec), `F1_039` (Tủ có tầng Active), `E1_026`, `E1_027`, `E5_050` |
| Mã tủ và vị trí tự sinh, duy nhất | REQ-11 đến 13 | TC `F1_026` (`F1-RCK-xxxx`), `F1_062` (`<Mã tủ>-<Tầng>-<Dòng>.<Cột>`) |
| Cấu hình đọc VHX: thư mục, ô lấy giá trị, công thức Taper | `readlog-vhx.md` | LOG `01-vhx`: `BVH NBS\DK` C6/C7, `DODAY` C6–C13, Taper `#3/#2`; **khớp 6/6 mẫu** ([ANA 3.1](LogfileSampleAnalysis_VI_20261128_Rev01.md)) |
| Logfile Stiffener: Maxamplitude ở cột I, Natural Frequency ở cột J, 32 pcs | LL `Stiffener test` | LOG `07-stiffener-test`: đúng cột, đúng 32 dòng; khớp báo cáo 32/32 theo dòng |
| Laser Microscope: không đo điểm 4 | LL `Laser Microscope` | LOG `02-laser-microscope`: nhóm B1, B2, B3, B5, B6, B7, không có B4 |
| Nikon: FAI24, FAI25, FAI53-1, FAI53-2 × 16 pcs | LL `Nikon` | LOG `06-roughness-meter/NikonLog.csv`: cả 4 nhãn có mặt, 16 cột pcs |
| Quy trình báo NG tại chỗ: công nhân, Leader, Staff, QA manager | Hướng #11 (Verify bởi leader, escalation) | Ghi chú cuối khối báo cáo VHX (hàng 158) |

## 6. Việc cần làm

### 6.1 Với maker (gửi câu hỏi)

Mỗi câu gắn mã gap để theo dõi.

1. Khoá trùng Request và điều kiện huỷ trên hệ thống đang chạy là gì? (G-01, G-02, G-18)
2. "Số lần đo lại tối đa" nằm ở Service từng PC. Có audit không? Đổi được lên Web không? (G-02)
3. Request đã OK có đo lại được không? Giới hạn gì? (G-03)
4. Scan Mã nhân viên có xác thực gì không? Có dùng chung tài khoản máy không? (G-04)
5. Kiểm tra quyền ở server hay chỉ ở giao diện? Có test gọi trực tiếp API không? (G-05)
6. Mô hình thiết bị: "Loại thiết bị" tương ứng Equipment type hay Equipment model? Có hãng, dòng máy không? (G-06)
7. Phạm vi Công đoạn và Khu vực gắn ở tài khoản hay phòng ban? (G-13)
8. Vì sao vị trí lấy dữ liệu logfile đổi theo Item code? (G-08)
9. Calib Date: ai nhập, chặn ở đâu, có lịch sử không? (G-12)
10. Nội dung chú giải SPC Rule 1–8 và file logfile thô cho các thiết bị đã có logic. (G-21, G-16)
11. Test case chạy trên môi trường nào? Mật khẩu `1` có trên môi trường thật không? (G-27)
12. Bổ sung test case cho Tạo Request, Nhận mẫu, Service, Judgement, Người dùng, Phòng ban; sửa các ca ghi PASS nhưng chưa thực hiện. (G-23, G-25, G-26)
13. "Số lần đo tối đa" ở Loại thiết bị (Web) và ở Service: cái nào có hiệu lực? Giá trị 0 nghĩa là gì? (G-02)
14. Kiểu LogType: chú giải từng kiểu trong 8 kiểu, Per File tương ứng kiểu nào của VHX, Scan Input dùng khi nào. (G-30)
15. Phạm vi dữ liệu: một user thuộc mấy phòng ban, đổi phòng ban có đổi scope không. (G-13)
16. Sức chứa Position: giá trị mặc định, vì sao ví dụ là 1 Request, tủ không khai Công đoạn được phép nhận gì. (G-15)
17. Mã ca ổn định, ghi lý do bỏ ca, sửa lịch sử thiếu trường. (G-29, G-31)
18. Hệ thống hiện hỗ trợ những kiểu mapping nào: công thức dẫn xuất, đổi hình dạng, khối bước nhảy, nhãn dòng, khoá SN? Công thức Base Cu (VHX) và Etching factor (Laser) là gì? (G-34)
19. Stiffener: báo cáo gán số mẫu theo dòng hay theo SN; `4S0310-00002-1` là Lot hay Indication number; cột cuối không tên trong CSV là gì? (G-35)
20. Dung sai trong Nikon log lấy từ đâu; hệ thống dùng dung sai nào để phán định? (G-36)
21. Trường nhập tay trong báo cáo (lỗi bất thường, mode lỗi, smear, kích thước) có nằm trong hệ thống không? (G-37)
22. Quy ước tên file và thư mục (Roughness, VHX); xin cặp (thô, báo cáo điền) cùng lot cho Laser, Roughness, Nikon, cùng mẫu Mitutoyo, Force Gauge, Peeling, SEM, T-King Guide hole. (G-38, G-39)

### 6.2 Với chủ dự án (quyết định)

| Quyết định | Gap | Ticket |
|---|---|---|
| Đo lại sau Attempt OK: cho hay không | G-03 | [#6](https://github.com/trungkien87/LabTestSystem/issues/6) (mở lại) |
| Có giữ Mức ưu tiên 3 cấp không, ai được đổi | G-14 | [#8](https://github.com/trungkien87/LabTestSystem/issues/8) |
| Khoá Result File Mapping có Item code không | G-08 | [#3](https://github.com/trungkien87/LabTestSystem/issues/3) (mở lại) |
| Deactivate cho mọi master data hay chỉ Spec | G-10 | [#10](https://github.com/trungkien87/LabTestSystem/issues/10) (Q19) |
| Cách ánh xạ "Loại thiết bị" của maker sang type, brand, model | G-06 | [#13](https://github.com/trungkien87/LabTestSystem/issues/13) |
| Danh mục LogFile type chuẩn: 4 hay 8 kiểu | G-30 | [#3](https://github.com/trungkien87/LabTestSystem/issues/3) (mở lại) |
| Có giữ chức năng Sao chép Nội dung IPQC không | G-33 | [#10](https://github.com/trungkien87/LabTestSystem/issues/10) |
| Phạm vi Result File Mapping (R1–R9 ở ANA 5): công thức, đổi hình dạng, khối bước nhảy, khoá SN | G-34, G-35 | [#3](https://github.com/trungkien87/LabTestSystem/issues/3) (mở lại), [#13](https://github.com/trungkien87/LabTestSystem/issues/13) |
| Xử lý dung sai nằm trong file (bỏ qua, cảnh báo hay chặn) | G-36 | [#7](https://github.com/trungkien87/LabTestSystem/issues/7) |
| Mô hình trường nhập tay đi kèm phép đo | G-37 | [#6](https://github.com/trungkien87/LabTestSystem/issues/6), [#11](https://github.com/trungkien87/LabTestSystem/issues/11) |

### 6.3 Với ticket đang mở, cập nhật khi tới lượt

- [#10](https://github.com/trungkien87/LabTestSystem/issues/10) Phân quyền: G-04, G-05, G-10, G-13 làm bằng chứng cho Q12, Q15, Q19.
- [#12](https://github.com/trungkien87/LabTestSystem/issues/12) Calibration: G-12 là baseline.
- [#9](https://github.com/trungkien87/LabTestSystem/issues/9) Rack: G-14, G-15 (đợt 2: đơn vị sức chứa là Request).
- [#17](https://github.com/trungkien87/LabTestSystem/issues/17) Mẫu logfile: G-16, G-24, G-30, G-38, G-39 (đợt 3 đã có mẫu thô cho 6 loại).
- [#3](https://github.com/trungkien87/LabTestSystem/issues/3) Định dạng logfile: G-30, G-34 (mở lại để mở rộng định nghĩa mapping).
- [#20](https://github.com/trungkien87/LabTestSystem/issues/20) Truy vết theo Sample ID: G-35.
- [#19](https://github.com/trungkien87/LabTestSystem/issues/19) SPC rule: G-21.

Chưa ghi comment nào lên ticket; việc này làm khi tới lượt từng ticket hoặc khi chủ dự án yêu cầu.

## 7. Quy trình cập nhật khi có file mới

1. Chuyển file vào [docs/source/maker-docs/](../source/maker-docs/README.md) thành một **đợt** mới (một commit riêng, ghi sha256).
2. Với mỗi gap đã có: kiểm lại, đổi **Trạng thái**; nếu file mới chứa bản sửa thì ghi "Đã khắc phục" kèm vị trí trích.
3. Với điều mới phát hiện: thêm dòng với **ID tiếp theo** (G-29, …), không đánh lại số cũ.
4. Cập nhật mục 2 (số liệu test) nếu có test case mới, mục 4 (sửa spec) và mục 5 (điểm khớp).
5. Tăng Rev, đổi ngày trong tên file và dòng **Version**, thêm dòng vào bảng dưới. Rev cũ giữ nguyên.

### Lịch sử bản

| Rev | Ngày | Nội dung |
|---|---|---|
| Rev01 | 2026-11-28 | Đợt 1: 5 file (TestCase 20261124, User Guide, LogicLog 20261111, HDSD Software 1113, HDSD Website 1114). 28 gap, G-01 đến G-28 |
| Rev02 | 2026-11-28 | Đợt 2: TestCase 20261123, 20261125, 20261126 và Lab_Test_Bug_Note. Thêm G-29 đến G-33; sửa G-02, G-10, G-11, G-13, G-15, G-23, G-25, G-26, G-27; sửa số liệu mục 2 và thêm chuỗi phiên bản, bug note. 33 gap |
| Rev03 | 2026-11-28 | Đợt 3: 5 zip mẫu logfile thô và template (VHX, Laser Microscope, T-King, Roughness meter kèm Nikon, Stiffener test kèm Force Gauge). Thêm G-34 đến G-39; bổ sung bằng chứng cho G-08, G-16, G-24, G-30; thêm mục 2.4, lớp "Mẫu thực tế của phòng đo", điểm khớp và câu hỏi 18–22. 39 gap |
