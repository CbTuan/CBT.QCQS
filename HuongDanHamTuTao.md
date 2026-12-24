<div lang="vi">

# Hướng dẫn hàm tự tạo (TT…)

> **Chữ trên trang bị đổi lạ** (vd "bản in" thành "bản trong")? Trình duyệt đang **tự dịch** trang: bấm biểu tượng dịch ở thanh địa chỉ → **Hiện bản gốc**, chọn **Không bao giờ dịch trang web này**, rồi tải lại trang (`Ctrl + F5`).

> Nút mở trang này: tab **CBT.QCQS → nhóm Hồ sơ KCS → Công cụ KCS → Hướng dẫn hàm tự tạo**.
> Gán hàm bằng form (chọn hàm, kích đúp lấy ô / vùng, xem trước kết quả): **Công cụ KCS → Gán hàm tự tạo** — xem [Form Gán hàm tự tạo](#form-gán-hàm-tự-tạo).
> Các hướng dẫn khác: [Mục lục hướng dẫn](MucLucHuongDan.md).

---

## Mục lục

- [Form Gán hàm tự tạo](#form-gán-hàm-tự-tạo)
- [Danh sách hàm](#danh-sách-hàm)
- [1. Hàm tự tạo là gì](#1-hàm-tự-tạo-là-gì)
- [2. Nút Update link hàm tự tạo và tên hàm cũ](#2-nút-update-link-hàm-tự-tạo-và-tên-hàm-cũ)
- [3. Ngày, giờ, chữ trống](#3-ngày-giờ-chữ-trống)
- [4. Nối chữ](#4-nối-chữ)
- [5. Gộp và tách danh sách](#5-gộp-và-tách-danh-sách)
- [6. Tách chữ, tính khối lượng từ diễn giải](#6-tách-chữ-tính-khối-lượng-từ-diễn-giải)
- [7. Nhật ký và máy thi công](#7-nhật-ký-và-máy-thi-công)
- [8. Hàm khác](#8-hàm-khác)
- [9. Lỗi thường gặp](#9-lỗi-thường-gặp)

---

## Form Gán hàm tự tạo

Nút **CBT.QCQS → Hồ sơ KCS → Công cụ KCS → Gán hàm tự tạo**. Form để mở trong lúc làm việc trên sheet (vẫn chọn ô được).

![Form Gán hàm tự tạo](HinhHamTuTao/07_FormGanHam.png)

**Hai việc tách riêng:**

| Việc | Cách làm |
|---|---|
| **Ô ghi** (ghi vào đâu) | Ô đang chọn lúc mở form. Đổi: chọn ô trên Excel rồi **kích đúp ô Ghi vào**. Chưa chọn hàm thì form lấy luôn hàm của ô đó; đã chọn hàm thì giữ nguyên hàm và tham số |
| **Lấy hàm** (lấy từ ô nào) | Ô **Hàm trong ô** tự liệt kê các hàm `TT…` của ô đang chọn trên Excel mỗi khi rê chuột vào form (sheet / file bất kỳ). **Chọn một hàm** trong danh sách (hoặc bấm **Lấy**) để nạp hàm đó và tham số của nó. Ô ghi không đổi |

- Mở form khi ô đang chọn có hàm: form nạp luôn hàm đầu tiên của ô, nút **Ghi** thành **Sửa**.
- Lấy hàm từ sheet khác với ô ghi: địa chỉ tự thêm tên sheet nguồn (vd `Sheet1!B3`) để hàm vẫn trỏ đúng dữ liệu cũ.

**Điền tham số:**
- Chọn ô / vùng trên Excel rồi **kích đúp** vào ô tham số → lấy địa chỉ (chọn ô gộp → lấy ô đầu).
- Cố định địa chỉ: bấm vào ô tham số cần đổi (nhãn tô **vàng**), rồi bấm nút **`$Hàng`** (`E$3`), **`$Cột`** (`$E3`) hoặc **`$Cả 2`** (`$E$3`) dưới danh sách hàm. Bấm lại đúng nút đó để bỏ `$`. Nút đổi mọi địa chỉ trong ô tham số (cả vùng `B3:C6`).
- Ô chữ (ký tự nối, đầu dòng, địa danh…): gõ chữ, **không cần nháy kép**; hoặc chọn gợi ý ở mũi tên xổ xuống.
- Gõ `=` ở đầu để nhập biểu thức, vd `=CHAR(10)` (xuống dòng), `=ROW()-10`.
- Tham số có dấu **`*`** là bắt buộc. Rê chuột vào ô tham số: dòng dưới cùng giải thích tham số đó.

Ô bên cạnh **Ghi vào** hiện **lời gọi hàm** (không có dấu `=`), ô **Kết quả** tính thử ngay trên sheet, giống kết quả khi ghi (kể cả tham số dùng `ROW()` / `COLUMN()`: tính theo ô ghi đầu tiên).

| Nút | Tác dụng |
|---|---|
| **Ghi** | Ghi `=Hàm(...)` vào ô / vùng ghi (hỏi trước khi ghi đè). Chọn nhiều ô (kể cả nhiều ô gộp) → ghi cho tất cả, địa chỉ tương đối tự chạy theo từng ô như khi copy. File chưa có hàm tự tạo thì tự chép vào |
| **Sửa** | Nút Ghi đổi thành Sửa khi ô ghi chính là ô đang lấy hàm: chỉ thay **đúng hàm đang chọn** trong công thức, phần còn lại giữ nguyên. Vd sửa `TTDateLong` trong `="Bắt đầu: "&TTTime(B4;10)&TTDateLong(B3;10)` |
| **Ghi nối &** | Nối `&Hàm(...)` vào **cuối** công thức đang có của ô ghi (1 ô). Ô đang là chữ thường thì chữ đó được giữ: `Ngày` → `="Ngày"&TTDateShort(B3)` |
| **Hoàn tác** | Trả lại các ô của lần Ghi / Sửa / Ghi nối gần nhất (Excel không tự hoàn tác được thao tác của form) |
| **Copy** | Chép lời gọi hàm, dán vào thanh công thức khi soạn ô nối nhiều hàm, vd `="Kết thúc: "&TTTime(AI27;10)&TTDateLong(AI28;10)` |
| **?** | Mở trang này đúng dòng hướng dẫn của hàm đang chọn |

- Hàm cho kết quả nhiều dòng (`TTListTach1`, `TTXuongDongText`) → form tự bật Wrap Text cho ô ghi.
- Không ghi được (ô ghi thuộc file add-in, thiếu tham số bắt buộc, sheet khóa…) → hộp thông báo nêu lý do.
- Kết quả báo `#NAME?` khi file chưa có hàm tự tạo: bấm **Ghi** là tự chép (cần bật Trust access, mục 1).

---

## Danh sách hàm

Bấm tên hàm để tới dòng hướng dẫn của hàm đó. Đọc xong bấm **↑ Về Danh sách hàm** ở cuối mỗi mục, hoặc nút Back của trình duyệt (`Alt + ←`), để quay lại đây.

| Nhóm | Hàm |
|---|---|
| [Ngày, giờ, chữ trống](#3-ngày-giờ-chữ-trống) | [TTDateLong](#ttdatelong) · [TTDateLong2](#ttdatelong2) · [TTDateShort](#ttdateshort) · [TTTime](#tttime) · [TTText](#tttext) · [TTTachSo](#tttachso) |
| [Nối chữ](#4-nối-chữ) | [TTNoiText](#ttnoitext) · [TTNoiText2](#ttnoitext2) · [TTNoiText3](#ttnoitext3) · [TTXuongDongText](#ttxuongdongtext) |
| [Gộp và tách danh sách](#5-gộp-và-tách-danh-sách) | [TTListGop](#ttlistgop) · [TTListTach](#ttlisttach) · [TTListTach1](#ttlisttach1) |
| [Tách chữ, khối lượng](#6-tách-chữ-tính-khối-lượng-từ-diễn-giải) | [TTTachText](#tttachtext) · [TTHKL](#tthkl) |
| [Nhật ký, máy thi công](#7-nhật-ký-và-máy-thi-công) | [TTListGhiNhatKy](#ttlistghinhatky) · [TTListNhatKy1](#ttlistnhatky1) · [TTListNhatKy](#ttlistnhatky) · [TTListGopMay](#ttlistgopmay) · [TTMayThiCong](#ttmaythicong) |
| [Hàm khác](#8-hàm-khác) | [TTSTC](#ttstc) · [TTCaoDong](#ttcaodong) · [TTGiaoCua](#ttgiaocua) · [TTnoisuy1chieu](#ttnoisuy1chieu) · [TTnstt](#ttnstt) · [TTNSTT2](#ttnstt2) · [TTNgayLV](#ttngaylv) · [TTNgayPYC](#ttngaypyc) · [TTsmall_kata](#ttsmall_kata) · [TTtra_bang_kl](#tttra_bang_kl) · [TTCeTableF4](#ttcetablef4) · [TTze](#ttze) |

---

## 1. Hàm tự tạo là gì

Hàm tự tạo là các hàm Excel do add-in viết thêm, tên đều bắt đầu bằng **`TT`** (`TTListGop`, `TTDateLong`…). Dùng như hàm có sẵn: gõ `=TTDateLong(B3;10)` vào ô, hoặc dùng form **Gán hàm tự tạo** ([Form Gán hàm tự tạo](#form-gán-hàm-tự-tạo)) để khỏi nhớ tham số.

- Hàm **không nằm trong add-in** mà được chép vào chính file của bạn (module `ModuleHamTuTao`). Nhờ vậy, khi gửi file cho người không cài add-in, công thức vẫn tính được.
- Add-in tự chép hàm vào file khi bạn bấm **Update sheet** hoặc **Update link hàm tự tạo**.
- File phải lưu dạng **`.xlsm`** hoặc **`.xls`** thì hàm mới được giữ lại. File `.xlsx` không chứa được macro: lưu xong, mở lại sẽ báo `#NAME?`.
- Excel cần bật quyền **File → Options → Trust Center → Trust Center Settings → Macro Settings → Trust access to the VBA project object model** để add-in chép được hàm. Chỉ cần bật 1 lần trên mỗi máy.
- Dấu ngăn cách tham số theo cài đặt Windows. Máy tiếng Việt dùng dấu `;` (như các ví dụ trong trang này), máy tiếng Anh dùng dấu `,`.

---

## 2. Nút Update link hàm tự tạo và tên hàm cũ

Nút **Update link hàm tự tạo** (tab **CBT.QCQS → Hồ sơ KCS → Công cụ KCS**) sửa các công thức dùng hàm tự tạo trong file đang mở:

1. Xóa phần đường dẫn tới file add-in cũ đứng trước tên hàm, ví dụ `='C:\...\AddinQSQCCBT2025.06.xlam'!TTTime(A1)` thành `=TTTime(A1)`.
2. Chép bộ hàm mới nhất vào file.
3. **Đổi tên hàm cũ sang tên `TT`**. Từ tháng 12/2026 mọi hàm tự tạo đều có tiền tố `TT`, các tên cũ được bỏ.

Bấm nút khi: mở file cũ thấy `#NAME?` hoặc hỏi cập nhật liên kết; nhận file từ máy khác; vừa cập nhật add-in. Xong thì **lưu file**.

**Bảng tên cũ → tên mới** (nút tự đổi, bạn không phải sửa tay):

| Tên cũ | Tên mới | Tên cũ | Tên mới |
|---|---|---|---|
| `ListGop` | `TTListGop` | `NoiText` | `TTNoiText` |
| `ListTach` | `TTListTach` | `NoiText2` | `TTNoiText2` |
| `ListNhatKy` | `TTListNhatKy` | `NoiText3` | `TTNoiText3` |
| `ListGopMay` | `TTListGopMay` | `XuongDongText` | `TTXuongDongText` |
| `HTach` | `TTTachText` | `CaoDong` | `TTCaoDong` |
| `HKL` | `TTHKL` | `STC` | `TTSTC` |
| `DanhMucText` | `TTText` | `TachSo` | `TTTachSo` |
| `DanhMucTime` | `TTTime` | `NgayPYC` | `TTNgayPYC` |
| `DanhMucDate` | `TTDateLong` | `DanhMucDate2` | `TTDateShort` |
| `noisuy1chieu` | `TTnoisuy1chieu` | `nstt` / `NSTT2` | `TTnstt` / `TTNSTT2` |
| `small_kata` / `tra_bang_kl` | `TTsmall_kata` / `TTtra_bang_kl` | `CeTableF4` / `ze` | `TTCeTableF4` / `TTze` |

Ba hàm cũ cho kết quả hơi khác sau khi đổi:
- `DanhMucDate` → `TTDateLong`: ngày, tháng có 2 chữ số (`05` thay vì `5`).
- `DanhMucDate2` → `TTDateShort`: kết quả là chữ dạng `dd/mm/yyyy`.
- `TachSo` → `TTTachSo`: hàm cũ bị lỗi luôn ra rỗng, nay ra đúng số.

Nếu hộp báo "Không chép được ModuleHamTuTao" thì bật quyền Trust access (mục 1) rồi bấm lại. Khi chưa chép được hàm, nút **không đổi tên** công thức để tránh lỗi `#NAME?`.

---

## 3. Ngày, giờ, chữ trống

Dùng để ghi ngày, giờ vào biên bản. Ô dữ liệu còn trống thì in ra dòng chấm để điền tay.

![Ví dụ hàm ngày, giờ, chữ](HinhHamTuTao/01_NgayGio.png)

| Hàm | Tác dụng |
|---|---|
| <a id="ttdatelong"></a>`TTDateLong(Ngày; Số chấm)` | `, ngày 05 tháng 12 năm 2026`. Ngày trống → `, ngày.....tháng ..... năm .....` (mỗi chỗ trống *Số chấm* dấu chấm) |
| <a id="ttdatelong2"></a>`TTDateLong2(Ngày; Số chấm; Địa danh)` | `Bà Rịa, ngày 05 tháng 12 năm 2026`. Không ghi địa danh → `Ngày 05 tháng 12 năm 2026` |
| <a id="ttdateshort"></a>`TTDateShort(Ngày; Số chấm)` | `05/12/2026` (dạng chữ). Ngày trống → dòng chấm |
| <a id="tttime"></a>`TTTime(Giờ; Số chấm)` | Ô ghi `1430`, `14h30`, `14:30` → `14 giờ 30 phút`. Trống → `.....giờ.....phút` |
| <a id="tttext"></a>`TTText(Ô; Số chấm)` | Ô có nội dung → giữ nguyên; trống hoặc 0 → dòng chấm |
| <a id="tttachso"></a>`TTTachSo(Ô)` | Lấy các chữ số trong ô ghép thành số: `Cọc C25a` → `25` |

- Ngày phải là ngày thật của Excel (gõ `05/12/2026`), từ năm 1981 trở đi.
- *Số chấm* bỏ trống = không in dòng chấm (ô trống thì kết quả rỗng).

[↑ Về Danh sách hàm](#danh-sách-hàm)

---

## 4. Nối chữ

![Ví dụ hàm nối chữ](HinhHamTuTao/02_NoiChu.png)

| Hàm | Tác dụng |
|---|---|
| <a id="ttnoitext"></a>`TTNoiText(Vùng; Ký tự nối)` | Nối các ô có nội dung trong vùng (trái → phải, trên → dưới), bỏ ô trống |
| <a id="ttnoitext2"></a>`TTNoiText2(Vùng; Ký tự nối)` | Như `TTNoiText` nhưng **bỏ nội dung trùng** |
| <a id="ttnoitext3"></a>`TTNoiText3(Vùng tên; Vùng đơn vị; Vùng số lượng; Ký tự nối; Ký tự tách)` | Ghép *tên + số lượng + đơn vị* của từng cột / dòng, rồi nối lại. Số lượng trống hoặc 0 → bỏ; số lượng `x` → chỉ ghi tên. Chữ đầu viết hoa |
| <a id="ttxuongdongtext"></a>`TTXuongDongText(Chữ; Ký tự tách; Ký tự đầu dòng)` | Thay mỗi *Ký tự tách* bằng xuống dòng và thêm ký tự đầu dòng (vd `- `) |

`TTNoiText3` hay dùng cho dòng "Vật liệu sử dụng" của nhật ký: 3 vùng phải cùng kích thước (cùng số ô).

Ô kết quả có xuống dòng phải bật **Wrap Text**, rồi bấm **Cao dòng** để dòng giãn đủ chữ (xem [Cao dòng và ô Hệ số](HuongDanCaoDong.md)).

[↑ Về Danh sách hàm](#danh-sách-hàm)

---

## 5. Gộp và tách danh sách

`TTListGop` gói cả một bảng vào **1 ô**; `TTListTach` / `TTListTach1` lấy lại từng phần. Cách này dùng để chuyển danh sách giữa các sheet (danh mục → biên bản, nhật ký → sheet in) chỉ bằng 1 ô.

![Ví dụ gộp và tách danh sách](HinhHamTuTao/03_GopTach.png)

| Hàm | Tác dụng |
|---|---|
| <a id="ttlistgop"></a>`TTListGop(Vùng; Bỏ hàng rỗng)` | Gộp cả vùng thành 1 chuỗi. *Bỏ hàng rỗng* = 1 → bỏ hàng trống hoàn toàn |
| <a id="ttlisttach"></a>`TTListTach(Ô gộp; Hàng; Cột)` | Lấy **1 giá trị** ở hàng, cột chỉ định của bảng đã gộp. Không có → rỗng |
| <a id="ttlisttach1"></a>`TTListTach1(Ô gộp; Cột; Bỏ hàng rỗng; Ký tự đầu dòng)` | Lấy **cả cột** của bảng đã gộp, mỗi hàng thành **1 dòng trong cùng 1 ô** |

**`TTListTach1`** (mới, 12/2026). Không có tham số hàng vì lấy tất cả các hàng:

| Tham số | Bắt buộc | Ý nghĩa |
|---|---|---|
| Ô gộp | có | Ô chứa kết quả `TTListGop` |
| Cột | không, mặc định 1 | Cột cần lấy. Lớn hơn số cột của bảng → kết quả rỗng |
| Bỏ hàng rỗng | không, mặc định 0 | 0 = giữ dòng trống cho hàng rỗng (thứ tự dòng khớp bảng gốc); 1 = bỏ |
| Ký tự đầu dòng | không | Thêm vào đầu mỗi dòng, vd `"- "`, `"+ "` |

- Ô dùng `TTListTach1` cần bật **Wrap Text** để thấy xuống dòng; rồi bấm **Cao dòng**.
- Chuỗi gộp có ký hiệu ngăn cách riêng của add-in: không sửa tay ô gộp, chỉ sửa bảng gốc.

[↑ Về Danh sách hàm](#danh-sách-hàm)

---

## 6. Tách chữ, tính khối lượng từ diễn giải

![Ví dụ tách chữ và khối lượng](HinhHamTuTao/04_TachKhoiLuong.png)

| Hàm | Tác dụng |
|---|---|
| <a id="tttachtext"></a>`TTTachText(Chữ; Bắt đầu; Kết thúc)` | Lấy phần chữ nằm **sau** *Bắt đầu* và **trước** *Kết thúc*. Bỏ trống *Kết thúc* → lấy tới hết; bỏ trống *Bắt đầu* → lấy từ đầu |
| <a id="tthkl"></a>`TTHKL(Diễn giải; Bắt đầu; Kết thúc)` | Lấy biểu thức sau *Bắt đầu* rồi **tính ra số**. Không ghi *Kết thúc* → dừng ở dấu `;` `=` `:` đầu tiên. Hiểu `x` là nhân, `:` là chia, dấu phẩy thập phân |

- `TTHKL` báo bằng chữ khi không tính được: "Biểu thức |…| không hợp lệ!", "Ký tự bắt đầu |…| không tìm thấy!".
- Muốn cả cột khối lượng tự tính theo diễn giải, dùng nút **Tính biểu thức** (xem [Tính biểu thức](HuongDanTinhBieuThuc.md)).

[↑ Về Danh sách hàm](#danh-sách-hàm)

---

## 7. Nhật ký và máy thi công

Các hàm này dùng trong bộ sheet nhật ký mẫu (tải bằng **Hỗ trợ → Tải QC/QS Form**); thường không phải gõ tay. Cách lập nhật ký: [Tạo nhật ký thi công](HuongDanNhatKy.md).

| Hàm | Tác dụng |
|---|---|
| <a id="ttlistghinhatky"></a>`TTListGhiNhatKy(Ô nhật ký gộp; Ô phân loại gộp; Hàng; Cột; Ký tự đầu dòng)` | Sắp nội dung nhật ký 1 ngày theo phân loại 1 / 2, ra từng dòng của sheet in. *Cột* 1 = nội dung, 2 = mã dòng. Ô phân loại gộp = `TTListGop` của bảng 4 cột (Mã PL1, Tiêu đề PL1, Mã PL2, Tiêu đề PL2). Cột 1 và cột 2 phải cùng dùng hàm này |
| <a id="ttlistnhatky1"></a>`TTListNhatKy1(Ô nhật ký gộp; Vùng phân loại; Hàng; Cột; Ký tự đầu dòng)` | Như trên, phân loại là vùng 4 cột (cách cũ) |
| <a id="ttlistnhatky"></a>`TTListNhatKy(Ô nhật ký gộp; Phân loại 1; Phân loại 2; Hàng; Cột; Ký tự đầu dòng)` | Như trên, phân loại 1 và 2 là 2 vùng riêng (cách cũ nhất) |
| <a id="ttlistgopmay"></a>`TTListGopMay(Vùng)` | Nối tên máy trong vùng thành 1 dòng, ngăn bằng dấu phẩy, bỏ ô trống |
| <a id="ttmaythicong"></a>`TTMayThiCong(Vùng máy; Vùng bắt đầu; Vùng kết thúc; Ngày)` | Liệt kê máy làm trong *Ngày*: lấy các dòng có Bắt đầu ≤ Ngày ≤ Kết thúc, gộp tên trùng, **cộng số lượng** ghi trong ngoặc, riêng theo từng đơn vị |

![Ví dụ TTMayThiCong](HinhHamTuTao/06_MayThiCong.png)

`TTMayThiCong`: mỗi ô máy ghi nhiều máy ngăn bằng dấu phẩy; `Máy đào 1,25 m3 (2)` = 2 máy. Số lượng có thể kèm đơn vị và nhiều đơn vị nối bằng dấu `+`: `Máy đào (2 ca)` với `Máy đào (1,5 giờ + 1)` cộng thành `Máy đào (02 ca + 1,5 giờ + 01)` (cùng đơn vị thì cộng, không ghi đơn vị là một loại riêng). Dòng chỉ có 1 trong 2 ngày thì coi như bắt đầu = kết thúc. Tên không ghi số lượng thì chỉ ghi tên. Chạy được trên Excel 2010 trở lên (không cần TEXTJOIN / FILTER).

[↑ Về Danh sách hàm](#danh-sách-hàm)

---

## 8. Hàm khác

![Ví dụ hàm khác](HinhHamTuTao/05_HamKhac.png)

| Hàm | Tác dụng |
|---|---|
| <a id="ttstc"></a>`TTSTC(Số; Font)` | Đọc số thành chữ: `1250000` → `Một triệu, hai trăm năm mươi nghìn đồng.` *Font*: 1 Unicode (mặc định), 2 VNI, 3 TCVN3 |
| <a id="ttcaodong"></a>`TTCaoDong(Chữ; Ký tự tách; Số ký tự 1 dòng)` | Ước số dòng chữ (mỗi đoạn ngăn bởi *Ký tự tách* bắt đầu dòng mới, mỗi dòng tối đa *Số ký tự 1 dòng*), trả về `CaoN` với N = **số dòng**. Muốn giãn dòng chính xác, dùng cột CaoDong ghi mã cột (xem [Cao dòng](HuongDanCaoDong.md)) |
| <a id="ttgiaocua"></a>`TTGiaoCua(Cao cửa; Cao độ đáy cửa; Cao ốp)` | Phần chiều cao cửa nằm dưới cao độ ốp (để trừ diện tích ốp): ốp dưới đáy cửa → 0, ốp trên đỉnh cửa → cả chiều cao cửa |
| <a id="ttnoisuy1chieu"></a>`TTnoisuy1chieu(Giá trị; Vùng X; Vùng Y)` | Nội suy tuyến tính 1 chiều. Vùng X tăng dần; ngoài khoảng → lấy giá trị đầu / cuối |
| <a id="ttnstt"></a>`TTnstt(x; Vùng X; Vùng Y)` | Nội suy tuyến tính 1 chiều (cách khác) |
| <a id="ttnstt2"></a>`TTNSTT2(x; Vùng X; y; Vùng Y; Bảng)` | Nội suy 2 chiều trong bảng tra |
| <a id="ttngaylv"></a>`TTNgayLV(Ngày; Ngày tham chiếu; Danh sách ngày nghỉ)` | Cộng thêm vào *Ngày* số ngày nghỉ trong danh sách nằm từ *Ngày tham chiếu* tới *Ngày* (và bỏ qua nếu ngày kết quả rơi vào ngày nghỉ) → ngày làm việc tương ứng. Chỉ tính ngày có trong danh sách |
| <a id="ttngaypyc"></a>`TTNgayPYC(Ngày; Giờ; Khoảng lùi)` | Ngày lập phiếu yêu cầu: lùi *Ngày* đi phần nguyên của (*Giờ* + *Khoảng lùi*) / 2400 ngày (giờ dạng `hhmm`, vd 1600 + 1000 → lùi 1 ngày). Ngày trống → `-` |
| <a id="ttsmall_kata"></a><a id="tttra_bang_kl"></a>`TTsmall_kata`, `TTtra_bang_kl` | Dùng trong bảng thống kê thép của phần mềm Kata |
| <a id="ttcetablef4"></a><a id="ttze"></a>`TTCeTableF4`, `TTze` | Tra hệ số áp lực gió (bảng tính tải gió) |

[↑ Về Danh sách hàm](#danh-sách-hàm)

---

## 9. Lỗi thường gặp

| Hiện tượng | Cách xử lý |
|---|---|
| Ô báo `#NAME?` | File chưa có hàm hoặc còn tên hàm cũ / link tới add-in cũ → bấm **Update link hàm tự tạo**, lưu file. File `.xlsx` → **Save As** `.xlsm` rồi bấm lại |
| Hộp báo "Không chép được ModuleHamTuTao" | Bật **Trust access to the VBA project object model** (mục 1), bấm lại |
| Mở file hỏi **Update links** / **Security Warning** về liên kết ngoài | Bấm **Update link hàm tự tạo** để xóa đường dẫn add-in cũ trong công thức, lưu file |
| Kết quả xuống dòng nhưng ô chỉ hiện 1 dòng | Bật **Wrap Text** cho ô, bấm **Cao dòng** |
| Gửi file cho người không cài add-in, công thức vẫn chạy nhưng bị cảnh báo macro | Bình thường: hàm nằm trong file dạng macro. Người nhận bấm **Enable Content** |

</div>
