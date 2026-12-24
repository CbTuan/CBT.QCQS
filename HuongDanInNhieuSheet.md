<div lang="vi">

# Hướng dẫn In biên bản hàng loạt (In nhiều sheet)

> **Chữ trên trang bị đổi lạ** (vd "bản in" thành "bản trong")? Trình duyệt đang **tự dịch** trang: bấm biểu tượng dịch ở thanh địa chỉ → **Hiện bản gốc**, chọn **Không bao giờ dịch trang web này**, rồi tải lại trang (`Ctrl + F5`).

> Nút **In nhiều sheet**: tab **CBT.QCQS → nhóm Hồ sơ KCS**. Bấm khi đang ở **sheet danh mục** (vd `XD.List`).
> Nên đọc trước: [Cấu trúc sheet và Update sheet](HuongDanCauTrucSheet.md) · [Mã cột](HuongDanMaCot.md) (Select, TenSheet, LocIn). Các hướng dẫn khác: [Mục lục hướng dẫn](MucLucHuongDan.md).

---

## Mục lục

- [1. Cách hoạt động](#1-cách-hoạt-động)
- [2. Chuẩn bị sheet danh mục](#2-chuẩn-bị-sheet-danh-mục)
- [3. Xem trước từng biên bản: Chọn / Tăng / Giảm dòng, Lọc in 1](#3-xem-trước-từng-biên-bản-chọn--tăng--giảm-dòng-lọc-in-1)
- [4. Form In](#4-form-in)
- [5. In máy in, Xuất pdf, Xuất word](#5-in-máy-in-xuất-pdf-xuất-word)
- [6. Trang Dữ liệu lỗi](#6-trang-dữ-liệu-lỗi)
- [7. Lỗi thường gặp](#7-lỗi-thường-gặp)
- [8. File PDF bị lệch lề, ra khổ Letter thay vì A4](#8-file-pdf-bị-lệch-lề-ra-khổ-letter-thay-vì-a4)

---

## 1. Cách hoạt động

Mỗi biên bản (nghiệm thu, yêu cầu nghiệm thu…) là **1 sheet mẫu**, lấy dữ liệu từ **1 dòng** của sheet danh mục qua ô **Select**. Đổi mã dòng trong ô Select thì cả biên bản đổi theo dòng đó.

Form In làm lần lượt cho từng dòng cần in:

1. Ghi mã dòng vào ô Select của sheet danh mục, tính lại sheet.
2. Chạy định dạng dòng, Cao dòng (theo ô **Hệ số**), chèn hình, ngắt trang của sheet biên bản — như khi bấm **Tăng dòng**.
3. In ra máy in, hoặc xuất ra 1 file pdf / Word.

Kết quả: 100 dòng danh mục → 100 biên bản, không phải chép sheet hay sửa tay từng bản.

[↑ Về Mục lục](#mục-lục)

---

## 2. Chuẩn bị sheet danh mục

![Sheet danh mục XD.List: ô Select, mã dòng, cột LocIn, cột TenSheet](HinhInNhieuSheet/01_DanhMuc.png)

*Sheet `XD.List` trong file mẫu (đã ẩn bớt cột để dễ nhìn).*

| Số | Phần | Ghi gì |
|---|---|---|
| ① | Ô **Select** | Cột đầu mục có chữ `Select`; ô bên phải là **mã dòng đang chọn** (vd `M37`). Sheet biên bản lấy dữ liệu theo ô này. Form In tự ghi vào ô này lúc in |
| ② | **Mã dòng** ở cột đầu mục | Mỗi dòng cần in phải có mã (`M28`, `M29`…). Update sheet tự đánh mã |
| ③ | Cột **LocIn** (dòng 3 = `LocIn`, tiêu đề "In") | `1` ở dòng cần in. Để trống hoặc `0` = không in. Gõ `2`, `A`… để chia đợt in |
| ④ | Cột **TenSheet** (dòng 3 = `TenSheet`) | Tên sheet biên bản sẽ in cho dòng đó. Có nhiều cột TenSheet → 1 dòng in nhiều biên bản (vd biên bản nghiệm thu + phiếu yêu cầu) |
| ⑤ | Dòng **Filter** (hoặc **Start**) và **End** | Dữ liệu in nằm giữa dòng Filter / Start và dòng End |

Sheet biên bản (vd `XD.NTAB`) có cột **Select** ở dòng 3 với dòng 1 = tên sheet danh mục (`XD.List`) — xem [Mã cột mục 1.3](HuongDanMaCot.md#13-macot-và-select--biên-bản-lấy-dòng-đang-chọn-của-danh-mục).

- Dòng tiêu đề nhóm ("PHẦN CỌC", "TẦNG HẦM + TẦNG 1"…) để trống cột TenSheet hoặc LocIn → không in.
- Ô TenSheet có thể là công thức (vd chọn biên bản theo loại công việc).
- Thiếu mã `LocIn` hoặc `TenSheet` ở dòng 3 thì form In vẫn mở nhưng không có dòng in; dòng hướng dẫn cuối form báo chữ đỏ cột còn thiếu. Mở sheet danh mục rồi bấm **Toàn bộ**, hoặc chọn ô dòng 3 → **Gán mã** → chọn mã.

[↑ Về Mục lục](#mục-lục)

---

## 3. Xem trước từng biên bản: Chọn / Tăng / Giảm dòng, Lọc in 1

Trước khi in hàng loạt, nên xem vài biên bản (nhóm **Hồ sơ KCS** và **Điều hướng & lọc**):

| Nút | Tác dụng |
|---|---|
| **Chọn dòng** | Đứng ở 1 dòng của sheet danh mục → ghi mã dòng đó vào ô Select, biên bản hiện dữ liệu dòng đó |
| **Tăng dòng / Giảm dòng** | Sang dòng in kế tiếp / trước đó. **Chỉ dừng ở dòng có ô LocIn khác trống, khác 0** (bỏ qua dòng tiêu đề nhóm, dòng không in), hết danh sách thì quay vòng. Bấm được cả khi đang đứng ở sheet biên bản |
| **Lọc in 1** | Lọc sheet danh mục chỉ còn các dòng có `1` ở cột LocIn. Bấm lại để bỏ lọc |

Mỗi lần Tăng / Giảm dòng, add-in chạy lại Cao dòng, hình, ngắt trang của biên bản — giống lúc in. Biên bản xem trên màn hình đúng thì bản in cũng đúng.

[↑ Về Mục lục](#mục-lục)

---

## 4. Form In

Đứng ở sheet danh mục, **bôi đen các dòng cần in** (hoặc không cần bôi đen) → bấm **In nhiều sheet**.

![Form In: các phần được đánh số](HinhInNhieuSheet/02_FormIn.png)

| Số | Phần | Cách dùng |
|---|---|---|
| ① | Tên sheet danh mục | Sheet đang dùng làm danh sách |
| ② | **Toàn bộ** / **Vùng chọn** | Toàn bộ = mọi dòng dữ liệu của danh mục. Vùng chọn = chỉ các dòng đang bôi đen |
| ③ | **Từ dòng / Đến dòng** | Số dòng Excel đầu / cuối sẽ in, sửa tay được. Kích đúp ô: lấy dòng của ô đang chọn trên sheet |
| ④ | **Cột lọc in** và **Dữ liệu lọc** | Cột LocIn tự điền. Danh sách bên dưới là các giá trị đang có trong cột (`1`, `2`, `A`…): chỉ in dòng có giá trị **đang chọn**. Kích đúp danh sách: bỏ chọn hết / chọn lại hết |
| ⑤ | Trang **Dữ liệu in** / **Dữ liệu lỗi** | Dữ liệu in: các dòng sẽ in (Dòng – Mã dòng – Tên sheet). Kích đúp 1 dòng để nhảy tới dòng đó. Dữ liệu lỗi: xem [mục 6](#6-trang-dữ-liệu-lỗi) |
| ⑥ | **Số dòng in**, **Số sheet in**, **Trang in** | Số dòng / số biên bản sẽ in. Bấm **Trang in** để đếm tổng số trang (mất thời gian nếu nhiều sheet) |
| ⑦ | Đặt tên file xuất | **Có STT đầu tên file xuất**: tên file bắt đầu bằng số thứ tự để file xếp đúng thứ tự in. **Mở folder sau khi xuất**. **Tên cột chứa tên file**: cột trên sheet danh mục ghi tên file; để trống thì tên file = `mã dòng - tên sheet` |
| ⑧ | **Thêm trang trắng** | In 2 mặt: thêm 1 trang trắng sau biên bản có số trang lẻ, để biên bản sau luôn bắt đầu ở mặt trước. Áp dụng cho In máy in và Xuất pdf |
| ⑨ | **Nối pdf** / **Nối word** | Gộp mọi biên bản thành 1 file pdf / 1 file Word (xem [mục 5](#5-in-máy-in-xuất-pdf-xuất-word)) |
| ⑩ | **In máy in**, **Xuất pdf**, **Xuất word**, **Close** | Bắt đầu in / xuất. Đang chạy thì nút Close thành **Dừng** |
| ⑪ | Dòng hướng dẫn | Rê chuột lên nút, ô nào thì dòng này giải thích nút, ô đó. Lúc in hiện tiến độ "Đang in... (k/n) tên sheet" |
| ⑫ | Nút **?** | Mở trang hướng dẫn này |

Form không chặn Excel: để form mở, sửa dữ liệu trên sheet, rồi bấm **Toàn bộ** / **Vùng chọn** để nạp lại danh sách.

[↑ Về Mục lục](#mục-lục)

---

## 5. In máy in, Xuất pdf, Xuất word

| Nút | Hỏi gì | Kết quả |
|---|---|---|
| **In máy in** | Hộp chọn máy in | Mỗi biên bản in ra máy in đã chọn, theo Page Setup của sheet biên bản |
| **Xuất pdf** | Thư mục lưu file | Mỗi biên bản 1 file `.pdf`. Tích **Nối pdf** → 1 file pdf duy nhất |
| **Xuất word** | Thư mục lưu file | Mỗi biên bản 1 file `.docx` dựng lại dạng văn bản sửa được. Tích **Nối word** → 1 file Word, mỗi biên bản 1 phần (section) riêng, giữ khổ giấy, lề, số trang từng biên bản |

- **Tên file**: `[STT. ]<mã dòng hoặc tên ở cột tên file> - <tên sheet>.pdf`. Trùng tên file đã có trong thư mục thì thêm ngày giờ vào cuối, không ghi đè.
- **Tên ở cột tên file có ký tự không hợp lệ** (`\ / : * ? " < > |`), trống hoặc dài quá 100 ký tự: form liệt kê các dòng đó rồi hỏi. **Yes** = in tiếp, tự bỏ ký tự lỗi. **No** = dừng để sửa.
- **Nối file**: form hỏi tên file 1 lần trước khi chạy (sẵn tên `<sheet danh mục> - noi <n> sheet`). Bấm Cancel hoặc để trống = hủy.
- **Nối pdf cần pdfunite** (miễn phí, bộ Poppler). Máy chưa có thì form dài ra, hiện dòng **"Chưa có pdfunite… Bấm đây để tải"**: tải file zip, giải nén vào `C:\poppler`. Đã giải nén ở chỗ khác → bấm **Chọn pdfunite**, chọn file `pdfunite.exe` (trong `Library\bin`); add-in nhớ cho lần sau.
- **Dừng giữa chừng**: bấm **Dừng** (nút Close). Form dừng sau khi xong biên bản đang làm. Nối file thì phần đã xuất vẫn được nối, tên file thêm "(tam dung)".
- Xuất Word chậm hơn pdf (biên bản 1 trang khoảng 1–2 giây, bảng lớn có thể vài chục giây).

[↑ Về Mục lục](#mục-lục)

---

## 6. Trang Dữ liệu lỗi

![Trang Dữ liệu lỗi: các dòng có tên sheet không có trong file](HinhInNhieuSheet/03_DuLieuLoi.png)

*Ví dụ: cột TenSheet thứ hai ghi `Picture` nhưng file không có sheet này → 8 dòng vào Dữ liệu lỗi, không in. Các dòng của cột TenSheet thứ nhất (`XD.NTAB`) vẫn in bình thường.*

Dòng nằm ở trang Dữ liệu lỗi **bị bỏ qua**, không làm dừng việc in. Kích đúp 1 dòng để nhảy tới dòng đó trên sheet danh mục và sửa. Lý do lỗi:

| Lý do | Cách sửa |
|---|---|
| Tên sheet không tìm thấy | Sửa ô TenSheet cho đúng tên sheet (kể cả khoảng trắng), hoặc chèn sheet mẫu còn thiếu |
| Sheet đang ẩn (hide) | Hiện sheet đó (chuột phải tab sheet → Unhide) |
| Ký hiệu cột có ký tự đặc biệt | Mã dòng chứa ký tự không dùng được làm tên file → sửa mã dòng / chạy Update sheet |
| Ô mã dòng bị lỗi công thức | Ô cột đầu mục ra `#REF!`, `#N/A`… → sửa công thức |
| Ô tên sheet bị lỗi công thức | Ô TenSheet ra `#REF!`, `#N/A`… → sửa công thức |

[↑ Về Mục lục](#mục-lục)

---

## 7. Lỗi thường gặp

| Hiện tượng | Nguyên nhân / cách sửa |
|---|---|
| Danh sách Dữ liệu in trống | Chưa có `1` ở cột LocIn trong vùng Từ dòng – Đến dòng, hoặc giá trị lọc ở ④ đang bỏ chọn hết. Kích đúp danh sách Dữ liệu lọc để chọn lại hết |
| Biên bản in ra cùng 1 nội dung | Sheet biên bản không lấy dữ liệu theo ô Select (cột Select dòng 1 không phải tên sheet danh mục), hoặc ô Select không nằm ở cột đầu mục. Thử **Tăng dòng**: biên bản phải đổi theo |
| Biên bản tràn trang, cao dòng sai | Chỉnh ô **Hệ số** rồi xem lại bằng Tăng dòng — [Cao dòng và ô Hệ số](HuongDanCaoDong.md) |
| Nối pdf báo chưa có pdfunite | Xem [mục 5](#5-in-máy-in-xuất-pdf-xuất-word) |
| "Không mở được Microsoft Word" khi Xuất word | Máy chưa cài Word, hoặc Word đang treo ẩn: tắt WINWORD trong Task Manager rồi thử lại |
| File PDF nhỏ hơn Print Preview, lệch lề | Xem [mục 8](#8-file-pdf-bị-lệch-lề-ra-khổ-letter-thay-vì-a4) |

[↑ Về Mục lục](#mục-lục)

---

## 8. File PDF bị lệch lề, ra khổ Letter thay vì A4

### 8.1. Dấu hiệu và nguyên nhân

Dấu hiệu:

- Print Preview của Excel đúng lề, đúng khổ A4, nhưng file PDF xuất ra **nội dung nhỏ hơn**, lề trái / lề dưới rộng hơn.
- Lệch rõ nhất ở sheet đặt **Adjust to** (tỷ lệ) nhỏ hơn 100%.
- Khổ A3 không bị.

Nguyên nhân: Excel đang bật tùy chọn **"Scale content for A4 or 8.5 x 11" paper sizes**. Khi máy in mặc định hoặc cài đặt vùng của Windows dùng khổ **Letter** (21,59 × 27,94 cm — khổ giấy Mỹ), Excel tự đổi trang **A4 thành Letter** khi xuất PDF và co nội dung lại cho vừa. Không phải lỗi của sheet hay của Page Setup.

[↑ Về Mục lục](#mục-lục)

---

### 8.2. Cách sửa: bỏ chọn "Scale content for A4 or 8.5 x 11" paper sizes

Làm **một lần trên mỗi máy**:

1. Trong Excel bấm **File → Options**.
2. Chọn **Advanced**, kéo tới nhóm **General** (gần cuối danh sách).
3. **Bỏ chọn** ô **"Scale content for A4 or 8.5 x 11" paper sizes**.
4. Bấm **OK**. Không cần khởi động lại Excel.

Office giao diện tiếng Việt: **Tệp → Tùy chọn → Nâng cao → nhóm Chung**, bỏ chọn ô có nội dung tương ứng (điều chỉnh tỷ lệ nội dung cho khổ giấy A4 hoặc 8,5 x 11").

Sau khi bỏ chọn, Xuất PDF, In trực tiếp và Print Preview đều giữ đúng khổ giấy, lề và tỷ lệ đã đặt trong Page Setup.

> Từ bản add-in 2026120801, add-in tự tắt tạm tùy chọn này trong lúc **Xuất PDF** (form In và Xuất PDF vùng chọn), xuất xong trả lại như cũ. Vẫn nên bỏ chọn theo các bước trên để in giấy và xuất PDF từ Excel cũng đúng khổ.

[↑ Về Mục lục](#mục-lục)

---

### 8.3. Kiểm tra lại file PDF

Mở file PDF, xem kích thước trang (Adobe Reader: **File → Properties → Page Size**; trình duyệt Edge: **Print → khổ giấy** hiện ở bản xem trước):

| Kích thước trang | Kết luận |
|---|---|
| 21 × 29,7 cm (8,27 × 11,69 in) | A4 — đúng |
| 21,59 × 27,94 cm (8,5 × 11 in) | Letter — tùy chọn trên vẫn đang bật, làm lại mục 8.2 |

[↑ Về Mục lục](#mục-lục)

</div>
