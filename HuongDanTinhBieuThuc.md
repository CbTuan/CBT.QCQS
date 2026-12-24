<div lang="vi">

# Hướng dẫn Tính biểu thức (diễn giải khối lượng tự tính)

> **Chữ trên trang bị đổi lạ** (vd "bản in" thành "bản trong")? Trình duyệt đang **tự dịch** trang: bấm biểu tượng dịch ở thanh địa chỉ → **Hiện bản gốc**, chọn **Không bao giờ dịch trang web này**, rồi tải lại trang (`Ctrl + F5`).

> Bật nút: tab **CBT.QCQS → nhóm Hồ sơ khối lượng → Tính biểu thức** (nút bật / tắt).
> Ví dụ trong trang dùng một bảng dự toán: tên công việc ở cột **E**, đơn vị cột **F**, khối lượng cột **G**.

---

## Mục lục

- [1. Nút này làm gì](#1-nút-này-làm-gì)
- [2. Bắt đầu nhanh](#2-bắt-đầu-nhanh)
- [3. Bảng cần có dạng nào](#3-bảng-cần-có-dạng-nào)
- [4. Các ô trên form](#4-các-ô-trên-form)
- [5. Cách gõ diễn giải](#5-cách-gõ-diễn-giải)
- [6. File .xlsm / .xls và file .xlsx](#6-file-xlsm--xls-và-file-xlsx)
- [7. Lưu ý và lỗi thường gặp](#7-lưu-ý-và-lỗi-thường-gặp)

---

## 1. Nút này làm gì

Trong bảng khối lượng / dự toán, mỗi công việc có vài dòng diễn giải bên dưới, khối lượng của công việc là tổng các dòng đó. Bật **Tính biểu thức** rồi gõ diễn giải như viết tay:

```
M3: 4*1,2x1,1*1,3          ← gõ xong bấm Enter
M3: 4*1,2x1,1*1,3 = 6,864  ← ô tự thêm kết quả
```

Đồng thời ô **khối lượng** của công việc tự cộng lại kết quả các dòng diễn giải bên dưới.

| Việc | Kết quả |
|---|---|
| Gõ biểu thức ở dòng diễn giải | Ô tự thêm `= kết quả` (làm tròn 3 số lẻ) |
| Gõ link ô (`-G64/100`) | Ô thành công thức sống: ô nguồn đổi thì kết quả đổi theo |
| Sửa bất kỳ dòng diễn giải nào | Ô khối lượng của công việc đó được ghi lại công thức tổng |

---

## 2. Bắt đầu nhanh

1. Mở sheet cần làm, bấm **Tính biểu thức**. Form hiện giữa màn hình, đã điền sẵn gợi ý.
2. Kiểm tra 3 cột **diễn giải / đơn vị / khối lượng** và **dòng đầu / dòng cuối**. Sửa nếu sai (xem [mục 4](#4-các-ô-trên-form)).
3. Bấm **Đồng ý**. Dòng chữ xanh "Đã bật tự tính biểu thức cho sheet …" là xong. Form không tự đóng, bấm **Close** khi không cần nữa.
4. Gõ diễn giải vào các dòng bên dưới mỗi công việc, bấm Enter.

Muốn tắt: đứng ở sheet đó, bấm lại nút **Tính biểu thức** để nhả nút.

---

## 3. Bảng cần có dạng nào

![Dòng công việc, dòng diễn giải, cột đơn vị, cột khối lượng](HinhTinhBieuThuc/31_TBT_CauTruc.png)

| Số | Vùng | Ý nghĩa |
|---|---|---|
| ① | **Dòng công việc** | Dòng có chữ ở cột **đơn vị**. Không tính biểu thức ở dòng này |
| ② | **Dòng diễn giải** | Các dòng bên dưới, tới trước dòng công việc kế tiếp. Cột đơn vị **để trống** |
| ③ | Cột **đơn vị** | Dùng để phân biệt dòng công việc và dòng diễn giải |
| ④ | Ô **khối lượng** | Công thức cộng phần số sau dấu `=` cuối cùng của các dòng diễn giải ② |

- Dòng tiêu đề nhóm (vd "KẾT CẤU", không có đơn vị) được xem như dòng diễn giải nhưng không có số nên không bị đổi.
- Sheet theo quy ước của add-in (có mốc **Filter** / **Start** và **End** ở cột đầu mục) thì **dòng đầu / dòng cuối tự lấy theo mốc**, chèn thêm dòng vẫn đúng.
- Bảng không có cột đơn vị vẫn dùng được: để trống ô **Cột đơn vị** trên form → mọi dòng trong vùng đều tính biểu thức, không tạo công thức khối lượng.

---

## 4. Các ô trên form

![Form Tính biểu thức](HinhTinhBieuThuc/30_TBT_Form.png)

| Ô / nút | Ghi gì |
|---|---|
| **Cột diễn giải** | Chữ cái tên cột (vd `E`) hoặc mã dòng 3 của cột |
| **Cột đơn vị** | Cột đơn vị (vd `F`). Để trống nếu bảng không có |
| **Cột khối lượng** | Cột ghi công thức tổng (vd `G`). Để trống nếu không muốn add-in ghi cột khối lượng |
| **Dòng đầu / Dòng cuối** | Số thứ tự dòng Excel của vùng áp dụng |
| Nút **^** / **V** | Nhảy tới dòng đầu / dòng cuối bảng (như nút Dòng đầu / Dòng cuối của add-in) |
| Nút **Sheet** | Quay về sheet đang áp dụng (khi đã chuyển sang sheet khác) |
| **Đồng ý** | Bật tự tính. Lỗi hiện chữ đỏ ngay trên form, con trỏ nhảy vào ô bị sai |

**Điền nhanh bằng kích đúp:** chọn một ô trên sheet (vd ô bất kỳ ở cột G), rồi **kích đúp vào ô chữ** trên form (vd ô Cột khối lượng) → form điền `G`. Với ô Dòng đầu / Dòng cuối thì điền số dòng của ô đang chọn.

Khung giữa form là **mẫu gõ diễn giải** (chỉ đọc, bôi đen được để Ctrl+C).

> Bấm nút **Tính biểu thức** khi form đang mở → form chuyển sang áp dụng cho sheet đang chọn.

---

## 5. Cách gõ diễn giải

### Biểu thức số

![Trước khi bấm Enter](HinhTinhBieuThuc/32_TBT_Truoc.png)

Gõ `M3: 4*1,2x1,1*1,3` ở dòng diễn giải ① (mới chèn), bấm Enter:

![Sau khi bấm Enter](HinhTinhBieuThuc/33_TBT_Sau.png)

Ô ① thành `M3: 4*1,2x1,1*1,3 = 6,864`; ô khối lượng ② từ 96,668 thành 103,532 (công thức tổng tự mở rộng thêm dòng mới).

| Gõ | Kết quả | Ghi chú |
|---|---|---|
| `M1: 36*1,2*1,1` | `M1: 36*1,2*1,1 = 47,52` | Phần trước dấu `:` là **nhãn**, giữ nguyên |
| `36*1,2*1,1` | `36*1,2*1,1 = 47,52` | Không cần nhãn |
| `4*43*0,4x0,8` | `… = 55,04` | Dấu nhân: `*`, `x`, `×`; dấu chia: `/`, `÷` |
| `4*(2,2+0,1*2)` | `… = 9,6` | Ngoặc `( )`, `[ ]`, `{ }` |
| `Trừ: -36*0,2*0,2` | `Trừ: -36*0,2*0,2 = -1,44` | Số âm để trừ khỏi tổng |
| `15` | `15 = 15` | Ô chỉ có 1 số |
| `Trừ cổ cột:` | (giữ nguyên) | Dòng chữ không có số: không đổi, không cộng vào tổng |

- **Dấu thập phân theo máy**: máy dùng dấu phẩy thập phân (Việt Nam) thì gõ `1,2`. Máy dùng dấu chấm thì gõ `1.2`.
- Sửa lại biểu thức (kể cả ô đã có `= kết quả`) rồi Enter → tính lại, phần kết quả cũ tự bỏ.
- **Tính lại hàng loạt** (vd dán dữ liệu từ nơi khác): bôi đen vùng diễn giải, **Ctrl+C** rồi **Ctrl+V tại chỗ**.

### Link ô (công thức sống)

Gõ địa chỉ ô trong biểu thức → ô diễn giải thành **công thức**, ô nguồn đổi thì kết quả đổi theo.

![Link ô khối lượng công việc khác](HinhTinhBieuThuc/34_TBT_LinkO.png)

Ví dụ ô ①: gõ `Trừ BT đà kiềng: -G64/100` (G64 là khối lượng công việc bê tông đà kiềng = 12,04) → hiện `Trừ BT đà kiềng: -12,04/100 = -0,1204`, khối lượng ② cộng lại thành 1,137.

| Gõ | Hiện ra |
|---|---|
| `Trừ: -E65*2/100` | `Trừ: -<số của E65>*2/100 = …` |
| `=-E65` (gõ `=-` rồi kích chuột vào ô E65, Enter) | `<nhãn của ô E65>: = -<số>` (ô E65 không có nhãn thì chỉ `= -<số>`) |
| `="Trừ BT: "&-E65` (gõ `="Trừ BT: "&-` rồi kích ô) | `Trừ BT: = -<số>` |

- Ô được link là **ô số** → lấy số đó; là **ô diễn giải** → lấy số sau dấu `=` cuối cùng của ô đó. Số link vào được làm tròn 3 số lẻ.
- Biểu thức có hàm (`SUM`, `ROUND`…) hoặc link sang sheet khác → giữ nguyên công thức bạn gõ, không đổi.
- Mỗi dòng nên link tối đa khoảng **10 ô**: công thức dài quá 1.500 ký tự không được ghi (lưu dạng `.xls` sẽ mất công thức), thanh trạng thái báo ô đó.

---

## 6. File .xlsm / .xls và file .xlsx

Add-in tự chọn cách chạy theo loại file, không hỏi:

| File đang mở | Cách chạy | Gỡ add-in / mở ở máy khác |
|---|---|---|
| `.xlsm`, `.xls`, `.xlsb` (lưu được macro) | **Nhúng** mã tự tính vào chính file (module `CBT_TinhBieuThuc` + vài dòng trong code của sheet). Hiện thêm hộp thông báo đã nhúng | **Vẫn tự tính** (cần bật macro khi mở file) |
| `.xlsx` hoặc file mới chưa lưu | **Tạm**: add-in tự tính, không ghi gì vào file | Không tự tính |

- Muốn nhúng, máy bấm nút phải bật **Trust access to the VBA project object model**: *File → Options → Trust Center → Trust Center Settings → Macro Settings*. Chưa bật (hoặc VBAProject của file có mật khẩu) → add-in báo rồi chạy chế độ tạm.
- Đang chạy chế độ tạm trên `.xlsx` mà **Save As** `.xlsm` / `.xls` → add-in tự nhúng theo vùng đang dùng.
- **Nhả nút** khi đang ở sheet đã nhúng → gỡ phần nhúng của sheet đó; không còn sheet nào dùng thì xóa luôn module `CBT_TinhBieuThuc`.
- Công thức add-in tạo chỉ dùng hàm có từ Excel 97 nên **lưu `.xls` không mất**. File làm bằng add-in bản cũ (công thức khối lượng có `IFERROR`, `CHAR(1)`) được đổi sang dạng mới ngay khi bật nút.

---

## 7. Lưu ý và lỗi thường gặp

| Hiện tượng | Nguyên nhân và cách xử lý |
|---|---|
| Ô gợi ý cột sai (vd Cột khối lượng ra `BR` thay vì `G`) | Gợi ý lấy theo mã dòng 3 (`TenCV`, `DonVi`, `KhoiLuong`); sheet có mã `KhoiLuong` ở cột khác thì gợi ý theo cột đó. **Luôn kiểm tra 3 ô cột trước khi bấm Đồng ý** |
| Ô khối lượng **không đổi** khi sửa diễn giải | Ô Cột khối lượng trên form để trống; hoặc dòng công việc thiếu chữ ở cột đơn vị (nên bị xem là dòng diễn giải) |
| Ô khối lượng bị **ghi đè** công thức mình tự nhập | Sửa dòng diễn giải của công việc nào thì ô khối lượng của công việc đó được ghi lại công thức tổng. Không muốn thì để trống ô Cột khối lượng trên form |
| Gõ xong ô không thêm `= kết quả` | Biểu thức có ký tự lạ (chữ ngoài nhãn, dấu `;`…), hoặc dòng nằm ngoài vùng Dòng đầu – Dòng cuối, hoặc là dòng công việc (có đơn vị) |
| Thanh trạng thái: "không tính được ô … (ô được link không có kết quả số?)" | Ô được link trống / là chữ không có `= số`. Ô giữ nguyên chữ bạn gõ |
| Thanh trạng thái: "ô … có quá nhiều link ô" | Tách bớt sang dòng khác (xem [mục 5](#link-ô-công-thức-sống)) |
| Chữ đỏ "Ba cột diễn giải, đơn vị, khối lượng phải khác nhau" / "Không được chọn cột đầu mục…" | Sửa ô cột cho đúng. Cột đầu mục (cột có mã `KyHieu`) không dùng để tính |
| Chữ đỏ "Dòng đầu phải từ dòng 4 trở xuống" | Dòng 1–3 là dòng tiêu đề mã của sheet, không tính |
| Báo sheet đang bị khóa (Protect) | Mở khóa sheet trước |
| Báo "Sheet đang chọn thuộc file add-in" | Đang đứng ở sheet của chính add-in. Chọn sheet của file cần tính rồi bấm lại |
| Gỡ add-in rồi file không tự tính | File là `.xlsx` (chế độ tạm), hoặc khi mở file chưa bật macro. Lưu `.xlsm` rồi bật lại nút |

---

Video hướng dẫn: nút **Youtube**; hỏi đáp: nhóm **Zalo** (tab CBT.QCQS → Phần mềm và hỗ trợ → Hỗ trợ).

</div>
