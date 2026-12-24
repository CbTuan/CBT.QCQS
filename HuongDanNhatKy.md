<div lang="vi">

# Hướng dẫn tạo nhật ký thi công bằng add-in CBT.QCQS

> **Chữ trên trang bị đổi lạ** (vd "bản in" thành "bản trong")? Trình duyệt đang **tự dịch** trang: bấm biểu tượng dịch ở thanh địa chỉ → **Hiện bản gốc**, chọn **Không bao giờ dịch trang web này**, rồi tải lại trang (`Ctrl + F5`).

> Trang này dành cho người **mới làm lần đầu**. Đọc lần lượt từ trên xuống; mỗi bước có hình minh họa, ví dụ và kết quả mong đợi.
> Các sheet mẫu trong hình có sẵn trong file `AddinQSQCCBTKemTheo.xls` (tab **CBT.QCQS → Phần mềm và hỗ trợ → Hỗ trợ → Tải QC/QS Form**, đặt cùng thư mục với add-in). Tên sheet chỉ là ví dụ, bạn đặt tên tùy ý (xem [Cấu trúc sheet mục 1](HuongDanCauTrucSheet.md#ten-sheet)).

---

## Mục lục

- [Phần 0. Hiểu nhanh trong 1 phút](#phần-0-hiểu-nhanh-trong-1-phút)
- [Phần 1. Làm quen cấu trúc một sheet của add-in](#phần-1-làm-quen-cấu-trúc-một-sheet-của-add-in)
- [Phần 2. Form Gán mã — công cụ chọn mã](#phần-2-form-gán-mã--công-cụ-chọn-mã)
- [Bước 1. Chèn các sheet mẫu](#bước-1-chèn-các-sheet-mẫu)
- [Bước 2. Thông tin dự án và bìa nhật ký](#bước-2-thông-tin-dự-án-và-bìa-nhật-ký)
- [Bước 3. Lập danh mục công việc (XD.List, DV.List)](#bước-3-lập-danh-mục-công-việc-xdlist-dvlist)
- [Bước 4. Khai báo ngày nghỉ (Nghi.List)](#bước-4-khai-báo-ngày-nghỉ-nghilist)
  - [4.1 Kiểm tra việc gán trùng ngày nghỉ (CanhBaoNghi)](#41-kiểm-tra-việc-gán-trùng-ngày-nghỉ-cột-canhbaonghi)
- [Bước 5. Bảng ngày nhật ký (NK.List) và Update sheet](#bước-5-bảng-ngày-nhật-ký-nklist-và-update-sheet)
- [Bước 6. Nhập máy, thiết bị (không bắt buộc)](#bước-6-nhập-máy-thiết-bị-không-bắt-buộc)
  - [6.1 Tạo cột](#61-tạo-cột-nhập-máy-ở-sheet-danh-mục) · [6.2 Cách ghi](#62-cách-ghi-trong-ô) · [6.3 Vào nhật ký](#63-máy-vào-nhật-ký-thế-nào) · [6.4 Tổng hợp theo ngày](#64-cột-tổng-hợp-máy-theo-ngày-nhatkymaythietbi) · [6.5 Form](#65-form-nhập-máy-thiết-bị) · [6.6 Nhân lực](#66-nhân-lực-cột-nhanluc)
- [Bước 7. Xem và in nhật ký (NK.in)](#bước-7-xem-và-in-nhật-ký-nkin)
- [Tự lập một danh mục mới](#tự-lập-một-danh-mục-mới)
- [Câu hỏi thường gặp và lỗi](#câu-hỏi-thường-gặp-và-lỗi)

---

## Phần 0. Hiểu nhanh trong 1 phút

Nhật ký thi công thực chất là **danh sách các việc đã làm, xếp theo từng ngày**.

Trong hồ sơ chất lượng, bạn **đã có sẵn** danh sách đó: danh mục biên bản nghiệm thu công việc, danh mục lấy mẫu / nghiệm thu vật liệu… Mỗi dòng đều có ngày thi công, ngày nghiệm thu. Add-in chỉ việc:

1. đọc **ngày** và **loại việc** của từng dòng trong các danh mục;
2. xếp từng việc vào **đúng ngày** của nó;
3. **bỏ** những việc rơi vào ngày nghỉ (Tết, mưa bão…);
4. đưa ra **trang in** cho từng ngày, nhóm theo loại việc.

```
  Danh mục nghiệm thu công việc  (XD.List)  ─┐
  Danh mục vật liệu đầu vào      (DV.List)  ─┼──►  Bảng ngày nhật ký (NK.List)  ──►  Trang in (NK.in)
  Danh mục ngày nghỉ             (Nghi.List)─┘      mỗi dòng = 1 ngày                mỗi trang = 1 ngày
```

**Bạn chỉ cần làm 3 việc chính:**

| Việc | Ở đâu |
|---|---|
| Lập danh mục công việc: tên việc, vị trí, **ngày**, **phân loại** | `XD.List`, `DV.List` |
| Ghi các ngày nghỉ | `Nghi.List` |
| Ghi thời tiết, nhân lực, máy cho từng ngày | `NK.List` |

Sau đó bấm **Update sheet** tại `NK.List` và **In nhiều sheet**. Nội dung công việc từng ngày do add-in tự ghép.

---

## Phần 1. Làm quen cấu trúc một sheet của add-in

Mọi sheet danh mục của add-in có cùng một kiểu cấu trúc. Hiểu cấu trúc này một lần là dùng được mọi sheet. Ví dụ sheet `XD.List`:

![Các vùng của sheet XD.List](HinhNhatKy/07_XDList_Vung.png)

| Số | Vùng | Ý nghĩa | Ai ghi |
|---|---|---|---|
| ① | **3 dòng đầu** | Dòng 1 = lấy dữ liệu từ sheet nào (nếu có). Dòng 2 = tên cột cho dễ đọc. Dòng 3 = **mã cột**, để add-in biết cột nào là cột gì (`TenCV` = tên công việc, `ViTri` = vị trí, `PhanLoai1`, `NhatKy`…) | Đã có sẵn trong mẫu. **Không xóa, không sửa chữ ở dòng 3** |
| ② | **Cột A (cột đầu mục)** | Các mốc của sheet: `Select` (dòng đang chọn), `PhanLoai1` / `PhanLoai2` (dòng mốc phân loại), `Start`, `Title` (tiêu đề bảng), `Filter` (dòng lọc), `End` (dòng cuối). Mỗi dòng dữ liệu có mã dòng `M13`, `M14`… (công thức `="M"&ROW()`) | Đã có sẵn. Dòng mới chép từ dòng có sẵn sẽ tự có mã |
| ③ | **Dòng mốc phân loại** (dòng 5–6) | Cho biết **cột ngày nào** được đưa vào nhật ký và thuộc loại việc gì | Gán bằng form Gán mã (xem [Phần 2](#phần-2-form-gán-mã--công-cụ-chọn-mã)) |
| ④ | **Vùng dữ liệu** | Số biên bản, tên công việc, vị trí, ngày… — phần sẽ in ra | **Bạn gõ** |
| ⑤ | Cột **Cấp** | Ghi `1`, `2`, `3` ở dòng tiêu đề nhóm (vd "PHẦN CỌC"). Dòng nhóm để trống ngày nên không vào nhật ký; muốn bỏ dòng có ngày thì dùng [cột BoNhatKy](#37-bỏ-một-số-dòng-khỏi-nhật-ký-cột-bonhatky) | Bạn gõ ở dòng nhóm |
| ⑥ | Cột **Phân loại 1 / Phân loại 2** | Loại việc và hạng mục của từng dòng | Gán bằng form Gán mã |
| ⑦ | Cột **Nhật ký** | Add-in ghi khi Update sheet | **Add-in ghi — không gõ vào đây** |

> Các cột bên phải cột **Ghi chú** (từ cột Cấp trở đi) nằm **ngoài vùng in**: chỉ dùng để add-in xử lý, không in ra biên bản.

---

## Phần 2. Form Gán mã — công cụ chọn mã

Phần lớn các ô "mã" trong hướng dẫn này (phân loại, mã cột, tên sheet nguồn, mốc) **không cần gõ tay**. Bạn dùng nút **Gán mã** (tab CBT.QCQS → nhóm **Sheet** → **Gán mã**):

1. **Chọn ô** cần ghi mã. Có thể chọn **nhiều ô cùng lúc** (cả một khối cột Phân loại).
2. Bấm **Gán mã**. Form hiện **danh sách mã phù hợp với vị trí ô đang chọn**.
3. **Kích đúp** vào mã cần dùng → mã được ghi vào **tất cả các ô đang chọn**. Nếu có ô đã có dữ liệu, form hỏi trước khi ghi đè.

Mẹo khi dùng form:

- Form **vẫn mở** trong lúc bạn làm việc trên sheet. Chọn khối ô khác cùng loại rồi kích đúp tiếp, không cần mở lại.
- Chuyển sang ô loại khác (vd từ cột Phân loại 1 sang dòng 3) thì bấm **Refresh** để form nạp lại danh sách đúng cho ô mới.
- Danh sách dài thì gõ vào ô **And:** để lọc (gõ vài chữ của mã cần tìm).
- Nút **<<** / **>>**: thu nhỏ / mở rộng form.
- Dòng chữ phía trên danh sách cho biết mã sẽ ghi vào đâu, ví dụ *"Kích đúp để thêm vào cột U"*.

### Chọn ô ở đâu thì form liệt kê gì

| Ô đang chọn | Form liệt kê | Dùng khi |
|---|---|---|
| Cột **Phân loại 1 / Phân loại 2**, dòng dữ liệu (dòng 1 của cột ghi `NK.in`) | Mã phân loại lấy từ bảng phân loại của sheet `NK.in` | Gán loại việc / hạng mục cho từng công việc — [Bước 3](#bước-3-lập-danh-mục-công-việc-xdlist-dvlist) |
| **Dòng mốc PhanLoai1 / PhanLoai2**, tại cột ngày | Mã phân loại (lấy từ sheet ghi ở cột **Sheet in** cùng dòng, mẫu là `NK.in`) | Đánh dấu cột ngày nào đưa vào nhật ký |
| **Dòng 1** của một cột | Tên các sheet trong file | Chọn sheet nguồn cho cột Nhật ký của `NK.List` — [Bước 5](#bước-5-bảng-ngày-nhật-ký-nklist-và-update-sheet) |
| **Dòng 3** của một cột | Danh sách mã cột (`TenCV`, `ViTri`, `BatDau`, `KetThuc`, `PhanLoai1`, `NhatKy`…) | Tự lập danh mục mới — [xem cuối trang](#tự-lập-một-danh-mục-mới) |
| **Cột A**, dưới dòng 3 | Các mốc (`Select`, `PhanLoai1`, `PhanLoai2`, `Start`, `Title`, `Filter`, `End`…) | Thêm dòng mốc khi tự lập sheet |
| Ô khác trong vùng dữ liệu | Các giá trị đang có trong cột đó | Xem nhanh / nhảy tới dòng có giá trị đó |

**Ví dụ 1 — gán Phân loại 1 cho 8 công việc cùng lúc:** chọn `U15:U22` → Gán mã → kích đúp `KhoiCong`.

![Gán mã cột Phân loại 1](HinhNhatKy/10_GanMa_PhanLoai1.png)

**Ví dụ 2 — đánh dấu cột ngày thi công:** chọn ô dòng mốc **PhanLoai1** tại hai cột *Bắt đầu*, *Kết thúc* (`G5:H5`) → Gán mã → kích đúp `ThiCong`.

![Gán mã dòng mốc phân loại](HinhNhatKy/11_GanMa_MocPhanLoai.png)

**Ví dụ 3 — chọn sheet nguồn cho NK.List:** chọn ô dòng 1 của cột Nhật ký → Gán mã → kích đúp `XD.List`.

![Gán mã dòng 1 NK.List](HinhNhatKy/14_GanMa_NKList_Dong1.png)

---

## Bước 1. Chèn các sheet mẫu

1. **Lưu file** Excel của công trình trước (add-in cần file đã lưu).
2. Chọn sheet muốn chèn phía sau, bấm tab **CBT.QCQS → nhóm Hồ sơ KCS → QC Form**, chọn lần lượt các mẫu:

| Nhóm trong menu QC Form | Sheet | Dùng để | Bắt buộc? |
|---|---|---|---|
| DỮ LIỆU CHUNG | `ThongTin` | Tên dự án, gói thầu, địa điểm, các bên | Có |
| DỮ LIỆU CHUNG | `Nghi.List` | Danh mục ngày nghỉ | Có |
| NHẬT KÝ THI CÔNG | `NK.Bia1`, `NK.Bia2` | Bìa nhật ký | Nên có |
| NHẬT KÝ THI CÔNG | `NK.List` | Bảng ngày nhật ký | Có |
| NHẬT KÝ THI CÔNG | `NK.in` | Trang in nhật ký | Có |
| NHẬT KÝ THI CÔNG | `TuDienMTC` | Từ điển công việc – máy thi công | Không |
| THI CÔNG XÂY DỰNG | `XD.List` | Danh mục nghiệm thu công việc | Có ít nhất 1 danh mục |
| VẬT LIỆU ĐẦU VÀO | `DV.List` | Danh mục lấy mẫu, nghiệm thu vật liệu | Không |

> **Giữ nguyên tên sheet** (`NK.List`, `NK.in`, `Nghi.List`…). Các sheet tìm nhau theo tên ghi ở dòng 1. Nếu đổi tên sheet thì phải sửa lại ô tên sheet ở dòng 1 của các sheet liên quan (dùng Gán mã cho nhanh).

---

## Bước 2. Thông tin dự án và bìa nhật ký

Điền cột **Nội dung 1 / Nội dung 2** của sheet `ThongTin` (tên dự án, gói thầu, địa điểm, chủ đầu tư, nhà thầu…).

![Sheet ThongTin](HinhNhatKy/00_ThongTin.png)

Bìa `NK.Bia1`, `NK.Bia2` và phần đầu `NK.List`, `NK.in` **tự lấy** từ đây theo mã ở cột đầu (`da` = dự án, `gt` = gói thầu, `dd` = địa điểm…). Chỉ cần sửa **Quyển số** trực tiếp trên bìa.

![Bìa nhật ký NK.Bia1](HinhNhatKy/06_NKBia1.png)

---

## Bước 3. Lập danh mục công việc (XD.List, DV.List)

Đây là bước quan trọng nhất: danh mục càng đầy đủ, nhật ký càng đầy đủ. Danh mục này cũng chính là danh mục biên bản nghiệm thu, nên bạn chỉ lập **một lần** cho cả hai việc.

### 3.1. Thêm, bớt công việc

- Sheet mẫu có sẵn các dòng ví dụ. Sửa trực tiếp, hoặc xóa đi và thêm dòng của công trình mình.
- **Thêm dòng:** chọn cả một dòng có sẵn → **Copy** → kích phải ngay dòng muốn chèn → **Insert Copied Cells**. Luôn chèn **giữa dòng `Title`/`Filter` và dòng `End`**. Chép dòng có sẵn để giữ công thức mã dòng ở cột A và định dạng.
- **Dòng nhóm** (vd "KHỐI CHUNG CƯ", "PHẦN CỌC"): ghi số cấp `1`, `2`, `3` ở cột **Cấp**, để trống các cột ngày. Dòng này chỉ để nhóm, không vào nhật ký vì không có ngày. Dòng nhóm mà có ngày thì **vẫn vào nhật ký** (từ bản 2026120801) — muốn bỏ thì đánh dấu ở [cột BoNhatKy](#37-bỏ-một-số-dòng-khỏi-nhật-ký-cột-bonhatky).

### 3.2. Gõ nội dung và ngày

| Cột | Ghi gì | Ví dụ |
|---|---|---|
| Số biên bản | Số hiệu biên bản | `1/KCC/E.COC` |
| Đối tượng nghiệm thu | Tên công việc — **đây là nội dung in ra nhật ký** | Ép cọc đài móng gồm: M1, M2, M3 |
| Vị trí | Vị trí, lý trình (in kèm sau tên việc) | Trục A1-E/1->3 |
| Ngày thi công: Bắt đầu / Kết thúc | Ngày bắt đầu, ngày kết thúc thi công | 01/02/2024 – 12/02/2024 |
| Ngày nghiệm thu (Ngày BĐ) | Ngày nghiệm thu | 15/02/2024 |

- Ô ngày phải là **ngày thật** của Excel (căn phải), không phải chữ. Muốn chọn ngày trên lịch: **Hồ sơ KCS → Công cụ KCS → Xem lịch gán ngày**.
- Có thể dùng công thức, ví dụ ngày bắt đầu = ngày kết thúc − 5.

### 3.3. Cột ngày nào được đưa vào nhật ký

Nhìn **dòng mốc PhanLoai1** (dòng 5, ngay dưới dòng `Select`). Ô nào ở dòng này có mã thì cột đó là cột ngày đưa vào nhật ký. Trong mẫu `XD.List`:

| Cột | Mã ở dòng mốc PhanLoai1 | Nhật ký ghi |
|---|---|---|
| Bắt đầu + Kết thúc (ngày thi công) | `ThiCong` + `ThiCong` | Việc xuất hiện **mỗi ngày** từ ngày bắt đầu đến ngày kết thúc, dưới mục "Thi công" |
| Ngày BĐ (ngày nghiệm thu) | `NTCV` | Việc xuất hiện **đúng ngày nghiệm thu**, dưới mục "Nghiệm thu công việc" |

Quy tắc:

- **2 cột** cùng một mã → tính từ ngày (cột trái) đến ngày (cột phải).
- **1 cột** một mã → chỉ ghi vào đúng ngày đó.
- **Không** gắn một mã cho 3 cột trở lên (add-in bỏ qua nhóm đó và cảnh báo).
- Muốn đổi / thêm cột ngày: chọn ô dòng mốc tại cột đó → **Gán mã** → kích đúp mã (Ví dụ 2 ở [Phần 2](#phần-2-form-gán-mã--công-cụ-chọn-mã)). Xóa mã ở dòng mốc = không đưa cột đó vào nhật ký.

Như vậy **một công việc có thể xuất hiện ở nhiều ngày**: các ngày đang thi công (mục "Thi công") và ngày nghiệm thu (mục "Nghiệm thu công việc").

### 3.4. Gán phân loại cho từng công việc

Phân loại quyết định công việc được in dưới tiêu đề nào trong trang nhật ký:

- **Phân loại 1** = loại việc → tiêu đề cấp 1, vd `* Thi công:`, `* Nghiệm thu công việc:`, `* Lấy mẫu thí nghiệm:`.
- **Phân loại 2** = hạng mục → tiêu đề cấp 2, vd `+ Khối chung cư /Phần xây dựng:`, `+ Hạ tầng kỹ thuật:`.

Cách gán: chọn cả khối ô ở cột **Phân loại 1** (hoặc **Phân loại 2**) của các việc cùng loại → **Gán mã** → kích đúp mã (Ví dụ 1 ở [Phần 2](#phần-2-form-gán-mã--công-cụ-chọn-mã)).

**Ô phân loại để trống thì sao?** Add-in lấy mã ở dòng mốc của cột ngày. Ví dụ việc "Ép cọc" để trống Phân loại 1: các ngày thi công ghi dưới `ThiCong`, ngày nghiệm thu ghi dưới `NTCV`. Vì vậy thường **chỉ cần gán Phân loại 2 (hạng mục)**; chỉ gán Phân loại 1 cho việc đặc biệt (vd các biên bản khởi công gán `KhoiCong`).

Danh sách mã và tiêu đề in ra nằm trong bảng phân loại bên phải sheet `NK.in` ([Bước 7](#bước-7-xem-và-in-nhật-ký-nkin)). Muốn có mã mới (vd hạng mục `NhaBaoVe`) thì thêm vào bảng đó trước, rồi mới gán.

### 3.5. Ví dụ: 3 dòng danh mục ra nhật ký thế nào

| Dòng | Công việc | Ngày | Phân loại 1 / 2 | Xuất hiện trong nhật ký |
|---|---|---|---|---|
| M15 | Bàn giao mặt bằng thi công, mốc tọa độ | Ngày BĐ 18/01/2024 | `KhoiCong` / `TatCa` | Ngày 18/01: *\* Điều kiện khởi công → + Tất cả các hạng mục → Bàn giao mặt bằng…* |
| M31 | Ép cọc đài móng gồm: M1, M2… | Thi công 01/02 – 12/02; nghiệm thu 15/02 | trống / `KhoiCC/XD` | Mỗi ngày 01/02 → 12/02 dưới *\* Thi công*; ngày 15/02 dưới *\* Nghiệm thu công việc* |
| M14 | BBNT KHỞI CÔNG CÔNG TRÌNH (dòng nhóm, Cấp = 2) | — (không có ngày) | — | Không xuất hiện |

### 3.6. DV.List (vật liệu đầu vào)

Làm giống hệt `XD.List`. Các cột ngày trong mẫu: ngày lấy mẫu (`LMTN`), chứng kiến thí nghiệm (`CKTN`), kết quả thí nghiệm (`KQTN`), nghiệm thu vật liệu đầu vào (`NTDV`).

> Không gõ gì vào cột **Nhật ký** của danh mục: add-in ghi lại cột này mỗi lần Update sheet.

### 3.7. Bỏ một số dòng khỏi nhật ký (cột BoNhatKy)

Dòng nào có ngày hợp lệ ở cột ngày thì add-in đưa vào nhật ký, kể cả dòng nhóm có số ở cột **Cấp**. Muốn một số dòng **không** vào nhật ký mà vẫn giữ ngày trên danh mục, thêm cột **BoNhatKy**:

1. Chèn một cột bên phải cột **EndPrint** (vùng cột phụ, không in ra). Dòng 1 để trống, dòng 2 ghi tiêu đề tùy ý (vd "Bỏ NK").
2. Chọn ô dòng 3 của cột → **Gán mã** → kích đúp `BoNhatKy`.
3. Ở các dòng không muốn ghi nhật ký, gõ `x` (hoặc `1`). Ô trống, `0` hoặc `FALSE` = vẫn ghi.
4. Bấm **Update sheet**.

Ô ở **dòng mốc PhanLoai1 / PhanLoai2 của chính cột BoNhatKy** quyết định bỏ phần nào:

| Dòng mốc của cột BoNhatKy | Dòng đánh `x` bị bỏ |
|---|---|
| Cả hai ô trống | **Cả dòng** — mọi cột ngày |
| PhanLoai1 = `ThiCong` | Chỉ các ngày thi công; ngày nghiệm thu (`NTCV`) vẫn ghi |
| PhanLoai1 = `NTCV` | Chỉ ngày nghiệm thu |

Mỗi ô dòng mốc ghi **một** mã (gán bằng **Gán mã** như [Ví dụ 2](#phần-2-form-gán-mã--công-cụ-chọn-mã)). Muốn bỏ nhiều nhóm cột ngày riêng rẽ thì **chèn thêm cột BoNhatKy**, mỗi cột một mã.

Ô đánh dấu có thể là công thức, vd `=IF(<ô cột Cấp>>0;"x";"")` để mọi dòng có cấp tự bỏ khỏi nhật ký. Mã ở dòng mốc không khớp cột ngày nào → popup Update sheet cảnh báo.

### 3.8. Nội dung nhật ký riêng cho từng loại ngày (cột TenCVNK, ViTriNK)

Mặc định mỗi việc ghi vào nhật ký bằng **tên việc** (cột `TenCV`) + ". " + **vị trí** (cột `ViTri`), giống nhau ở mọi ngày. Muốn ngày thi công và ngày nghiệm thu ghi khác nhau, ví dụ:

- ngày thi công: *Đổ bê tông đài móng M1–M5. Trục A1-E/1->3*
- ngày nghiệm thu: *Nghiệm thu BB số 6/KCC/BT: đổ bê tông đài móng M1–M5*

thì thêm cột `TenCVNK` (thay tên việc) hoặc `ViTriNK` (thay vị trí):

1. Chèn một cột bên phải cột **EndPrint**. Dòng 1 để trống, dòng 2 ghi tiêu đề tùy ý (vd "Nội dung NK nghiệm thu").
2. Chọn ô dòng 3 của cột → **Gán mã** → kích đúp `TenCVNK` (hoặc `ViTriNK`).
3. Ở **dòng mốc PhanLoai1** của cột, gán mã nhóm cột ngày sẽ dùng cột này, vd `NTCV`.
4. Gõ nội dung, hoặc dùng công thức ghép từ các cột khác, vd `="Nghiệm thu BB số "&D37&": "&E37`.
5. Bấm **Update sheet**.

Mỗi ngày của việc lấy nội dung theo thứ tự sau, gặp ô có chữ thì dừng:

| Thứ tự | Cột `TenCVNK` / `ViTriNK` có ở dòng mốc | Áp cho |
|---|---|---|
| 1 | PhanLoai1 **và** PhanLoai2 khớp nhóm cột ngày | đúng nhóm đó |
| 2 | chỉ PhanLoai1 khớp | mọi nhóm có PhanLoai1 đó |
| 3 | chỉ PhanLoai2 khớp | mọi nhóm có PhanLoai2 đó |
| 4 | cả hai ô trống | mọi nhóm, kể cả cặp Bắt đầu / Kết thúc không mã |
| 5 | — | cột `TenCV` / `ViTri` như mặc định |

- Ô trống ở một dòng thì dòng đó dùng mức sau, vì vậy chỉ cần gõ cho những việc muốn ghi khác.
- Nhiều cột cùng mức: nội dung **nối theo thứ tự cột**, `TenCVNK` cách nhau ". ", `ViTriNK` cách nhau ", ".
- Mã so với mã ở dòng mốc của **cột ngày**, không phân biệt chữ hoa / thường.
- Mã ở dòng mốc không khớp nhóm cột ngày nào thì popup Update sheet cảnh báo.
- Sheet ngày nghỉ (`Nghi.List`) không dùng hai cột này.
- Ở `NK.List`, cột `TenCVNKs` / `ViTriNKs` liệt kê riêng tên việc / vị trí của mọi việc trong ngày (bỏ trùng, mỗi mục 1 dòng) — xem [Mã cột mục 8](HuongDanMaCot.md#nhatkys).

---

## Bước 4. Khai báo ngày nghỉ (`Nghi.List`)

![Sheet Nghi.List](HinhNhatKy/02_NghiList.png)

Mỗi dòng là một đợt nghỉ:

| Cột | Ghi gì |
|---|---|
| Nội dung nghỉ | Lý do, vd "Nghỉ tết Nguyên đán", "Mưa lớn" |
| Bắt đầu / Kết thúc | Từ ngày – đến ngày. Nghỉ 1 ngày: chỉ ghi **Kết thúc** |
| Phân loại 1 / Phân loại 2 | **Để trống = cả công trường nghỉ.** Ghi mã (bằng Gán mã) = chỉ phần việc đó nghỉ |

Ba ví dụ:

| Tình huống | Phân loại 1 | Phân loại 2 | Kết quả |
|---|---|---|---|
| Nghỉ Tết 26/01 – 03/02 | trống | trống | Các ngày đó không có việc nào; nhật ký ghi "Nghỉ tết Nguyên đán" |
| Mưa lớn, hạ tầng không làm được | trống | `HaTang` | Chỉ các việc hạ tầng bị bỏ; việc khác vẫn ghi |
| Phần xây dựng khối chung cư dừng thi công | `ThiCong` | `KhoiCC/XD` | Chỉ bỏ việc thi công khối chung cư phần xây dựng; nghiệm thu vẫn ghi |

### 4.1. Kiểm tra việc gán trùng ngày nghỉ (cột `CanhBaoNghi`)

Việc ở danh mục rơi vào ngày nghỉ thì bị bỏ khỏi nhật ký những ngày đó. Để biết dòng nào bị ảnh hưởng, thêm vào sheet danh mục (`XD.List`, `DV.List`…) một cột:

| Ô | Ghi gì |
|---|---|
| Dòng 1 | **Tên sheet ngày nghỉ**, vd `Nghi.List` (bắt buộc) |
| Dòng 3 | `CanhBaoNghi` |
| Dòng mốc `PhanLoai1` / `PhanLoai2` | Không bắt buộc: ghi mã để chỉ kiểm việc thuộc phân loại đó |

Update `Nghi.List` trước, rồi Update sheet danh mục. Mỗi dòng trùng ngày nghỉ được ghi các đợt nghỉ trùng (vd `2024-01-26->2024-02-03 Nghỉ tết Nguyên đán`) và tô nền ô của cột:

| Màu | Ý nghĩa |
|---|---|
| **Đỏ**, ô bắt đầu bằng `[MẤT NK]` | Mọi ngày của dòng đều là ngày nghỉ → việc này **không có trong nhật ký** ngày nào. Sửa ngày làm việc hoặc ngày nghỉ |
| **Vàng** | Trùng một phần → nhật ký chỉ thiếu những ngày nghỉ, các ngày khác vẫn có |
| Không màu | Không trùng |

Ô tiêu đề (dòng 2) của cột có ghi chú tổng, vd *"11 dòng trùng ngày nghỉ, trong đó 1 dòng mất nhật ký (ô đầu: X45)."*; hộp kết quả Update cũng báo số dòng mất nhật ký. Add-in chỉ tô ô của cột `CanhBaoNghi`, không đụng màu các cột khác.

Cột không kiểm được thì Update **xóa nội dung và màu cũ** của cột (để không còn cảnh báo cũ gây hiểu nhầm) và ghi lý do ở ghi chú ô tiêu đề, bắt đầu bằng "Chưa cập nhật:": dòng 1 chưa ghi tên sheet ngày nghỉ; không tìm thấy sheet ghi ở dòng 1; sheet đó không có cột `NghiLam` (Update sheet ngày nghỉ trước); danh mục không có cột ngày. `Nghi.List` không còn đợt nghỉ nào → cột trống, ghi chú "Không có dòng trùng ngày nghỉ."

---

## Bước 5. Bảng ngày nhật ký (`NK.List`) và Update sheet

Mỗi dòng của `NK.List` là **một ngày** nhật ký.

![Các vùng của NK.List](HinhNhatKy/08_NKList_Vung.png)

| Số | Vùng | Làm gì |
|---|---|---|
| ① | Dòng 1 các cột **Nhật ký** (bên phải) | Tên sheet nguồn: `DV.List`, `XD.List`, `Nghi.List`. Có danh mục nào thì ghi danh mục đó (chọn bằng Gán mã, Ví dụ 3). Không dùng `DV.List` thì để trống hoặc xóa cột |
| ② | Cột **Ngày NK** | Gõ ngày đầu tiên ở dòng đầu; các dòng dưới là công thức `=ô trên + 1` |
| ③ | Thời tiết, nhân lực, VSMT, máy… | Bạn gõ theo từng ngày (bảng dưới) |
| ④ | Cột In (`LocIn`), sheet in, quyển, trang | Có sẵn công thức: `1` = in ngày này; trang tự tăng |
| ⑤ | Loại nghỉ, Nhật ký tổng, các cột Nhật ký | **Add-in ghi** khi Update |

**Kéo dài bảng tới hết thời gian thi công:** chọn vài dòng cuối → Copy → Insert Copied Cells **phía trên dòng `End`**.

**Điền thông tin từng ngày (vùng ③):**

![NK.List – phần nhập liệu](HinhNhatKy/03a_NKList_trai.png)

| Cột | Ghi gì |
|---|---|
| Thời tiết Sáng / Chiều | `Nắng` hoặc `Mưa` — trang in tự đánh dấu X vào đúng ô |
| Nhân lực Cán bộ / Công nhân | Số người |
| VSMT / ATLĐ / PCCC | `Tốt`, `Bình thường`, `Kém` |
| Các cột máy (cẩu tháp, máy đào…) | Số máy; ghi `x` nếu chỉ muốn ghi tên máy, không ghi số |
| Máy, thiết bị | Công thức tự nối tên + số lượng từ các cột máy — không gõ |
| Ý kiến, kiến nghị các bên | Gõ nếu có |

Mẹo: ngày nào giống ngày trước thì kéo / chép từ dòng trên.

### Bấm Update sheet

Đứng ở sheet **NK.List**, bấm **CBT.QCQS → nhóm Sheet → Update sheet**. Add-in làm lần lượt:

1. Update các sheet nguồn ghi ở dòng 1 (`Nghi.List`, `DV.List`, `XD.List`…): ghi lại cột Nhật ký của từng danh mục.
2. Lấy việc của từng ngày về `NK.List`, ghép thành cột **Nhật ký tổng**, bỏ các việc bị ngày nghỉ che.
3. Ghi cột **Loại nghỉ**: `AB` = cả công trường nghỉ; `AO`, `OB`, `OO` = nghỉ một phần; dấu `.` phía sau = giống ngày trước. Những ngày nghỉ toàn bộ liên tiếp (`AB.`) tự bỏ khỏi danh sách in.
4. Hiện thông báo kết quả, kèm **cảnh báo** nếu có (ô ngày không phải ngày, ngày bắt đầu sau ngày kết thúc, cột ngày không thuộc nhóm nào…). Thông báo chỉ rõ sheet và ô cần sửa.

![NK.List – các cột add-in ghi](HinhNhatKy/03b_NKList_phai.png)

Muốn thêm cột nhật ký riêng cho từng loại hồ sơ (chỉ việc nghiệm thu, chỉ hạ tầng…): chèn cột mã `NhatKys`, ghi mã lọc ở 2 dòng PhanLoai của cột — xem [Mã cột mục 8](HuongDanMaCot.md#nhatkys).

> Sửa danh mục hay ngày nghỉ xong, **chỉ cần bấm Update sheet tại NK.List**. Không phải vào từng danh mục để Update.

---

## Bước 6. Nhập máy, thiết bị (không bắt buộc)

Ghi máy dùng cho từng công việc ở sheet danh mục; Update sheet đưa máy vào nhật ký **đúng những ngày công việc đó có mặt trong nhật ký**, rồi cột tổng hợp ở `NK.List` gộp máy của cả ngày.

> Khác với các cột máy của `NK.List` (Bước 5 — gõ số máy theo từng ngày): cột `NhapMayThietBi` ghi máy **theo công việc**, add-in tự rải ra các ngày làm việc. Dùng một trong hai cách, hoặc cả hai.

### 6.1. Tạo cột nhập máy ở sheet danh mục

1. Ở sheet danh mục (`XD.List`, `DV.List`… — tên sheet đặt tùy ý), chèn một cột cạnh các cột ngày.
2. Ô dòng 3 của cột: gán mã `NhapMayThietBi` bằng [Gán mã](HuongDanGanMa.md).
3. Ô dòng 1 của cột:
   - **để trống** nếu gõ tay;
   - hoặc ghi **tên sheet danh mục máy** để form Nhập máy cho chọn máy từ danh sách. Sheet nằm ở file khác thì ghi đường dẫn file vào ghi chú (comment) của ô dòng 1. Update sheet không đọc sheet này — nó chỉ dùng khi nhập.
4. Ô dòng 2 (khi dòng 1 có tên sheet): tiêu đề cột tên máy trong sheet danh mục máy — xem [Chuẩn bị](HuongDanNhapMay.md#1-chuẩn-bị).
5. Ô ở **dòng mốc PhanLoai1 / PhanLoai2 của chính cột máy**: mã nhóm cột ngày mà máy đi theo, ví dụ `ThiCong` → máy vào nhật ký theo các ngày của nhóm cột ngày `ThiCong`. Cả hai ô trống → theo cặp cột `BatDau` / `KetThuc` chung. Cách gắn mã nhóm cột ngày: xem [3.3. Cột ngày nào được đưa vào nhật ký](#33-cột-ngày-nào-được-đưa-vào-nhật-ký).

Công việc có nhiều nhóm ngày (ví dụ ván khuôn và đổ bê tông khác ngày, máy khác nhau) → chèn **mỗi nhóm một cột** `NhapMayThietBi`, mỗi cột ghi mã nhóm của mình ở dòng mốc.

### 6.2. Cách ghi trong ô

Các máy cách nhau dấu phẩy (hoặc chấm phẩy, hoặc xuống dòng trong ô). Số lượng ghi trong ngoặc **ở cuối tên**, có thể kèm đơn vị; nhiều đơn vị nối bằng `+`:

```
Máy đào 1,25 m3 (2 ca), Đầm dùi 1,5 kW (1,5 giờ + 1), Máy phát điện
```

| Ghi | Hiểu là |
|---|---|
| `Máy trộn 250 l (2)` | 2 máy trộn, không đơn vị |
| `Máy đào (2 ca + 1,5 giờ)` | 2 ca và 1,5 giờ |
| `Máy phát điện` | chỉ ghi tên, không số lượng |
| `Máy bơm (dự phòng)` | trong ngoặc không bắt đầu bằng số → là một phần tên |

Số thập phân ghi dấu phẩy như thường (`1,5`). Không cần gõ tay: form Nhập máy (6.5) ghi đúng cách này.

### 6.3. Máy vào nhật ký thế nào

Bấm **Update sheet tại `NK.List`** (như Bước 5). Với mỗi dòng danh mục có máy:

- máy được gắn vào mục nhật ký của **nhóm cột ngày ghi ở dòng mốc của cột máy**, ở mọi ngày mục đó có trong nhật ký;
- ngày bị `Nghi.List` che (Bước 4) → mục đó không vào nhật ký, máy cũng không;
- dòng bị đánh dấu ở cột `BoNhatKy` (3.7) → không có mục, máy cũng không, và không bị cảnh báo;
- cảnh báo trong hộp kết quả Update khi: mã ở dòng mốc của cột máy không khớp nhóm cột ngày nào, hoặc ô có máy mà dòng đó không có ngày của nhóm (ngày trống / ô ngày là chữ).

### 6.4. Cột tổng hợp máy theo ngày (`NhatKyMayThietBi`)

Ở `NK.List` (sheet tổng hợp), một cột có mã dòng 3 `NhatKyMayThietBi`, dòng 1 để trống. Update sheet ghi vào mỗi dòng (mỗi ngày) danh sách máy của tất cả công việc trong ngày đó:

- máy trùng tên (không phân biệt hoa / thường) gộp làm một, giữ thứ tự gặp đầu tiên;
- **cộng số lượng riêng theo từng đơn vị**; không ghi đơn vị là một loại riêng;
- cộng xong thì **làm tròn lên** từng loại thành số nguyên, ghi 2 chữ số:

```
Máy đào (2 ca)  +  Máy đào (1,5 giờ + 1)   →   Máy đào (02 ca + 02 giờ + 01)
Ô tô (0,3)  +  Ô tô (0,4)                  →   Ô tô (01)
```

- không chỗ nào ghi số lượng → chỉ ghi tên.

Cột này do add-in ghi, mỗi lần Update ghi lại — sửa máy thì sửa ở danh mục. Ghi mã ở 2 dòng PhanLoai của cột thì chỉ gộp máy của các việc khớp mã, như cột `NhatKys` ([Mã cột mục 8](HuongDanMaCot.md#nhatkys)). Muốn tính bằng công thức ở chỗ khác: hàm tự tạo `TTMayThiCong(VùngMáy; VùngBắtĐầu; VùngKếtThúc; Ngày)` gộp máy cho một ngày theo cùng quy tắc, nhưng **giữ số lẻ, không làm tròn** (xem [Hướng dẫn hàm tự tạo](HuongDanHamTuTao.md)).

### 6.5. Form Nhập máy, thiết bị

**Hồ sơ KCS → Công cụ KCS → Nhập máy, thiết bị**: chọn các dòng (ở cột nào cũng được), chọn máy từ sheet danh mục máy hoặc từ điển máy thi công gợi ý theo tên công việc, sửa số lượng / xóa / đổi tên rồi ghi vào ô cột `NhapMayThietBi` của các dòng đó. Sheet chưa có cột thì khung ở giữa của form báo **"Chưa có mã cột NhapMayThietBi tại dòng 3"** → làm 6.1 trước. Xem [Hướng dẫn form Nhập máy, thiết bị](HuongDanNhapMay.md).

Muốn sửa từ khóa từ điển cho công trình mình: chèn sheet `TuDienMTC` (QC Form → NHẬT KÝ THI CÔNG) vào file rồi sửa. Không chèn thì add-in dùng từ điển có sẵn.

![Từ điển máy thi công TuDienMTC](HinhNhatKy/05_TuDienMTC.png)

### 6.6. Nhân lực (cột `NhanLuc`)

Ghi nhân lực theo từng công việc ở sheet danh mục, giống cột máy. **Loại nhân lực do bạn tự đặt** ở tiêu đề dòng 2 của cột, vd `Cán bộ kỹ thuật`, `Lái máy`, `Nhân công`. Update sheet đưa vào nhật ký những ngày công việc có mặt, rồi cộng tổng theo ngày ở `NK.List`.

**Ở sheet danh mục:**

1. Chèn cột, gán mã dòng 3 là `NhanLuc`, dòng 1 để trống. **Dòng 2 ghi tên loại** (bắt buộc; trống thì Update báo và bỏ qua cột). Mỗi loại một cột; 2 cột cùng tên loại thì nối với nhau.
2. Ô ở dòng mốc PhanLoai1 / PhanLoai2 của cột ghi mã nhóm cột ngày (vd `ThiCong`), giống 6.1. **Cả hai ô trống** → gắn vào mục nhật ký **đầu tiên** của dòng, để không cộng trùng khi ngày thi công và ngày nghiệm thu trùng nhau.
3. Cách ghi trong ô giống cột máy (6.2): tên cách nhau dấu phẩy, số lượng trong ngoặc ở cuối tên. **Chỉ ghi số** (vd `15`, `0,5`) thì hiểu là số lượng, không ghi tên. Được ghi số lẻ.

| Dòng 2 | Ghi trong ô | Hiểu là |
|---|---|---|
| `Cán bộ kỹ thuật` | `Nguyễn Văn A, Trần B` | 2 cán bộ, chỉ ghi tên |
| `Nhân công` | `Thợ nề (5), Phụ hồ (3)` | 5 thợ nề, 3 phụ hồ |
| `Nhân công` | `15` | 15 người, không chia loại |
| `Lái máy` | `Nguyễn C, 1` | 1 người tên Nguyễn C và 1 người không ghi tên |

> Cột `NhanCong` của Tiến độ (số nhân công mỗi ngày để vẽ biểu đồ, xem [Hướng dẫn tiến độ](HuongDanTienDo.md)) **không vào nhật ký**. Muốn nhân công có trong nhật ký thì dùng cột `NhanLuc` có dòng 2 là `Nhân công`.

**Ở `NK.List`:** chèn cột mã dòng 3 `NhanLucs`, dòng 1 để trống. Chọn ô **dòng 2** của cột → **Gán mã**: form liệt kê các tên loại đang có ở dòng 2 cột `NhanLuc` của sheet nguồn (kèm cột `NhanLucs` nào đã dùng loại đó) → kích đúp để ghi; chọn `(Trống - gộp mọi loại)` để xóa ô.

- **Dòng 2 ghi tên loại** (giống dòng 2 cột `NhanLuc` ở sheet danh mục, không phân biệt hoa / thường) → ô chỉ ghi loại đó. Không khớp loại nào thì Update báo "xem lại tiêu đề dòng 2".
- **Dòng 2 để trống** → ô gộp mọi loại, mỗi loại một dòng, vd:

```
Cán bộ kỹ thuật: Nguyễn Văn A, Trần B
Lái máy: 02
Nhân công: Thợ nề (03), Phụ hồ (01)
```

Mỗi lần Update, mỗi dòng (mỗi ngày) ghi tổng của tất cả công việc trong ngày đó:

- số lượng cộng theo từng loại (tên trùng không phân biệt hoa / thường), cộng xong **làm tròn lên** từng loại;
- tên không có số lượng chỉ ghi một lần;
- cột có tên loại mà **mọi ô đều chỉ ghi số** → ô kết quả là **một số** (tổng đã làm tròn lên), dùng được trong công thức của `NK.in`, vd `="Nhân công: "&X12&" người"`;
- có cả số không tên lẫn tên → phần không tên ghi `Khác (n)` ở cuối.

```
Cột dòng 2 "Nhân công", ngày có 3 công việc ghi:  2,5  |  3  |  0,4    →   6
Ngày có 2 công việc ghi:  Thợ nề (2,5), Phụ hồ (1)  |  Thợ nề (0,5), 3
                          →   Thợ nề (03), Phụ hồ (01), Khác (03)
```

Ngày bị `Nghi.List` che (Bước 4) không có mục nhật ký nên không tính nhân lực. Ghi mã ở 2 dòng PhanLoai của cột `NhanLucs` thì chỉ cộng các việc khớp mã, như cột `NhatKyMayThietBi` (6.4).

[↑ Về Mục lục](#mục-lục)

---

## Bước 7. Xem và in nhật ký (`NK.in`)

![Trang in NK.in](HinhNhatKy/04a_NKin_mau.png)

**Xem một ngày:** ở `NK.List`, chọn ô bất kỳ trên dòng ngày cần xem → bấm **Hồ sơ KCS → Chọn dòng**. Mở sheet `NK.in` sẽ thấy trang nhật ký của ngày đó. Ở `NK.List` hoặc `NK.in`, bấm **Tăng dòng / Giảm dòng** để chuyển sang ngày sau / ngày trước (chỉ dừng ở ngày có cột In = 1).

Mục **7. Nội dung công việc thực hiện trong ngày** tự nhóm:

```
* Điều kiện khởi công:                  ← tiêu đề Phân loại 1
  + Tất cả các hạng mục:                ← tiêu đề Phân loại 2
    - Bàn giao mặt bằng thi công, ...   ← từng công việc
```

Có 20 dòng; dòng trống tự ẩn khi in.

**Đổi chữ tiêu đề, thêm mã phân loại:** sửa bảng bên phải sheet `NK.in`.

![Bảng phân loại trong NK.in](HinhNhatKy/04b_NKin_phanloai.png)

- Cột *Phân loại 1 / Phân loại 2* = mã dùng trong các danh mục. Cột *Tiêu đề nhật ký* = chữ in ra.
- Thêm mã mới: thêm một dòng vào bảng → mã mới hiện ngay trong form Gán mã.
- Không muốn in tiêu đề của mã nào thì xóa ô tiêu đề của mã đó.
- Việc chưa có phân loại in dưới "Chưa phân loại 1 / 2", để bạn dễ phát hiện và bổ sung.

**In cả quyển:** đứng ở `NK.List`, bấm **Hồ sơ KCS → In nhiều sheet**. Add-in in (hoặc xuất PDF / Word) trang `NK.in` cho **mọi ngày có cột In = 1**, mỗi ngày một trang. Muốn in một khoảng ngày thì chọn "In từ / đến" trên form, hoặc xóa số 1 ở cột In của các ngày khác.

**Nhật ký viết tay:** mẫu `NK.VietTay` (QC Form → NHẬT KÝ THI CÔNG) là trang nhật ký để trống, in ra rồi ghi tay ở công trường.

---

## Tự lập một danh mục mới

Nên **chép một sheet mẫu** (vd `XD.List`) rồi sửa, vì đã có sẵn cấu trúc. Nếu muốn đưa một danh mục khác (vd `GiaoNhan.List`) vào nhật ký, sheet đó cần:

| Cần có | Cách làm |
|---|---|
| 3 dòng đầu và cột đầu mục | Chọn ô dòng 1 của cột đầu tiên → Gán mã → kích đúp `T-T-K` (ghi `TenSheet` / `TieuDe` / `KyHieu` vào 3 dòng đầu) |
| Cột tên việc, vị trí | Chọn ô **dòng 3** của cột → Gán mã → `TenCV`, `ViTri` |
| Cột ngày | Dòng 3 ghi `BatDau` / `KetThuc`, **hoặc** thêm dòng mốc `PhanLoai1` ở cột A rồi gán mã tại các cột ngày như [Bước 3.3](#33-cột-ngày-nào-được-đưa-vào-nhật-ký) |
| Cột phân loại | Dòng 3 = `PhanLoai1`, `PhanLoai2`; dòng 1 ghi `NK.in` để Gán mã lấy được danh sách mã |
| Cột Nhật ký | Dòng 3 = `NhatKy`, **dòng 1 để trống** |
| Mốc Start, End… | Bấm **Update sheet** tại sheet đó: add-in tự bổ sung phần cấu trúc còn thiếu |

Gán mã cột ở **dòng 3** (ví dụ cột Nhật ký):

![Gán mã dòng 3](HinhNhatKy/12_GanMa_Dong3.png)

Gán mốc ở **cột A** (ví dụ dòng mốc PhanLoai1):

![Gán mã cột A](HinhNhatKy/13_GanMa_CotA.png)

Cuối cùng, ở `NK.List`: chèn thêm một cột cạnh các cột Nhật ký, dòng 3 = `NhatKy`, dòng 1 = tên sheet mới (chọn bằng Gán mã). Bấm Update sheet tại `NK.List`.

---

## Câu hỏi thường gặp và lỗi

| Hiện tượng / câu hỏi | Nguyên nhân và cách xử lý |
|---|---|
| Ô báo `#NAME?` trên NK.in hoặc NK.List | File chưa có hàm tự tạo hoặc còn link sang add-in cũ: bấm **Hồ sơ KCS → Công cụ KCS → Update link hàm tự tạo**, rồi lưu file |
| Nhật ký tổng trống | Chưa bấm Update sheet **tại NK.List**; hoặc dòng 1 cột Nhật ký ghi sai tên sheet nguồn; hoặc danh mục chưa có ngày, chưa có mã ở dòng mốc |
| Một việc không có trong nhật ký | Kiểm tra: dòng đó có bị đánh dấu ở cột **BoNhatKy**? Ô ngày có đúng là ngày (không phải chữ)? Ngày đó có dòng nghỉ trùng phân loại (xem cột Loại nghỉ)? Cột ngày của việc đó có mã ở dòng mốc chưa? |
| Việc in dưới "Chưa phân loại" | Chưa gán Phân loại 1/2 và dòng mốc của cột ngày cũng trống; hoặc mã chưa có trong bảng phân loại của NK.in |
| Cảnh báo "không tìm thấy cột ngày" | Danh mục không có cột `BatDau` / `KetThuc` ở dòng 3 và cũng không có mã ở dòng mốc PhanLoai1 / PhanLoai2 |
| Cảnh báo ô ngày sai | Ô ngày đang là chữ (vd gõ `20/1/2024` trên máy định dạng ngày kiểu Mỹ). Gõ lại, hoặc dùng **Xem lịch gán ngày** |
| Nhóm cột ngày bị bỏ qua | Một mã được gắn cho 3 cột ngày trở lên ở dòng mốc. Chỉ để 1 hoặc 2 cột |
| Form Gán mã báo "Không áp dụng ô này!" hoặc danh sách trống | Ô đang chọn không thuộc loại có danh sách mã. Kiểm tra dòng 1 của cột (cột Phân loại cần ghi `NK.in`), hoặc bấm **Refresh** sau khi đổi ô |
| Gán mã cột Phân loại không ra mã | Dòng 1 của cột Phân loại chưa ghi `NK.in`, hoặc file chưa có sheet `NK.in` |
| Cột Nhật ký của danh mục bị ghi đè | Cột có mã `NhatKy` và dòng 1 trống là cột do add-in ghi, mỗi lần Update ghi lại. Ghi chú tay thì đặt ở cột khác |
| Máy không có trong nhật ký / cột NhatKyMayThietBi trống | Chưa bấm Update tại NK.List; mã ở dòng mốc của cột `NhapMayThietBi` không khớp nhóm cột ngày (xem cảnh báo của Update); dòng không có ngày của nhóm đó; ngày bị Nghi.List che; dòng bị đánh dấu `BoNhatKy`; NK.List chưa có cột `NhatKyMayThietBi` (6.4) |
| Số lượng máy không cộng lại | Hai chỗ ghi khác đơn vị (`ca` và `giờ`, hoặc một chỗ không ghi đơn vị) thì cộng riêng; số phải nằm trong ngoặc ở cuối tên (6.2) |
| Popup báo "ô vượt 32767 ký tự, đã bỏ … mục cuối" | Ngày đó có quá nhiều việc, ô `NhatKy` của NK.List chạm giới hạn ký tự của Excel. Tách cột `NhatKy` theo phân loại (mỗi cột một nhóm việc) hoặc rút gọn nội dung `TenCVNK` / `ViTriNK` |
| Muốn nhật ký bắt đầu từ ngày khởi công | Sửa ô Ngày NK ở dòng đầu của NK.List; các dòng dưới tự tăng |

---

Video hướng dẫn: nút **Youtube**; hỏi đáp: nhóm **Zalo** (tab CBT.QCQS → Phần mềm và hỗ trợ → Hỗ trợ).

</div>
