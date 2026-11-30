# OneID Lab — kho bàn giao

Kho một chiều: **Lab (Mac cá nhân) → máy công ty**. Máy công ty chỉ clone/pull bằng token chỉ đọc, không push.

## Kho chứa gì

| Được đưa vào | Không đưa vào |
|---|---|
| Gói đề xuất đã chốt `YYYY-MM-DD_<chu-de>_goi-de-xuat_vX.Y.md` | File `_NHAP`, bản cũ `_cu/` |
| Nguyên mẫu HTML đã nghiệm thu **Đạt** `YYYY-MM-DD_<man-hoac-luong>_vX.html` | Ảnh chụp QC, `screenshots/`, mọi ảnh |
| `MANIFEST.md` (sổ bàn giao) | `.xlsx`, `.csv`, `.pdf` |
| | `TRANG-THAI.md`, `NHAT-KY-DONG-BO.md`, `HANDOFF_*`, instruction, knowledge |

Mọi nội dung đã làm sạch theo L3: không URL nội bộ, không tên tenant thật, không số Jira thật, không email công ty, không app nhóm siêu ứng dụng, chỉ dữ liệu giả.

## Cấu trúc

```
<chu-de>/
  YYYY-MM-DD_<chu-de>_goi-de-xuat_vX.Y.md
  prototype/
    YYYY-MM-DD_<man-hoac-luong>_vX.html
MANIFEST.md
```

## Quy trình bàn giao (Mac)

1. Anh chốt gói hoặc nguyên mẫu trong Lab.
2. Chép bản chốt vào đúng thư mục chủ đề trong kho này (bản gốc ở Lab giữ nguyên).
3. Thêm một dòng vào `MANIFEST.md`.
4. `git add` từng file, `git commit` (hook tự quét), xem lại diff, `git push`, gắn tag `bg-YYYY-MM-DD-<chu-de>`.

## Phía công ty

- Clone vào `OneID-phase0\_lab-inbox\`, tách khỏi `oneid-meta` và thư mục Epic.
- Mỗi lần bàn giao: `git pull`, rồi anh chuyển file sang thư mục Epic và đối chiếu theo L9 (danh sách [ĐỐI CHIẾU], thay ký hiệu bằng định danh thật).
- Kết quả đối chiếu đi ngược về Lab bằng chép tay, đã làm sạch. Không dùng kho này cho chiều ngược.
