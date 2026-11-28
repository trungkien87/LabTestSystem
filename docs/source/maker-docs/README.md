# Tài liệu của maker cho phiên bản phần mềm hiện tại

Thư mục này là **bản chụp nguyên trạng (snapshot)** các tài liệu maker (SEEV-SSG) viết cho phiên bản phần mềm đang chạy, do chủ dự án cung cấp từng đợt. Dùng để đối chiếu về sau với `docs/source`, các quyết định đã chốt (`GLOSSARY.md`, resolution của ticket) và hệ thống thực tế. Là **tham chiếu as-built, không phải yêu cầu**: chỗ nào khác quyết định đã chốt thì quyết định thắng (xem Notes của map [#1](https://github.com/trungkien87/LabTestSystem/issues/1)).

Báo cáo đối chiếu: [MakerGapReport_VI_20261128_Rev01.md](../../research/MakerGapReport_VI_20261128_Rev01.md).

Bản chụp tháng 10 (KB + User Guide Rev01) nằm riêng ở [../maker-demo/](../maker-demo/README.md). Không sửa nội dung trong thư mục này.

## Các đợt nhận

### Đợt 1: nhận 2026-11-28

| Thư mục | File gốc (tên gốc, bỏ tiền tố id của lần upload) | Nội dung | Byte | Số sheet | Ảnh bị lược | sha256 |
|---|---|---|---:|---:|---:|---|
| [SEEV-SSG_TestCase_Lab_Test_20261124/](SEEV-SSG_TestCase_Lab_Test_20261124/01-summary.md) | `SEEV-SSG_TestCase_Lab_Test_20261124.xlsx` | Test case của maker: Đăng nhập, Vai trò, Master data, Nội dung IPQC | 22 732 637 | 14 | 471 | `15d268d9040fd2a046c33eb7536734ed1eb2f115ff09419c7ba1be579d0331aa` |
| [SEEV-SSG_User_Guide__Lab_Test_System_2026/](SEEV-SSG_User_Guide__Lab_Test_System_2026/01-summary.md) | `SEEV-SSG_User_Guide__Lab_Test_System_2026.xlsx` | User Guide từng màn Web và Service (song ngữ) | 21 696 060 | 23 | 541 | `608495334b1c713f7e1c582ea3e2d9996c0a112b9aefd28e6e5b69bf99df7673` |
| [SEEV-SSG_Lab_Test_System_LogicLog-20261111/](SEEV-SSG_Lab_Test_System_LogicLog-20261111/01-summary.md) | `SEEV-SSG_Lab_Test_System_LogicLog-20261111.xlsx` | Logic đọc logfile và tổng hợp kết quả theo Equipment type (VHX, Laser Microscope, Mitutoyo, T-King, Nikon, Roughness, Stiffener, Force Gauge, Peeling, SEM) | 5 745 800 | 15 | 94 | `9dc4455185379361bdbc8e7239ee4ae507833efc2a0f329a0da079f5c0556974` |
| [SEEV-SSG_HDSD_Lab_Test_System_2026_Software-1113/](SEEV-SSG_HDSD_Lab_Test_System_2026_Software-1113/content.md) | `SEEV-SSG_HDSD_Lab_Test_System_2026_Software-1113.docx` | Hướng dẫn sử dụng phần mềm Service tại phòng đo | 1 465 081 | 1 file | 22 | `2b45696ae325898ec2923208bee948cac098c93791713e0c701297a2f4881d9a` |
| [SEEV-SSG_HDSD_Lab_Test_System_2026_Website-1114/](SEEV-SSG_HDSD_Lab_Test_System_2026_Website-1114/content.md) | `SEEV-SSG_HDSD_Lab_Test_System_2026_Website-1114.docx` | Hướng dẫn sử dụng Website quản lý | 10 602 203 | 1 file | 222 | `97fc6a66bfabe549d1dfc060a30c5bf9eb9144175ae82f61a4e468d8144c22b7` |

Phiên bản nằm trong tên file gốc là ngày (`20261124`, `20261111`) hoặc `MMDD` (`1113`, `1114`) do maker đặt; các file User Guide không ghi phiên bản.

### Đợt 2: nhận 2026-11-28 (cùng ngày, sau đợt 1)

| Thư mục | File gốc (tên gốc, bỏ tiền tố id của lần upload) | Nội dung | Byte | Số sheet | Ảnh bị lược | sha256 |
|---|---|---|---:|---:|---:|---|
| [SEEV-SSG_TestCase_Lab_Test_20261123/](SEEV-SSG_TestCase_Lab_Test_20261123/01-summary.md) | `SEEV-SSG_TestCase_Lab_Test_20261123.xlsx` | Test case, bản cũ nhất trong chuỗi | 17 976 842 | 14 | 396 | `2129a3c9d7c04e92061f506d436a27a1582159db4862e9a195bd87e070083209` |
| [SEEV-SSG_TestCase_Lab_Test_20261125/](SEEV-SSG_TestCase_Lab_Test_20261125/01-summary.md) | `SEEV-SSG_TestCase_Lab_Test_20261125.xlsx` | Test case, thêm ca Xoá và Lịch sử cho Nội dung IPQC; điền kết quả cho ca Sao chép | 24 354 538 | 14 | 493 | `ae9091a30325409d7cfc391fa0f3263c2121d5e40004ba7d416232612b6ae502` |
| [SEEV-SSG_TestCase_Lab_Test_20261126/](SEEV-SSG_TestCase_Lab_Test_20261126/01-summary.md) | `SEEV-SSG_TestCase_Lab_Test_20261126.xlsx` | Test case, thêm sheet `F1_Rack` (Quản lý Tủ, Sơ đồ Tủ Rack); bản mới nhất | 24 362 607 | 15 | 493 | `b4eababcc2d673cdf28f375486fa61c8a72c593028bdc58e052b62d1e050e5a9` |
| [Lab_Test_Bug_Note/](Lab_Test_Bug_Note/01-summary.md) | `Lab_Test_Bug_Note.xlsx` (ngày cập nhật ghi trong file: 2026-11-27) | Danh sách bug và yêu cầu thay đổi của tester maker: 19 bug, danh mục giá trị cho Loại, Trạng thái, Mức độ | 1 184 773 | 3 | 22 | `255ad6d2c4e6247e662af8a0f92460e18b6c68c540e0e68653cafd2ca943ee3e` |

### Chuỗi phiên bản test case

Cùng một workbook, bốn bản. Mã trong tên file là ngày do maker đặt. Bản 20261124 thuộc đợt 1. Bản 20261123 nhận sau bản 20261124.

| Bản | Thư mục | Sheet | Thay đổi so với bản liền trước (đã đối chiếu theo mã ca và tên ca) |
|---|---|---|---|
| 20261123 | `SEEV-SSG_TestCase_Lab_Test_20261123/` | 14 | Bản cũ nhất |
| 20261124 | `SEEV-SSG_TestCase_Lab_Test_20261124/` | 14 | Sheet `G1_IPQC_Content` được mở rộng và đánh số lại |
| 20261125 | `SEEV-SSG_TestCase_Lab_Test_20261125/` | 14 | Thêm 22 ca Nội dung IPQC (Xoá, Lịch sử) và 1 ca Khu vực đo; 9 ca Sao chép chuyển sang PASS; bỏ 2 ca (`E9_026`, `G1_094`) |
| 20261126 | `SEEV-SSG_TestCase_Lab_Test_20261126/` | 15 | Thêm sheet `F1_Rack` (76 ca) và bốn module Cài đặt hệ thống, tám module Cấu hình IPQC theo Kiểu LogType vào `Summary` |

## Cách chuyển đổi và giới hạn

- **Excel:** mỗi sheet một file `NN-<tên-sheet>.md`, đánh số theo thứ tự sheet. Giữ giá trị ô (kết quả công thức, không giữ công thức), xuống dòng trong ô ghi thành `<br>`. Mất: định dạng, màu ô, ô gộp, comment.
- **Word:** một file `content.md`. Giữ tiêu đề, đoạn, bảng. Ảnh ghi bằng `[ảnh]` đúng vị trí.
- **Ảnh không được đưa vào repo** (đợt 1: 1 350 ảnh, 62 MB; đợt 2: thêm 1 404 ảnh, 68 MB). Mọi kết luận dựa vào ảnh phải ghi rõ "chưa xem ảnh". Cần đối chiếu giao diện thì mở file gốc hoặc xin chủ dự án export ảnh riêng.
- Một số sheet là **bản sao hoặc mẫu của maker**, giữ nguyên để đối chiếu, không coi là nội dung thật:
  - `TestCase/05-d2-user.md` và `TestCase/14-format.md` chứa test case của màn Máy (mã `E2_*`), không phải của màn Người dùng.
  - `LogicLog/14-peeling-strengh.md` không khai báo nội dung đo và lặp lại mô tả của Stiffener test.

## Cách thêm đợt mới

1. Chuyển file thành thư mục mới cùng quy ước trên, **một commit riêng** cho mỗi đợt.
2. Thêm mục `### Đợt n: nhận <ngày>` ở trên (và dòng vào bảng Chuỗi phiên bản nếu là bản mới của file đã có) với đủ cột, kèm sha256 của file gốc. File gốc cùng tên nhưng sha256 khác là bản mới: chuyển lại vào cùng thư mục để `git diff` thấy thay đổi, ghi sha256 cũ vào bảng "Bản đã thay".
3. Cập nhật báo cáo đối chiếu và tăng Rev (xem phần Quy trình cập nhật trong báo cáo).
4. Thêm một dòng vào bảng trong [docs/source/README.md](../README.md).
