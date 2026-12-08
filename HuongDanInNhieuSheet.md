# Hướng dẫn In nhiều sheet — xuất PDF đúng khổ giấy và lề

> Nút **In nhiều sheet**: tab **CBT.QCQS → nhóm Hồ sơ KCS**. Form In có các nút **Xuất PDF**, **Xuất Word**, **In trực tiếp**.
> Các hướng dẫn khác: [Mục lục hướng dẫn](MucLucHuongDan.md).

---

## Mục lục

- [1. File PDF bị lệch lề, chữ nhỏ hơn Print Preview](#1-file-pdf-bị-lệch-lề-chữ-nhỏ-hơn-print-preview)
- [2. Cách sửa: bỏ chọn "Scale content for A4 or 8.5 x 11" paper sizes](#2-cách-sửa-bỏ-chọn-scale-content-for-a4-or-85-x-11-paper-sizes)
- [3. Kiểm tra lại file PDF](#3-kiểm-tra-lại-file-pdf)

---

## 1. File PDF bị lệch lề, chữ nhỏ hơn Print Preview

Dấu hiệu:

- Print Preview của Excel đúng lề, đúng khổ A4, nhưng file PDF xuất ra **nội dung nhỏ hơn**, lề trái / lề dưới rộng hơn.
- Lệch rõ nhất ở sheet đặt **Adjust to** (tỷ lệ) nhỏ hơn 100%.
- Khổ A3 không bị.

Nguyên nhân: Excel đang bật tùy chọn **"Scale content for A4 or 8.5 x 11" paper sizes**. Khi máy in mặc định hoặc cài đặt vùng của Windows dùng khổ **Letter** (21,59 × 27,94 cm — khổ giấy Mỹ), Excel tự đổi trang **A4 thành Letter** khi xuất PDF và co nội dung lại cho vừa. Không phải lỗi của sheet hay của Page Setup.

[↑ Về Mục lục](#mục-lục)

---

## 2. Cách sửa: bỏ chọn "Scale content for A4 or 8.5 x 11" paper sizes

Làm **một lần trên mỗi máy**:

1. Trong Excel bấm **File → Options**.
2. Chọn **Advanced**, kéo tới nhóm **General** (gần cuối danh sách).
3. **Bỏ chọn** ô **"Scale content for A4 or 8.5 x 11" paper sizes**.
4. Bấm **OK**. Không cần khởi động lại Excel.

Office giao diện tiếng Việt: **Tệp → Tùy chọn → Nâng cao → nhóm Chung**, bỏ chọn ô có nội dung tương ứng (điều chỉnh tỷ lệ nội dung cho khổ giấy A4 hoặc 8,5 x 11").

Sau khi bỏ chọn, Xuất PDF, In trực tiếp và Print Preview đều giữ đúng khổ giấy, lề và tỷ lệ đã đặt trong Page Setup.

> Bản add-in phát hành sau ngày 08/12/2026 tự tắt tạm tùy chọn này trong lúc **Xuất PDF** (form In và Xuất PDF vùng chọn), xuất xong trả lại như cũ. Vẫn nên bỏ chọn theo các bước trên để in giấy và xuất PDF từ Excel cũng đúng khổ.

[↑ Về Mục lục](#mục-lục)

---

## 3. Kiểm tra lại file PDF

Mở file PDF, xem kích thước trang (Adobe Reader: **File → Properties → Page Size**; trình duyệt Edge: **Print → khổ giấy** hiện ở bản xem trước):

| Kích thước trang | Kết luận |
|---|---|
| 21 × 29,7 cm (8,27 × 11,69 in) | A4 — đúng |
| 21,59 × 27,94 cm (8,5 × 11 in) | Letter — tùy chọn trên vẫn đang bật, làm lại mục 2 |

[↑ Về Mục lục](#mục-lục)
