# Sheet: IPQC Content

Nguồn: `SEEV-SSG_User_Guide__Lab_Test_System_2026.xlsx` · sheet 16/23 · 58 dòng có dữ liệu · ảnh nhúng bị lược: 32

| HƯỚNG DẪN SỬ DỤNG CHỨC NĂNG QUẢN LÝ NỘI DUNG IPQC<br>GUIDELINES FOR USING THE IPQC CONTENT MANAGEMENT FUNCTION |  |  |  |  |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|
| VII, Hướng dẫn sử dụng chức năng IPQC > Quản lý Nội dung IPQC |  |  |  |  |  |  |  |  |  |  |  |
| Bước<br>Step | Hướng dẫn<br>Instruction |  |  |  | Hình ảnh thao tác<br>Picture |  |  |  |  |  | Chú ý<br>Notes |
| 1 | Hiển thị màn hình Quản lý nội dung IPQC<br>The IPQC Content Management screen is displayed |  |  |  |  |  |  |  |  |  | Khai báo nội dung đo cho Công đoạn, phân bổ Khu vực đo và Loại thiết bị thực hiện đo.<br>Declare measurement contents per Stage, with allocated Locations and Equipment Types. |
| 2. Tìm kiếm/Search |  |  |  |  |  |  |  |  |  |  |  |
| 2.1 | Chọn Tên công đoạn (*) → hiển thị các nội dung IPQC của công đoạn<br>Select Stage Name (*) → IPQC contents of the stage are displayed |  |  |  |  |  |  |  |  |  | Chỉ hiển thị công đoạn mà tài khoản được phân quyền. Công đoạn chưa khai báo: không hiển thị trong danh sách.<br>Only stages assigned to the account are listed. Undeclared stage: empty table. |
| 2.2 | (Không bắt buộc) Chọn Loại thiết bị, Khu vực để lọc<br>(Optional) Select Equipment Type, Location to filter |  |  |  |  |  |  |  |  |  | Mặc định: Tất cả. Dữ liệu lấy từ màn Quản lý Loại thiết bị, Khu vực đo.<br>Default: All. Data comes from Equipment Type and Location screens. |
| 2.4 | Nhấn Đặt lại → màn hình về mặc định<br>Click Clear → the screen returns to default |  |  |  |  |  |  |  |  |  |  |
| 3. Thêm nội dung IPQC mới/Insert IPQC Content |  |  |  |  |  |  |  |  |  |  |  |
| 3.1 | Chọn Tên công đoạn (*) tại màn quản lý<br>Select Stage Name (*) on the management screen |  |  |  |  |  |  |  |  |  | Chưa chọn công đoạn mà nhấn Thêm mới: hệ thống yêu cầu chọn công đoạn.<br>Clicking Insert without a stage: the system asks to select one. |
| 3.2 | Nhấn Thêm mới trên góc phải màn hình<br>Click Insert at the top right of the screen |  |  |  |  |  |  |  |  |  | Nút hiển thị khi tài khoản có quyền Thêm mới.<br>Shown only with Insert permission. |
| 3.3 | Màn hình Quản lý nội dung IPQC - Thêm mới hiển thị. Tên công đoạn điền sẵn, không sửa được.<br><br>The IPQC Content Management - Insert screen is displayed. Stage Name is pre-filled and cannot be edited. |  |  |  |  |  |  |  |  |  | <br> |
| 3.4.1 | Nhập Nội dung IPQC (VI) (*) và Nội dung IPQC (EN) (*)<br>Enter IPQC Content (VI) (*) and IPQC Content (EN) (*) |  |  |  |  |  |  |  |  |  | Không trùng trong cùng công đoạn (VI với VI, EN với EN). VI được giống EN.<br>Must be unique within the stage (VI vs VI, EN vs EN). VI may equal EN. |
| 3.5.1 | Phân bổ: chọn Loại thiết bị (*) → chọn Khu vực (*)<br>Nhấn Thêm vị trí để thêm dòng, nhấn Xóa (thùng rác) để bỏ dòng<br>Allocation: select Equipment Type (*) → select Location (*)<br>Click Add Location to add a row, Delete (bin) to remove a row |  |  |  |  |  |  |  |  |  | Ít nhất 1 dòng. Loại thiết bị không trùng giữa các dòng. Khu vực lọc theo Loại thiết bị.<br>At least 1 row. No duplicate Equipment Type. Location is filtered by Equipment Type. |
| 3.6.1 | Nhập Số lượng NPI (*) và Số lượng MASS (*)<br>Enter Quantity NPI (*) and Quantity MASS (*) |  |  |  |  |  |  |  |  |  | Chỉ nhập số nguyên dương.<br>Positive integers only. |
| 3.7.1 | (Không bắt buộc) Nhập Đơn vị kết quả đo, Vị trí sắp xếp, Mô tả; chọn SPC Rule<br>(Optional) Enter Unit, Order, Description; select SPC Rule |  |  |  |  |  |  |  |  |  | Mặc định: Vị trí sắp xếp = số tiếp theo, SPC Rule = Rule 1.<br>Default: Order = next number, SPC Rule = Rule 1. |
| 3.8.1 | Nhấn Lưu để lưu dữ liệu<br>Click Save to save the data |  |  |  |  |  |  |  |  |  |  |
| 3.9.1 | Lưu thành công → nội dung hiển thị tại Vị trí sắp xếp đã nhập<br>Saved successfully → the content is shown at the entered Order |  |  |  |  |  |  |  |  |  |  |
| 3.9.2 | Dữ liệu không hợp lệ → hiển thị thông báo lỗi, nhập lại từ bước 3.4.1<br>Invalid data → an error message is shown, re-enter from step 3.4.1 |  |  |  |  |  |  |  |  |  | Thông báo: "... không được để trống!", "Nội dung IPQC đã tồn tại!"<br>Messages: "... cannot be empty!", "IPQC Content already exists!" |
| 3.4.2 | Nhấn Quay lại → về màn quản lý, không lưu dữ liệu<br>Click Back → return to the management screen without saving |  |  |  |  |  |  |  |  |  |  |
| 4. Cập nhật thông tin nội dung IPQC/Update IPQC Content |  |  |  |  |  |  |  |  |  |  |  |
| 4.1 | Chọn Tên công đoạn (*) tại màn quản lý<br>Select Stage Name (*) on the management screen |  |  |  |  |  |  |  |  |  |  |
| 4.2 | Nhấn Sửa tại dòng cần chỉnh sửa<br>Click Edit on the row to be edited |  |  |  |  |  |  |  |  |  | Nút hiển thị khi tài khoản có quyền Sửa.<br>Shown only with Edit permission. |
| 4.3 | Màn hình Quản lý nội dung IPQC - Cập nhật hiển thị dữ liệu hiện tại<br>The IPQC Content Management - Update screen shows the current data |  |  |  |  |  |  |  |  |  |  |
| 4.4.1 | Sửa Nội dung IPQC, Số lượng NPI/MASS, Vị trí sắp xếp, SPC Rule, Mô tả nếu cần<br>Edit IPQC Content, Quantity NPI/MASS, Order, SPC Rule, Description if needed |  |  |  |  |  |  |  |  |  | Quy tắc nhập giống bước 3.4.1 – 3.7.1. Giữ nguyên Nội dung IPQC không bị báo trùng.<br>Same rules as steps 3.4.1 – 3.7.1. Unchanged IPQC Content is not flagged as duplicate. |
| 4.5.1 | Sửa phân bổ Loại thiết bị – Khu vực<br>Edit the Equipment Type – Location allocation |  |  |  |  |  |  |  |  |  | Ít nhất 1 dòng. Loại thiết bị không trùng giữa các dòng.<br>At least 1 row. No duplicate Equipment Type. |
| 4.6.1 | Nhập Lý do (*)<br>Enter Reason (*) |  |  |  |  |  |  |  |  |  | Bắt buộc khi cập nhật.<br>Required when updating. |
| 4.7.1 | Nhấn Lưu để lưu thông tin thay đổi<br>Click Save to save the changes |  |  |  |  |  |  |  |  |  |  |
| 4.8.1 | Lưu thành công → danh sách hiển thị dữ liệu mới<br>Saved successfully → the list shows the new data |  |  |  |  |  |  |  |  |  | Thay đổi được ghi vào Lịch sử (UPDATE).<br>The change is recorded in History (UPDATE). |
| 4.8.2 | Dữ liệu không hợp lệ (thiếu Lý do, trùng nội dung...) → thông báo lỗi, sửa lại từ bước 4.4.1<br>Invalid data (missing Reason, duplicate...) → error message, edit again from step 4.4.1 |  |  |  |  |  |  |  |  |  |  |
| 4.4.2 | Nhấn Quay lại → về màn quản lý, không lưu thay đổi<br>Click Back → return to the management screen without saving |  |  |  |  |  |  |  |  |  |  |
| 5. Sao chép nội dung IPQC/Copy IPQC Content |  |  |  |  |  |  |  |  |  |  |  |
| 5.1 | Chọn Tên công đoạn (*) tại màn quản lý<br>Select Stage Name (*) on the management screen |  |  |  |  |  |  |  |  |  |  |
| 5.2 | Nhấn Sao chép tại dòng cần sao chép<br>Click Copy on the row to be copied |  |  |  |  |  |  |  |  |  | Nút hiển thị theo quyền Thêm mới (chờ xác nhận).<br>Shown with Insert permission (to be confirmed). |
| 5.3 | Màn hình Quản lý nội dung IPQC - Thêm mới hiển thị dữ liệu của dòng đã chọn<br>The IPQC Content Management - Insert screen shows the selected row's data |  |  |  |  |  |  |  |  |  | Nội dung VI/EN thêm đuôi "_Copy"; Vị trí sắp xếp = số tiếp theo; không có Lý do.<br>VI/EN content gets "_Copy" suffix; Order = next number; no Reason field. |
| 5.4.1 | Sửa thông tin nếu cần (như bước 3.4.1 – 3.7.1)<br>Edit the information if needed (as steps 3.4.1 – 3.7.1) |  |  |  |  |  |  |  |  |  |  |
| 5.5.1 | Nhấn Lưu<br>Click Save |  |  |  |  |  |  |  |  |  |  |
| 5.6.1 | Lưu thành công → bản sao hiển thị trong danh sách<br>Saved successfully → the copy is shown in the list |  |  |  |  |  |  |  |  |  |  |
| 5.6.2 | Trùng nội dung → thông báo "Nội dung IPQC đã tồn tại!", sửa lại tại bước 5.4.1<br>Duplicate content → message "IPQC Content already exists!", edit again at step 5.4.1 |  |  |  |  |  |  |  |  |  | VD: công đoạn đã có bản "_Copy" của nội dung này.<br>E.g. the stage already has a "_Copy" of this content. |
| 5.4.2 | Nhấn Quay lại → không tạo bản sao<br>Click Back → no copy is created |  |  |  |  |  |  |  |  |  |  |
| 6. Xóa dữ liệu nội dung IPQC/Delete IPQC Content |  |  |  |  |  |  |  |  |  |  |  |
| 6.1 | Chọn Tên công đoạn (*) tại màn quản lý<br>Select Stage Name (*) on the management screen |  |  |  |  |  |  |  |  |  |  |
| 6.2 | Nhấn Xóa tại dòng cần xóa<br>Click Delete on the row to be deleted |  |  |  |  |  |  |  |  |  | Nút hiển thị khi tài khoản có quyền Xóa.<br>Shown only with Delete permission. |
| 6.3 | Hộp thoại xác nhận xóa hiển thị<br>The delete confirmation dialog is displayed |  |  |  |  |  |  |  |  |  | "Bạn có chắc muốn xóa nội dung IPQC này không?"<br>"Are you sure you want to delete this IPQC Content?" |
| 6.4.1 | Nhập Lý do (*) → nhấn Save<br>Enter Reason (*) → click Save |  |  |  |  |  |  |  |  |  | Lý do bắt buộc nhập.<br>Reason is required. |
| 6.5.1 | Xóa thành công → nội dung không còn trong danh sách<br>Deleted successfully → the content is removed from the list |  |  |  |  |  |  |  |  |  | Thao tác được ghi vào Lịch sử tổng hợp.<br>The action is recorded in History Summary. |
| 6.5.2 | Bỏ trống Lý do → thông báo "Vui lòng nhập lý do xóa dữ liệu!"<br>Empty Reason → message "Please enter the reason for deletion!" |  |  |  |  |  |  |  |  |  |  |
| 6.5.3 | Nội dung đã khai báo Spec → hệ thống không cho xóa<br>Content already has a Spec → deletion is not allowed |  |  |  |  |  |  |  |  |  | Cần xóa giá trị Spec của nội dung trước khi xóa.<br>Delete the Spec values of the content first. |
| 6.4.2 | Nhấn ra ngoài hộp thoại → đóng hộp thoại, không xóa dữ liệu<br>Click outside the dialog → the dialog closes, nothing is deleted |  |  |  |  |  |  |  |  |  |  |
| 7. Xem lịch sử chỉnh sửa của nội dung IPQC/History Record |  |  |  |  |  |  |  |  |  |  |  |
| 7.1 | Nhấn Lịch sử tại dòng cần xem lịch sử<br>Click History on the row to view its history |  |  |  |  |  |  |  |  |  |  |
| 7.2 | Hộp thoại Lịch sử thay đổi hiển thị, mới nhất ở trên cùng<br>The History dialog is displayed, newest first |  |  |  |  |  |  |  |  |  | Nội dung đã xóa: xem tại màn Lịch sử tổng hợp.<br>Deleted contents: see the History Summary screen. |
| 8. Xem lịch sử tổng hợp/History Summary |  |  |  |  |  |  |  |  |  |  |  |
| 8.1 | Nhấn Lịch sử tổng hợp trên góc phải màn quản lý<br>Click History Summary at the top right of the management screen |  |  |  |  |  |  |  |  |  |  |
| 8.2 | Màn hình Lịch sử tổng hợp hiển thị<br>The IPQC Content History screen is displayed |  |  |  |  |  |  |  |  |  | Mặc định 7 ngày gần nhất; Tên công đoạn điền sẵn theo màn quản lý.<br>Default: last 7 days; Stage Name pre-filled from the management screen. |
| 8.3 | Chọn Tên công đoạn, nhập Mô tả, chọn Từ ngày, Đến ngày → nhấn Tìm kiếm<br>Select Stage Name, enter Description, select From, To → click Search |  |  |  |  |  |  |  |  |  | Đến ngày không được nhỏ hơn Từ ngày.<br>To date must not be earlier than From date. |
| 8.4 | Nhấn Đặt lại → điều kiện tìm kiếm về mặc định<br>Click Clear → search conditions return to default |  |  |  |  |  |  |  |  |  |  |
| 8.5 | Nhấn Quay lại → về màn quản lý<br>Click Back → return to the management screen |  |  |  |  |  |  |  |  |  |  |
