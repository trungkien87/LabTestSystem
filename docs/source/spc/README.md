# Tài liệu nguồn: quy định quản lý SPC (OPC-PE-FPC1-0003)

Bản chụp (snapshot) của file `OPC-PE-FPC1-0003_VN-SPC_for_chemical_document_Rev002_EN_VN_.xlsx`, nhận ngày 2026-11-28. Doc code `OPC-PE-FPC1-0003`, Rev.002, Effect. Date 2026-07-30; Prepared Nguyễn Quang Minh, Reviewed Vũ Trung Hiếu và Bùi Đức Hiếu, Approved Yamamoto Kohei. Dùng làm nguồn để quản lý SPC cho các nội dung đo của phòng LAB (IPQC Content có Control Limit).

Không sửa nội dung trong thư mục này. Quyết định mới ghi vào `GLOSSARY.md`, `docs/adr/` và issue GitHub, rồi trỏ về đây.

Chỉ chuyển bản EN của phần thân tài liệu. Bản VN (`1(VN)`, `2VN`, `3-1(VN)`, `3-2(VN)`, `att14 V`, `His VN`) không chuyển lại; **bản VN lệch bản EN**, xem mục "Điểm cần lưu ý".

| File | Sheet gốc | Nội dung |
|---|---|---|
| [01-document-control.md](01-document-control.md) | `1(EN)` | Phạm vi, tần suất review/renew UCL, training, danh sách 16 attach |
| [02-spc-rules.md](02-spc-rules.md) | `2(EN)` | Mục 7: loại đồ thị theo tham số, công thức T/USL/LSL/UCL/LCL/R, 5 rule, ngoại lệ |
| [03-ocap-flowcharts.md](03-ocap-flowcharts.md) | `3-1(EN)`, `3-2(EN)` | Mục 8: OCAP (chữ trích từ shape, không có mũi tên) |
| [att15-chemical-rule-list.md](att15-chemical-rule-list.md) | `att15` | 217 dòng: Process, Machine ID, Tank, Chemical, Unit, Frequency, rule I chart/MR chart |
| [att10-process-control-list.md](att10-process-control-list.md) | `at10` | Danh sách quy trình cần kiểm soát bằng SPC/X-MR/I-MR |
| [att06-p-chart-form.md](att06-p-chart-form.md) | `Att06` | Form P-chart, dữ liệu mẫu |
| [att11-form.md](att11-form.md) | `at11` | Form cập nhật UCL P-chart (Q1 outlier, 25 lot) |
| [att14-fa-root-cause-p-chart.md](att14-fa-root-cause-p-chart.md) | `att14 E` | Quy trình FA/root cause cho P-chart |
| [att03](att03-form.md), [att04](att04-form.md), [att05](att05-form.md), [att07](att07-form.md), [att08](att08-form.md), [att09](att09-form.md), [att12](att12-form.md), [att13](att13-form.md), [att16](att16-form.md) | `Att03`…`att16` | Các form ghi chép |
| [attach-charts-forms-structure.md](attach-charts-forms-structure.md) | `Trend chart`, `I-MR *` | Bố cục template biểu đồ (14 sheet I-MR) |
| [history-en.md](history-en.md) | `His EN` | Lịch sử Rev 2015–2026 |

Sheet ẩn `change point`, `Nhap`, `Sheet2` không chuyển (bảng thay đổi cũ và nháp). Ảnh/biểu đồ minh họa rule trong file gốc không chuyển.

## Điểm cần lưu ý

1. **EN và VN không khớp** (Rev.002 cùng ngày hiệu lực): `2VN` còn dòng Adjust UL/LL = X ± 2σ và ghi Rule 2, 3 "không cần dừng hàng/line"; `2(EN)` đã bỏ Adjust UL/LL và Rule 2–4 chỉ ghi "Follow OCAP". Cần PE xác nhận bản nào có hiệu lực.
2. `2(EN)` lỗi chép: dòng LSL ghi `USL = T - a` (đúng phải là `LSL = T - a`, `2VN` ghi đúng); dưới dòng R có một dòng `UCL = X + 3σ` không nhãn (trong `2VN` nằm cùng vị trí), có vẻ là UCL của R/MR chart nhưng công thức đó giống UCL của chart X và file không giải thích σ của R là gì.
3. Công thức σ không ghi rõ ước lượng (độ lệch chuẩn mẫu hay MR̄/1.128). Cần chốt trước khi cài đặt, vì UCL/LCL phụ thuộc trực tiếp.
4. P-chart: UCL = X + 3σ, không có LCL (`NA`); rule áp dụng chỉ 1 và 3.
5. Ngưỡng chuyển Trend chart ↔ SPC: Cpk ≥ 1.33 dùng SPC, < 1.33 dùng Trend chart (Rule 5, điểm vượt USL/LSL thì dừng sản xuất, Shutdown meeting).
6. Dữ liệu tính UCL/LCL/σ: dữ liệu tháng trước hoặc tối thiểu 30 điểm gần nhất, loại outlier; NPI dùng dữ liệu item MP cùng design. P-chart (att11): cả tháng trước, tối thiểu 25 lot, loại outlier > Q3 + 1.5×IQR.
7. Tần suất: Trend chart review hằng ngày, renew UCL hằng năm; SPC renew UCL hằng tháng (`1(EN)`).
