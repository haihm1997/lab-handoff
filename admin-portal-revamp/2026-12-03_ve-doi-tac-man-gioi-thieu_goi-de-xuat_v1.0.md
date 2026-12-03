---
doc_type: goi-de-xuat-lab
template_version: v0.1 (27/11/2026)
chu_de: "PRD-E3 Về đối tác và màn giới thiệu trên host app (UD-22) — OneID Admin Portal revamp"
phien_ban: v1.0
ngay: 2026-12-03
nguoi_chot: Hoàng Hải
trang_thai: Đã chốt ở Lab theo uỷ quyền POC (đợt hoàn thiện, phiếu Jarvis 13); chờ anh duyệt ở review cuối
anh_chup_nguon: "inventory nháp 27/11/2026 dòng 40, 42, 43 (Backlog #10, #11); inventory v1 UD-20, UD-22; gói PRD-E2 v1.2 (99_ban-giao); PRD-C v1.4"
dich_o_cong_ty: "OneID-phase0/<thư mục Admin portal revamp>/ → Discovery summary (phần A) + solution brief v0.2 (phần B)"
nguyen_mau: "admin-portal-revamp/04-ui-ux/2026-12-03_hai-section-admin-portal_mvp_v10.html (dựng từ v9; nghiệm thu Đạt 03/12/2026, biên bản chờ anh duyệt)"
ban_nhap_goc: "admin-portal-revamp/03-prd/2026-12-03_ve-doi-tac-man-gioi-thieu_goi-de-xuat_NHAP.md"
---

# Gói đề xuất — Về đối tác và màn giới thiệu trên host app (PRD-E3, UD-22)

## 0. Tóm tắt (đọc trong 1 phút)

- **Nguồn rất mỏng.** Lab chỉ có hai dòng backlog: #10 "Gợi ý quy ước đoạn 'Về đối tác' (body_text đầu của intro_1)" và #11 "Cấu hình màn giới thiệu OneID trên host app tách khỏi cấu hình tenant". Anh chưa chép nội dung backlog từ repo công ty. Anh giao làm hết để check thực tế (03/12 17:48), nên gói này viết từ hai dòng đó; mọi chỗ vượt nguồn ghi **[GIẢ ĐỊNH]** và vào C1.
- **#10:** trình soạn Màn giới thiệu có khung "Gợi ý cho đoạn Về đối tác" với mẫu câu và giới hạn độ dài; chỉ cảnh báo, không chặn gửi duyệt.
- **#11:** menu Nội dung Mini App thêm tab "Màn giới thiệu trên host app": mỗi host app một bộ nội dung, tách khỏi tenant, dùng lại trình soạn, vòng đời bản và duyệt phát hành của PRD-E2.
- **KPI:** tỷ lệ bản nội dung có đoạn "Về đối tác" đạt quy ước. Baseline `[CHƯA CÓ]`.
- **Đối chiếu lớn nhất ở công ty:** nội dung Backlog #10, #11; host app là gì và có bao nhiêu; ai sở hữu màn giới thiệu trên host app.

## A. Khám phá

### A1. Vấn đề

| Ai | Khi nào | Mất gì | Bằng chứng |
|---|---|---|---|
| Quản trị nội dung | Soạn đoạn đầu Màn giới thiệu của app | Mỗi app tự viết, không có quy ước, đoạn dài ngắn và ý khác nhau | Backlog #10 (inventory nháp dòng 42). Lỗi cụ thể: **[GIẢ ĐỊNH]**, Lab không có số liệu |
| Quản trị nội dung, chủ host app | Cần đổi màn giới thiệu OneID hiện trên host app | Màn này đang gắn với cấu hình tenant, không có chỗ sửa riêng | Backlog #11 (inventory nháp dòng 43): "tách khỏi cấu hình tenant" |

- **Vấn đề gốc (em suy luận, chưa có nguồn):** nội dung giới thiệu OneID có hai tầng: tầng app (3 màn trong Mini App của tenant, PRD-E2) và tầng host app (màn khách thấy ở app chủ). Portal mới có công cụ cho tầng app; tầng host app chưa có chỗ, và tầng app thiếu hướng dẫn viết.

### A2. Phương án

| # | Phương án | Ưu | Nhược | Chọn / Loại |
|---|---|---|---|---|
| 1 | #10 gợi ý trong trình soạn; #11 mục riêng trong menu Nội dung Mini App, dùng lại trình soạn và duyệt của PRD-E2 | Dùng lại tối đa; không đụng tenant | Thêm một loại thẻ đề nghị | **Chọn** (Vision quyết theo POC, V1) |
| 2 | #11 đặt trong Cấu hình dùng chung | Đúng tính chất "chung" | Ngoài hai section anh quan tâm; Cấu hình dùng chung chưa được revamp (câu xuyên gói 16) | Loại |
| 3 | #10 chặn gửi khi đoạn không đạt quy ước | Ép chất lượng | Quy ước chưa có nguồn, chặn sai sẽ cản việc | Loại |

### A3. Checklist và phản biện

| Mục | Kết quả | Ghi chú |
|---|---|---|
| Dữ liệu cá nhân | Pass | Không có dữ liệu khách trong nội dung |
| Consent | Có điều kiện | Đoạn về chia sẻ dữ liệu trên host app đứng trước luồng đồng ý: mọi thay đổi khối này là Rủi ro cao (Quy tắc 3) [GIẢ ĐỊNH]; câu DPO như PRD-E2 C3 câu 1 |
| Khách rút lại | Pass | Không đổi cơ chế rút |
| Chuyển giữa pháp nhân | Có điều kiện | Câu về chia sẻ phải đúng pháp nhân nhận; người duyệt thấy khối này trong bảng thay đổi |
| Hệ thống phụ thuộc | Có điều kiện | Host app đọc nội dung đã phát hành `[CHƯA CÓ]` (C3 câu 2) |
| Lộ tài khoản ở app khác | Pass | Màn không có khối liệt kê app theo dữ liệu khách; trình soạn không cho thêm khối loại đó (Quy tắc 2) |
| KPI | Có (chưa đo được) | B3 |

| Góc | Rủi ro | Cách kiểm chứng rẻ nhất |
|---|---|---|
| Người vận hành | Gợi ý bị bỏ qua | Đếm tỷ lệ bản đạt quy ước sau 1 tháng |
| Kỹ thuật | Host app chưa đọc nội dung từ OneID | Hỏi tech lead (C3) |
| Pháp lý | Câu nói về chia sẻ dữ liệu ở host app | Cùng câu DPO của PRD-E2 |
| Vận hành | Không rõ ai sở hữu màn host app | C3 |
| Chi phí | Thêm loại đề nghị | Dùng lại khung PRD-C, thẻ mới một dòng |

**Kết luận:** Khả thi có điều kiện: nội dung backlog và chủ sở hữu màn host app đối chiếu ở công ty.

### A4. Quyết định ở Lab

Anh chưa chốt quyết định riêng cho gói này. Anh giao làm hết tính năng (03/12 17:48, phiếu Jarvis 13). **Vision quyết theo uỷ quyền POC, chờ anh xác nhận:**

| # | Điểm | Vision quyết | Căn cứ |
|---|---|---|---|
| V1 | Chỗ đặt #11 | Tab "Màn giới thiệu trên host app" trong menu Nội dung Mini App | Inventory ghi #11 thuộc nhóm Nội dung Mini App, vai trò Quản trị nội dung |
| V2 | #10 cảnh báo hay chặn | Chỉ cảnh báo | Quy ước chưa có nguồn |
| V3 | Quy ước đoạn "Về đối tác" | Tối đa 200 ký tự; nói đối tác là ai và khách được gì khi liên kết; không nêu ưu đãi cụ thể (ưu đãi thuộc UD-23) **[GIẢ ĐỊNH]** | Không có nguồn; đặt để dựng được |
| V4 | Duyệt màn host app | Cùng vòng đời bản, thao tác và tự huỷ như phát hành nội dung Mini App (PRD-E2 Quy tắc 1, 3); thẻ mới "Phát hành màn giới thiệu host app"; Rủi ro cao khi đổi đoạn nói về chia sẻ dữ liệu | Thống nhất PRD-E2 |
| V5 | Danh sách host app | Dữ liệu giả 2 host app: "Host A", "Host B" **[GIẢ ĐỊNH]** | Lab không có danh sách |

### A5. Nguyên mẫu đã chứng minh gì

MVP v10 (Đạt, biên bản `04-ui-ux/2026-12-03_hai-section-admin-portal_mvp_v10_nghiem-thu.md`, chờ anh duyệt): khung gợi ý, Chèn mẫu hỏi và hoàn tác, cảnh báo 200 ký tự không chặn; tab host app với bảng Host A, Host B, lỗi tải, rỗng; trình soạn một màn có luật khối, chặn gửi khi khối lỗi; thẻ "Phát hành màn giới thiệu host app" Rủi ro cao ở lần đầu và khi đổi đoạn chia sẻ dữ liệu. 20/20 kịch bản B10 chạy trực tiếp.

## B. Nháp gần solution brief

### B1. Executive Summary

Thêm hướng dẫn viết đoạn "Về đối tác" ngay trong trình soạn Màn giới thiệu, và một nơi riêng để soạn, duyệt màn giới thiệu OneID trên host app, tách khỏi cấu hình tenant, dùng lại toàn bộ cơ chế bản và duyệt của Nội dung Mini App.

### B2. Problem Statement

Quản trị nội dung viết đoạn giới thiệu đối tác mà không có quy ước, nên chất lượng mỗi app một kiểu. Màn giới thiệu OneID trên host app không có chỗ sửa riêng vì đang gắn với cấu hình tenant. (Theo hai dòng Backlog #10, #11; chi tiết vấn đề chưa có nguồn.)

### B3. Goals & Success Metrics

| Chỉ số | Loại | Cách tính | Nguồn | Baseline | Target | Đã đo được chưa |
|---|---|---|---|---|---|---|
| Tỷ lệ bản có đoạn "Về đối tác" đạt quy ước | Chính | Bản Đang chạy có đoạn đầu ≤ 200 ký tự và không cảnh báo ÷ tổng bản Đang chạy | Lịch sử bản | `[CHƯA CÓ]` | `[CHƯA CÓ]` | Chưa |
| Click link rate sau khi phát hành màn host app | Guardrail | Như PRD-E2 B3 | Sự kiện liên kết | `[CHƯA CÓ]` | Không giảm | Chưa |

Open Risk: số nền do PO OneID lấy khi có số liệu (B15).

### B4. Business & Process Flows

```mermaid
flowchart TD
  A[Quản trị nội dung] --> B{Soạn gì}
  B -->|Màn giới thiệu của app| C[Trình soạn PRD-E2<br/>khung Gợi ý Về đối tác]
  C --> D[Cảnh báo nếu vượt quy ước<br/>không chặn]
  D --> E[Gửi duyệt như PRD-E2]
  B -->|Màn giới thiệu trên host app| F[Tab Màn giới thiệu trên host app<br/>chọn host app]
  F --> G[Trình soạn một màn]
  G --> H[Gửi duyệt: thẻ Phát hành màn giới thiệu host app]
  H --> I[Phê duyệt → host app thấy bản mới]
```

### B5. Product Scope

| # | Tính năng | MoSCoW | Kịch bản |
|---|---|---|---|
| 1 | Khung "Gợi ý cho đoạn Về đối tác" ở khối đoạn đầu Màn giới thiệu: mẫu câu, nút "Chèn mẫu", bộ đếm, cảnh báo khi vượt 200 ký tự (Quy tắc 1) | Should | B10.1 |
| 2 | Tab "Màn giới thiệu trên host app": danh sách host app, trang nội dung mỗi host app, trình soạn một màn (Quy tắc 2) | Must | B10.2 |
| 3 | Vòng đời bản, gửi duyệt, duyệt theo PRD-E2; thẻ loại mới (Quy tắc 3) | Must | B10.3 |

**Ngoài phạm vi:** ưu đãi trên màn (UD-23, `[scheduled PRD-E4]`); quản lý danh sách host app (`[CHƯA CÓ]`, C3).

### B6. Assumptions & Constraints

**Giả định:** V3, V5 ở A4; host app đọc nội dung đã phát hành từ OneID trong 10 phút như Mini App **[GIẢ ĐỊNH]**.

**Ràng buộc kế thừa:** PRD-E2 Quy tắc 2 (thân hộp), 3 (vòng đời bản), 5 (một cách gọi bản), 6 (gửi duyệt, chặn), J1, J2, U7; PRD-C Quy tắc 1–9b; luật lý do.

**Quy tắc 1 — Gợi ý đoạn "Về đối tác" (#10)**
- Ở trình soạn PRD-E2, Màn giới thiệu, khối đoạn chữ đầu tiên: khung "Gợi ý cho đoạn Về đối tác" hiện bên dưới ô sửa: câu hướng dẫn B11.1, mẫu câu B11.2, nút "Chèn mẫu", bộ đếm "N/200".
- "Chèn mẫu": ô trống thì điền mẫu ngay (tên app điền sẵn). Ô đã có chữ thì hỏi B11.6 ("Thay bằng mẫu" · "Quay lại"); thay rồi vẫn hoàn tác được bằng nút "Hoàn tác" tới khi rời khối.
- Sửa về dưới hoặc bằng 200 ký tự thì cảnh báo và nhãn "Chưa theo gợi ý" tự mất.
- Vượt 200 ký tự: dòng cảnh báo B11.3 dưới ô; khối có nhãn vàng "Chưa theo gợi ý". Không chặn Lưu nháp, Gửi duyệt (V2).
- Hộp duyệt phát hành: dòng của khối này trong bảng Thay đổi có nhãn "Chưa theo gợi ý" nếu vượt.
- Nguồn: Backlog #10; V2, V3. Kịch bản: B10.1.

**Quy tắc 2 — Màn giới thiệu trên host app (#11)**
- Menu Nội dung Mini App có hai tab: "Mini App của tenant" (PRD-E2, giữ nguyên) và "Màn giới thiệu trên host app".
- Tab mới: bảng host app (tên, Đang chạy Bản #N hoặc "Chưa phát hành", Bản nháp, Cập nhật gần nhất). Bấm dòng mở trang nội dung của host app, bố cục như trang nội dung PRD-E2 Quy tắc 8 (thẻ Đang chạy, thẻ Bản nháp, khối Đề nghị đang mở, tab Các bản, Lịch sử phát hành).
- Trình soạn một màn "Màn giới thiệu OneID", khung xem trước điện thoại. **Luật khối** (toàn bộ **[GIẢ ĐỊNH]**, C1 dòng 3):

| Khối | Bắt buộc | Xoá được | Giới hạn |
|---|---|---|---|
| Tiêu đề | Có | Không | ≤ 60 ký tự |
| Đoạn giới thiệu | Có | Không | ≤ 200 ký tự |
| Danh sách lợi ích | Không | Có | 1–4 mục, mỗi mục ≤ 60 ký tự |
| Nút "Liên kết ngay" | Có | Không | Nhãn ≤ 20 ký tự |
| Đoạn về chia sẻ dữ liệu | Có | Không | ≤ 300 ký tự |

- Không thêm được khối loại khác (không có khối liệt kê app). Vượt giới hạn hoặc thiếu khối bắt buộc: ô báo lỗi; Gửi duyệt bị chặn bằng băng liệt kê khối lỗi (như PRD-E2 Quy tắc 6, câu B11.7 của gói này).
- Bảng host app không tải được: câu B11.8 và nút "Thử lại". Chưa có host app nào: câu B11.9.
- Không gắn tenant: không có trạng thái tenant, không tự huỷ khi tenant ngưng.
- Nguồn: Backlog #11; V1, V5. Kịch bản: B10.2.

**Quy tắc 3 — Thẻ loại "Phát hành màn giới thiệu host app"** (thêm dòng vào bảng thẻ PRD-C Quy tắc 1)

| Cột | Giá trị |
|---|---|
| Nhóm · Loại | Nội dung · Phát hành màn giới thiệu host app |
| Đối tượng | "<tên host app> · Bản #N" |
| Gửi · Duyệt | Quản trị nội dung · Quản trị nội dung (khác người gửi lần gần nhất) |
| Thao tác | Phê duyệt · Trả lại · Từ chối; trên dòng hàng chờ chỉ Xem, Từ chối (như PRD-E2 J1) |
| Rủi ro | Thường; Cao khi khối "Đoạn về chia sẻ dữ liệu" có bất kỳ dòng thay đổi nào, hoặc lần phát hành đầu |
| Hạn | 7 ngày [ĐỐI CHIẾU] |
| Luật 1 đề nghị mở | Không |
| Tự huỷ khi tenant ngưng | Không áp (không gắn tenant) |
| Khối đặc thù | Bảng Khối · Hiện tại · Mới và "Xem trước hai bản" (như PRD-E2 Quy tắc 2) |

- Nguồn: V4. Kịch bản: B10.3.

**Quyền:** Quản trị nội dung soạn, gửi, duyệt (khác người gửi); vai trò khác xem.

**Vòng đời:** bản như PRD-E2 Quy tắc 3, bỏ cạnh "Huỷ khi tenant ngưng".

### B7. Phụ thuộc giữa Epic

PRD-E2 (trình soạn, vòng đời bản); PRD-C (thẻ loại, hàng chờ). Ảnh hưởng chéo: PRD-C bảng thẻ thêm một dòng; PRD-E2 trình soạn thêm khung gợi ý (C1).

### B8. Dependencies & Integrations

| Hệ thống | Dùng để | Khi lỗi |
|---|---|---|
| Host app | Đọc bản Đang chạy của màn giới thiệu | `[CHƯA CÓ]`; hành vi tạm như PRD-E2 B8 |

### B9. Non-Functional Requirements

Theo PRD-E2 B9 [ĐỐI CHIẾU].

### B10. Kịch bản nghiệm thu nghiệp vụ

Dữ liệu giả: chị Hoa (Quản trị nội dung, soạn), chị Thu (Quản trị nội dung, duyệt); host app "Host A" (Bản #2 Đang chạy), "Host B" (Chưa phát hành, Bản #1 Bản nháp); Gạo Demo (PRD-E2).

**10.1 Gợi ý Về đối tác**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.1.1 | Happy | Chị Hoa sửa khối đoạn đầu Màn giới thiệu Gạo Demo | Xem dưới ô sửa | Khung gợi ý có câu B11.1, mẫu B11.2, nút "Chèn mẫu", bộ đếm |
| 10.1.2 | Happy | Như trên | Bấm "Chèn mẫu" | Ô có mẫu câu với tên "Gạo Demo"; bộ đếm dưới 200 |
| 10.1.3 | Alt | Như trên | Gõ đoạn 230 ký tự | Bộ đếm "230/200"; cảnh báo B11.3; khối nhãn "Chưa theo gợi ý"; Lưu nháp, Gửi duyệt vẫn bấm được |
| 10.1.4 | Alt | Đề nghị có khối vượt 200 ký tự | Chị Thu mở hộp duyệt | Dòng khối có nhãn "Chưa theo gợi ý" |
| 10.1.5 | Edge | Ô đoạn đầu đã có chữ | Bấm "Chèn mẫu" | Hộp hỏi B11.6; "Quay lại" giữ nguyên chữ cũ |
| 10.1.6 | Edge | Đã bấm "Thay bằng mẫu" | Bấm "Hoàn tác" | Ô trở lại chữ cũ |
| 10.1.7 | Alt | Ô đang 230 ký tự, nhãn "Chưa theo gợi ý" | Xoá còn 180 ký tự | Cảnh báo và nhãn mất |

**10.2 Màn giới thiệu trên host app**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.2.1 | Happy | Chị Lan mở Nội dung Mini App | Bấm tab "Màn giới thiệu trên host app" | Bảng 2 host app; Host A "Bản #2", Host B "Chưa phát hành · Có bản nháp" |
| 10.2.2 | Happy | Như trên | Bấm Host A | Trang nội dung Host A: thẻ Đang chạy Bản #2, tab Các bản, Lịch sử phát hành; không có trạng thái tenant |
| 10.2.3 | Happy | Chị Hoa ở trang Host B | Mở bản nháp, sửa Tiêu đề, Lưu nháp | "Đã lưu nháp."; xem trước điện thoại đổi |
| 10.2.4 | Error | Chị Lan (Cấu hình hệ thống) ở trang Host A | Tìm nút soạn | Không có "Soạn bản nháp mới" |
| 10.2.5 | Error | Bản nháp Host B, ô Tiêu đề 75 ký tự | Bấm Gửi duyệt | Không mở hộp gửi; băng B11.7 liệt kê "Tiêu đề: quá 60 ký tự" |
| 10.2.6 | Error | Danh sách host app không tải được | Chị Lan mở tab | Câu B11.8 và nút "Thử lại" |
| 10.2.7 | Edge | Chưa có host app nào | Mở tab | Câu B11.9 |

**10.3 Gửi và duyệt**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.3.1 | Happy | Host B Bản #1 nháp, hộp gửi có lý do | Chị Hoa bấm Gửi duyệt | Đề nghị "Nội dung · Phát hành màn giới thiệu host app · Host B · Bản #1", Rủi ro cao (lần đầu) |
| 10.3.2 | Happy | Chị Thu ở tab Chờ duyệt | Xem dòng đề nghị Host B | Chỉ có "Xem", "Từ chối" |
| 10.3.3 | Happy | Hộp xác nhận Rủi ro cao đang mở | Chị Thu bấm Phê duyệt | Host B Bản #1 Đang chạy; câu "Đã phê duyệt. App thấy bản mới trong vòng 10 phút." **[GIẢ ĐỊNH]** |
| 10.3.4 | Alt | Host A Bản #3 đổi Tiêu đề | Chị Thu mở hộp | Bảng Khối · Hiện tại · Mới chỉ có Tiêu đề; không Rủi ro cao |
| 10.3.5 | Error | Chị Hoa là người gửi | Chị Hoa mở hộp | Không có nút quyết định; câu PRD-C B11.5 |
| 10.3.6 | Happy | Host A Bản #3 sửa "Đoạn về chia sẻ dữ liệu" | Chị Thu mở hộp | Huy hiệu Rủi ro cao; Phê duyệt qua hộp xác nhận |

### B11. Câu chữ hiển thị (nháp, Vision đặt theo 6 nguyên tắc rà câu chữ; chờ anh duyệt)

| # | Chỗ | Câu | Kịch bản |
|---|---|---|---|
| 11.1 | Hướng dẫn | "Đoạn này giới thiệu <tên app> với khách: đối tác là ai, khách được gì khi liên kết. Tối đa 200 ký tự, không nêu ưu đãi cụ thể." | 10.1.1 |
| 11.2 | Mẫu câu | "<tên app> là đối tác của OneID. Liên kết tài khoản để đăng nhập nhanh và dùng dịch vụ <tên app> không cần nhập lại thông tin." | 10.1.2 |
| 11.3 | Cảnh báo | "Đoạn này dài hơn gợi ý (N/200 ký tự). Vẫn gửi duyệt được." | 10.1.3 |
| 11.4 | Nhãn, tab, nút | "Gợi ý cho đoạn Về đối tác" · "Chèn mẫu" · "Chưa theo gợi ý" · tab "Mini App của tenant" · "Màn giới thiệu trên host app" | 10.1.1, 10.2.1 |
| 11.5 | Tên màn, khối | "Màn giới thiệu OneID" · "Tiêu đề" · "Đoạn giới thiệu" · "Danh sách lợi ích" · "Nút Liên kết ngay" · "Đoạn về chia sẻ dữ liệu" | 10.2.3 |
| 11.6 | Hỏi khi Chèn mẫu | "Đoạn này đã có chữ. Thay bằng mẫu?" · "Thay bằng mẫu" · "Quay lại" · nút "Hoàn tác" | 10.1.5, 10.1.6 |
| 11.7 | Chặn gửi do khối lỗi | "Còn N khối chưa đúng. Sửa các khối dưới đây rồi gửi duyệt." | 10.2.5 |
| 11.8 | Danh sách host app không tải được | "Chưa tải được danh sách host app. Thử lại." | 10.2.6 |
| 11.9 | Chưa có host app | "Chưa có host app nào." | 10.2.7 |
| 11.10 | Hộp duyệt, lần phát hành đầu của màn host app | "Đây là lần phát hành đầu tiên của màn giới thiệu này. Anh kiểm kỹ trước khi phê duyệt." (khi đổi "Đoạn về chia sẻ dữ liệu" dùng câu Rủi ro cao của PRD-E2) | 10.3.1 |

Câu kế thừa: PRD-E2 B11 (thẻ bản, hộp gửi, hộp duyệt); PRD-C B11.5, B11.13.

### B12. Từ dùng trong tài liệu

| Từ | Nghĩa |
|---|---|
| Host app | App chủ mở Mini App OneID (theo knowledge Lab: "App mở Mini App OneID, ví dụ OneU"; GLOSS-002, GLOSS-007 [ĐỐI CHIẾU]) |
| Màn giới thiệu trên host app | Màn khách thấy ở host app trước khi vào luồng OneID **[GIẢ ĐỊNH]** |

### B13. Persona và dữ liệu mẫu

Quản trị nội dung, Cấu hình hệ thống; dữ liệu ở B10. PERSONA: [ĐỐI CHIẾU].

### B14. Industry Lens

| Trường | Nội dung |
|---|---|
| Lĩnh vực | Nền tảng định danh dùng chung |
| Quy định | Luật 91/2025/QH15 (thông báo khi xin đồng ý) `unverified-current-source` |
| Thực hành tốt | Hướng dẫn viết ngay tại chỗ soạn; duyệt bốn mắt cho câu nói về dữ liệu |
| Rủi ro ngành | Câu giới thiệu hứa quá điều app làm |
| Câu hỏi Legal/DPO | Như PRD-E2 C3 câu 1 |

### B15. Rủi ro, Open Risks, Câu hỏi mở

| # | Nội dung | Mức | Đích |
|---|---|---|---|
| 1 | Gói viết từ hai dòng backlog; có thể lệch ý định gốc | Cao | Anh chép Backlog #10, #11 và đối chiếu trước khi chép sang công ty |
| 2 | Host app chưa đọc nội dung từ OneID | Cao | C3 câu 2 |
| 3 | Số nền KPI | TB | PO OneID lấy khi có số liệu, trước khi chốt brief ở công ty |

### B16. Mã hiện có bị chạm (theo ảnh chụp 27/11)

| Mã | Chạm thế nào |
|---|---|
| SCREEN-041, SCREEN-042, US-016 | Thêm tab và khung gợi ý |
| SCREEN-044, FR-032 | Thẻ loại mới |
| Backlog #10, #11 | Hiện thực |

## C. Việc phải làm ở công ty

### C1. Cần đối chiếu

| # | Điều gói giả định | Kiểm ở đâu | Ảnh hưởng |
|---|---|---|---|
| 1 | Nội dung Backlog #10, #11 khớp cách hiểu ở A1 | Repo `docs/product-backlog.md` | Toàn gói |
| 2 | Quy ước 200 ký tự, mẫu câu (V3) | Product, đối tác | Quy tắc 1 |
| 3 | Danh sách host app, khối của màn host app (V5) | Product chủ host app | Quy tắc 2 |
| 4 | Ảnh hưởng chéo: PRD-C bảng thẻ thêm dòng; PRD-E2 trình soạn thêm khung gợi ý, menu thêm tab | Gói PRD-C, PRD-E2 khi chép | Quy tắc 2, 3 |

### C2. Ký hiệu cần thay

"Host A", "Host B" là dữ liệu giả.

### C3. Câu hỏi chỉ trả lời được ở công ty

| # | Câu hỏi | Hỏi ai | Chặn gì |
|---|---|---|---|
| 1 | Ai sở hữu màn giới thiệu trên host app | Product | Quy tắc 2 |
| 2 | Host app có đọc nội dung từ OneID không | Tech lead | Quy tắc 2, B8 |

### C4. Bước tiếp theo ở công ty

1. Đối chiếu C1 với Backlog #10, #11. 2. Phần A → Discovery summary. 3. Phần B → solution brief. 4. Bước 4–6 quy trình công ty.

## Tự kiểm trước khi chốt ở Lab

- [x] Không URL nội bộ, tên thật, số Jira, email
- [x] Không mã mới
- [x] Phần A có vấn đề, ≥ 2 phương án, checklist, phản biện, kết luận
- [x] KPI có công thức, nguồn, đã đo chưa
- [x] Mỗi Must có Happy và Error
- [ ] A5 (chờ MVP v10)
- [x] Không "chờ SA" trong kịch bản
- [x] Tự đứng được

## Nguồn

- Inventory nháp 27/11/2026 dòng 40, 42, 43; inventory v1 UD-20, UD-22
- Knowledge Lab `00_setup/knowledge/OneID_nen-tang-on-dinh_v0.3-lab.md` (Host app)
- Gói đã chốt ở Lab: PRD-E2 v1.2, PRD-C v1.4

## Nhật ký

| Ngày | Phiên bản | Thay đổi |
|---|---|---|
| 03/12/2026 | v1.0 | Bản chốt từ nháp v0.3: gói mới UD-22, Happy Hogan ĐẠT 90 vòng 2; K1 nguồn mỏng đối chiếu ở công ty (chờ anh duyệt ở review cuối) |
| 03/12/2026 | v0.3 | B11.10 câu xác nhận lần phát hành đầu (Dum-E đặt ở MVP v10, Vision giữ); A5 theo nghiệm thu MVP v10 |
| 03/12/2026 | v0.2 | Sửa theo chấm vòng 1 (60/100): luật khối màn host app (K2), Chèn mẫu hỏi và hoàn tác (K3), lỗi tải và rỗng của bảng host app, Rủi ro cao khi đổi đoạn chia sẻ dữ liệu và gỡ nhãn Chưa theo gợi ý (K4); A3 tách 6 câu; một cách gọi "tab". Chấm vòng 2 ĐẠT 90/100. K1: Jarvis chọn để nguyên giả định, đối chiếu ở công ty (phiếu Jarvis 14), chờ anh ở review cuối |
| 03/12/2026 | v0.1 | Vision viết theo phiếu Jarvis 13 (lời anh 03/12 17:48 "hoàn thành hết các tính năng"), từ hai dòng backlog; giả định có nhãn; V1–V5 Vision quyết theo POC |
