---
doc_type: goi-de-xuat-lab
template_version: v0.1 (27/11/2026)
chu_de: "PRD-G lát 1 Tra cứu: Nhật ký hệ thống, Đối soát IDRS — OneID Admin Portal revamp"
phien_ban: v1.1
ngay: 2026-12-04
nguoi_chot: Hoàng Hải
trang_thai: "Đã chốt ở Lab theo POC (Jarvis), chờ anh xác nhận"
anh_chup_nguon: "quét QC 28/11/2026 mục 4.2, 4.3, 5 (01-feature-inventory/admin-portal_quet-qc_28-11-2026.md); TRANG-THAI.md mục 5, 8 (đọc 04/12/2026); gói đã chốt ở Lab PRD-B v1.5 (Quy tắc 16), PRD-C v1.4 (Quy tắc 5, 9b, bảng quyền, B11), PRD-D v1.3 (quyết định 6, 7), PRD-F lát 1 v1.1 (Quy tắc 1); kiến thức nền v0.3-lab"
dich_o_cong_ty: "OneID-phase0/<thư mục Admin portal revamp>/ → Discovery summary (phần A) + solution brief v0.2 (phần B)"
nguyen_mau: "04-ui-ux/2026-12-04_admin-portal-tra-cuu-nhat-ky_mvp_v12.html (Đạt, chờ anh duyệt)"
---

# Gói đề xuất — Tra cứu & nhật ký, lát 1: Nhật ký hệ thống, Đối soát IDRS (PRD-G lát 1)

## 0. Tóm tắt (đọc trong 1 phút)

> **CHỜ ANH XÁC NHẬN — QUYẾT ĐỊNH 3, 9, 10 (chạm dữ liệu cá nhân).** Ở Đối soát IDRS, mã người dùng hiện "Đã che" (không để lại ký tự nào), máy chủ chỉ trả mã đã che. "Hiện đầy đủ" chỉ cho vai trò Xử lý ca, Duyệt ca, và ghi nhật ký truy cập trước khi trả mã. Không ghi được thì không hiện. Lọc theo mã người dùng không làm ở lát này. Jarvis quyết theo uỷ quyền POC ngày 04/12/2026, **chưa có lời anh**; cần DPO xác nhận (C3.1). Mọi quyết định khác ở A4 cũng chờ anh xác nhận.

- **Vấn đề:** hai trang tra cứu không cho truy ngược một sự việc về thay đổi đã gây ra nó. Nhật ký hệ thống không mở được đề nghị hay đối tượng, người thao tác hiện bằng mã. Đối soát IDRS có cột "Phiên bản tham số" chỉ là số, và hiện mã người dùng mọi dòng (quét QC 28/11 mục 4.2, 4.3, Q4, Q5).
- **Giải pháp (PA1 "tra cứu nối liền", lát 1):**
  - Nhật ký hiện người bằng tên, mỗi dòng có "Mở đề nghị" hoặc "Mở đối tượng" khi có mã.
  - Hộp đề nghị có liên kết ngược "Xem trong Nhật ký hệ thống".
  - Đối soát mở được phiên bản tham số và đề nghị tạo ra phiên bản đó; mã người dùng hiện "Đã che".
  - Hai trang mang nhãn "Chỉ xem" (khung PRD-F lát 1 Quy tắc 1).
- **KPI chính:** truy từ một dòng nhật ký tới đề nghị trong 1 lần bấm. Guardrail: 100% lượt hiện mã người dùng đầy đủ có bản ghi nhật ký truy cập. Chưa đo được.
- **Đối chiếu lớn nhất ở công ty:** nhật ký có lưu mã đề nghị, mã đối tượng cho mỗi dòng không; đối soát lưu phiên bản tham số theo tenant không; quyền xem Đối soát.

### Bảng ảnh hưởng S1–S14 và khung PRD-F

| Mục | Ảnh hưởng | Ghi chú |
|---|---|---|
| PRD-F lát 1 Quy tắc 1 (nhãn cơ chế) | Kế thừa | Hai trang mang nhãn "Chỉ xem" |
| S1, S2, S3, S4, S5, S6, S7, S11, S13, S14 | Không áp | Lát này chỉ xem, không gửi đề nghị |
| S8 Khối Đề nghị đang mở | Không áp | — |
| S9 Hộp chi tiết khung chung | Mở rộng | Thêm liên kết "Xem trong Nhật ký hệ thống" ở đầu hộp (Quy tắc 4) |
| S10 Nhật ký thay đổi | Không áp | S10 là nhật ký của trang tenant. Nhật ký hệ thống giữ tên hành động hiện có `[ĐỐI CHIẾU]` (C1.6); tên hành động nhóm "Đề nghị & phê duyệt" trong dữ liệu giả là giả định |
| S12 Hướng thiết kế | Kế thừa | Người hiện bằng tên (giải P-05 ở hai trang) |
| PRD-B Quy tắc 16 (phiên bản chấm điểm) | Kế thừa, mở rộng | Hộp phiên bản ở Đối soát dùng cùng dữ liệu bảng Các phiên bản |
| PRD-D quyết định 7 (nhật ký truy cập) | Kế thừa mẫu | Áp cho mã người dùng ở Đối soát |

## A. Khám phá

### A1. Vấn đề

| Ai | Khi nào | Mất gì | Bằng chứng (ảnh chụp 28/11/2026) |
|---|---|---|---|
| Người kiểm soát, người vận hành | Truy một thay đổi trong Nhật ký hệ thống | Không mở được đề nghị, đối tượng; phải sang hàng chờ hoặc tab Lịch sử tìm lại | Quét QC mục 4.2; Q4 |
| Như trên | Đọc cột Người thao tác | Người hiện bằng mã | Quét QC mục 4.2; Q5 |
| Người tra soát IDRS | Giải thích vì sao lượt đối khớp ra "Điểm dưới ngưỡng X" | Phiên bản tham số chỉ là số | Quét QC mục 4.3; PRD-B Quy tắc 16 |
| DPO, người kiểm soát | Có người tra Đối soát theo mã người dùng | Mã người dùng hiện mọi dòng; chưa thấy nhật ký truy cập | Quét QC mục 4.3 |

- **Vấn đề gốc:** portal không có đường truy ngược từ sự việc vận hành tới thay đổi đã gây ra nó. Khi có khiếu nại hay sự cố đối khớp, người tra soát phải ghép tay từ ba, bốn nơi.
- Khám phá đầy đủ (ba trang, chia lát): `02-enhancement/tra-cuu-nhat-ky/enhancement_tra-cuu-nhat-ky_NHAP.md`. Gói này tự đứng được.

### A2. Phương án

| # | Phương án | Ưu | Nhược | Chọn / Loại |
|---|---|---|---|---|
| PA1 | Tra cứu nối liền: nút mở từ nhật ký, liên kết ngược từ hộp, phiên bản mở được, che mã người dùng; Thông số hệ thống theo khung PRD-F (lát 2) | Giải vấn đề gốc; dùng lại hộp PRD-C, bảng phiên bản PRD-B | Cần backend lưu mã đề nghị theo dòng nhật ký | **Chọn** (quyết định 1) |
| PA2 | Chỉ đổi người sang tên, giữ nguyên phần còn lại | Rẻ | Không giải truy ngược | Loại |
| PA3 | Gộp Nhật ký và Đối soát thành một trang | Một chỗ tìm | Hai nguồn khác bản chất (thao tác nhân viên và lượt đối khớp của khách), quyền xem khác | Loại |

### A3. Checklist và phản biện

| Mục | Kết quả | Ghi chú |
|---|---|---|
| Dữ liệu cá nhân — Đối soát IDRS | Có điều kiện | Mã người dùng mỗi lượt đối khớp. Hiện "Đã che"; máy chủ chỉ trả mã đã che; "Hiện đầy đủ" chỉ cho Xử lý ca, Duyệt ca, ghi nhật ký truy cập trước khi trả mã; không ghi được thì không hiện (quyết định 3, 9). DPO xác nhận (C3.1) |
| Dữ liệu cá nhân — Nhật ký hệ thống | Pass | Email, tên nhân viên; không có dữ liệu khách. Ghi chú dòng nhật ký không chứa số đầy đủ của khách `[ĐỐI CHIẾU]` (C1.6) |
| Consent | Pass | Kết quả "Thiếu đồng ý liên kết" giữ như hiện có |
| Khách rút lại | Pass | Không đổi |
| Chuyển giữa pháp nhân | Có điều kiện | Lọc Tenant ở Đối soát cho người xem thấy lượt của nhiều app; quyền xem giữ hiện trạng `[ĐỐI CHIẾU]` (C1.4) |
| Phụ thuộc hệ thống | Có điều kiện | Kho nhật ký, kho đối soát, bảng phiên bản. Lỗi tải thì câu lỗi và Thử lại (Quy tắc 8) |
| Lộ tài khoản ở app khác | Có điều kiện | Nếu mã người dùng là mã chung của OneID (chưa đối chiếu, C1.8), hiện một phần mã cũng cho người xem nối các lượt của một người qua nhiều tenant. Vì vậy che toàn bộ, không để ký tự nào (quyết định 3). Lọc theo mã người dùng không làm ở lát này (quyết định 10). Nếu mã là mã riêng theo app, che toàn bộ vẫn đúng, chỉ chặt hơn cần thiết; câu DPO C3.1 |
| KPI | Có, chưa đo | B3 |

| Góc | Rủi ro | Cách giảm | Kiểm chứng rẻ nhất |
|---|---|---|---|
| Người vận hành | Che mã làm chậm tra soát | Vai trò tra soát "Hiện đầy đủ" một bấm; lọc theo tenant, kết quả, thời gian vẫn như cũ | Hỏi người tra soát IDRS (C3.3) |
| Kỹ thuật | Dòng nhật ký cũ không có mã đề nghị | Dòng không có mã thì không có nút (Quy tắc 3) | Tech lead (C3.2) |
| Pháp lý | Đối soát là dữ liệu cá nhân theo người dùng | Che, nhật ký truy cập, fail-closed; câu DPO | DPO (C3.1) |
| Vận hành | Nhật ký ghi cả thao tác đọc nên rất nhiều dòng | Lọc "Loại thao tác" (Quy tắc 5, Could) | — |
| Chi phí và thời gian | Hai trang chỉ xem | Không có luồng gửi, duyệt | Ước lượng 2 phiên gồm nguyên mẫu (em suy luận) |

**Kết luận: Khả thi có điều kiện.** Điều kiện: DPO xác nhận quyết định 3; backend lưu mã đề nghị, mã đối tượng (C1.1).

### A4. Quyết định ở Lab

Chưa quyết định nào có lời anh. Mọi dòng **chờ anh xác nhận**.

| # | Ngày | Quyết định | Người chốt | Lý do |
|---|---|---|---|---|
| 1 | 04/12/2026 | PA1 tra cứu nối liền; chia 2 lát; lát 1 (Nhật ký, Đối soát) làm trước | Jarvis quyết theo POC (phiếu Jarvis 03 PRD-G, câu 2) | Giải vấn đề gốc; lát 1 không phụ thuộc câu chưa có nguồn |
| 2 | 04/12/2026 | Nhật ký: người hiện bằng tên; dòng có mã thì có "Mở đề nghị" hoặc "Mở đối tượng"; dòng cũ không có mã thì không có nút | Jarvis quyết theo POC (câu 5) | Truy ngược trong một bấm |
| 3 | 04/12/2026 | **Đối soát: che toàn bộ mã người dùng ("Đã che", không để 4 ký tự cuối); máy chủ chỉ trả mã đã che; "Hiện đầy đủ" ghi nhật ký truy cập; câu xác nhận cho DPO** | Jarvis quyết theo POC (câu 4 phiếu 03; che toàn bộ theo lỗi R1, phiếu Jarvis 05), ghi nổi bật | Cùng mẫu PRD-D quyết định 7; mã có thể là mã chung nên che một phần vẫn nối được các lượt |
| 4 | 04/12/2026 | Xuất file từ hai trang ngoài phạm vi; câu ở C3 | Jarvis quyết theo POC (câu 6) | Xuất file là đưa dữ liệu ra ngoài |
| 5 | 04/12/2026 | Không ghi được nhật ký truy cập thì không hiện mã đầy đủ (fail-closed) | Vision đề xuất theo POC | Không để lượt xem dữ liệu cá nhân thiếu vết |
| 6 | 04/12/2026 | Hộp đề nghị (PRD-C Quy tắc 5) thêm liên kết "Xem trong Nhật ký hệ thống" mở Nhật ký lọc theo đề nghị đó | Vision đề xuất theo POC | Truy hai chiều |
| 7 | 04/12/2026 | Phiên bản tham số ở Đối soát mở hộp phiên bản (11 tham số, người gửi, người duyệt, có hiệu lực lúc, "Xem đề nghị") | Vision đề xuất theo POC | Dùng bảng Các phiên bản PRD-B Quy tắc 16 |
| 8 | 04/12/2026 | Nhật ký thêm lọc "Loại thao tác: Thay đổi · Đọc · Phiên đăng nhập" (Could) | Vision đề xuất theo POC | Nhật ký ghi cả thao tác đọc, rất nhiều dòng |
| 9 | 04/12/2026 | **Chỉ vai trò Xử lý ca, Duyệt ca được "Hiện đầy đủ" mã người dùng**, mỗi lần ghi nhật ký truy cập; vai trò khác chỉ thấy "Đã che" `[ĐỐI CHIẾU]` | Jarvis quyết theo POC (phiếu Jarvis 05, lỗi R2) | Hai vai trò tra soát danh tính, đã xem trang ca |
| 10 | 04/12/2026 | **Không thêm ô lọc Đối soát theo mã người dùng ở lát này**; câu ở C3.1 chờ DPO | Jarvis quyết theo POC (phiếu Jarvis 05, lỗi N1) | Ảnh chụp không có; tính năng mới mở rộng khả năng tra dữ liệu cá nhân |
| 11 | 04/12/2026 | Hộp đề nghị mở từ Nhật ký hệ thống là **chỉ xem**, như hộp mở từ tab Lịch sử (PRD-F lát 1 Quy tắc 7); có liên kết "Mở trong Yêu cầu phê duyệt" để xử lý | Vision đề xuất theo POC (lỗi T1) | Trang tra cứu không có thay đổi; một cách mở hộp cho mọi nơi tra cứu |

### A5. Nguyên mẫu đã chứng minh gì

MVP v12 (`2026-12-04_admin-portal-tra-cuu-nhat-ky_mvp_v12.html`, Dum-E dựng, Vision nghiệm thu **Đạt** 04/12/2026, biên bản `04-ui-ux/..._mvp_v12_nghiem-thu.md`; **chờ anh duyệt**). Nguyên mẫu chứng minh:
- Nhật ký hệ thống hiện người bằng tên và vai trò, có gợi ý khi lọc người thao tác. Mỗi dòng có "Mở đề nghị" hoặc "Mở đối tượng". Hộp mở từ Nhật ký là chỉ xem, chân hộp chỉ có "Mở trong Yêu cầu phê duyệt" và "Đóng". Nút mở nhóm Ca xung đột tắt với vai trò khác. Từ hộp ở hàng chờ, "Xem trong Nhật ký hệ thống" mở Nhật ký với chip "Đề nghị: <mã>".
- Đối soát IDRS hiện "Đã che" ở mọi dòng. Chỉ Xử lý ca, Duyệt ca có nút "Hiện đầy đủ"; bấm thì ghi nhật ký truy cập (không chứa mã) trước rồi mới hiện; "Che" đưa về che. Không có ô lọc theo mã người dùng. "Phiên bản N" mở hộp phiên bản với 11 tham số và "Xem đề nghị".

## B. Nháp gần solution brief (khung v0.2)

### B1. Executive Summary

Nối Nhật ký hệ thống và Đối soát IDRS với đề nghị và phiên bản tham số, để người tra soát đi từ một sự việc tới thay đổi đã gây ra nó trong một bấm. Người hiện bằng tên. Mã người dùng ở Đối soát hiện che, xem đầy đủ phải để lại vết.

### B2. Problem Statement

Nhật ký hệ thống ghi mọi thao tác nhưng không mở được đề nghị hay đối tượng, và người hiện bằng mã. Đối soát IDRS ghi phiên bản tham số dưới dạng số, không mở được bộ tham số hay đề nghị đã tạo phiên bản đó, và hiện mã người dùng ở mọi dòng (quét QC 28/11/2026 mục 4.2, 4.3).

### B3. Goals & Success Metrics

| Chỉ số | Loại | Cách tính | Nguồn | Baseline | Target | Mốc | Người đo | Đã đo được chưa |
|---|---|---|---|---|---|---|---|---|
| Số bấm từ dòng nhật ký tới hộp đề nghị | Chính | Số thao tác để mở hộp đề nghị từ một dòng nhật ký có mã đề nghị | Thử nghiệm nguyên mẫu, sau ra mắt đo bằng nhật ký sự kiện giao diện | Không làm được trên portal hiện tại | 1 | Khi ra mắt | PO OneID | Chưa |
| Dòng nhật ký thay đổi có nút mở | Chính | Dòng nhóm "Cấu hình tham số", "Đề nghị & phê duyệt" có "Mở đề nghị" ÷ tổng dòng hai nhóm đó, sau ngày ra mắt | Nhật ký hệ thống | 0% | 100% | 4 tuần sau ra mắt | PO OneID | Chưa |
| Lượt hiện mã đầy đủ có nhật ký truy cập | Guardrail | Bản ghi nhật ký truy cập "Xem mã người dùng đầy đủ" ÷ lượt bấm "Hiện đầy đủ" thành công | Nhật ký hệ thống | `[CHƯA CÓ]` | 100% | Liên tục | PO OneID, DPO | Chưa |

Số nền chưa có: B15 dòng 3.

### B4. Business & Process Flows

```mermaid
flowchart TD
  A[Nhật ký hệ thống] --> B{Dòng có mã?}
  B -->|Mã đề nghị| C[Mở đề nghị → hộp PRD-C]
  B -->|Mã đối tượng| D[Mở đối tượng → tab mới]
  B -->|Không có| E[Không có nút]
  C --> F[Xem trong Nhật ký hệ thống<br/>lọc theo đề nghị]
  F --> A
  G[Đối soát IDRS] --> H[Phiên bản N → hộp phiên bản]
  H --> I[Xem đề nghị → hộp PRD-C]
  G --> J[Hiện đầy đủ mã người dùng<br/>chỉ Xử lý ca, Duyệt ca]
  J --> K{Ghi nhật ký truy cập}
  K -->|Được| L[Hiện mã đầy đủ trên dòng]
  K -->|Không| M[Không hiện, câu B11.7]
```

Không có vòng đời thực thể mới (chỉ xem). Trạng thái hiển thị của mã người dùng trên một dòng: Đã che → Đầy đủ (sau "Hiện đầy đủ" thành công) → Đã che (bấm "Che", rời trang hoặc tải lại). Không có chuyển từ Đã che sang Đầy đủ khi không ghi được nhật ký truy cập hoặc vai trò không được phép.

### B5. Product Scope

| # | Tính năng | MoSCoW | Quy tắc | Kịch bản |
|---|---|---|---|---|
| 1 | Nhãn "Chỉ xem" hai trang | Must | 1 | B10.1 |
| 2 | Nhật ký: người bằng tên, lọc người theo tên | Must | 2 | B10.2 |
| 3 | Nhật ký: Mở đề nghị, Mở đối tượng | Must | 3 | B10.2 |
| 4 | Liên kết "Xem trong Nhật ký hệ thống" từ hộp đề nghị | Should | 4 | B10.3 |
| 5 | Lọc "Loại thao tác" | Could | 5 | B10.2 |
| 6 | Đối soát: che mã, Hiện đầy đủ theo vai trò, nhật ký truy cập | Must | 6 | B10.4 |
| 7 | Đối soát: hộp phiên bản tham số | Must | 7 | B10.5 |
| 8 | Lỗi tải, rỗng, hết phiên | Must | 8 | B10.6 |

**Ngoài phạm vi:**
- Thông số hệ thống `[scheduled PRD-G lát 2]`.
- Xuất file CSV từ hai trang `[rejected]` ở Lab (quyết định 4; C3.4).
- Đổi thời hạn lưu nhật ký `[rejected]`: không có nguồn (C3.5).
- Lọc Đối soát theo mã người dùng `[scheduled sau khi DPO trả lời C3.1]` (quyết định 10).

### B6. Assumptions & Constraints

**Giả định:** dòng nhật ký mới (sau ra mắt) lưu mã đề nghị hoặc mã đối tượng `[ĐỐI CHIẾU]` (C1.1); dòng đối soát lưu tenant và số phiên bản, phiên bản tính theo tenant như bảng Các phiên bản PRD-B Quy tắc 16 `[ĐỐI CHIẾU]` (C1.2).

**Ràng buộc kế thừa:** PRD-C Quy tắc 5 (hộp), 9b (hết phiên), bảng quyền vai trò; PRD-B Quy tắc 16; PRD-D quyết định 7; PRD-F lát 1 Quy tắc 1.

**Quy tắc 1 — Nhãn cơ chế**
- Nhật ký hệ thống và Đối soát IDRS mang nhãn "Chỉ xem" dưới tiêu đề, câu khi rê chuột PRD-F lát 1 B11.1 ("Trang này không có thay đổi.").
- Nguồn gốc: PRD-F lát 1 Quy tắc 1. Kịch bản: B10.1.1, B10.1.2.

**Quy tắc 2 — Người hiện bằng tên (Nhật ký)**
- Cột Người thao tác: tên và vai trò (ví dụ "Anh Nam · Cấu hình hệ thống"). Sự kiện do hệ thống: "Hệ thống". Tài khoản không còn hoạt động: tên kèm "(không còn hoạt động)". Không tra được tên: hiện email `[ĐỐI CHIẾU]` (C1.3).
- Ô lọc "Email người thao tác" đổi thành "Người thao tác": gõ tên hoặc email, chọn từ danh sách gợi ý.
- Giữ các lọc khác: Nhóm, Kết quả, Phạm vi / App, khoảng thời gian, Đặt lại.
- Nguồn gốc: quyết định 2; quét QC Q5. Kịch bản: B10.2.1, B10.2.2, B10.2.2b, B10.2.11.

**Quy tắc 3 — Mở đề nghị, mở đối tượng (Nhật ký)**
- Dòng có mã đề nghị: nút "Mở đề nghị" mở hộp chi tiết PRD-C Quy tắc 5 tại chỗ, **chỉ xem** với mọi vai trò (quyết định 11): chân hộp không có nút quyết định, Rút, Mở lại để sửa; thay vào đó có liên kết "Mở trong Yêu cầu phê duyệt" mở hàng chờ với hộp đề nghị đó trong tab mới, nơi chân hộp theo quyền như PRD-C Quy tắc 5. Cùng cách với hộp mở từ tab Lịch sử (PRD-F lát 1 Quy tắc 7).
- Dòng có mã đối tượng (tenant, trang cấu hình, ca): nút "Mở đối tượng" mở trang đối tượng trong tab trình duyệt mới.
- Một dòng có cả hai mã: hiện cả hai nút. Không có mã: không có nút.
- Đề nghị hoặc ca thuộc nhóm Ca xung đột: người không có vai trò Xử lý ca, Duyệt ca thấy nút tắt, rê chuột ra câu B11.3 (PRD-C bảng quyền: chỉ hai vai trò này xem nhóm Ca xung đột). Mở đối tượng ca ghi nhật ký truy cập như PRD-D quyết định 7.
- Đối tượng không còn (tenant đã xoá, ca đã gộp) `[ĐỐI CHIẾU]`: mở tab mới hiện câu B11.4.
- Nguồn gốc: quyết định 2, 11; quét QC Q4. Kịch bản: B10.2.3–B10.2.8, B10.2.10, B10.2.12, B10.2.13.

**Quy tắc 4 — Liên kết ngược từ hộp đề nghị (Should)**
- Đầu hộp chi tiết PRD-C Quy tắc 5 thêm liên kết "Xem trong Nhật ký hệ thống". Liên kết chỉ hiện cho vai trò mở được Nhật ký hệ thống `[ĐỐI CHIẾU]` (C1.4). Bấm: mở Nhật ký hệ thống trong tab mới, lọc theo mã đề nghị đó, mọi thời gian.
- Lọc theo đề nghị hiện thành chip "Đề nghị: <mã>" ở đầu thanh lọc; bấm × trên chip hoặc "Đặt lại" thì bỏ lọc. Thanh lọc không có ô nhập mã đề nghị; lọc này chỉ vào từ hộp đề nghị.
- Nguồn gốc: quyết định 6. Kịch bản: B10.3.1–B10.3.3.

**Quy tắc 5 — Lọc Loại thao tác (Could)**
- Thêm lọc "Loại thao tác": Tất cả (mặc định) · Thay đổi · Đọc · Phiên đăng nhập. Thay đổi: mọi hành động nhóm Cấu hình tham số, Quản trị nội dung, Đề nghị & phê duyệt và hành động ghi của Ca xung đột. Đọc: Xem ca, Tra đối tượng ca, Xem mã người dùng đầy đủ và các hành động xem khác. Phiên đăng nhập: Đăng nhập thành công, Hết phiên, Đăng xuất. Mỗi hành động thuộc đúng một loại `[ĐỐI CHIẾU]` danh sách (C1.6).
- Nguồn gốc: quyết định 8. Kịch bản: B10.2.9, B10.2.9b.

**Quy tắc 6 — Mã người dùng ở Đối soát IDRS (quyết định 3, 5, 9, 10)**
- Cột Mã người dùng hiện "Đã che" cho mọi dòng; không hiện ký tự nào của mã. **Máy chủ chỉ trả mã đã che** trong danh sách; mã đầy đủ chỉ trả qua yêu cầu riêng sau khi đã ghi nhật ký truy cập.
- Nút "Hiện đầy đủ" chỉ có với vai trò Xử lý ca, Duyệt ca (quyết định 9) `[ĐỐI CHIẾU]`. Vai trò khác không thấy nút.
- Bấm "Hiện đầy đủ":
  - Hệ thống ghi một dòng nhật ký truy cập, rồi mới trả mã. Dòng ghi: hành động "Xem mã người dùng đầy đủ", người xem (tên, vai trò), thời điểm, tenant, mã lượt đối soát và thời điểm lượt đó. **Không ghi mã người dùng đầy đủ** vào dòng này, để Nhật ký hệ thống không thành nơi lộ mã. Người xem được dòng này: như mọi dòng Nhật ký hệ thống (C1.4).
  - Ghi được: dòng đối soát hiện mã đầy đủ; nút đổi thành "Che". Bấm "Che", rời trang hoặc tải lại thì về "Đã che".
  - Không ghi được: mã giữ "Đã che"; câu B11.7 (fail-closed).
- Lọc theo mã người dùng: không có ở lát này (quyết định 10).
- Hết phiên đăng nhập khi bấm: PRD-C B11.31; mã giữ "Đã che".
- Nguồn gốc: quyết định 3, 5, 9, 10; PRD-D quyết định 7. Kịch bản: B10.4.

**Quy tắc 7 — Hộp phiên bản tham số (Đối soát IDRS)**
- Cột "Phiên bản tham số" hiện "Phiên bản N" dạng liên kết. Bấm: mở hộp "Phiên bản N · <tenant>".
- Hộp gồm: trạng thái (Đang hiệu lực / Đã thay), có hiệu lực lúc, người gửi, người duyệt (tên), bảng 11 tham số (mã, tên, giá trị), nút "Xem đề nghị" mở hộp đề nghị PRD-C đã tạo phiên bản này.
- Phiên bản 1 "Bộ mặc định": người duyệt "Hệ thống", không có nút Xem đề nghị (không có đề nghị).
- Không tìm thấy phiên bản (dữ liệu cũ): hộp hiện câu B11.9.
- Nguồn gốc: quyết định 7; PRD-B Quy tắc 16 (bảng Các phiên bản, đề xuất "Xem đề nghị"). Kịch bản: B10.5.

**Quy tắc 8 — Lỗi tải, rỗng, hết phiên (hai trang)**
- Không tải được danh sách: câu B11.10 và nút "Thử lại"; giữ bộ lọc đã chọn.
- Lọc không ra dòng nào: câu B11.11 và nút "Đặt lại bộ lọc".
- Hết phiên khi lọc hoặc chuyển trang: PRD-C B11.31; đăng nhập lại thì mở lại trang với bộ lọc mặc định `[ĐỐI CHIẾU]`.
- Hộp đề nghị hoặc hộp phiên bản không tải được: câu B11.10 trong hộp, nút Thử lại.
- Nguồn gốc: cùng mẫu PRD-C B11.14, PRD-F lát 1 B11.11. Kịch bản: B10.6, B10.5.6.

**B6.4 Quyền theo vai trò × hành động** (`[ĐỐI CHIẾU]`, C1.4)

| Vai trò | Hành động | Nguồn |
|---|---|---|
| Mọi vai trò mở được trang (giữ hiện trạng) | Xem hai trang, lọc, Mở đề nghị (chỉ xem), Mở đối tượng | Hiện trạng; Vision đề xuất, `[ĐỐI CHIẾU]` |
| Xử lý ca, Duyệt ca | Mở đề nghị, đối tượng nhóm Ca xung đột | PRD-C bảng quyền |
| Vai trò khác | Nút mở nhóm Ca xung đột tắt | PRD-C bảng quyền |
| Vai trò xem được Đối soát (giữ hiện trạng) | Xem danh sách với mã "Đã che", mở hộp phiên bản | Hiện trạng; `[ĐỐI CHIẾU]` |
| Xử lý ca, Duyệt ca | "Hiện đầy đủ" mã người dùng, có nhật ký truy cập | Quyết định 9; `[ĐỐI CHIẾU]` |
| Mọi vai trò | Hộp đề nghị mở từ Nhật ký là chỉ xem; xử lý ở Yêu cầu phê duyệt theo quyền PRD-C | Quyết định 11 |

### B7. Phụ thuộc giữa Epic

`[ĐỐI CHIẾU]` Epic chứa hai trang. Ảnh hưởng chéo (C1.7): PRD-C Quy tắc 5 thêm liên kết "Xem trong Nhật ký hệ thống" ở đầu hộp; PRD-B Quy tắc 16 dùng chung dữ liệu phiên bản; hành động nhật ký truy cập mới "Xem mã người dùng đầy đủ"; PRD-F lát 1 Quy tắc 7 (hộp mở từ nơi tra cứu là chỉ xem, cùng cách).

### B8. Dependencies & Integrations

| Hệ thống | Dùng để | Khi lỗi |
|---|---|---|
| Kho nhật ký hệ thống | Đọc dòng; ghi nhật ký truy cập | Đọc lỗi: B11.10. Ghi nhật ký truy cập lỗi: không hiện mã (B11.7) |
| Kho đối soát IDRS | Đọc lượt đối khớp | B11.10 |
| Bảng phiên bản chấm điểm (PRD-B Quy tắc 16) | Hộp phiên bản | B11.9 khi không tìm thấy; B11.10 khi lỗi tải |
| Hộp đề nghị PRD-C | Mở đề nghị | B11.10 trong hộp |

### B9. Non-Functional Requirements

- NFR đã duyệt `[ĐỐI CHIẾU]`.
- Đề xuất: danh sách 50 dòng tải trong 2 giây p95 `[GIẢ ĐỊNH]`. Máy chủ chỉ trả mã đã che trong danh sách; mã đầy đủ chỉ trả sau khi ghi xong nhật ký truy cập (fail-closed, Quy tắc 6). Mã người dùng đầy đủ không nằm trong địa chỉ trang, bộ nhớ trình duyệt hay dòng nhật ký.

### B10. Kịch bản nghiệm thu nghiệp vụ

**Dữ liệu giả.** Người: anh Nam, chị Lan (Cấu hình hệ thống), chị Mai (Duyệt ca), anh Đức (Xử lý ca), anh Tú (Chỉ đọc), anh Bình (Cấu hình hệ thống, không còn hoạt động). ĐN-DEMO-28 gửi 03/12 15:00 (N0), Phê duyệt 04/12 10:20 (N2) tạo Phiên bản 3 của Cafe Demo; D1 lúc 10:30 dùng Phiên bản 3.

Nhật ký hệ thống:

| Dòng | Thời điểm | Người | Hành động | Mã |
|---|---|---|---|---|
| N0 | 03/12 15:00 | Anh Nam | Đề nghị & phê duyệt · Gửi đề nghị (Đề nghị cấu hình Cafe Demo) | Đề nghị ĐN-DEMO-28; đối tượng tenant Cafe Demo |
| N1 | 04/12 10:00 | Anh Nam | Đề nghị & phê duyệt · Gửi đề nghị (Purpose và đồng ý) | Đề nghị ĐN-DEMO-31; đối tượng trang Purpose & đồng ý |
| N2 | 04/12 10:20 | Chị Lan | Đề nghị & phê duyệt · Phê duyệt (Đề nghị cấu hình Cafe Demo) | Đề nghị ĐN-DEMO-28; đối tượng tenant Cafe Demo |
| N3 | 04/12 11:00 | Chị Mai | Ca xung đột · Xem ca | Đối tượng ca CA-DEMO-07 |
| N4 | 20/11 09:00 | Anh Bình | Cấu hình tham số · Thay đổi tham số (trước ra mắt) | Không có |
| N5 | 04/12 12:00 | Hệ thống | Đề nghị & phê duyệt · Hết hạn | Đề nghị ĐN-DEMO-25 |
| N6 | 04/12 12:30 | Anh Tú | Đăng nhập & phân quyền · Đăng nhập thành công | Không có |
| N7 | 04/12 13:00 | Người không tra được tên, email x.demo@example.com | Cấu hình tham số · Thay đổi tham số | Đề nghị ĐN-DEMO-33 |
| N8 | 04/12 13:30 | Anh Đức (Xử lý ca) | Đề nghị & phê duyệt · Gửi đề nghị (Tách, ca CA-DEMO-07) | Đề nghị ĐN-DEMO-34 (nhóm Ca xung đột); đối tượng ca CA-DEMO-07 |

Tên hành động nhóm "Đề nghị & phê duyệt" (Gửi đề nghị, Phê duyệt, Hết hạn) là giả định `[ĐỐI CHIẾU]` (C1.6).

Đối soát IDRS:

| Dòng | Thời điểm | Tenant | Mã người dùng (giả) | Kết quả | Phiên bản |
|---|---|---|---|---|---|
| D1 | 04/12 10:30 | Cafe Demo | u-7f3a-41b0-c9d2 | Điểm dưới ngưỡng X | Phiên bản 3 (đề nghị ĐN-DEMO-28, Đang hiệu lực) |
| D2 | 01/12 14:00 | Cafe Demo | u-7f3a-41b0-c9d2 | Khớp nhờ điểm (R3/R4) | Phiên bản 2 (Đã thay) |
| D3 | 30/11 08:00 | Gạo Demo | u-22e1-9a7c-5b10 | Khớp định danh mạnh (R1/R2) | Phiên bản 1 (Bộ mặc định) |
| D4 | 15/11 08:00 | Gạo Demo | u-22e1-9a7c-5b10 | Nhiều tài khoản khớp | Phiên bản 9 (không có trong bảng) |

**10.1 Nhãn**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.1.1 | Happy | Anh Tú ở menu | Mở Nhật ký hệ thống | Nhãn "Chỉ xem" dưới tiêu đề |
| 10.1.2 | Happy | Anh Tú ở menu | Mở Đối soát IDRS | Nhãn "Chỉ xem" |

**10.2 Nhật ký hệ thống**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.2.1 | Happy | Anh Nam mở Nhật ký | Xem cột Người thao tác | N1 "Anh Nam · Cấu hình hệ thống"; N5 "Hệ thống"; N4 "Anh Bình (không còn hoạt động)" |
| 10.2.2 | Happy | Ô lọc Người thao tác | Anh Nam gõ "Lan" | Gợi ý "Chị Lan · Cấu hình hệ thống" |
| 10.2.2b | Happy | Gợi ý của 10.2.2 | Anh Nam chọn "Chị Lan" | Chỉ còn N2 |
| 10.2.3 | Happy | Dòng N1 | Anh Nam bấm "Mở đề nghị" | Hộp ĐN-DEMO-31 mở tại chỗ, chỉ xem: không có Rút, không có nút quyết định; có "Mở trong Yêu cầu phê duyệt" |
| 10.2.4 | Happy | Dòng N2 | Anh Tú bấm "Mở đối tượng" | Tab mới mở trang tenant Cafe Demo |
| 10.2.5 | Error | Dòng N3 (nhóm Ca xung đột) | Anh Tú xem nút "Mở đối tượng" | Nút tắt; rê chuột ra B11.3 |
| 10.2.6 | Happy | Dòng N3 | Chị Mai bấm "Mở đối tượng" | Tab mới mở trang ca CA-DEMO-07; nhật ký có thêm dòng "Xem ca" của chị Mai |
| 10.2.7 | Edge | Dòng N4, N6 | Anh Nam xem cột thao tác | Không có nút |
| 10.2.8 | Edge | Dòng N2 | Anh Tú bấm "Mở đề nghị" | Hộp ĐN-DEMO-28 chỉ xem, không có nút quyết định |
| 10.2.11 | Edge | Dòng N7 | Anh Nam xem cột Người thao tác | "x.demo@example.com" |
| 10.2.12 | Error | Dòng N8 (đề nghị nhóm Ca xung đột) | Anh Tú xem nút "Mở đề nghị" | Nút tắt; rê chuột ra B11.3 |
| 10.2.13 | Happy | Hộp ĐN-DEMO-31 mở từ N1 (10.2.3) | Anh Nam bấm "Mở trong Yêu cầu phê duyệt" | Tab mới mở hàng chờ với hộp ĐN-DEMO-31; chân hộp có "Rút" (người gửi) |
| 10.2.9 | Happy | Lọc Loại thao tác | Anh Nam chọn "Đọc" | Chỉ còn N3 |
| 10.2.9b | Happy | Lọc Loại thao tác | Anh Nam chọn "Thay đổi" | N0, N1, N2, N4, N5, N7, N8; không có N3, N6 |
| 10.2.10 | Edge | Dữ liệu riêng cho ca này: dòng "Xem ca" của ca CA-DEMO-03 đã gộp vào ca khác | Chị Mai bấm "Mở đối tượng" | Tab mới hiện B11.4 |

**10.3 Liên kết ngược**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.3.1 | Happy | Hộp ĐN-DEMO-28 mở từ hàng chờ | Chị Lan bấm "Xem trong Nhật ký hệ thống" | Tab mới mở Nhật ký, chip "Đề nghị: ĐN-DEMO-28"; còn N0, N2 |
| 10.3.3 | Happy | Sau 10.3.1 | Chị Lan bấm × trên chip | Bỏ lọc theo đề nghị; hiện mọi dòng |
| 10.3.2 | Edge | Hộp đề nghị không có dòng nhật ký nào (dữ liệu trước ra mắt) | Bấm "Xem trong Nhật ký hệ thống" | Nhật ký lọc theo đề nghị, câu B11.11 |

**10.4 Mã người dùng**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.4.1 | Happy | Chị Mai mở Đối soát | Xem cột Mã người dùng | Mọi dòng "Đã che", có nút "Hiện đầy đủ" |
| 10.4.2 | Happy | Dòng D1 | Chị Mai bấm "Hiện đầy đủ" | D1 hiện "u-7f3a-41b0-c9d2", nút "Che"; Nhật ký có dòng "Xem mã người dùng đầy đủ · Chị Mai · Duyệt ca", tenant Cafe Demo, mã lượt và thời điểm D1, **không có mã người dùng** |
| 10.4.3 | Alt | Sau 10.4.2 | Chị Mai tải lại trang | D1 về "Đã che" |
| 10.4.3b | Alt | Sau 10.4.2 | Chị Mai bấm "Che" | D1 về "Đã che"; không có dòng nhật ký mới |
| 10.4.4 | Error | Nhật ký truy cập không ghi được | Chị Mai bấm "Hiện đầy đủ" ở D1 | Mã giữ "Đã che"; câu B11.7 |
| 10.4.5 | Error | Anh Nam (Cấu hình hệ thống) mở Đối soát | Xem dòng D1 | "Đã che", không có nút "Hiện đầy đủ" |
| 10.4.6 | Edge | Anh Nam mở Đối soát | Tìm ô lọc theo mã người dùng | Không có; lọc chỉ Từ, Đến, Tenant, Kết quả |
| 10.4.8 | Error | Phiên đăng nhập đã hết | Chị Mai bấm "Hiện đầy đủ" | PRD-C B11.31; mã giữ "Đã che" |

**10.5 Phiên bản tham số**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.5.1 | Happy | Dòng D1 | Anh Nam bấm "Phiên bản 3" | Hộp "Phiên bản 3 · Cafe Demo": Đang hiệu lực, người gửi, người duyệt, bảng 11 tham số, "Xem đề nghị" |
| 10.5.2 | Happy | Hộp của 10.5.1 | Anh Nam bấm "Xem đề nghị" | Hộp ĐN-DEMO-28 |
| 10.5.3 | Alt | Dòng D2 | Bấm "Phiên bản 2" | Hộp trạng thái "Đã thay" |
| 10.5.4 | Edge | Dòng D3 | Bấm "Phiên bản 1" | Hộp "Bộ mặc định", người duyệt "Hệ thống", không có "Xem đề nghị" |
| 10.5.5 | Error | Dòng D4 | Bấm "Phiên bản 9" | Hộp hiện B11.9 |
| 10.5.6 | Error | Bảng phiên bản không tải được | Anh Nam bấm "Phiên bản 3" ở D1 | Hộp hiện B11.10, "Thử lại" |

**10.6 Lỗi tải, rỗng, hết phiên**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.6.1 | Error | Kho nhật ký lỗi | Anh Nam mở Nhật ký | B11.10, "Thử lại" |
| 10.6.1b | Error | Đang lọc Kết quả "Lỗi"; kho nhật ký lỗi | Anh Nam bấm Thử lại, vẫn lỗi | B11.10; bộ lọc Kết quả "Lỗi" vẫn chọn |
| 10.6.2 | Error | Kho đối soát lỗi | Anh Nam mở Đối soát | B11.10, "Thử lại" |
| 10.6.3 | Edge | Lọc Kết quả "Khách đang bị đóng băng" không có dòng | Anh Nam bấm Lọc | B11.11, "Đặt lại bộ lọc" |
| 10.6.4 | Error | Phiên đăng nhập đã hết | Anh Nam chuyển sang trang 2 của Nhật ký | PRD-C B11.31 |
| 10.6.5 | Error | Hộp đề nghị không tải được | Anh Nam bấm "Mở đề nghị" ở N1 | Hộp hiện B11.10, "Thử lại" |

### B11. Câu chữ hiển thị (nháp, Vision đặt; chờ anh xác nhận)

| # | Chỗ | Câu | Kịch bản |
|---|---|---|---|
| 11.1 | (kế thừa) | Nhãn "Chỉ xem", câu PRD-F lát 1 B11.1 | 10.1.1 |
| 11.2 | Nhãn, nút | "Người thao tác" · "Mở đề nghị" · "Mở đối tượng" · "Xem trong Nhật ký hệ thống" · "Mở trong Yêu cầu phê duyệt" · "Loại thao tác" · "Thay đổi" · "Đọc" · "Phiên đăng nhập" · "Đề nghị: <mã>" · "Đã che" · "Hiện đầy đủ" · "Che" · "Phiên bản N" · "Xem đề nghị" · "(không còn hoạt động)" | 10.2.1, 10.2.13, 10.3.1, 10.4.1 |
| 11.3 | Nút mở nhóm Ca xung đột bị tắt | "Chỉ vai trò Xử lý ca, Duyệt ca mở được mục này." | 10.2.5 |
| 11.4 | Đối tượng không còn | "Đối tượng này không còn trên hệ thống." | 10.2.10 |
| 11.5 | Hành động nhật ký truy cập | "Xem mã người dùng đầy đủ" | 10.4.2 |
| 11.6 | Tiêu đề hộp phiên bản | "Phiên bản N · <tenant>" | 10.5.1 |
| 11.7 | Không ghi được nhật ký truy cập | "Chưa ghi được nhật ký truy cập nên chưa hiện được mã đầy đủ. Thử lại sau." | 10.4.4 |
| 11.9 | Không tìm thấy phiên bản | "Không tìm thấy phiên bản này trong bảng Các phiên bản." | 10.5.5 |
| 11.10 | Lỗi tải | "Chưa tải được dữ liệu. Thử lại." | 10.6.1, 10.6.1b, 10.6.2, 10.6.5, 10.5.6 |
| 11.11 | Lọc rỗng | "Không có dòng nào khớp bộ lọc." | 10.6.3, 10.3.2 |

Câu kế thừa: PRD-F lát 1 B11.1; PRD-C B11.31.

### B12. Từ dùng trong tài liệu

| Từ | Nghĩa |
|---|---|
| Nhật ký truy cập | Dòng nhật ký ghi một lượt xem dữ liệu cá nhân (ai, khi nào, xem gì) |
| Mã đối tượng | Mã của tenant, trang cấu hình hoặc ca mà một dòng nhật ký nói tới |
| Phiên bản tham số | Bộ tham số chấm điểm IDRS của một tenant có hiệu lực tại một thời điểm (PRD-B Quy tắc 16) |
| Che mã | Hiện "Đã che", không hiện ký tự nào của mã; máy chủ chỉ trả mã đã che (Quy tắc 6) |

### B13. Persona và dữ liệu mẫu

Cấu hình hệ thống, Duyệt ca, Chỉ đọc; PERSONA `[ĐỐI CHIẾU]`. Dữ liệu ở B10.

### B14. Industry Lens

| Trường | Nội dung |
|---|---|
| Lĩnh vực | Nền tảng định danh dùng chung, nhật ký kiểm soát |
| Quy định | Luật 91/2025/QH15, NĐ 356/2025/NĐ-CP (ghi nhận truy cập dữ liệu cá nhân) `unverified-current-source` |
| Thực hành tốt | Che định danh mặc định; xem đầy đủ phải để lại vết; nhật ký không sửa được; truy ngược từ sự kiện tới thay đổi |
| Rủi ro ngành | Nhân viên tra dữ liệu khách không có lý do |
| Câu hỏi Legal/DPO | C3.1, C3.4 |

### B15. Rủi ro, Open Risks, Câu hỏi mở

| # | Nội dung | Mức | Đích |
|---|---|---|---|
| 1 | Quyết định 1–11 chưa có lời anh; quyết định 3, 9, 10 chạm dữ liệu cá nhân | Cao | Anh xác nhận; DPO (C3.1) |
| 2 | Backend chưa lưu mã đề nghị, mã đối tượng cho dòng nhật ký | Cao | C3.2, chặn sprint |
| 3 | Số nền KPI chưa có | TB | PO OneID lấy trước khi chốt brief |

### B16. Mã hiện có bị chạm (theo ảnh chụp, chưa đối chiếu repo)

| Mã | Chạm thế nào | Ngày ảnh chụp |
|---|---|---|
| BR-030 | Kết quả "Khách đang bị đóng băng (BR-030)" ở Đối soát, giữ nguyên | 28/11 |
| SCREEN của hai trang | `[ĐỐI CHIẾU]` | — |

## C. Việc phải làm ở công ty

### C1. Cần đối chiếu effective truth

| # | Điều gói đang giả định | Theo ảnh chụp ngày | Kiểm ở đâu | Nếu khác thì ảnh hưởng |
|---|---|---|---|---|
| 1 | Dòng nhật ký lưu mã đề nghị, mã đối tượng | — | Tech lead, repo | Quy tắc 3, 4 |
| 2 | Đối soát lưu tenant và số phiên bản; phiên bản theo tenant | 28/11 | Repo | Quy tắc 7 |
| 3 | Tra được tên từ mã người thao tác; tài khoản không còn hoạt động | 28/11 | Repo | Quy tắc 2 |
| 4 | Vai trò xem được Nhật ký, Đối soát | — | Repo | B6.4, Quy tắc 6 |
| 5 | Ca đã gộp, tenant đã xoá có còn trang | — | Repo | Quy tắc 3 |
| 6 | Danh sách hành động "đọc"; ghi chú nhật ký không chứa số đầy đủ của khách | 28/11 | Repo, QC | Quy tắc 5, A3 |
| 7 | Ảnh hưởng chéo: PRD-C Quy tắc 5 thêm liên kết; PRD-B Quy tắc 16 dùng chung dữ liệu phiên bản; hành động nhật ký truy cập mới; PRD-F lát 1 Quy tắc 7 (hộp chỉ xem từ nơi tra cứu) | 04/12 (Lab) | Gói PRD-C, PRD-B, PRD-F | Quy tắc 3, 4, 6, 7 |
| 8 | Mã người dùng ở Đối soát là mã chung của OneID hay mã riêng theo app (pairwise) | 28/11 | Repo | Quy tắc 6, A3; nếu mã riêng theo app có thể nới về che một phần |

### C2. Ký hiệu cần thay

Không dùng ký hiệu tenant. Người, mã đề nghị ĐN-DEMO-xx, mã ca CA-DEMO-07, mã người dùng u-…, tenant Cafe Demo, Gạo Demo là dữ liệu giả.

### C3. Câu hỏi chỉ trả lời được ở công ty

| # | Câu hỏi | Hỏi ai | Chặn gì |
|---|---|---|---|
| 1 | Che toàn bộ mã người dùng ở Đối soát, chỉ Xử lý ca, Duyệt ca hiện đầy đủ, nhật ký truy cập không chứa mã: DPO có đồng ý, có cần thêm lý do truy cập không; có cần lọc theo mã người dùng không và với điều kiện nào | DPO | Quyết định 3, 9, 10; chặn sprint |
| 2 | Backend có lưu mã đề nghị, mã đối tượng cho mỗi dòng nhật ký không | Tech lead | Chặn sprint |
| 3 | Người tra soát IDRS có bị chậm khi che mã không | Người vận hành | Không chặn |
| 4 | Xuất file từ Nhật ký, Đối soát có cần không, cần DPO duyệt gì | Product, DPO | Không chặn (ngoài phạm vi) |
| 5 | Nhật ký hệ thống lưu bao lâu | Tech lead, DPO | Không chặn |

### C4. Bước tiếp theo ở công ty

1. Đối chiếu C1; hỏi DPO C3.1. 2. Phần A → Discovery summary. 3. Phần B → solution brief. 4. Bước 4–6 quy trình công ty.

## Tự kiểm trước khi chốt ở Lab

- [x] Không có URL nội bộ, tên thật, số Jira, email
- [x] Không mã mới
- [x] Phần A đủ
- [x] KPI có công thức, nguồn, đã đo chưa
- [x] Mỗi Must có Happy và Error
- [x] A5 (MVP v12 Đạt, chờ anh duyệt)
- [x] Không "chờ SA" trong kịch bản
- [x] Tự đứng được

## Nguồn

- Quét portal QC 28/11/2026 mục 4.2, 4.3, 5
- Gói PRD-B v1.5 (Quy tắc 16), PRD-C v1.4 (Quy tắc 5, 9b, bảng quyền, B11), PRD-D v1.3 (quyết định 6, 7), PRD-F lát 1 v1.1 (Quy tắc 1, B11.1)
- Phiếu Jarvis 03 PRD-G (quyết định theo POC)

## Nhật ký

| Ngày | Phiên bản | Thay đổi |
|---|---|---|
| 04/12/2026 | v1.1 | Bản chốt từ nháp v0.4 (A5 MVP v12); thay v1.0 |
| 04/12/2026 | v0.4 | A5 theo nghiệm thu MVP v12 (Đạt); email giả đổi thành x.demo@example.com; không đổi quy tắc, không chấm lại. Bản chốt v1.1 |
| 04/12/2026 | v0.3 | Chấm vòng 2 ĐẠT 87,5/100; sửa lỗi S1 (B12 định nghĩa Che mã, quyết định 5, B15 dòng 1 theo Quy tắc 6). Tạo bản chốt v1.0 |
| 04/12/2026 | v0.2 | Sửa theo chấm vòng 1 Happy Hogan (50/100, 10 lỗi): che toàn bộ, C1.8 mã chung hay riêng (R1); Hiện đầy đủ chỉ Xử lý ca, Duyệt ca, quyết định 9 (R2, Jarvis quyết); máy chủ chỉ trả mã đã che (R3); bỏ lọc theo mã, quyết định 10 (N1, Jarvis quyết); S10 Không áp (N2); hộp từ Nhật ký chỉ xem, quyết định 11 (T1); trường dòng vết không chứa mã (E1); chip lọc đề nghị, loại Phiên đăng nhập (E2); sửa giờ D1, thêm N0 (K1); thêm kịch bản, tách 10.2.2 (K2) |
| 04/12/2026 | v0.1 | Vision viết theo phiếu Jarvis 03 PRD-G |
