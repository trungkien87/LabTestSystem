# Mục 7: loại đồ thị, công thức, SPC rule (sheet `2(EN)`)

Nguồn: `OPC-PE-FPC1-0003_VN-SPC_for_chemical_document_Rev002_EN_VN_.xlsx` (Doc code OPC-PE-FPC1-0003, Rev.002, Effect. Date 2026-07-30), sheet `2(EN)`. Chuyển nguyên trạng, không sửa nội dung.

Dữ liệu mẫu cột R–U (Result/Target/UL/LL) dùng vẽ biểu đồ minh họa trong file gốc, giữ ở cuối.

- `A1` SEEV; `D1` SEI ELECTRONIC COMPONENTS (VIETNAM), LTD.; `I1` Code; `J1` :; `K1` OPC-PE-FPC1-0003
- `D2` PROCESS ENGINEERING; `I2` Rev.; `J2` :; `K2` 002
- `D3` Control quality,chemical concentration by chart (Trend chart, SPC); `I3` Effect. Date; `J3` :; `K3` 2026-07-30
- `I4` Page No.; `J4` :; `K4` 2/8
- `A5` 7. Definitions chart type and application range
- `B6` Type; `D6` Trend chart; `E6` SPC chart; `H6` Control rule
- `E7` I-MR chart; `F7` X-Bar&R chart; `G7` P-chart
- `B8` Chemical; `D8` o; `E8` o; `H8` Trend chart follow Rule 5<br>SPC follow Rule 1, 2, 3, 4 (*)
- `B9` Temperature; `D9` o; `H9` Rule 5
- `B10` Particle count; `E10` o; `H10` Rule 1, 2, 3, 4
- `B11` Quality in process; `F11` o; `H11` Rule 1, 2, 3, 4
- `B12` Defect rate; `G12` o; `H12` Rule 1, 3
- `A14` 7.1 Definitions the name for each parameter in the chart and calculate formula
- `B15` Parameter; `D15` Name; `F15` How to calculate; `H15` Rule
- `A16` Trend chart; `B16` T; `D16` Target line; `F16` NA; `H16` 1. T is target of Customer or Supplier's specification <br>a is tolerance of  Customer or Supplier's specification<br> 2. Depend on the process capability, set follow by SPC chart or trend chart<br>Process capability: Cpk ≥ 1.33 control by SPC chart<br>Process capability: Cpk < 1.33 control by trend chart
- `B17` USL; `D17` Upper Specification Line; `F17` USL = T + a
- `B18` LSL; `D18` Lower Specification Line; `F18` USL = T - a
- `A19` I-MR<br>Xbar-R; `B19` UCL; `D19` Upper control line; `F19` UCL = X + 3σ; `H19` X is average of actual value <br>σ :  Sigma of actual value
- `B20` LCL; `D20` Lower control line; `F20` LCL = X - 3σ; `P20` ê
- `B21` R; `D21` GAP between 2 time; `F21` R (I-MR) = Data 2 - Data 1<br>R (Xbar-R) = Max-Min data in same group; `H21` Data 1: Value before time<br>Data 2:  Value after time
- `F22` UCL = X + 3σ; `H22` X is average of actual value <br>σ :  Sigma of actual value
- `A23` P-chart; `B23` UCL ( P-chart); `D23` Upper control line; `F23` UCL = X + 3σ; `H23` X is average of actual value<br>σ :  Sigma of actual value
- `A24` Rule for calculate UCL/LCL/σ:
- `B25` * Use previous month data or Minimum 30 lastest data (Excluded outlier data)
- `B26` * NPI build: Use data of similar design MP item
- `A27` 7.2 Control Rule
- `B28` All Process parameters unable to meet SPC requirement stipulated is maverick lot and must follow OCAP procedure OPC-PE-FPC1-0003 section 8, except for the below cases:
- `B29` -) In case chemical is under adjusting concentration (after make up, maintain or before work start), no need update concentration value on chart (only require recording).; `R29` Result; `S29` Target; `T29` UL; `U29` LL
- `B30` Because it is false alarm and no need to control SPC.
- `B31` -) In case Cu concentration after Make up for soft etching, chemical will be reduce after make up. This is nature so it will be no control at that time.
- `B32` -) For chemicals that gradually increase or decrease over time due to their technical properties, it is only necessary to follow Rule 1 (Detail in OPC-PE-FPC1-0003-015)

- `B34` Rule; `C34` Description; `E34` Chart Example; `J34` Treatment Indicated; `R34` 10.5; `S34` 10; `T34` 15; `U34` 5
- `B35` Rule 1<br>(For SPC); `C35` A single point beyon LCL/UCL; `J35` Follow OCAP procedure OPC-PE-FPC1-0003  section 8; `R35` 11; `S35` 10; `T35` 15; `U35` 5
- `R36` 9.5; `S36` 10; `T36` 15; `U36` 5
- `R37` 3; `S37` 10; `T37` 15; `U37` 5
- `R38` 12; `S38` 10; `T38` 15; `U38` 5
- `R39` 11; `S39` 10; `T39` 15; `U39` 5
- `R40` 10.1; `S40` 10; `T40` 15; `U40` 5
- `R41` 11; `S41` 10; `T41` 15; `U41` 5
- `R42` 16; `S42` 10; `T42` 15; `U42` 5
- `R43` 11; `S43` 10; `T43` 15; `U43` 5
- `B44` Rule 2<br>(For SPC); `C44` 9 consecutive point on the same side of centerline (Center shift); `J44` Follow OCAP procedure OPC-PE-FPC1-0003 section 8<br>Case 1: If chart have both UCL and LCL, must follow 9 consecutive point on both upper side and lower side of centerline<br>Case 2: If chart have only UCL, must only follow 9 consecutive point on only upper side of centerline<br>Case 3: If chart have only LCL, must only follow 9 consecutive point on only lower side of centerline
- `B53` Rule 3<br>(For SPC); `C53` 6 consecutive point steadilty increasing or decreasing (a drift); `J53` Follow OCAP procedure OPC-PE-FPC1-0003 section 8<br>Case 1: If chart have both UCL and LCL, must follow 6 consecutive point steadilty increasing or decreasing<br>Case 2: If chart have only UCL, must only follow 6 consecutive point steadilty increasing<br>Case 3: If chart have only LCL, must only follow 6 consecutive point steadilty decreasing
- `B61` Rule 4<br>(For SPC); `C61` 14 or more consecutive point are alternating up and down; `J61` Follow OCAP procedure OPC-PE-FPC1-0003 section 8

**Rule 5 (Trend chart)**

- `B70` Rule 5<br>(For Trend chart); `C70` A single point beyon UL/LL; `J70` Must stop production and Shutdown meeting to investigate the root cause and treatment product<br>(Following SDM's procedure); `R70` 10; `S70` 10; `T70` 15; `U70` 5
- `R71` 11; `S71` 10; `T71` 15; `U71` 5
- `R72` 10.5; `S72` 10; `T72` 15; `U72` 5
- `R73` 10.8; `S73` 10; `T73` 15; `U73` 5
- `R74` 11.1; `S74` 10; `T74` 15; `U74` 5
- `R75` 9.3; `S75` 10; `T75` 15; `U75` 5
- `R76` 10; `S76` 10; `T76` 15; `U76` 5
- `R77` 11; `S77` 10; `T77` 15; `U77` 5
- `R78` 11; `S78` 10; `T78` 15; `U78` 5
- `R79` 10.5; `S79` 10; `T79` 15; `U79` 5
