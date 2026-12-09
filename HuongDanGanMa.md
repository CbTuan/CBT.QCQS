# Hướng dẫn form Gán mã

> Mở form: tab **CBT.QCQS → nhóm Sheet → Gán mã**.
> Các sheet trong hình là sheet mẫu của file `AddinQSQCCBTKemTheo.xls` (tab **CBT.QCQS → Phần mềm và hỗ trợ → Hỗ trợ → Tải QC/QS Form**). Tên sheet chỉ là ví dụ, bạn đặt tên tùy ý (xem [Cấu trúc sheet mục 1](HuongDanCauTrucSheet.md#ten-sheet)).

---

## Mục lục

- [1. Gán mã dùng để làm gì](#1-gán-mã-dùng-để-làm-gì)
- [2. Cách dùng chung](#2-cách-dùng-chung)
- [3. Các nút trên form](#3-các-nút-trên-form)
- [4. Chọn ô ở đâu thì form liệt kê gì](#4-chọn-ô-ở-đâu-thì-form-liệt-kê-gì)
- [5. Ví dụ theo việc thường làm](#5-ví-dụ-theo-việc-thường-làm)
- [6. Chú thích cú pháp hiện khi chọn ô](#6-chú-thích-cú-pháp-hiện-khi-chọn-ô)
- [7. Lấy dữ liệu từ file khác](#7-lấy-dữ-liệu-từ-file-khác)
- [8. Lỗi thường gặp](#8-lỗi-thường-gặp)

---

## 1. Gán mã dùng để làm gì

Mọi sheet của add-in dùng **mã** để biết ô nào là gì:

- **3 dòng đầu** của mỗi cột: dòng 1 = lấy dữ liệu từ sheet nào; dòng 2 = tên cột; dòng 3 = **mã cột** (`TenCV`, `NgayNK`, `MaDong`, `CaoDong`, `LocIn`…).
- **Cột đầu mục** (thường là cột A): các **mốc** `Select`, `Start`, `Title`, `Filter`, `End`… và **mã dòng** (`M13`, `da`, `gt`…).
- Các ô mã trong vùng dữ liệu: phân loại, mã cột cần lấy, cú pháp cao dòng…

Mã phải gõ **đúng từng chữ** (kể cả hoa / thường). Form **Gán mã** liệt kê sẵn **các mã hợp lệ cho đúng ô bạn đang chọn**, bạn chỉ việc kích đúp — không phải nhớ, không gõ sai.

---

## 2. Cách dùng chung

1. **Chọn ô** cần ghi mã. Có thể chọn **nhiều ô** cùng lúc (cả một khối ô trong cột).
2. Bấm **Gán mã**. Form hiện danh sách mã cho vị trí ô đang chọn. Dòng chữ phía trên danh sách cho biết mã sẽ ghi vào đâu, ví dụ *"Kích đúp để thêm vào cột U"*.
3. **Kích đúp** một mã → mã được ghi vào **tất cả ô đang chọn**. Ô nào đã có dữ liệu, form liệt kê các ô đó và hỏi có ghi đè không.

Form **vẫn mở** trong lúc bạn làm việc trên sheet:

- Chọn khối ô khác **cùng loại** rồi kích đúp tiếp — không cần mở lại.
- Chuyển sang ô **loại khác** (vd từ cột Phân loại sang dòng 3) → bấm **Refresh** để nạp lại danh sách đúng cho ô mới.

---

## 3. Các nút trên form

Form có 2 kiểu: **hẹp** (danh sách 1 cột mã) và **rộng** (khi lấy mã dòng từ sheet khác, có thêm cột diễn giải).

![Form Gán mã kiểu rộng](HinhGanMa/17_GanMa_MaDong.png)

| Nút / ô | Tác dụng |
|---|---|
| Ô **And:** | Lọc danh sách: giữ các mục **chứa** chữ gõ vào. Nhiều từ cách nhau dấu `;` |
| Ô **Or:** / **Not:** (form rộng) | **Or:** giữ mục chứa ít nhất một trong các từ; **Not:** bỏ các mục chứa từ đó |
| Nút **And: / Or: / Not:** | Lấy chữ của ô đang chọn trên sheet điền vào ô lọc tương ứng |
| **Refresh** | Nạp lại danh sách theo ô đang chọn |
| **<< / >>** | Thu nhỏ / mở rộng form (xem được cột diễn giải dài) |
| **Địa chỉ** | Chọn một hoặc nhiều file → ghi đường dẫn các file vào ô đang chọn trở xuống (hỏi trước nếu ô đã có dữ liệu) |
| **Chọn file** | Chọn 1 file → ghi đường dẫn vào **chú thích (note)** của ô đang chọn — dùng cho dữ liệu ở file khác ([mục 7](#7-lấy-dữ-liệu-từ-file-khác)) |
| **? Hướng dẫn mã** (dưới danh sách) | Mở trang hướng dẫn của **mã đang chọn** trong danh sách (`MaDong`, `LocIn`, `PhanCap`, `CaoDong`, mốc `Start`…). Mục chọn không phải mã (mã dòng, tên cột…) → mở hướng dẫn của mã dòng 3 của cột đang chọn. Xem [Hướng dẫn mã cột](HuongDanMaCot.md) |
| **Mở file** | Mở file có đường dẫn ghi trong chú thích của ô |
| **Cột ghi / Dòng / Type** (form rộng) | Cho biết mã sẽ ghi vào cột, dòng nào và loại danh sách đang hiện |
| **Sheet nguồn / Tên cột diễn giải sheet nguồn** (form rộng) | Sheet đang lấy danh sách; cột của sheet nguồn dùng làm cột diễn giải (mặc định cột có mã `TenCV`; gõ chữ cột khác để đổi) |
| **Close** | Đóng form |

---

## 4. Chọn ô ở đâu thì form liệt kê gì

### Ở cột đầu mục (cột có `TenSheet` / `TieuDe` / `KyHieu` ở 3 dòng đầu)

| Ô | Form liệt kê |
|---|---|
| Dòng 1 | `TenSheet` và `T-T-K` (`T-T-K` = ghi `TenSheet` / `TieuDe` / `KyHieu` vào 3 dòng đầu của cột đang chọn, để biến cột đó thành cột đầu mục) |
| Dòng 2 / Dòng 3 | `TieuDe` / `KyHieu` |
| Dưới dòng 3 | Các mốc: `Select`, `PhanLoai1`, `PhanLoai2`, `StartPrint`, `Start`, `Title`, `Filter`, `S-Const` / `Hide` / `E-Const`, `GiaTri`, `GTHD`, `GTPS`, `S-NC` / `E-NC`, `S-CM` / `E-CM`, `S-Nghi` / `E-Nghi`, `TenMayTB`, `DonViMayTB`, `End`, `End2`, `EndPrint` |

![Gán mốc ở cột A](HinhNhatKy/13_GanMa_CotA.png)

### Ở các cột khác — 3 dòng đầu

| Ô | Dòng 1 của cột đang… | Form liệt kê |
|---|---|---|
| Dòng 1 | (bất kỳ) | `T-T-K` + tên các sheet trong file (hoặc trong file ghi ở chú thích ô) — để chọn **sheet nguồn** của cột |
| Dòng 2 | trống | Không có danh sách: gõ tên cột tùy ý |
| Dòng 2 | tên sheet nguồn | Các tên cột (dòng 2) của sheet nguồn |
| Dòng 3 | trống | Danh sách mã cột của add-in (`Start`, `TenSheet`, `MaDong`, `MaCot`, `Select`, `LocIn`, `PhanCap`, `TenCV`, `ViTri`, `BatDau`, `KetThuc`, `PhanLoai1`, `NhatKy`, `CaoDong`, `Break`, `Format`, `AddPic`, `DonVi`, `KLHD`…) |
| Dòng 3 | tên sheet nguồn | `MaDong`, `MaCot`, `Select`, `Link` + các mã dòng 3 của sheet nguồn |

![Gán mã dòng 1 — chọn sheet nguồn](HinhNhatKy/14_GanMa_NKList_Dong1.png)

![Gán mã dòng 3](HinhNhatKy/12_GanMa_Dong3.png)

### Ở các cột khác — dưới dòng 3 (vùng dữ liệu)

| Mã dòng 3 của cột | Dòng 1 của cột | Form liệt kê |
|---|---|---|
| `MaDong` | tên sheet nguồn | **Mã dòng** của sheet nguồn + cột diễn giải (form rộng) |
| `MaCot` | tên sheet nguồn | **Tên cột** (dòng 2) của sheet nguồn |
| `PhanLoai1` / `PhanLoai2` | tên sheet nguồn (vd `NK.in`) | Các mã phân loại có trong cột `PhanLoai1` / `PhanLoai2` của sheet nguồn |
| `TenSheet` | trống | Tên các sheet (chọn sheet in / sheet nguồn cho từng dòng) |
| `Break` | trống | `Break` (dòng ngắt trang in) |
| `CaoDong` | trống | Các ô gộp / ô chữ dài trên dòng đó, gợi ý `Hide(…)`, `Cao…` và mục *Tự động*; dấu ✓ = đang có trong ô |
| `NhapMayThietBi` | tên sheet danh mục máy (dòng 2: tiêu đề cột tên máy của sheet đó) | Dòng **▶ Mở form Nhập máy, thiết bị** (kích đúp để mở form chọn máy, nhập số lượng — xem [Hướng dẫn form Nhập máy, thiết bị](HuongDanNhapMay.md)) và nội dung ô đang chọn |
| (bất kỳ), dòng là **dòng mốc PhanLoai1 / PhanLoai2** | — | Mã phân loại, lấy từ sheet ghi ở cột `TenSheet` cùng dòng |
| (bất kỳ), dòng 1 của cột là chữ `TenSheet` | — | Mã dòng 3 của sheet ghi ở cột `TenSheet` gần nhất bên trái, cùng dòng |
| Các trường hợp khác | — | Các giá trị đang có trong cột — kích đúp để **nhảy tới** dòng có giá trị đó |

Ô không thuộc trường hợp nào (cột trống) → form báo *"Không áp dụng ô này!"*.

---

## 5. Ví dụ theo việc thường làm

### 5.1. Biên bản lấy dữ liệu từ dòng đang chọn của danh mục (`MaCot`)

Sheet biên bản `XD.NTAB` có cột `MaCot` (dòng 1 = `XD.List`) và cột `Select` (dòng 1 = `XD.List`) bên phải vùng in. Ở mỗi dòng cần lấy dữ liệu:

1. Chọn ô cột `MaCot` của dòng đó → **Gán mã** → form liệt kê tên các cột của `XD.List` → kích đúp, vd `Số biên bản`.
2. Bấm **Update sheet**: ô cột `Select` cùng dòng có công thức lấy cột đó tại dòng đang chọn của `XD.List` (vd `=XD.List!$D4`).
3. Trong vùng in, ô biên bản tham chiếu tới ô `Select` đó. Đổi dòng ở `XD.List` bằng **Chọn dòng / Tăng dòng / Giảm dòng** → biên bản đổi theo.

![Gán mã cột MaCot](HinhGanMa/16_GanMa_MaCot.png)

### 5.2. Lấy thông tin dự án theo mã dòng (`MaDong`)

Sheet `DV.LMTN` có cột `MaDong` (dòng 1 = `ThongTin`). Mỗi dòng ghi **mã dòng** của sheet `ThongTin` (`da` = dự án, `gt` = gói thầu, `hm` = hạng mục, `dd` = địa điểm, `tvgs`, `nttc`…); các cột bên phải có dòng 1 = `ThongTin` và dòng 3 = mã cột của `ThongTin` sẽ lấy giá trị của dòng đó khi Update sheet.

Chọn các ô cột `MaDong` → **Gán mã** → form rộng liệt kê mã dòng của `ThongTin` → kích đúp mã cần lấy (hình ở [mục 3](#3-các-nút-trên-form)). Dùng ô **And:** để tìm nhanh (vd gõ `cdt`).

### 5.3. Gán phân loại nhật ký

Cột Phân loại 1 / 2 (dòng 1 = `NK.in`) của `XD.List`, `DV.List`, `Nghi.List`: chọn cả khối ô → Gán mã → kích đúp mã. Xem chi tiết trong [Hướng dẫn tạo nhật ký](HuongDanNhatKy.md#phần-2-form-gán-mã--công-cụ-chọn-mã).

![Gán mã cột Phân loại 1](HinhNhatKy/10_GanMa_PhanLoai1.png)

### 5.4. Thêm cột mã cho sheet tự lập

Chọn ô **dòng 3** của cột mới → Gán mã → kích đúp mã cột (`TenCV`, `NgayNK`, `LocIn`…). Cần cột đầu mục thì chọn ô dòng 1 của cột đó → kích đúp `T-T-K`. Sau đó bấm **Update sheet** để add-in bổ sung các mốc còn thiếu.

<a id="break"></a>
### 5.5. Ngắt trang in (`Break`)

Gán `Break` cho ô dòng 3 của một cột ngoài vùng in (một lần). Sau đó ở các dòng cần ngắt trang, chọn ô cột đó → Gán mã → kích đúp `Break`. Cách hoạt động: [Mã cột 5.3](HuongDanMaCot.md#break).

### 5.6. Cột cao dòng (`CaoDong`)

Ô cột `CaoDong` (thường cột B của biên bản), dưới mốc `Start`: Gán mã liệt kê các ô gộp / ô chữ dài trên dòng đó. Kích đúp để ghi, vd `H` = đo chiều cao theo ô gộp bắt đầu ở cột H; `Hide(C)` = ẩn dòng khi ô cột C trống; `Cao20` = cao cố định. Sau đó bấm **Cao dòng** (nhóm Hồ sơ KCS).

![Gán mã cột CaoDong](HinhGanMa/18_GanMa_CaoDong.png)

---

<a id="cuphap"></a>
## 6. Chú thích cú pháp hiện khi chọn ô

Khi gán một trong các mã sau vào **dòng 3**, add-in gắn **chú thích nhập liệu** (Data Validation → Input Message) cho các ô bên dưới của cột. Chọn một ô trong cột là hiện lời nhắc cú pháp:

| Mã dòng 3 | Lời nhắc |
|---|---|
| `MaDong`, `MaCot` | Chọn ô bên dưới cột này rồi bấm Gán mã (hoặc Refresh nếu form đang mở), kích đúp để gán |
| `Format` | `B, C, E, G+BUI5+3-15`: B, C, E, G là các cột cần định dạng; `B` = đậm, `U` = gạch chân, `I` = nghiêng, `5` = thụt lề; `3-15` = chỉ định dạng ký tự 3 đến 15 (ô không có hàm) |
| `AddPic` | `C5:I23+N8+CC+45`: `C5:I23` vùng dán hình; `N8` ô chứa đường dẫn hình; `CC` vị trí (`TL`, `TC`, `TR`, `CL`, `CC`, `CR`, `BL`, `BC`, `BR`, `F`); `45` góc xoay |
| `CaoDong` | Ghi cột bắt đầu của các ô gộp, cách nhau `;`. `Hide(C)` ẩn dòng khi ô cột C trống, vd `Hide(C);G;T`. `Cao20` cao cố định 20 |
| `Break` | Ghi `Break` tại các dòng cần ngắt trang in |

Cách viết đầy đủ, ví dụ và hình: [Mã cột mục 5](HuongDanMaCot.md#5-định-dạng-hình-ngắt-trang-số-trang-format-addpic-break-page-pages) (`Format`, `AddPic`, `Break`), [mục 4](HuongDanMaCot.md#caodong) (`CaoDong`).

---

## 7. Lấy dữ liệu từ file khác

Sheet nguồn có thể nằm ở **file khác**:

1. Ghi tên sheet nguồn vào **dòng 1** của cột (hoặc vào ô cột `TenSheet` của dòng).
2. Chọn đúng ô đó → mở Gán mã → bấm **Chọn file** → chọn file chứa sheet nguồn. Đường dẫn được ghi vào **chú thích** của ô.
3. Form tiêu đề đổi thành *"Dữ liệu file khác"*; các danh sách (tên sheet, mã dòng, mã cột…) lấy từ file đó. Bấm **Mở file** để mở file nguồn khi cần.

---

## 8. Lỗi thường gặp

| Hiện tượng | Nguyên nhân và cách xử lý |
|---|---|
| Form báo *"Không áp dụng ô này!"* | Ô đang chọn không thuộc loại có danh sách (vd cột trống, chưa có mã dòng 3). Kiểm tra mã dòng 3 và dòng 1 của cột |
| Danh sách cũ, không đúng ô vừa chọn | Form đang mở từ trước: bấm **Refresh** |
| Danh sách trống ở cột `MaDong` / `MaCot` / `PhanLoai` | Dòng 1 của cột ghi sai tên sheet nguồn (thừa dấu cách, sai hoa / thường), hoặc sheet nguồn chưa có cột tương ứng |
| Báo *"Không có PhanLoai1 tại: …"* | Sheet nguồn ghi ở dòng 1 không có cột mã `PhanLoai1` (với nhật ký: dòng 1 phải là `NK.in`) |
| Báo *"Chưa có tên sheet phân loại tại cột TenSheet dòng …"* | Đang chọn ô ở dòng mốc phân loại nhưng ô cột `TenSheet` cùng dòng còn trống: ghi tên sheet phân loại (vd `NK.in`) |
| Kích đúp nhưng mã ghi vào chỗ khác | Form ghi vào **vùng đang chọn trên sheet lúc kích đúp**. Chọn lại đúng ô trước khi kích đúp |
| Báo lỗi mở file nguồn | Đường dẫn trong chú thích ô dòng 1 không còn đúng (file đã đổi chỗ): bấm **Chọn file** chọn lại |

---

Xem thêm: [Hướng dẫn tạo nhật ký](HuongDanNhatKy.md) · [Hướng dẫn Tạo hàm, Tạo nhóm](HuongDanTaoHam.md).
Video hướng dẫn: nút **Youtube**; hỏi đáp: nhóm **Zalo** (tab CBT.QCQS → Phần mềm và hỗ trợ → Hỗ trợ).
