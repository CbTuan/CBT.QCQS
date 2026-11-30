# Hướng dẫn tạo nhật ký thi công bằng add-in CBT.QCQS

Nhật ký thi công được **tự ghép từ các danh mục bạn đã lập** (danh mục nghiệm thu, vật liệu, ngày nghỉ…). Bạn không phải gõ lại nội dung từng ngày: chỉ cần ghi đúng **ngày** và **phân loại** ở danh mục, bấm **Update sheet**, rồi in.

Các sheet mẫu dùng trong hướng dẫn có sẵn trong file `AddinQSQCCBTKemTheo.xls` (tải bằng **Phần mềm và hỗ trợ → Hỗ trợ → Tải QC/QS Form**, đặt cùng thư mục với add-in).

---

## Mục lục

1. [Nhật ký được tạo như thế nào](#1-nhật-ký-được-tạo-như-thế-nào)
2. [Bước 1 — Chèn các sheet mẫu](#bước-1--chèn-các-sheet-mẫu)
3. [Bước 2 — Thông tin dự án và bìa nhật ký](#bước-2--thông-tin-dự-án-và-bìa-nhật-ký)
4. [Bước 3 — Ghi ngày và phân loại trong các danh mục](#bước-3--ghi-ngày-và-phân-loại-trong-các-danh-mục)
5. [Bước 4 — Khai báo ngày nghỉ](#bước-4--khai-báo-ngày-nghỉ-nghilist)
6. [Bước 5 — Lập bảng tổng hợp nhật ký NK.List và Update](#bước-5--lập-bảng-tổng-hợp-nhật-ký-nklist-và-update-sheet)
7. [Bước 6 — Điền máy thi công tự động](#bước-6--điền-máy-thi-công-tự-động)
8. [Bước 7 — Xem và in nhật ký](#bước-7--xem-và-in-nhật-ký-nkin)
9. [Nhật ký viết tay](#nhật-ký-viết-tay-nkviettay)
10. [Lỗi thường gặp](#lỗi-thường-gặp)

---

## 1. Nhật ký được tạo như thế nào

```
 XD.List  (nghiệm thu công việc)  ── cột "Nhật ký" ──┐
 DV.List  (vật liệu đầu vào)      ── cột "Nhật ký" ──┤
 Nghi.List (ngày nghỉ)            ── cột "Nhật ký" ──┤
                                                     ▼
                     NK.List  — mỗi dòng = 1 ngày nhật ký
                     (thời tiết, nhân lực, máy, + "Nhật ký tổng")
                                                     │  chọn 1 ngày
                                                     ▼
                     NK.in   — trang nhật ký của ngày đó  ──►  In nhiều sheet / PDF
```

- Mỗi sheet danh mục có một cột **Nhật ký** (mã dòng 3 `NhatKy`). Khi Update, add-in ghi vào cột này: *ngày bắt đầu – ngày kết thúc – phân loại 1 – phân loại 2 – vị trí dòng – nội dung*.
- Sheet **NK.List** có các cột lấy về từ từng danh mục (dòng 1 ghi tên sheet nguồn: `DV.List`, `XD.List`, `Nghi.List`) và cột **Nhật ký tổng** (`NhatKys`) gộp tất cả, **bỏ các việc rơi vào ngày nghỉ**.
- Sheet **NK.in** là trang in: chọn ngày nào ở NK.List thì NK.in hiện nội dung ngày đó, nhóm theo phân loại.

> Ba dòng đầu của mỗi sheet (TenSheet / TieuDe / KyHieu) là mã để add-in nhận biết cột. **Không xóa, không đổi chữ ở dòng 3.**

---

## Bước 1 — Chèn các sheet mẫu

1. Lưu file Excel của công trình trước (add-in yêu cầu file đã lưu).
2. Chọn sheet muốn chèn phía sau, bấm tab **CBT.QCQS → QC Form**, chọn các mẫu:

| Nhóm trong menu | Sheet mẫu | Dùng để |
|---|---|---|
| DỮ LIỆU CHUNG | `ThongTin` | Tên dự án, gói thầu, địa điểm, các bên |
| DỮ LIỆU CHUNG | `Nghi.List` | Danh mục ngày nghỉ (lễ, mưa, bão…) |
| NHẬT KÝ THI CÔNG | `NK.Bia1`, `NK.Bia2` | Bìa nhật ký |
| NHẬT KÝ THI CÔNG | `NK.List` | Bảng tổng hợp nhật ký theo ngày |
| NHẬT KÝ THI CÔNG | `NK.in` | Trang in nhật ký |
| NHẬT KÝ THI CÔNG | `TuDienMTC` | Từ điển công việc – máy thi công (không bắt buộc) |
| VẬT LIỆU ĐẦU VÀO | `DV.List` | Danh mục lấy mẫu, nghiệm thu vật liệu |
| THI CÔNG XÂY DỰNG | `XD.List` | Danh mục nghiệm thu công việc, giai đoạn, hoàn thành |

> **Giữ nguyên tên sheet** (`NK.List`, `NK.in`, `Nghi.List`…) vì các sheet tham chiếu nhau theo tên. Nếu đổi tên thì phải sửa cả ô tên sheet ở dòng 1 của sheet liên quan.

---

## Bước 2 — Thông tin dự án và bìa nhật ký

Điền cột **Nội dung 1 / Nội dung 2** của sheet `ThongTin`. Bìa `NK.Bia1`, `NK.Bia2` và phần đầu `NK.List` tự lấy từ đây (theo mã ở cột đầu: `da` = dự án, `gt` = gói thầu, `dd` = địa điểm, `cdt` = chủ đầu tư…).

![Sheet ThongTin](HinhNhatKy/00_ThongTin.png)

![Bìa nhật ký NK.Bia1](HinhNhatKy/06_NKBia1.png)

Sửa **Quyển số** trực tiếp trên bìa.

---

## Bước 3 — Ghi ngày và phân loại trong các danh mục

Ví dụ sheet `XD.List`:

![Sheet XD.List](HinhNhatKy/01_XDList.png)

**a) Cột ngày nào được đưa vào nhật ký**

Nhìn hai dòng **PhanLoai1 / PhanLoai2** (dòng 5–6, phía trên tiêu đề):

- Cột có ghi mã ở dòng PhanLoai1 là cột ngày của nhóm việc đó. Trong mẫu: cột *Bắt đầu*, *Kết thúc* (Ngày thi công) ghi `ThiCong`; cột *Ngày N.Thu* ghi `NTCV`.
  - Nhóm có 2 cột → mỗi việc ghi nhật ký **từ ngày bắt đầu đến ngày kết thúc** (mỗi ngày đều có).
  - Nhóm có 1 cột → chỉ ghi vào đúng ngày đó.
  - Không gắn quá 2 cột cho cùng một mã (add-in sẽ bỏ qua nhóm và cảnh báo).
- Sheet không có dòng phân loại thì dùng cặp cột có mã dòng 3 là `BatDau` / `KetThuc`.

**b) Nội dung ghi vào nhật ký** = cột *Đối tượng nghiệm thu* (`TenCV`) + *Vị trí* (`ViTri`).

**c) Phân loại của từng việc** — cột **Phân loại 1 / Phân loại 2** bên phải bảng:

- **Phân loại 1** = loại công việc, là tiêu đề cấp 1 trong trang nhật ký: `KhoiCong`, `ThiCong`, `LMTN` (lấy mẫu thí nghiệm), `CKTN`, `KQTN`, `NTDV`, `NTCV`, `NTGD`, `NTHT`…
- **Phân loại 2** = hạng mục, là tiêu đề cấp 2: `TatCa`, `KhoiCC/XD`, `KhoiCC/ME`, `HaTang`…
- Ô để trống → lấy theo mã ghi ở dòng PhanLoai1 / PhanLoai2 của nhóm cột ngày.
- Danh sách mã và tiêu đề in ra nằm trong bảng bên phải sheet `NK.in` (xem [Bước 7](#bước-7--xem-và-in-nhật-ký-nkin)). Thêm mã mới thì thêm vào bảng đó.

**d) Dòng tổng hợp** (có số cấp ở cột *Cấp* – `PhanCap`, ví dụ dòng "PHẦN CHUNG TOÀN CÔNG TRÌNH") **không** đưa vào nhật ký.

`DV.List` làm tương tự (ngày lấy mẫu, chứng kiến thí nghiệm, kết quả thí nghiệm, nghiệm thu vật liệu).

> Bạn không phải gõ gì vào cột **Nhật ký** của danh mục: cột này do add-in ghi khi Update sheet.

---

## Bước 4 — Khai báo ngày nghỉ (`Nghi.List`)

![Sheet Nghi.List](HinhNhatKy/02_NghiList.png)

- Mỗi dòng một đợt nghỉ: **Nội dung nghỉ**, **Bắt đầu**, **Kết thúc** (nghỉ 1 ngày: chỉ cần ghi Kết thúc).
- **Phân loại 1 / Phân loại 2 để trống = nghỉ cho tất cả.** Ghi mã thì chỉ nghỉ cho phần việc đó. Ví dụ `HaTang` = chỉ hạ tầng nghỉ mưa; `ThiCong` + `KhoiCC/XD` = chỉ thi công phần xây dựng khối chung cư nghỉ.
- Ngày nghỉ sẽ **che** các việc trùng ngày, trùng phân loại trong nhật ký tổng, và ghi dòng "Nghỉ …" vào nhật ký ngày đó.

---

## Bước 5 — Lập bảng tổng hợp nhật ký `NK.List` và Update sheet

Mỗi dòng là **1 ngày**. Ghi ngày đầu tiên ở cột *Ngày NK*, các dòng dưới dùng công thức `=ô trên + 1`. Kéo dài bảng tới hết thời gian thi công (chèn dòng **trước dòng `End`**).

![NK.List – phần nhập liệu](HinhNhatKy/03a_NKList_trai.png)

Điền theo ngày:

| Cột | Ghi gì |
|---|---|
| Thời tiết Sáng / Chiều | `Nắng`, `Mưa` (trang in tự đánh dấu X đúng ô) |
| Nhân lực Cán bộ / Công nhân | Số người |
| VSMT / ATLĐ / PCCC | `Tốt`, `Bình thường`, `Kém` |
| Các cột máy (cẩu tháp, máy đào…) | Số lượng máy; ghi `x` nếu chỉ muốn ghi tên máy, không ghi số |
| Máy, thiết bị | Công thức tự nối tên + số lượng từ các cột máy |
| Ý kiến, kiến nghị các bên | Ghi tay nếu có |

![NK.List – phần cột kỹ thuật bên phải](HinhNhatKy/03b_NKList_phai.png)

Các cột bên phải vùng in:

| Cột | Ý nghĩa |
|---|---|
| `LocIn` | `1` = in ngày này. Công thức mẫu tự bỏ trống những ngày nghỉ toàn bộ liên tiếp (`AB.`) |
| `TenSheet` | Sheet in cho dòng này (`NK.in`) |
| Quyển / Trang | Số quyển, số trang (trang tự tăng) |
| `LoaiNghi` | Add-in ghi loại nghỉ của ngày: `AB` = nghỉ toàn bộ, `AO` / `OB` / `OO` = nghỉ một phần; dấu `.` = giống ngày trước |
| Nhật ký tổng (`NhatKys`) | Add-in ghi: tất cả việc trong ngày sau khi bỏ phần bị nghỉ |
| `NhatKy` (dòng 1 `DV.List`, `XD.List`) và `NghiLam` (dòng 1 `Nghi.List`) | Lấy về từ các danh mục |

**Thêm một danh mục nguồn khác** (ví dụ `GiaoNhan.List`): chèn thêm một cột, dòng 1 ghi tên sheet nguồn, dòng 3 ghi `NhatKy`. Sheet nguồn phải có cột `NhatKy` (dòng 1 trống) và cột ngày như Bước 3.

### Bấm Update sheet

Đứng ở sheet **NK.List**, bấm **CBT.QCQS → Update sheet**. Add-in sẽ:

1. Update trước các sheet nguồn ghi ở dòng 1 (`Nghi.List`, rồi `DV.List`, `XD.List`…), tức là tự tạo lại cột Nhật ký của từng danh mục;
2. Lấy dữ liệu về NK.List theo ngày, ghép **Nhật ký tổng**, ghi **LoaiNghi**;
3. Hiện thông báo kết quả và **cảnh báo** nếu có, ví dụ: ô ngày không phải ngày, ngày bắt đầu sau ngày kết thúc, cột phân loại không khớp nhóm nào. Thông báo chỉ rõ ô cần sửa.

> Mỗi lần sửa danh mục hoặc ngày nghỉ, chỉ cần bấm **Update sheet tại NK.List** là các sheet nguồn cũng được cập nhật.

---

## Bước 6 — Điền máy thi công tự động

Không bắt buộc. Dùng khi muốn add-in tự gợi ý máy theo nội dung công việc (định mức TT 38/2026/TT-BXD).

1. Chèn sheet `TuDienMTC` (QC Form → NHẬT KÝ THI CÔNG → *Nhật ký – Từ điển máy thi công*) nếu muốn sửa từ khóa cho công trình của mình. Không chèn thì add-in dùng từ điển trong file kèm theo.

   ![Từ điển máy thi công TuDienMTC](HinhNhatKy/05_TuDienMTC.png)

2. Đứng ở sheet có cột Nhật ký tổng (NK.List), bấm **CBT.QCQS → Công cụ KCS → NK máy thi công**.
3. Trong bảng, xem nội dung từng ngày, lọc theo phân loại, bấm nút **điền máy thi công**. Tích ô "chỉ thi công" để chỉ xét các việc có phân loại `ThiCong`.
4. Kết quả ghi vào cột máy thiết bị (mã `DoTimMayThietBi`, chưa có thì add-in hỏi chỗ chèn):
   - ô nhật ký **tô vàng** = chưa khớp hoặc mơ hồ, nên xem lại;
   - ô máy **tô cam** = add-in lấy theo dòng gần nhất, cần kiểm tra;
   - danh sách việc chưa khớp ghi vào sheet `ChuaKhopMTC`. Thêm từ khóa vào `TuDienMTC` rồi bấm lại.

---

## Bước 7 — Xem và in nhật ký (`NK.in`)

![Trang in NK.in](HinhNhatKy/04a_NKin_mau.png)

**Xem một ngày:** ở `NK.List`, chọn dòng ngày cần xem rồi bấm **Chọn dòng** (nhóm Hồ sơ KCS). Ngày được ghi vào dòng `Select`, trang `NK.in` hiện nội dung ngày đó. Dùng **Tăng dòng / Giảm dòng** để chuyển sang ngày sau / trước (chỉ dừng ở những ngày có `LocIn`).

Mục **7. Nội dung công việc thực hiện trong ngày** tự nhóm theo phân loại: tiêu đề cấp 1 (`* Điều kiện khởi công:`), cấp 2 (`+ Tất cả các hạng mục:`), rồi từng việc. Có 20 dòng; dòng trống tự ẩn khi in.

**Đổi tiêu đề nhóm / thêm mã phân loại:** sửa bảng bên phải `NK.in`:

![Bảng phân loại trong NK.in](HinhNhatKy/04b_NKin_phanloai.png)

- Cột *Phân loại 1 / Phân loại 2* = mã dùng trong các danh mục; cột *Tiêu đề nhật ký* = chữ in ra.
- Không muốn in tiêu đề của phân loại nào thì xóa ô tiêu đề của mã đó.
- Việc chưa có phân loại được in dưới tiêu đề "Chưa phân loại 1 / 2" để bạn dễ phát hiện.

**In hàng loạt:** đứng ở `NK.List`, bấm **CBT.QCQS → In nhiều sheet**. Add-in in (hoặc xuất PDF / Word) sheet `NK.in` cho **mọi dòng có `LocIn = 1`**, mỗi ngày một trang. Muốn in một khoảng ngày thì lọc hoặc xóa `LocIn` các ngày khác.

---

## Nhật ký viết tay (`NK.VietTay`)

Mẫu trang nhật ký để trống (ngày …, thời tiết, nhân lực…) để in ra rồi ghi tay ở công trường. Chèn từ QC Form → NHẬT KÝ THI CÔNG → *Nhật ký – Viết tay*.

---

## Lỗi thường gặp

| Hiện tượng | Nguyên nhân / cách xử lý |
|---|---|
| Ô trên NK.in hoặc NK.List báo `#NAME?` | File chưa có hàm tự tạo hoặc còn link sang add-in cũ: bấm **Công cụ KCS → Update link hàm tự tạo**, rồi lưu file |
| Nhật ký tổng trống | Chưa bấm Update sheet **tại NK.List**; hoặc dòng 1 của cột `NhatKy` ghi sai tên sheet nguồn; hoặc danh mục chưa có ngày |
| Cảnh báo "khong tim thay cot ngay" | Sheet danh mục không có cột `BatDau` / `KetThuc` ở dòng 3 và cũng không có mã ở dòng PhanLoai1 / PhanLoai2 |
| Cảnh báo ô ngày sai | Ô ngày đang là chữ (ví dụ `20/1/2024` gõ theo định dạng máy khác). Gõ lại ngày hoặc dùng **Công cụ KCS → Xem lịch gán ngày** |
| Một việc bị mất khỏi nhật ký | Ngày đó có dòng nghỉ trùng phân loại trong `Nghi.List` (xem cột `LoaiNghi`); hoặc dòng việc có số ở cột *Cấp* nên bị xem là dòng tổng hợp |
| Việc in dưới "Chưa phân loại" | Dòng đó chưa có Phân loại 1/2, hoặc mã chưa có trong bảng phân loại của NK.in |
| Nhóm cột ngày bị bỏ qua | Một mã phân loại được gắn cho 3 cột ngày trở lên. Chỉ để 1 hoặc 2 cột |
| Cột Nhật ký của danh mục bị ghi đè | Cột có dòng 1 trống là cột do add-in tạo, sẽ ghi lại mỗi lần Update. Ghi chú tay thì đặt ở cột khác |

---

Video hướng dẫn: nút **Youtube** trong nhóm *Phần mềm và hỗ trợ*. Hỏi đáp: nhóm Zalo (cùng nhóm nút).
