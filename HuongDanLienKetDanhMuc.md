# Hướng dẫn liên kết Danh mục với Biên bản

> Mở trang này trong Excel: tab **CBT.QCQS → Công cụ KCS → Hướng dẫn liên kết Danh mục với Biên bản**.

Làm theo trang này để có: **một sheet danh mục** ghi mọi công việc, mỗi việc một dòng, và **một sheet biên bản** tự đổi nội dung theo dòng đang chọn của danh mục.

Ví dụ dùng 2 sheet của file biểu mẫu kèm theo: danh mục `XD.List` và biên bản `XD.NTAB`. Tên sheet, tên cột chỉ là ví dụ, bạn đặt tùy ý.

## Mục lục

- [1. Hiểu nhanh](#hieu-nhanh)
- [2. Tạo mã cho sheet danh mục](#danh-muc)
- [3. Tạo mã cho sheet biên bản](#bien-ban)
- [4. Đưa dữ liệu vào vùng in](#vung-in)
- [5. Lấy thêm thông tin dự án](#thong-tin)
- [6. Đổi dòng và kiểm tra](#doi-dong)
- [7. Biên bản lấy dữ liệu từ 2 danh mục](#hai-danh-muc)
- [8. Lỗi thường gặp](#loi)

<a id="hieu-nhanh"></a>
## 1. Hiểu nhanh

Dữ liệu đi qua 4 chặng:

| Chặng | Ở đâu | Ví dụ |
|---|---|---|
| 1. Dòng công việc | Danh mục, vùng dữ liệu | Dòng có mã `M37` |
| 2. Dòng đang chọn | Danh mục, dòng có mã `Select` ở cột đầu mục | Ô bên phải chữ `Select` ghi `M37`, cả dòng hiện dữ liệu của `M37` |
| 3. Cột `Select` | Biên bản, ngoài vùng in | Lấy từng ô của dòng đang chọn |
| 4. Ô in ra | Biên bản, trong vùng in | `=AH6`, `=TTText(AH18,150)` |

Đổi mã ở chặng 2 là cả biên bản đổi theo.

**Chữ `Select` nằm ở 2 nơi, cần đủ cả hai:**

- Ở **danh mục**: trong **cột đầu mục**, đánh dấu **dòng** đang chọn.
- Ở **biên bản**: tại **dòng 3**, đánh dấu **cột** nhận dữ liệu.

<a id="danh-muc"></a>
## 2. Tạo mã cho sheet danh mục

![Mã của sheet danh mục XD.List](HinhLienKetDanhMuc/01_DanhMuc.png)

| Số | Vùng | Ghi gì |
|---|---|---|
| ① | Cột đầu mục, dòng 1–3 | `TenSheet`, `TieuDe`, `KyHieu` |
| ② | Dòng `Select` | Chữ `Select` ở cột đầu mục. Ô bên phải là mã dòng đang chọn |
| ③ | Dòng 2 | **Tên cột**. Biên bản tìm cột theo tên này |
| ④ | Cột đầu mục, vùng dữ liệu | Mã của từng dòng: `="M"&ROW()` |

Các bước với danh mục tự lập:

1. Chèn 1 cột trống ở bên trái và 3 dòng trống ở trên cùng, rồi ghi 3 mã ở ①.
2. Dành **dòng 4** cho dòng đang chọn: ghi `Select` ở cột đầu mục. Dòng 4 đã có dữ liệu thì chèn thêm 1 dòng.
3. Bên dưới, ghi các mốc ở cột đầu mục: `Start` (dòng bắt đầu bảng), `Title` (dòng tiêu đề), `Filter` (dòng số cột, ngay trên dữ liệu), `End` (ngay sau dòng dữ liệu cuối).
4. Ở dòng 3, ghi `Start` tại cột đầu của vùng in và `EndPrint` tại cột ngay sau vùng in.
5. Ở dòng 2, ghi tên cho từng cột. **Không để 2 cột trùng tên.**
6. Ghi `="M"&ROW()` ở cột đầu mục cho mọi dòng dữ liệu.
7. Chọn 1 dòng dữ liệu, bấm **Chọn dòng**, rồi bấm **Update sheet**. Add-in tự viết công thức cho cả dòng `Select`; không gõ tay vào dòng này.

Ý nghĩa đầy đủ của các mốc: [Cấu trúc sheet](HuongDanCauTrucSheet.md#cac-moc). Chỉ in một số dòng thì thêm cột `LocIn`: [Mã cột, mục LocIn](HuongDanMaCot.md#locin).

<a id="bien-ban"></a>
## 3. Tạo mã cho sheet biên bản

![Cột MaCot và Select của biên bản XD.NTAB](HinhLienKetDanhMuc/02_BienBan.png)

| Số | Vùng | Ghi gì |
|---|---|---|
| ① | 3 dòng đầu của 2 cột phụ | Dòng 1: tên sheet danh mục (`XD.List`) ở **cả hai cột**. Dòng 3: `MaCot` và `Select` |
| ② | Cột `MaCot` | **Tên cột** (dòng 2) của danh mục cần lấy, vd `Ngày N.Thu` |
| ③ | Cột `Select` | Update sheet tự ghi công thức. Không gõ tay |
| ④ | Vùng in | Ô biên bản trỏ sang cột `Select` cùng dòng |

Các bước:

1. Biên bản cũng cần 3 mã `TenSheet` / `TieuDe` / `KyHieu` ở cột đầu mục, mốc `Start` và `End`.
2. Chọn 2 cột trống **bên phải vùng in**, đặt cạnh nhau.
3. Dòng 1 của cả hai cột: gõ đúng tên sheet danh mục.
4. Dòng 3: cột trái ghi `MaCot`, cột phải ghi `Select`.
5. Chọn ô cột `MaCot` tại dòng cần dữ liệu, bấm **Gán mã**, rồi kích đúp tên cột trong danh sách. Làm vậy cho từng dòng.
6. Bấm **Update sheet**.

![Gán tên cột bằng form Gán mã](HinhGanMa/16_GanMa_MaCot.png)

Sau Update sheet, ô dòng 2 của cột `Select` có link **Về danh mục**: bấm vào là về đúng dòng đang chọn.

<a id="vung-in"></a>
## 4. Đưa dữ liệu vào vùng in

Trong vùng in, trỏ ô sang cột `Select` cùng dòng. Vài cách trong `XD.NTAB`:

| Cần in | Công thức | Ghi chú |
|---|---|---|
| Nguyên giá trị | `=AH19` | Ô nguồn trống thì in ra `0` |
| Chữ, trống thì để trống | `=TTText(AH18,150)` | [TTText](HuongDanHamTuTao.md) |
| Ngày viết bằng chữ | `=AF6&TTDateLong(AH6,10)` | `AF6` là tên tỉnh |
| Ghép chữ | `="BIÊN BẢN SỐ: "&AH8&C8` | `C8` là đuôi `/NTCV` |

Nội dung dài ngắn khác nhau theo từng dòng: dùng [cột CaoDong](HuongDanCaoDong.md).

<a id="thong-tin"></a>
## 5. Lấy thêm thông tin dự án

Tên dự án, gói thầu, nhà thầu… giống nhau ở mọi biên bản nên để ở sheet `ThongTin`, lấy theo **mã dòng** chứ không theo dòng đang chọn:

- Thêm cột có dòng 1 = `ThongTin`, dòng 3 = `MaDong`. Ở mỗi dòng ghi mã như `da` (dự án), `gt` (gói thầu).
- Thêm cột bên phải có dòng 1 = `ThongTin`, dòng 3 = mã cột cần lấy, rồi **Update sheet**.

Chi tiết và hình: [Mã cột, mục MaDong](HuongDanMaCot.md#madong).

<a id="doi-dong"></a>
## 6. Đổi dòng và kiểm tra

| Nút | Đứng ở đâu | Kết quả |
|---|---|---|
| **Chọn dòng** | Danh mục, tại dòng cần xem | Biên bản chuyển sang dòng đó |
| **Tăng dòng / Giảm dòng** | Danh mục hoặc biên bản | Sang dòng kế tiếp / liền trước. Danh mục có cột `LocIn` thì bỏ qua dòng để trống hoặc ghi `0` ở cột này |
| **Go to sheet** | Danh mục, tại ô ghi tên biên bản ở cột `TenSheet` | Chọn dòng đó rồi mở biên bản |

Kiểm tra nhanh: đứng ở biên bản, bấm **Tăng dòng** vài lần. Số biên bản, ngày, tên công việc phải đổi cùng lúc.

Đã chạy đúng thì in hàng loạt: [In nhiều sheet](HuongDanInNhieuSheet.md).

<a id="hai-danh-muc"></a>
## 7. Biên bản lấy dữ liệu từ 2 danh mục

Một biên bản có thể có 2 cặp cột `MaCot` / `Select`, mỗi cặp một danh mục. Khi đó nút **Tăng dòng / Giảm dòng** dùng danh mục của cột `Select` **nằm bên phải cùng**.

Ví dụ biên bản lấy công việc từ `XD.List` và lấy thêm tiêu chuẩn từ sheet `TCVN`:

| | Cột AH | Cột AI | Cột AJ | Cột AK | Tăng / Giảm dòng |
|---|---|---|---|---|---|
| **Sai** | `XD.List` `MaCot` | `XD.List` `Select` | `TCVN` `MaCot` | `TCVN` `Select` | Tìm dòng `Select` ở `TCVN`, không có → báo thiếu điều kiện |
| **Đúng** | `TCVN` `MaCot` | `TCVN` `Select` | `XD.List` `MaCot` | `XD.List` `Select` | Đổi dòng của `XD.List` |

Cách xử lý, chọn một:

- Cặp cột bên phải **không dùng tới**: xóa chữ `Select` ở dòng 3 của cột đó.
- Cặp cột bên phải **có dùng**: chuyển cặp cột của danh mục chính sang bên phải cùng (Cut → Insert Cut Cells, công thức trong vùng in tự đổi theo).
- Hoặc đứng ở sheet danh mục chính rồi bấm Tăng / Giảm dòng, không cần sửa gì.

<a id="loi"></a>
## 8. Lỗi thường gặp

### Thông báo "Chua du dieu kien" khi bấm Tăng / Giảm dòng

Dòng cuối của thông báo cho biết **sheet nào** thiếu mã `Select` và tên sheet đó **ghi ở ô nào**, ví dụ:

> Sheet "TCVN" (ten ghi o o AK1) khong co dong co ma Select o cot TenSheet-TieuDe-KyHieu.

- Sheet đó **không phải** danh mục chính: làm theo [mục 7](#hai-danh-muc).
- Sheet đó **là** danh mục chính: thêm dòng `Select` theo [mục 2](#danh-muc).
- Thông báo không có phần "ten ghi o o …": bạn đang đứng ở chính sheet thiếu mã.

### Lỗi khác

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| "Ten sheet: … khong ton tai" | Dòng 1 cột `Select` ghi sai tên, hoặc sheet đã đổi tên | Sửa dòng 1 cho khớp tên sheet, rồi Update sheet |
| Cột `Select` ra `#N/A`, `0` hoặc trống | Chữ ở cột `MaCot` không khớp tên cột (dòng 2) của danh mục | Gán lại bằng form **Gán mã** thay vì gõ tay |
| Biên bản không đổi khi Tăng dòng | Ô trong vùng in gõ chữ cứng, hoặc Excel đang ở chế độ tính tay | Trỏ ô sang cột `Select`; **Formulas → Calculation Options → Automatic** |
| Tăng dòng bỏ qua một số dòng | Cột `LocIn` của dòng đó trống hoặc bằng `0` | Ghi `1` vào cột `LocIn` |
| Dòng mới thêm không lấy được | Dòng nằm dưới mốc `End`, hoặc chưa có mã ở cột đầu mục | Chèn dòng phía trên `End`, chép mã `="M"&ROW()`, rồi Update sheet |

[↑ Về Mục lục](#mục-lục)
