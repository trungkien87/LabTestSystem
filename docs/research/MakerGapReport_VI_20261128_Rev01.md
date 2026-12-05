# Đối chiếu tài liệu maker (đợt 1) với nguồn, quyết định đã chốt và hệ thống thực tế

**Version:** 20261128 Rev.01 · **Phạm vi:** đợt 1 nhận 2026-11-28, 5 file ([docs/source/maker-docs/](../source/maker-docs/README.md)) · **Map:** [#1](https://github.com/trungkien87/LabTestSystem/issues/1)

Báo cáo này **sống**: mỗi lần có file mới từ maker, thêm dòng vào bảng gap, đổi trạng thái, tăng Rev và đổi ngày (mục 7). Bổ sung và sửa cho [MakerDemoReview_VI_20261028_Rev01.md](MakerDemoReview_VI_20261028_Rev01.md); báo cáo cũ giữ nguyên, các chỗ sửa nằm ở mục 4.

## 0. Cách đọc

### 0.1 Ba lớp được đối chiếu

| Lớp | Là gì | Nguồn |
|---|---|---|
| **Hồ sơ** | Điều ta muốn: requirement `REQ-01…37`, Concept, và quyết định đã chốt | `docs/source/`, [`GLOSSARY.md`](../../GLOSSARY.md), resolution ticket #2, #3, #5, #6, #7, #11, [`SpecDraft`](../spec/SpecDraft_VI_20261031_Rev01.md) |
| **Tài liệu maker** | Điều maker **mô tả** về hệ thống | 5 file đợt 1 |
| **Hệ thống thực tế** | Điều hệ thống **làm thật** | **Chưa có.** Không có quyền truy cập web, Service hay database của maker (ticket [#5](https://github.com/trungkien87/LabTestSystem/issues/5)) |

**Giới hạn quan trọng:** "hệ thống thực tế" ở đây chỉ được suy ra từ tài liệu và test case do maker tự viết, tự chấm PASS/FAIL. Báo cáo này **chưa xác minh** hành vi nào bằng cách chạy hệ thống, và **chưa xem 1 350 ảnh** trong các file gốc. Mọi gap loại "hành vi" cần xác nhận lại với maker hoặc trên máy thật (mục 6).

### 0.2 Viết tắt nguồn

| Mã | File | Vị trí trích |
|---|---|---|
| **TC** | `TestCase_Lab_Test_20261124` | `Sheet / mã ca`, ví dụ `TC G1_004` |
| **UG** | `User_Guide__Lab_Test_System_2026` | `Sheet / bước`, ví dụ `UG Receive 3.4.1` |
| **LL** | `Lab_Test_System_LogicLog-20261111` | `Sheet`, ví dụ `LL Nikon` |
| **SW** | `HDSD_..._Software-1113` | Mục |
| **WEB** | `HDSD_..._Website-1114` | Mục |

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

1. **Tài liệu maker mô tả cả master data lẫn luồng Request → Receive → Service**, nhưng test case chỉ phủ phần master data (mục 2). Chưa có bằng chứng kiểm thử nào cho tạo Request, nhận mẫu, đo, Judgement, Abnormal.
2. **Có 9 gap loại A (G-01 đến G-09) cần quyết định hoặc change request.** Mức Cao (G-01 đến G-06): khoá trùng Request, giới hạn đo lại đặt trên từng PC, đo lại sau khi đã OK, định danh người đo không xác thực, phân quyền chỉ kiểm ở giao diện, mô hình thiết bị không có Equipment model. Mức Trung (G-07 đến G-09): đơn vị dòng con, khoá Result File Mapping có Item code, cách cắt Lot.
3. **Sửa báo cáo tháng 10:** tài liệu ghi hệ thống đã có Calib Date chặn đo khi hết hạn (G-12) và phạm vi Công đoạn × Khu vực áp theo tài khoản (G-13). Nếu maker xác nhận, hai ticket Calibration gate và Phân quyền không phải bắt đầu từ con số không.
4. **Maker tự mâu thuẫn ở ít nhất hai chỗ** giữa bản tháng 10 và tháng 11 (khoá trùng Request, điều kiện huỷ). Cần maker xác nhận bản nào đúng với hệ thống đang chạy.
5. **Tài liệu cần sửa trong repo khi các gap này được chốt:** `SpecDraft` §7.2.2, §7.3, §7.5 và `MakerDemoReview` mục 3, 6 (mục 4).

## 2. Độ tin cậy của test case maker

Số liệu đếm từ [TC](../source/maker-docs/SEEV-SSG_TestCase_Lab_Test_20261124/01-summary.md), mọi kết quả do maker **tự khai**:

| Chỉ số | Giá trị |
|---|---|
| Ca có mã (không tính sheet `D2_User` và `Format`, xem dưới) | 487 |
| PASS | 363 |
| FAIL | 22 |
| PENDING | 22 |
| N/A | 10 |
| Chưa điền kết quả | 70 |
| FAIL/PENDING có ghi yêu cầu thay đổi, trong đó liên quan nhãn, thông báo, dịch, icon | 43, trong đó 38 |

**Module có test case:** Đăng nhập (A), Vai trò (D-I), Công đoạn, Máy, Danh mục, Nhóm thiết bị, Loại thiết bị, Thiết bị (E-I đến E-VI), Khu vực đo (E-IX), Nội dung IPQC (G-I). Theo `Summary`, các module sau **chưa có test case, trạng thái trống:** Trang chủ, toàn bộ nhóm B (Yêu cầu, Tạo yêu cầu, Tiếp nhận, Chi tiết), C (Biểu đồ SPC), D-II đến D-V, E-VII (Build), E-VIII (Item), F (Tủ, Tầng, Vị trí), G-II đến G-VI (Cấu hình IPQC, Spec), H (Service).

**Điểm cần lưu ý:**
- Sheet `D2_User` (55 ca) và `Format` (55 ca) mang mã `E2_*` và nội dung của màn **Máy**; màn Người dùng chưa có test case thật.
- `TC E5_033` (phân quyền Khu vực khác) ghi **PASS** nhưng ô ghi chú là "Chưa thực hiện".
- Các ca phạm vi theo tài khoản `G1_100`, `G1_101`, `G1_102`, `E9_037`, `E9_038` **chưa có kết quả**.
- 38/43 yêu cầu thay đổi là dịch nhãn và thông báo sang tiếng Việt. Tín hiệu tốt là maker đang xử lý tiêu chí F1; ngược lại **chưa thấy test cho giao diện tiếng Anh**, trong khi F1 yêu cầu cả hai.

## 3. Bảng gap

Trạng thái: **Mở** (chưa xử lý) · **Hỏi maker** (cần xác nhận) · **Chờ quyết định #n** (ticket đang mở) · **Đã chốt #n** · **Đã khắc phục**.

### 3.1 Khác quyết định đã chốt hoặc đang chốt (A)

| ID | Mức | Chủ đề | Hồ sơ nói | Tài liệu maker nói | Khắc phục | Ticket | Trạng thái |
|---|---|---|---|---|---|---|---|
| G-01 | Cao | Khoá trùng Request | Khoá = **Indication number + Process Sequence**. Request trước `Completed` OK thì cảnh báo, bắt nhập lý do lấy mẫu lại, vẫn cho tạo; `Completed` NG thì cho tạo; `Cancelled` không tính ([SpecDraft §7.2.2](../spec/SpecDraft_VI_20261031_Rev01.md)) | WEB "Tạo yêu cầu": mỗi tổ hợp **Mã máy + Indi Number chỉ tạo 1 lần**, huỷ rồi mới tạo lại. Bản KB tháng 10 ghi khoá Stage + Indi + Sequence (xem G-18) | Maker đổi khoá và thêm đường lấy mẫu lại sau Completed theo SpecDraft §7.2.2; đưa thành acceptance criteria | [#2](https://github.com/trungkien87/LabTestSystem/issues/2), [#6](https://github.com/trungkien87/LabTestSystem/issues/6) | Hỏi maker |
| G-02 | Cao | Giới hạn đo lại | **Max attempts theo Equipment model**, mặc định 3, sửa bằng Permission trên Web, có audit ([#6](https://github.com/trungkien87/LabTestSystem/issues/6)) | UG `Service Configuration` bước 8: "Số lần đo lại tối đa" **nhập trên Service ở từng PC**, cùng Location, Equipment Type, Equipment, đường dẫn Local/Server | Chuyển cấu hình lên Web; Service chỉ đọc. Nếu không: ai có quyền cài trên PC đo đều nâng được giới hạn, không có audit | [#6](https://github.com/trungkien87/LabTestSystem/issues/6), [#10](https://github.com/trungkien87/LabTestSystem/issues/10) | Hỏi maker |
| G-03 | Cao | Đo lại sau khi đã OK | `Đo lại` và `Chốt NG` chỉ đưa ra **sau Attempt NG** ([SpecDraft §7.5](../spec/SpecDraft_VI_20261031_Rev01.md)). Chưa có câu cấm tường minh việc đo lại sau Attempt OK | UG `Service Monitor` 4.1 đến 4.3: Request **đã đo thành công** vẫn hiện hộp thoại xác nhận đo lại, giới hạn bởi số lần cài đặt | **Chốt tường minh** trong hồ sơ: đo lại sau OK có được không. Nếu không: maker chặn. Nếu có: cần lý do, Permission và ghi vết, vì đo tới khi OK làm phán định mất khách quan | [#6](https://github.com/trungkien87/LabTestSystem/issues/6) | Mở |
| G-04 | Cao | Định danh người đo ở Service | Mọi Attempt truy được người đo; đăng nhập cá nhân; log out sau mỗi Measurement Step (đề xuất Q10, Q15, đang chờ xác nhận) | SW bước 2, UG `Service Monitor` 3.2, 4.4.1: chỉ **scan Mã nhân viên**, không thấy mật khẩu hay xác thực | Thêm xác thực (thẻ + PIN/mật khẩu) và tự log out theo Measurement Step. Không có bước này, ai biết mã nhân viên cũng đo thay được, làm mất mục đích truy vết và không đáp ứng tinh thần tiêu chí D1 (xác thực) | [#10](https://github.com/trungkien87/LabTestSystem/issues/10) | Chờ quyết định #10 |
| G-05 | Cao | Kiểm tra quyền phía server | Mọi API kiểm tra Permission và Data Scope ở server; test IDOR và privilege escalation không ca nào thành công (đề xuất Q12, tiêu chí D2 Bắt buộc) | TC `D1_019` đến `D1_023`: chỉ kiểm tra **nút thao tác bị ẩn** theo quyền. Không có ca nào gọi trực tiếp URL/API hoặc đổi ID | Maker thêm test phân quyền ở tầng API; chạy pentest phần authorization. Ví dụ lỗi "chỉ ẩn nút ở UI" trong chính checklist D2 khớp trường hợp này | [#10](https://github.com/trungkien87/LabTestSystem/issues/10), [#18](https://github.com/trungkien87/LabTestSystem/issues/18) | Chờ quyết định #10 |
| G-06 | Cao | Mô hình thiết bị | Equipment **type > brand > model**; Result File Mapping, Max attempts và danh sách model được phép theo **Equipment model** ([GLOSSARY](../../GLOSSARY.md), #2, #3, #6) | Thứ bậc **Danh mục > Nhóm thiết bị > Loại thiết bị > Thiết bị**. WEB "Thiết bị đo" bước 4: "Chọn **Loại thiết bị** để xác định thiết bị này đo **loại log** nào". Ví dụ Loại thiết bị trong test: `Crosscut & VHX`, `Mitutoyo`, `VHX`, `Roughness Meter`. **Không thấy khái niệm brand hay model** trong 5 file | Quyết định ánh xạ "Loại thiết bị" của maker sang Equipment type, brand, model (một Loại của maker có thể là một model hoặc một cặp thiết bị + kiểu log); maker đề xuất cách chuyển | [#2](https://github.com/trungkien87/LabTestSystem/issues/2), [#3](https://github.com/trungkien87/LabTestSystem/issues/3), [#13](https://github.com/trungkien87/LabTestSystem/issues/13) | Hỏi maker |
| G-07 | Trung | Đơn vị dòng con và trạng thái | Dòng con của Request là **Measurement Step**, ứng một IPQC Content; Status Step 6 giá trị; Status Request 4 giá trị; Overdue là cờ ([#6](https://github.com/trungkien87/LabTestSystem/issues/6)) | UG `Receive` 4.3: "**1 Equipment Type = 1 Detail** của Request". UG `Receive` 3.5.1: nhận mẫu đổi Request `Requested → Received`. Service scan **Request No**, không chọn bước. Bản KB tháng 10: "Quá hạn" là trạng thái riêng | Thêm vào spec bảng ánh xạ Detail của maker ↔ Measurement Step; làm rõ Measurement Order và Attempt có biểu diễn được không. Acceptance criteria dùng thuật ngữ của hồ sơ | [#6](https://github.com/trungkien87/LabTestSystem/issues/6), [#14](https://github.com/trungkien87/LabTestSystem/issues/14) | Hỏi maker |
| G-08 | Trung | Khoá Result File Mapping | Mỗi cặp **Equipment model × IPQC Content** có đúng một Result File Mapping, dùng chung mọi Equipment cùng model ([GLOSSARY](../../GLOSSARY.md)) | LL `Nikon`: "Người dùng config theo **ItemCode** để dữ liệu có thể đúng nhất". LL `SEM`: "Theo từng loại Content IPQC **+ ItemCode** cần được định nghĩa vị trí lấy dữ liệu khác nhau". Test `E5_004` ghi chú giải Kiểu LogType chờ xác nhận | Quyết định: khoá mapping có thêm Item code hay không (số lượng cấu hình tăng theo số Item code). Hỏi maker lý do (vị trí ô đổi theo từng sản phẩm?) | [#3](https://github.com/trungkien87/LabTestSystem/issues/3), [#17](https://github.com/trungkien87/LabTestSystem/issues/17) | Hỏi maker |
| G-09 | Trung | Cắt Lot từ Indication number | Hai mẫu regex (hàng sản xuất, hàng test/prototype), có hậu tố Split lot `-NN` ([SpecDraft §5.4](../spec/SpecDraft_VI_20261031_Rev01.md)) | WEB "Tạo yêu cầu" bước 2: Lot No "cắt chuỗi từ Indication Number, **bắt đầu từ sau ký tự B**" | Quy tắc "sau ký tự B" đúng với hàng sản xuất như `4M002401000B00094`, nhưng không xử lý mẫu `26B07400V2-001-02` và hậu tố `-02` (suy luận từ một câu mô tả). Maker đổi theo regex đã chốt | [#2](https://github.com/trungkien87/LabTestSystem/issues/2) | Hỏi maker |
| G-10 | Trung | Xoá cứng và Deactivate | IPQC Spec: không xoá, chỉ Deactivate ([#7](https://github.com/trungkien87/LabTestSystem/issues/7)). Mở rộng cho mọi master data đang là đề xuất, chưa chốt (Q19) | TC `E2_037`, `E2_038`, `D1_015` đến `D1_017`, UG `Rack` 5.x: **xoá thật** có hộp thoại xác nhận và lý do; chặn xoá khi đang được dùng (`E1_026`, `E1_027`, `E5_050`) | Chốt phạm vi Deactivate. Phần "chặn xoá khi đang được dùng" và "bắt buộc lý do" của maker là hành vi tốt, nên giữ | [#7](https://github.com/trungkien87/LabTestSystem/issues/7), [#10](https://github.com/trungkien87/LabTestSystem/issues/10) | Chờ quyết định #10 |
| G-11 | Thấp | Tên gọi | Thuật ngữ chuẩn: Laboratory Location, Production Process, Equipment type… Danh sách "Avoid" trong [GLOSSARY](../../GLOSSARY.md) | Tài liệu và nhãn UI dùng: **Khu vực / Khu vực đo / Vị trí / Bộ phận (Phòng ban)** (cho Location), **Công đoạn / Stage**, **Loại thiết bị**, **Nội dung đo** (IPQC Content), **Yêu cầu** (Request), **Mức ưu tiên** | Lập bảng ánh xạ nhãn UI ↔ thuật ngữ chuẩn trong hồ sơ bàn giao để maker và người dùng không hiểu lệch | [#2](https://github.com/trungkien87/LabTestSystem/issues/2) | Mở |

### 3.2 Maker có, hồ sơ chưa có (B)

| ID | Mức | Chủ đề | Tài liệu maker nói | Khắc phục | Ticket | Trạng thái |
|---|---|---|---|---|---|---|
| G-12 | Trung | Calibration gate tối thiểu | WEB "Thiết bị đo": Equipment có **Hạn sử dụng (Calib Date)**, bắt buộc nhập; "nếu thiết bị hết hạn sử dụng thì hệ thống sẽ **chặn không cho phép đo** yêu cầu nào tại thiết bị này". TC chỉ kiểm bắt buộc nhập (`E6_022`, `E6_033`), **không kiểm hành vi chặn** | Ticket Calibration gate nhận đây làm baseline. Cần hỏi: ai nhập Calib Date và nguồn; chặn ở Service hay cả Web; có lịch sử calibration; có nhắc trước hạn; hành vi khi đang đo thì hết hạn | [#12](https://github.com/trungkien87/LabTestSystem/issues/12) | Hỏi maker |
| G-13 | Trung | Phạm vi dữ liệu theo tài khoản | TC `G1_004`, `G1_005`, `G1_100`, `G1_101`, `E9_037`, `E9_038`: **công đoạn** và **khu vực** chưa được phân quyền thì không hiển thị và không chọn được; scope gắn trên **tài khoản**. Ngược lại WEB "Tiếp nhận yêu cầu": "người dùng được phân vào **phòng ban** nào sẽ chỉ chọn được vị trí đo thuộc phòng ban đó". Chỉ ca `G1_004`, `G1_005` có kết quả (PASS) | Hai chiều Công đoạn × Khu vực của maker gần đúng Data Scope (Production Process × Laboratory Location) ở đề xuất Q3, Q7. Cần xác nhận nơi gắn: tài khoản hay Department (hay cả hai). Nếu Department thì trái với quyết định "Department không quyết định quyền" ([#2](https://github.com/trungkien87/LabTestSystem/issues/2)) | [#10](https://github.com/trungkien87/LabTestSystem/issues/10) | Hỏi maker |
| G-14 | Trung | Mức ưu tiên | WEB "Quản lý yêu cầu": Mức ưu tiên 3 cấp (1 Thấp, 2 Trung bình, 3 Cao), lọc theo cấp; WEB "Nhận yêu cầu": đổi được sau khi nhận mẫu, có hộp thoại xác nhận | Hồ sơ chưa có thuật ngữ và quy tắc. Cần chốt: có giữ không; ai được đổi (Permission); có ghi vết; ưu tiên ảnh hưởng gì (thứ tự đo, vị trí Rack, Estimated completion) | [#8](https://github.com/trungkien87/LabTestSystem/issues/8), [#9](https://github.com/trungkien87/LabTestSystem/issues/9) | Mở |
| G-15 | Trung | Điều kiện nhận mẫu và Rack | WEB "Nhận yêu cầu": nhận thành công khi (1) Rack nhận Stage của Request, (2) Rack nhận loại mẫu, (3) còn Position trống, (4) đúng phòng ban; hệ thống gợi ý Position. UG `Receive` 3.4.1: **không thể hoàn tác** việc nhận mẫu. UG `Rack` 3.3.1: Rack khai "Stages Allowed" | Đây là dữ kiện đầu vào cho ticket thuật toán Rack. Chưa có mô tả khi **hết chỗ**, khi **chọn Position bằng tay**, khi **giải phóng Position**; "không hoàn tác" cần so với việc nhận nhầm | [#9](https://github.com/trungkien87/LabTestSystem/issues/9) | Mở |
| G-16 | Trung | Logfile ngoài MVP | LL có 13 sheet logic cho 9 Equipment type: VHX, Laser Microscope, Mitutoyo (TH1, TH2), T-King (TH1 đến TH4), **Nikon**, Roughness, Stiffener test, Force Gauge, SEM; sheet Peeling chưa có nội dung. `LL Summary` liệt kê 21 dòng (Drop Gauge xuất hiện hai lần), 11 dòng chưa có sheet: Coating thickness gauge, FTIR, Press Bonding, Impedance, Drop Gauge (×2), Heat cycle, XRF, Hot oil, XPS, High speed ball shear. Một số loại hiện **công nhân tự xử lý** (Nikon dùng VBA; Stiffener copy vào file template; SEM ghi trực tiếp vào file report) | Cập nhật fog "Logfile ngoài MVP": Nikon đã có mô tả. Ticket thu mẫu logfile cần mẫu **file thô** (LL chỉ mô tả, chưa kèm file mẫu) và cách quy các giá trị thành kết quả | [#17](https://github.com/trungkien87/LabTestSystem/issues/17), [#3](https://github.com/trungkien87/LabTestSystem/issues/3) | Mở |
| G-17 | Thấp | Số mẫu theo Build | WEB "Tạo yêu cầu" bước 2 và 3: Build xác định hàng NPI hay Mass, từ đó có "số pcs cần đo" | Khớp hướng đề xuất Build Type ([#8](https://github.com/trungkien87/LabTestSystem/issues/8) Q7); dùng làm bằng chứng khi chốt | [#8](https://github.com/trungkien87/LabTestSystem/issues/8) | Chờ quyết định #8 |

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
| G-23 | D | Trung | `TC` sheet `D2_User` và `Format` là test case của màn Máy (mã `E2_*`); màn Người dùng chưa có test case thật | Maker bổ sung test case Người dùng, gồm đổi và reset mật khẩu (Q6) | Hỏi maker |
| G-24 | D | Thấp | `LL` sheet `Peeling strengh` không khai nội dung đo và lặp lại mô tả Stiffener; câu "Máy Stiffener Test có thể sử dụng logType là template" lặp trong `Force Gauge`, `Peeling strengh`, `SEM` | Maker sửa; không dùng 3 sheet này làm nguồn logic | Hỏi maker |
| G-25 | D | Trung | `TC E5_033` ghi PASS nhưng ghi chú "Chưa thực hiện" | Coi mọi PASS của maker là tự khai; không dùng làm bằng chứng nghiệm thu | Hỏi maker |
| G-26 | E | Trung | **Cỡ phủ kiểm thử** (mục 2): không ca nào cho tạo Request, nhận mẫu, Service, Judgement, SPC, Abnormal | Yêu cầu maker lập test case cho luồng MVP, acceptance criteria tham chiếu mã tiêu chí checklist (A1, C1…) | Mở |
| G-27 | E | Cao | **Môi trường test:** TC `A001` truy cập `10.212.9.242:8082`, cùng địa chỉ máy chủ có dữ liệu thật ở bản KB tháng 10 (F-06 ghi dữ liệu test lẫn dữ liệu thật). Tài khoản test `00000`, `01711` dùng mật khẩu `1` và `123456` | Suy luận, chưa xác nhận. Hỏi maker: test chạy trên môi trường nào; mật khẩu `1` có trên môi trường chạy thật không (vi phạm D7, D8). Quy tắc mật khẩu bản KB: ≥8 ký tự | Hỏi maker |
| G-28 | E | Trung | Hành vi chặn đo khi hết Calib Date, chặn Spec Not set, chặn Request chưa nhận mẫu: chỉ có trong mô tả (WEB, UG `Service Monitor` 3.1), không có test case | Kiểm khi có quyền truy cập máy thật | Mở |

## 4. Sửa báo cáo và spec trước đó

Không sửa file Rev cũ. Các chỗ sau cần cập nhật khi chốt:

| Tài liệu | Chỗ | Đang ghi | Cần sửa |
|---|---|---|---|
| `MakerDemoReview` Rev01, mục 1 điểm 2 và mục 6 (#12) | Calibration gate | "Chưa có" | Có Calib Date chặn đo (G-12), chưa rõ nguồn và hành vi; theo [WEB](../source/maker-docs/SEEV-SSG_HDSD_Lab_Test_System_2026_Website-1114/content.md) mục "Quản lý thiết bị đo" |
| `MakerDemoReview` Rev01, mục 3 (REQ 18–21) | Chặn trùng | Stage + Indi + Sequence | Hai nguồn maker mâu thuẫn (G-01, G-18) |
| `MakerDemoReview` Rev01, mục 6 (#10) | Phạm vi theo phòng ban | "Phòng ban giới hạn Vị trí + Công đoạn" | Test case cho thấy phạm vi theo tài khoản (G-13); chưa rõ cái nào đúng |
| [SpecDraft](../spec/SpecDraft_VI_20261031_Rev01.md) §7.3 | `[khác demo]` "Demo cho huỷ khi đã quá hạn" | Từ KB tháng 10 | WEB tháng 11 nói chỉ huỷ khi `Đã yêu cầu` (G-02, G-18) |
| Fog trong map: "Logfile của các Equipment type ngoài MVP" | "Nikon (không có mẫu…)" | | Nikon đã có mô tả logic (G-16) |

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
12. Bổ sung test case cho Tạo Request, Nhận mẫu, Service, Judgement, Người dùng; sửa các ca ghi PASS nhưng chưa thực hiện. (G-23, G-25, G-26)

### 6.2 Với chủ dự án (quyết định)

| Quyết định | Gap | Ticket |
|---|---|---|
| Đo lại sau Attempt OK: cho hay không | G-03 | [#6](https://github.com/trungkien87/LabTestSystem/issues/6) (mở lại) |
| Có giữ Mức ưu tiên 3 cấp không, ai được đổi | G-14 | [#8](https://github.com/trungkien87/LabTestSystem/issues/8) |
| Khoá Result File Mapping có Item code không | G-08 | [#3](https://github.com/trungkien87/LabTestSystem/issues/3) (mở lại) |
| Deactivate cho mọi master data hay chỉ Spec | G-10 | [#10](https://github.com/trungkien87/LabTestSystem/issues/10) (Q19) |
| Cách ánh xạ "Loại thiết bị" của maker sang type, brand, model | G-06 | [#13](https://github.com/trungkien87/LabTestSystem/issues/13) |

### 6.3 Với ticket đang mở, cập nhật khi tới lượt

- [#10](https://github.com/trungkien87/LabTestSystem/issues/10) Phân quyền: G-04, G-05, G-10, G-13 làm bằng chứng cho Q12, Q15, Q19.
- [#12](https://github.com/trungkien87/LabTestSystem/issues/12) Calibration: G-12 là baseline.
- [#9](https://github.com/trungkien87/LabTestSystem/issues/9) Rack: G-14, G-15.
- [#17](https://github.com/trungkien87/LabTestSystem/issues/17) Mẫu logfile: G-16, G-24.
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
