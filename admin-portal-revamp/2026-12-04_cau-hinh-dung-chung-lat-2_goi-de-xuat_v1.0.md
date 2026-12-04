---
doc_type: goi-de-xuat-lab
template_version: v0.1 (27/11/2026)
chu_de: "PRD-F lát 2 Cấu hình dùng chung: Đăng nhập AuthOM, Đăng nhập & phiên — OneID Admin Portal revamp"
phien_ban: v1.0
ngay: 2026-12-04
nguoi_chot: Hoàng Hải
trang_thai: "Đã chốt ở Lab theo POC (Jarvis, phiếu 07), chờ anh xác nhận"
anh_chup_nguon: "quét QC 28/11/2026 mục 3.3, 3.4, 5, 6 (01-feature-inventory/admin-portal_quet-qc_28-11-2026.md); inventory v1 UD-09, UD-10 (UI QC 27/11/2026); TRANG-THAI.md mục 5, 8 (đọc 04/12/2026); gói đã chốt ở Lab PRD-F lát 1 v1.0, PRD-B v1.5, PRD-C v1.4; kiến thức nền v0.3-lab"
dich_o_cong_ty: "OneID-phase0/<thư mục Admin portal revamp>/ → Discovery summary (phần A) + solution brief v0.2 (phần B)"
nguyen_mau: "chưa có"
---

# Gói đề xuất — Cấu hình dùng chung, lát 2: Đăng nhập AuthOM, Đăng nhập & phiên (PRD-F lát 2)

## 0. Tóm tắt (đọc trong 1 phút)

> **Chờ anh xác nhận.** Gói dựa trên khung của lát 1 (bản chốt v1.0, Jarvis cho đi theo POC, chưa có lời anh). Quyết định riêng của lát 2 (A4) đều là Vision đề xuất theo POC. Nếu anh không xác nhận khung lát 1, gói này phải viết lại.

- **Vấn đề:** hai trang cấu hình đăng nhập dùng chung đổi giá trị ảnh hưởng mọi app: hạn token, giới hạn làm mới, timeout gọi AuthOM, công tắc VNeID, secret của client OneID cấp cho AuthOM. Công tắc đã qua duyệt (lịch sử toàn "Đã duyệt"). Nhưng chưa rõ các ô số đi đường nào, và chưa thấy cách gom thay đổi (quét QC 28/11 mục 3.3, 3.4; câu hỏi xuyên gói 14).
- **Giải pháp:** áp khung lát 1 cho hai trang.
  - Nhãn "Qua duyệt hai người"; ô nào chỉ đổi được qua kỹ thuật thì ghi ngay dưới ô.
  - Một giỏ "Đăng nhập và phiên" cho cả trang Đăng nhập & phiên; một giỏ "Client AuthOM" cho thông tin chung của mỗi connection.
  - Xoay secret là đề nghị riêng, có **thi hành** (đẩy secret sang AuthOM), Rủi ro cao.
  - Thay đổi nới lỏng an toàn (tắt công tắc, tăng hạn token, tăng cửa sổ DPoP, tăng giới hạn) là Rủi ro cao.
  - Hộp duyệt cho biết **ứng dụng đặt riêng** giữ giá trị riêng, không bị ảnh hưởng.
- **KPI chính:** 100% thay đổi đã áp ở hai trang có người duyệt khác người gửi. Chưa đo được.
- **Đối chiếu lớn nhất ở công ty:** ô số có sửa được lúc chạy không, hay cần khởi động lại; loại đề nghị thật của các ô số; secret cũ còn hiệu lực bao lâu sau khi xoay.

### Bảng ảnh hưởng S1–S14 và khung lát 1

| Mục | Ảnh hưởng | Ghi chú |
|---|---|---|
| PRD-F lát 1 Quy tắc 1 (nhãn cơ chế) | Kế thừa, mở rộng | Gắn nhãn cho hai trang; thêm nhãn mức ô "Đổi qua đội kỹ thuật" (Quy tắc 2) |
| PRD-F lát 1 Quy tắc 2–4 (giỏ, đề nghị mở, gửi) | Kế thừa | Thêm loại "Đăng nhập và phiên", "Client AuthOM" |
| PRD-F lát 1 Quy tắc 7 (lịch sử), 10 (lỗi) | Kế thừa | — |
| S1 Duyệt hai người | Kế thừa (câu chữ theo lát 1 quyết định 11) | Hai trang mang nhãn "Qua duyệt hai người" |
| S2 Một đề nghị mở | Mở rộng | Client AuthOM, Secret client AuthOM: tối đa 1 đề nghị mở **mỗi loại × mỗi connection** (quyết định 4) |
| S4 Thẻ loại | Mở rộng | Ba dòng thẻ (Quy tắc 6) |
| S5 Lý do | Kế thừa | — |
| S6 Giỏ | Kế thừa | Theo lát 1 |
| S9 Hộp chung | Kế thừa | Khối đặc thù "Ứng dụng đặt riêng", "Kết nối bị ảnh hưởng" |
| S10 Nhật ký | Mở rộng | Sự kiện thi hành của Xoay secret theo PRD-C Quy tắc 11 |
| S12 Hướng thiết kế | Kế thừa | Giữ tên biến môi trường và khoảng giá trị ở dòng phụ |
| S3, S7, S8, S11, S13, S14 | Không áp hoặc kế thừa nguyên | — |
| PRD-B Quy tắc 17 (UD-10) | Giữ ranh giới | Đăng ký client OIDC vẫn ở trang tenant; thẻ Application trên AuthOM chỉ xem, liên kết "Quản lý ở Đăng nhập AuthOM" mở trang của gói này |
| PRD-B UD-09 (Token & phiên theo app) | Giữ ranh giới | Giá trị đặt riêng theo app vẫn sửa ở trang tenant; trang này chỉ hiện số app đặt riêng |

## A. Khám phá

### A1. Vấn đề

| Ai | Khi nào | Mất gì | Bằng chứng (ảnh chụp 28/11/2026) |
|---|---|---|---|
| Người vận hành kỹ thuật | Đổi hạn token, giới hạn làm mới, timeout | Không biết ô số có qua duyệt không, thuộc loại đề nghị nào | Quét QC mục 3.4; câu xuyên gói 14 |
| Người duyệt | Duyệt tắt "Chỉ nhận token AuthOM cấp riêng cho OneID" hoặc tắt VNeID | Không thấy tác động (bao nhiêu app, mức đảm bảo nào bị ảnh hưởng) | Lịch sử chỉ có tên thay đổi và trạng thái (quét QC mục 3.4) |
| Người vận hành | Đổi giá trị chung khi có app đặt riêng | Không biết app nào giữ giá trị riêng | Nhãn "1 ứng dụng đặt riêng" (quét QC mục 3.4); UD-09 có giá trị theo app (inventory v1) |
| Người vận hành | Xoay secret client AuthOM | Không biết secret mới tới AuthOM lúc nào, lỗi thì sao | Lịch sử có "Cấp / xoay secret client AuthOM" (quét QC mục 3.3); không thấy bước thi hành |

- **Vấn đề gốc:** như lát 1. Riêng miền đăng nhập, người duyệt không thấy tác động an toàn của thay đổi, và thao tác có bước thi hành ở hệ thống ngoài (AuthOM) không có trạng thái thi hành.

### A2. Phương án

| # | Phương án | Ưu | Nhược | Chọn / Loại |
|---|---|---|---|---|
| 1 | Áp khung lát 1; một giỏ cho trang Đăng nhập & phiên; Xoay secret là đề nghị riêng có thi hành; Rủi ro theo hướng thay đổi (nới lỏng là Cao) | Dùng lại khung đã qua chấm; người duyệt thấy tác động | Rủi ro theo hướng cần định nghĩa từng ô | **Chọn** (quyết định 1–3) |
| 2 | Mỗi tab của Đăng nhập & phiên một loại đề nghị và một giỏ | Đề nghị nhỏ, dễ duyệt | Bốn giỏ trên một trang; đổi token và giới hạn cùng lúc phải gửi hai đề nghị | Loại: một trang một miền, quy mô đổi nhỏ |
| 3 | Mọi thay đổi ở hai trang là Rủi ro cao | Đơn giản | Mọi đổi timeout cũng qua hộp xác nhận; duyệt lướt | Loại |

### A3. Checklist và phản biện

| Mục | Kết quả | Ghi chú |
|---|---|---|
| Dữ liệu cá nhân nào bị đụng | Pass | Không có dữ liệu khách trên hai trang. Secret không bao giờ hiện đầy đủ (chỉ mã rút gọn, Quy tắc 5) |
| Consent ở đâu, theo mục đích nào | Pass | Không đổi consent. Purpose của Đăng nhập SSO thuộc lát 1 |
| Khách rút lại thế nào | Pass | Không đổi |
| Chuyển giữa pháp nhân | Pass | Không đổi |
| Phụ thuộc hệ thống và khi nó lỗi | Có điều kiện | AuthOM: Xoay secret thi hành lỗi thì giữ secret cũ, Thi hành lỗi, Thử lại (Quy tắc 5). VNeID: công tắc tắt thì khách không xác thực VNeID được; Rủi ro cao kèm câu tác động. Vault: secret VNeID chỉ xem |
| Lộ tài khoản ở app khác | Pass | Không hiện dữ liệu khách |
| KPI | Có, chưa đo được | B3 |

| Góc | Rủi ro | Cách giảm | Kiểm chứng rẻ nhất |
|---|---|---|---|
| Người vận hành | Đổi timeout khi sự cố phải chờ duyệt | Giảm timeout, giảm hạn là Rủi ro thường, Phê duyệt trên dòng | Hỏi tần suất sự cố cần đổi gấp (C3.3) |
| Kỹ thuật | Ô gắn biến môi trường có thể cần khởi động lại | Ô nào không áp lúc chạy được thì ghi "Đổi qua đội kỹ thuật" (Quy tắc 2) | Tech lead (C3.1) |
| Pháp lý | Tắt VNeID ảnh hưởng app bắt buộc CCCD (BRD-BR-007) | Rủi ro cao, câu tác động | — |
| Vận hành | Secret cũ hết hiệu lực trước khi AuthOM nhận secret mới | Thi hành có trạng thái; secret cũ giữ tới khi Đã áp dụng `[ĐỐI CHIẾU]` | Tech lead (C3.2) |
| Chi phí và thời gian | Hai trang, nhiều ô | Dùng lại khung lát 1 | Ước lượng 2 phiên gồm nguyên mẫu (em suy luận) |

**Kết luận: Khả thi có điều kiện.** Điều kiện: anh xác nhận khung lát 1; C3.1, C3.2 có câu trả lời trước khi chốt brief ở công ty.

### A4. Quyết định ở Lab

Kế thừa quyết định lát 1 (A4 của gói lát 1 v1.0), đặc biệt quyết định 3 (ô số qua duyệt, `[ĐỐI CHIẾU]`), 4, 5, 11, 12. Quyết định riêng của lát 2 dưới đây **chờ anh xác nhận**; người chốt ghi từng dòng.

| # | Ngày | Quyết định | Người chốt | Lý do |
|---|---|---|---|---|
| 1 | 04/12/2026 | Một loại "Đăng nhập và phiên" và một giỏ cho cả trang Đăng nhập & phiên (bốn tab sửa được) | Vision đề xuất theo POC | Một trang một miền; A2 phương án 2 loại |
| 2 | 04/12/2026 | Rủi ro theo hướng thay đổi: đề nghị là Cao khi có ít nhất một dòng nới lỏng (bảng Quy tắc 4); còn lại Thường | Vision đề xuất theo POC | Người duyệt chú ý đúng chỗ; giảm duyệt lướt |
| 3 | 04/12/2026 | Xoay secret client AuthOM là đề nghị riêng, không qua giỏ, có thi hành (đẩy secret sang AuthOM), luôn Rủi ro cao | Vision đề xuất theo POC | Thao tác một bước có tác động ngoài hệ thống; cùng mẫu thi hành PRD-C Quy tắc 11 |
| 4 | 04/12/2026 | Client AuthOM, Secret client AuthOM: tối đa 1 đề nghị mở mỗi loại × mỗi connection | Vision đề xuất theo POC | Nhiều connection không chặn nhau; hiện có 1 connection |
| 5 | 04/12/2026 | "OneID trên AuthOM" (khai application cho từng app) giữ hiện trạng ở lát này, chờ đối chiếu theo tenant hay dùng chung | Vision đề xuất theo POC | PRD-C Quy tắc 1 để `[ĐỐI CHIẾU]`; Lab không thấy luồng khai |
| 6 | 04/12/2026 | Ô chỉ xem (URL callback VNeID, secret VNeID ở Vault) và ô không áp lúc chạy được ghi "Đổi qua đội kỹ thuật" ngay dưới ô | Vision đề xuất theo POC | Nhãn trang không đủ cho trang có ô hỗn hợp |
| 7 | 04/12/2026 | "Thử lại thi hành" Xoay secret: mọi người có vai trò Cấu hình hệ thống bấm được, kể cả người gửi (giới hạn 3 lần lấy từ PRD-C Quy tắc 11, không thuộc quyết định này) | Jarvis quyết theo POC, chọn (a) (phiếu Jarvis 10, lỗi C2) | Thử lại không đổi nội dung đã duyệt; tránh kẹt khi người duyệt vắng; cùng mẫu theo vai trò của PRD-C Quy tắc 11 |
| 8 | 04/12/2026 | Đề nghị Xoay secret Thi hành lỗi có lối ra: gửi đề nghị xoay mới cho cùng connection, đề nghị cũ chuyển "Đã thay thế" | Vision đề xuất theo POC | Cùng mẫu PRD-C quyết định 20; không để đề nghị nằm mãi ở Thi hành lỗi |

### A5. Nguyên mẫu đã chứng minh gì

Chưa có nguyên mẫu.

## B. Nháp gần solution brief (khung v0.2)

### B1. Executive Summary

Đưa hai trang cấu hình đăng nhập dùng chung vào khung thay đổi chung của lát 1. Mọi ô sửa được đi qua giỏ và duyệt hai người. Người duyệt thấy thay đổi nào nới lỏng an toàn và app nào giữ giá trị riêng. Xoay secret client AuthOM có trạng thái thi hành và thử lại khi AuthOM lỗi.

### B2. Problem Statement

Trang Đăng nhập & phiên và Đăng nhập AuthOM giữ các giá trị ảnh hưởng đăng nhập của mọi app: hạn token, giới hạn làm mới, timeout gọi AuthOM, công tắc VNeID, secret client AuthOM. Công tắc đã qua duyệt, nhưng ô số chưa rõ đường thay đổi. Người duyệt không thấy tác động an toàn. Xoay secret không có trạng thái thi hành (quét QC 28/11/2026 mục 3.3, 3.4).

### B3. Goals & Success Metrics

| Chỉ số | Loại | Cách tính | Nguồn | Baseline | Target | Mốc | Người đo | Đã đo được chưa |
|---|---|---|---|---|---|---|---|---|
| Thay đổi đã áp có người duyệt khác người gửi | Chính | Số thay đổi đã áp ở hai trang có đề nghị Đã duyệt, người duyệt khác người gửi ÷ tổng số thay đổi đã áp ở hai trang | Nhật ký hệ thống | `[CHƯA CÓ]` (ô số chưa rõ đường) | 100% | 4 tuần sau ra mắt | PO OneID | Chưa |
| Xoay secret thành công lần đầu | Guardrail | Đề nghị Xoay secret Đã áp dụng không qua Thi hành lỗi ÷ đề nghị Xoay secret Đã duyệt | Hàng chờ | `[CHƯA CÓ]` | ≥ 95% `[GIẢ ĐỊNH]` | 3 tháng | PO OneID | Chưa |
| SSO p95 | Guardrail | Theo cây KPI OneID (SSO ≤ 3 giây p95) | Giám sát hệ thống | `[CHƯA CÓ]` | Không tăng sau thay đổi timeout | Mỗi thay đổi | Tech lead | Chưa |

Số nền chưa có: B15 dòng 3.

### B4. Business & Process Flows

```mermaid
flowchart TD
  A[Đăng nhập & phiên: sửa ô số hoặc công tắc] --> B[Giỏ Đăng nhập và phiên]
  B --> C[Hộp gửi: Trường · Hiện tại · Mới<br/>dòng nới lỏng gắn nhãn]
  C --> D{Có dòng nới lỏng?}
  D -->|Có| E[Đề nghị Rủi ro cao]
  D -->|Không| F[Đề nghị Thường]
  E --> G[Phê duyệt qua hộp xác nhận]
  F --> H[Phê duyệt trên dòng]
  G --> I[Áp dụng]
  H --> I
  J[Đăng nhập AuthOM: Xoay secret] --> K[Đề nghị Secret client AuthOM<br/>Rủi ro cao]
  K --> L[Phê duyệt] --> M[Đang thi hành: đẩy secret sang AuthOM]
  M -->|Thành công| N[Đã áp dụng: mã rút gọn mới]
  M -->|AuthOM từ chối| O[Thi hành lỗi: secret cũ còn dùng<br/>Thử lại tối đa 3]
  M -->|Hết thời gian chờ| O2[Thi hành lỗi: chưa biết kết quả<br/>Thử lại gửi lại cùng secret]
  O --> M
  O2 --> M
  O2 -->|Phản hồi muộn thành công| N
  O --> P[Đề nghị xoay mới → Đã thay thế]
  O2 --> P
```

**Vòng đời:** theo lát 1 B4 (gồm Bị trả lại hết hạn 7 ngày). Secret client AuthOM thêm trạng thái thi hành theo PRD-C Quy tắc 2, 11: Đang thi hành · Đã áp dụng · Thi hành lỗi · Đã thay thế. Chuyển: Đã duyệt → Đang thi hành; Đang thi hành → Đã áp dụng | Thi hành lỗi; Thi hành lỗi → Đang thi hành (Thử lại, tối đa 3) | Đã áp dụng (phản hồi muộn) | Đã thay thế (đề nghị xoay mới). Chuyển bị cấm: Thi hành lỗi không quay lại Chờ duyệt; Đã áp dụng, Đã thay thế là trạng thái cuối. Không có Trả lại.

### B5. Product Scope

| # | Tính năng | MoSCoW | Quy tắc | Kịch bản |
|---|---|---|---|---|
| 1 | Nhãn cơ chế hai trang; nhãn mức ô "Đổi qua đội kỹ thuật" | Must | 1, 2 | B10.1 |
| 2 | Đăng nhập & phiên: bốn tab sửa vào một giỏ, kiểm khoảng giá trị | Must | 3 | B10.2 |
| 3 | Rủi ro theo hướng thay đổi, câu tác động | Must | 4 | B10.3 |
| 4 | Khối "Ứng dụng đặt riêng" | Must | 4 | B10.3 |
| 5 | Đăng nhập AuthOM: sửa thông tin chung connection qua giỏ | Must | 5 | B10.4 |
| 6 | Xoay secret: đề nghị riêng, thi hành, thử lại | Must | 5 | B10.5 |
| 7 | Thẻ loại | Must | 6 | B10.3, B10.4, B10.5 |
| 8 | Lịch sử một mẫu ở hai trang | Must | 7 | B10.6 |
| 9 | Chuyển đổi lúc ra mắt | Must | 8 | B10.7 |

**Ngoài phạm vi:**
- Khai application cho từng app ("OneID trên AuthOM") `[scheduled sau đối chiếu ở công ty]` (quyết định 5).
- Thêm connection OIDC mới `[scheduled sau đối chiếu ở công ty]`.
- Giá trị đặt riêng theo app `[rejected]` ở trang này: thuộc trang tenant (PRD-B, UD-09).
- Xoay secret VNeID `[rejected]` trên portal: secret đặt ở Vault (quét QC mục 3.4).
- Xoay khoá định danh `[scheduled PRD-F lát 3]`.

### B6. Assumptions & Constraints

**Giả định:** mọi ô số sửa được lúc chạy, trừ ô backend báo không `[ĐỐI CHIẾU]` (C1.1); secret cũ còn hiệu lực tới khi secret mới Đã áp dụng `[ĐỐI CHIẾU]` (C1.4); giới hạn "mỗi khách tại một ứng dụng" có khoảng 1–1000 lần/phút như khoá thiết bị `[GIẢ ĐỊNH]` (ảnh chụp không ghi).

**Ràng buộc kế thừa:** gói lát 1 Quy tắc 1–4, 7, 10; PRD-B Quy tắc 6, 15; PRD-C Quy tắc 1–9b, 11.

**Quy tắc 1 — Nhãn cơ chế cho hai trang**
- Đăng nhập AuthOM và Đăng nhập & phiên mang nhãn "Qua duyệt hai người" (lát 1 Quy tắc 1, câu lát 1 B11.1).
- Tab Tổng quan của Đăng nhập AuthOM chỉ xem `[ĐỐI CHIẾU]` (C1.10: khối "Cần chú ý" có thể dẫn tới thao tác khai application mà Lab chưa thấy); các dòng giới hạn token giữ liên kết "Xem ở Đăng nhập & phiên".
- Nguồn gốc: lát 1 quyết định 3; quét QC mục 3.3, 3.4. Kịch bản: B10.1.1, B10.1.2.

**Quy tắc 2 — Nhãn mức ô "Đổi qua đội kỹ thuật"**
- Ô chỉ xem hiện giá trị, không có điều khiển sửa, và dòng phụ "Đổi qua đội kỹ thuật" (B11.2): URL callback VNeID; "Client secret đặt ở Vault, không sửa trên portal".
- Ô backend xác nhận không áp lúc chạy được: cũng chuyển thành ô chỉ xem như trên `[ĐỐI CHIẾU]` danh sách (C1.1). Lab chưa biết ô nào; nguyên mẫu dựng mọi ô số sửa được.
- Nguồn gốc: quyết định 6. Kịch bản: B10.1.3.

**Quy tắc 3 — Đăng nhập & phiên: bốn tab vào một giỏ**
- Tab: Token & phiên · Giới hạn làm mới · Gọi AuthOM · VNeID · Lịch sử. Mọi ô sửa được ở bốn tab đầu vào **một giỏ** loại "Đăng nhập và phiên" (quyết định 1), theo lát 1 Quy tắc 2–4.
- Ô số: dưới nhãn có tên biến môi trường và khoảng cho phép (giữ hiện trạng, quét QC Q7). Kiểm lúc thêm vào giỏ: số nguyên trong khoảng (bảng dưới). Sai thì không vào giỏ, câu B11.3.

| Tab | Ô | Khoảng (ảnh chụp 28/11) |
|---|---|---|
| Token & phiên | Hạn access token khi OneID tự cấp | 5–60 phút |
| Token & phiên | Hạn lượt đăng nhập chờ "Bổ sung thông tin" | 5–120 phút |
| Token & phiên | Cửa sổ proof DPoP | 30–300 giây |
| Token & phiên | Trang VNeID dự phòng trên web | Công tắc Bật/Tắt `[ĐỐI CHIẾU]` kiểu ô |
| Giới hạn làm mới | Mỗi khách tại một ứng dụng | 1–1000 lần/phút `[GIẢ ĐỊNH]` |
| Giới hạn làm mới | Mỗi khoá thiết bị | 1–1000 lần/phút |
| Giới hạn làm mới | Mỗi IP | 1–10000 lần/phút |
| Gọi AuthOM | Timeout /authorize, đổi mã, thu hồi, JWKS (4 ô) | 500–5000 ms |
| Gọi AuthOM | Timeout làm mới token | 1000–10000 ms |
| Gọi AuthOM | Timeout callback connection OIDC | 1000–5000 ms |
| Gọi AuthOM | Chỉ nhận token AuthOM cấp riêng cho OneID | Công tắc Bật/Tắt |
| VNeID | Bật xác thực VNeID | Công tắc Bật/Tắt |
| `[ĐỐI CHIẾU]` tab | Tin cậy khóa app chia sẻ khi thiết lập OneID | Công tắc Bật/Tắt. Có trong lịch sử của trang (quét QC mục 3.4), không thấy trên các tab; **em suy luận** là công tắc dùng chung, nguyên mẫu đặt ở tab Token & phiên (C1.6) |

- Đề nghị mở: tối đa 1 đề nghị "Đăng nhập và phiên" mở trên toàn hệ thống (lát 1 Quy tắc 3).
- Lúc gửi: kiểm lại khoảng trên cả tập (giá trị trong giỏ). Không có kiểm ngoài.
- Lúc Phê duyệt: kiểm lại khoảng; ngoài khoảng (khoảng đổi ngoài portal) thì Bị từ chối bởi "Hệ thống", lát 1 B11.15 `[ĐỐI CHIẾU]`.
- Nguồn gốc: quyết định 1; lát 1 quyết định 3; quét QC mục 3.4. Kịch bản: B10.2.

**Quy tắc 4 — Rủi ro theo hướng thay đổi và khối đặc thù**
- Dòng **nới lỏng** (gắn nhãn "Nới lỏng an toàn" trong hộp gửi và hộp duyệt):

| Ô | Nới lỏng khi |
|---|---|
| Hạn access token, hạn lượt chờ Bổ sung thông tin, cửa sổ DPoP | Mới lớn hơn Hiện tại |
| Ba giới hạn làm mới | Mới lớn hơn Hiện tại |
| Chỉ nhận token AuthOM cấp riêng cho OneID | Bật → Tắt |
| Bật xác thực VNeID | Bật → Tắt |
| Tin cậy khóa app chia sẻ khi thiết lập OneID | Tắt → Bật (em suy luận: tin thêm khoá do app chia sẻ là nới lỏng) `[ĐỐI CHIẾU]` |
| Trang VNeID dự phòng trên web | Không xếp nới lỏng `[ĐỐI CHIẾU]` |
| Timeout | Không xếp nới lỏng |

- Đề nghị có ít nhất một dòng nới lỏng là **Rủi ro cao**: Phê duyệt qua hộp xác nhận (PRD-C Quy tắc 7), câu tác động B11.4. Không có thì Rủi ro thường.
- Khối "Ứng dụng đặt riêng": với mỗi dòng thuộc ba ô app đặt riêng được theo UD-09 (Hạn access token; Hạn lượt chờ "Bổ sung thông tin"; Số lần làm mới token — **em suy luận** ứng với "Giới hạn làm mới mỗi khách tại một ứng dụng", `[ĐỐI CHIẾU]` C1.9), liệt kê app đặt riêng và giá trị của app đó; câu B11.5. App đặt riêng không bị đổi. Ảnh chụp 28/11 có "1 ứng dụng đặt riêng" ở Hạn access token.
- Đề nghị có cả dòng nới lỏng và dòng thường: Rủi ro cao; chỉ dòng nới lỏng mang nhãn; câu tác động B11.4 chỉ liệt kê dòng nới lỏng.
- Dòng tắt VNeID thêm câu tác động B11.6.
- Nguồn gốc: quyết định 2; nhãn "1 ứng dụng đặt riêng" (quét QC mục 3.4); UD-09. Kịch bản: B10.3.

**Quy tắc 5 — Đăng nhập AuthOM**
- Tab: Tổng quan (chỉ xem) · Connection OIDC · Lịch sử.
- Connection OIDC, mỗi connection một dòng: Client OneID cấp cho AuthOM · Secret (mã rút gọn, ngày cấp) · Ứng dụng · Trạng thái · Mở.
- **Thông tin chung connection:** "Mở" → "Sửa" mở hộp sửa, giá trị vào giỏ "Client AuthOM" của connection đó (quyết định 4); theo lát 1 Quy tắc 2–4. Rủi ro thường. Trường cụ thể của thông tin chung `[ĐỐI CHIẾU]` (C1.3); nguyên mẫu dựng hai trường giả: "Tên hiển thị" (bắt buộc, ≤ 100 ký tự) và "Ghi chú vận hành" (không bắt buộc, ≤ 500 ký tự) `[GIẢ ĐỊNH]`. Sai thì không vào giỏ, câu B11.12. Đích "Mở lại để sửa" ở Quy tắc 6.
- **Em suy luận** cách nối ba kiểu thay đổi trong lịch sử với ba loại ở hàng chờ: "Thông tin chung của connection" → Client AuthOM; "Cấp / xoay secret client AuthOM" → Secret client AuthOM; "Client AuthOM (OIDC connection)" là tạo connection mới, ngoài phạm vi (B5); loại "OneID trên AuthOM" là khai application cho từng app (quyết định 5). Nguồn không nối các kiểu này; `[ĐỐI CHIẾU]` C1.2.
- **Xoay secret** (quyết định 3):
  - Nút "Xoay secret" trên dòng connection mở hộp: tên connection, mã rút gọn secret hiện tại, ngày cấp, ô Lý do bắt buộc ≤ 300, nút "Gửi đề nghị".
  - Gửi tạo đề nghị "Secret client AuthOM", Rủi ro cao; không qua giỏ.
  - Connection có đề nghị Xoay secret **chưa xong** (Chờ duyệt, Đang thi hành): nút "Xoay secret" tắt, tooltip B11.7. Chặn cả Đang thi hành để không có hai lượt đẩy secret chồng nhau.
  - Connection có đề nghị Xoay secret **Thi hành lỗi**: nút "Xoay secret" bật; hộp ghi thêm câu B11.13. Gửi đề nghị mới thì đề nghị cũ chuyển "Đã thay thế", hết nút Thử lại; lịch sử đề nghị cũ thêm sự kiện "Thay thế" (quyết định 8). Đề nghị mới bị Từ chối hoặc Rút thì đề nghị cũ vẫn Đã thay thế.
  - Phê duyệt (qua hộp xác nhận, câu tác động B11.8): Đang thi hành. Hệ thống cấp secret mới và đẩy sang AuthOM.
  - Thành công: Đã áp dụng; dòng connection hiện mã rút gọn và ngày cấp mới. Secret đầy đủ **không hiện** ở bất kỳ đâu trên portal.
  - **AuthOM trả lỗi rõ** (từ chối secret mới): Thi hành lỗi; secret cũ còn hiệu lực `[ĐỐI CHIẾU]`; câu PRD-C B11.15 với lý do B11.9.
  - **Hết thời gian chờ, chưa biết kết quả** (quá 2 phút không phản hồi, B9): Thi hành lỗi với lý do B11.14; **không** khẳng định secret cũ còn dùng được.
  - Phản hồi thành công tới muộn (sau khi đã Thi hành lỗi do hết thời gian chờ): đề nghị chuyển Đã áp dụng; lịch sử ghi "Đã áp dụng" kèm thời điểm phản hồi; nút Thử lại biến mất. Phản hồi tới muộn cho đề nghị đã Đã thay thế: bỏ qua, ghi vào nhật ký hệ thống `[ĐỐI CHIẾU]`.
  - "Thử lại thi hành" (quyết định 7): mọi người có vai trò Cấu hình hệ thống bấm được, kể cả người gửi, không cần là người duyệt. Thử lại **gửi lại cùng secret mới** đã cấp ở lần đầu, không cấp secret khác; yêu cầu AuthOM nhận lại cùng secret an toàn (không lỗi khi đã nhận) `[ĐỐI CHIẾU]` C3.2. Tối đa 3 lần (PRD-C Quy tắc 11); lần thứ 3 không thành thì nút Thử lại tắt, câu B11.15; lối ra là gửi đề nghị xoay mới (quyết định 8). Thử lại chỉ nhận khi đang Thi hành lỗi; bấm trùng thì PRD-C B11.13.
  - Gửi đề nghị không ghi được, hết phiên: như lát 1 Quy tắc 4, 10.
- Nguồn gốc: quyết định 3, 4, 7, 8; quét QC mục 3.3; PRD-C Quy tắc 11, quyết định 20. Kịch bản: B10.4, B10.5.

**Quy tắc 6 — Thẻ loại** (thêm ba dòng vào bảng thẻ PRD-C Quy tắc 1, nhóm Cấu hình dùng chung)

| Cột | Đăng nhập và phiên | Client AuthOM | Secret client AuthOM |
|---|---|---|---|
| Đối tượng | "Đăng nhập & phiên" | "<tên connection>" | "<tên connection>" |
| Gửi · Duyệt | Cấu hình hệ thống · Cấu hình hệ thống, khác người gửi `[ĐỐI CHIẾU]` | Như bên trái | Như bên trái |
| Thao tác người duyệt | Phê duyệt · Trả lại · Từ chối | Như bên trái | Phê duyệt · Từ chối (không Trả lại: không có gì để sửa) |
| Thao tác người gửi | Rút; Mở lại để sửa (lát 1 Quy tắc 3) | Như bên trái | Rút (khi Chờ duyệt) |
| Thử lại thi hành | — | — | Mọi Cấu hình hệ thống, tối đa 3 lần (quyết định 7) |
| Rủi ro | Cao khi có dòng nới lỏng; còn lại Thường | Thường | **Cao** |
| Hạn | 7 ngày `[ĐỐI CHIẾU]`; Bị trả lại 7 ngày | Như bên trái | 7 ngày `[ĐỐI CHIẾU]` |
| 1 đề nghị mở | Có, toàn hệ thống | Có, mỗi connection | Có, mỗi connection; tính cả Đang thi hành; Thi hành lỗi không chặn mà bị thay thế (Quy tắc 5) |
| Thi hành | Không | Không | **Có** (đẩy secret sang AuthOM) |
| Khối đặc thù | "Ứng dụng đặt riêng"; nhãn "Nới lỏng an toàn" | "Ứng dụng dùng connection" | "Ứng dụng dùng connection" |
| Ai xem | Mọi vai trò mở được hàng chờ | Như bên trái | Như bên trái |

- Đích của "Mở lại để sửa" (lát 1 Quy tắc 3): Đăng nhập và phiên → giỏ Đăng nhập và phiên của người gửi, mở trang Đăng nhập & phiên ở tab chứa dòng đầu tiên của bảng thay đổi; Client AuthOM → giỏ Client AuthOM của connection đó, mở Đăng nhập AuthOM tab Connection OIDC. Giỏ đã có dòng thì hộp gộp PRD-B B11.32.
- Ánh xạ với loại hiện có (đề xuất, `[ĐỐI CHIẾU]` C1.2): Client AuthOM, Secret client AuthOM giữ tên loại hiện có. "Đăng nhập và phiên" có thể là loại hiện có "Cấu hình kết nối dịch vụ" hoặc "Thông số hệ thống".
- Nguồn gốc: quyết định 1–4; PRD-C Quy tắc 1, 2, 11. Kịch bản: B10.3–B10.5.

**Quy tắc 7 — Lịch sử**
- Theo lát 1 Quy tắc 7. Cột Người duyệt ghi tên. Với Secret client AuthOM, cột Trạng thái hiện thêm huy hiệu thi hành (Đang thi hành, Đã áp dụng, Thi hành lỗi, Đã thay thế).
- Lô cũ (bảng 7 cột hiện có) hiện thành dòng bảng mới `[ĐỐI CHIẾU]` dữ liệu đủ cột (C1.5). Lịch sử cũ của Đăng nhập & phiên có cả thay đổi theo app ("Cho phép đăng nhập qua OneID") `[ĐỐI CHIẾU]` vì sao nằm ở đây (C1.6).
- Nguồn gốc: quét QC mục 3.3, 3.4. Kịch bản: B10.6.

**Quy tắc 8 — Chuyển đổi lúc ra mắt**
- Đề nghị đang mở từ trước (Chờ duyệt, Bị trả lại) của các loại cũ ứng với ba loại mới (ánh xạ C1.2): giữ nguyên, tính là đề nghị mở của loại mới. Có hơn một đề nghị mở cho cùng loại (cùng connection với hai loại AuthOM): tất cả giữ nguyên tới khi đóng; loại bị chặn gửi tới khi không còn đề nghị mở nào (như lát 1 Quy tắc 9).
- Thay đổi dở theo cách gửi cũ (nếu bản hiện tại có gom chưa gửi) chuyển thành dòng trong giỏ của người đã thêm; lần đầu mở trang thấy lát 1 B11.20 `[ĐỐI CHIẾU]` bản hiện tại có gom không (C1.11).
- Đề nghị xoay secret đang Đang thi hành hoặc Thi hành lỗi lúc ra mắt: giữ trạng thái, có Thử lại theo Quy tắc 5.
- Nguồn gốc: cùng mẫu lát 1 Quy tắc 9. Kịch bản: B10.7.

**B6.4 Quyền theo vai trò × hành động** (`[ĐỐI CHIẾU]`, C1.7)

| Vai trò | Hành động | Cần ai duyệt | Nguồn |
|---|---|---|---|
| Mọi vai trò | Xem hai trang, Lịch sử, mở hộp đề nghị | Không | Vision đề xuất, `[ĐỐI CHIẾU]` |
| Cấu hình hệ thống | Thêm vào giỏ, gửi; Xoay secret; Rút | Người duyệt khác người gửi | Lát 1 quyết định 5; BR-014 (theo ảnh chụp 14/11) |
| Cấu hình hệ thống, không phải người gửi | Phê duyệt, Trả lại, Từ chối | — | Lát 1 quyết định 5 |
| Cấu hình hệ thống (mọi người, kể cả người gửi) | Thử lại thi hành Xoay secret; gửi đề nghị xoay mới thay đề nghị Thi hành lỗi | — | Quyết định 7 (Jarvis quyết theo POC), 8; khác bảng quyền PRD-C (Cấu hình hệ thống "Không" Thử lại, vì PRD-C chỉ xét đề nghị của ca) |
| Vai trò khác | Không thấy nút sửa, Xoay secret | — | Vision đề xuất, `[ĐỐI CHIẾU]` |

### B7. Phụ thuộc giữa Epic

`[ĐỐI CHIẾU]` Epic chứa hai trang. Phụ thuộc gói lát 1 (khung), PRD-C (thẻ, thi hành), PRD-B Quy tắc 17 và UD-09 (ranh giới). Ảnh hưởng chéo: PRD-C Quy tắc 1 thêm ba dòng thẻ; PRD-C Quy tắc 11 và bảng quyền vai trò × hành động (dòng Thử lại thi hành) áp cho loại dùng chung có thi hành, với Cấu hình hệ thống được Thử lại (C1.8).

### B8. Dependencies & Integrations

| Hệ thống | Dùng để | Khi lỗi |
|---|---|---|
| AuthOM | Nhận secret mới khi Xoay secret | Từ chối rõ: Thi hành lỗi, secret cũ còn dùng (B11.9). Hết thời gian chờ: Thi hành lỗi, chưa biết kết quả (B11.14), phản hồi muộn thành công thì Đã áp dụng. Thử lại tối đa 3 lần; lối ra Đã thay thế (Quy tắc 5) |
| VNeID | Bị ảnh hưởng khi tắt công tắc | Không gọi lúc duyệt; câu tác động B11.6 |
| Vault | Giữ secret VNeID | Chỉ xem trên portal |
| OneID Core | Lưu giá trị, giỏ, đề nghị | Như lát 1 Quy tắc 10 |
| Nhật ký hệ thống | Ghi sự kiện | Như lát 1 Quy tắc 10 |

### B9. Non-Functional Requirements

- NFR đã duyệt `[ĐỐI CHIẾU]`. KPI SSO ≤ 3 giây p95 (cây KPI OneID).
- Đề xuất: giá trị đã duyệt có hiệu lực trong 1 phút `[GIẢ ĐỊNH]`; thi hành Xoay secret có kết quả trong 2 phút, quá thì Thi hành lỗi `[GIẢ ĐỊNH]`; secret đầy đủ không hiện, không ghi vào nhật ký (100%).

### B10. Kịch bản nghiệm thu nghiệp vụ

**Dữ liệu giả.** Người: anh Nam, chị Lan, anh Hùng (Cấu hình hệ thống), anh Tú (Chỉ đọc). Giá trị đang hiệu lực: hạn access token 10 phút (Cafe Demo đặt riêng 15 phút); hạn lượt chờ 30 phút; DPoP 60 giây; trang VNeID dự phòng Bật; giới hạn: mỗi khách tại một ứng dụng 30, khoá thiết bị 60, IP 600 lần/phút; timeout /authorize, đổi mã, thu hồi, JWKS 2000 ms; làm mới 3000 ms; callback 2000 ms; chỉ nhận token AuthOM cấp riêng Bật; VNeID Bật. Connection "Kết nối AuthOM chính": client "oneid-authom-01", secret "…a91f" cấp 01/10/2026, ứng dụng Cafe Demo, Gạo Demo.

**10.1 Nhãn**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.1.1 | Happy | Anh Nam ở menu | Mở Đăng nhập & phiên | Nhãn "Qua duyệt hai người" |
| 10.1.2 | Happy | Anh Nam ở menu | Mở Đăng nhập AuthOM, tab Tổng quan | Nhãn "Qua duyệt hai người"; Tổng quan không có nút sửa; dòng giới hạn token có "Xem ở Đăng nhập & phiên" |
| 10.1.3 | Happy | Anh Nam ở tab VNeID | Xem ô URL callback | Giá trị, không có điều khiển sửa, dòng phụ B11.2 |

**10.2 Giỏ Đăng nhập và phiên**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.2.1 | Happy | Giỏ trống; hộp sửa timeout /authorize nhập 3000 | Anh Nam bấm "Thêm vào thay đổi" | Ô hiện 3000, nhãn "Chưa gửi", dòng phụ "Đang hiệu lực: 2000"; hàng giỏ "Đăng nhập và phiên: 1 thay đổi chưa gửi" |
| 10.2.2 | Happy | Sau 10.2.1; tab Giới hạn làm mới, hộp sửa khoá thiết bị nhập 50 | Anh Nam bấm "Thêm vào thay đổi" | Cùng giỏ, 2 thay đổi |
| 10.2.3 | Error | Hộp sửa hạn access token nhập 90 | Anh Nam bấm "Thêm vào thay đổi" | Không vào giỏ; B11.3 "5–60 phút" |
| 10.2.4 | Error | Hộp sửa DPoP nhập "abc" | Anh Nam bấm "Thêm vào thay đổi" | Không vào giỏ; B11.3 |
| 10.2.5 | Happy | Giỏ 2 dòng (10.2.2); lý do đã nhập | Anh Nam bấm Gửi đề nghị | Đề nghị "Đăng nhập và phiên · 2 thay đổi", Rủi ro thường; lát 1 B11.4 |
| 10.2.6 | Alt | Đề nghị Đăng nhập và phiên của chị Lan Chờ duyệt | Anh Nam thêm một dòng | Vào giỏ; Gửi tắt; lát 1 B11.3 |
| 10.2.7 | Error | Anh Tú mở Đăng nhập & phiên | Tìm nút sửa | Không có nút sửa, không có thanh giỏ |
| 10.2.8 | Error | Giỏ 1 dòng; phiên đăng nhập đã hết | Anh Nam bấm Gửi đề nghị | Không tạo; PRD-B B11.31 |
| 10.2.9 | Edge | Đề nghị Đăng nhập và phiên Chờ duyệt có hạn access token 20; khoảng cho phép đổi ngoài portal thành 5–15 `[GIẢ ĐỊNH]` | Chị Lan bấm Phê duyệt ở hộp xác nhận | Không áp; Bị từ chối bởi "Hệ thống"; lát 1 B11.15 |

**10.3 Rủi ro và khối đặc thù**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.3.1 | Happy | Đề nghị: hạn access token 10 → 20 | Chị Lan mở hộp | Rủi ro cao; dòng nhãn "Nới lỏng an toàn"; khối Ứng dụng đặt riêng: "Cafe Demo · 15 phút", câu B11.5 |
| 10.3.2 | Happy | Hộp của 10.3.1 | Chị Lan bấm Phê duyệt | Hộp xác nhận PRD-C B11.7, câu tác động B11.4 |
| 10.3.3 | Happy | Hộp xác nhận của 10.3.2 | Chị Lan bấm Phê duyệt | Áp; giá trị chung 20; Cafe Demo vẫn 15; PRD-C B11.9 |
| 10.3.4 | Alt | Đề nghị: hạn access token 10 → 8 | Chị Lan bấm Phê duyệt trên dòng hàng chờ | Áp ngay, không hộp xác nhận (Thường) |
| 10.3.5 | Happy | Đề nghị: Bật xác thực VNeID Bật → Tắt | Chị Lan mở hộp | Rủi ro cao; nhãn "Nới lỏng an toàn"; câu B11.6 |
| 10.3.6 | Happy | Đề nghị: Chỉ nhận token AuthOM cấp riêng Bật → Tắt | Chị Lan mở hộp | Rủi ro cao; nhãn "Nới lỏng an toàn" |
| 10.3.7 | Alt | Đề nghị: timeout làm mới 3000 → 6000 | Chị Lan mở hộp | Rủi ro thường; không nhãn nới lỏng |
| 10.3.8 | Error | Anh Nam mở đề nghị của mình | Xem chân hộp | Chỉ "Rút"; PRD-C B11.5 |
| 10.3.9 | Alt | Đề nghị: hạn access token 10 → 20 và timeout làm mới 3000 → 2500 | Chị Lan mở hộp | Rủi ro cao; chỉ dòng hạn access token có nhãn "Nới lỏng an toàn"; câu tác động chỉ nêu dòng đó |
| 10.3.10 | Happy | Đề nghị Đăng nhập và phiên của anh Nam Bị trả lại, dòng đầu ở tab Giới hạn làm mới; giỏ của anh Nam trống | Anh Nam bấm "Mở lại để sửa" | Tab mới mở Đăng nhập & phiên, tab Giới hạn làm mới; nội dung vào giỏ Đăng nhập và phiên |
| 10.3.11 | Happy | Đề nghị: Tin cậy khóa app chia sẻ khi thiết lập OneID Tắt → Bật | Chị Lan mở hộp | Rủi ro cao; nhãn "Nới lỏng an toàn" |

**10.4 Thông tin chung connection**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.4.1 | Happy | Tab Connection OIDC; hộp sửa "Tên hiển thị" của Kết nối AuthOM chính đã nhập | Anh Nam bấm "Thêm vào thay đổi" | Hàng giỏ "Client AuthOM · Kết nối AuthOM chính: 1 thay đổi chưa gửi" |
| 10.4.2 | Happy | Sau 10.4.1, lý do đã nhập | Anh Nam bấm Gửi đề nghị | Đề nghị Client AuthOM, Thường; khối Ứng dụng dùng connection: Cafe Demo, Gạo Demo |
| 10.4.3 | Happy | Đề nghị của 10.4.2 | Chị Lan bấm Phê duyệt trên dòng | Áp ngay |
| 10.4.4 | Error | Hộp sửa Tên hiển thị để trống | Anh Nam bấm "Thêm vào thay đổi" | Không vào giỏ; B11.12 |
| 10.4.5 | Alt | Dữ liệu riêng cho ca này: thêm connection giả "Kết nối AuthOM dự phòng". Đề nghị Client AuthOM của Kết nối AuthOM chính đang Chờ duyệt; giỏ Client AuthOM · Kết nối AuthOM dự phòng của anh Hùng có 1 dòng | Anh Hùng bấm Gửi đề nghị | Gửi được (khác connection) |
| 10.4.6 | Error | Như 10.4.5; giỏ Client AuthOM · Kết nối AuthOM chính của anh Hùng có 1 dòng | Anh Hùng xem hàng giỏ của connection đó | Gửi tắt; lát 1 B11.3 |
| 10.4.7 | Happy | Đề nghị Client AuthOM của anh Nam Bị trả lại; giỏ của anh Nam trống | Anh Nam bấm "Mở lại để sửa" | Tab mới mở Đăng nhập AuthOM, tab Connection OIDC; nội dung vào giỏ Client AuthOM · Kết nối AuthOM chính; hàng giỏ ghi "Đang sửa đề nghị bị trả lại · Xem" |

**10.5 Xoay secret**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.5.1 | Happy | Dòng Kết nối AuthOM chính | Anh Nam bấm "Xoay secret" | Hộp: tên connection, "…a91f", 01/10/2026, ô Lý do, "Gửi đề nghị" |
| 10.5.2 | Happy | Hộp 10.5.1, lý do "Xoay định kỳ" | Anh Nam bấm Gửi đề nghị | Đề nghị Secret client AuthOM, Rủi ro cao; nút Xoay secret tắt, tooltip B11.7 |
| 10.5.3 | Error | Hộp 10.5.1, lý do trống | Anh Nam xem nút Gửi đề nghị | Nút tắt |
| 10.5.4 | Happy | Đề nghị 10.5.2 | Chị Lan bấm Phê duyệt | Hộp xác nhận, câu tác động B11.8 |
| 10.5.5 | Happy | Hộp xác nhận 10.5.4 | Chị Lan bấm Phê duyệt | Đang thi hành; PRD-C B11.9 (bản có thi hành) |
| 10.5.6 | Happy | Đang thi hành, AuthOM nhận secret | Hệ thống báo thi hành xong | Đã áp dụng; dòng connection hiện mã rút gọn mới, ngày cấp hôm nay; không hiện secret đầy đủ |
| 10.5.7 | Error | Đang thi hành, AuthOM không phản hồi | Quá 2 phút | Thi hành lỗi; PRD-C B11.15 với lý do B11.14; dòng connection vẫn ghi "…a91f" |
| 10.5.7b | Error | Đang thi hành | AuthOM trả lỗi từ chối secret | Thi hành lỗi; PRD-C B11.15 với lý do B11.9; secret vẫn "…a91f" |
| 10.5.7c | Edge | Thi hành lỗi do hết thời gian chờ (10.5.7) | AuthOM phản hồi thành công muộn | Đã áp dụng; dòng connection hiện mã rút gọn mới; nút Thử lại biến mất |
| 10.5.8 | Happy | Đề nghị Thi hành lỗi (10.5.7) | Anh Nam (người gửi) bấm "Thử lại thi hành" | Đang thi hành; lịch sử "Thử lại thi hành · Nam"; gửi lại cùng secret mới |
| 10.5.8b | Alt | Đề nghị Thi hành lỗi; chị Lan, anh Nam vắng | Anh Hùng bấm "Thử lại thi hành" | Đang thi hành |
| 10.5.10 | Error | Thử lại lần 1 | AuthOM vẫn không phản hồi quá 2 phút | Thi hành lỗi; lý do B11.14; còn 2 lượt |
| 10.5.11 | Happy | Đề nghị Thi hành lỗi; hộp Xoay secret mới đã có lý do | Anh Hùng bấm Gửi đề nghị | Đề nghị mới Chờ duyệt; đề nghị cũ "Đã thay thế", hết nút Thử lại; hộp trước khi gửi có câu B11.13 |
| 10.5.12 | Error | Đề nghị đã Thử lại 3 lần, lần 3 Thi hành lỗi | Chị Lan mở hộp | Nút Thử lại tắt; câu B11.15 |
| 10.5.13 | Error | Đề nghị Xoay secret Đang thi hành | Anh Hùng xem nút "Xoay secret" trên dòng connection | Nút tắt; tooltip B11.7 |
| 10.5.14 | Happy | Đề nghị Xoay secret Chờ duyệt | Chị Lan bấm Từ chối, lý do 15 ký tự | Bị từ chối; secret không đổi; nút Xoay secret bật lại |
| 10.5.9 | Error | Đề nghị Secret client AuthOM Chờ duyệt | Chị Lan xem chân hộp | Chỉ "Từ chối", "Phê duyệt"; không có Trả lại |

**10.6 Lịch sử**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.6.1 | Happy | Sau 10.5.6 | Anh Tú mở tab Lịch sử của Đăng nhập AuthOM | Dòng Secret client AuthOM · Anh Nam · Chị Lan · Đã duyệt, huy hiệu Đã áp dụng · Mở đề nghị |
| 10.6.2 | Alt | Lịch sử cũ có "Bật/Tắt xác thực VNeID", Đã duyệt | Mở tab Lịch sử của Đăng nhập & phiên | Lô cũ hiện thành dòng bảng |
| 10.6.3 | Error | Lịch sử không tải được | Mở tab Lịch sử | Lát 1 B11.11, "Thử lại" |

**10.7 Chuyển đổi lúc ra mắt**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.7.1 | Edge | Trước ra mắt có hai đề nghị loại cũ ứng với Đăng nhập và phiên đang Chờ duyệt; giỏ Đăng nhập và phiên của anh Nam có 1 dòng | Sau ra mắt, anh Nam xem hàng giỏ | Gửi tắt; lát 1 B11.3; khối Đề nghị đang mở hiện cả hai đề nghị |
| 10.7.2 | Edge | Trước ra mắt có đề nghị xoay secret Thi hành lỗi | Sau ra mắt, chị Lan mở hộp | Vẫn Thi hành lỗi; nút "Thử lại thi hành" bật |

### B11. Câu chữ hiển thị (nháp, Vision đặt; chờ anh xác nhận)

| # | Chỗ | Câu | Kịch bản |
|---|---|---|---|
| 11.1 | (kế thừa) | Nhãn cơ chế: lát 1 B11.1 | 10.1.1 |
| 11.2 | Ô chỉ xem | "Đổi qua đội kỹ thuật" | 10.1.3 |
| 11.3 | Ngoài khoảng | "Nhập số nguyên từ <min> đến <max> <đơn vị>." | 10.2.3, 10.2.4 |
| 11.4 | Câu tác động, nới lỏng | "Đề nghị này nới lỏng an toàn đăng nhập cho mọi app không đặt riêng: <danh sách dòng nới lỏng>." | 10.3.2 |
| 11.5 | Ứng dụng đặt riêng | "Các app dưới đây đặt giá trị riêng và không bị đổi." | 10.3.1 |
| 11.6 | Tắt VNeID | "Khi tắt, khách không xác thực VNeID được ở mọi app; app bắt buộc CCCD sẽ không nâng được mức đảm bảo." | 10.3.5 |
| 11.7 | Xoay secret đang chờ | "Connection này đang có một đề nghị xoay secret chờ xử lý." | 10.5.2 |
| 11.8 | Câu tác động Xoay secret | "Secret mới sẽ được cấp và gửi sang AuthOM. Đăng nhập qua <tên connection> có thể gián đoạn nếu AuthOM chưa nhận secret mới." | 10.5.4 |
| 11.9 | Lý do thi hành lỗi, AuthOM từ chối | "AuthOM từ chối secret mới. Secret cũ vẫn dùng được." | 10.5.7b |
| 11.10 | Nhãn | "Nới lỏng an toàn" · "Ứng dụng đặt riêng" · "Ứng dụng dùng connection" · "Xoay secret" | 10.3.1, 10.5.1 |
| 11.12 | Thông tin chung sai | "Tên hiển thị bắt buộc, tối đa 100 ký tự." · "Ghi chú vận hành tối đa 500 ký tự." | 10.4.4 |
| 11.13 | Hộp Xoay secret khi đề nghị trước Thi hành lỗi | "Đề nghị xoay secret trước đang lỗi thi hành. Gửi đề nghị này thì đề nghị trước sẽ chuyển Đã thay thế." | 10.5.11 |
| 11.14 | Lý do thi hành lỗi, hết thời gian chờ | "AuthOM chưa phản hồi nên chưa biết đã nhận secret mới chưa. Thử lại để gửi lại cùng secret, hoặc báo đội kỹ thuật kiểm tra." | 10.5.7 |
| 11.15 | Hết lượt Thử lại | "Đã thử lại 3 lần nhưng chưa thi hành được. Báo đội kỹ thuật, hoặc gửi đề nghị xoay secret mới." | 10.5.12 |

Câu kế thừa: lát 1 B11.1–B11.4, B11.11, B11.15; PRD-B B11.7, B11.30, B11.31; PRD-C B11.5, B11.7, B11.9, B11.13, B11.15, B11.30.

### B12. Từ dùng trong tài liệu

| Từ | Nghĩa |
|---|---|
| Connection OIDC | Kết nối OIDC giữa OneID và AuthOM; OneID cấp client cho AuthOM |
| Xoay secret | Cấp secret mới cho client AuthOM, thay secret cũ |
| Nới lỏng an toàn | Thay đổi làm giảm mức kiểm soát đăng nhập (bảng Quy tắc 4) |
| Ứng dụng đặt riêng | App có giá trị riêng thay cho giá trị chung (UD-09) |
| DPoP | Gắn token với khoá trên thiết bị (kiến thức nền mục 5) |

### B13. Persona và dữ liệu mẫu

Như lát 1; PERSONA `[ĐỐI CHIẾU]`. Dữ liệu ở B10.

### B14. Industry Lens

| Trường | Nội dung |
|---|---|
| Lĩnh vực | Nền tảng định danh dùng chung, SSO |
| Quy định | Luật 91/2025/QH15, NĐ 356/2025/NĐ-CP (bảo vệ dữ liệu khi xác thực) `unverified-current-source` |
| Thực hành tốt | Maker-checker cho cấu hình xác thực; xoay secret định kỳ có thời gian chồng lấn; không hiện secret |
| Rủi ro ngành | Nới lỏng hạn token, giới hạn làm mới làm tăng rủi ro chiếm phiên |
| Câu hỏi Legal/DPO | Không có câu riêng |

### B15. Rủi ro, Open Risks, Câu hỏi mở

| # | Nội dung | Mức | Đích |
|---|---|---|---|
| 1 | Khung lát 1 và quyết định lát 2 chưa có lời anh | Cao | Anh xác nhận ở review cuối |
| 2 | Ô số có thể không áp lúc chạy được | Cao | C3.1, chặn sprint |
| 3 | Số nền KPI chưa có | TB | PO OneID lấy trước khi chốt brief |
| 4 | Secret cũ hết hiệu lực trước khi AuthOM nhận secret mới | Cao | C3.2, chặn sprint |

### B16. Mã hiện có bị chạm (theo ảnh chụp, chưa đối chiếu repo)

| Mã | Chạm thế nào | Ngày ảnh chụp |
|---|---|---|
| BR-014 | Duyệt hai người cho hai trang | 14/11 |
| BRD-BR-007 (quy tắc BRD) | Khoá neo CCCD qua VNeID: bị ảnh hưởng khi tắt VNeID | 14/11 |
| BR-027, BR-028, BR-029, BR-048 | Tương ứng BRD-BR-007 theo kiến thức nền (em suy luận) | 14/11 |
| SCREEN của hai trang | `[ĐỐI CHIẾU]` | — |

## C. Việc phải làm ở công ty

### C1. Cần đối chiếu effective truth

| # | Điều gói đang giả định | Theo ảnh chụp ngày | Kiểm ở đâu | Nếu khác thì ảnh hưởng |
|---|---|---|---|---|
| 1 | Ô số sửa được lúc chạy; ô nào không thì thành ô chỉ xem | 28/11 | Tech lead | Quy tắc 2, 3 |
| 2 | Loại đề nghị thật của ô số ở Đăng nhập & phiên; cách nối ba kiểu thay đổi trong lịch sử AuthOM (Thông tin chung của connection; Cấp / xoay secret; Client AuthOM (OIDC connection)) với ba loại hàng chờ (Client AuthOM, Secret client AuthOM, OneID trên AuthOM) | 28/11 | Repo | Quy tắc 5, 6, quyết định 5 |
| 3 | Trường của "Thông tin chung của connection" | 28/11 | Repo, QC | Quy tắc 5 |
| 4 | Secret cũ còn hiệu lực tới khi secret mới Đã áp dụng | — | Tech lead, SAD | Quy tắc 5 |
| 5 | Lô lịch sử cũ đủ cột cho bảng mới | 28/11 | Repo | Quy tắc 7 |
| 6 | Vì sao lịch sử Đăng nhập & phiên có "Cho phép đăng nhập qua OneID" (theo app); "Tin cậy khóa app chia sẻ khi thiết lập OneID" là ô dùng chung ở tab nào, hướng nào là nới lỏng | 28/11 | Repo, QC | Quy tắc 3, 4, 7; ranh giới với PRD-B UD-09 |
| 7 | Vai trò gửi, duyệt, xem hai trang | 27/11 | Repo | B6.4 |
| 8 | Ảnh hưởng chéo: PRD-C Quy tắc 1 thêm ba dòng; Quy tắc 11 và bảng quyền (Cấu hình hệ thống Thử lại thi hành, Đã thay thế cho đề nghị xoay) cho loại dùng chung có thi hành | 04/12 (Lab) | Gói PRD-C | Quy tắc 5, 6, B6.4 |
| 9 | Khoảng của giới hạn "mỗi khách tại một ứng dụng"; kiểu ô "Trang VNeID dự phòng trên web"; "Số lần làm mới token" (UD-09) có phải ô "mỗi khách tại một ứng dụng" | 28/11 | QC | Quy tắc 3, 4 |
| 10 | Tab Tổng quan AuthOM chỉ xem; khai application cho app nằm ở đâu | 28/11 | QC, repo | Quy tắc 1, quyết định 5 |
| 11 | Bản hiện tại của hai trang có gom thay đổi chưa gửi không; đề nghị đang mở lúc ra mắt | 28/11 | Repo, QC | Quy tắc 8 |

### C2. Ký hiệu cần thay

Không dùng ký hiệu tenant. Người, connection "Kết nối AuthOM chính", client "oneid-authom-01", secret "…a91f", giá trị cấu hình ở B10 là dữ liệu giả.

### C3. Câu hỏi chỉ trả lời được ở công ty

| # | Câu hỏi | Hỏi ai | Chặn gì |
|---|---|---|---|
| 1 | Ô nào ở Đăng nhập & phiên áp lúc chạy, ô nào cần khởi động lại | Tech lead | Chặn sprint |
| 2 | Xoay secret AuthOM: có thời gian chồng lấn secret cũ, mới không; bao lâu. AuthOM nhận lại cùng secret có an toàn không. Phản hồi thành công tới muộn cho đề nghị đã "Đã thay thế" thì xử lý thế nào để hai bên không giữ hai secret khác nhau | Tech lead, AuthOM | Chặn sprint |
| 3 | Tần suất phải đổi timeout gấp khi sự cố | Người vận hành | Guardrail |

### C4. Bước tiếp theo ở công ty

1. Đối chiếu C1; xác nhận khung lát 1 và quyết định lát 2. 2. Phần A → Discovery summary. 3. Phần B → solution brief. 4. Bước 4–6 quy trình công ty.

## Tự kiểm trước khi chốt ở Lab

- [x] Không có URL nội bộ, tên thật, số Jira, email
- [x] Không mã mới
- [x] Phần A đủ
- [x] KPI có công thức, nguồn, đã đo chưa
- [x] Mỗi Must có Happy và Error
- [ ] A5 (chưa có nguyên mẫu)
- [x] Không "chờ SA" trong kịch bản
- [x] Tự đứng được

## Nguồn

- Quét portal QC 28/11/2026 mục 3.3, 3.4, 5, 6; inventory v1 UD-09, UD-10 (27/11/2026)
- Gói PRD-F lát 1 v1.0, PRD-B v1.5 (Quy tắc 6, 15, 17), PRD-C v1.4 (Quy tắc 1, 2, 7, 11, B11)
- Kiến thức nền v0.3-lab mục 3, 4, 5

## Nhật ký

| Ngày | Phiên bản | Thay đổi |
|---|---|---|
| 04/12/2026 | v1.0 | Bản chốt từ nháp v0.3; Happy Hogan ĐẠT 100/100 (vòng 2); chờ anh xác nhận |
| 04/12/2026 | v0.3 | Chấm vòng 2 ĐẠT 100/100. Áp 4 ghi chú không tính điểm: C3.2 thêm ca phản hồi muộn cho đề nghị Đã thay thế; tách nguồn "3 lần" khỏi quyết định 7; đủ huy hiệu thi hành ở Lịch sử; sơ đồ B4 và B8 theo hai nhánh lỗi. Không đổi luật. Tạo bản chốt v1.0 |
| 04/12/2026 | v0.2 | Sửa theo chấm vòng 1 Happy Hogan (50/100, 10 lỗi): chặn xoay khi Chờ duyệt, Đang thi hành (C1); quyền Thử lại theo vai trò, quyết định 7 Jarvis quyết (a) (C2); "Tin cậy khóa app chia sẻ" (A1); nhãn em suy luận cho cách nối kiểu thay đổi AuthOM, C1.2 (A2); ba ô đặt riêng theo UD-09, Tổng quan [ĐỐI CHIẾU] (A3); Đã thay thế, tối đa 3 lần Thử lại, quyết định 8 (T1); tách AuthOM từ chối và hết thời gian chờ, phản hồi muộn, Thử lại gửi lại cùng secret (D1); Quy tắc 8 chuyển đổi (D2); thêm kịch bản (K1) |
| 04/12/2026 | v0.1 | Vision viết theo phiếu Jarvis 07 (sang lát 2 song song nguyên mẫu) |
