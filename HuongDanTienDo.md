<div lang="vi">

# Hướng dẫn lập bảng tiến độ (form Tiến độ)

> **Chữ trên trang bị đổi lạ** (vd "bản in" thành "bản trong")? Trình duyệt đang **tự dịch** trang: bấm biểu tượng dịch ở thanh địa chỉ → **Hiện bản gốc**, chọn **Không bao giờ dịch trang web này**, rồi tải lại trang (`Ctrl + F5`).

> Mở form: tab **CBT.QCQS → nhóm Hồ sơ KCS → Tiến độ**.

Bạn có danh sách công việc kèm ngày bắt đầu, ngày kết thúc và cần một **bảng tiến độ có thanh ngang**, bên dưới có biểu đồ nhân công, ca máy, nguồn vốn. Làm xong trang này, bạn chỉ sửa ngày hoặc số ngày: thanh và biểu đồ tự đổi theo.

![Bảng tiến độ làm xong](HinhTienDo/36_TienDo_KetQua.png)

Trang này làm **một ví dụ từ đầu đến cuối** trên sheet mẫu có sẵn. Nên làm đúng ví dụ một lần, rồi mới [làm cho công trình của bạn](#ap-dung).

## Mục lục

**Làm theo thứ tự:**

- [Chuẩn bị](#chuan-bi)
- [Bước 1. Chèn sheet mẫu](#buoc-1)
- [Bước 2. Thêm một công việc](#buoc-2)
- [Bước 3. Tính ngày cho dòng tổng](#buoc-3)
- [Bước 4. Tạo dòng năm, tháng, tuần, ngày](#buoc-4)
- [Bước 5. Vẽ thanh công việc](#buoc-5)
- [Bước 6. Vẽ các biểu đồ có sẵn](#buoc-6)
- [Bước 7. Thêm biểu đồ giải ngân](#buoc-7)
- [Bước 8. Sửa số ngày và xem kết quả](#buoc-8)

**Khi đã làm được:**

- [Làm cho công trình của bạn](#ap-dung)

**Tra cứu:**

- [1. Cấu trúc sheet tiến độ](#cau-truc)
- [2. Trang Gán mã](#gan-ma)
- [3. Trang Tạo tiến độ: ý nghĩa từng nút](#tao-tien-do)
- [3.1. Biểu đồ nhân công, ca máy, nguồn vốn, sản lượng, giải ngân](#bieu-do-tuy-chon)
- [4. Trang Thiết lập: màu, viền, cỡ chữ](#thiet-lap)
- [5. Lưu ý và lỗi thường gặp](#loi)

<a id="chuan-bi"></a>
## Chuẩn bị

1. Mở một file Excel mới, lưu dạng **`.xlsx`** hoặc `.xlsm` (không dùng `.xls`).
2. Menu **QC Form** phải có mục **Tiến độ**. Chưa có thì tải file biểu mẫu ở **Phần mềm và hỗ trợ → Hỗ trợ → Tải QC/QS Form**, đặt cạnh file add-in.

Trong hình, **khung đỏ** là ô bạn gõ hoặc nút bạn bấm, **khung xanh** là chỗ add-in tự ghi.

Form có 3 trang. Khi làm ví dụ, bạn dùng trang **Tạo tiến độ**, bấm 4 nút theo số trong hình; riêng bước 7 dùng thêm trang **Gán mã**.

![Bốn nút bấm theo thứ tự](HinhTienDo/33_Form_ThuTu.png)

> **Form của bạn không có nút Vẽ biểu đồ và nút ?** mà có hai nút vẽ nhân công, ca máy riêng: bạn đang dùng bản add-in cũ. Làm bước 1 đến bước 5 như bình thường, bước 6 bấm hai nút đó, bỏ qua bước 7. Giữ nguyên các chữ `S-NC`, `E-NC`, `S-CM`, `E-CM` ở cột A cho tới khi cập nhật add-in.

<a id="buoc-1"></a>
## Bước 1. Chèn sheet mẫu

**Làm gì:** bấm **Hồ sơ KCS → QC Form → Tiến độ**.

**Phải thấy:** file có thêm sheet `TienDo.CBT`, trong đó có sẵn danh sách công việc của một chung cư và 4 biểu đồ: nhân công, ca máy, nguồn vốn, nguồn vốn lũy kế. Số liệu trong sheet là số ví dụ. Cuối sheet có phần hướng dẫn tóm tắt, không in ra.

> **Sheet của bạn chỉ có biểu đồ nhân công và ca máy:** bạn đang dùng file biểu mẫu cũ. Tải lại ở **Phần mềm và hỗ trợ → Hỗ trợ → Tải QC/QS Form**, rồi chèn lại sheet.

![Sheet mẫu vừa chèn](HinhTienDo/30_TienDo_CauTruc.png)

Bạn chỉ cần nhớ 3 chỗ:

- **Cột B (Cấp)**: dòng tổng ghi số `1`, `2`, `3`. Dòng công việc để trống.
- **Cột E đến H**: tên công việc, số ngày, bắt đầu, kết thúc.
- **Dòng 3 và cột A** (nền xám): mã để add-in nhận ra cột và dòng. Đừng xóa.

<a id="buoc-2"></a>
## Bước 2. Thêm một công việc

**Làm gì:** kích phải vào số dòng **16** → **Insert** để chèn một dòng trống, rồi gõ:

| Ô | Gõ |
|---|---|
| `E16` | `Rào chắn, điện nước tạm` |
| `F16` | `14` |
| `G16` | `12/05/2023` |
| `H16` | `=G16+F16-1` |

Cột B để trống, vì đây là công việc chứ không phải dòng tổng.

**Phải thấy:** dòng mới đã có đủ ngày nhưng **chưa có thanh**. Dòng tổng I ngay phía trên vẫn ghi 30 ngày, tức là chưa tính việc mới.

![Dòng công việc mới, chưa có thanh](HinhTienDo/32_B2_ThemViec.png)

<a id="buoc-3"></a>
## Bước 3. Tính ngày cho dòng tổng

**Làm gì:** bấm **Tiến độ** để mở form, chọn trang **Tạo tiến độ**, bấm **Tạo MIN, MAX** (nút ①). Form báo đã tạo hàm, bấm **OK**.

**Phải thấy:** dòng I đổi từ 30 ngày thành **44 ngày**, kết thúc `25/05/2023`.

![Dòng tổng đã tính cả việc mới](HinhTienDo/37_B3_MinMax.png)

**Nếu không thấy:** cột B của dòng I phải có số `2`, cột B của dòng việc mới phải trống.

<a id="buoc-4"></a>
## Bước 4. Tạo dòng năm, tháng, tuần, ngày

**Làm gì:** vẫn ở trang **Tạo tiến độ**:

1. Ô **Ngày/Tháng/Năm**: ngày của cột biểu đồ đầu tiên. Ví dụ này để `1/4/2023`.
2. Ô **Chênh ngày các cột**: mỗi cột biểu đồ cách nhau mấy ngày. Ví dụ này để `14`.
3. Bấm **Tạo tiêu đề thời gian và định dạng các biểu đồ** (nút ②).

**Phải thấy:** 4 dòng năm, tháng, tuần, ngày phía trên vùng biểu đồ (dòng 8 đến 11).

<a id="buoc-5"></a>
## Bước 5. Vẽ thanh công việc

**Làm gì:** bấm **Công việc thực hiện** (nút ③).

**Phải thấy:** dòng 16 có thanh, thanh của dòng I dài thêm.

![Việc mới đã có thanh](HinhTienDo/38_B5_Thanh.png)

**Nếu không thấy:** ngày ở cột G, H là chữ chứ không phải ngày thật (ngày thật nằm sát bên phải ô). Gõ lại `ngày/tháng/năm`.

<a id="buoc-6"></a>
## Bước 6. Vẽ các biểu đồ có sẵn

Bên phải biểu đồ có 3 cột số liệu, không in ra:

| Cột | Bạn nhập | Đơn vị |
|---|---|---|
| `DA` Nhân công | Số người dùng **mỗi ngày** | người/ngày |
| `DB` Ca máy | Số ca máy dùng **mỗi ngày** | ca/ngày |
| `DC` Nguồn vốn | **Tổng** vốn của cả công việc | triệu đồng |

**Làm gì:**

1. Việc mới dùng 6 người mỗi ngày, vốn 200 triệu: gõ `6` vào ô `DA16`, gõ `200` vào ô `DC16`.
2. Trên form, ô danh sách để **Tất cả**, bấm **Vẽ biểu đồ** (nút ④).

**Phải thấy:** thông báo "Đã vẽ 4 biểu đồ", hai dòng nguồn vốn ghi `tổng biểu đồ 144.000 / 144.000 (khớp)`.

Dưới bảng, dòng ghi số `0` ở cột H là giá trị của từng cột. Ở biểu đồ nhân công, cột ngày 13/05 là `56`, gồm 50 người làm móng và 6 người của việc mới.

![Biểu đồ nhân công](HinhTienDo/39_B6_NhanCong.png)

![Biểu đồ nguồn vốn](HinhTienDo/42_B6_NguonVon.png)

<a id="buoc-7"></a>
## Bước 7. Thêm biểu đồ giải ngân

Mỗi biểu đồ cần đúng 2 thứ: **một cột số liệu** và **một cặp mốc ở cột A** đánh dấu chỗ vẽ.

### 7.1. Tạo cột số liệu

**Làm gì:**

1. Gõ `Giải ngân` vào ô `DD8`, gõ `triệu đồng` vào ô `DD2`.
2. Đang đứng ở cột `DD`, mở form → trang **Gán mã** → chọn `GiaiNgan` trong ô danh sách (①) → bấm **Gán mã** (②).
3. Gõ số giải ngân của từng việc: `DD19` = `12000`, `DD20` = `3000`, `DD21`, `DD22`, `DD23` = `2000`.

**Phải thấy:** ô `DD3` có chữ `GiaiNgan`.

![Trang Gán mã, các nút dùng ở bước 7](HinhTienDo/40_B7_GanMa.png)

![Cột số liệu giải ngân](HinhTienDo/41_B7_CotSoLieu.png)

### 7.2. Chừa chỗ và ghi mốc

**Làm gì:**

1. Cột A có chữ `EndPrint` ở dòng **153**. Chọn dòng **153 đến 170** (18 dòng), kích phải → **Insert**.
2. Bấm vào ô `E154`, trên form bấm nút **T_GiaiNgan** (③).
3. Bấm vào ô `E169`, trên form bấm nút **E_GiaiNgan** (④).

**Phải thấy:** ô `A154` ghi `T_GiaiNgan`, ô `A169` ghi `E_GiaiNgan`.

Chữ `T_` nghĩa là số trong cột là **tổng** của cả công việc, add-in chia đều theo ngày. Nhân công dùng `S_` vì số trong cột là mức **mỗi ngày**. Muốn đường cộng dồn thì dùng `L_`. Xem [bảng so sánh](#bieu-do-tuy-chon).

### 7.3. Vẽ

**Làm gì:** về trang **Tạo tiến độ**, bấm **Tạo tiêu đề thời gian…** (②) để có khung cho biểu đồ mới, rồi bấm **Vẽ biểu đồ** (④).

**Phải thấy:** thông báo "Đã vẽ 5 biểu đồ", dòng cuối ghi `T_GiaiNgan: đã vẽ, tổng biểu đồ 21.000 / 21.000 (khớp)`.

![Biểu đồ giải ngân](HinhTienDo/43_B7_GiaiNgan.png)

**Nếu không thấy:**

- Danh sách không có `T_GiaiNgan`: chữ sau `T_`, `E_` phải giống hệt mã ở dòng 3, hai mốc phải cách nhau trên 6 dòng và nằm dưới dòng `End`.
- Thông báo ghi `LỆCH`: có công việc nằm ngoài khoảng ngày của biểu đồ. Thêm cột hoặc tăng **Chênh ngày các cột**.

<a id="buoc-8"></a>
## Bước 8. Sửa số ngày và xem kết quả

**Làm gì:** đổi ô `F19` (Móng, tầng hầm) từ `90` thành `120`. Không bấm nút nào.

**Phải thấy:** thanh của phần móng dài ra, các tầng phía sau lùi lại, dòng II.1 đổi từ 312 thành **342 ngày**. Biểu đồ nhân công và nguồn vốn cũng đổi theo.

![Đổi một số, cả bảng đổi theo](HinhTienDo/44_B8_DoiNgay.png)

**Vậy là xong.** Các tầng tự lùi vì trong sheet mẫu, ngày bắt đầu của tầng sau là công thức lấy ngày kết thúc của tầng trước.

---

<a id="ap-dung"></a>
## Làm cho công trình của bạn

1. Chèn một sheet mẫu mới, đổi tên sheet tùy ý.
2. Xóa bớt dòng công việc: chọn cả dòng rồi **Delete**. Giữ dòng 13 (tổng tiến độ), giữ vài dòng bên dưới và dòng trống ngay trên `End`. Cần thêm dòng thì chèn vào **giữa** các dòng công việc.
3. Xóa nội dung cũ ở các dòng giữ lại, kể cả cột Cấp, STT, nhân công, ca máy, nguồn vốn. Gõ công việc của bạn. Dòng tổng ghi cấp `2`, `3`…; dòng công việc để trống cột Cấp.
4. Mở form, đặt **ngày bắt đầu** và **chênh ngày**, rồi bấm lần lượt ① ② ③ ④.
5. Bấm **Update sheet** để đặt lại vùng in.

**Chọn chênh ngày:** sheet mẫu có 95 cột biểu đồ, nên số ngày xem được = 95 × chênh ngày.

| Chênh ngày | Xem được khoảng |
|---|---|
| `1` | 3 tháng |
| `7` | 1 năm 10 tháng |
| `14` | 3 năm 7 tháng |

**Khi nào phải bấm lại nút?**

| Bạn vừa làm | Bấm lại |
|---|---|
| Sửa ngày, số ngày, số nhân công, số vốn | Không cần |
| Thêm công việc | ① rồi ③ và ④ |
| Đổi ngày bắt đầu biểu đồ, đổi chênh ngày | ② rồi ③ và ④ |
| Thêm biểu đồ mới | ② rồi ④ |

---

# Tra cứu

<a id="cau-truc"></a>
## 1. Cấu trúc sheet tiến độ

Sheet tiến độ theo quy ước chung của add-in: **3 dòng mã ở đầu** và **cột đầu mục** (cột ngoài cùng bên trái, dòng 1–3 ghi `TenSheet` / `TieuDe` / `KyHieu`). Form tìm mọi cột, mọi vùng theo **mã**, không theo vị trí — chèn, xóa, đổi chỗ cột thoải mái miễn giữ mã.

![Phần trên sheet tiến độ](HinhTienDo/30_TienDo_CauTruc.png)

| Số | Vùng | Nội dung |
|---|---|---|
| ① | **Cột đầu mục** | Mã dòng: `Start`, `Title`, `Filter`, `End`, … (bảng 1.2) |
| ② | **Dòng 3** | Mã cột: `PhanCap`, `TenCV`, `BatDau`, … (bảng 1.1) |
| ③ | **Tiêu đề thời gian** | 4 dòng ngay trên dòng dữ liệu đầu: năm, tháng, tuần, ngày. Nút **Tạo tiêu đề** ghi các dòng này |
| ④ | **Vùng bảng tính** | STT, tên công việc, số ngày, bắt đầu, kết thúc |
| ⑤ | **Vùng biểu đồ** | Từ cột `SBieuDo` đến cột `EBieuDo`, mỗi cột là 1 mốc thời gian |

### 1.1. Mã cột (dòng 3)

Mã **in đậm** là bắt buộc (form tô xanh trên trang Gán mã).

| Mã | Cột | Ghi chú |
|---|---|---|
| **`PhanCap`** | Cấp | Số `1`, `2`, `3`… ở dòng tổng; dòng công việc để trống. Dùng cho Tạo MIN, MAX và tô màu theo cấp |
| `Start` | Cột đầu bảng | Cột bắt đầu vùng bảng tính (để tô màu, kẻ viền) |
| **`TenCV`** | Tên công việc | |
| **`SoNgay`** | Số ngày | Tạo MIN, MAX ghi `= Kết thúc − Bắt đầu + 1` ở dòng tổng |
| **`BatDau`**, **`KetThuc`** | Ngày bắt đầu / kết thúc **thực hiện** | Thanh chính của biểu đồ |
| `BatDau0`, `KetThuc0`, `SoNgay0` | Ngày **kế hoạch** | Chỉ cần khi vẽ **Công việc kế hoạch** (thanh nền để so sớm / muộn) |
| **`SBieuDo`**, **`EBieuDo`** | Cột đầu / cột cuối vùng biểu đồ | Muốn kéo dài thời gian: chèn thêm cột vào giữa, giữ 2 mã ở 2 đầu |
| **`EndPrint`** | Cột ngay sau cột in cuối | Các cột sau đó (nhân công, ca máy, kế hoạch…) không in |
| `NhanCong`, `CaMay` | Số nhân công / số ca máy **mỗi ngày** của công việc (ô chỉ ghi số). Không vào nhật ký; muốn ghi nhân lực vào nhật ký dùng cột `NhanLuc` — xem [Nhật ký mục 6.6](HuongDanNhatKy.md#66-nhân-lực-cột-nhanluc) | Chỉ cần khi vẽ biểu đồ nhân công / ca máy |
| `NguonVon`, `SanLuong`, `GiaiNgan` | **Tổng** vốn / sản lượng / giải ngân của công việc | Chỉ cần khi vẽ biểu đồ tương ứng, xem [mục 3.1](#bieu-do-tuy-chon) |

### 1.2. Mã dòng (cột đầu mục)

| Mã | Dòng | Ghi chú |
|---|---|---|
| **`Title`** | Dòng đầu tiêu đề bảng | |
| **`Filter`** | Dòng cuối tiêu đề (đặt nút lọc) | Dữ liệu công việc bắt đầu **ngay sau** dòng này (không có Filter thì sau `Start`) |
| **`End`** | Dòng ngay sau công việc cuối | Phải có ít nhất 1 dòng công việc giữa Filter và End |
| **`EndPrint`** | Dòng ngay sau dòng in cuối | |
| `S_<mã>` / `T_<mã>` / `L_<mã>` … `E_<mã>` | Vùng biểu đồ nhân công, ca máy, nguồn vốn… | Cách nhau > 6 dòng; số dòng = số bậc trục đứng. Xem [mục 3.1](#bieu-do-tuy-chon) |
| `S-Nghi` … `E-Nghi` | Danh sách ngày lễ, ngày nghỉ | Ngày ghi ở **chính cột Bắt đầu / Kết thúc** (vùng ⑤ hình dưới) |

![Phần dưới sheet: 4 biểu đồ và ngày nghỉ](HinhTienDo/31_TienDo_CauTruc2.png)

| Số | Vùng | Nội dung |
|---|---|---|
| ① | `S_NhanCong` … `E_NhanCong` | Biểu đồ nhân công: trục đứng tự chia theo giá trị lớn nhất; dòng `0` là tổng nhân công từng cột thời gian |
| ② | `S_CaMay` … `E_CaMay` | Biểu đồ ca máy, cùng cách |
| ③ | `T_NguonVon` … `E_NguonVon` | Biểu đồ nguồn vốn: vốn của từng cột thời gian |
| ④ | `L_NguonVon` … `E_NguonVon` | Nguồn vốn lũy kế: cộng dồn từ đầu, dùng chung cột số liệu với biểu đồ ③ |
| ⑤ | `S-Nghi` … `E-Nghi` | Tên ngày lễ, số ngày, từ ngày, đến ngày — dùng để tô màu cột ngày nghỉ ([mục 4](#thiet-lap)) |

---

<a id="gan-ma"></a>
## 2. Trang Gán mã

Dùng khi tự lập sheet tiến độ hoặc sửa sheet có sẵn: **chọn 1 ô bất kỳ** trong cột (hoặc dòng) cần gán → bấm nút mã.

![Trang Gán mã](HinhTienDo/33_Form_GanMa.png)

- Khung **Nhập mã cột vào dòng 3**: ghi mã vào dòng 3 tại cột của ô đang chọn.
- Khung **Nhập mã dòng vào cột A**: ghi mã vào cột đầu mục tại dòng của ô đang chọn.
- **Mã chữ xanh là bắt buộc** để tạo bảng tiến độ; mã chữ đen chỉ cần cho phần tương ứng (kế hoạch, nhân công, ca máy, ngày nghỉ).
- Ô đã có mã khác → form hỏi có thay không.
- **Gán Lịch**: mở lịch để chọn ngày điền vào ô đang chọn.
- **Xem sheet mẫu**: chèn sheet `TienDo.CBT` vào file đang mở để tham khảo.

---

<a id="tao-tien-do"></a>
## 3. Trang Tạo tiến độ: ý nghĩa từng nút

![Trang Tạo tiến độ](HinhTienDo/34_Form_TaoTienDo.png)

Khi mở, form tự đọc sheet: ngày bắt đầu biểu đồ, chênh ngày các cột, cột vùng biểu đồ (`I:CY`), dòng vùng các biểu đồ cột (`85:151`). Sửa mã trên sheet xong thì bấm **Refresh** để form đọc lại.

**Tạo MIN, MAX.** Mọi dòng có số cấp nhận công thức:
- cột Bắt đầu = ngày **nhỏ nhất** (bỏ ô trống) của các dòng con,
- cột Kết thúc = ngày **lớn nhất**,
- cột Số ngày = Kết thúc − Bắt đầu + 1.

Phạm vi dòng con giống form Tạo hàm: dòng cấp *k* lấy các dòng bên dưới tới dòng kế tiếp có cấp ≤ *k*. Có cột kế hoạch (`BatDau0`, `KetThuc0`, `SoNgay0`) thì làm luôn cho các cột đó. Xong form báo các cột đã tạo hàm.

**Tạo tiêu đề thời gian.** Khung **Ngày bắt đầu vẽ biểu đồ**:

| Ô | Ý nghĩa |
|---|---|
| Ngày/Tháng/Năm | Ngày của cột biểu đồ đầu tiên, gõ dạng `1/4/2023` |
| Chênh ngày các cột | `1` = mỗi cột 1 ngày, `7` = mỗi cột 1 tuần, `14` = 2 tuần… |
| Năm / Tháng / Tuần / Ngày (khung Nội dung text) | Chữ ghi kèm trước số ở dòng tiêu đề tương ứng, vd Tuần = `W` → `W13`, `W15`… |

Bấm **Tạo tiêu đề thời gian và định dạng các biểu đồ**: ghi 4 dòng năm / tháng / tuần / ngày, gộp ô cùng năm / cùng tháng, định dạng vùng biểu đồ công việc, nhân công, ca máy theo bảng màu ở trang Thiết lập.

**Vẽ biểu đồ** (khung **Tạo hàm các biểu đồ**):

| Nút | Vẽ gì | Cần mã |
|---|---|---|
| **Công việc thực hiện** | Thanh ngang trong vùng `SBieuDo`–`EBieuDo` theo cột Bắt đầu / Kết thúc. Màu thanh theo cấp (cột **Chữ** của vùng vẽ biểu đồ, trang Thiết lập) | `BatDau`, `KetThuc` |
| **Công việc kế hoạch** | Tô nền (màu + kiểu vân **Màu nền biểu đồ gốc**) theo cột kế hoạch, nằm sau thanh thực hiện | `BatDau0`, `KetThuc0` |
| **Vẽ biểu đồ** (chọn trong ô danh sách phía trên) | Biểu đồ cột nhân công, ca máy, nguồn vốn, sản lượng, giải ngân… Xem [mục 3.1](#bieu-do-tuy-chon) | Mã cột + mốc `S_` / `T_` / `L_` … `E_` |

**Co giãn cho vừa trang:**
- **Co giãn biểu đồ công việc** `<<` / `>>`: thu hẹp / giãn rộng các cột vùng biểu đồ (ô **Rộng** là độ rộng hiện tại).
- **Co giãn biểu đồ cột** `/\` / `\/`: giảm / tăng cao các dòng của mọi biểu đồ cột (ô **Cao**).

> Ô **Cột** / **Dòng** trên form: kích đúp để lấy cột / dòng từ vùng đang chọn trên sheet.

<a id="bieu-do-tuy-chon"></a>
### 3.1. Biểu đồ nhân công, ca máy, nguồn vốn, sản lượng, giải ngân…

Lần đầu làm thì xem ví dụ từng thao tác ở [Bước 7](#buoc-7). Phần này là quy tắc đầy đủ.

Mọi biểu đồ cột dùng chung một cách khai báo: **một cột số liệu** và **một cặp mốc** ở cột đầu mục.

1. **Cột số liệu**: dòng 3 ghi mã. Mã hay dùng: `NhanCong`, `CaMay`, `NguonVon`, `SanLuong`, `GiaiNgan`. Tự đặt mã khác cũng được, không dấu, không khoảng trắng (vd `MayDao`). Dòng 2 ghi **đơn vị của số nhập trong cột** (`triệu đồng`). Tên biểu đồ lấy từ ô tiêu đề bảng của cột (dòng `Title`).
2. **Cột đầu mục**, bên dưới dòng `End`: ghi mốc đầu, cách xuống trên 6 dòng ghi mốc cuối `E_<mã>`. Ví dụ `S_NhanCong` … `E_NhanCong`, `T_NguonVon` … `E_NguonVon`.
3. Trang **Tạo tiến độ**: bấm **Tạo tiêu đề thời gian**, chọn `Tất cả` hoặc một biểu đồ trong ô danh sách, rồi bấm **Vẽ biểu đồ**. Danh sách tự đọc lại từ sheet đang mở mỗi lần sổ xuống. Nút **?** mở trang này.

| Mốc đầu | Số trong cột là | Biểu đồ hiện | Hay dùng cho |
|---|---|---|---|
| `S_<mã>` (Start) | Mức **mỗi ngày** | Mức đang dùng tại ngày của từng cột thời gian | `NhanCong`, `CaMay`, từng loại máy |
| `T_<mã>` (Tổng) | **Tổng** của công việc | Tổng chia đều theo ngày, cộng theo từng cột thời gian | `NguonVon`, `SanLuong`, `GiaiNgan` |
| `L_<mã>` (Lũy kế) | **Tổng** của công việc | Cộng dồn từ đầu đến hết cột thời gian đó | `NguonVon`, `SanLuong`, `GiaiNgan` |

- Một cột dùng được cho nhiều biểu đồ: `T_NguonVon` … `E_NguonVon` rồi `L_NguonVon` … `E_NguonVon`.
- **Gán mã nhanh**: trang **Gán mã**, chọn mã trong ô danh sách (hoặc gõ mã khác). Nút **Gán mã** ghi vào dòng 3 của cột đang chọn; các nút `S_`, `T_`, `L_`, `E_` ghi mốc vào cột đầu mục tại dòng đang chọn.
- **Đơn vị**: chữ ở dòng 2 chỉ ghi kèm lên biểu đồ, add-in không quy đổi. Biểu đồ hiện đúng số trong cột.
- **Trục đứng** hiện số lẻ theo định dạng của cột nhập liệu (cột ca máy `0,00` thì trục `0,00`; cột tiền tròn số thì trục tròn số).
- **Dòng cha** có công thức cộng dòng con thì không bị cộng hai lần (theo cột `PhanCap`).
- Vẽ xong, form báo tổng biểu đồ so với tổng cột, các dòng thiếu ngày và các mốc bị bỏ qua.
- Đổi ngày, đổi giá trị: biểu đồ tự tính lại. Thêm mốc, đổi chữ đơn vị, đổi định dạng cột hoặc thêm cấp: bấm vẽ lại.
- Không dùng các mã dành riêng `Nghi`, `Const`. Vùng từ mốc đầu đến mốc cuối không được có ô gộp.

> Sheet làm theo mẫu cũ dùng `S-NC` / `E-NC`, `S-CM` / `E-CM`: đổi thành `S_NhanCong` / `E_NhanCong`, `S_CaMay` / `E_CaMay` rồi vẽ lại.

---

<a id="thiet-lap"></a>
## 4. Trang Thiết lập: màu, viền, cỡ chữ

![Trang Thiết lập](HinhTienDo/35_Form_ThietLap.png)

| Phần | Cách dùng |
|---|---|
| **Dòng đầu / Dòng cuối / Cột P.Cấp** | Vùng dòng và cột cấp sẽ định dạng (form tự điền; kích đúp để lấy từ vùng đang chọn) |
| **Phân cấp** | Chọn cấp cần định dạng (chọn nhiều được). **Không chọn cấp = chọn mọi cấp** |
| **Bảng màu theo cấp** | Mỗi hàng là 1 cấp (hàng cuối = dòng không có cấp): **Nền** / **Chữ** của vùng bảng tính, **Chữ** / **Cỡ** của vùng vẽ biểu đồ (màu chữ vùng vẽ chính là màu thanh). Kích đúp ô màu để chọn màu |
| **Màu cột ngày biểu đồ** | Màu nền cột biểu đồ theo thứ (CN, T2…T7) và **Lễ** (ngày trong vùng `S-Nghi`–`E-Nghi`). Bật bằng ô **Hiện màu cột biểu đồ** |
| **Màu nền biểu đồ gốc** | Màu và kiểu vân của thanh **kế hoạch** |
| **Cột bảng tính** | Các cột vùng bảng tính sẽ định dạng, dạng `D:H` |
| **Màu nền / Màu chữ / Kẻ viền** | Tô nền, đặt màu chữ, kẻ viền vùng bảng tính theo cấp đã chọn. Nút **0** bên trái từng nút: bỏ màu nền / đưa chữ về đen / xóa viền |
| **Màu, cỡ vẽ biểu đồ** | Tô màu, đặt cỡ chữ cho vùng biểu đồ công việc, nhân công, ca máy theo bảng màu |
| **Lưu màu** | Lưu bảng màu hiện tại cho các lần sau |
| **Lấy lại thông tin sheet** | Đọc lại dòng đầu / cuối, cột cấp, danh sách cấp |

> Màu cột ngày lấy theo **ngày của cột**: với chênh ngày 7 hoặc 14 mỗi cột đại diện nhiều ngày, nên màu theo thứ / ngày lễ chỉ có nghĩa khi **chênh ngày = 1**.

---

<a id="loi"></a>
## 5. Lưu ý và lỗi thường gặp

- **Lưu file dạng `.xlsx` / `.xlsm` trước khi bấm "Công việc kế hoạch".** File `.xls` (hoặc vừa Save As từ `.xls` mà chưa đóng mở lại — tiêu đề cửa sổ còn chữ *Compatibility Mode*) không chứa được công thức tô màu kế hoạch: add-in báo "File đang ở dạng .xls (Compatibility Mode)…" và không tô màu (add-in bản trước báo lỗi *Run-time error '5'*). Save As `.xlsx` / `.xlsm`, đóng và mở lại file rồi bấm lại. Các nút khác vẫn chạy với `.xls`.
- **"Sheet khong co dong cong viec"**: dòng `End` nằm ngay sau `Filter` / `Start` — chèn ít nhất 1 dòng công việc ở giữa.
- **"Hay kiem tra cac ma tai dong 3"**: thiếu mã bắt buộc (form liệt kê mã thiếu). Gán ở trang **Gán mã** rồi bấm **Refresh**.
- **"Ngay bat dau ve bieu do khong hop le"**: ô Ngày/Tháng/Năm trống hoặc sai dạng — gõ `ngày/tháng/năm`, vd `1/4/2023`.
- **Mốc đầu và mốc cuối của biểu đồ phải cách nhau > 6 dòng**, vd `S_NhanCong` và `E_NhanCong`.
- Thanh không hiện ở một số tháng: vùng biểu đồ ngắn hơn thời gian thi công — chèn thêm cột trước cột `EBieuDo`, rồi **Tạo tiêu đề** và vẽ lại.
- Ngày trong sheet phải là **ngày thật** của Excel (căn phải), không phải chữ.
- Sau khi đổi màu ở trang Thiết lập, bấm **Màu, cỡ vẽ biểu đồ** (vùng biểu đồ) hoặc **Màu nền / Màu chữ** (vùng bảng tính) để áp vào sheet; **Lưu màu** để giữ cho lần sau.

</div>
