# Hướng dẫn lập bảng tiến độ (form Tiến độ)

> Mở form: tab **CBT.QCQS → nhóm Hồ sơ KCS → Tiến độ**.
> Ví dụ trong trang dùng sheet mẫu `TienDo.CBT` có trong file `AddinQSQCCBTKemTheo.xls` (chèn vào file bằng **Hồ sơ KCS → QC Form → Tiến độ**, hoặc nút **Xem sheet mẫu** trên form). Tên sheet chỉ là ví dụ, bạn đặt tên tùy ý (xem [Cấu trúc sheet mục 1](HuongDanCauTrucSheet.md#ten-sheet)).

---

## Mục lục

- [1. Form này làm gì](#1-form-này-làm-gì)
- [2. Bắt đầu nhanh](#2-bắt-đầu-nhanh)
- [3. Cấu trúc sheet tiến độ](#3-cấu-trúc-sheet-tiến-độ)
- [4. Trang Gán mã](#4-trang-gán-mã)
- [5. Trang Tạo tiến độ: trình tự làm](#5-trang-tạo-tiến-độ-trình-tự-làm)
- [6. Trang Thiết lập: màu, viền, cỡ chữ](#6-trang-thiết-lập-màu-viền-cỡ-chữ)
- [7. Lưu ý và lỗi thường gặp](#7-lưu-ý-và-lỗi-thường-gặp)

---

## 1. Form này làm gì

Form **Tiến độ** dựng bảng tiến độ dạng biểu đồ ngang (Gantt) ngay trên sheet Excel, từ danh sách công việc có ngày bắt đầu / kết thúc:

| Việc | Kết quả |
|---|---|
| **Tạo MIN, MAX** | Dòng tổng của từng cấp tự lấy ngày bắt đầu sớm nhất, ngày kết thúc muộn nhất và số ngày của các dòng con |
| **Tạo tiêu đề** | Dòng năm / tháng / tuần / ngày phía trên vùng biểu đồ, theo ngày bắt đầu và số ngày mỗi cột |
| **Công việc thực hiện / kế hoạch** | Vẽ thanh ngang theo ngày của từng công việc; thanh kế hoạch tô nền phía sau để so sớm / muộn |
| **Nhân công, ca máy** | Biểu đồ cột tổng nhân công / ca máy theo thời gian |
| **Thiết lập** | Màu nền, màu chữ, viền theo cấp; màu cột ngày theo thứ và ngày lễ |

Mọi thanh và cột biểu đồ là **công thức trong ô**: sửa ngày, số nhân công thì biểu đồ tự đổi, không cần bấm lại.

---

## 2. Bắt đầu nhanh

1. Chèn sheet mẫu: **Hồ sơ KCS → QC Form → Tiến độ** (hoặc mở form → trang **Gán mã** → **Xem sheet mẫu**).
2. Ghi danh sách công việc giữa dòng tiêu đề và dòng `End`: tên, ngày bắt đầu, ngày kết thúc; dòng tổng ghi số cấp ở cột **Cấp**.
3. Bấm **Tiến độ** → trang **Tạo tiến độ** → lần lượt **Tạo MIN, MAX** → **Tạo tiêu đề…** → **Công việc thực hiện** (thêm **Công việc kế hoạch**, **Nhân công**, **Ca máy** nếu có).

![Bảng tiến độ sau khi chạy form](HinhTienDo/36_TienDo_KetQua.png)

---

## 3. Cấu trúc sheet tiến độ

Sheet tiến độ theo quy ước chung của add-in: **3 dòng mã ở đầu** và **cột đầu mục** (cột ngoài cùng bên trái, dòng 1–3 ghi `TenSheet` / `TieuDe` / `KyHieu`). Form tìm mọi cột, mọi vùng theo **mã**, không theo vị trí — chèn, xóa, đổi chỗ cột thoải mái miễn giữ mã.

![Phần trên sheet tiến độ](HinhTienDo/30_TienDo_CauTruc.png)

| Số | Vùng | Nội dung |
|---|---|---|
| ① | **Cột đầu mục** | Mã dòng: `Start`, `Title`, `Filter`, `End`, … (bảng 3.2) |
| ② | **Dòng 3** | Mã cột: `PhanCap`, `TenCV`, `BatDau`, … (bảng 3.1) |
| ③ | **Tiêu đề thời gian** | 4 dòng ngay trên dòng dữ liệu đầu: năm, tháng, tuần, ngày. Nút **Tạo tiêu đề** ghi các dòng này |
| ④ | **Vùng bảng tính** | STT, tên công việc, số ngày, bắt đầu, kết thúc |
| ⑤ | **Vùng biểu đồ** | Từ cột `SBieuDo` đến cột `EBieuDo`, mỗi cột là 1 mốc thời gian |

### 3.1. Mã cột (dòng 3)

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

### 3.2. Mã dòng (cột đầu mục)

| Mã | Dòng | Ghi chú |
|---|---|---|
| **`Title`** | Dòng đầu tiêu đề bảng | |
| **`Filter`** | Dòng cuối tiêu đề (đặt nút lọc) | Dữ liệu công việc bắt đầu **ngay sau** dòng này (không có Filter thì sau `Start`) |
| **`End`** | Dòng ngay sau công việc cuối | Phải có ít nhất 1 dòng công việc giữa Filter và End |
| **`EndPrint`** | Dòng ngay sau dòng in cuối | |
| `S-NC` … `E-NC` | Vùng biểu đồ nhân công | Cách nhau > 5 dòng; số dòng = số bậc trục đứng |
| `S-CM` … `E-CM` | Vùng biểu đồ ca máy | Như trên |
| `S-Nghi` … `E-Nghi` | Danh sách ngày lễ, ngày nghỉ | Ngày ghi ở **chính cột Bắt đầu / Kết thúc** (bảng ③ hình dưới) |

![Phần dưới sheet: biểu đồ nhân công, ca máy, ngày nghỉ](HinhTienDo/31_TienDo_CauTruc2.png)

| Số | Vùng | Nội dung |
|---|---|---|
| ① | `S-NC` … `E-NC` | Biểu đồ nhân công: trục đứng tự chia theo giá trị lớn nhất; dòng `0` là tổng nhân công từng cột thời gian |
| ② | `S-CM` … `E-CM` | Biểu đồ ca máy, cùng cách |
| ③ | `S-Nghi` … `E-Nghi` | Tên ngày lễ, số ngày, từ ngày, đến ngày — dùng để tô màu cột ngày nghỉ (mục 6) |

---

## 4. Trang Gán mã

Dùng khi tự lập sheet tiến độ hoặc sửa sheet có sẵn: **chọn 1 ô bất kỳ** trong cột (hoặc dòng) cần gán → bấm nút mã.

![Trang Gán mã](HinhTienDo/33_Form_GanMa.png)

- Khung **Nhập mã cột vào dòng 3**: ghi mã vào dòng 3 tại cột của ô đang chọn.
- Khung **Nhập mã dòng vào cột A**: ghi mã vào cột đầu mục tại dòng của ô đang chọn.
- **Mã chữ xanh là bắt buộc** để tạo bảng tiến độ; mã chữ đen chỉ cần cho phần tương ứng (kế hoạch, nhân công, ca máy, ngày nghỉ).
- Ô đã có mã khác → form hỏi có thay không.
- **Gán Lịch**: mở lịch để chọn ngày điền vào ô đang chọn.
- **Xem sheet mẫu**: chèn sheet `TienDo.CBT` vào file đang mở để tham khảo.

---

## 5. Trang Tạo tiến độ: trình tự làm

![Trang Tạo tiến độ](HinhTienDo/34_Form_TaoTienDo.png)

Khi mở, form tự đọc sheet: ngày bắt đầu biểu đồ, chênh ngày các cột, cột vùng biểu đồ (`I:CY`), dòng vùng nhân công – máy (`84:114`). Sửa mã trên sheet xong thì bấm **Refresh** để form đọc lại.

![Sheet trước khi vẽ: có công việc, vùng biểu đồ trống](HinhTienDo/32_TienDo_Truoc.png)

**Bước 1 — Tạo MIN, MAX.** Mọi dòng có số cấp nhận công thức:
- cột Bắt đầu = ngày **nhỏ nhất** (bỏ ô trống) của các dòng con,
- cột Kết thúc = ngày **lớn nhất**,
- cột Số ngày = Kết thúc − Bắt đầu + 1.

Phạm vi dòng con giống form Tạo hàm: dòng cấp *k* lấy các dòng bên dưới tới dòng kế tiếp có cấp ≤ *k*. Có cột kế hoạch (`BatDau0`, `KetThuc0`, `SoNgay0`) thì làm luôn cho các cột đó. Xong form báo các cột đã tạo hàm.

**Bước 2 — Tạo tiêu đề thời gian.** Khung **Ngày bắt đầu vẽ biểu đồ**:

| Ô | Ý nghĩa |
|---|---|
| Ngày/Tháng/Năm | Ngày của cột biểu đồ đầu tiên, gõ dạng `1/4/2023` |
| Chênh ngày các cột | `1` = mỗi cột 1 ngày, `7` = mỗi cột 1 tuần, `14` = 2 tuần… |
| Năm / Tháng / Tuần / Ngày (khung Nội dung text) | Chữ ghi kèm trước số ở dòng tiêu đề tương ứng, vd Tuần = `W` → `W13`, `W15`… |

Bấm **Tạo tiêu đề thời gian và định dạng các biểu đồ**: ghi 4 dòng năm / tháng / tuần / ngày, gộp ô cùng năm / cùng tháng, định dạng vùng biểu đồ công việc, nhân công, ca máy theo bảng màu ở trang Thiết lập.

**Bước 3 — Vẽ biểu đồ** (khung **Tạo hàm các biểu đồ**):

| Nút | Vẽ gì | Cần mã |
|---|---|---|
| **Công việc thực hiện** | Thanh ngang trong vùng `SBieuDo`–`EBieuDo` theo cột Bắt đầu / Kết thúc. Màu thanh theo cấp (cột **Chữ** của vùng vẽ biểu đồ, trang Thiết lập) | `BatDau`, `KetThuc` |
| **Công việc kế hoạch** | Tô nền (màu + kiểu vân **Màu nền biểu đồ gốc**) theo cột kế hoạch, nằm sau thanh thực hiện | `BatDau0`, `KetThuc0` |
| **Nhân công thực hiện** | Tổng nhân công các công việc đang chạy ở từng cột thời gian → cột biểu đồ trong vùng `S-NC`–`E-NC` | `NhanCong`, `S-NC`, `E-NC` |
| **Ca máy thực hiện** | Như trên với ca máy, vùng `S-CM`–`E-CM` | `CaMay`, `S-CM`, `E-CM` |

**Bước 4 — Co giãn cho vừa trang:**
- **Co giãn biểu đồ công việc** `<<` / `>>`: thu hẹp / giãn rộng các cột vùng biểu đồ (ô **Rộng** là độ rộng hiện tại).
- **Co giãn biểu đồ NC-Máy** `/\` / `\/`: giảm / tăng cao các dòng biểu đồ nhân công – ca máy (ô **Cao**).

> Ô **Cột** / **Dòng** trên form: kích đúp để lấy cột / dòng từ vùng đang chọn trên sheet.

---

## 6. Trang Thiết lập: màu, viền, cỡ chữ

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

## 7. Lưu ý và lỗi thường gặp

- **Lưu file dạng `.xlsx` / `.xlsm` trước khi bấm "Công việc kế hoạch".** File `.xls` (hoặc vừa Save As từ `.xls` mà chưa đóng mở lại — tiêu đề cửa sổ còn chữ *Compatibility Mode*) không chứa được công thức tô màu kế hoạch: add-in báo "File đang ở dạng .xls (Compatibility Mode)…" và không tô màu (add-in bản trước báo lỗi *Run-time error '5'*). Save As `.xlsx` / `.xlsm`, đóng và mở lại file rồi bấm lại. Các nút khác vẫn chạy với `.xls`.
- **"Sheet khong co dong cong viec"**: dòng `End` nằm ngay sau `Filter` / `Start` — chèn ít nhất 1 dòng công việc ở giữa.
- **"Hay kiem tra cac ma tai dong 3"**: thiếu mã bắt buộc (form liệt kê mã thiếu). Gán ở trang **Gán mã** rồi bấm **Refresh**.
- **"Ngay bat dau ve bieu do khong hop le"**: ô Ngày/Tháng/Năm trống hoặc sai dạng — gõ `ngày/tháng/năm`, vd `1/4/2023`.
- **Vùng nhân công / ca máy phải cách nhau > 5 dòng** giữa `S-NC` và `E-NC` (`S-CM` và `E-CM`).
- Thanh không hiện ở một số tháng: vùng biểu đồ ngắn hơn thời gian thi công — chèn thêm cột trước cột `EBieuDo`, rồi **Tạo tiêu đề** và vẽ lại.
- Ngày trong sheet phải là **ngày thật** của Excel (căn phải), không phải chữ.
- Sau khi đổi màu ở trang Thiết lập, bấm **Màu, cỡ vẽ biểu đồ** (vùng biểu đồ) hoặc **Màu nền / Màu chữ** (vùng bảng tính) để áp vào sheet; **Lưu màu** để giữ cho lần sau.
