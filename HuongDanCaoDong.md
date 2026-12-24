<div lang="vi">

# Hướng dẫn Cao dòng và ô Hệ số

> **Chữ trên trang bị đổi lạ** (vd "bản in" thành "bản trong")? Trình duyệt đang **tự dịch** trang: bấm biểu tượng dịch ở thanh địa chỉ → **Hiện bản gốc**, chọn **Không bao giờ dịch trang web này**, rồi tải lại trang (`Ctrl + F5`).

> Nút **Cao dòng** và ô **Hệ số**: tab **CBT.QCQS → nhóm Hồ sơ KCS** (cột đầu tiên).
> Sheet trong hình là sheet mẫu `XD.PYC` của file `AddinQSQCCBTKemTheo.xls` (tab **CBT.QCQS → Phần mềm và hỗ trợ → Hỗ trợ → Tải QC/QS Form**). Tên sheet chỉ là ví dụ, bạn đặt tên tùy ý (xem [Cấu trúc sheet mục 1](HuongDanCauTrucSheet.md#ten-sheet)).
> Nên đọc trước: [Cấu trúc sheet và Update sheet](HuongDanCauTrucSheet.md). Các hướng dẫn khác: [Mục lục hướng dẫn](MucLucHuongDan.md).

---

## Mục lục

- [1. Nút Cao dòng làm gì](#1-nút-cao-dòng-làm-gì)
- [2. Cột CaoDong](#2-cột-caodong)
- [3. Ô Hệ số](#3-ô-hệ-số)
- [4. Giữ biên bản vừa trang](#4-giữ-biên-bản-vừa-trang)
- [5. Lỗi thường gặp](#5-lỗi-thường-gặp)

---

## 1. Nút Cao dòng làm gì

Excel không tự giãn chiều cao dòng cho **ô gộp** (merge) hay ô **Center Across**: chữ dài bị khuất, in ra mất chữ. Nút **Cao dòng** tính lại chiều cao từng dòng của sheet đang mở theo **cột `CaoDong`**, rồi căn lại hình và đặt lại ngắt trang.

Cao dòng cũng tự chạy khi bạn bấm **Tăng / Giảm dòng** (chuyển sang biên bản của dòng khác) và khi **In nhiều sheet**, nên biên bản nào in ra cũng vừa chữ.

---

## 2. Cột CaoDong

Sheet cần có một cột mã `CaoDong` ở **dòng 3** (thường là cột B, nằm **ngoài vùng in** — tức cột không in ra giấy, vì ở bên trái cột `Start`; cột phụ bên phải cột `EndPrint` cũng không in, đặt cột CaoDong ở đó cũng được). Mỗi ô của cột này cho biết dòng đó tính cao thế nào:

![Cột CaoDong trên sheet XD.PYC](HinhCaoDong/01_XDPYC_CaoDong.png)

| Số | Vùng | Ý nghĩa |
|---|---|---|
| ① | **Cột CaoDong** (cột B) | Ô ghi `E` = đo ô gộp bắt đầu ở cột E của dòng đó. Ô trống = giữ nguyên chiều cao |
| ② | **Ô đoạn văn gộp** | Ô gộp từ cột E tới cột cuối, chữ xuống dòng. Cao dòng giãn dòng cho vừa đủ số dòng chữ |
| ③ | **Cột EndPrint** | Add-in ghi chiều cao vừa tính (13,8 = 1 dòng chữ; 27,6 = 2 dòng; 41,4 = 3 dòng…) hoặc ghi chú lỗi cú pháp |

**Cú pháp ô CaoDong:**

| Ghi trong ô | Ý nghĩa |
|---|---|
| `E` | Đo ô gộp / Center Across bắt đầu ở cột E |
| `G;H` (hoặc `G,H`) | Đo các ô ở cột G và H, lấy chiều cao lớn nhất. Mọi ô đều trống → dòng cao 0 (ẩn) |
| `Cao20` | Cao cố định 20 (gõ số như trong Excel, vd `Cao16,5`) |
| `Cao0` | Ẩn dòng (luôn luôn) |
| `Hide(C)` | Ô C trống (rỗng, `""`, 0 hoặc lỗi) → **ẩn dòng**; có nội dung → hiện dòng |
| `Hide(C);G` | Ô C trống → ẩn; có nội dung → hiện rồi đo ô ở cột G |
| *(để trống)* | Không đụng tới chiều cao dòng |

- Chọn ô trong cột CaoDong rồi bấm **Gán mã**: form liệt kê sẵn các cột có ô gộp của dòng đó, kích đúp để ghi (xem [Hướng dẫn gán mã](HuongDanGanMa.md)).
- `Hide(C)` hay dùng cho dòng chỉ in khi có dữ liệu (vd dòng tên người ký, dòng ghi chú). Nên dùng `Hide(C)` thay vì `C`: nhanh hơn và không cần đo.
- Ô CaoDong thường là công thức để dòng mới chép xuống tự có mã, ví dụ `=IF(E20<>"";"E";"")`.

---

## 3. Ô Hệ số

Ô **Hệ số** nằm ngay trên nút Cao dòng. Rê chuột vào ô sẽ thấy hướng dẫn ngắn:

![Khung rê chuột ô Hệ số](HinhCaoDong/03_ReChuot_HeSo.png)

**Cách nhập:**

1. Bấm vào ô **Hệ số**, xóa số cũ, gõ số mới, ví dụ `0,95`.
2. Bấm **Enter** (hoặc bấm ra chỗ khác). Dấu phẩy hay dấu chấm đều được: `0,95` = `0.95`.
3. Bấm **Cao dòng** để áp hệ số mới cho sheet đang mở.

- Chỉ gõ **số dương**, tối đa 5 ký tự. Gõ chữ hoặc ký tự lạ → add-in báo *"Vui lòng nhập đúng định dạng số thập phân!"* và giữ số cũ.
- Hệ số dùng chung cho **mọi file**, giữ nguyên cho các lần mở Excel sau.

**Tác dụng:** chỉnh chiều cao các dòng có **chữ xuống dòng** (ô gộp, ô wrap text, căn đều, Center Across). Dòng chỉ có 1 dòng chữ không thay đổi.

- **Số nhỏ hơn** → add-in coi ô rộng hơn → ít dòng chữ hơn → **dòng thấp hơn**.
- **Số lớn hơn** → **dòng cao hơn**, dư khoảng trống.
- **Nên dùng 0,90 – 1,10.**

Cùng một biên bản, bấm Cao dòng với 3 hệ số:

![So sánh 3 hệ số](HinhCaoDong/02_HeSo_SoSanh.png)

- **0,85**: dòng quá thấp, đoạn "Đối tượng nghiệm thu" **mất chữ "M14"** ở dòng cuối.
- **1,00**: vừa đủ.
- **1,15**: dư một dòng trống sau mỗi đoạn.

**Khi nào chỉnh:**

| Thấy gì (xem bản in hoặc Print Preview) | Làm gì |
|---|---|
| Chữ cuối ô bị khuất, in ra mất chữ | **Tăng** hệ số 0,05 rồi bấm Cao dòng |
| Dư khoảng trống dưới đoạn văn, biên bản tràn sang trang 2 | **Giảm** hệ số 0,05 rồi bấm Cao dòng |
| Máy này đúng, máy khác lệch | Mỗi máy đặt hệ số riêng (font và màn hình mỗi máy đo hơi khác nhau) |

---

<a id="giu-vua-trang"></a>
## 4. Giữ biên bản vừa trang

Biên bản thường phải nằm gọn 1 trang dù đoạn văn dài ngắn khác nhau. Dùng 3 mốc ở **cột đầu mục**:

| Mốc | Đặt ở đâu | Ý nghĩa |
|---|---|---|
| `S-Const` | Dòng trên phần cần giữ cố định tổng chiều cao | Bắt đầu vùng |
| `Hide` | Giữa vùng, thường ngay trên khối chữ ký | Tổng chiều cao từ `S-Const` đến `Hide` được giữ như mẫu. Đoạn văn dài ra thì các **dòng trống ngay trên `Hide`** co lại để bù |
| `E-Const` | Cuối vùng | Kết thúc vùng (giữ tổng chiều cao tới đây); dòng `E-Const` bị ẩn |

Khi nội dung dài hơn mức chuẩn, add-in chỉ co các dòng **ngay trên mốc** (đi lên, dừng ở dòng có mã CaoDong gần nhất). Không đủ chỗ co thì để nguyên và **chấp nhận tăng trang in** — không cắt chữ.

> Dòng có chữ trong vùng mà **thiếu mã CaoDong** có thể bị co nhầm. Ghi mã cho dòng đó (vd `=IF(D36<>"";"D";"")`).

---

## 5. Lỗi thường gặp

| Hiện tượng | Nguyên nhân và cách xử lý |
|---|---|
| Bấm Cao dòng mà dòng không đổi | Ô CaoDong của dòng đó trống, hoặc sheet chưa có cột mã `CaoDong` ở dòng 3. Đổi Hệ số chỉ có tác dụng với dòng có chữ xuống dòng |
| Đổi Hệ số nhưng chưa thấy khác | Phải bấm **Cao dòng** (hoặc Tăng / Giảm dòng) sau khi đổi |
| Bỏ lọc xong, các dòng đã ẩn hiện lại hết | Bỏ lọc (kể cả nút Lọc in) hiện lại mọi dòng ẩn. Bấm **Cao dòng** lại |
| Cột EndPrint ghi chú lỗi cú pháp | Ô CaoDong gõ sai (thiếu ngoặc, tên cột sai). Sửa theo bảng cú pháp ở [mục 2](#2-cột-caodong) |
| Kích đúp khe dòng ra cao hơn nút Cao dòng | Kích đúp (AutoFit của Excel) tính cả chữ ở cột phụ ngoài vùng in. Dùng nút Cao dòng, hoặc đặt cỡ chữ nhỏ cho cột phụ |
| Sheet đang lọc thì dòng ẩn không hiện lại | Bỏ lọc rồi bấm Cao dòng |

---

Video hướng dẫn: nút **Youtube**; hỏi đáp: nhóm **Zalo** (tab CBT.QCQS → Phần mềm và hỗ trợ → Hỗ trợ).

</div>
