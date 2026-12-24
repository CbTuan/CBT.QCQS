<div lang="vi">

# Hướng dẫn liên kết Danh mục với Biên bản

> **Chữ trên trang bị đổi lạ** (vd "bản in" thành "bản trong")? Trình duyệt đang **tự dịch** trang: bấm biểu tượng dịch ở thanh địa chỉ → **Hiện bản gốc**, chọn **Không bao giờ dịch trang web này**, rồi tải lại trang (`Ctrl + F5`).

> Mở trang này trong Excel: tab **CBT.QCQS → Công cụ KCS → Hướng dẫn liên kết Danh mục với Biên bản**.

Bạn có một bảng nhiều công việc và phải lập cho **mỗi việc một biên bản**. Làm xong trang này, bạn chỉ cần **một** mẫu biên bản: bấm **Tăng dòng**, biên bản tự đổi sang việc kế tiếp.

![Cùng một biên bản, đổi theo 3 dòng của danh mục](HinhLienKetDanhMuc/0_KetQua.png)

Trang này làm **một ví dụ từ đầu đến cuối**. Nên làm đúng ví dụ một lần (đúng tên sheet, đúng địa chỉ ô), rồi mới áp vào file của bạn.

## Mục lục

**Làm theo thứ tự:**

- [Chuẩn bị](#chuan-bi)
- [Bước 1. Gõ bảng danh mục](#buoc-1)
- [Bước 2. Tạo mã cho danh mục](#danh-muc)
- [Bước 3. Gõ mẫu biên bản](#buoc-3)
- [Bước 4. Nối biên bản với danh mục](#bien-ban)
- [Bước 5. Đưa dữ liệu vào biên bản](#vung-in)
- [Bước 6. Đổi dòng và xem kết quả](#doi-dong)

**Khi đã làm được:**

- [Vì sao biên bản tự đổi](#hieu-nhanh)
- [Thêm công việc mới](#them-viec)
- [Áp dụng cho file của bạn](#ap-dung)
- [Lấy tên dự án, gói thầu](#thong-tin)
- [Biên bản lấy dữ liệu từ 2 danh mục](#hai-danh-muc)
- [Lỗi thường gặp](#loi)

<a id="chuan-bi"></a>
## Chuẩn bị

Mở Excel có tab **CBT.QCQS**, rồi chọn một trong hai cách:

- **Cách nhanh:** tải [file thực hành](https://github.com/CbTuan/CBT.QCQS/raw/main/ThucHanhLienKet.xlsx), mở ra, bấm **Enable Editing**. File đã gõ sẵn bảng ở bước 1 và mẫu ở bước 3, bạn chỉ làm bước 2, 4, 5, 6. Hai sheet `DanhMuc.XONG` và `BienBan.XONG` là kết quả để so.
- **Tự gõ:** mở file Excel trống, làm đủ 6 bước.

Trong hình, **khung đỏ** là ô bạn gõ, **khung xanh** là ô add-in tự ghi.

Bốn nút sẽ dùng, đều ở tab **CBT.QCQS**:

| Nút | Nhóm |
|---|---|
| **Update sheet**, **Gán mã** | Sheet |
| **Chọn dòng**, **Tăng dòng** | Hồ sơ KCS |

<a id="buoc-1"></a>
## Bước 1. Gõ bảng danh mục

**Làm gì:** đổi tên sheet thành `DanhMuc`, gõ bảng như hình, **đúng vị trí ô** (dòng 1 để trống).

![Bảng danh mục gõ như bảng Excel thường](HinhLienKetDanhMuc/1_BangDanhMuc.png)

**Phải thấy:** một bảng Excel bình thường, chưa có mã gì.

<a id="danh-muc"></a>
## Bước 2. Tạo mã cho danh mục

### 2.1. Cho add-in tạo khung mã

**Làm gì:** đứng ở sheet `DanhMuc`, bấm **Update sheet**. Add-in hỏi chèn thêm 1 cột và 3 dòng, bấm **Yes**.

**Phải thấy:** cả bảng dịch sang phải 1 cột, xuống 3 dòng. Cột A có `TenSheet`, `TieuDe`, `KyHieu`, `Start`.

![Sau khi bấm Update sheet lần đầu](HinhLienKetDanhMuc/2_SauUpdateLan1.png)

### 2.2. Ghi mã

**Làm gì:** gõ vào các ô khung đỏ.

![Các ô mã cần gõ ở sheet danh mục](HinhLienKetDanhMuc/3_GhiMaDanhMuc.png)

| Ô | Gõ | Để làm gì |
|---|---|---|
| `A4` | `Select` (gõ đè chữ `Start`) | Dòng 4 sẽ chứa **việc đang chọn** |
| `A5` | `Start` | Danh mục bắt đầu từ đây |
| `A7` | `Title` | Dòng đầu của tiêu đề bảng |
| `A8` | `Filter` | Dòng cuối của tiêu đề, dữ liệu nằm ngay dưới |
| `A9` | `="M"&ROW()` rồi chép xuống `A10`, `A11` | **Mã của từng việc**: `M9`, `M10`, `M11` |
| `B3` | `Start` | Cột đầu của bảng |
| `C2` đến `F2` | `Số biên bản`, `Công việc`, `Vị trí`, `Ngày nghiệm thu` | **Tên cột**, biên bản sẽ gọi cột theo tên này |

### 2.3. Chọn việc đầu tiên

**Làm gì:** bấm vào ô `A9`, bấm **Chọn dòng**, rồi bấm **Update sheet**.

**Phải thấy:** ô `B4` ghi `M9`, dòng 4 hiện đúng nội dung của việc thứ nhất.

![Dòng Select hiện dữ liệu của việc đang chọn](HinhLienKetDanhMuc/4_DongSelect.png)

Ngày ở ô `F4` có thể hiện thành số `46455`. Đó là ngày 09/03/2027 dưới dạng số, không phải lỗi.

**Nếu không thấy:**

- `B4` trống: lúc bấm **Chọn dòng** bạn đứng ở dòng chưa có mã. Bấm lại vào `A9` rồi làm lại.
- Dòng 4 chỉ có `B4`: bạn chưa bấm **Update sheet** sau khi ghi `Select`.

<a id="buoc-3"></a>
## Bước 3. Gõ mẫu biên bản

**Làm gì:** thêm sheet mới tên `BienBan`, gõ mẫu như hình. Chỗ nào thay đổi theo từng việc thì **để trống** (`B5`, `B7`, `B8`, `B9`).

![Mẫu biên bản, chỗ thay đổi để trống](HinhLienKetDanhMuc/5_MauBienBan.png)

**Phải thấy:** một mẫu biên bản chưa có số, tên việc, vị trí, ngày.

<a id="bien-ban"></a>
## Bước 4. Nối biên bản với danh mục

### 4.1. Cho add-in tạo khung mã

**Làm gì:** đứng ở sheet `BienBan`, bấm **Update sheet**, chọn **Yes**.

**Phải thấy:** mẫu dịch sang phải 1 cột, xuống 3 dòng. Ô `F3` có chữ `EndPrint`: từ cột này sang phải là phần **không in**.

### 4.2. Khai báo 2 cột nối

**Làm gì:** gõ 4 ô ở cột `G` và `H`, bên phải `EndPrint`:

| | Cột G | Cột H |
|---|---|---|
| Dòng 1 | `DanhMuc` | `DanhMuc` |
| Dòng 3 | `MaCot` | `Select` |

- Dòng 1 là **tên sheet danh mục**, phải gõ đúng tên.
- Cột `MaCot`: bạn ghi **cần lấy cột nào**.
- Cột `Select`: add-in trả về **nội dung của cột đó** ở việc đang chọn.

### 4.3. Chọn cột cần lấy

**Làm gì:** bấm vào ô `G8` (cùng dòng với chữ "Số:"), bấm **Gán mã**. Form hiện tên các cột của danh mục, **kích đúp** `Số biên bản`. Làm tiếp như bảng:

| Bấm vào ô | Cùng dòng với | Kích đúp |
|---|---|---|
| `G8` | Số: | `Số biên bản` |
| `G10` | Công việc: | `Công việc` |
| `G11` | Vị trí: | `Vị trí` |
| `G12` | Ngày nghiệm thu: | `Ngày nghiệm thu` |

![Chọn ô G10, kích đúp tên cột trong form Gán mã](HinhLienKetDanhMuc/6_GanMaCot.png)

Form không đóng khi bạn chọn ô khác, nên không phải mở lại.

### 4.4. Lấy dữ liệu

**Làm gì:** bấm **Update sheet**.

**Phải thấy:** cột `H` hiện dữ liệu của việc thứ nhất.

![Cột Select có dữ liệu của việc đang chọn](HinhLienKetDanhMuc/7_CotSelect.png)

**Nếu không thấy:**

- Form Gán mã trống: ô `G1` gõ sai tên sheet, hoặc dòng 2 của `DanhMuc` chưa có tên cột.
- Một ô ở cột `H` trống: chữ ở cột `G` không khớp tên cột ở dòng 2 của danh mục. Gán lại bằng **Gán mã**, đừng gõ tay.

<a id="vung-in"></a>
## Bước 5. Đưa dữ liệu vào biên bản

**Làm gì:** gõ công thức vào 4 ô trống của mẫu, mỗi ô trỏ sang cột `H` **cùng dòng**:

| Ô | Gõ |
|---|---|
| `C8` | `=H8` |
| `C10` | `=H10` |
| `C11` | `=H11` |
| `C12` | `=H12`, rồi định dạng ngày: **Home → Number Format → Short Date** |

**Phải thấy:** biên bản của việc thứ nhất đã đủ nội dung.

![Bốn ô của biên bản trỏ sang cột Select](HinhLienKetDanhMuc/8_TroOVungIn.png)

<a id="doi-dong"></a>
## Bước 6. Đổi dòng và xem kết quả

**Làm gì:** vẫn đứng ở `BienBan`, bấm **Tăng dòng** 2 lần.

**Phải thấy:** số, công việc, ngày của biên bản đổi cùng lúc:

| Lần bấm | Số | Công việc | Ngày nghiệm thu |
|---|---|---|---|
| Chưa bấm | 01/NT | Đào đất hố móng | 09/03/2027 |
| Lần 1 | 02/NT | Lắp dựng cốt thép móng | 12/03/2027 |
| Lần 2 | 03/NT | Đổ bê tông móng | 15/03/2027 |

Bấm thêm lần nữa thì quay về việc đầu.

**Nếu không thấy:**

- Hiện thông báo "Chua du dieu kien": xem [Lỗi thường gặp](#loi).
- Bấm mà biên bản đứng yên: ô trong mẫu đang gõ chữ cứng chứ không phải `=H…`, hoặc Excel đang tính tay. Vào **Formulas → Calculation Options → Automatic**.

**Vậy là xong.** Khi lưu, nếu Excel nhắc file có VB project (macro) thì chọn **No** và lưu dạng `.xlsm`. Phần macro này là các hàm tự tạo do add-in chép vào khi Update sheet.

---

<a id="hieu-nhanh"></a>
## Vì sao biên bản tự đổi

Dữ liệu đi qua 4 chặng. Bấm **Tăng dòng** chỉ đổi mã ở chặng 2, phần còn lại tự chạy theo:

| Chặng | Ở ví dụ trên | Nội dung |
|---|---|---|
| 1. Bảng danh mục | `DanhMuc`, dòng 9 đến 11 | Mọi công việc |
| 2. Dòng `Select` | `DanhMuc`, dòng 4 | Một việc đang chọn, theo mã ở `B4` |
| 3. Cột `Select` | `BienBan`, cột H | Từng nội dung của việc đang chọn |
| 4. Ô in ra | `BienBan`, cột C | `=H8`, `=H10`… |

Chữ `Select` có ở **2 nơi và cần đủ cả hai**: ở danh mục nó đánh dấu một **dòng** (cột A), ở biên bản nó đánh dấu một **cột** (dòng 3).

<a id="them-viec"></a>
## Thêm công việc mới

1. Ở `DanhMuc`, gõ việc thứ 4 vào dòng 12.
2. Chép ô `A11` xuống `A12` để có mã `M12`.

Quay lại `BienBan` bấm **Tăng dòng** là tới được việc mới. Dòng thêm phải nằm **phía trên** ô có chữ `End` ở cột A. Sắp hết chỗ thì chèn thêm dòng phía trên `End`.

<a id="ap-dung"></a>
## Áp dụng cho file của bạn

- **Tên sheet, tên cột** đặt tùy ý. Không để 2 cột của danh mục trùng tên ở dòng 2.
- **Bảng đã có sẵn, dòng 1 có chữ:** sau Update lần đầu, chèn thêm một dòng trống tại dòng 4 để dành cho `Select`, và để chữ `Start` ở dòng 5.
- **Nhiều mẫu biên bản** dùng chung một danh mục được: mỗi mẫu làm bước 3 đến bước 5.
- **Nội dung dài, cần tự giãn dòng:** dùng [cột CaoDong](HuongDanCaoDong.md).
- **Ghép chữ với dữ liệu:** `="Số: "&H8`. Ô nguồn có thể trống thì dùng `=TTText(H11,150)` để không in ra số `0`, xem [Hàm tự tạo](HuongDanHamTuTao.md).
- **In hàng loạt mọi biên bản:** [In nhiều sheet](HuongDanInNhieuSheet.md). Cột `LocIn` để chọn dòng nào được in: [Mã cột, mục LocIn](HuongDanMaCot.md#locin).
- **Ý nghĩa đầy đủ của các mốc:** [Cấu trúc sheet](HuongDanCauTrucSheet.md#cac-moc).

Muốn xem mẫu hoàn chỉnh hơn: chèn `XD.List` và `XD.NTAB` từ menu **QC Form**, hai sheet này nối với nhau đúng theo cách trên.

<a id="thong-tin"></a>
## Lấy tên dự án, gói thầu

Tên dự án, gói thầu, nhà thầu giống nhau ở mọi biên bản nên để ở sheet riêng (`ThongTin`) và lấy theo **mã dòng**, không theo việc đang chọn. Cách làm và hình: [Mã cột, mục MaDong](HuongDanMaCot.md#madong).

<a id="hai-danh-muc"></a>
## Biên bản lấy dữ liệu từ 2 danh mục

Một biên bản có thể có 2 cặp cột `MaCot` / `Select`, mỗi cặp một danh mục. Khi đó **Tăng dòng / Giảm dòng** dùng danh mục của cột `Select` **nằm bên phải cùng**.

Ví dụ biên bản lấy công việc từ `DanhMuc`, lấy thêm tiêu chuẩn từ sheet `TCVN`:

| | Cặp bên trái | Cặp bên phải | Khi bấm Tăng dòng |
|---|---|---|---|
| **Sai** | `DanhMuc` | `TCVN` | Tìm dòng `Select` ở `TCVN`, không có nên báo thiếu điều kiện |
| **Đúng** | `TCVN` | `DanhMuc` | Đổi việc của `DanhMuc` |

Chọn một cách xử lý:

- Cặp bên phải **không dùng tới**: xóa chữ `Select` ở dòng 3 của cột đó.
- Cặp bên phải **có dùng**: chuyển cặp cột của danh mục chính sang bên phải cùng (Cut → Insert Cut Cells, công thức trong mẫu tự đổi theo).
- Hoặc đứng ở sheet danh mục chính rồi bấm Tăng / Giảm dòng, không cần sửa gì.

<a id="loi"></a>
## Lỗi thường gặp

### Thông báo "Chua du dieu kien" khi bấm Tăng / Giảm dòng

Dòng cuối của thông báo cho biết **sheet nào** thiếu dòng `Select` và tên sheet đó **ghi ở ô nào**, ví dụ:

> Sheet "TCVN" (ten ghi o o AK1) khong co dong co ma Select o cot TenSheet-TieuDe-KyHieu.

- Sheet đó **là** danh mục của bạn: làm lại [bước 2.2 và 2.3](#danh-muc).
- Sheet đó **không phải** danh mục chính: xem [Biên bản lấy dữ liệu từ 2 danh mục](#hai-danh-muc).
- Thông báo không có phần "ten ghi o o …": bạn đang đứng ở chính sheet thiếu mã.

### Lỗi khác

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| "Ten sheet: … khong ton tai" | Dòng 1 của cột `Select` ghi sai tên, hoặc sheet đã đổi tên | Sửa dòng 1 cho khớp tên sheet, rồi Update sheet |
| Ô biên bản ra `0`, cột `Select` trống | Chữ ở cột `MaCot` không khớp tên cột ở dòng 2 của danh mục | Gán lại bằng **Gán mã**, rồi Update sheet |
| Cả biên bản ra `0`, ngày ra `00/01/1900` | Đã bấm **Chọn dòng** ở dòng không có mã | Chọn lại một dòng có mã `M…` ở cột A |
| Ngày ra số như `46455` | Ô chưa định dạng ngày | **Home → Number Format → Short Date** |
| Tăng dòng bỏ qua một số dòng | Cột `LocIn` của dòng đó trống hoặc bằng `0` | Ghi `1` vào cột `LocIn` |
| Không tới được dòng mới thêm | Dòng nằm dưới `End`, hoặc chưa có mã ở cột A | Đưa dòng lên trên `End`, chép mã `="M"&ROW()` |

[↑ Về Mục lục](#mục-lục)

</div>
