# Mục 8: OCAP cho SPC Violation (sheet `3-1(EN)`, `3-2(EN)`)

Nguồn: `OPC-PE-FPC1-0003_VN-SPC_for_chemical_document_Rev002_EN_VN_.xlsx` (Doc code OPC-PE-FPC1-0003, Rev.002, Effect. Date 2026-07-30), sheet `3-1(EN), 3-2(EN)`. Chuyển nguyên trạng, không sửa nội dung.

Flowchart là shape trong sheet, không phải ô; dưới đây là chữ trích từ shape kèm vị trí (hàng, cột, loại shape) và cột DRI trong ô. Mũi tên nối **không** được trích, xem file gốc để biết đường đi.

Ghi chú gốc: *This OCAP is only applied for SPC Violation. If any item of quality, chemical concentration is out of spec, must follow Maverick Lot program flow of customer.*

## 8.1 Chemical concentration (3-1)

DRI theo hàng (cột B): `B13=PR`, `B16=System`, `B22=System / PR`, `B26=PR`, `B31=System / PR`, `B36=PR`, `B40=PR`, `B44=PR`, `B49=PR`, `B54=PR`

```
(12, 6, 'rect', 'Data collection and update on SPC chart')
(15, 3, 'rect', 'SPC chart alarm rule 1 / (Out of control limit)')
(15, 8, 'rect', 'SPC chart alarm rule 2, 3, 4')
(18, 2, 'rect', 'Action for product')
(18, 4, 'rect', 'Action for chemical concentration in line')
(18, 7, 'rect', 'Action for product')
(18, 10, 'rect', 'Action for chemical concentration in line')
(21, 2, 'rect', 'Continue running + Lock ship afftected lots at nearsest safety process')
(21, 4, 'rect', 'Lock input WCS + issue abnormal report')
(21, 7, 'rect', 'Continue running')
(21, 10, 'rect', 'Adjust chemical concentration value')
(25, 4, 'rect', 'Adjust chemical concentration value')
(25, 10, 'rect', 'Continue mass production')
(29, 4, 'diamond', 'Chemical concentration is in control limit?')
(29, 6, 'rect', 'out of control limit')
(30, 8, 'rect', 'Issue record checklist OPC-PE-FPC1-0003 -013 ')
(33, 4, 'rect', 'in control limit')
(34, 4, 'rect', 'Continue mass production')
(34, 8, 'rect', 'Update action + 4M investigate on record checklist')
(38, 7, 'rect', 'Reject')
(38, 8, 'diamond', 'Review record checklist with PR/PE/QA manager')
(39, 3, 'rect', 'Investigate 4M production')
(39, 6, 'rect', "Follow manager's indication")
(42, 10, 'rect', 'Approve')
(43, 3, 'rect', 'Confirm IPQC results of affected lots')
(43, 8, 'rect', 'Close')
(47, 3, 'diamond', 'Review abnormal report with PR/PE/QA manager')
(48, 5, 'rect', 'Reject')
(48, 6, 'rect', "Follow manager's indication")
(51, 4, 'rect', 'Approve')
(53, 3, 'rect', 'Unlock afftected lots')
```

## 8.2 Quality in process (IPQC) và Defect rate (P-chart) (3-2)

DRI theo hàng (cột B): `B13=PR`, `B17=System`, `B22=System / PR`, `B26=PR`, `B31=System / PR`, `B37=PR`, `B42=PR`

```
(12, 5, 'rect', 'Data collection and update on SPC chart')
(16, 3, 'rect', 'SPC chart alarm rule 1 / (Out of control limit)')
(16, 7, 'rect', 'SPC chart alarm rule 2, 3, 4')
(20, 3, 'rect', 'Lock ship violation lot at nearsest safety process')
(20, 7, 'rect', 'Continue running')
(25, 3, 'rect', 'Investigate follow OCAP ')
(25, 7, 'rect', 'Investigate follow')
(30, 3, 'rect', 'Make FACA')
(30, 7, 'rect', 'Update investigate result on Record OPC-PE-FPC1-0003 -012')
(35, 4, 'rect', 'Reject')
(35, 5, 'rect', 'Review FACA/Record with PR/PE/QA manager')
(36, 3, 'rect', "Follow manager's indication")
(39, 6, 'rect', 'Approve')
(41, 5, 'rect', 'Rule 1 violation: Unlock and Close / Rule 2, 3,4  violation: Close')
```
