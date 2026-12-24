<div lang="vi">

# Hướng dẫn form Nhập máy, thiết bị

> **Chữ trên trang bị đổi lạ** (vd "bản in" thành "bản trong")? Trình duyệt đang **tự dịch** trang: bấm biểu tượng dịch ở thanh địa chỉ → **Hiện bản gốc**, chọn **Không bao giờ dịch trang web này**, rồi tải lại trang (`Ctrl + F5`).

> Mở form: tab **CBT.QCQS → nhóm Hồ sơ KCS → Công cụ KCS → Nhập máy, thiết bị**.
> Mở trang này: **Công cụ KCS → Hướng dẫn nhập máy, thiết bị**, hoặc nút **?** góc trên phải form.
> Máy nhập ở đây được Update sheet đưa vào nhật ký đúng ngày làm việc — xem [Hướng dẫn tạo nhật ký, Bước 6](HuongDanNhatKy.md#bước-6-nhập-máy-thiết-bị-không-bắt-buộc).
> Các hướng dẫn khác: [Mục lục hướng dẫn](MucLucHuongDan.md).

---

## Mục lục

- [1. Chuẩn bị](#1-chuẩn-bị)
- [2. Mở form](#2-mở-form)
- [3. Các phần của form](#3-các-phần-của-form)
- [4. Thêm máy cho nhiều dòng](#4-thêm-máy-cho-nhiều-dòng)
- [5. Sửa số lượng, xóa, đổi tên máy](#5-sửa-số-lượng-xóa-đổi-tên-máy)
- [6. Chép dòng trên, thay cả ô, hoàn tác](#6-chép-dòng-trên-thay-cả-ô-hoàn-tác)
- [7. Gợi ý từ điển máy thi công](#7-gợi-ý-từ-điển-máy-thi-công)
- [8. Cách ghi trong ô](#8-cách-ghi-trong-ô)
- [9. Lỗi thường gặp](#9-lỗi-thường-gặp)

---

## 1. Chuẩn bị

**Cột nhập máy:** ở sheet danh mục công việc, cột máy có mã dòng 3 `NhapMayThietBi` (gán bằng **Gán mã**). Sheet cũng nên có cột `TenCV` (tên công việc) để form gợi ý máy theo từ điển.

| Ô của cột `NhapMayThietBi` | Ghi gì |
|---|---|
| Dòng 1 | **Tên sheet danh mục máy**, ví dụ `DM.MayTB`. Sheet ở file khác: ghi đường dẫn file vào ghi chú (comment) của ô này. Để trống thì vẫn dùng form được, chỉ không có khung danh mục |
| Dòng 2 | **Tiêu đề cột tên máy** trong sheet danh mục, ví dụ `Tên máy, thiết bị`. Chọn bằng Gán mã hoặc ô **Tên máy** trên form. Để trống thì form tự nhận cột tên |
| Dòng 3 | `NhapMayThietBi` |

![Sheet nhập máy: dòng 1 tên sheet danh mục, dòng 2 tiêu đề cột tên máy](HinhNhapMay/02_SheetTruoc.png)

**Sheet danh mục máy:** sheet theo quy ước cấu trúc (3 dòng đầu `TenSheet` / `TieuDe` / `KyHieu` ở cột đầu mục, mốc `Start` / `End`), mỗi dòng 1 máy. Chỉ cần tiêu đề ở dòng 2, không bắt buộc mã dòng 3.

![Sheet danh mục máy DM.MayTB](HinhNhapMay/01_DanhMuc.png)

- **Cột tên máy:** cột có tiêu đề bằng ô dòng 2 của cột `NhapMayThietBi`. Ô đó trống thì form lấy cột mã `TenMayTB`, `TenCV` hoặc `TenVT`, không có thì cột đầu tiên có tiêu đề chứa chữ "Tên".
- **Cột đơn vị:** cột ngay bên phải cột tên máy (sheet có cột mã `DonViMayTB` thì lấy cột đó).
- Dòng máy: từ sau mốc `Filter` (không có thì sau `Start`) đến trước `End`. Tên trùng chỉ lấy 1 lần.

## 2. Mở form

1. Chọn các dòng cần nhập máy. **Chọn ở cột nào cũng được** (tên công việc, ngày…), chọn rời nhiều vùng bằng Ctrl. Form luôn ghi vào ô cột `NhapMayThietBi` của các dòng đó, bỏ dòng ẩn và dòng ngoài vùng dữ liệu.
2. Bấm **Công cụ KCS → Nhập máy, thiết bị**. Hoặc chọn ô cột `NhapMayThietBi`, mở **Gán mã**, kích đúp dòng **▶ Mở form Nhập máy, thiết bị**.

Form để mở trong lúc làm việc (vẫn chọn ô trên Excel được). Chọn dòng khác thì bấm **Lấy dòng đang chọn** — nút đổi màu vàng khi vùng chọn trên Excel đã khác vùng form đang làm. Sheet có nhiều cột `NhapMayThietBi`: nút **Đổi cột** chuyển qua lại.

## 3. Các phần của form

![Form Nhập máy, thiết bị](HinhNhapMay/03_Form.png)

| Số | Phần | Dùng để |
|---|---|---|
| 1 | **Ô đang chọn** | Các ô sẽ ghi, ví dụ `F6, F9 (2 ô) - cột F (DMXD)` |
| 2 | **Máy thiết bị sheet …** (khung phía bên trái) | Máy trong sheet danh mục. Ô **Tìm** để lọc. Dấu `√` = máy đang có trong khung ở giữa |
| 3 | **Tên máy / Đơn vị** | Chọn cột tên máy (form ghi tiêu đề vào dòng 2 của cột `NhapMayThietBi`) và cột đơn vị (chỉ dùng lúc form đang mở) trong sheet danh mục |
| 4 | **→ / ←** | Đưa máy đang chọn ở khung phía bên trái / phía bên phải vào khung ở giữa (kích đúp máy cũng được) |
| 5 | **Máy thiết bị hiện có** (khung ở giữa) | Máy đang có trong các ô + máy vừa thêm. Cột: SL, ĐV, tên (`*` = không có trong danh mục), **Ô có** (`1/2` = 1 trong 2 ô có máy này; `+2` = sẽ thêm vào 2 ô), **TT** (`+` thêm, `S` sửa, `X` xóa), **Nguồn** (Ô / DM danh mục / TĐ từ điển) |
| 6 | **Tên, SL, ĐV** và các nút | Sửa máy đang chọn trong khung ở giữa: +1 / −1, **Bỏ** số lượng, **Xóa**, **Giữ lại**, **↑ ↓** đổi thứ tự |
| 7 | **Máy thiết bị từ điển** (khung phía bên phải) | Máy gợi ý theo tên công việc của các dòng (cột cuối = số dòng được gợi ý); **Tất cả** = mọi máy trong từ điển |
| 8 | Dòng tóm tắt từ điển | Ví dụ "Cột C: 5 khớp, 1 mơ hồ". Rê chuột vào để xem các ô mơ hồ / chưa khớp |
| 9 | Hàng nút cuối | **Ghi vào ô**, **Hoàn tác**, **Chép dòng trên**, **Bỏ thay đổi**, ô tích **Thay cả ô**, dòng cho biết trước sẽ thêm / sửa / xóa bao nhiêu, **Đóng** |
| 10 | Dòng hướng dẫn | Rê chuột lên nút / ô bất kỳ để xem giải thích; sau mỗi thao tác hiện kết quả |
| 11 | **?** | Mở trang này |

Hai ô tích **Tất cả** và **Chỉ thêm vào dòng được gợi ý** được nhớ cho lần mở sau.

## 4. Thêm máy cho nhiều dòng

1. Chọn các dòng (ví dụ dòng 2 và 5: Ctrl + bấm ô `C6`, `C9`), mở form.
2. Ở khung phía bên trái, bấm máy cần thêm (Ctrl / Shift để chọn nhiều), bấm **→**. Máy vào khung ở giữa với trạng thái `+`, đơn vị lấy theo danh mục, chưa có số lượng.
3. Gõ số lượng vào ô **SL** (ví dụ `0,5`). Nhấn Enter chỉ chốt số, **chưa ghi** vào ô.
4. Bấm **Ghi vào ô**.

Máy thêm (`+`) được **cộng** vào ô đã có máy đó, ô chưa có thì thêm vào cuối. Máy thêm không có số lượng thì chỉ ghi tên.

## 5. Sửa số lượng, xóa, đổi tên máy

Khung ở giữa liệt kê máy **đang có** trong các ô đã chọn (cột **Ô có** cho biết bao nhiêu ô có máy đó). Bấm một máy rồi:

- **Sửa số lượng:** gõ số mới vào **SL**. Số này **đặt lại** số lượng ở các ô có máy (trạng thái `S`), không cộng thêm. Ô SL hiện `SL ≠` khi các ô đang có số lượng khác nhau. Kích đúp máy trong khung ở giữa thì con trỏ nhảy vào ô SL.
- **Đổi tên / đơn vị:** sửa ô **Tên** / **ĐV** (trạng thái `S`).
- **Xóa:** bấm **Xóa** hoặc phím Delete — máy đánh dấu `X`, bị bỏ khỏi ô khi ghi. **Giữ lại** = bỏ đánh dấu sửa / xóa.
- **Đổi thứ tự** máy trong ô: **↑ / ↓**.

Ví dụ: thêm Máy đầm dùi 0,5 ca (`+`), Máy trộn bê tông từ 0,5 lên 1 ca (`S`), xóa Máy đầm bàn (`X`). Dòng cạnh nút Ghi báo "Ghi vào 2 ô: thêm 1, sửa 1, xóa 1".

![Đang sửa trong khung ở giữa](HinhNhapMay/04_FormSua.png)

Sau khi bấm **Ghi vào ô**:

![Kết quả trên sheet](HinhNhapMay/05_SheetSau.png)

## 6. Chép dòng trên, thay cả ô, hoàn tác

- **Chép dòng trên:** làm các ô đang chọn giống ô có máy gần nhất phía trên dòng chọn đầu tiên (bỏ dòng ẩn): máy đã có thì đặt lại số lượng như ô trên, ô chưa có thì thêm, thứ tự theo ô trên. Máy khác trong ô vẫn giữ. Bấm Ghi vào ô để ghi.
- **Thay cả ô:** tích ô này rồi Ghi — mọi ô đang chọn thành **đúng** danh sách khung ở giữa (máy `X` bị bỏ, máy không có trong khung ở giữa cũng mất). Form hỏi lại trước khi ghi.
- **Bỏ thay đổi:** bỏ mọi sửa trong khung ở giữa, nạp lại theo nội dung ô.
- **Hoàn tác:** trả các ô về trước lần ghi gần nhất; bấm tiếp để lùi thêm, tối đa 10 lần ghi. Hoàn tác chỉ có khi form còn mở.

## 7. Gợi ý từ điển máy thi công

Khung phía bên phải dùng từ điển máy thi công `TuDienMTC` (định mức TT 38/2026/TT-BXD), đọc tên công việc ở cột `TenCV` của từng dòng đang chọn:

- Máy gợi ý cho nhiều dòng đứng trên; cột cuối = số dòng được gợi ý (`1/6`).
- Bấm 1 máy: dòng hướng dẫn hiện nhóm máy, mã định mức, hao phí và các ô được gợi ý.
- Tích **Tất cả** để chọn máy ngoài danh sách gợi ý; ô **Tìm** tìm cả tên gọi khác.
- Máy từ điển trùng tên với danh mục thì lấy tên + đơn vị của danh mục; không có trong danh mục thì đơn vị `ca` và có dấu `*`.
- Tích **Chỉ thêm vào dòng được gợi ý** thì máy từ điển chỉ ghi vào những dòng được gợi ý máy đó (ví dụ đầm dùi chỉ vào dòng bê tông).

![Bấm máy ở khung phía bên phải: xem định mức](HinhNhapMay/06_TuDien.png)

Muốn sửa từ khóa từ điển cho công trình: chèn sheet `TuDienMTC` (QC Form → NHẬT KÝ THI CÔNG) vào file rồi sửa — form ưu tiên sheet trong file.

## 8. Cách ghi trong ô

Form ghi theo đúng cách nhập tay (gõ tay vào ô cũng được):

```
Máy đào 1,25 m3 (2 ca), Đầm dùi 1,5 kW (1,5 giờ + 1), Máy phát điện
```

- Các máy cách nhau dấu phẩy; số lượng trong ngoặc ở cuối tên, có thể kèm đơn vị; nhiều đơn vị nối bằng `+`.
- Ngoặc không bắt đầu bằng số (ví dụ `(dự phòng)`) là một phần của tên.
- Cộng số lượng: cùng đơn vị thì cộng (đơn vị không phân biệt hoa thường), khác đơn vị thì nối `+`. Số giữ như gõ (`0,5`).

## 9. Lỗi thường gặp

| Hiện tượng | Cách xử lý |
|---|---|
| Khung phía bên trái trống, tên khung "Máy thiết bị sheet (chưa có)" | Dòng 1 của cột `NhapMayThietBi` trống — ghi tên sheet danh mục |
| "Không thấy sheet danh mục …" | Tên sheet ở dòng 1 sai, hoặc sheet ở file khác mà chưa ghi đường dẫn vào ghi chú ô dòng 1 |
| "Sheet … không theo quy ước cấu trúc" | Sheet danh mục thiếu 3 dòng đầu `TenSheet` / `TieuDe` / `KyHieu` — bấm Update sheet ở sheet đó |
| Khung phía bên trái hiện sai cột (ghi chú, đơn vị… thay cho tên máy) | Chọn lại ô **Tên máy** dưới khung phía bên trái |
| Không có đơn vị / đơn vị sai | Cột bên phải cột tên không phải cột đơn vị — chọn ở ô **Đơn vị**, hoặc đặt mã `DonViMayTB` ở dòng 3 cột đơn vị của sheet danh mục |
| "Sheet … không có cột mã dòng 3 NhapMayThietBi", hoặc tên khung ở giữa ghi "Chưa có mã cột NhapMayThietBi tại dòng 3" | Sheet chưa có cột để ghi máy — gán mã `NhapMayThietBi` ở dòng 3 cột máy (Gán mã), rồi bấm **Lấy dòng đang chọn** |
| Gán mã ở ô dòng 3 không thấy `NhapMayThietBi` (dòng 1 đã ghi tên sheet danh mục) | Từ bản `v2026121601`: mã nằm trong nhóm **MÃ ĐẶC BIỆT** ở đầu danh sách. Bản cũ hơn: gõ tay `NhapMayThietBi` vào ô dòng 3, hoặc gán mã khi dòng 1 còn trống rồi mới ghi tên sheet |
| Nút **Lấy dòng đang chọn** màu vàng | Vùng chọn trên Excel đã đổi — bấm nút để làm tiếp với các dòng mới |
| Khung phía bên phải trống | Sheet không có cột `TenCV`, hoặc tên công việc không khớp từ điển — tích **Tất cả** để chọn máy |
| "Không ghi được ô … (sheet khóa?)" | Bỏ bảo vệ sheet (Review → Unprotect Sheet) |

</div>
