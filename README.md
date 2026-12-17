# VTACAD PRO v1.2

Bộ công cụ tự động hóa thiết kế, triển khai kết cấu bê tông cốt thép (BTCT), bóc tách khối lượng (QS), quản lý font tiếng Việt và in ấn hàng loạt gộp PDF không giới hạn trang dành cho Autodesk AutoCAD.

## 1. Yêu cầu hệ thống và liên kết tải nhanh

- **Hệ điều hành**: Windows 10 / 11 (64-bit).
- **Phiên bản AutoCAD**: AutoCAD 2015 đến AutoCAD 2026.
- **Tương thích `LISPSYS`, đa bản vẽ và bảo mật v30.0**: Bộ nạp `VTACAD_Loader.lsp` chạy với `PerDocument="True"` (nạp đầy đủ vào mọi tab `.dwg`, không còn mất lệnh ở bản vẽ thứ 2), loại bỏ kiểm tra mạng chặn UI khi khởi động, tự khôi phục biến hệ thống (`FILEDIA`, `CMDDIA`, `OSMODE`) và Undo Group khi bấm `ESC`, đồng thời xác thực bản quyền và `SHA256` thật ngay trong lõi nhị phân C# `VTAPdfMerge.exe`.
- **Tải trực tiếp bộ cài và kho font**:
  + Bộ cài chính (1 file duy nhất): [VTACAD_Setup.fas](https://raw.githubusercontent.com/tuanvu1925pro-collab/vtacad-updates/main/VTACAD_Setup.fas)
  + Gói mở rộng 345+ font SHX xây dựng: [VTACAD_Fonts.zip](https://raw.githubusercontent.com/tuanvu1925pro-collab/vtacad-updates/main/VTACAD_Fonts.zip)
  + Tệp kiểm tra phiên bản tự động: [version.txt](https://raw.githubusercontent.com/tuanvu1925pro-collab/vtacad-updates/main/version.txt)

## 2. Hướng dẫn cài đặt và cập nhật

### Cài đặt lần đầu (3 bước)

1. Tải file `VTACAD_Setup.fas` về máy (khuyên lưu vào một thư mục cố định không có dấu tiếng Việt, ví dụ `D:\VTACAD\`).
2. Mở AutoCAD, kéo thả trực tiếp file `VTACAD_Setup.fas` vào vùng vẽ (hoặc gõ lệnh `AP`, chọn file `VTACAD_Setup.fas`, bấm **Load**).
3. Chờ vài giây để bộ cài tự động giải nén vào `%APPDATA%\Autodesk\ApplicationPlugins\VTACAD.bundle\`, tích hợp sẵn 58 font SHX/BigFont cốt lõi và cấu hình thanh Ribbon 8 nhóm **VTACAD PRO** (kèm nút lớn **HƯỚNG DẪN** ở ngoài cùng bên phải). Nếu chưa thấy thanh Ribbon, hãy **tắt AutoCAD và mở lại**.

### Cập nhật phiên bản mới (1 lệnh duy nhất)

Khi có bản phát hành mới trên kho GitHub này, bạn chỉ cần gõ lệnh:

```text
CAPNHAT
```

Hệ thống sẽ tự động kiểm tra phiên bản mới từ `version.txt`, xác minh mã kiểm tra toàn vẹn `SHA256`, tải về và cài đặt ngay trong AutoCAD.

## 3. Danh mục lệnh tắt theo 8 nhóm trên thanh Ribbon

### Nhóm 1: TRUNG TÂM

| Lệnh tắt | Tên chức năng | Mô tả |
| :--- | :--- | :--- |
| `VTA_PRO` | Bảng lệnh Pro | Mở trung tâm điều khiển 2 cột gồm đầy đủ 20 công cụ (`VEDAM`, `VECOT`, `VESAN`, `IN`, `QIN`, `GOPPDF`, `CAIFONT`, `DOIFONT`, `SUAFONT`, `KICHHOAT`, `CAPNHAT`, `HDSD`...) |
| `VTA` | Menu cũ | Mở bảng điều khiển giao diện cổ điển |
| `VTA_SETUP` | Cài đặt | Mở hộp thoại quản lý trạng thái cài đặt, kiểm tra dung lượng file và icon |
| `CAPNHAT` | Cập nhật | Kiểm tra và tự động cập nhật phiên bản mới từ GitHub |
| `VTA_DIAG` | Chẩn đoán | In báo cáo kiểm tra chi tiết từng thành phần (FAS, CUIX, BMP, XML) |
| `VTA_REPAIR` | Sửa lỗi cài đặt | Xóa cache icon `.mnr` cũ, gắn lại đường dẫn và nạp lại thanh Ribbon |
| `KICHHOAT` (`VTA_LICENSE`) | Kích hoạt bản quyền | Xem Machine ID v2 (chống clone), Legacy ID v1, kiểm tra toàn vẹn file và kích hoạt Key v2.1 (HMAC-SHA256) hoặc Key v1 bản cũ |

### Nhóm 2: TRỤC VÀ DIM

| Lệnh tắt | Tên chức năng | Mô tả |
| :--- | :--- | :--- |
| `TRUC` (`VTRUC`) | Lưới trục | Vẽ hệ thống lưới trục định vị theo tiêu chuẩn bản vẽ xây dựng |
| `CDO` | Cao độ | Chèn ký hiệu cốt cao độ |
| `VMC` | Mặt cắt | Vẽ ký hiệu đường cắt mặt cắt |
| `TRICH` | Chi tiết | Vẽ ký hiệu vòng tròn trích chi tiết |
| `VDIM` (`DDA`) | Auto-Dim | Tự động ghi kích thước 3 lớp |
| `ADMC` | Dim mặt cắt | Tự động ghi kích thước cho mặt cắt |
| `VCD` | Cắt chân Dim | Cắt và gióng thẳng hàng chân đường kích thước |

### Nhóm 3: KẾT CẤU BTCT

| Lệnh tắt | Tên chức năng | Mô tả |
| :--- | :--- | :--- |
| `VEDAM` | Vẽ dầm | Triển khai mặt cắt dọc, mặt cắt ngang và bảng thống kê cốt thép dầm (1 đến 5 nhịp, 2 đầu công xôn, thép treo dầm phụ) |
| `VECOT` | Vẽ cột | Triển khai chi tiết cột nhiều tầng (1 đến 5 tầng, giật cấp tiết diện, thép chờ, đai gia cường) |
| `VESAN` | Vẽ sàn | Triển khai mặt bằng cốt thép sàn, mặt cắt trích phóng đại 1-1 và bảng thống kê thép |
| `VEMONG` | Vẽ móng | Triển khai mặt bằng, mặt cắt 1-1 và bảng thống kê thép Móng đơn BTCT hoặc Đài cọc (2, 3, 4, 5, 6 cọc) |

### Nhóm 4: BÓC TÁCH QS

| Lệnh tắt | Tên chức năng | Mô tả |
| :--- | :--- | :--- |
| `BAOCAO` | Báo cáo QS | Xuất báo cáo phân tích và thống kê bản vẽ dạng HTML5 tương tác |
| `QSCOT` | QS Cột | Bóc tách khối lượng cột tự động |
| `QSTUONG` | QS Tường | Bóc tách khối lượng tường tự động |
| `BGM` | Giằng móng | Bóc tách khối lượng giằng móng |
| `BGME` | Excel Giằng | Xuất bảng thống kê giằng móng sang Excel |
| `TRGM` | Trỏ tia Giằng | Vẽ tia chỉ điểm kiểm tra đối tượng giằng móng đã bóc |
| `XGM` | Xóa nét Giằng | Xóa nhanh các nét đo và tia giằng móng |
| `TKB` (`VTKB`) | Đếm Block | Thống kê số lượng Block trong vùng chọn |
| `TBE` / `TXTE` / `BGME` / `XEXCEL` | Xuất bảng Excel (`.xlsx`) | Quét chọn bất kỳ bảng nào trên bản vẽ (`ACAD_TABLE` hoặc bảng vẽ bằng `LINE` và `TEXT`) để xuất thẳng ra file `.xlsx` thật, không lỗi COM |
| `VTC` | Xóa tia trỏ | Xóa sạch toàn bộ tia chỉ điểm Block |
| `TKTEXT` | Đếm Text | Thống kê nội dung và số lượng Text |
| `TXTE` | Excel Text | Xuất bảng thống kê Text sang Excel |
| `TRT` | Trỏ tia Text | Vẽ tia chỉ điểm kiểm tra các đối tượng Text đã thống kê |

### Nhóm 5: QA VÀ FONT

| Lệnh tắt | Tên chức năng | Mô tả |
| :--- | :--- | :--- |
| `DOIFONT` | Đổi Font | Chuyển mã TCVN3, VNI-Windows và BigFont SHX sang Unicode (có tùy chọn ép đồng bộ toàn bộ TextStyle và font MText) |
| `CAIFONT` | Cài Font | Tải và cài trọn bộ 345+ font SHX từ GitHub hoặc cài hàng loạt `.SHX`, `.TTF`, `.OTF` từ thư mục bất kỳ trên máy |
| `SUAFONT` | Sửa Font | Tự động quét và vá lỗi thiếu font, giải mã BigFont/TCVN3/VNI trên toàn bản vẽ về font Unicode |
| `SOILOI` | Soi lỗi QA | Kiểm tra lỗi bản vẽ tự động (`XOAQA` để xóa đánh dấu) |
| `SOSANH` | So sánh BV | So sánh sai khác giữa hai phiên bản bản vẽ (`XOADIFF` để xóa đánh dấu) |

### Nhóm 6: IN ẤN VÀ PDF

| Lệnh tắt | Tên chức năng | Mô tả |
| :--- | :--- | :--- |
| `VIN` (`MPLOT`/`TPL`) | In hàng loạt | Hộp thoại in hàng loạt từ Model Space hoặc Layout, chọn rõ 2 chế độ **Gộp file** hoặc **Không gộp file** |
| `QIN` | In nhanh | Quét chọn hoặc nhấn Enter để in và tự gộp toàn bộ khung bản vẽ thành 1 file PDF |
| `GOPPDF` | Gộp PDF | Công cụ gộp nhanh hàng trăm đến hơn 1.000 file PDF lẻ trong một thư mục theo thứ tự số tự nhiên |
| `DMBV` | Danh mục BV | Tự động lập bảng danh mục bản vẽ |

### Nhóm 7: TIỆN ÍCH

| Lệnh tắt | Tên chức năng | Mô tả |
| :--- | :--- | :--- |
| `VDT` | Diện tích | Đo diện tích liên tục |
| `VTL` | Chiều dài | Tính tổng chiều dài đường cong theo Layer |
| `VDS` | Đánh số | Đánh số thứ tự tăng dần thông minh |
| `VPU` | Dọn rác | Dọn sạch đối tượng rác làm nhẹ bản vẽ |

### Nhóm 8: HƯỚNG DẪN (Nút lớn cuối thanh Ribbon)

| Lệnh tắt | Tên chức năng | Mô tả |
| :--- | :--- | :--- |
| `HDSD` (`VTA_HELP`) | Hướng dẫn | Mở trang hướng dẫn sử dụng HTML5 ngoại tuyến (có ô tìm kiếm nhanh mọi lệnh) và in tóm tắt lệnh ngay trên AutoCAD |

## 4. Hướng dẫn nhanh 3 tính năng thường dùng

### In hàng loạt và gộp PDF (`VIN`, `QIN`, `GOPPDF`)

- Gõ `VIN` để mở hộp thoại in.
- Chọn máy in (`DWG To PDF.pc3`), khổ giấy, nét in (CTB), phương thức bắt khung (`Block Khung` hoặc `Polyline`) và thư mục lưu file PDF.
- Tại mục **5. CHE DO XUAT FILE PDF**, chọn rõ 1 trong 2 chế độ:
  + **Gop file**: Tự động gộp toàn bộ trang in thành 1 file PDF duy nhất bằng bộ gộp offline `VTAPdfMerge.exe` (không giới hạn số lượng bản vẽ). Có tùy chọn phụ giữ thêm bản sao các file trang lẻ nếu cần.
  + **Khong gop file**: Xuất trực tiếp từng trang thành các file PDF riêng đánh số thứ tự (`TenBanVe_01.pdf`, `TenBanVe_02.pdf`, ...) vào thư mục đích.
- Nếu file PDF tổng hợp cũ đang được mở sẵn trong trình đọc PDF, hệ thống sẽ **tự động lưu nối tiếp** sang tên mới (ví dụ `*_FULL_2.pdf`) để không bị mất kết quả in.

### Cài kho 345+ font SHX và xử lý lỗi chữ (`CAIFONT`, `DOIFONT`, `SUAFONT`)

- Bấm nút **Cài Font** (hoặc gõ `CAIFONT`):
  + Chọn nút **1. Tải và cài trọn bộ 345+ Font SHX chuẩn xây dựng** để nạp tự động vào thư mục `VTACAD.bundle\Contents\Fonts` (không cần quyền Admin ổ C).
  + Hoặc chọn nút **2. Chọn thư mục trên máy** để cài hàng loạt file `.SHX`, `.TTF`, `.OTF` vào AutoCAD và Windows User Fonts (`%LOCALAPPDATA%\Microsoft\Windows\Fonts`), tự bỏ qua các file đang bị khóa để không kẹt giữa chừng.
- Với các bản vẽ dùng font **BigFont SHX** gõ dấu gạch chéo (ví dụ chữ hiện ra dạng `THE/SP CH/{/F CO/M/JT C-1`, `6/G22`, `/G8a150`), hãy chạy `SUAFONT` hoặc `DOIFONT` để chuyển thẳng sang tiếng Việt Unicode chuẩn (`THÉP CHỜ CỘT C-1`, `6Ø22`, `Ø8a150`) mà vẫn giữ nguyên an toàn các tỷ lệ `1/50`, `m/s`, `kg/m2`, `L/d=20`.
- Khi máy đã cài sẵn nhiều font cũ và muốn đồng bộ toàn bộ bản vẽ về duy nhất 1 font Unicode, hãy tích chọn mục **Ép đồng bộ tất cả TextStyle và font MText về font đích** trong hộp thoại `DOIFONT`.

### Triển khai kết cấu BTCT (`VEDAM`, `VECOT`, `VESAN`)

- Gõ `VEDAM`, `VECOT` hoặc `VESAN` (hoặc bấm trực tiếp 3 nút lớn tại nhóm **KẾT CẤU BTCT** trên Ribbon).
- Chọn mẫu nhanh hoặc nhập trực tiếp kích thước tiết diện, số nhịp/số tầng, đường kính thép chủ, bước đai và tỷ lệ bản vẽ.
- Phần mềm tự động vẽ đồng thời mặt cắt dọc, mặt cắt ngang tỷ lệ phóng đại và bảng thống kê cốt thép.

## 5. Xử lý sự cố thường gặp

- **Lỗi `bad fast-load format in file: ...fas` khi nạp file `.fas`**:
  + Nguyên nhân do biến hệ thống `LISPSYS` trong AutoCAD bị đổi về `0` (thường do một lisp cũ khác gây ra).
  + Cách xử lý: Gõ `LISPSYS`, nhấn `Enter`, nhập `1`, nhấn `Enter`, sau đó **tắt hẳn AutoCAD và mở lại**.
  + Từ bản `v28.0` trở đi, toàn bộ mã nguồn đều được biên dịch `.fas` bảo mật (không để lại file chữ rõ `.lsp`), `VTACAD_Loader.lsp` sẽ tự động khôi phục `LISPSYS = 1` và nhắc bạn khởi động lại AutoCAD 1 lần để nạp bản mã hóa.
- **Không thấy thanh Ribbon hoặc icon hiển thị cũ**:
  + Đóng và mở lại AutoCAD, hoặc gõ lệnh `VTA_REPAIR` để xóa cache `.mnr` cũ và nạp lại `VTACAD.cuix`.
- **Gõ `IN` lại nhảy sang lệnh `INTERSECT` mặc định của AutoCAD**:
  + Nghĩa là cửa sổ AutoCAD đang mở chưa được nạp plugin (thường xảy ra khi vừa cài cập nhật nhưng chưa tắt mở lại AutoCAD). Hãy lưu bản vẽ, đóng hoàn toàn AutoCAD rồi mở lại.
- **Kiểm tra tình trạng cài đặt đầy đủ**:
  + Gõ lệnh `VTA_DIAG` để xem báo cáo kiểm tra chi tiết từng file thành phần.
