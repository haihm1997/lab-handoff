---
doc_type: goi-de-xuat-lab
template_version: v0.1 (27/11/2026)
chu_de: "PRD-E4 Cấu hình ưu đãi (UD-23) — OneID Admin Portal revamp"
phien_ban: v1.0
ngay: 2026-12-03
nguoi_chot: Hoàng Hải
trang_thai: Đã chốt ở Lab theo uỷ quyền POC (đợt hoàn thiện, phiếu Jarvis 13); chờ anh duyệt ở review cuối
anh_chup_nguon: "inventory nháp 27/11/2026 dòng 44 và mục câu hỏi (UD-23: PRD nguồn DRAFT, chưa import PRISM, còn 4 câu PO cần chốt); inventory v1 UD-20 (trình soạn ghi 'Ưu đãi lấy từ danh mục ưu đãi, không soạn ở đây'), UD-23; gói PRD-E2 v1.2, PRD-C v1.4"
dich_o_cong_ty: "OneID-phase0/<thư mục Admin portal revamp>/ → Discovery summary (phần A) + solution brief v0.2 (phần B)"
nguyen_mau: "admin-portal-revamp/04-ui-ux/2026-12-03_hai-section-admin-portal_mvp_v10.html (dựng từ v9; nghiệm thu Đạt 03/12/2026, biên bản chờ anh duyệt)"
ban_nhap_goc: "admin-portal-revamp/03-prd/2026-12-03_uu-dai_goi-de-xuat_NHAP.md"
---

# Gói đề xuất — Cấu hình ưu đãi (PRD-E4, UD-23)

## 0. Tóm tắt (đọc trong 1 phút)

- **Nguồn mỏng.** Lab có một dòng inventory: "Cấu hình ưu đãi: thứ tự Trang chủ (tối đa X thẻ), trang Quyền lợi (banner, tab theo app), Chi tiết ưu đãi", vai trò Quản trị nội dung, duyệt hai người: Có; PRD nguồn còn DRAFT với 4 câu PO cần chốt (nội dung 4 câu không có ở Lab). Trình soạn nội dung hiện ghi "Ưu đãi lấy từ danh mục ưu đãi, không soạn ở đây". Mọi chỗ vượt nguồn ghi **[GIẢ ĐỊNH]**.
- **Giải pháp (Vision quyết theo POC):** mục menu mới "Ưu đãi" trong nhóm Ứng dụng, ba màn: Trang chủ (chọn và sắp tối đa X thẻ), Quyền lợi (banner, tab theo app), Chi tiết ưu đãi (chỉ xem, lấy từ danh mục). Mỗi lần đổi là một **bản cấu hình ưu đãi**, gửi duyệt theo cùng vòng đời bản của PRD-E2.
- **KPI:** tỷ lệ khách mở chi tiết ưu đãi từ Trang chủ. Baseline `[CHƯA CÓ]`.
- **Đối chiếu lớn nhất ở công ty:** PRD nguồn DRAFT và 4 câu PO; giá trị X; danh mục ưu đãi lấy từ đâu.

## A. Khám phá

### A1. Vấn đề

| Ai | Khi nào | Mất gì | Bằng chứng |
|---|---|---|---|
| Quản trị nội dung | Muốn đổi ưu đãi khách thấy ở Trang chủ và trang Quyền lợi | Portal chưa có màn nào; trình soạn nói ưu đãi "không soạn ở đây" | Inventory v1 UD-20, UD-23; inventory nháp dòng 44 |
| Khách (gián tiếp) | Xem ưu đãi khi dùng OneID | Thứ tự, banner không đổi được theo chiến dịch **[GIẢ ĐỊNH]** | Không có số liệu |

- **Vấn đề gốc (em suy luận):** ưu đãi đã có danh mục ở nơi khác, nhưng chưa có chỗ quyết định ưu đãi nào hiện ở đâu, thứ tự nào, và chưa có duyệt hai người cho việc đó.

### A2. Phương án

| # | Phương án | Ưu | Nhược | Chọn / Loại |
|---|---|---|---|---|
| 1 | Mục "Ưu đãi" riêng, chỉ sắp và chọn từ danh mục; bản cấu hình và duyệt như PRD-E2 | Khớp câu "không soạn ở đây"; dùng lại vòng đời bản | Thêm một loại thẻ | **Chọn** (Vision quyết theo POC, V1) |
| 2 | Soạn ưu đãi (tiêu đề, ảnh, điều kiện) ngay trong portal | Đủ việc | Trái câu đang có trên trình soạn; danh mục đã ở nơi khác | Loại |
| 3 | Đặt trong trang tenant (mỗi app một mục) | Gần app | Trang chủ, banner là cấp toàn hệ thống, không thuộc một tenant **[GIẢ ĐỊNH]** | Loại |

### A3. Checklist và phản biện

| Mục | Kết quả | Ghi chú |
|---|---|---|
| Dữ liệu cá nhân | Pass | Cấu hình không có dữ liệu khách |
| Consent | Pass | Ưu đãi không phải màn đồng ý |
| Khách rút lại | Pass | Không đụng |
| Chuyển giữa pháp nhân | Pass | Không chuyển dữ liệu |
| Hệ thống phụ thuộc | Có điều kiện | Danh mục ưu đãi (B8, C1 dòng 3) |
| Lộ tài khoản ở app khác | Có điều kiện | Tab theo app hiện theo cấu hình, không theo việc khách có tài khoản ở app nào (nguyên tắc số 5 của BRD) **[GIẢ ĐỊNH, ĐỐI CHIẾU]** |
| KPI | Có (chưa đo được) | B3 |

| Góc | Rủi ro | Cách kiểm chứng rẻ nhất |
|---|---|---|
| Người vận hành | Không biết ưu đãi nào còn hạn | Hiện hạn ưu đãi từ danh mục ở mỗi thẻ; ưu đãi hết hạn có nhãn |
| Kỹ thuật | Danh mục ưu đãi chưa có API | C3 |
| Pháp lý | Nội dung ưu đãi là quảng cáo | Danh mục chịu trách nhiệm nội dung; portal chỉ sắp |
| Vận hành | X chưa có giá trị | Đặt mặc định 6, đối chiếu |
| Chi phí | Màn mới | Dùng lại khung bản, hàng chờ |

**Kết luận:** Khả thi có điều kiện: PRD nguồn và 4 câu PO đối chiếu ở công ty.

### A4. Quyết định ở Lab

Anh giao làm hết tính năng (03/12 17:48, phiếu Jarvis 13). **Vision quyết theo uỷ quyền POC, chờ anh xác nhận:**

| # | Điểm | Vision quyết | Căn cứ |
|---|---|---|---|
| V1 | Chỗ đặt và phạm vi | Mục "Ưu đãi" trong nhóm Ứng dụng; chỉ chọn, sắp, banner; không soạn ưu đãi | Inventory (Quản trị nội dung; câu "không soạn ở đây") |
| V2 | X (số thẻ tối đa ở Trang chủ) | 6 **[GIẢ ĐỊNH]** | Không có nguồn |
| V3 | Duyệt | Mỗi lần đổi là một bản cấu hình ưu đãi; vòng đời bản như PRD-E2 Quy tắc 3; thẻ loại "Phát hành cấu hình ưu đãi"; Thường (không có dữ liệu khách, không phải màn đồng ý) | Inventory "Duyệt 2 người: Có"; thống nhất PRD-E2 |
| V4 | Tab theo app | Tab có khi app Hoạt động và có ít nhất một ưu đãi được chọn; thứ tự tab do người vận hành sắp | Nguyên tắc số 5 của BRD: không theo dữ liệu khách |
| V5 | Ưu đãi hết hạn trong bản đang chạy | Tự ẩn phía khách; trên portal có nhãn "Đã hết hạn" | Tránh khách thấy ưu đãi hết hạn **[GIẢ ĐỊNH]** |

### A5. Nguyên mẫu đã chứng minh gì

MVP v10 (Đạt, biên bản `04-ui-ux/2026-12-03_hai-section-admin-portal_mvp_v10_nghiem-thu.md`, chờ anh duyệt): mục Ưu đãi trong nhóm Ứng dụng, trang theo bản; Trang chủ tối đa 6 thẻ, hộp chọn có "Đã chọn" và chặn ưu đãi hết hạn; Quyền lợi 3 banner, tab theo app tối đa 8; nhãn mục không còn hợp lệ trên trang và trong hộp duyệt; danh mục lỗi trong hộp chọn và khi mở trang; hộp duyệt có bảng Màn · Vị trí · Hiện tại · Mới. 25/25 kịch bản B10 chạy trực tiếp. Trần 10 ưu đãi mỗi tab kiểm bằng ưu đãi thử, vì danh mục mẫu mỗi app tối đa 4 ưu đãi.

## B. Nháp gần solution brief

### B1. Executive Summary

Thêm mục "Ưu đãi" để Quản trị nội dung quyết định ưu đãi nào hiện ở Trang chủ, banner và tab theo app ở trang Quyền lợi, theo thứ tự nào. Ưu đãi lấy từ danh mục có sẵn; mỗi lần đổi đi qua duyệt hai người như nội dung Mini App.

### B2. Problem Statement

Ưu đãi đã có danh mục, nhưng portal chưa có chỗ quyết định ưu đãi nào khách thấy ở đâu và theo thứ tự nào, và chưa có duyệt hai người cho thay đổi đó. (Theo một dòng inventory; PRD nguồn ở công ty còn DRAFT.)

### B3. Goals & Success Metrics

| Chỉ số | Loại | Cách tính | Nguồn | Baseline | Target | Đã đo được chưa |
|---|---|---|---|---|---|---|
| Tỷ lệ mở chi tiết ưu đãi từ Trang chủ | Chính | Lượt mở chi tiết từ thẻ Trang chủ ÷ lượt xem Trang chủ | Sự kiện phía khách | `[CHƯA CÓ]` | `[CHƯA CÓ]` | Chưa |
| Thời gian từ gửi tới phát hành cấu hình (trung vị) | Phụ | Như PRD-E2 | Hàng chờ | `[CHƯA CÓ]` | Không tăng | Chưa |
| Ưu đãi hết hạn còn hiện cho khách | Guardrail | Số lượt hiện ưu đãi đã hết hạn | Log phía khách | — | 0 | Chưa |

### B4. Business & Process Flows

```mermaid
flowchart TD
  A[Quản trị nội dung mở Ưu đãi] --> B[Trang chủ / Quyền lợi]
  B --> C[Bản nháp cấu hình: chọn, sắp từ danh mục]
  C --> D[Gửi duyệt: thẻ Phát hành cấu hình ưu đãi]
  D --> E{Người duyệt}
  E -->|Phê duyệt| F[Bản Đang chạy; khách thấy]
  E -->|Trả lại| C
  E -->|Từ chối| G[Bản Lưu trữ · Bị từ chối]
```

### B5. Product Scope

| # | Tính năng | MoSCoW | Kịch bản |
|---|---|---|---|
| 1 | Màn Trang chủ: danh sách thẻ ưu đãi (tối đa X), thêm từ danh mục, bỏ, đổi thứ tự (Quy tắc 1) | Must | B10.1 |
| 2 | Màn Quyền lợi: banner (chọn từ danh mục banner), tab theo app, ưu đãi trong từng tab (Quy tắc 2) | Must | B10.2 |
| 3 | Chi tiết ưu đãi: chỉ xem (tên, app, hạn, điều kiện tóm tắt), liên kết "Mở trong danh mục" (Quy tắc 3) | Should | B10.1.5 |
| 4 | Bản cấu hình, gửi duyệt, duyệt (Quy tắc 4) | Must | B10.3 |

**Ngoài phạm vi:** soạn ưu đãi `[rejected]` (thuộc danh mục); đo lường phía khách `[CHƯA CÓ]`.

### B6. Assumptions & Constraints

**Giả định:** V2, V5; danh mục ưu đãi trả tên, app, ảnh, hạn **[GIẢ ĐỊNH]**.

**Ràng buộc kế thừa:** PRD-E2 Quy tắc 3, 5, 8 (vòng đời bản, gọi bản, trang nội dung), J1, J2, U7; PRD-C Quy tắc 1–9b.

**Quy tắc 1 — Trang chủ**
- Danh sách thẻ theo thứ tự hiện cho khách; tối đa X = 6 **[GIẢ ĐỊNH]**. Đủ 6 thì nút "Thêm ưu đãi" tắt, câu B11.2.
- "Thêm ưu đãi" mở hộp chọn từ danh mục (tìm theo tên, lọc theo app); ưu đãi đã hết hạn không chọn được.
- Đổi thứ tự bằng nút lên, xuống; bỏ bằng nút "Bỏ".
- Mỗi thẻ: tên, app, hạn; hết hạn có nhãn "Đã hết hạn" (V5).
- Ưu đãi đã có trong Trang chủ thì trong hộp chọn có nhãn "Đã chọn", không chọn lại được.
- Bản cấu hình Trang chủ không có thẻ nào vẫn gửi được; hộp gửi hiện cảnh báo B11.7.
- Sửa ghi vào bản nháp cấu hình (Quy tắc 4). Kịch bản: B10.1.

**Quy tắc 2 — Trang Quyền lợi**
- Banner: tối đa 3 **[GIẢ ĐỊNH]**, chọn từ danh mục banner (có một danh mục banner **[GIẢ ĐỊNH]**, C1 dòng 3), đổi thứ tự.
- Tab theo app: thêm tab chọn app Hoạt động; mỗi tab chọn và sắp ưu đãi của app đó; tab không có ưu đãi thì không hiện cho khách (V4). App bị Ngưng sử dụng: tab tự ẩn phía khách, trên portal có nhãn "App ngưng sử dụng".
- Mỗi app tối đa một tab; tối đa 8 tab; mỗi tab tối đa 10 ưu đãi **[GIẢ ĐỊNH]**. Banner, ưu đãi đã chọn không chọn lại được trong cùng danh sách (nhãn "Đã chọn"). Đủ trần thì nút thêm tắt, câu B11.8.
- Không có tab nào dựa trên tài khoản của khách (nguyên tắc số 5 của BRD). Kịch bản: B10.2.

**Quy tắc 2b — Mục trong bản không còn hợp lệ** (toàn bộ **[GIẢ ĐỊNH]**, C1 dòng 3)
- Ưu đãi hết hạn hoặc bị gỡ khỏi danh mục, banner bị gỡ, hoặc app của thẻ, tab vừa Ngưng sử dụng, kể cả khi bản đang Chờ duyệt:
  - Trên portal: mục có nhãn "Đã hết hạn", "Đã gỡ khỏi danh mục" hoặc "App ngưng sử dụng".
  - Phía khách: mục tự ẩn, không đẩy mục khác lên thay.
  - Hộp duyệt: dòng của mục đó có nhãn tương ứng để người duyệt biết; vẫn Phê duyệt được.
- Danh mục không tải được khi mở trang Trang chủ hoặc Quyền lợi: thẻ hiện theo dữ liệu lần tải trước kèm băng B11.9; các nút Thêm tắt. Kịch bản: B10.1.7, B10.2.5–B10.2.7.

**Quy tắc 3 — Chi tiết ưu đãi**
- Bấm thẻ mở hộp chỉ xem: tên, app, hạn, điều kiện tóm tắt, ảnh (khối màu trong nguyên mẫu), liên kết "Mở trong danh mục" `[ĐỐI CHIẾU]`. Không sửa. Kịch bản: B10.1.5.

**Quy tắc 4 — Bản cấu hình ưu đãi và duyệt**
- Một bản cấu hình gồm Trang chủ và Quyền lợi. Mỗi lúc tối đa một bản nháp (Bản nháp, Chờ duyệt, Bị trả lại), của chung mọi Quản trị nội dung (như PRD-E2 J2, U7).
- Thẻ loại mới thêm vào bảng thẻ PRD-C:

| Cột | Giá trị |
|---|---|
| Nhóm · Loại | Nội dung · Phát hành cấu hình ưu đãi |
| Đối tượng | "Cấu hình ưu đãi · Bản #N" |
| Gửi · Duyệt | Quản trị nội dung · Quản trị nội dung (khác người gửi lần gần nhất) |
| Thao tác | Phê duyệt · Trả lại · Từ chối; trên dòng chỉ Xem, Từ chối (như J1) |
| Rủi ro | Thường |
| Hạn | 7 ngày [ĐỐI CHIẾU] |
| Luật 1 đề nghị mở | Không (không gắn tenant) |
| Tự huỷ khi tenant ngưng | Không áp |
| Khối đặc thù | Bảng thay đổi theo màn: Màn · Vị trí · Hiện tại · Mới (thêm, bỏ, đổi thứ tự thẻ, banner, tab) |

- Phê duyệt: bản Đang chạy, bản cũ Lưu trữ; câu B11.5. Kịch bản: B10.3.

**Quyền:** Quản trị nội dung soạn, gửi, duyệt (khác người gửi); vai trò khác xem.

**Vòng đời:** như PRD-E2 Quy tắc 3, bỏ cạnh "Huỷ khi tenant ngưng".

### B7. Phụ thuộc giữa Epic

PRD-E2 (vòng đời bản, trang bản), PRD-C (thẻ loại). Ảnh hưởng chéo: PRD-C bảng thẻ thêm một dòng (C1).

### B8. Dependencies & Integrations

| Hệ thống | Dùng để | Khi lỗi |
|---|---|---|
| Danh mục ưu đãi | Lấy ưu đãi, banner, hạn | Không tải được: hộp chọn có câu B11.6 và nút Thử lại; bản đang soạn giữ nguyên **[GIẢ ĐỊNH]** |

### B9. Non-Functional Requirements

Thay đổi có hiệu lực phía khách sau Phê duyệt: `[CHƯA CÓ]` (C3).

### B10. Kịch bản nghiệm thu nghiệp vụ

Dữ liệu giả: chị Hoa (soạn), chị Thu (duyệt); danh mục 10 ưu đãi giả của Cafe Demo, Gạo Demo, Bánh Demo, trong đó 1 ưu đãi hết hạn; 4 banner giả; bản cấu hình #3 Đang chạy (Trang chủ 5 thẻ; Quyền lợi 2 banner, tab Cafe Demo, Gạo Demo).

**10.1 Trang chủ**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.1.1 | Happy | Chị Hoa mở Ưu đãi | Xem tab Trang chủ | 5 thẻ theo thứ tự; thẻ Đang chạy "Bản #3"; nút "Soạn bản nháp mới" |
| 10.1.2 | Happy | Bản nháp #4 đang mở | Bấm "Thêm ưu đãi", chọn một ưu đãi Bánh Demo | Danh sách 6 thẻ; nút "Thêm ưu đãi" tắt, câu B11.2 |
| 10.1.3 | Alt | Như trên | Bấm "Lên" ở thẻ thứ 6 | Thẻ đó lên vị trí 5 |
| 10.1.4 | Error | Hộp chọn ưu đãi | Tìm ưu đãi đã hết hạn | Có trong kết quả với nhãn "Đã hết hạn", không chọn được |
| 10.1.5 | Happy | Trang chủ | Bấm một thẻ | Hộp chi tiết chỉ xem: tên, app, hạn, điều kiện; không có nút sửa |
| 10.1.6 | Error | Danh mục không tải được | Bấm "Thêm ưu đãi" | Câu B11.6 và nút Thử lại; bản nháp giữ nguyên |
| 10.1.7 | Error | Danh mục không tải được | Chị Hoa mở tab Trang chủ | Thẻ hiện theo lần tải trước, băng B11.9, nút "Thêm ưu đãi" tắt |
| 10.1.8 | Error | Hộp chọn ưu đãi | Chọn ưu đãi đã có ở Trang chủ | Không chọn được, nhãn "Đã chọn" |
| 10.1.9 | Alt | Bản nháp | Bấm "Bỏ" ở thẻ thứ 2 | Còn 4 thẻ; thứ tự dồn lên |
| 10.1.10 | Edge | Bản nháp, đã Bỏ hết thẻ Trang chủ | Bấm Gửi duyệt | Hộp gửi hiện cảnh báo B11.7; vẫn gửi được |

**10.2 Quyền lợi**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.2.1 | Happy | Bản nháp #4 | Tab Quyền lợi, thêm tab Bánh Demo, chọn 2 ưu đãi | Tab Bánh Demo có 2 ưu đãi |
| 10.2.2 | Alt | Như trên | Thêm tab Phở Demo (Ngưng sử dụng) | Không chọn được: app không Hoạt động |
| 10.2.3 | Edge | Tab không có ưu đãi | Xem nhãn | "Không hiện cho khách vì chưa có ưu đãi" |
| 10.2.4 | Happy | Như trên | Thêm banner thứ 3 | 3 banner; nút thêm banner tắt |
| 10.2.5 | Edge | Bản #4 Chờ duyệt có tab Bánh Demo; Bánh Demo vừa Ngưng sử dụng | Chị Thu mở hộp | Dòng tab Bánh Demo và dòng thẻ Trang chủ của Bánh Demo có nhãn "App ngưng sử dụng"; vẫn Phê duyệt được |
| 10.2.6 | Edge | Bản #3 Đang chạy có banner vừa bị gỡ khỏi danh mục | Chị Hoa mở Quyền lợi | Banner nhãn "Đã gỡ khỏi danh mục" |
| 10.2.7 | Error | Đã có 8 tab | Bấm "Thêm tab" | Nút tắt, câu B11.8 |
| 10.2.8 | Alt | Bản nháp | Đổi thứ tự tab Gạo Demo lên trên Cafe Demo | Thứ tự tab đổi |

**10.3 Gửi và duyệt**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.3.1 | Happy | Bản #4 có đổi, hộp gửi có lý do | Chị Hoa bấm Gửi duyệt | Đề nghị "Nội dung · Phát hành cấu hình ưu đãi · Cấu hình ưu đãi · Bản #4"; câu PRD-E2 B11.21 dạng cấu hình ưu đãi (B11.4) |
| 10.3.2 | Happy | Chị Thu mở hộp | Xem phần Thay đổi | Bảng Màn · Vị trí · Hiện tại · Mới: Trang chủ thêm 1 thẻ, đổi vị trí 5 và 6; Quyền lợi thêm tab Bánh Demo, thêm banner thứ 3 |
| 10.3.3 | Happy | Như trên | Chị Thu Phê duyệt | Bản #4 Đang chạy, Bản #3 Lưu trữ; câu B11.5 |
| 10.3.4 | Alt | Như 10.3.2 | Chị Thu Trả lại với lý do | Bản #4 Bị trả lại; chị Hoa sửa được, nút "Gửi lại" |
| 10.3.5 | Error | Chị Hoa là người gửi | Mở hộp | Không có nút quyết định; câu PRD-C B11.5 |
| 10.3.6 | Edge | Bản #3 Đang chạy có một ưu đãi vừa hết hạn | Chị Hoa mở Trang chủ | Thẻ đó có nhãn "Đã hết hạn" (V5) |
| 10.3.7 | Alt | Như 10.3.2 | Chị Thu Từ chối với lý do | Bản #4 Lưu trữ nhãn "Bị từ chối"; Bản #3 vẫn Đang chạy |

### B11. Câu chữ hiển thị (nháp, Vision đặt theo 6 nguyên tắc rà câu chữ; chờ anh duyệt)

| # | Chỗ | Câu | Kịch bản |
|---|---|---|---|
| 11.1 | Tiêu đề, mô tả | "Ưu đãi" · "Chọn và sắp ưu đãi khách thấy ở Trang chủ và trang Quyền lợi. Ưu đãi lấy từ danh mục ưu đãi, không soạn ở đây." | 10.1.1 |
| 11.2 | Đủ số thẻ | "Trang chủ đã có đủ 6 ưu đãi. Bỏ một ưu đãi để thêm ưu đãi khác." | 10.1.2 |
| 11.3 | Nhãn | "Đã hết hạn" · "App ngưng sử dụng" · "Không hiện cho khách vì chưa có ưu đãi" · tab "Trang chủ" · "Quyền lợi" · nút "Thêm ưu đãi" · "Thêm banner" · "Thêm tab" · "Lên" · "Xuống" · "Bỏ" · "Mở trong danh mục" | 10.1, 10.2 |
| 11.4 | Sau gửi | "Đã gửi đề nghị phát hành cấu hình ưu đãi Bản #N. Bản #N có hiệu lực sau khi được duyệt." | 10.3.1 |
| 11.5 | Sau Phê duyệt | "Đã phê duyệt. Cấu hình ưu đãi mới có hiệu lực." | 10.3.3 |
| 11.6 | Danh mục không tải được (hộp chọn) | "Chưa tải được danh mục ưu đãi. Thử lại." | 10.1.6 |
| 11.7 | Gửi bản Trang chủ trống | "Trang chủ chưa có ưu đãi nào. Khách sẽ không thấy thẻ ưu đãi." | 10.1.10 |
| 11.8 | Đủ trần tab hoặc ưu đãi | "Đã đủ số tab tối đa (8)." · "Tab này đã đủ 10 ưu đãi." | 10.2.7 |
| 11.9 | Danh mục lỗi khi mở trang | "Chưa tải được danh mục. Đang hiện theo lần tải trước." | 10.1.7 |
| 11.10 | Nhãn mục | "Đã chọn" · "Đã gỡ khỏi danh mục" | 10.1.8, 10.2.6 |

### B12. Từ dùng trong tài liệu

| Từ | Nghĩa |
|---|---|
| Danh mục ưu đãi | Nơi tạo và giữ ưu đãi (ngoài portal) **[GIẢ ĐỊNH]** |
| Danh mục banner | Nơi giữ banner dùng cho trang Quyền lợi **[GIẢ ĐỊNH]** |
| Trang chủ | Màn đầu của phần ưu đãi phía khách trong sản phẩm OneID **[GIẢ ĐỊNH]**, C1 dòng 1 |
| Trang Quyền lợi | Màn liệt kê ưu đãi theo app phía khách **[GIẢ ĐỊNH]**, C1 dòng 1 |
| Bản cấu hình ưu đãi | Một bộ chọn và sắp cho Trang chủ và Quyền lợi, đánh số Bản #N |

### B13. Persona và dữ liệu mẫu

Quản trị nội dung; dữ liệu ở B10. PERSONA: [ĐỐI CHIẾU].

### B14. Industry Lens

| Trường | Nội dung |
|---|---|
| Lĩnh vực | Nền tảng định danh dùng chung có khối ưu đãi |
| Quy định | Quảng cáo, khuyến mại: thuộc danh mục, `unverified-current-source` |
| Thực hành tốt | Tách nơi tạo ưu đãi và nơi sắp xếp hiển thị; duyệt bốn mắt |
| Rủi ro ngành | Hiện ưu đãi theo dữ liệu tài khoản khách ở app khác |
| Câu hỏi Legal/DPO | Tab theo app có cần ẩn khi khách chưa liên kết app đó không (C3) |

### B15. Rủi ro, Open Risks, Câu hỏi mở

| # | Nội dung | Mức | Đích |
|---|---|---|---|
| 1 | PRD nguồn DRAFT và 4 câu PO chưa có ở Lab; gói có thể lệch | Cao | Đối chiếu ở công ty trước khi chép |
| 2 | X, số banner, trần tab và ưu đãi mỗi tab | TB | C1 dòng 2 |
| 3 | Số nền KPI, đo phía khách | TB | PO OneID lấy trước khi chốt brief ở công ty |

### B16. Mã hiện có bị chạm (theo ảnh chụp 27/11)

| Mã | Chạm thế nào |
|---|---|
| (chưa có mã PRISM; PRD nguồn DRAFT) | Gói mới |
| SCREEN-044, FR-032 | Thẻ loại mới |

## C. Việc phải làm ở công ty

### C1. Cần đối chiếu

| # | Điều gói giả định | Kiểm ở đâu | Ảnh hưởng |
|---|---|---|---|
| 1 | PRD nguồn DRAFT và 4 câu PO | Confluence, Jira (mục ưu đãi) | Toàn gói |
| 2 | X = 6, banner tối đa 3, tối đa 8 tab, 10 ưu đãi mỗi tab | PRD nguồn | Quy tắc 1, 2 |
| 3 | Danh mục ưu đãi, danh mục banner, API, trường; hành vi khi mục không còn hợp lệ (Quy tắc 2b); Trang chủ, banner là cấp toàn hệ thống | Tech lead, Product | Quy tắc 1–3, 2b, B8 |
| 4 | Ảnh hưởng chéo: PRD-C bảng thẻ thêm dòng "Phát hành cấu hình ưu đãi"; PRD-E2 trình soạn câu "không soạn ở đây" giữ | Gói PRD-C khi chép | Quy tắc 4 |

### C2. Ký hiệu cần thay

Dữ liệu ưu đãi, banner là giả.

### C3. Câu hỏi chỉ trả lời được ở công ty

| # | Câu hỏi | Hỏi ai | Chặn gì |
|---|---|---|---|
| 1 | Tab theo app có ẩn khi khách chưa liên kết app không | DPO, Product | Quy tắc 2 |
| 2 | Cấu hình có hiệu lực phía khách sau bao lâu | Tech lead | B9 |

### C4. Bước tiếp theo ở công ty

1. Đối chiếu với PRD nguồn. 2. Phần A → Discovery summary. 3. Phần B → solution brief. 4. Bước 4–6.

## Tự kiểm trước khi chốt ở Lab

- [x] Không URL nội bộ, tên thật, số Jira, email
- [x] Không mã mới
- [x] Phần A đủ
- [x] KPI có công thức, nguồn, đã đo chưa
- [x] Mỗi Must có Happy và Error
- [ ] A5 (chờ MVP v10)
- [x] Không "chờ SA" trong kịch bản
- [x] Tự đứng được

## Nguồn

- Inventory nháp 27/11/2026 dòng 44 và mục câu hỏi; inventory v1 UD-20, UD-23
- Gói đã chốt ở Lab: PRD-E2 v1.2, PRD-C v1.4

## Nhật ký

| Ngày | Phiên bản | Thay đổi |
|---|---|---|
| 03/12/2026 | v1.0 | Bản chốt từ nháp v0.3: gói mới UD-23, Happy Hogan ĐẠT 90 vòng 2; U1 nguồn mỏng đối chiếu ở công ty (chờ anh duyệt ở review cuối) |
| 03/12/2026 | v0.3 | A5 theo nghiệm thu MVP v10 |
| 03/12/2026 | v0.2 | Sửa theo chấm vòng 1 (60/100): gắn nhãn 3 giả định và định nghĩa ở B12 (U2); chặn chọn trùng, trần tab và ưu đãi, bản trống (U3); Quy tắc 2b mục không còn hợp lệ, danh mục lỗi khi mở trang (U4); sửa B10.3.2, thêm 8 kịch bản (U5); A3 tách 6 câu. Chấm vòng 2 ĐẠT 90/100; sửa ghi chú: B10.1.10 gửi bản trống, B11.7 trỏ đúng, B10.2.5 thêm nhãn thẻ Trang chủ. U1: Jarvis chọn để nguyên giả định, đối chiếu ở công ty (phiếu Jarvis 14), chờ anh ở review cuối |
| 03/12/2026 | v0.1 | Vision viết theo phiếu Jarvis 13 (lời anh 03/12 17:48 "hoàn thành hết các tính năng"), từ một dòng inventory; giả định có nhãn; V1–V5 Vision quyết theo POC |
