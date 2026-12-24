<div lang="vi">

# Cấu trúc sheet và Update sheet

> **Chữ trên trang bị đổi lạ** (vd "bản in" thành "bản trong")? Trình duyệt đang **tự dịch** trang: bấm biểu tượng dịch ở thanh địa chỉ → **Hiện bản gốc**, chọn **Không bao giờ dịch trang web này**, rồi tải lại trang (`Ctrl + F5`).

> Nút **Update sheet**: tab **CBT.QCQS → nhóm Sheet → Update sheet**.
> Các hướng dẫn khác: [Mục lục hướng dẫn](MucLucHuongDan.md).

Bạn có một bảng Excel bình thường. Muốn add-in lọc, in, tính trên bảng đó, bạn phải cho add-in biết **dòng nào là tiêu đề, dòng nào hết dữ liệu, cột nào là cột gì**. Trang này làm việc đó trên một bảng 5 dòng, mất khoảng 5 phút.

Làm xong, nút lọc nằm đúng dòng, tiêu đề tự lặp lại ở mỗi trang in, còn ghi chú riêng của bạn không bị in ra:

![Bên trái là sheet, bên phải là bản in](HinhCauTrucSheet/15_BanIn.png)

## Mục lục

**Làm theo thứ tự:**

- [Chuẩn bị](#chuan-bi)
- [Bước 1. Gõ một bảng bình thường](#buoc-1)
- [Bước 2. Cho add-in tạo khung mã](#buoc-2)
- [Bước 3. Ghi mã cho dòng và cột](#buoc-3)
- [Bước 4. Update lại và kiểm tra](#buoc-4)
- [Bước 5. Thử ghi chú không in ra](#buoc-5)

**Tra cứu:**

- [1. Vì sao sheet cần cấu trúc](#1-vì-sao-sheet-cần-cấu-trúc)
- [2. Các vùng của một sheet](#2-các-vùng-của-một-sheet)
- [3. Ba dòng mã đầu sheet](#3-ba-dòng-mã-đầu-sheet)
- [4. Cột đầu mục và các mốc dòng](#4-cột-đầu-mục-và-các-mốc-dòng)
- [5. Cột Start, cột EndPrint và cột phụ](#5-cột-start-cột-endprint-và-cột-phụ)
- [6. Update sheet làm gì](#6-update-sheet-làm-gì)
- [7. Tạo sheet mới có cấu trúc](#7-tạo-sheet-mới-có-cấu-trúc)
- [8. Lỗi thường gặp](#8-lỗi-thường-gặp)

<a id="chuan-bi"></a>
## Chuẩn bị

Mở một file Excel mới, trống. Bạn chỉ dùng một nút: **Update sheet**.

Trong hình, **khung đỏ** là ô bạn gõ hoặc nút bạn bấm, **khung xanh** là chỗ add-in tự ghi.

<a id="buoc-1"></a>
## Bước 1. Gõ một bảng bình thường

**Làm gì:** đổi tên sheet thành `KhoiLuong`, gõ bảng như hình, **đúng vị trí ô** (dòng 1 để trống). Dòng 5 gõ `'(1)`, `'(2)`… có dấu nháy đơn ở đầu để Excel không đổi thành số âm.

![Bảng khối lượng gõ như bảng Excel thường](HinhCauTrucSheet/11_BangThuong.png)

**Phải thấy:** một bảng bình thường, chưa có mã gì.

<a id="buoc-2"></a>
## Bước 2. Cho add-in tạo khung mã

**Làm gì:** đứng ở sheet đó, bấm **Update sheet**. Add-in hỏi chèn thêm 1 cột và 3 dòng, bấm **Yes**.

**Phải thấy:** cả bảng dịch sang phải 1 cột, xuống 3 dòng. Cột A có `TenSheet`, `TieuDe`, `KyHieu`, `Start`, và `End`, `EndPrint` ở phía dưới. Ô `F3` ghi `EndPrint`.

![Sau khi bấm Update sheet lần đầu](HinhCauTrucSheet/12_SauUpdateLan1.png)

`End` và `EndPrint` ở cột A đang nằm quá thấp vì add-in chưa biết bảng của bạn hết ở đâu. Bước 3 sẽ dời lại.

<a id="buoc-3"></a>
## Bước 3. Ghi mã cho dòng và cột

**Làm gì:** xóa chữ ở hai ô `A21`, `A22`, rồi gõ vào các ô khung đỏ:

![Các ô mã cần gõ](HinhCauTrucSheet/13_GhiMa.png)

| Ô | Gõ | Để làm gì |
|---|---|---|
| `A7` | `Title` | Dòng **đầu** của tiêu đề bảng |
| `A8` | `Filter` | Dòng **cuối** của tiêu đề; dữ liệu bắt đầu ngay dòng sau |
| `A14` | `End` | Ngay dưới dòng dữ liệu cuối |
| `A16` | `EndPrint` | Ngay dưới dòng in cuối (dòng "NGƯỜI LẬP") |
| `B3` | `Start` | Cột đầu tiên được in |
| `C3`, `D3`, `E3` | `TenCV`, `DonVi`, `KhoiLuong` | Mã của từng cột, không dấu |
| `C2`, `D2`, `E2` | `Tên công việc`, `Đơn vị`, `Khối lượng` | Tên cột để bạn đọc |

Ngại gõ sai thì chọn mã bằng form **Gán mã**: trang [Hướng dẫn Gán mã](HuongDanGanMa.md) làm tiếp đúng ví dụ này.

<a id="buoc-4"></a>
## Bước 4. Update lại và kiểm tra

**Làm gì:** bấm **Update sheet** lần nữa.

**Phải thấy:** các nút lọc nằm đúng ở dòng 8, dòng đánh số cột.

![Nút lọc nằm ở dòng Filter](HinhCauTrucSheet/14_SauUpdateLan2.png)

**Nếu không thấy:** nút lọc nằm ở dòng khác là do chữ `Filter` đặt sai dòng. Add-in lại hỏi chèn cột là do 3 ô `A1`, `A2`, `A3` bị sửa; bấm **No** rồi gõ lại đúng `TenSheet`, `TieuDe`, `KyHieu`.

<a id="buoc-5"></a>
## Bước 5. Thử ghi chú không in ra

**Làm gì:** gõ vài ghi chú vào cột **G**, bên phải cột có chữ `EndPrint` (ví dụ `Đã nghiệm thu 05/03` ở `G9`). Bấm `Ctrl + P` để xem bản in.

**Phải thấy:** bản in có tiêu đề, bảng và dòng "NGƯỜI LẬP". Không có cột A, 3 dòng đầu, và ghi chú ở cột G (hình đầu trang).

**Vậy là xong.** Bảng này đã dùng được với các nút khác của add-in. Làm tiếp:

- [Gán mã](HuongDanGanMa.md): chọn mã khỏi gõ, và lọc riêng các dòng cần in.
- [Mã cột](HuongDanMaCot.md): lấy đơn giá từ sheet khác sang.
- [Liên kết Danh mục với Biên bản](HuongDanLienKetDanhMuc.md): một mẫu biên bản dùng cho nhiều công việc.

---

# Tra cứu

> Sheet trong hình dưới đây là sheet mẫu `HopDong` của file `AddinQSQCCBTKemTheo.xls` (tab **CBT.QCQS → Phần mềm và hỗ trợ → Hỗ trợ → Tải QC/QS Form**).

## 1. Vì sao sheet cần cấu trúc

Add-in không đoán nội dung sheet theo chữ tiêu đề (vì mỗi đơn vị đặt tiêu đề một kiểu). Thay vào đó, sheet có **mã** ghi ở những chỗ cố định:

- **3 dòng đầu** cho biết **cột nào là cột gì** (tên công việc, khối lượng, đơn giá, ngày bắt đầu…).
- **Cột đầu mục** (thường là cột A) cho biết **dòng nào là dòng gì** (đầu bảng, tiêu đề, dòng lọc, dòng cuối, vùng in…).

Nhờ các mã này, mọi nút của add-in (Update sheet, Lọc in, In nhiều sheet, Tạo hàm, Cao dòng, Tiến độ, Nhật ký…) chạy được trên **mọi sheet**, kể cả sheet bạn tự lập, miễn là có đủ mã.

Mã là chữ không dấu viết liền (`TenCV`, `Start`, `End`…). Gõ đúng từng chữ, hoặc dùng form **Gán mã** để chọn mã khỏi gõ sai ([Hướng dẫn gán mã](HuongDanGanMa.md)).

<a id="ten-sheet"></a>
**Tên sheet đặt tùy ý.** Add-in là công cụ để bạn tự tạo bộ mẫu hồ sơ riêng theo yêu cầu từng công trình: tên sheet, tên cột (chữ ở dòng 2), tiêu đề, bố cục, nội dung các sheet mẫu (`HopDong`, `XD.List`, `XD.NTAB`…) chỉ là ví dụ — đổi, thêm, bớt tùy ý. Add-in chỉ cần **mã** đúng chỗ. Hai lưu ý khi đổi tên sheet:

- Sheet đó đang là **sheet nguồn** của sheet khác (tên ghi ở **dòng 1** các cột lấy dữ liệu, cột `TenSheet`, `CanhBaoNghi`…) thì sửa luôn chữ ở dòng 1 các cột đó cho khớp tên mới (dùng **Find & Replace** trong dòng 1), rồi Update sheet. Công thức Excel tự đổi theo, còn chữ ở dòng 1 thì không.
- Riêng sheet từ điển máy thi công `TuDienMTC` giữ đúng tên (add-in tìm sheet này theo tên).

---

## 2. Các vùng của một sheet

![Các vùng của sheet HopDong](HinhCauTrucSheet/01_HopDong_CauTruc.png)

*(Hình đã ẩn bớt các dòng dữ liệu ở giữa bảng.)*

| Số | Vùng | Ý nghĩa |
|---|---|---|
| ① | **3 dòng đầu** | Dòng 1: lấy dữ liệu từ sheet nào (nếu có). Dòng 2: tên cột ngắn, có dấu, cho dễ đọc. Dòng 3: **mã cột** (`TenCV`, `KLHD`, `DGHD`, `GTHD`…) — [mục 3](#3-ba-dòng-mã-đầu-sheet) |
| ② | **Cột đầu mục** (cột A) | Các **mốc dòng**: `Start`, `Title`, `Filter`, `End`, `EndPrint`… và **mã dòng** của từng dòng dữ liệu (`M0`, `M1`…, `da`, `gt`…) — [mục 4](#4-cột-đầu-mục-và-các-mốc-dòng) |
| ③ | **Vùng tiêu đề bảng** | Từ dòng `Title` (dòng đầu tiêu đề) đến dòng `Filter` (dòng đánh số cột `(1)`, `(2)`…). Vùng này được in lặp lại đầu mỗi trang, nút lọc AutoFilter nằm ở dòng `Filter` |
| ④ | **Vùng dữ liệu** | Từ dòng ngay dưới `Filter` đến dòng ngay trên `End`. Đây là phần bạn gõ, lọc, tính tổng |
| ⑤ | **Cột EndPrint** | Cột đầu tiên **nằm ngoài vùng in** (mã `EndPrint` ở dòng 3). Add-in ghi ghi chú, cảnh báo vào cột này |
| ⑥ | **Cột phụ** | Các cột bên phải cột EndPrint: `LocIn` (đánh dấu dòng cần in), `PhanCap` (cấp của dòng), thông tin dự án…. Dùng để add-in xử lý, **không in ra** |

> Ba dòng mã đầu sheet và cột đầu mục cũng nằm ngoài vùng in: bản in chỉ gồm phần từ dòng `Start` / `StartPrint` đến trước dòng `EndPrint`, từ cột `Start` đến trước cột `EndPrint`.

---

## 3. Ba dòng mã đầu sheet

Ở **cột đầu mục**, 3 dòng đầu luôn là `TenSheet` / `TieuDe` / `KyHieu`. Add-in nhận ra cột đầu mục nhờ đúng 3 chữ này, nên **không xóa, không sửa** chúng.

Ở các cột khác:

| Dòng | Ghi gì | Ví dụ |
|---|---|---|
| 1 | Tên **sheet nguồn** để lấy dữ liệu về cột này. Để trống nếu cột không lấy dữ liệu từ đâu | `ThongTin`, `NK.in`, `XD.List` |
| 2 | Tên cột **ngắn, có dấu**. Chỉ để đọc cho dễ (riêng vài cột đặc biệt như `MaCap`, `MaDong`, dòng 2 là dữ liệu cho add-in) | `Tên công việc`, `KL HĐ`, `ĐG HĐ` |
| 3 | **Mã cột**: không dấu, viết liền, mỗi chữ đầu viết hoa | `TenCV`, `DonVi`, `KLHD`, `BatDau`, `KetThuc` |

**Quy tắc mã cột (dòng 3):**

1. **Dùng mã có sẵn** khi cột đúng nghĩa đó: `STT`, `TenCV`, `DonVi`, `KhoiLuong`, `HeSo`, `KLHD`, `GTHD`, `BatDau`, `KetThuc`, `LocIn`, `PhanCap`… Add-in tìm cột theo mã này; đặt tên khác thì chức năng tương ứng không chạy. Danh sách đầy đủ: chọn ô dòng 3 → **Gán mã**.
2. **Không trùng** mã khác trong cùng sheet. Hai cột cùng mã thì khi lấy dữ liệu, add-in lấy cột cuối cùng mà không báo. Tiêu đề lặp (vd "Khối lượng" dưới nhóm "Hợp đồng" và nhóm "Thực hiện") thì ghép tên nhóm: `KLHopDong`, `KLThucHien`.
3. **Giống nhau giữa các sheet** cùng loại dữ liệu: sheet lấy dữ liệu tìm cột của sheet nguồn theo mã. Đổi mã ở sheet nguồn làm hỏng mọi sheet đang lấy dữ liệu từ nó.
4. Không gộp ô (merge), không công thức ở 3 dòng này.

---

<a id="cac-moc"></a>
## 4. Cột đầu mục và các mốc dòng

Mốc dòng ghi trong cột đầu mục, tại đúng dòng cần đánh dấu:

| Mốc | Đặt ở đâu | Ý nghĩa |
|---|---|---|
| `Start` | Dòng 4 (ngay dưới 3 dòng mã) | Mở đầu thân sheet. **Bắt buộc có** — thiếu thì Update sheet tự ghi vào dòng 4 |
| `Select` | Dòng 4 (sheet danh sách `*.List`), khi đó `Start` đặt bên dưới | Dòng **chọn**: ghi mã của dòng đang chọn, các ô trong dòng tự lấy dữ liệu của dòng đó (dùng cho in biên bản hàng loạt). Add-in tự viết công thức — không gõ tay vào dòng này |
| `StartPrint` | Dòng đầu vùng in (nếu khác dòng `Start`) | Bản in bắt đầu từ dòng này |
| `Title` | **Dòng đầu tiên** của tiêu đề bảng | Mốc bắt đầu phần tiêu đề in lặp mỗi trang |
| `Filter` | **Dòng cuối cùng** của tiêu đề bảng (dòng đánh số cột `(1)`, `(2)`…) | Nút lọc AutoFilter đặt ở đây; dữ liệu bắt đầu **ngay dòng sau** |
| `End` | Ngay **dưới** dòng dữ liệu cuối | Kết thúc vùng dữ liệu |
| `End2` | Sau `End` | Kết thúc vùng dữ liệu phụ (tổng hợp, thuế…) trước phần chữ ký |
| `EndPrint` | Ngay **dưới** dòng in cuối | Kết thúc vùng in. Có thể đứng sau `End` (để in thêm dòng tổng, chữ ký) hoặc ngay trước `End` (biên bản, trang bìa) |

**Thứ tự từ trên xuống:** 3 dòng mã → `Select` (nếu có) → `StartPrint` (nếu có) → `Start` → `Title` → `Filter` → dữ liệu → `End` → `End2` (nếu có). `EndPrint` đặt sau dòng in cuối.

**Sheet không có bảng** (bìa, biên bản, phiếu yêu cầu): chỉ cần `Start`, `EndPrint`, `End` (thêm `StartPrint` nếu cần).

**Bảng có tiêu đề nhiều dòng:** `Title` ở dòng **đầu**, `Filter` ở dòng **cuối** của tiêu đề. Nếu đặt `Filter` ở dòng đầu tiêu đề, các dòng tiêu đề bên dưới bị coi là dữ liệu và **bị ẩn khi lọc**. Bảng chưa có dòng đánh số cột thì nên thêm một dòng `(1)`, `(2)`… để làm dòng `Filter`.

**Mã dòng:** các dòng dữ liệu thường có mã ở cột đầu mục (`M0`, `M1`… hoặc công thức `="M"&ROW()`), các dòng thông tin có mã ngắn (`da` = dự án, `gt` = gói thầu, `hd` = hợp đồng…). Sheet khác dùng mã này để lấy đúng dòng (cột `MaDong`, dòng `Select`). Chép dòng có sẵn thì dòng mới tự có mã.

Các mốc khác chỉ dùng cho chức năng riêng: `S-Const` / `Hide` / `E-Const` (Cao dòng), `S_` / `T_` / `L_` … `E_` kèm mã cột, `S-Nghi` / `E-Nghi` (Tiến độ), `PhanLoai1` / `PhanLoai2` (Nhật ký)… — xem trang hướng dẫn của chức năng đó.

---

## 5. Cột Start, cột EndPrint và cột phụ

Ở **dòng 3**:

- `Start` ghi tại **cột đầu tiên của vùng in** (thường là cột STT). Ô dòng 3 của cột này đã dành cho chữ `Start`, nên đặt ở đây cột không cần mã riêng.
- `EndPrint` ghi tại cột **ngay sau cột in cuối**. Thiếu thì Update sheet tự chèn một cột `EndPrint`. Chỉ ô `EndPrint` đầu tiên (bên trái nhất) có tác dụng.

Bên phải cột `EndPrint` là **cột phụ**: cột lọc in (`LocIn`), cấp (`PhanCap`), cao dòng (`CaoDong`), thông tin lấy từ sheet khác, ghi chú riêng của bạn… Các cột này không in ra, đặt bao nhiêu cũng được.

> Không để dữ liệu hoặc định dạng thừa ở **quá xa** bên phải hay bên dưới phần đang dùng: Update sheet xóa các dòng, cột trống dư thừa ở rìa sheet (không xóa ô có chữ, không xóa hình) để sheet nhẹ và chạy nhanh.

---

## 6. Update sheet làm gì

Đứng ở sheet cần cập nhật, bấm **CBT.QCQS → nhóm Sheet → Update sheet**. Add-in làm lần lượt:

1. **Kiểm cấu trúc.** Sheet chưa có cột đầu mục → hỏi *"Ứng dụng sẽ chèn thêm 1 cột bên trái và 3 dòng trên cùng…"*. Bấm **Yes**: add-in chèn cột A mới làm cột đầu mục và 3 dòng mã. Bấm **No**: thoát, không đổi gì.
2. **Bổ sung mốc còn thiếu:** `Start` (dòng 4), `End`, `EndPrint` ở cột đầu mục; cột `EndPrint` ở dòng 3.
3. **Dọn rìa sheet:** xóa dòng, cột trống thừa ở cuối sheet; bỏ lọc đang bật.
4. **Định dạng** 3 dòng mã và cột đầu mục (chữ nhỏ, nền xám, không gộp ô), định dạng cột EndPrint.
5. **Chạy các tiện ích theo mã có trên sheet**, ví dụ:
   - dòng `Select`: viết lại công thức lấy dữ liệu của dòng đang chọn;
   - cột có tên sheet ở dòng 1: lấy dữ liệu từ sheet nguồn (theo `MaDong`, `MaCot`, `MaCap`…);
   - cột `NhatKy`, `NhatKys`, `NghiLam`… : tạo chuỗi nhật ký ([Hướng dẫn tạo nhật ký](HuongDanNhatKy.md));
   - cột `Page` / `Pages`: số trang; cột `Format`: định dạng dòng theo cấp; cột `AddPic`: chèn hình; cột `Break`: ngắt trang; cột khối lượng dự toán…
6. **Đặt vùng in, dòng tiêu đề in lặp** (`Title` → `Filter`) và **AutoFilter** (dòng `Filter`).

Update xong **không hiện thông báo**, trừ khi có **cảnh báo** (sheet nguồn bị bỏ qua, ô ngày sai…). Cảnh báo nêu rõ sheet và ô cần sửa.

**Nên bấm Update sheet khi:**

- vừa chèn một sheet mẫu, hoặc vừa tự lập sheet mới;
- vừa thêm / đổi mã ở dòng 1–3 hay mốc ở cột đầu mục;
- thêm, bớt dòng dữ liệu làm lệch vùng in;
- dữ liệu ở sheet nguồn thay đổi và cần lấy lại.

> Sheet tổng nhật ký (có cột `NhatKys`): Update tại sheet này thì add-in **tự Update trước** các sheet nguồn ghi ở dòng 1, không cần vào từng sheet.

---

## 7. Tạo sheet mới có cấu trúc

**Cách nhanh nhất:** chèn sheet mẫu bằng menu **QC Form** / **QS Form** (đã đủ cấu trúc), rồi sửa nội dung.

**Tự lập từ một bảng có sẵn** (có hình từng bước ở [phần làm thử](#buoc-1)):

1. Đứng ở sheet, bấm **Update sheet** → **Yes**: add-in chèn cột đầu mục + 3 dòng mã, ghi `Start`, `End`, `EndPrint`, cột `EndPrint`.
2. Ở cột đầu mục: ghi `Title` tại dòng đầu tiêu đề bảng, `Filter` tại dòng đánh số cột (chọn ô → **Gán mã** → kích đúp mốc).
3. Ở dòng 3: ghi `Start` tại cột đầu vùng in; ghi mã cho các cột cần dùng (`TenCV`, `DonVi`, `KhoiLuong`…) — chọn ô dòng 3 → **Gán mã**.
4. Dòng 2: ghi tên cột ngắn có dấu.
5. Kiểm lại `End` (ngay dưới dòng dữ liệu cuối) và `EndPrint` (dưới dòng in cuối).
6. Bấm **Update sheet** lần nữa.

---

## 8. Lỗi thường gặp

| Hiện tượng | Nguyên nhân và cách xử lý |
|---|---|
| Update sheet hỏi chèn cột và 3 dòng dù sheet đã có cấu trúc | 3 ô của cột đầu mục không đúng chữ `TenSheet` / `TieuDe` / `KyHieu` (gõ sai, thừa dấu cách, bị xóa). Bấm **No**, sửa lại 3 ô rồi Update |
| Lọc làm ẩn mất dòng tiêu đề | Mốc `Filter` đặt ở dòng đầu tiêu đề. Chuyển `Filter` xuống dòng **cuối** tiêu đề (dòng đánh số cột) |
| Bản in thiếu dòng tổng / chữ ký | `EndPrint` nằm trên các dòng đó. Dời `EndPrint` xuống dưới dòng in cuối |
| Bản in thừa cột phụ hoặc thiếu cột | Ô `EndPrint` ở dòng 3 đặt sai cột, hoặc có 2 ô `EndPrint` (chỉ ô bên trái nhất có tác dụng) |
| Chức năng không tìm thấy cột (Tạo hàm, Tiến độ, Nhật ký…) | Mã dòng 3 gõ sai hoặc khác mã chuẩn. Chọn ô → **Gán mã** để chọn đúng mã |
| Lấy dữ liệu nhầm cột | Hai cột cùng mã dòng 3 (cột sau được lấy). Đổi tên một cột |
| Gõ vào dòng `Select` rồi bị mất | Dòng `Select` do add-in viết lại mỗi lần Update. Ghi ở dòng khác |
| Ô báo `#NAME?` | File chưa có hàm tự tạo hoặc còn link sang add-in cũ: **Hồ sơ KCS → Công cụ KCS → Update link hàm tự tạo**, rồi lưu file |

---

Video hướng dẫn: nút **Youtube**; hỏi đáp: nhóm **Zalo** (tab CBT.QCQS → Phần mềm và hỗ trợ → Hỗ trợ).

</div>
