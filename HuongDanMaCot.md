<div lang="vi">

# Hướng dẫn mã cột

> **Chữ trên trang bị đổi lạ** (vd "bản in" thành "bản trong")? Trình duyệt đang **tự dịch** trang: bấm biểu tượng dịch ở thanh địa chỉ → **Hiện bản gốc**, chọn **Không bao giờ dịch trang web này**, rồi tải lại trang (`Ctrl + F5`).

> Mở trang này từ Excel: tab **CBT.QCQS → nhóm Sheet → Công cụ Sheet → Hướng dẫn mã cột**, hoặc nút **? Hướng dẫn mã** trên form **Gán mã** (mở thẳng mục của mã đang chọn).
> Nên làm trước: [Cấu trúc sheet và Update sheet](HuongDanCauTrucSheet.md) · [Form Gán mã](HuongDanGanMa.md). Các hướng dẫn khác: [Mục lục hướng dẫn](MucLucHuongDan.md).

**Mã cột** là chữ ghi ở **dòng 3** của mỗi cột (`MaDong`, `LocIn`, `PhanCap`, `CaoDong`…), cho add-in biết cột đó dùng làm gì.

- **Đã biết mã cần tìm:** xem ngay [Danh sách mã](#danh-sách-mã).
- **Mới dùng lần đầu:** làm ví dụ dưới đây. Đây là việc hay gặp nhất: **lấy đơn giá từ bảng giá sang bảng dự trù**, đổi giá một chỗ thì mọi nơi đổi theo.

![Đơn giá và thành tiền lấy từ bảng giá](HinhMaCot/35_DuaVaoBang.png)

## Mục lục

**Làm theo thứ tự:**

- [Chuẩn bị](#chuan-bi)
- [Bước 1. Đặt mã cho từng dòng của bảng giá](#buoc-1)
- [Bước 2. Khai báo 2 cột lấy dữ liệu](#buoc-2)
- [Bước 3. Chọn vật tư cho từng dòng](#buoc-3)
- [Bước 4. Update sheet và đưa vào bảng](#buoc-4)
- [Bước 5. Đổi giá và xem kết quả](#buoc-5)

**Tra cứu:**

- [Danh sách mã](#danh-sách-mã)
- [1. Lấy dữ liệu từ sheet khác: MaDong, MaCot, Select, Link, TenSheet](#1-lấy-dữ-liệu-từ-sheet-khác-madong-macot-select-link-tensheet)
- [2. Phân cấp và lọc in: PhanCap, LocIn](#2-phân-cấp-và-lọc-in-phancap-locin)
- [3. Lấy dữ liệu theo cấp: MaCap, DLCap](#3-lấy-dữ-liệu-theo-cấp-macap-dlcap)
- [4. Cao dòng: CaoDong](#4-cao-dòng-caodong)
- [5. Định dạng, hình, ngắt trang, số trang: Format, AddPic, Break, Page, Pages](#5-định-dạng-hình-ngắt-trang-số-trang-format-addpic-break-page-pages)
- [6. Diễn giải khối lượng: DuToanX](#6-diễn-giải-khối-lượng-dutoanx)
- [7. Mã cho nút Bóc K.Lượng 2 và Cắt thép](#7-mã-cho-nút-bóc-klượng-2-và-cắt-thép)
- [8. Nhật ký tổng: NhatKys, NhatKyMayThietBi](#8-nhật-ký-tổng-nhatkys-nhatkymaythietbi)
- [9. Lỗi thường gặp](#9-lỗi-thường-gặp)

<a id="chuan-bi"></a>
## Chuẩn bị

Trong một file mới, tạo 2 sheet tên `BangGia` và `DuTru`, gõ như hình, đúng vị trí ô (dòng 1 để trống). Cột Thành tiền của `DuTru`: gõ `=C6*D6` vào `E6` rồi chép xuống `E9`.

![Hai bảng ban đầu: bảng giá và bảng dự trù](HinhMaCot/31_HaiBang.png)

Ở **mỗi sheet**, bấm **Update sheet** → **Yes**, xóa chữ `End`, `EndPrint` add-in ghi ở cuối cột A (`A21`, `A22`), rồi gõ lại mốc cho đúng chỗ:

| Ô | Sheet `BangGia` | Sheet `DuTru` |
|---|---|---|
| `A7` / `A8` | `Title` / `Filter` | `Title` / `Filter` |
| Ngay dưới dòng dữ liệu cuối | `A12` = `End`, `A13` = `EndPrint` | `A13` = `End`, `A14` = `EndPrint` |
| `B3` | `Start` | `Start` |

Chưa rõ các mốc này thì làm trước trang [Cấu trúc sheet](HuongDanCauTrucSheet.md#buoc-1).

Trong hình, **khung đỏ** là ô bạn gõ hoặc nút bạn bấm, **khung xanh** là chỗ add-in tự ghi.

<a id="buoc-1"></a>
## Bước 1. Đặt mã cho từng dòng của bảng giá

**Làm gì:** ở sheet `BangGia`, gõ:

| Ô | Gõ | Để làm gì |
|---|---|---|
| `A9`, `A10`, `A11` | `xm`, `cat`, `thep` | **Mã dòng**: tên gọi ngắn của từng vật tư, không trùng nhau |
| `C3`, `D3`, `E3` | `TenCV`, `DonVi`, `DonGia` | **Mã cột** |
| `C2`, `E2` | `Tên vật tư`, `Đơn giá` | Tên cột để bạn đọc |

Bấm **Update sheet**.

![Bảng giá đã có mã dòng và mã cột](HinhMaCot/32_BangGia.png)

**Phải thấy:** nút lọc nằm ở dòng 8.

<a id="buoc-2"></a>
## Bước 2. Khai báo 2 cột lấy dữ liệu

**Làm gì:** ở sheet `DuTru`, gõ 4 ô vào cột `H` và `I`, bên phải cột `EndPrint` (phần không in):

| | Cột H | Cột I |
|---|---|---|
| Dòng 1 | `BangGia` | `BangGia` |
| Dòng 3 | `MaDong` | `DonGia` |

- Dòng 1 là **tên sheet nguồn**, gõ đúng tên sheet.
- Cột `MaDong`: bạn ghi **cần lấy dòng nào** của bảng giá.
- Cột `DonGia`: add-in trả về **đơn giá** của dòng đó. Chữ này phải giống mã ở dòng 3 của bảng giá.

<a id="buoc-3"></a>
## Bước 3. Chọn vật tư cho từng dòng

**Làm gì:** bấm vào ô `H9`, bấm **Gán mã**. Form hiện các mã của bảng giá kèm tên vật tư; kích đúp `thep`.

![Chọn ô H9, kích đúp mã thep](HinhMaCot/33_GanMaDong.png)

Làm tiếp: `H10` = `xm`, `H11` = `cat`, `H12` = `xm`.

**Nếu form trống:** ô `H1` gõ sai tên sheet.

<a id="buoc-4"></a>
## Bước 4. Update sheet và đưa vào bảng

**Làm gì:** bấm **Update sheet**.

**Phải thấy:** cột `I` có đơn giá của từng vật tư.

![Cột I có đơn giá lấy từ bảng giá](HinhMaCot/34_SauUpdate.png)

**Làm gì:** gõ `=I9` vào ô `E9`, chép xuống `E12`.

**Phải thấy:** cột Thành tiền có số, dòng đầu là `40.425.000` (hình đầu trang).

**Nếu cột I trống:** mã ở cột `H` không có trong cột A của bảng giá, hoặc chữ `DonGia` ở `I3` khác chữ ở `E3` của bảng giá.

<a id="buoc-5"></a>
## Bước 5. Đổi giá và xem kết quả

**Làm gì:** sang `BangGia`, đổi giá xi măng ở `E9` từ `1800` thành `1950`. Quay lại `DuTru`.

**Phải thấy:** cả hai dòng xi măng đổi theo: `17.550.000` và `2.925.000`. Không cần Update lại, vì cột `I` là công thức.

**Vậy là xong.** Mọi kiểu lấy dữ liệu khác đều theo cách này: dòng 1 ghi **lấy từ sheet nào**, dòng 3 ghi **lấy cột nào**, cột `MaDong` ghi **lấy dòng nào**. Biên bản lấy dòng đang chọn của danh mục thì xem [Liên kết Danh mục với Biên bản](HuongDanLienKetDanhMuc.md).

---

# Tra cứu

> Sheet trong hình dưới đây là sheet mẫu của file `AddinQSQCCBTKemTheo.xls` (tab **CBT.QCQS → Phần mềm và hỗ trợ → Hỗ trợ → Tải QC/QS Form**). Tên sheet chỉ là ví dụ, bạn đặt tên tùy ý (xem [Cấu trúc sheet mục 1](HuongDanCauTrucSheet.md#ten-sheet)).

## Danh sách mã

| Mã dòng 3 | Dùng để | Xem |
|---|---|---|
| `MaDong` | Cột ghi mã dòng của sheet nguồn; các cột bên phải lấy dữ liệu của dòng có mã đó | [1.2](#madong) |
| `MaCot` | Cột ghi tên cột của sheet nguồn; lấy ô giao giữa cột đó và dòng `Select` (biên bản lấy dòng đang chọn của danh mục) | [1.3](#macot) |
| `Select` | Mốc dòng đang chọn của sheet danh mục; cột lấy dữ liệu kiểu `MaCot` | [1.3](#select), [qua lại danh mục ↔ biên bản](#vedanhmuc) |
| `Link` | Ô bấm để nhảy tới dòng cùng mã ở sheet nguồn | [1.4](#link) |
| `TenSheet` | Mỗi dòng lấy dữ liệu từ một sheet khác nhau | [1.5](#tensheet) |
| `PhanCap` | Số cấp của dòng tổng (1, 2, 3…) | [2.1](#phancap) |
| `LocIn` | Đánh dấu dòng cần in (`1`) | [2.2](#locin) |
| `MaCap` | Mã tự sinh cho các dòng cùng cấp, để đối chiếu giữa hai bảng | [3.1](#macap) |
| `DLCap` | Lấy dữ liệu theo `MaCap` từ sheet (hoặc file) khác | [3.2](#dlcap) |
| `CaoDong` | Cách tính chiều cao từng dòng khi bấm Cao dòng | [4](#caodong) |
| `Format` | Đậm / nghiêng / gạch chân / thụt lề chữ theo từng dòng | [5.1](#format) |
| `AddPic` | Chèn hình theo đường dẫn ghi trong ô | [5.2](#addpic) |
| `Break` | Dòng bắt đầu trang in mới | [5.3](#break) |
| `Page`, `Pages` | Số trang của từng dòng; nối số trang lấy từ các sheet khác | [5.4](#page) |
| `DuToanD: F*G…` | Ghi chuỗi diễn giải khối lượng để chép sang phần mềm dự toán | [6](#dutoan) |
| `STT`, `TenCV`, `DonVi`, `SLCK`, `SL1CK`, `Dai`, `Rong`, `Cao`, `DienTich`, `KLR`, `HeSo`, `KhoiLuong`, `Handle` | Cột của nút **Bóc K.Lượng 2** (AutoCAD) | [7](#cad) |
| `SoHieu`, `DuongKinh`, `ChieuDai`, `SoLuong`, `ToHopCat` | Cột của nút **Cắt thép** | [7](#cad) |
| `KLHD`, `GTHD`, `GTPS`, `GiaTri` | Nhãn cột khối lượng / giá trị hợp đồng, phát sinh — add-in không xử lý riêng; dùng để cột khác lấy dữ liệu theo tên cột (dòng 1 = tên sheet) | [1.1](#11-nguyên-tắc-chung) |
| `Start`, `EndPrint` ghi ở **dòng 3** (mốc cột) | `Start` = cột **đầu tiên** của vùng in; `EndPrint` = cột **ngay sau** cột in cuối. Các cột bên phải `EndPrint` là cột phụ, không in ra | [Cấu trúc sheet mục 5](HuongDanCauTrucSheet.md#5-cột-start-cột-endprint-và-cột-phụ) |
| `Start`, `Title`, `Filter`, `End`, `EndPrint` ghi ở **cột đầu mục** (mốc dòng) | Đánh dấu dòng: `Start` = dòng mở đầu thân sheet; `Title` = dòng đầu tiêu đề bảng; `Filter` = dòng cuối tiêu đề (đặt nút lọc, dữ liệu bắt đầu ngay dòng sau); `End` = ngay dưới dòng dữ liệu cuối; `EndPrint` = ngay dưới dòng in cuối | [Cấu trúc sheet mục 4](HuongDanCauTrucSheet.md#cac-moc) |
| `NhatKys`, `NhatKyMayThietBi`, `NhanLucs`, `TenCVNKs`, `ViTriNKs` | Cột tổng hợp nhật ký / máy / nhân lực / tên việc / vị trí theo ngày, lọc theo phân loại | [8](#nhatkys) |
| `NhatKy`, `PhanLoai1`, `PhanLoai2`, `NgayNK`, `BoNhatKy`, `ViTri`, `NghiLam`, `LoaiNghi`, `CanhBaoNghi`… | Nhật ký thi công, ngày nghỉ | [Tạo nhật ký](HuongDanNhatKy.md) |
| `NhapMayThietBi` | Máy, thiết bị trong nhật ký | [Nhập máy, thiết bị](HuongDanNhapMay.md) |
| `TenCV`, `BatDau`, `KetThuc`, `NhanCong`, `CaMay`, `NguonVon`, `SanLuong`, `GiaiNgan`… | Bảng tiến độ | [Tiến độ](HuongDanTienDo.md) |

Bấm tên mục ở cột **Xem** để tới hướng dẫn của mã đó. Đọc xong bấm **↑ Về Danh sách mã** ở cuối mỗi mục, hoặc nút Back của trình duyệt (`Alt + ←`), để quay lại đây.

Danh sách đầy đủ: chọn ô **dòng 3** của một cột trống → **Gán mã**.

Các cột mã trong trang này thường đặt **ngoài vùng in**. **Ngoài vùng in** = cột không in ra giấy: nằm **bên trái cột `Start`** (như cột A, B) hoặc **bên phải cột `EndPrint`** (cột phụ) — xem [Cấu trúc sheet mục 5](HuongDanCauTrucSheet.md#5-cột-start-cột-endprint-và-cột-phụ).

---

## 1. Lấy dữ liệu từ sheet khác: MaDong, MaCot, Select, Link, TenSheet

### 1.1. Nguyên tắc chung

Một cột muốn lấy dữ liệu từ sheet khác thì ghi:

- **Dòng 1** = tên **sheet nguồn** (gõ đúng từng chữ). Sheet ở file khác: xem [1.7](#filekhac). Tên sheet đặt tùy ý; đổi tên sheet nguồn thì sửa chữ ở dòng 1 cho khớp rồi Update sheet ([Cấu trúc sheet](HuongDanCauTrucSheet.md#ten-sheet)).
- **Dòng 3** = **mã cột của sheet nguồn** cần lấy (mã dòng 3 bên sheet nguồn), vd `KLHD`, `ThongTin1`, `KLDG.Tong`.

Bấm **Update sheet** (hoặc chọn các cột rồi bấm **Update cột chọn**, nhóm Hồ sơ khối lượng): add-in ghi **công thức** vào cột đó, từ dòng `Start` tới dòng trước `End`. Dòng nào lấy dòng nào của sheet nguồn thì đối chiếu theo **mã dòng**:

- Mặc định: mã ở **cột đầu mục** (cột A) của sheet này ↔ mã ở cột đầu mục của sheet nguồn.
- Có cột `MaDong` thì đối chiếu theo cột đó ([1.2](#madong)).

![Lấy dữ liệu theo mã dòng: sheet KL.TongHop](HinhMaCot/01_KLTongHop_LayDuLieu.png)

| Số | Vùng | Ý nghĩa |
|---|---|---|
| ① | 3 dòng đầu các cột L, M, N | Cột L: dòng 1 `HopDong`, dòng 3 `KLHD` → lấy cột khối lượng hợp đồng của sheet `HopDong`. Cột N: dòng 1 `ThongTin`, dòng 3 `ThongTin1` → lấy thông tin dự án |
| ② | Cột đầu mục | Mã dòng `M0`, `M1`, `M2`… Sheet `HopDong` có cùng mã ở cột đầu mục |
| ③ | Cột L sau Update sheet | `=IFERROR(INDEX(HopDong!$A$1:$F$296;MATCH($A15;HopDong!$A$1:$A$296;0);COLUMN(HopDong!$F$1));0)`: tìm dòng có mã `M1` ở `HopDong`, lấy ô cột KLHD |
| ④ | Cột M (`Link`) | Ô bấm nhảy tới dòng cùng mã ở `HopDong` ([1.4](#link)) |

**Ô dòng 2** của cột lấy dữ liệu là tên cột hiển thị, gõ tùy ý (trừ cột `Link` và cột `MaDong`, xem dưới).

**Dải Title → Filter** (tiêu đề bảng) cũng được lấy: ô có mã thì có công thức, kết quả rỗng thì giữ chữ cũ của ô.

[↑ Về Danh sách mã](#danh-sách-mã)

<a id="madong"></a>
### 1.2. MaDong — đối chiếu theo mã dòng của sheet nguồn

Dùng khi mã để tìm **không nằm ở cột đầu mục** của sheet này, ví dụ biên bản cần lấy "Tên dự án", "Tên gói thầu"… từ sheet `ThongTin` ở các dòng bất kỳ.

1. Thêm 1 cột (ngoài vùng in), **dòng 1** = sheet nguồn (vd `ThongTin`), **dòng 3** = `MaDong`.
2. Ở mỗi dòng cần lấy: chọn ô cột `MaDong` → **Gán mã** → form liệt kê **mã dòng** của sheet nguồn kèm diễn giải → kích đúp (vd `da` = dự án, `gt` = gói thầu). Gõ chữ vào ô **And:** để tìm nhanh.
3. Các cột **bên phải** có dòng 1 = cùng sheet nguồn, dòng 3 = mã cột cần lấy → Update sheet ghi công thức lấy dữ liệu của dòng có mã đó.
4. Trong vùng in, ô biên bản tham chiếu tới ô kết quả.

![Gán mã dòng ở cột MaDong (sheet DV.LMTN)](HinhGanMa/17_GanMa_MaDong.png)

- Nhiều cột `MaDong` cùng một sheet nguồn: cột lấy dữ liệu dùng cột `MaDong` **gần nhất bên trái** nó.
- Ô `MaDong` trống → ô lấy dữ liệu cùng dòng để trống.
- Bên sheet nguồn, mã được tìm ở cột đầu mục. Sheet nguồn có cột `MaDong` mà **dòng 1 trống** thì cột đó làm cột mã thay cột đầu mục.
- Muốn đối chiếu với **cột khác** của sheet nguồn (vd cột "Mã hiệu"): ghi ở **dòng 2** của cột `MaDong` đúng tên cột đó (tên dòng 2 bên sheet nguồn).

[↑ Về Danh sách mã](#danh-sách-mã)

<a id="macot"></a>
<a id="select"></a>
### 1.3. MaCot và Select — biên bản lấy dòng đang chọn của danh mục

Kiểu "bảng hai chiều": **dòng** cố định là dòng `Select` (dòng đang chọn) của sheet danh mục, **cột** thay đổi theo từng dòng của biên bản.

- Sheet danh mục (vd `XD.List`) có mốc **`Select`** ở cột đầu mục (dòng 4). **Chọn dòng / Tăng dòng / Giảm dòng** ghi mã của dòng đang chọn vào đó; Update sheet đặt công thức ở dòng `Select` lấy dữ liệu của dòng có mã đó.
- Sheet biên bản (vd `XD.NTAB`) có 2 cột ngoài vùng in, cùng **dòng 1** = `XD.List`:
  - Cột **`MaCot`**: ở mỗi dòng ghi **tên cột (dòng 2)** của danh mục cần lấy, vd `Số biên bản`, `Tên công việc`.
  - Cột **`Select`** (dòng 3 = `Select`): Update sheet ghi công thức lấy ô giao giữa **dòng Select** và **cột có tên đó** của danh mục, vd `=XD.List!$D4`.
- Trong vùng in, ô biên bản tham chiếu tới ô cột `Select` cùng dòng. Đổi dòng ở danh mục → biên bản đổi theo.

![Gán tên cột ở cột MaCot (sheet XD.NTAB)](HinhGanMa/16_GanMa_MaCot.png)

Các bước gán: chọn ô cột `MaCot` → **Gán mã** → form liệt kê tên các cột của danh mục → kích đúp → **Update sheet**. Xem thêm [Gán mã 5.1](HuongDanGanMa.md#51-biên-bản-lấy-dữ-liệu-từ-dòng-đang-chọn-của-danh-mục-macot).

- Cột dữ liệu ghi mã dòng 3 khác `Select` (một mốc / mã dòng khác của danh mục) thì lấy theo dòng có mã đó.
- Ô `MaCot` trống → ô lấy dữ liệu cùng dòng để trống. Tên cột ghi sai → kiểu `LINK =` ra ô trống, các kiểu khác ra `#N/A` (hoặc `0` khi có IFERROR).
- Dòng `Select`, `Chọn dòng`, `Tăng / Giảm dòng`, `In nhiều sheet` đều đọc mốc này: xem [Cấu trúc sheet](HuongDanCauTrucSheet.md#cac-moc).

<a id="vedanhmuc"></a>
#### Đi lại giữa danh mục và biên bản: Go to sheet, Về danh mục

> Có từ bản `v2026121304`. Bản cũ hơn: tab **CBT.QCQS → Phần mềm và hỗ trợ → Hỗ trợ → Kiểm tra cập nhật**.

**Từ danh mục sang biên bản.** Ở sheet danh mục (vd `XD.List`), chọn ô ở cột có **dòng 3 = `TenSheet`** (ô ghi tên biên bản, vd `XD.NTAB`) → bấm **Go to sheet**. Add-in **chọn luôn dòng đó** như nút **Chọn dòng**, rồi mở biên bản đúng dòng vừa chọn.

- Chỉ chọn dòng khi ô nằm trong vùng dữ liệu, dòng có mã ở cột đầu mục và danh mục có mốc `Select`. Thiếu một điều kiện thì chỉ nhảy sheet, không đổi dòng đang chọn.
- Cao dòng của biên bản không tự tính lại (giống nút **Chọn dòng**). Nội dung dòng mới dài hơn thì bấm **Cao dòng**.

**Từ biên bản về danh mục.** **Update sheet** tự ghi link **Về danh mục** vào **ô dòng 2 của cột `Select`**. Kích vào link là về đúng dòng đang chọn của danh mục, vùng in của dòng đó được tô chọn. Nếu dòng có ghi tên biên bản ở cột `TenSheet` thì ô đang đứng nằm ngay ở cột đó: bấm **Go to sheet** là quay lại biên bản.

- Biên bản chưa có link: bấm **Update sheet** một lần.
- Ô dòng 2 đã có chữ bạn tự gõ thì add-in giữ nguyên, không ghi link. Muốn có link thì xóa chữ rồi Update lại.
- Không tạo link khi danh mục nằm ở file khác, không có mốc `Select`, hoặc biên bản đang khóa (Protect).

**Update sheet** còn làm thêm trên biên bản:

- Ghi **ghi chú hướng dẫn** ở ô dòng 2 cột `MaDong` / `MaCot` (cách dùng nút Gán mã). Ghi chú bạn tự viết được giữ nguyên.
- **Cố định 3 hàng đầu** (Freeze) khi sheet có cột `Select`, dòng 1 của cột đó có tên sheet, và sheet chưa cố định khung. Đã cố định kiểu khác hoặc đang chia đôi cửa sổ (Split) thì giữ nguyên.

[↑ Về Danh sách mã](#danh-sách-mã)

<a id="link"></a>
### 1.4. Link — ô bấm nhảy tới dòng cùng mã ở sheet nguồn

Cột **dòng 1** = sheet nguồn, **dòng 3** = `Link`. Update sheet ghi vào mỗi dòng có mã một công thức `HYPERLINK`; bấm vào ô là nhảy tới dòng cùng mã ở sheet nguồn (ô cột A của dòng đó). Hay dùng ở bảng tổng hợp để mở nhanh bảng diễn giải (vd `KL.TongHop` → `HopDong`, `KhoiA` → `KL.TongHop`).

- Chữ hiện trong ô = tên sheet nguồn. Muốn chữ khác (vd "Xem", "→ Diễn giải"): gõ chữ đó vào **dòng 2** của cột `Link`.
- Mã dòng đối chiếu như [1.1](#11-nguyên-tắc-chung) (cột đầu mục, hoặc cột `MaDong` gần nhất bên trái).
- Mã không có ở sheet nguồn → ô trống.

[↑ Về Danh sách mã](#danh-sách-mã)

<a id="tensheet"></a>
### 1.5. TenSheet — mỗi dòng lấy từ một sheet khác nhau

Dùng cho bảng tổng hợp nhiều sheet giống cấu trúc (mỗi dòng = một biên bản, một hạng mục…):

1. Cột **neo**: dòng 3 = `TenSheet`. Mỗi ô ghi **tên sheet nguồn của dòng đó** (Gán mã liệt kê tên các sheet). Sheet ở file khác: ghi đường dẫn file vào **ghi chú (note)** của chính ô đó.
2. Các cột **bên phải** cột neo (tới cột `TenSheet` kế tiếp): **dòng 1 = chữ `TenSheet`**, dòng 3 = mã cột cần lấy của sheet nguồn.
3. Update sheet: mỗi dòng lấy dữ liệu từ sheet ghi ở cột neo cùng dòng.

Đối chiếu dòng bên sheet nguồn vẫn theo mã dòng: cột `MaDong` có **dòng 1 = tên sheet thật** (sheet ghi ở cột neo) gần nhất bên trái; không có thì theo cột đầu mục. Chọn ô dưới dòng 3 của cột có dòng 1 = `TenSheet` rồi bấm Gán mã → form liệt kê mã cột của sheet ghi ở cột neo cùng dòng.

[↑ Về Danh sách mã](#danh-sách-mã)

<a id="kieuham"></a>
### 1.6. Kiểu công thức: ô "Hàm:" trên Ribbon

Ô **Hàm:** (nhóm **Sheet**, cạnh nút Format vùng chọn) chọn kiểu công thức add-in ghi vào cột lấy dữ liệu (áp cho mọi mã ở mục 1 và mục 3):

| Kiểu | Công thức | Khi nào dùng |
|---|---|---|
| `LINK =` | `='HopDong'!$F25` (trỏ thẳng ô đã tìm thấy lúc Update) | Nhẹ nhất. Sheet nguồn **chèn / xóa / sắp xếp dòng** thì phải Update lại. Mã không tìm thấy → ô trống |
| `INDEX(MATCH)` | Tìm theo mã mỗi lần Excel tính | Sheet nguồn hay thay đổi thứ tự dòng. Không tìm thấy → `#N/A` |
| `V/HLOOKUP` | `VLOOKUP` (theo mã dòng) / `HLOOKUP` (theo mã cột) | Quen dùng VLOOKUP. Không tìm thấy → `#N/A` |
| `IFERROR(INDEX(MATCH))`, `IFERROR(V/HLOOKUP)` | Như trên, bọc `IFERROR(...;0)` | Bảng có dòng không có ở sheet nguồn: ra `0` thay vì `#N/A` |

Đổi kiểu xong phải bấm **Update sheet** (hoặc **Update cột chọn**) để ghi lại công thức.

[↑ Về Danh sách mã](#danh-sách-mã)

<a id="filekhac"></a>
### 1.7. Sheet nguồn ở file khác

1. Ghi tên sheet nguồn vào dòng 1 (hoặc ô cột `TenSheet`).
2. Chọn ô đó → **Gán mã** → **Chọn file**: đường dẫn file được ghi vào **ghi chú (note)** của ô. Các danh sách mã của form lấy từ file đó.
3. **Update sheet** chỉ lấy được khi **file nguồn đang mở**. Muốn add-in tự mở file (chỉ đọc) rồi đóng: chọn các cột cần lấy → **Update cột chọn** (nhóm Hồ sơ khối lượng).

Công thức tới file khác có dạng `'[Tên file.xlsx]Sheet'!…` khi file đang mở và `'D:\Thư mục\[Tên file.xlsx]Sheet'!…` khi file đóng. Đổi chỗ file nguồn → bấm **Chọn file** chọn lại, Update lại.

[↑ Về Danh sách mã](#danh-sách-mã)

---

## 2. Phân cấp và lọc in: PhanCap, LocIn

<a id="phancap"></a>
### 2.1. PhanCap — cấp của dòng tổng

Cột **dòng 3 = `PhanCap`** (tiêu đề thường là "Cấp", ngoài vùng in):

| Dòng | Ghi |
|---|---|
| Dòng tổng (phần, hạng mục, nhóm công việc) | Số `1`, `2`, `3`… Cấp càng lớn càng chi tiết |
| Dòng chi tiết | Để trống (hoặc `0`) |

Dòng tổng cấp *k* bao **mọi dòng bên dưới, tới dòng kế tiếp có cấp ≤ k**. Cột này được dùng ở:

| Chức năng | Dùng cột PhanCap thế nào |
|---|---|
| **Tạo hàm, Tạo nhóm** (Hồ sơ khối lượng) | Ghi hàm tổng cho dòng tổng, nhóm (Group) dòng, Tạo lọc in — [Hướng dẫn Tạo hàm](HuongDanTaoHam.md#2-chuẩn-bị-cột-cấp) |
| **Lọc cấp 0** (nhóm Điều hướng & lọc) | Lọc chỉ còn các dòng có cấp `0` hoặc trống (dòng chi tiết), ẩn dòng tổng. Bấm lại để bỏ lọc cột này (giữ lọc cột khác) |
| **Format vùng chọn** (nhóm Sheet) | Tô màu chữ, nền, viền theo số cấp |
| **Tiến độ** | Tạo MIN / MAX ngày, tô màu theo cấp — [Hướng dẫn tiến độ](HuongDanTienDo.md) |
| **MaCap** | Sinh mã cho các dòng có cấp bằng số ghi ở cột MaCap — [mục 3](#macap) |

- Ô cấp là chữ (vd `A`, `x`) hoặc lỗi thì Tạo hàm coi là dòng chi tiết.
- Sheet chỉ nên có **1 cột** `PhanCap`.

[↑ Về Danh sách mã](#danh-sách-mã)

<a id="locin"></a>
### 2.2. LocIn — đánh dấu dòng cần in

Cột **dòng 3 = `LocIn`** (tiêu đề thường là "In", ngoài vùng in): gõ `1` ở dòng cần in, dòng không in **để trống** (không bắt buộc gõ `0`). Ô có thể là công thức.

| Chức năng | Dùng cột LocIn thế nào |
|---|---|
| **Lọc in 1** (nhóm Điều hướng & lọc) | Lọc chỉ còn dòng có `1`. Bấm lại để bỏ lọc cột này (giữ lọc cột khác) |
| **Tạo lọc in** (form Tạo hàm, Tạo nhóm) | Ghi công thức cho dòng tổng: dòng tổng tự thành `1` khi có dòng con được in — [Tạo hàm mục 8](HuongDanTaoHam.md#8-tạo-lọc-in-theo-cấp) |
| **Tăng dòng / Giảm dòng** (sheet danh mục) | Chỉ nhảy tới dòng có mã và ô LocIn **khác trống, khác 0** — bỏ qua dòng không in |
| **In nhiều sheet** (form In, từ sheet danh mục) | Ô **Cột LocIn** tự điền; danh sách bên dưới liệt kê **các giá trị** đang có trong cột (`1`, `2`, `A`…). Chỉ in các dòng có giá trị được chọn → dùng `1` / `2` / `A`… để chia đợt in |

- Mã `Filter` ở dòng 3 cũng được Lọc in 1 nhận như cột LocIn.
- Có **nhiều cột** LocIn: Lọc in 1 và form In dùng cột LocIn **cuối cùng** (bên phải nhất); Tạo lọc in dùng cột của ô đang chọn nếu ô đó thuộc cột LocIn, không thì cột LocIn **đầu tiên**. Nên chỉ để 1 cột.
- Không có cột LocIn → Lọc in 1 báo "Không tìm thấy ký hiệu LocIn tại dòng 3": chọn ô dòng 3 của 1 cột trống → Gán mã → `LocIn`.

[↑ Về Danh sách mã](#danh-sách-mã)

---

## 3. Lấy dữ liệu theo cấp: MaCap, DLCap

Dùng khi hai bảng có **cùng danh mục công việc** (cùng mã dòng `M1`, `M2`… ở cột đầu mục) nhưng bảng nguồn có thêm các **dòng con** không có mã (từng tầng, từng đợt nghiệm thu…), và bảng đích cần lấy số liệu **từng dòng con** đó. Ví dụ trong file mẫu:

- Sheet nguồn `KhoiA` (bảng diễn giải khối lượng): dưới công việc `M13` có dòng con cấp 4 "CÁC THÔNG SỐ BAN ĐẦU" với khối lượng tổng nhóm.
- Sheet đích `TachVAT.HD` (tách khối lượng theo mức thuế VAT): dưới mỗi công việc có các dòng con cấp 4 (Tầng 1, Tầng 2…), lấy khối lượng, ngày nghiệm thu, số biên bản của **đúng dòng con tương ứng** ở các file khối lượng (Kết cấu, Kiến trúc, MEP…).

Cột đầu mục của dòng con để trống nên không dùng `MaDong` được; `MaCap` sinh mã riêng cho các dòng con đó.

<a id="macap"></a>
### 3.1. MaCap — mã tự sinh cho các dòng cùng cấp

Cột **dòng 1 trống**, **dòng 2 = số cấp** *N* (vd `4`), **dòng 3 = `MaCap`**. Sheet phải có cột `PhanCap`.

**Update sheet** tự ghi mã vào cột này (không gõ tay):

- Dòng có cấp = *N* → `<mã đầu mục gần nhất phía trên>.C<N>.<thứ tự>`, vd `M42.C4.1`, `M42.C4.2`… Thứ tự đếm lại từ 1 sau mỗi dòng có mã ở cột đầu mục.
- Dòng khác → trống.

![Sheet nguồn KhoiA: cột PhanCap, MaCap, DLCap](HinhMaCot/03_KhoiA_Nguon.png)

| Số | Vùng | Ý nghĩa |
|---|---|---|
| ① | Cột S, T dòng 1–3 | S: dòng 2 = `4`, dòng 3 = `MaCap` (mã cho dòng cấp 4). T: dòng 1 trống, dòng 2 = `4.1`, dòng 3 = `DLCap` → cột dữ liệu "4.1" để sheet khác lấy |
| ② | Cột `PhanCap` (Cấp) | Dòng 17 "CÁC THÔNG SỐ BAN ĐẦU" cấp 4 |
| ③ | Cột MaCap sau Update sheet | `M13.C4.1` = dòng cấp 4 thứ nhất dưới công việc `M13` |
| ④ | Cột DLCap của sheet nguồn | Bạn tự ghi số liệu / công thức, vd `=O17` (khối lượng tổng nhóm) |

Mã chỉ khớp giữa hai sheet khi **cả hai có cùng mã đầu mục** (`M13`) và **cùng thứ tự các dòng cấp *N*** dưới mã đó. Thêm / bớt dòng con ở một bên thì sửa bên kia cho giống rồi Update lại.

[↑ Về Danh sách mã](#danh-sách-mã)

<a id="dlcap"></a>
### 3.2. DLCap — lấy dữ liệu theo MaCap

Ở **sheet đích**, mỗi cột lấy dữ liệu ghi:

- **Dòng 1** = tên sheet nguồn. Sheet ở file khác: ghi đường dẫn file vào **ghi chú (note)** của ô dòng 1 (Gán mã → Chọn file).
- **Dòng 2** = `N.x`: chữ số đầu *N* là **cấp** (add-in dùng cột `MaCap` có dòng 2 = *N* ở cả hai sheet); cả chuỗi `N.x` là **tên cột dữ liệu** bên sheet nguồn — cột có dòng 3 = `DLCap` và dòng 2 = `N.x`. Gõ `4,1` hay `4.1` đều được.
- **Dòng 3** = `DLCap`.

Sheet đích cũng phải có cột `MaCap` (dòng 2 = *N*) và cột `PhanCap`. Update sheet: dòng nào có mã ở cột `MaCap` → công thức lấy ô cột `N.x` của dòng cùng mã bên sheet nguồn (theo kiểu ở ô **Hàm:**, [1.6](#kieuham)).

![Sheet đích TachVAT.HD: lấy dữ liệu từ các file khối lượng](HinhMaCot/02_TachVAT_MaCap.png)

| Số | Vùng | Ý nghĩa |
|---|---|---|
| ① | Cột X | Dòng 2 = `4`, dòng 3 = `MaCap` |
| ② | Các cột DLCap | Dòng 1 = sheet `KLTH.Tach.KCA` (đường dẫn file Kết cấu ở ghi chú ô, góc đỏ). Dòng 2: `4.1` = khối lượng, `4.4` = ngày nghiệm thu, `4.3` = số biên bản — 3 cột DLCap bên sheet nguồn |
| ③ | Cột `PhanCap` | Dòng con "Khối lượng ép cọc" cấp 4 |
| ④ | Cột MaCap sau Update sheet | `M5.C4.1`, `M6.C4.1`… |
| ⑤ | Kết quả | Khối lượng, ngày, số biên bản của đúng dòng con bên file Kết cấu |

Thứ tự Update sheet: sinh `MaCap` trước rồi mới lấy `DLCap`, nên chỉ cần bấm 1 lần.

- Dòng 2 của cột DLCap trống hoặc `0` → ô dòng 2 có ghi chú "Chưa nhập số cấp…", cột không được cập nhật.
- File ở ghi chú dòng 1 không có trên máy → ghi chú "File … không tồn tại trên thiết bị này" ở ô dòng 2 (thấy ở hình: file mẫu mang đường dẫn của máy khác).
- File nguồn đang đóng: **Update sheet** ghi chú "chưa open" và không cập nhật; **Update cột chọn** tự mở file chỉ đọc rồi đóng.
- Cấp chỉ dùng 1 chữ số (1 đến 9).

[↑ Về Danh sách mã](#danh-sách-mã)

---

<a id="caodong"></a>
## 4. Cao dòng: CaoDong

Cột **dòng 3 = `CaoDong`** (thường là cột B của biên bản — cột nằm bên trái cột `Start` nên không in ra). Nút **Cao dòng** (nhóm Hồ sơ KCS) tính lại chiều cao từng dòng theo ô cột này; Tăng / Giảm dòng và In nhiều sheet cũng tự chạy Cao dòng.

| Ghi trong ô | Ý nghĩa |
|---|---|
| `E` | Đo ô gộp / Center Across bắt đầu ở cột E, giãn dòng vừa chữ |
| `G;H` | Đo các ô cột G và H, lấy cao nhất. Mọi ô trống → ẩn dòng |
| `Cao20` | Cao cố định 20 (`Cao16,5` được). `Cao0` = luôn ẩn |
| `Hide(C)` | Ô C trống → ẩn dòng; có nội dung → hiện dòng |
| `Hide(C);G` | Ô C trống → ẩn; có nội dung → hiện rồi đo ô cột G |
| *(trống)* | Không đổi chiều cao dòng |

Chọn ô cột CaoDong → **Gán mã**: form liệt kê các ô gộp trên dòng đó (dấu √ = đang có trong ô) và gợi ý `Hide(…)`, `Cao…` — kích đúp để ghi. Ô CaoDong có thể là công thức, vd `=IF(E20<>"";"E";"")`.

![Gán mã cột CaoDong](HinhGanMa/18_GanMa_CaoDong.png)

Chi tiết (ô **Hệ số**, giữ biên bản vừa trang bằng `S-Const` / `Hide` / `E-Const`, lỗi thường gặp): [Hướng dẫn Cao dòng và Hệ số](HuongDanCaoDong.md).

[↑ Về Danh sách mã](#danh-sách-mã)

---

<a id="trangin"></a>
## 5. Định dạng, hình, ngắt trang, số trang: Format, AddPic, Break, Page, Pages

Ba mã `Format`, `AddPic`, `Break` đều chạy tự động khi bấm **Update sheet**, **Cao dòng**, **Tăng / Giảm dòng** và lúc **In nhiều sheet** (trước khi in từng biên bản). Cột chứa mã nên đặt **ngoài vùng in** (bên phải `EndPrint`). Ô trong cột có thể là công thức: biên bản đổi theo dòng danh mục thì định dạng, hình, ngắt trang đổi theo.

<a id="format"></a>
### 5.1. Format — định dạng chữ theo dòng

Cột **dòng 3 = `Format`**. Mỗi ô ghi cách định dạng cho các ô **cùng dòng**:

```
B, C, E, G + BUI5 + 3-15
```

| Phần | Ý nghĩa |
|---|---|
| `B, C, E, G` | Các cột cần định dạng, ngăn bằng dấu phẩy |
| `BUI5` | `B` đậm, `I` nghiêng, `U` gạch chân (viết hoa / thường đều được, ghép tùy ý); 1 chữ số = mức **thụt lề** (0–9) |
| `3-15` | Không bắt buộc: chỉ định dạng ký tự thứ 3 đến 15 (`3` = từ ký tự 3 đến hết). Chỉ dùng cho ô **không có công thức** |

![Cột Format trên sheet XD.NTAB](HinhMaCot/05_Format.png)

*① Ô `AE47` ghi `E+bi` → ② chữ ở cột E dòng 47 thành đậm nghiêng.*

- Mỗi lần chạy, add-in **xóa đậm / nghiêng / gạch chân và thụt lề cũ** của các ô được nêu rồi áp lại → đổi nội dung ô Format là định dạng đổi theo. Dòng có ô Format trống thì không đụng tới.
- Ví dụ công thức (sheet `NK.in`): `=IF(AD23="PhanLoai1:";"D+bi";"")&IF(AD23="PhanLoai2:";"D+ui1";"")` — dòng nhóm 1 đậm nghiêng, dòng nhóm 2 gạch chân nghiêng thụt 1.
- Được có **nhiều cột** `Format`. Ô ra lỗi (`#NAME?`, `#VALUE!`…) thì dòng đó bị bỏ qua.

[↑ Về Danh sách mã](#danh-sách-mã)

<a id="addpic"></a>
### 5.2. AddPic — chèn hình theo đường dẫn

Cột **dòng 3 = `AddPic`**. Ô ghi cách chèn 1 hình; nhiều hình trong 1 ô thì ngăn bằng `;`:

```
C5:I23 + N8 + CC + 45
```

| Phần | Ý nghĩa |
|---|---|
| `C5:I23` | Vùng dán hình. Hình co giãn **giữ tỷ lệ** cho vừa vùng |
| `N8` | Ô chứa **đường dẫn đầy đủ** của file hình (vd `D:\Anh\MongM1.jpg`). Ô này thường là công thức lấy từ danh mục theo ô `Select` → mỗi biên bản 1 hình |
| `CC` | Vị trí trong vùng: `TL` `TC` `TR` (trên trái / giữa / phải), `CL` `CC` `CR` (giữa), `BL` `BC` `BR` (dưới). `F` = kéo **phủ kín** vùng (không giữ tỷ lệ). Bỏ trống = `TL` |
| `45` | Không bắt buộc: góc xoay (độ). Có góc xoay thì hình luôn đặt giữa vùng |

![Cột AddPic trên sheet DV.LMTN: 3 cách đặt hình](HinhMaCot/06_AddPic.png)

*Sheet `DV.LMTN`: ④ ô `AJ40` chứa đường dẫn hình (cột `Select`, lấy theo dòng danh mục). ① `E40:P48+AJ40+TR` hình góc trên phải; ② `E49:P57+AJ40+45` xoay 45°; ③ `Q40:AC57+AJ40+F` phủ kín vùng.*

- ⚠ Trước khi chèn, add-in **xóa mọi hình và shape chạm vào vùng dán** (kể cả hình bạn tự chèn tay) → không đặt hình, nút, chữ ký scan khác trong vùng này.
- File hình không có / đường dẫn sai → hình cũ trong vùng vẫn bị xóa, không có hình mới, không báo lỗi.
- Mỗi sheet chỉ dùng **1 cột** `AddPic` (cột đầu tiên). Hình chèn có thuộc tính di chuyển và co giãn theo ô, được in.

[↑ Về Danh sách mã](#danh-sách-mã)

<a id="break"></a>
### 5.3. Break — ngắt trang in

Cột **dòng 3 = `Break`**. Ghi đúng chữ `Break` (B hoa) ở dòng cần **bắt đầu trang mới**: add-in đặt ngắt trang ngay **trên** dòng đó. Ô có thể là công thức, vd `=IF(H30>2;"Break";"")`.

- ⚠ Sheet có cột `Break` thì mỗi lần chạy add-in **xóa mọi ngắt trang đặt tay** (Page Break Preview) rồi đặt lại theo cột này.
- Dòng `Break` nằm ở **trang cuối** thì không có tác dụng (Excel không cần ngắt).
- Gán nhanh: chọn ô cột Break của dòng → Gán mã → kích đúp `Break` ([Gán mã 5.5](HuongDanGanMa.md#break)).

[↑ Về Danh sách mã](#danh-sách-mã)

<a id="page"></a>
### 5.4. Page, Pages — số trang và danh mục số trang

**Cột `Page` (dòng 1 trống)** — ghi số trang của từng dòng trên chính sheet đó:

1. Chọn 1 cột ngoài vùng in: dòng 1 **để trống**, dòng 2 gõ chữ đứng trước số trang (vd `Khối A`), dòng 3 gán `Page`.
2. Đặt xong lề, khổ giấy, ngắt trang → bấm **Chỉnh trang in** (nhóm Sheet) → nút **Tạo cột số trang**.
3. Mỗi dòng có mã ở cột đầu mục được ghi `Khối A 3/10` (trang 3 trên tổng 10 trang). Ghi là **chữ cố định**: sửa sheet làm đổi trang thì bấm lại nút.

**Cột `Page` (dòng 1 = tên sheet khác)** — lấy số trang từ sheet đó theo mã dòng, khi bấm **Update sheet** (như cột lấy dữ liệu [mục 1](#1-lấy-dữ-liệu-từ-sheet-khác-madong-macot-select-link-tensheet)).

**Cột `Pages` (dòng 1 trống)** — Update sheet ghi công thức **nối** các cột `Page` lấy từ sheet khác, ngăn bằng `; `. Dùng cho bảng tổng hợp / danh mục hồ sơ: mỗi công việc ghi nằm ở trang nào của từng phụ lục.

![Cột Page trên KhoiA và cột Pages trên KL.TongHop](HinhMaCot/07_Page.png)

*① Sheet `KhoiA`: cột Page, dòng 2 = "Khối A". Sheet `KL.TongHop`: ② 3 cột Page có dòng 1 = `KhoiA`, `KhoiA.CT`, `MEP.CTN`; ③ cột Pages nối lại.*

- Sheet nguồn chỉ nên có **1** cột `Page` dòng 1 trống (nút Tạo cột số trang chỉ ghi cột đầu tiên; cột lấy về lấy cột cuối cùng).
- Chưa có cột Page → nút báo cách tạo, không làm gì.

[↑ Về Danh sách mã](#danh-sách-mã)

---

<a id="dutoan"></a>
## 6. Diễn giải khối lượng: DuToanX

Ghi **cả công thức ở ô dòng 3** của 1 cột trống (ngoài vùng in), vd:

```
DuToanD: F*G*H*I*J*K*L*M
```

- `D` (ngay sau chữ `DuToan`) = cột chữ đầu dòng (tên công việc / diễn giải).
- Sau dấu `:` là biểu thức theo **tên cột** và phép tính `+ - * / ( )`.

Khi bấm **Update sheet**, mỗi dòng dữ liệu của cột này được ghi chuỗi: `<chữ cột D>: <các số của F, G, H…>=<kết quả>`. Cột nào trống ở dòng đó thì bỏ qua. Dòng không có số nào chỉ chép chữ cột D. Chuỗi này dùng để **chép sang phần mềm dự toán** (cột diễn giải khối lượng).

![Cột DuToanD trên sheet KhoiA](HinhMaCot/08_DuToan.png)

*① Ô dòng 3 ghi `DuToanD: F*G*H*I*J*K*L*M`. ② Dòng 18: chữ cột D "Cao độ mặt đất tự nhiên trung bình" + số cột G `-2,15` → `…: -2,15=-2,15`.*

- Dùng `=` thay `:` (vd `DuToanD= F*G`) thì chữ và biểu thức ngăn bằng `=`.
- Mỗi sheet chỉ 1 cột `DuToan…`. Ô dòng 3 chỉ ghi `DuToan` (không có công thức) thì không làm gì.
- Cột được **ghi đè** mỗi lần Update — không gõ tay vào cột này.

[↑ Về Danh sách mã](#danh-sách-mã)

---

<a id="cad"></a>
## 7. Mã cho nút Bóc K.Lượng 2 và Cắt thép

Hai nút đọc / ghi Excel theo mã dòng 3, sheet thiếu mã thì không tìm được cột.

**Bóc K.Lượng 2** (tab CBT.CAD → nhóm Lấy thông tin): lấy kích thước, số lượng từ đối tượng AutoCAD ghi vào dòng Excel.

| Mã | Cột |
|---|---|
| `STT`, `TenCV`, `DonVi` | Số thứ tự, tên công việc, đơn vị |
| `SLCK`, `SL1CK` | Số cấu kiện, số lượng trên 1 cấu kiện |
| `Dai`, `Rong`, `Cao`, `DienTich` | Kích thước, diện tích đo từ bản vẽ |
| `KLR`, `HeSo` | Khối lượng riêng, hệ số |
| `KhoiLuong` | Khối lượng |
| `Handle` | Mã đối tượng AutoCAD của dòng (để chọn lại / cập nhật đúng đối tượng) |

Sheet trống: nút **Gán tên cột** trên form tự ghi mã vào ô `B3:N3` (`STT`, `TenCV`… `KhoiLuong`) — chỉ dùng cho sheet mới vì ghi đè các ô đó.

**Cắt thép** (tab CBT.QCQS → Công cụ KL): tính tổ hợp cắt thanh thép tiêu chuẩn.

| Mã | Cột |
|---|---|
| `SoHieu`, `DuongKinh`, `ChieuDai`, `SoLuong` | Số hiệu, đường kính, chiều dài 1 thanh, số lượng — form tự điền tên cột |
| `ToHopCat` | Cột **đầu** của vùng kết quả 6 cột (ĐK, Số cây, Tổ hợp cắt, Sử dụng, Dư, Sơ đồ cắt). Vùng này bị **ghi đè** mỗi lần tính → để trống 6 cột từ cột này sang phải |

Mẫu: sheet `KhoiA` (Bóc K.Lượng 2), `CatThep.CBT` (Cắt thép) trong file mẫu.

[↑ Về Danh sách mã](#danh-sách-mã)

---

<a id="nhatkys"></a>
## 8. Nhật ký tổng: NhatKys, NhatKyMayThietBi

Dùng ở sheet tổng hợp nhật ký (vd `NK.List`, mỗi dòng 1 ngày). Hai mã này **dòng 1 để trống**, add-in **ghi đè** mỗi lần Update sheet — không gõ tay.

| Mã | Update ghi gì vào mỗi dòng |
|---|---|
| `NhatKys` | Các việc của ngày: ghép mọi cột `NhatKy` của dòng, bỏ việc bị ngày nghỉ (cột `NghiLam`) che, thêm các mục nghỉ |
| `NhatKyMayThietBi` | Máy, thiết bị của các việc trong ngày, gộp trùng tên, cộng số lượng (xem [Nhập máy](HuongDanNhatKy.md#64-cột-tổng-hợp-máy-theo-ngày-nhatkymaythietbi)) |
| `TenCVNKs` | Danh sách **tên việc** trong ngày (như cột `TenCVNK` / `TenCV` của việc, không kèm vị trí), bỏ tên trùng; mỗi tên 1 dòng, cuối dòng có dấu `;`, dòng cuối có dấu `.` |
| `ViTriNKs` | Danh sách **vị trí** trong ngày (như cột `ViTriNK` / `ViTri`), bỏ trùng, cùng cách xuống dòng như `TenCVNKs`; việc không ghi vị trí thì không có dòng |

Các mã này tự tính từ các cột `NhatKy` của chính dòng đó, không phụ thuộc nhau: sheet không có cột `NhatKys` vẫn có cột máy, cột tên việc.

Ví dụ một ô `TenCVNKs`:

```
Đổ bê tông đài móng M1–M5;
Cốt thép dầm sàn tầng 2;
Nghiệm thu vật liệu thép CB400-V.
```

Danh mục mới thêm hoặc đổi cột `TenCV` / `ViTri` / `TenCVNK` / `ViTriNK` thì bấm **Update sheet** ở danh mục (hoặc Update `NK.List`, add-in tự cập nhật danh mục nguồn) để cột `TenCVNKs` tách đúng tên và vị trí.

**Lọc theo phân loại:** mỗi cột `NhatKys` / `NhatKyMayThietBi` đọc ô của **chính cột** ở 2 dòng mốc `PhanLoai1`, `PhanLoai2` (ghi ở cột đầu mục):

- Ô **trống** → không lọc theo phân loại đó (lấy tất cả).
- Ô **có mã** → chỉ lấy việc có phân loại thuộc mã đó. Nhiều mã ngăn bằng `;` (vd `NTCV;NTDV`), không phân biệt hoa / thường.
- Việc **chưa gán** phân loại đó (ô PL ở danh mục trống) **không** vào cột có lọc. Mục nghỉ không gán phân loại thì vào mọi cột.
- `TatCa` hay chữ nào khác chỉ là một mã bình thường — muốn lấy tất cả thì để **trống** ô.

Nhờ vậy một sheet có nhiều cột tổng hợp cho từng loại hồ sơ:

![Các cột NhatKys và NhatKyMayThietBi trên NK.List](HinhMaCot/09_NhatKys.png)

*① `NhatKys` không ghi mã ở 2 dòng PhanLoai → nhật ký tổng của mọi việc. ② Cột `NhatKys` có `ThiCong` / `KhoiCC/XD` → chỉ việc thi công của khối CC/XD. ③ Chỉ ghi `HaTang` ở dòng PhanLoai2 → mọi loại việc của hạ tầng. ④ `NhatKyMayThietBi` có cùng mã lọc như ② → máy của các việc đó. Hình chỉ ghi gọn `[PL1/PL2] nội dung` cho dễ đọc; trong ô thật là chuỗi đầy đủ add-in dùng.*

- Cột có lọc: Update ghi **ghi chú** vào ô mã ở dòng PhanLoai (rê chuột lên ô có tam giác đỏ): số mục công việc đã tổng hợp và số ngày có mục, để kiểm tra mã lọc có đúng không (mục ngày nghỉ áp cho mọi mã nên không đếm). Ra 0 mục → ghi chú nhắc "Xem lại chính tả mã": so mã với cột PhanLoai ở danh mục.
- Cột `NhatKyMayThietBi` ghi 2 số: số mục **có ghi máy** (và số ngày có máy) trong tổng số mục khớp mã, vd *"Đã tổng hợp máy của 45 mục (45 ngày), trong 99 mục công việc khớp PhanLoai1 = ThiCong…"*. Cột trống mà ghi chú báo *"Các mục khớp mã không ghi máy"* là đúng: mã lọc đúng nhưng các việc đó không nhập máy (vd nghiệm thu).
- Mã `NhatKys`, `NhatKyMayThietBi`, `NhanLucs`, `TenCVNKs`, `ViTriNKs` **không lấy dữ liệu từ sheet khác**: ghi tên sheet ở dòng 1 thì Update bỏ qua cột (giống `PhanLoai1`).
- Một ô Excel chứa tối đa 32.767 ký tự. Ngày có quá nhiều việc làm ô `NhatKy` của `NK.List` vượt giới hạn này thì add-in giữ các việc đầu, bỏ các việc cuối (không cắt giữa một việc) và popup Update sheet báo số ô, số việc bị bỏ. Khi đó nên tách thành nhiều cột `NhatKy` theo phân loại hoặc rút gọn nội dung `TenCVNK` / `ViTriNK`.
- Cột `LoaiNghi` (dòng 1 trống) ghi loại nghỉ của ngày cùng lúc với `NhatKys` — xem [Tạo nhật ký Bước 5](HuongDanNhatKy.md#bước-5-bảng-ngày-nhật-ký-nklist-và-update-sheet).

[↑ Về Danh sách mã](#danh-sách-mã)

---

## 9. Lỗi thường gặp

| Hiện tượng | Nguyên nhân và cách xử lý |
|---|---|
| Update sheet xong cột lấy dữ liệu vẫn trống | Dòng 1 ghi sai tên sheet nguồn (thừa dấu cách, sai hoa / thường); mã dòng 3 không có ở sheet nguồn; ô mã dòng (cột đầu mục / `MaDong`) trống |
| Ra `#N/A` | Mã dòng / tên cột không có ở sheet nguồn. Chọn kiểu `IFERROR(...)` ở ô **Hàm:** để ra `0`, hoặc sửa mã |
| Sheet nguồn sắp xếp lại dòng, số liệu lệch | Đang dùng kiểu `LINK =` (trỏ thẳng ô). Bấm Update lại, hoặc chuyển sang `INDEX(MATCH)` |
| Biên bản không đổi khi Tăng / Giảm dòng | Ô vùng in chưa tham chiếu tới cột `Select`; hoặc ô `MaCot` trống / sai tên cột |
| Không thấy link **Về danh mục** | Chưa Update sheet từ bản `v2026121304`; ô dòng 2 cột `Select` đã có chữ; danh mục ở file khác hoặc không có mốc `Select` ([xem](#vedanhmuc)) |
| Cột `Link` trống | Dòng không có mã, hoặc mã không có ở sheet nguồn |
| Lọc in 1 lọc sai cột | Sheet có nhiều cột `LocIn` (hoặc có cột mã `Filter`): Lọc in 1 dùng cột bên phải nhất. Bỏ mã ở cột thừa |
| Lọc cấp 0 ẩn hết dòng | Mọi dòng đều có cấp ≠ 0: dòng chi tiết phải để trống cột PhanCap |
| Cột `MaCap` trống sau Update | Thiếu cột `PhanCap`; dòng 2 của cột MaCap không trùng số cấp ở cột PhanCap; dòng 1 của cột MaCap không trống |
| Cột `DLCap` không cập nhật | Xem ghi chú ở ô dòng 2 của cột: chưa nhập cấp, file không tồn tại, file chưa mở. Kiểm tra sheet nguồn có cột `DLCap` cùng chữ ở dòng 2 (vd `4.1`) và có cột `MaCap` cùng cấp |
| Dữ liệu file khác không lấy | File nguồn đang đóng → mở file, hoặc dùng **Update cột chọn**. Đường dẫn trong ghi chú sai → Gán mã → **Chọn file** |

[↑ Về Danh sách mã](#danh-sách-mã)

---

Xem thêm: [Form Gán mã](HuongDanGanMa.md) · [Cấu trúc sheet](HuongDanCauTrucSheet.md) · [Tạo hàm, Tạo nhóm](HuongDanTaoHam.md) · [Cao dòng và Hệ số](HuongDanCaoDong.md).
Video hướng dẫn: nút **Youtube**; hỏi đáp: nhóm **Zalo** (tab CBT.QCQS → Phần mềm và hỗ trợ → Hỗ trợ).

</div>
