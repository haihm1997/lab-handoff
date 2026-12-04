---
doc_type: goi-de-xuat-lab
template_version: v0.1 (27/11/2026)
chu_de: "PRD-G lát 2 Thông số hệ thống — OneID Admin Portal revamp"
phien_ban: v1.1
ngay: 2026-12-04
nguoi_chot: Hoàng Hải
trang_thai: "Đã chốt ở Lab theo POC (Jarvis), chờ anh xác nhận"
anh_chup_nguon: "quét QC 28/11/2026 mục 4.1, 5, 6 (01-feature-inventory/admin-portal_quet-qc_28-11-2026.md); TRANG-THAI.md mục 8 câu 14 (đọc 04/12/2026); gói đã chốt ở Lab PRD-F lát 1 v1.1, lát 2 v1.0, PRD-C v1.4 (quyết định 17), PRD-B v1.5; kiến thức nền v0.3-lab"
dich_o_cong_ty: "OneID-phase0/<thư mục Admin portal revamp>/ → Discovery summary (phần A) + solution brief v0.2 (phần B)"
nguyen_mau: "04-ui-ux/2026-12-04_admin-portal-tra-cuu-nhat-ky_mvp_v12.html (Đạt, chờ anh duyệt)"
---

# Gói đề xuất — Tra cứu & nhật ký, lát 2: Thông số hệ thống (PRD-G lát 2)

## 0. Tóm tắt (đọc trong 1 phút)

> **CHỜ ANH XÁC NHẬN — QUYẾT ĐỊNH 1 (nguồn mâu thuẫn).** Thông số hệ thống chuyển sang "Qua duyệt hai người" trên portal theo khung PRD-F. Câu dẫn hiện tại "Thay đổi qua yêu cầu kỹ thuật (DBA)" bị bỏ. Jarvis quyết theo uỷ quyền POC ngày 04/12/2026, **chưa có lời anh**, `[ĐỐI CHIẾU]` (C1.1). Nếu đối chiếu ra đường DBA là đúng: dùng **phương án lùi PA2**: trang chỉ xem, nhãn "Qua yêu cầu kỹ thuật", tab Lịch sử một mẫu; bỏ Quy tắc 3–6 của gói này.

- **Vấn đề:** 17 thông số quyết định độ an toàn của OTP, mật khẩu OneID, phiên liên kết, xem dữ liệu đầy đủ, IDRS và đầu số di động. Đường thay đổi chưa rõ:
  - Câu dẫn trang ghi đổi qua DBA.
  - Hàng chờ lại có loại "Thông số hệ thống" và "Tham số theo app".
  - Lý do cập nhật có ghi "đề nghị đang chờ (vai Cấu hình)" (quét QC 28/11 mục 4.1; câu xuyên gói 14).
- **Giải pháp:** áp khung PRD-F (lát 1, lát 2):
  - Nhãn "Qua duyệt hai người".
  - Giỏ loại "Thông số hệ thống", tối đa 1 đề nghị mở toàn hệ thống.
  - Kiểm khoảng giá trị ở ba lúc: thêm vào giỏ, gửi, Phê duyệt.
  - Đề nghị có dòng nới lỏng an toàn là Rủi ro cao.
  - Giá trị đặt riêng theo app chỉ hiện ở trang này; nơi sửa `[CHƯA CÓ]` (PRD-B chỉ có ba giá trị token và phiên, UD-09), đối chiếu ở công ty.
  - Lịch sử một mẫu.
- **KPI chính:** 100% thay đổi thông số đã áp có người duyệt khác người gửi. Chưa đo được.
- **Đối chiếu lớn nhất ở công ty:** đường thay đổi thật (portal hay DBA); khoảng cho phép của từng thông số; nơi sửa giá trị đặt riêng theo app (C1.7).

### Bảng ảnh hưởng

| Mục | Ảnh hưởng | Ghi chú |
|---|---|---|
| PRD-F lát 1 Quy tắc 1–4, 7, 10 | Kế thừa | Nhãn, giỏ theo loại, đề nghị mở, gửi, lịch sử, lỗi |
| PRD-F lát 2 Quy tắc 3, 4 | Kế thừa mẫu | Kiểm khoảng; Rủi ro theo hướng nới lỏng; khối "Ứng dụng đặt riêng" |
| S1 | Kế thừa câu chữ PRD-F lát 1 quyết định 11 | Trang mang nhãn "Qua duyệt hai người" |
| S2 | Mở rộng | Loại "Thông số hệ thống": tối đa 1 đề nghị mở toàn hệ thống |
| S4 | Mở rộng | Thẻ loại "Thông số hệ thống" (thay dòng "giữ hiện trạng" của PRD-C Quy tắc 1 cho loại này) |
| S9 | Kế thừa | Khối "Ứng dụng đặt riêng"; nhãn "Nới lỏng an toàn" |
| S10 | Kế thừa | — |
| PRD-C quyết định 17 | Kế thừa | Quy mô "N thay đổi" cho loại Thông số hệ thống |
| PRD-B UD-09 | Ảnh hưởng chéo | PRD-B v1.5 chỉ có ba giá trị token và phiên đặt riêng theo app (UD-09); không có chỗ sửa giá trị đặt riêng của thông số OTP, mật khẩu, IDRS. Nơi sửa `[CHƯA CÓ]` (C1.7) |
| PRD-G lát 1 | Kế thừa | Nhật ký mở được đề nghị Thông số hệ thống |

## A. Khám phá

### A1. Vấn đề

| Ai | Khi nào | Mất gì | Bằng chứng (ảnh chụp 28/11/2026) |
|---|---|---|---|
| Người vận hành | Cần đổi thông số OTP hay mật khẩu | Không biết đi đường nào: trang ghi DBA, hàng chờ có loại đề nghị | Quét QC mục 4.1; câu 14 |
| Người duyệt | Duyệt tăng số lần nhập sai OTP tối đa | Không thấy đây là nới lỏng an toàn; không thấy app nào đặt riêng | Quét QC mục 4.1 (cột Ứng dụng đặt riêng) |
| Người kiểm soát | Truy ai đổi thông số | Tab "Nhật ký thay đổi" riêng, không mở được đề nghị | Quét QC mục 4.1, Q3, Q4 |

- **Vấn đề gốc:** như PRD-F, cấu hình cấp hệ thống không có quy ước thay đổi chung; riêng trang này nguồn mâu thuẫn về đường thay đổi.

### A2. Phương án

| # | Phương án | Ưu | Nhược | Chọn / Loại |
|---|---|---|---|---|
| PA1 | Khung PRD-F: qua duyệt hai người, giỏ, nới lỏng là Rủi ro cao | Thống nhất với hai trang đăng nhập; có vết | Có thể trái đường DBA hiện có | **Chọn** (quyết định 1) |
| PA2 | Chỉ xem, nhãn "Qua yêu cầu kỹ thuật", Lịch sử một mẫu | Đúng câu dẫn trang | Đổi thông số an toàn không qua duyệt trên portal; loại đề nghị ở hàng chờ không giải thích được | Phương án lùi |
| PA3 | Mỗi nhóm thông số một loại đề nghị (7 loại) | Đề nghị nhỏ | Bảy giỏ trên một trang | Loại |

### A3. Checklist và phản biện

| Mục | Kết quả | Ghi chú |
|---|---|---|
| Dữ liệu cá nhân | Có điều kiện | Không có dữ liệu khách trên trang. Thông số "Xem thông tin cá nhân đầy đủ" quyết định phiên xem dữ liệu đầy đủ dài bao lâu: tăng là nới lỏng, Rủi ro cao |
| Consent | Pass | Thông số "hạn giữ chỗ liên kết", "hiệu lực một lượt liên kết" không đổi cách ghi consent |
| Khách rút lại | Pass | Không đổi |
| Chuyển giữa pháp nhân | Pass | Không đổi |
| Phụ thuộc hệ thống | Có điều kiện | MTP (OTP), IDRS (hộp đối khớp của từng app): đổi thông số ảnh hưởng tải lên hệ thống ngoài; câu tác động nêu rõ |
| Lộ tài khoản ở app khác | Pass | Không hiện dữ liệu khách |
| KPI | Có, chưa đo | B3 |

| Góc | Rủi ro | Cách giảm | Kiểm chứng rẻ nhất |
|---|---|---|---|
| Người vận hành | Đổi gấp khi sự cố OTP phải chờ duyệt | Siết lại (giảm) là Rủi ro thường, Phê duyệt trên dòng | Hỏi tần suất (C3.2) |
| Kỹ thuật | Thông số đọc lúc khởi động, không áp lúc chạy | Như PRD-F lát 2 Quy tắc 2: thông số không áp lúc chạy thành ô chỉ xem "Đổi qua đội kỹ thuật" | Tech lead (C3.1) |
| Pháp lý | Nới lỏng OTP, mật khẩu ảnh hưởng chứng minh chính chủ (BRD-BR-012) | Rủi ro cao, câu tác động | — |
| Vận hành | Đường DBA và portal cùng tồn tại | Nhãn trang; đối chiếu C1.1 | C1.1 |
| Chi phí | Một trang | Dùng lại khung PRD-F | Ước lượng 1–2 phiên (em suy luận) |

**Kết luận: Khả thi có điều kiện.** Điều kiện: C1.1 xác nhận đường portal; C3.1 cho biết thông số nào áp lúc chạy.

### A4. Quyết định ở Lab

Chưa quyết định nào có lời anh. Mọi dòng **chờ anh xác nhận**.

| # | Ngày | Quyết định | Người chốt | Lý do |
|---|---|---|---|---|
| 1 | 04/12/2026 | **Thông số hệ thống qua duyệt hai người, khung PRD-F; bỏ câu dẫn DBA; `[ĐỐI CHIẾU]`; PA2 lùi** | Jarvis quyết theo POC (phiếu Jarvis 03 PRD-G, câu 1), ghi nổi bật | Ba bằng chứng nghiêng về đề nghị trên portal, một nghiêng về DBA |
| 2 | 04/12/2026 | Giá trị đặt riêng theo app chỉ hiện ở trang này (chỉ xem). Jarvis quyết nơi sửa là trang tenant (câu 3), nhưng PRD-B không có chỗ cho các thông số này, nên nơi sửa ghi `[CHƯA CÓ]`, đối chiếu ở công ty; sửa giá trị đặt riêng ngoài phạm vi lát này | Jarvis quyết theo POC (câu 3); phần `[CHƯA CÓ]` Vision sửa theo chấm vòng 1 (lỗi N1), báo Jarvis | PRD-B v1.5 chỉ có ba giá trị UD-09 |
| 3 | 04/12/2026 | Một loại "Thông số hệ thống", một giỏ cho cả trang; tối đa 1 đề nghị mở toàn hệ thống | Vision đề xuất theo POC | Cùng mẫu PRD-F lát 2 quyết định 1 |
| 4 | 04/12/2026 | Rủi ro theo hướng: đề nghị là Cao khi có ít nhất một dòng nới lỏng (bảng Quy tắc 4) hoặc đổi danh sách đầu số | Vision đề xuất theo POC | Cùng mẫu PRD-F lát 2 quyết định 2 |
| 5 | 04/12/2026 | Tab "Nhật ký thay đổi" thay bằng tab "Lịch sử" một mẫu (PRD-F lát 1 Quy tắc 7) | Vision đề xuất theo POC | Một mẫu lịch sử cho mọi trang |

### A5. Nguyên mẫu đã chứng minh gì

MVP v12 (`2026-12-04_admin-portal-tra-cuu-nhat-ky_mvp_v12.html`, Dum-E dựng, Vision nghiệm thu **Đạt** 04/12/2026; **chờ anh duyệt**). Nguyên mẫu chứng minh:
- Thông số hệ thống mang nhãn "Qua duyệt hai người"; bảng 7 nhóm; cột Ứng dụng đặt riêng chỉ xem; Cập nhật lần cuối giữ lý do và có "Mở đề nghị"; ô không áp lúc chạy chỉ xem với "Đổi qua đội kỹ thuật".
- Một giỏ "Thông số hệ thống"; hộp duyệt gắn nhãn "Nới lỏng an toàn" cho cả chiều tăng lẫn chiều giảm theo bảng Quy tắc 4 (ví dụ "Số lần nhập sai tối đa 5 → 7"); đổi đầu số luôn Rủi ro cao; giá trị đổi ngoài portal trong lúc chờ thì Bị từ chối bởi Hệ thống (B11.6).

## B. Nháp gần solution brief (khung v0.2)

### B1. Executive Summary

Đưa 17 thông số hệ thống vào khung thay đổi chung: sửa qua giỏ, duyệt hai người, người duyệt thấy dòng nào nới lỏng an toàn và app nào giữ giá trị riêng. Lịch sử một mẫu mở được đề nghị.

### B2. Problem Statement

Trang Thông số hệ thống giữ 17 thông số an toàn và vận hành dùng cho mọi app. Trang ghi "Thay đổi qua yêu cầu kỹ thuật (DBA)", nhưng hàng chờ có loại "Thông số hệ thống" và lý do cập nhật ghi "đề nghị đang chờ (vai Cấu hình)". Người vận hành không biết đi đường nào. Người duyệt không thấy thay đổi nào nới lỏng an toàn (quét QC 28/11/2026 mục 4.1).

### B3. Goals & Success Metrics

| Chỉ số | Loại | Cách tính | Nguồn | Baseline | Target | Mốc | Người đo | Đã đo được chưa |
|---|---|---|---|---|---|---|---|---|
| Thay đổi thông số đã áp có người duyệt khác người gửi | Chính | Số thay đổi đã áp có đề nghị Đã duyệt, người duyệt khác người gửi ÷ tổng số thay đổi đã áp | Nhật ký hệ thống | `[CHƯA CÓ]` | 100% | 4 tuần sau ra mắt | PO OneID | Chưa |
| Thay đổi thông số qua DBA ngoài portal | Guardrail | Số yêu cầu DBA đổi thông số / tháng | Yêu cầu kỹ thuật | `[CHƯA CÓ]` | 0 (trừ thông số chỉ xem) | Hằng tháng | PO OneID | Chưa |

Số nền chưa có: B15 dòng 3.

### B4. Business & Process Flows

```mermaid
flowchart TD
  A[Thông số hệ thống: Sửa ô] --> B{Trong khoảng?}
  B -->|Không| C[Không vào giỏ, B11.2]
  B -->|Có| D[Giỏ Thông số hệ thống]
  D --> E[Hộp gửi: Trường · Hiện tại · Mới<br/>dòng nới lỏng gắn nhãn]
  E --> F{Kiểm lại khoảng trên cả tập}
  F -->|Lỗi| E
  F -->|Đạt| G{Có dòng nới lỏng<br/>hoặc đổi đầu số?}
  G -->|Có| H[Đề nghị Rủi ro cao]
  G -->|Không| I[Đề nghị Thường]
  H --> J[Phê duyệt qua hộp xác nhận]
  I --> K[Phê duyệt trên dòng]
  J --> L{Kiểm lại khoảng lúc Phê duyệt}
  K --> L
  L -->|Đạt| M[Áp dụng]
  L -->|Không đạt| N[Bị từ chối bởi Hệ thống]
```

**Vòng đời:** theo PRD-F lát 1 B4 (gồm Bị trả lại hết hạn 7 ngày, Bị từ chối bởi "Hệ thống" khi kiểm lại không đạt). Không có thi hành.

### B5. Product Scope

| # | Tính năng | MoSCoW | Quy tắc | Kịch bản |
|---|---|---|---|---|
| 1 | Nhãn "Qua duyệt hai người"; bỏ câu dẫn DBA | Must | 1 | B10.1 |
| 2 | Bảng thông số theo nhóm, cột Ứng dụng đặt riêng chỉ xem | Must | 2 | B10.1 |
| 3 | Giỏ, kiểm khoảng ba lúc, gửi | Must | 3 | B10.2, B10.3 |
| 4 | Rủi ro theo hướng, khối Ứng dụng đặt riêng | Must | 4 | B10.4 |
| 5 | Thẻ loại | Must | 5 | B10.4 |
| 6 | Lịch sử một mẫu thay tab Nhật ký thay đổi | Must | 6 | B10.5 |
| 7 | Chuyển đổi lúc ra mắt | Must | 7 | B10.6 |

**Ngoài phạm vi:**
- Sửa giá trị đặt riêng theo app `[scheduled sau đối chiếu ở công ty]`: nơi sửa `[CHƯA CÓ]` (quyết định 2, C1.7, C3.3).
- Thêm hoặc xoá thông số `[rejected]`: danh sách thông số do kỹ thuật định.
- Tham số chấm điểm IDRS `[rejected]` ở trang này: thuộc trang tenant (PRD-B Quy tắc 16). Ba thông số nhóm IDRS ở đây là thời gian chờ và hạn giữ, không phải chấm điểm.

### B6. Assumptions & Constraints

**Giả định:** thông số sửa được lúc chạy, trừ thông số backend báo không `[ĐỐI CHIẾU]` (C3.1). Khoảng cho phép của từng thông số do backend công bố và hiện dưới ô (như PRD-F lát 2); ảnh chụp không ghi khoảng, nên dữ liệu mẫu ở B10 là giả `[GIẢ ĐỊNH]` (C1.2).

**Ràng buộc kế thừa:** PRD-F lát 1 Quy tắc 1–4, 7, 10; PRD-F lát 2 Quy tắc 2–4; PRD-C Quy tắc 1–9b.

**Quy tắc 1 — Nhãn cơ chế**
- Trang mang nhãn "Qua duyệt hai người" (PRD-F lát 1 B11.1). Bỏ câu dẫn "Thay đổi qua yêu cầu kỹ thuật (DBA)".
- Thông số backend báo không áp lúc chạy: ô chỉ xem, dòng phụ "Đổi qua đội kỹ thuật" (PRD-F lát 2 Quy tắc 2, B11.2) `[ĐỐI CHIẾU]` danh sách (C3.1).
- Nguồn gốc: quyết định 1. Kịch bản: B10.1.1.

**Quy tắc 2 — Bảng thông số**
- Giữ tìm thông số, chip 7 nhóm (Liên kết & phiên · Mã bảo mật OTP · Mật khẩu OneID · Xem thông tin cá nhân đầy đủ · Vận hành · IDRS · Số điện thoại).
- Cột: Thông số (tên, dòng phụ tên biến và khoảng cho phép) · Giá trị chung · Ứng dụng đặt riêng · Cập nhật lần cuối (thời điểm, người bằng tên, lý do như hiện có, "Mở đề nghị" khi có đề nghị) · Sửa.
- Ứng dụng đặt riêng: "N ứng dụng" kèm liên kết mở danh sách app và giá trị (chỉ xem); mỗi app có "Mở trang tenant" mở tab Tổng quan của tenant. Không sửa ở đây; nơi sửa `[CHƯA CÓ]` (quyết định 2).
- Nguồn gốc: quét QC mục 4.1; quyết định 2. Kịch bản: B10.1.2–B10.1.5.

**Quy tắc 3 — Giỏ và kiểm khoảng**
- Sửa ô → "Thêm vào thay đổi" → giỏ loại "Thông số hệ thống" (quyết định 3), theo PRD-F lát 1 Quy tắc 2–4.
- Kiểm lúc thêm: số trong khoảng cho phép (số nguyên hoặc theo đơn vị của thông số); danh sách đầu số: mỗi đầu số 3 chữ số, không trùng, ít nhất một đầu số `[GIẢ ĐỊNH]` dạng (C1.2). Sai thì không vào giỏ, B11.2.
- Lúc gửi: kiểm lại khoảng trên cả tập; lỗi thì dòng báo B11.2, nút Sửa; không tạo đề nghị.
- Lúc Phê duyệt, hệ thống kiểm lại hai điều trên mỗi dòng:
  - Giá trị đang hiệu lực còn bằng "Hiện tại" của đề nghị không. Khác (đã đổi ngoài portal, ví dụ qua DBA, trong lúc chờ): không áp đề nghị; Bị từ chối bởi "Hệ thống", lý do B11.6. Vì vậy nhãn nới lỏng và mức rủi ro tính lúc gửi luôn đúng với thay đổi được áp.
  - Giá trị Mới còn trong khoảng. Ngoài khoảng: Bị từ chối bởi "Hệ thống", PRD-F lát 1 B11.15.
- Tối đa 1 đề nghị "Thông số hệ thống" mở toàn hệ thống (PRD-F lát 1 Quy tắc 3).
- Nguồn gốc: quyết định 3; PRD-F lát 2 Quy tắc 3; kiểm "Hiện tại" lúc Phê duyệt theo chấm vòng 1 (lỗi R1). Kịch bản: B10.2, B10.3, B10.4.6, B10.4.9.

**Quy tắc 4 — Rủi ro theo hướng và khối đặc thù**
- Dòng nới lỏng (nhãn "Nới lỏng an toàn"):

| Nhóm | Thông số | Nới lỏng khi |
|---|---|---|
| Liên kết & phiên | Hiệu lực một lượt liên kết; hiệu lực khoá neo sau khi xác thực; hiệu lực vé thông tin; thời hạn phiên dùng chung | Tăng |
| OTP | Hiệu lực mã; số lần nhập sai tối đa; số lần gửi tối đa mỗi SĐT mỗi ngày | Tăng |
| OTP | Chờ trước khi gửi lại; thời gian khoá SĐT khi vượt ngưỡng | Giảm |
| Mật khẩu OneID | Số lần nhập sai tối đa | Tăng |
| Mật khẩu OneID | Thời gian tạm khoá | Giảm |
| Xem thông tin cá nhân đầy đủ | Thời gian tối đa của phiên xem đầy đủ | Tăng |
| Vận hành | Số liên kết huỷ tối đa trong một lệnh hàng loạt | Tăng |
| IDRS | Ba thông số thời gian chờ, hạn giữ | Không xếp nới lỏng `[ĐỐI CHIẾU]` |
| Số điện thoại | Danh sách đầu số di động hợp lệ | Mọi thay đổi là Rủi ro cao (không gắn nhãn nới lỏng) |

- Đề nghị có ít nhất một dòng nới lỏng hoặc dòng đầu số: **Rủi ro cao**, Phê duyệt qua hộp xác nhận (PRD-C Quy tắc 7), câu tác động B11.3 (nới lỏng) và B11.4 (đầu số). Không có: Rủi ro thường.
- Khối "Ứng dụng đặt riêng": mỗi dòng thông số có app đặt riêng thì liệt kê app và giá trị; câu PRD-F lát 2 B11.5.
- Nguồn gốc: quyết định 4. Kịch bản: B10.4.

**Quy tắc 5 — Thẻ loại "Thông số hệ thống"** (thay dòng "Cấu hình dùng chung: giữ hiện trạng" của PRD-C Quy tắc 1 cho loại này)

| Cột | Giá trị |
|---|---|
| Nhóm · Đối tượng | Cấu hình dùng chung · "Thông số hệ thống" |
| Gửi · Duyệt | Cấu hình hệ thống · Cấu hình hệ thống, khác người gửi `[ĐỐI CHIẾU]` |
| Thao tác người duyệt | Phê duyệt · Trả lại · Từ chối |
| Thao tác người gửi | Rút; Mở lại để sửa (đích: giỏ Thông số hệ thống, trang Thông số hệ thống, chip nhóm của dòng đầu) |
| Rủi ro | Cao khi có dòng nới lỏng hoặc đầu số; còn lại Thường |
| Hạn | 7 ngày `[ĐỐI CHIẾU]`; Bị trả lại 7 ngày |
| 1 đề nghị mở | Có, toàn hệ thống |
| Thi hành | Không |
| Khối đặc thù | "Ứng dụng đặt riêng"; nhãn "Nới lỏng an toàn" |
| Quy mô | "N thay đổi" (PRD-C quyết định 17) |

- Loại "Tham số theo app" ở hàng chờ: thuộc đề nghị cấu hình tenant (quyết định 2) `[ĐỐI CHIẾU]` (C1.3).
- Kịch bản: B10.4.

**Quy tắc 6 — Lịch sử**
- Tab "Nhật ký thay đổi" đổi thành "Lịch sử", theo PRD-F lát 1 Quy tắc 7. Dòng cũ hiện thành dòng bảng; dòng cũ đổi qua DBA (không có đề nghị) ghi người duyệt "—", không có "Mở đề nghị", và giữ lý do cập nhật hiện có ở cột Lý do `[ĐỐI CHIẾU]` (C1.4).
- Kịch bản: B10.5.

**Quy tắc 7 — Chuyển đổi lúc ra mắt**
- Đề nghị "Thông số hệ thống" đang mở từ trước: giữ nguyên, tính là đề nghị mở; nhiều hơn một thì giữ tới khi đóng, loại bị chặn gửi tới khi không còn (PRD-F lát 1 Quy tắc 9).
- Yêu cầu DBA đang làm dở: ngoài portal, không chuyển `[ĐỐI CHIẾU]`.
- Kịch bản: B10.6.

**B6.4 Quyền** (`[ĐỐI CHIẾU]`, C1.5)

| Vai trò | Hành động | Nguồn |
|---|---|---|
| Mọi vai trò mở được trang | Xem bảng, Lịch sử, mở đề nghị | Vision đề xuất, `[ĐỐI CHIẾU]` |
| Cấu hình hệ thống | Thêm vào giỏ, gửi, Rút, Mở lại để sửa | PRD-F lát 1 quyết định 5; BR-014 (theo ảnh chụp 14/11) |
| Cấu hình hệ thống, không phải người gửi | Phê duyệt, Trả lại, Từ chối | Như trên |
| Vai trò khác | Không thấy Sửa, giỏ | Vision đề xuất, `[ĐỐI CHIẾU]` |

### B7. Phụ thuộc giữa Epic

`[ĐỐI CHIẾU]` Epic chứa trang. Phụ thuộc PRD-F lát 1, 2 (khung), PRD-C (thẻ). Ảnh hưởng chéo: PRD-C Quy tắc 1 thay dòng cho loại Thông số hệ thống; loại "Tham số theo app" thuộc đề nghị cấu hình tenant (PRD-B) (C1.3); PRD-B chưa có chỗ sửa giá trị đặt riêng của thông số hệ thống ngoài ba giá trị UD-09 (C1.7).

### B8. Dependencies & Integrations

| Hệ thống | Dùng để | Khi lỗi |
|---|---|---|
| OneID Core | Lưu thông số, giỏ, đề nghị | PRD-F lát 1 Quy tắc 10 |
| MTP, IDRS | Chịu ảnh hưởng khi đổi OTP, thời gian chờ IDRS | Không gọi lúc duyệt; câu tác động B11.3 |
| Nhật ký hệ thống | Ghi sự kiện | PRD-F lát 1 Quy tắc 10 |

### B9. Non-Functional Requirements

- NFR đã duyệt `[ĐỐI CHIẾU]`. Đề xuất: giá trị đã duyệt có hiệu lực trong 1 phút `[GIẢ ĐỊNH]`.

### B10. Kịch bản nghiệm thu nghiệp vụ

**Dữ liệu giả.** Người: anh Nam, chị Lan, anh Hùng (Cấu hình hệ thống), anh Tú (Chỉ đọc). Thông số (khoảng là giả):

| Thông số | Giá trị chung | Khoảng | Đặt riêng |
|---|---|---|---|
| OTP · Hiệu lực mã | 120 giây | 60–300 | Cafe Demo 180 |
| OTP · Số lần nhập sai tối đa | 5 | 3–10 | — |
| OTP · Chờ trước khi gửi lại | 60 giây | 30–300 | — |
| Mật khẩu · Thời gian tạm khoá | 30 phút | 5–1440 | — |
| Vận hành · Số liên kết huỷ tối đa trong một lệnh | 100 | 1–1000 | — |
| Liên kết & phiên · Hiệu lực vé thông tin | 300 giây | 60–900 | — (backend báo không áp lúc chạy, dữ liệu riêng cho ca 10.1.4) |
| Xem thông tin cá nhân đầy đủ · Thời gian tối đa | 5 phút | 1–30 | — |
| IDRS · Thời gian chờ mỗi câu hỏi dò tìm | 3000 ms | 1000–10000 | — |
| Số điện thoại · Đầu số | 032, 033, 090, 091 | — | — |

**10.1 Trang**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.1.1 | Happy | Anh Nam ở menu | Mở Thông số hệ thống | Nhãn "Qua duyệt hai người"; không còn câu DBA |
| 10.1.2 | Happy | Dòng OTP · Hiệu lực mã | Anh Nam bấm "1 ứng dụng" | Danh sách: Cafe Demo · 180 giây · "Mở trang tenant"; không có nút sửa |
| 10.1.3 | Error | Anh Tú mở trang | Tìm nút Sửa | Không có Sửa, không có giỏ |
| 10.1.4 | Edge | Dòng Hiệu lực vé thông tin (không áp lúc chạy) | Anh Nam xem ô | Ô chỉ xem, dòng phụ "Đổi qua đội kỹ thuật"; không có Sửa |
| 10.1.5 | Happy | Dòng Mật khẩu · Thời gian tạm khoá, Cập nhật lần cuối có đề nghị | Anh Nam bấm "Mở đề nghị" ở cột Cập nhật lần cuối | Hộp đề nghị chỉ xem (PRD-F lát 1 Quy tắc 7); cột vẫn hiện lý do |

**10.2 Giỏ**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.2.1 | Happy | Hộp sửa Chờ trước khi gửi lại nhập 90 | Anh Nam bấm "Thêm vào thay đổi" | Giỏ "Thông số hệ thống: 1 thay đổi chưa gửi"; ô nhãn "Chưa gửi" |
| 10.2.2 | Error | Hộp sửa Số lần nhập sai tối đa nhập 20 | Anh Nam bấm "Thêm vào thay đổi" | Không vào giỏ; B11.2 "3–10" |
| 10.2.3 | Error | Hộp sửa Đầu số thêm "09" | Anh Nam bấm "Thêm vào thay đổi" | Không vào giỏ; B11.2 |
| 10.2.4 | Alt | Đề nghị Thông số hệ thống của chị Lan Chờ duyệt | Anh Nam thêm một dòng | Vào giỏ; Gửi tắt; PRD-F lát 1 B11.3 |
| 10.2.5 | Error | Hộp sửa Đầu số: xoá cả bốn đầu số | Anh Nam bấm "Thêm vào thay đổi" | Không vào giỏ; B11.2 (cần ít nhất một đầu số) |
| 10.2.6 | Error | Hộp sửa Đầu số: thêm "090" (đã có) | Anh Nam bấm "Thêm vào thay đổi" | Không vào giỏ; B11.2 (không trùng) |

**10.3 Gửi**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.3.1 | Happy | Giỏ 10.2.1, lý do đã nhập | Anh Nam bấm Gửi đề nghị | Đề nghị "Thông số hệ thống · 1 thay đổi", Thường (tăng thời gian chờ gửi lại là siết); PRD-F lát 1 B11.4 |
| 10.3.2 | Error | Giỏ có Hiệu lực mã 200; sau khi thêm, khoảng đổi ngoài portal thành 60–150 `[GIẢ ĐỊNH]` | Anh Nam bấm Gửi đề nghị | Không tạo; dòng báo B11.2 |
| 10.3.3 | Error | Phiên đăng nhập đã hết | Anh Nam bấm Gửi đề nghị | PRD-B B11.31 |

**10.4 Duyệt**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.4.1 | Happy | Đề nghị: OTP Số lần nhập sai tối đa 5 → 7 | Chị Lan mở hộp | Rủi ro cao; nhãn "Nới lỏng an toàn" |
| 10.4.2 | Happy | Hộp 10.4.1 | Chị Lan bấm Phê duyệt | Hộp xác nhận, câu B11.3 |
| 10.4.3 | Happy | Đề nghị: OTP Hiệu lực mã 120 → 150 | Chị Lan mở hộp | Rủi ro cao; khối Ứng dụng đặt riêng: Cafe Demo · 180 giây |
| 10.4.4 | Alt | Đề nghị: Mật khẩu Thời gian tạm khoá 30 → 60 | Chị Lan bấm Phê duyệt trên dòng | Áp ngay (siết, Thường) |
| 10.4.4b | Happy | Đề nghị: Mật khẩu Thời gian tạm khoá 30 → 10 | Chị Lan mở hộp | Rủi ro cao; nhãn "Nới lỏng an toàn" (giảm là nới lỏng) |
| 10.4.4c | Happy | Đề nghị: OTP Chờ trước khi gửi lại 60 → 30 | Chị Lan mở hộp | Rủi ro cao; nhãn "Nới lỏng an toàn" |
| 10.4.4d | Alt | Đề nghị: OTP Số lần nhập sai tối đa 5 → 7 và Mật khẩu Thời gian tạm khoá 30 → 60 | Chị Lan mở hộp | Rủi ro cao; chỉ dòng OTP có nhãn nới lỏng; câu tác động B11.3 chỉ nêu dòng đó |
| 10.4.5 | Happy | Đề nghị: thêm đầu số 034 | Chị Lan mở hộp | Rủi ro cao; không nhãn nới lỏng; câu B11.4 khi Phê duyệt |
| 10.4.5b | Happy | Đề nghị: xoá đầu số 033 | Chị Lan mở hộp | Rủi ro cao; bảng Trường · Hiện tại · Mới: "032, 033, 090, 091" → "032, 090, 091" |
| 10.4.9 | Edge | Đề nghị OTP Số lần nhập sai tối đa 5 → 4 (siết, Thường) Chờ duyệt; trong lúc chờ, ngoài portal đã hạ xuống 3 | Chị Lan bấm Phê duyệt trên dòng | Không áp; Bị từ chối bởi "Hệ thống", lý do B11.6 |
| 10.4.10 | Happy | Đề nghị Vận hành · Số liên kết huỷ tối đa 100 → 500 | Chị Lan mở hộp | Rủi ro cao; nhãn "Nới lỏng an toàn" |
| 10.4.6 | Edge | Đề nghị Chờ duyệt có Hiệu lực mã 200; khoảng đổi ngoài portal thành 60–150 | Chị Lan bấm Phê duyệt ở hộp xác nhận | Không áp; Bị từ chối bởi "Hệ thống"; PRD-F lát 1 B11.15 |
| 10.4.7 | Error | Anh Nam mở đề nghị của mình | Xem chân hộp | Chỉ "Rút"; PRD-C B11.5 |
| 10.4.8 | Happy | Đề nghị của anh Nam Bị trả lại, dòng đầu nhóm OTP | Anh Nam bấm "Mở lại để sửa" | Tab mới mở Thông số hệ thống, chip OTP; nội dung vào giỏ |

**10.5 Lịch sử**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.5.1 | Happy | Sau 10.4.4 | Anh Tú mở tab Lịch sử | Dòng Thông số hệ thống · Anh Nam · Chị Lan · Đã duyệt · Mở đề nghị |
| 10.5.2 | Alt | Dòng cũ đổi qua DBA ngày 20/11 | Anh Tú xem dòng | Người duyệt "—", không có "Mở đề nghị" |

**10.6 Chuyển đổi**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.6.1 | Edge | Trước ra mắt có một đề nghị Thông số hệ thống Chờ duyệt (lý do "đề nghị đang chờ (vai Cấu hình)") | Sau ra mắt, anh Nam xem hàng giỏ có 1 dòng | Gửi tắt; PRD-F lát 1 B11.3; khối Đề nghị đang mở hiện đề nghị đó |

### B11. Câu chữ hiển thị (nháp, Vision đặt; chờ anh xác nhận)

| # | Chỗ | Câu | Kịch bản |
|---|---|---|---|
| 11.1 | (kế thừa) | Nhãn PRD-F lát 1 B11.1; "Đổi qua đội kỹ thuật" PRD-F lát 2 B11.2 | 10.1.1 |
| 11.2 | Ngoài khoảng, sai dạng | "Nhập giá trị từ <min> đến <max> <đơn vị>." · đầu số: "Mỗi đầu số gồm 3 chữ số, không trùng." · "Cần ít nhất một đầu số." | 10.2.2, 10.2.3, 10.2.5, 10.2.6, 10.3.2 |
| 11.3 | Câu tác động, nới lỏng | "Đề nghị này nới lỏng an toàn cho mọi app không đặt riêng: <danh sách dòng nới lỏng>." | 10.4.2 |
| 11.4 | Câu tác động, đầu số | "Danh sách đầu số mới áp ngay cho mọi lượt nhập số điện thoại của khách." | 10.4.5 |
| 11.5 | Nhãn | "Ứng dụng đặt riêng" · "N ứng dụng" · "Mở trang tenant" · "Nới lỏng an toàn" | 10.1.2, 10.4.1 |
| 11.6 | Hệ thống từ chối vì giá trị đã đổi ngoài portal | "Không phê duyệt được: giá trị đang hiệu lực của <thông số> đã đổi ngoài portal (từ <Hiện tại> thành <đang hiệu lực>). Đề nghị đã chuyển Bị từ chối." | 10.4.9 |

Câu kế thừa: PRD-F lát 1 B11.1–B11.4, B11.15; PRD-F lát 2 B11.2, B11.5; PRD-B B11.31; PRD-C B11.5, B11.7.

### B12. Từ dùng trong tài liệu

| Từ | Nghĩa |
|---|---|
| Thông số hệ thống | Giá trị vận hành áp cho mọi app, có thể đặt riêng theo app |
| Nới lỏng an toàn | Thay đổi làm giảm mức kiểm soát (bảng Quy tắc 4) |

### B13. Persona và dữ liệu mẫu

Như PRD-F; PERSONA `[ĐỐI CHIẾU]`.

### B14. Industry Lens

| Trường | Nội dung |
|---|---|
| Lĩnh vực | Nền tảng định danh dùng chung |
| Quy định | Luật 91/2025/QH15, NĐ 356/2025/NĐ-CP `unverified-current-source` |
| Thực hành tốt | Thay đổi thông số xác thực qua maker-checker |
| Rủi ro ngành | Nới lỏng OTP làm tăng rủi ro chiếm tài khoản |
| Câu hỏi Legal/DPO | Không có câu riêng |

### B15. Rủi ro, Open Risks, Câu hỏi mở

| # | Nội dung | Mức | Đích |
|---|---|---|---|
| 1 | Quyết định 1 có thể sai nếu đường DBA là chủ ý | Cao | C1.1; PA2 lùi |
| 2 | Thông số không áp lúc chạy | TB | C3.1, chặn sprint |
| 3 | Số nền KPI chưa có | TB | PO OneID |

### B16. Mã hiện có bị chạm (theo ảnh chụp, chưa đối chiếu repo)

| Mã | Chạm thế nào | Ngày |
|---|---|---|
| BR-014 | Duyệt hai người cho thông số | 14/11 |
| BR-012, BR-013 (tương ứng BRD-BR-012 theo kiến thức nền) | Ngưỡng OTP là tham số vận hành | 14/11 |
| SCREEN của trang | `[ĐỐI CHIẾU]` | — |

## C. Việc phải làm ở công ty

### C1. Cần đối chiếu effective truth

| # | Điều gói giả định | Theo ảnh chụp ngày | Kiểm ở đâu | Nếu khác thì ảnh hưởng |
|---|---|---|---|---|
| 1 | Thông số đổi qua đề nghị trên portal, không qua DBA | 28/11 | Repo, tech lead | Quyết định 1; PA2 |
| 2 | Khoảng cho phép của 17 thông số; dạng đầu số | 28/11 (không ghi) | Repo | Quy tắc 3 |
| 3 | Loại "Tham số theo app" là đề nghị cấu hình tenant | 28/11 | Repo | Quy tắc 5 |
| 4 | Dòng cũ của tab Nhật ký thay đổi đủ cột | 28/11 | Repo | Quy tắc 6 |
| 5 | Vai trò của trang | 27/11 | Repo | B6.4 |
| 6 | Ảnh hưởng chéo: PRD-C Quy tắc 1 thay dòng loại Thông số hệ thống | 04/12 (Lab) | Gói PRD-C | Quy tắc 5 |
| 7 | Giá trị đặt riêng theo app của thông số OTP, mật khẩu, IDRS, phiên sửa ở đâu (PRD-B v1.5 chỉ có ba giá trị UD-09) | 28/11 | Repo, QC | Quy tắc 2, quyết định 2; ảnh hưởng chéo PRD-B |

### C2. Ký hiệu cần thay

Không dùng ký hiệu tenant. Người, giá trị, khoảng, đầu số ở B10 là giả.

### C3. Câu hỏi chỉ trả lời được ở công ty

| # | Câu hỏi | Hỏi ai | Chặn gì |
|---|---|---|---|
| 1 | Thông số nào áp lúc chạy | Tech lead | Chặn sprint |
| 2 | Tần suất phải đổi thông số gấp | Người vận hành | Không chặn |
| 3 | Giá trị đặt riêng theo app của thông số hệ thống hiện sửa ở đâu, ai sửa | Product, tech lead | Không chặn lát này (chỉ xem) |

### C4. Bước tiếp theo ở công ty

1. Đối chiếu C1.1 trước tiên. 2. Phần A → Discovery summary. 3. Phần B → solution brief. 4. Bước 4–6.

## Tự kiểm trước khi chốt ở Lab

- [x] Không URL nội bộ, tên thật, số Jira, email
- [x] Không mã mới
- [x] Phần A đủ
- [x] KPI có công thức
- [x] Mỗi Must có Happy và Error
- [x] A5 (MVP v12 Đạt, chờ anh duyệt)
- [x] Không "chờ SA"
- [x] Tự đứng được

## Nguồn

- Quét portal QC 28/11/2026 mục 4.1, 5, 6
- Gói PRD-F lát 1 v1.1, lát 2 v1.0; PRD-C v1.4; PRD-B v1.5
- Phiếu Jarvis 03 PRD-G

## Nhật ký

| Ngày | Phiên bản | Thay đổi |
|---|---|---|
| 04/12/2026 | v1.1 | Bản chốt từ nháp v0.4 (A5 MVP v12); thay v1.0 |
| 04/12/2026 | v0.4 | A5 theo nghiệm thu MVP v12 (Đạt); email giả đổi thành x.demo@example.com; không đổi quy tắc, không chấm lại. Bản chốt v1.1 |
| 04/12/2026 | v0.3 | Chấm vòng 2 ĐẠT 90/100; sửa lỗi S2 (B11.2 thêm câu khi xoá hết đầu số). Tạo bản chốt v1.0 |
| 04/12/2026 | v0.2 | Sửa theo chấm vòng 1 Happy Hogan (70/100, 4 lỗi): lúc Phê duyệt kiểm giá trị hiệu lực còn bằng Hiện tại, khác thì Bị từ chối bởi Hệ thống, B11.6 (R1); nơi sửa giá trị đặt riêng `[CHƯA CÓ]`, C1.7, C3.3, ảnh hưởng chéo PRD-B (N1); giữ lý do ở cột Cập nhật lần cuối và Lịch sử (N2); thêm kịch bản giảm là nới lỏng, đầu số xoá, trùng, xoá hết, lẫn dòng, Mở đề nghị, thông số không áp lúc chạy (K1) |
| 04/12/2026 | v0.1 | Vision viết theo phiếu Jarvis 03 PRD-G (lát 2 song song lát 1) |
