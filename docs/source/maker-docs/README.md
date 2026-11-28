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

## Cách chuyển đổi và giới hạn

- **Excel:** mỗi sheet một file `NN-<tên-sheet>.md`, đánh số theo thứ tự sheet. Giữ giá trị ô (kết quả công thức, không giữ công thức), xuống dòng trong ô ghi thành `<br>`. Mất: định dạng, màu ô, ô gộp, comment.
- **Word:** một file `content.md`. Giữ tiêu đề, đoạn, bảng. Ảnh ghi bằng `[ảnh]` đúng vị trí.
- **Ảnh không được đưa vào repo** (tổng 1 350 ảnh, các file gốc 62 MB). Mọi kết luận dựa vào ảnh phải ghi rõ "chưa xem ảnh". Cần đối chiếu giao diện thì mở file gốc hoặc xin chủ dự án export ảnh riêng.
- Một số sheet là **bản sao hoặc mẫu của maker**, giữ nguyên để đối chiếu, không coi là nội dung thật:
  - `TestCase/05-d2-user.md` và `TestCase/14-format.md` chứa test case của màn Máy (mã `E2_*`), không phải của màn Người dùng.
  - `LogicLog/14-peeling-strengh.md` không khai báo nội dung đo và lặp lại mô tả của Stiffener test.

## Cách thêm đợt mới

1. Chuyển file thành thư mục mới cùng quy ước trên, **một commit riêng** cho mỗi đợt.
2. Thêm mục `### Đợt n: nhận <ngày>` ở trên với đủ cột, kèm sha256 của file gốc. File gốc cùng tên nhưng sha256 khác là bản mới: chuyển lại vào cùng thư mục để `git diff` thấy thay đổi, ghi sha256 cũ vào bảng "Bản đã thay".
3. Cập nhật báo cáo đối chiếu và tăng Rev (xem phần Quy trình cập nhật trong báo cáo).
4. Thêm một dòng vào bảng trong [docs/source/README.md](../README.md).
