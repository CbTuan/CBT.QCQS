<div lang="vi">

# Hướng dẫn Tạo hàm, Tạo nhóm (bảng khối lượng / giá trị nhiều cấp)

> **Chữ trên trang bị đổi lạ** (vd "bản in" thành "bản trong")? Trình duyệt đang **tự dịch** trang: bấm biểu tượng dịch ở thanh địa chỉ → **Hiện bản gốc**, chọn **Không bao giờ dịch trang web này**, rồi tải lại trang (`Ctrl + F5`).

> Mở form: tab **CBT.QCQS → nhóm Hồ sơ khối lượng → Tạo hàm, Tạo nhóm**.
> Ví dụ trong trang dùng sheet mẫu `HopDong` (bảng giá hợp đồng) có trong file `AddinQSQCCBTKemTheo.xls` (tab **CBT.QCQS → Phần mềm và hỗ trợ → Hỗ trợ → Tải QC/QS Form**; chèn vào file bằng **Hồ sơ khối lượng → QS Form**). Tên sheet chỉ là ví dụ, bạn đặt tên tùy ý (xem [Cấu trúc sheet mục 1](HuongDanCauTrucSheet.md#ten-sheet)).

---

## Mục lục

- [1. Form này làm gì](#1-form-này-làm-gì)
- [2. Chuẩn bị: cột Cấp](#2-chuẩn-bị-cột-cấp)
- [3. Các ô trên form](#3-các-ô-trên-form)
- [4. Tạo hàm tổng cho các dòng tổng](#4-tạo-hàm-tổng-cho-các-dòng-tổng)
- [5. Tạo hàm nhanh trong vùng chọn](#5-tạo-hàm-nhanh-trong-vùng-chọn)
- [6. Xóa hàm](#6-xóa-hàm)
- [7. Tạo / Hủy nhóm (Group)](#7-tạo--hủy-nhóm-group)
- [8. Tạo lọc in theo cấp](#8-tạo-lọc-in-theo-cấp)
- [9. Lưu ý và lỗi thường gặp](#9-lưu-ý-và-lỗi-thường-gặp)

---

## 1. Form này làm gì

Bảng khối lượng, bảng giá trị hợp đồng / quyết toán thường có nhiều cấp:

```
HĐ    Hợp đồng ...                    ← cấp 1  (tổng cả hợp đồng)
 A    CÔNG TRÌNH DÂN DỤNG             ← cấp 2
  A.I   KHỐI CHUNG CƯ                 ← cấp 3
   I.1    PHẦN XÂY DỰNG               ← cấp 4
            Phần kết cấu              ← cấp 5
              Ép cọc ...              ← dòng chi tiết (công việc)
              Bê tông ...             ← dòng chi tiết
```

Gõ tay công thức tổng cho hàng trăm dòng tổng vừa lâu vừa dễ sót, dễ cộng trùng. Form **Tạo hàm, Tạo nhóm** làm thay bạn 3 việc, chỉ dựa vào **số cấp** ghi ở một cột:

| Việc | Kết quả |
|---|---|
| **Tạo hàm** | Ghi công thức tổng (`SUBTOTAL`, `SUM`…) vào mọi dòng tổng, đúng phạm vi dòng con |
| **Tạo nhóm** | Nhóm dòng (Group) để bấm **+ / −** thu gọn, mở rộng theo cấp |
| **Tạo lọc in** | Công thức cho cột Lọc in: dòng tổng tự hiện khi có dòng con được in |

---

## 2. Chuẩn bị: cột Cấp

Sheet cần một cột có **mã dòng 3 là `PhanCap`** (tiêu đề "Cấp"). Sheet mẫu QS Form đã có sẵn cột này.

![Cột Cấp, dòng tổng và dòng chi tiết](HinhTaoHam/20_TaoHam_Cap.png)

| Số | Vùng | Ghi gì |
|---|---|---|
| ① | Cột **Cấp** | Số `1`, `2`, `3`… cho dòng tổng. Cấp càng lớn càng chi tiết |
| ② | **Dòng tổng** (vd "PHẦN XÂY DỰNG", cấp 4) | Ghi số cấp. Form sẽ ghi công thức tổng vào dòng này |
| ③ | **Dòng chi tiết** (công việc có khối lượng, thành tiền) | **Để trống** cột Cấp |

**Quy tắc phạm vi** (quan trọng nhất): dòng tổng cấp *k* tổng hợp **mọi dòng bên dưới nó, cho tới dòng kế tiếp có cấp ≤ k**. Ví dụ:

- Dòng 18 "Phần kết cấu" (cấp 5) → các dòng 19–31 (tới dòng 32 "Phần xây, trát" cũng cấp 5).
- Dòng 17 "PHẦN XÂY DỰNG" (cấp 4) → các dòng 18–68 (gồm cả các dòng cấp 5 bên trong).

Vì vậy chỉ cần ghi đúng số cấp, không phải chỉ định dòng đầu / dòng cuối cho từng nhóm.

---

## 3. Các ô trên form

Mở form khi đang đứng ở sheet cần làm. Form tự điền dòng đầu, dòng cuối, cột phân cấp, cột lọc in theo mã dòng 3 và các mốc `Filter` / `End` ở cột đầu mục.

![Form Tạo hàm, Tạo nhóm](HinhTaoHam/21_TaoHam_Form.png)

| Ô / nút | Ý nghĩa |
|---|---|
| **Chọn loại hàm** | Hàm ghi vào dòng tổng: `SubTotal(9)`, `SubTotal(109)`, `Average`, `Sum`, `ListGop`, `Min`, `Max` (xem [mục 4](#chọn-loại-hàm-nào)) |
| **Làm tròn** + ô số | Tích để bọc hàm bằng `ROUND(…, số chữ số)`. Số chữ số được nhớ cho lần sau |
| **Tự động nhập** | Tích thì form tự điền lại dòng đầu / cuối, cột phân cấp, cột lọc in mỗi khi rê chuột qua form (tiện khi chuyển sang sheet khác) |
| **Dòng đầu / Dòng cuối** | Khoảng dòng làm việc. Mặc định: dòng sau `Filter` đến dòng trước `End`. Kích đúp: lấy dòng đầu / cuối của vùng đang chọn trên sheet |
| **Cột phân cấp** | Cột ghi số cấp (mặc định cột có mã `PhanCap`). Kích đúp: lấy cột của ô đang chọn |
| **Chọn cấp** | Các cấp sẽ ghi hàm / tạo nhóm. Chọn nhiều được (bấm từng dòng). **Kích đúp**: chọn hết hoặc bỏ chọn hết |
| **Tên cột dữ liệu** | Cột chứa số liệu để tổng hợp (vd cột Thành tiền). Kích đúp: lấy cột của ô đang chọn |
| **Tên cột ghi hàm** | Cột sẽ ghi công thức. Thường trùng cột dữ liệu. Kích đúp: lấy cột của ô đang chọn |
| Nút **=** | Đặt cả cột dữ liệu và cột ghi hàm là cột của ô đang chọn |
| **Tạo hàm** / **Xóa hàm** | Ghi / xóa công thức ở cột ghi hàm, tại các dòng thuộc cấp đã chọn |
| **Tạo hàm nhanh** | Tạo hàm cho vùng đang chọn trên sheet ([mục 5](#5-tạo-hàm-nhanh-trong-vùng-chọn)) |
| **Tạo /Hủy nhóm** | Nhóm dòng theo cấp đã chọn ([mục 7](#7-tạo--hủy-nhóm-group)) |
| **Tên cột** (lọc in) + **Tạo lọc in** | Công thức cho cột Lọc in ([mục 8](#8-tạo-lọc-in-theo-cấp)) |
| **Close** | Đóng form |

> Rê chuột lên một ô / nút bất kỳ: dòng chữ ở cuối form hiện hướng dẫn cho ô đó.

---

## 4. Tạo hàm tổng cho các dòng tổng

Ví dụ: ghi công thức tổng cho cột **Thành tiền** (cột H) của sheet `HopDong`.

1. Mở form ở sheet `HopDong`. Kiểm tra **Dòng đầu / Dòng cuối** và **Cột phân cấp** (form đã tự điền: 14 / 296 / L).
2. **Chọn cấp**: kích đúp vào danh sách để chọn hết (Cấp 01 → Cấp 05).
3. Chọn ô bất kỳ ở cột H trên sheet rồi bấm nút **=** (hoặc gõ `H` vào cả hai ô Tên cột dữ liệu, Tên cột ghi hàm).
4. **Chọn loại hàm**: `SubTotal(9)`.
5. Bấm **Tạo hàm**.

Kết quả (cột Ghi chú trong hình chỉ để hiện công thức cho dễ xem):

![Kết quả Tạo hàm SubTotal(9)](HinhTaoHam/22_TaoHam_KetQua.png)

| Dòng | Cấp | Công thức form ghi |
|---|---|---|
| 14 "Hợp đồng…" | 1 | `=SUBTOTAL(9,H15:H292)` |
| 15 "CÔNG TRÌNH DÂN DỤNG" | 2 | `=SUBTOTAL(9,H16:H218)` |
| 16 "KHỐI CHUNG CƯ" | 3 | `=SUBTOTAL(9,H17:H154)` |
| 17 "PHẦN XÂY DỰNG" | 4 | `=SUBTOTAL(9,H18:H68)` |
| 18 "Phần kết cấu" | 5 | `=SUBTOTAL(9,H19:H31)` |
| 32 "Phần xây, trát" | 5 | `=SUBTOTAL(9,H33:H35)` |

- Dòng chi tiết **giữ nguyên** (form chỉ ghi vào dòng thuộc cấp đã chọn).
- Muốn chỉ làm một số cấp (vd chỉ cấp 4, 5) thì chỉ chọn các cấp đó.
- Ô đích đã có dữ liệu → form hỏi trước khi ghi đè. Cột Cấp có chữ → form báo các dòng lỗi và hỏi có làm tiếp không.

### Chọn loại hàm nào

| Loại hàm | Khi nào dùng |
|---|---|
| **SubTotal(9)** — nên dùng | Bảng nhiều cấp. `SUBTOTAL` **tự bỏ qua các ô `SUBTOTAL` khác** trong phạm vi, nên dòng cấp 1 cộng cả các dòng cấp 2, 3… bên trong mà **không bị cộng trùng** |
| **SubTotal(109)** | Như trên, nhưng **bỏ cả dòng đang ẩn** (dòng bị ẩn, bị lọc hoặc thu gọn nhóm). Dùng khi muốn tổng thay đổi theo dòng đang hiện |
| **Sum** | Chỉ dùng khi bảng **có 1 cấp**, hoặc chỉ chọn cấp thấp nhất. Bảng nhiều cấp mà dùng `SUM` thì dòng cấp trên **cộng trùng** cả số liệu đã nằm trong dòng tổng cấp dưới |
| **Average / Min / Max** | Trung bình / nhỏ nhất / lớn nhất của dòng con. Bảng nhiều cấp thì phạm vi cũng gồm cả dòng tổng cấp dưới — nên chỉ chọn cấp thấp nhất |
| **ListGop** | Nối chữ của các dòng con thành một chuỗi (hàm tự tạo `TTListGop`), vd gộp danh sách vị trí |

---

## 5. Tạo hàm nhanh trong vùng chọn

Dùng khi chỉ muốn làm **một đoạn** của bảng, trên **một cột**:

1. Trên sheet, chọn vùng ở cột cần ghi hàm, từ dòng đầu đến dòng cuối của đoạn đó (vd `H17:H68`).
2. Chọn loại hàm, bấm **Tạo hàm nhanh**.

Form tự lấy dòng đầu / cuối theo vùng chọn, **chọn hết các cấp**, đặt cột dữ liệu = cột ghi hàm = cột của vùng chọn rồi ghi hàm. Cột Cấp trong vùng có chữ thì form báo dòng lỗi trước.

---

## 6. Xóa hàm

Xóa công thức ở **cột ghi hàm**, tại các dòng thuộc **cấp đã chọn**, trong khoảng **Dòng đầu – Dòng cuối**. Dòng chi tiết và dòng thuộc cấp không chọn giữ nguyên.

Dùng khi muốn làm lại với loại hàm khác: Xóa hàm → đổi loại hàm → Tạo hàm. (Tạo hàm đè lên cũng được, form sẽ hỏi ghi đè.)

---

## 7. Tạo / Hủy nhóm (Group)

Nhóm dòng giúp thu gọn bảng dài, chỉ xem các dòng tổng.

1. **Chọn cấp** muốn tạo nhóm (thường chọn hết).
2. Bấm **Tạo /Hủy nhóm**.

Form **hủy mọi nhóm cũ trên sheet**, rồi với mỗi cấp đã chọn, nhóm các dòng có cấp **lớn hơn** cấp đó vào dưới dòng tổng. Dòng tổng nằm **phía trên** nhóm của nó.

Bên trái sheet hiện thanh nhóm: bấm **−** để thu gọn, **+** để mở một nhóm; bấm các số **1 2 3…** ở góc trên để xem tới cấp tương ứng.

Ví dụ chọn hết 5 cấp, bấm số **5**: chỉ còn các dòng tổng, ẩn hết dòng chi tiết.

![Nhóm theo cấp, xem tới cấp 5](HinhTaoHam/23_TaoHam_Nhom.png)

Bấm số **3**: chỉ còn các dòng cấp 1–3.

![Nhóm theo cấp, xem tới cấp 3](HinhTaoHam/23b_TaoHam_Nhom3.png)

- **Hủy nhóm**: bỏ chọn hết cấp (kích đúp vào danh sách) rồi bấm **Tạo /Hủy nhóm** → form chỉ hủy nhóm.
- Thêm / xóa dòng hoặc đổi số cấp xong thì bấm lại để nhóm lại cho đúng.

---

## 8. Tạo lọc in theo cấp

Cột **Lọc in** (mã dòng 3 `LocIn`, tiêu đề "In") quyết định dòng nào được in khi dùng nút **Lọc in 1** (nhóm Điều hướng & lọc) hoặc in theo danh sách. Thường bạn chỉ muốn in **một số công việc**, nhưng vẫn phải in kèm các dòng tổng chứa chúng. Nút **Tạo lọc in** làm việc đó:

1. Ở các **dòng chi tiết** cần in, gõ `1` vào cột Lọc in (dòng không in để trống).
2. Kiểm tra ô **Tên cột** (lọc in) trên form (form tự điền theo mã `LocIn`).
3. Bấm **Tạo lọc in**.

Form ghi vào **mọi dòng tổng** công thức: *bằng 1 nếu có ít nhất một dòng con được in, ngược lại bằng 0*. Ví dụ dòng 18 (cấp 5): `=IF(SUM(K19:K31)>0,1,0)`.

![Kết quả Tạo lọc in](HinhTaoHam/24_TaoHam_LocIn.png)

Trong hình: chỉ đánh `1` ở 3 dòng chi tiết (khung xanh) → các dòng tổng chứa chúng (Phần kết cấu, Phần xây trát, PHẦN XÂY DỰNG, KHỐI CHUNG CƯ…) tự thành `1`; các nhóm không có dòng nào in (Phần ốp, lát…) thành `0`. Sau đó bấm **Lọc in 1** để lọc ra đúng các dòng cần in.

> Chỉ cần tạo lọc in **một lần**. Sau này đổi dòng chi tiết nào in / không in thì chỉ sửa số `1` ở dòng chi tiết, các dòng tổng tự tính lại.

---

## 9. Lưu ý và lỗi thường gặp

| Hiện tượng | Nguyên nhân và cách xử lý |
|---|---|
| Danh sách **Chọn cấp** trống | Ô **Cột phân cấp** trống hoặc sai cột; hoặc Dòng cuối không lớn hơn Dòng đầu; hoặc cột Cấp không có số nào |
| Báo "phân cấp không hợp lệ tại dòng…" | Cột Cấp có **chữ** ở các dòng đó (vd `5a`, dấu cách lạ). Sửa thành số hoặc để trống. Có thể chọn tiếp tục — dòng lỗi được xem như dòng chi tiết |
| Tổng cấp trên lớn gấp đôi, gấp ba | Dùng `Sum` cho bảng nhiều cấp → cộng trùng. Đổi sang `SubTotal(9)` |
| Phạm vi hàm sai (thiếu / thừa dòng) | Dòng chi tiết lại có số ở cột Cấp, hoặc dòng tổng ghi sai cấp. Nhớ quy tắc: cấp *k* dừng ở dòng kế tiếp có cấp ≤ k |
| Dòng tổng không có công thức | Dòng đó không có dòng con (dòng ngay dưới có cấp ≤ cấp của nó), hoặc chưa chọn cấp đó |
| Sheet đang lọc bị mất lọc | Form tự **bỏ lọc** sheet để đọc đủ các dòng. Lọc lại sau khi làm xong |
| Báo "Chưa chọn phân cấp" | Chưa chọn cấp nào trong danh sách Chọn cấp |
| `#NAME?` ở dòng tổng khi dùng ListGop | File chưa có hàm tự tạo: bấm **Hồ sơ KCS → Công cụ KCS → Update link hàm tự tạo** |

---

Video hướng dẫn: nút **Youtube**; hỏi đáp: nhóm **Zalo** (tab CBT.QCQS → Phần mềm và hỗ trợ → Hỗ trợ).

</div>
