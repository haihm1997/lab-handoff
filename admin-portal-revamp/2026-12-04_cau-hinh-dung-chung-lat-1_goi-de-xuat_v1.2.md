---
doc_type: goi-de-xuat-lab
template_version: v0.1 (27/11/2026)
chu_de: "PRD-F lát 1 Cấu hình dùng chung: khung thay đổi chung, Purpose & đồng ý, Thu thập thông tin — OneID Admin Portal revamp"
phien_ban: v1.2
ngay: 2026-12-04
nguoi_chot: Hoàng Hải
trang_thai: "Đã chốt ở Lab theo lời anh 09/12/2026 22:31 (phiếu Jarvis 29), chờ anh final check MVP v17"
anh_chup_nguon: "quét QC 28/11/2026 mục 3.1, 3.2, 5, 6 (01-feature-inventory/admin-portal_quet-qc_28-11-2026.md); TRANG-THAI.md mục 5, 6, 7, 8 (đọc 04/12/2026); gói đã chốt ở Lab PRD-B v1.5, PRD-C v1.4; kiến thức nền v0.3-lab (mã PRD theo ảnh chụp 14/11/2026)"
dich_o_cong_ty: "OneID-phase0/<thư mục Admin portal revamp>/ → Discovery summary (phần A) + solution brief v0.2 (phần B)"
nguyen_mau: "04-ui-ux/2026-12-04_admin-portal-cau-hinh-dung-chung_mvp_v11.html (Đạt, chờ anh duyệt)"
---

# Gói đề xuất — Cấu hình dùng chung, lát 1: khung thay đổi chung, Purpose & đồng ý, Thu thập thông tin (PRD-F lát 1)

## 0. Tóm tắt (đọc trong 1 phút)

> **CHỜ ANH XÁC NHẬN — QUYẾT ĐỊNH 1 (chạm consent).** Purpose & đồng ý chuyển từ "lưu ngay" sang qua duyệt hai người, mọi đề nghị Rủi ro cao. Jarvis quyết theo uỷ quyền POC ngày 04/12/2026, **chưa có lời anh**. Nếu anh không xác nhận: dùng **PA2** (Purpose vẫn lưu ngay nhưng có nhãn cơ chế và tab Lịch sử); khi đó bỏ Quy tắc 5 dòng Purpose và đồng ý, Quy tắc 6, phần giỏ và luật lúc gửi, duyệt của Quy tắc 8. Cả 13 quyết định ở A4 và 22 câu B11 đều chờ anh xác nhận.

- **Vấn đề:** cấu hình cấp hệ thống không có quy ước thay đổi chung. Trang Purpose & đồng ý quyết định trường hồ sơ nào (gồm CCCD, SĐT) được chia sẻ theo purpose khách đã đồng ý. Trang này đang **lưu ngay, không qua duyệt, không có lịch sử** (quét QC 28/11 mục 3.1). Trang Thu thập thông tin có giỏ và duyệt, nhưng theo cách riêng, khác giỏ của trang tenant.
- **Giải pháp (PA1, chia 3 lát; đây là lát 1):**
  - Quy ước nhãn cơ chế ở đầu trang; lát này gắn cho hai trang.
  - Trang qua duyệt dùng **giỏ dùng chung**: mỗi người × mỗi loại đề nghị một giỏ. Từ 09/12 (PRD-C quyết định 44, 46): không giới hạn số đề nghị mở của một loại, Bị trả lại không hết hạn, như bản gốc.
  - Luật giữ cấu hình hợp lệ chạy ở ba lúc: thêm vào giỏ, gửi, phê duyệt.
  - Lịch sử một mẫu, dòng mở hộp đề nghị chung.
  - **Purpose & đồng ý chuyển sang qua duyệt hai người, mọi đề nghị là Rủi ro cao.**
- **Người chốt:** Jarvis quyết theo uỷ quyền POC ngày 04/12/2026 (phiếu Jarvis 03, 05), Vision đề xuất một số điểm; **tất cả chờ anh xác nhận** (A4). Nếu anh không xác nhận quyết định 1, phương án lùi là PA2.
- **KPI chính:** 100% thay đổi đã áp ở trang "Qua duyệt hai người" có người duyệt khác người gửi. Purpose hiện là 0%. Chưa đo được.
- **Đối chiếu lớn nhất ở công ty:** "lưu ngay" ở Purpose là chủ ý hay thiếu sót; backend có giữ được bản chờ duyệt tách khỏi giá trị đang hiệu lực không; vai trò gửi và duyệt của hai trang.

### Bảng ảnh hưởng S1–S14 (theo TRANG-THAI mục 5, đọc 04/12/2026)

| # | Ảnh hưởng | Ghi chú |
|---|---|---|
| S1 Duyệt hai người | **Muốn đổi câu chữ**, không đổi luật (quyết định 11) | S1 ghi "Mọi thay đổi cấu hình qua duyệt", chưa đúng toàn portal. Đề xuất sửa thành "Mọi trang mang nhãn 'Qua duyệt hai người' (gói này, Quy tắc 1); người gửi không tự duyệt". Purpose & đồng ý vào phạm vi duyệt (quyết định 1) |
| S2 Mỗi tenant tối đa 1 đề nghị mở | Không áp | Cấu hình dùng chung không giới hạn số đề nghị mở, Bị trả lại không hết hạn (quyết định 14, thay quyết định 4 phần luật, quyết định 12). Luật của tenant không đổi |
| S3 Ngưng sử dụng | Không áp | Cấu hình dùng chung không gắn tenant |
| S4 Bảng thẻ loại | Mở rộng | Thay dòng "Cấu hình dùng chung: giữ hiện trạng" của PRD-C Quy tắc 1 bằng 3 dòng thẻ thật cho các loại của lát này (Quy tắc 5), theo quyết định 8 của PRD-C |
| S5 Luật lý do | Kế thừa | Gửi ≤ 300 bắt buộc; Trả lại, Từ chối, Rút 10–1000 |
| S6 Giỏ thay đổi | Mở rộng | Đơn vị giỏ mới: người × loại đề nghị (Quy tắc 2) |
| S7, S8 | S7 không áp; S8 kế thừa | Khối "Đề nghị đang mở" dùng ở đầu trang cấu hình dùng chung |
| S9 Hộp chi tiết khung chung | Kế thừa | Thêm khối đặc thù "Nghiệp vụ bị ảnh hưởng" cho Purpose (Quy tắc 6); "Mở lại để sửa" mở rộng cho loại dùng chung (Quy tắc 3) |
| S10 Nhật ký thay đổi | Mở rộng | Lịch sử trang dùng cùng bộ sự kiện; sự kiện "Bị từ chối" bởi "Hệ thống" (đã có ở PRD-B Quy tắc 4) |
| S11 Avatar chữ | Không áp | — |
| S12 Hướng thiết kế | Kế thừa | Giữ tên biến môi trường và khoảng giá trị ở dòng phụ (quét QC Q7) |
| S13 Phạm vi ẩn | Không áp | — |
| S14 Nhóm cấu hình khởi chạy | Không áp | — |

## A. Khám phá (ở công ty chuyển thành Discovery summary)

### A1. Vấn đề

| Ai | Khi nào | Mất gì | Bằng chứng (ảnh chụp 28/11/2026) |
|---|---|---|---|
| Người vận hành cấu hình | Sửa trường theo purpose, purpose theo nghiệp vụ | Bấm là áp ngay cho mọi app; không có người thứ hai soát | Câu dẫn trên trang: "Lưu ngay, không qua duyệt" (quét QC mục 3.1) |
| Người kiểm soát, DPO | Cần truy ai đã thêm trường CCCD vào một purpose, khi nào, vì sao | Không truy được trên portal | "Không có tab Lịch sử" (quét QC mục 3.1) |
| Người vận hành, người duyệt | Làm việc ở nhiều trang cấu hình | Không biết trang nào lưu ngay, trang nào qua duyệt; giỏ Thu thập thông tin khác giỏ trang tenant; lịch sử mỗi trang một kiểu | Quét QC Q1, Q2, Q3, Q4 |

- **Vấn đề gốc:** portal không có hợp đồng thay đổi chung cho cấu hình cấp hệ thống. Hệ quả nặng nhất là một cấu hình quyết định phạm vi dữ liệu cá nhân được chia sẻ theo consent đang được sửa một mình, không để lại vết. Điều này đi ngược maker-checker của portal (kiến thức nền mục 4, dòng OneID Admin) và nguyên tắc consent theo từng mục đích (kiến thức nền mục 2, nguyên tắc 2).
- Khám phá đầy đủ (5 trang, chia lát): file khám phá Lab `02-enhancement/cau-hinh-dung-chung/enhancement_cau-hinh-dung-chung_NHAP.md`. Gói này tự đứng được, không cần file đó.

### A2. Phương án

| # | Phương án | Ưu | Nhược | Chọn / Loại |
|---|---|---|---|---|
| PA1 | Khung thay đổi chung: nhãn cơ chế, giỏ dùng chung theo loại, lịch sử một mẫu trỏ hộp chung; Purpose qua duyệt, Rủi ro cao. Chia 3 lát | Giải vấn đề gốc; dùng lại giỏ, hộp, lý do đã chốt; có vết cho audit consent | Purpose chậm hơn; cần đối chiếu backend | **Chọn** (quyết định 2) |
| PA2 | Chỉ thống nhất phần nhìn thấy: nhãn cơ chế, lịch sử một mẫu; Purpose vẫn lưu ngay nhưng có lịch sử | Rẻ; không đổi hành vi | Một người vẫn mở rộng được phạm vi chia sẻ | Phương án lùi nếu anh không xác nhận quyết định 1 |
| PA3 | Một trang "Cấu hình hệ thống" duy nhất, một giỏ cho mọi cấu hình dùng chung | Một chỗ gửi | Một đề nghị trộn consent, token, khoá; người duyệt khó soát; phá menu đang dùng | Loại |

Tham khảo (kiến thức chung, chưa tra web): bảng quản trị danh tính lớn thường tách thay đổi cần duyệt (change request, maker-checker) khỏi xem cấu hình. Thay đổi phạm vi dữ liệu chia sẻ thường cần duyệt kèm căn cứ pháp lý.

### A3. Checklist và phản biện

| Mục | Kết quả | Ghi chú |
|---|---|---|
| Dữ liệu cá nhân nào bị đụng — Purpose & đồng ý | Có điều kiện | Gói không thêm dữ liệu khách. Cấu hình quyết định trường hồ sơ chia sẻ (ngày sinh, email, họ tên, giới tính, CCCD, SĐT). Hộp đề nghị chỉ hiện tên trường, không hiện dữ liệu khách |
| Dữ liệu cá nhân nào bị đụng — Thu thập thông tin | Có điều kiện | "Thêm trường" vào thư viện mở thêm loại dữ liệu **có thể** thu của khách (ví dụ Nghề nghiệp, Thu nhập). Thêm vào thư viện chưa thu gì: dữ liệu chỉ được thu khi một tenant gắn trường vào form, và việc đó đi qua đề nghị cấu hình tenant đã có duyệt hai người (PRD-B Quy tắc 7). Vì vậy loại Thu thập chung giữ Rủi ro thường (quyết định 9). Câu cho Legal: C3.5 |
| Consent ở đâu, theo mục đích nào | Có điều kiện | ECMP là nguồn gốc consent (kiến thức nền mục 2, nguyên tắc 3). Thêm trường vào purpose là mở rộng phạm vi dữ liệu dưới consent đã có. BRD-BR-006 (kiến thức nền mục 3) yêu cầu mở rộng trường điền sẵn phải sửa quy tắc và Legal duyệt lại; **em suy luận** quy tắc này cũng nên áp cho việc thêm trường vào purpose, chưa có nguồn xác nhận. Duyệt hai người không thay Legal: câu C3.1 |
| Khách rút lại thế nào | Pass | Gói không đổi luồng rút consent. Gỡ trường khỏi purpose không thu hồi dữ liệu đã chia sẻ trước đó: câu C3.2 |
| Chuyển giữa pháp nhân | Có điều kiện | Nghiệp vụ "Chia sẻ hồ sơ từ OneID tới app khác" có thể vượt pháp nhân; khối "Nghiệp vụ bị ảnh hưởng" cho người duyệt thấy nghiệp vụ này (Quy tắc 6) |
| Phụ thuộc hệ thống và khi nó lỗi | Có điều kiện | ECMP: kiểm mã purpose lúc gửi; ECMP không phản hồi thì không tạo đề nghị, giỏ giữ nguyên (Quy tắc 4). Nhật ký hệ thống: không ghi được thì không ghi quyết định (Quy tắc 10) |
| Lộ tài khoản ở app khác | Pass | Trang cấu hình không hiện dữ liệu khách |
| KPI chính, guardrail, cách đo | Có, chưa đo được | B3 |

| Góc | Rủi ro | Cách giảm | Kiểm chứng rẻ nhất |
|---|---|---|---|
| Người vận hành | Purpose chậm hơn; đổi gấp (ví dụ ECMP đổi mã) phải chờ duyệt. Một đề nghị Bị trả lại bỏ đó chặn cả loại | Giỏ một dòng gửi được; Bị trả lại hết hạn sau 7 ngày (quyết định 12); nhờ người duyệt qua kênh ngoài, không có đường tắt trên portal | Hỏi người vận hành tần suất và độ gấp trong 3 tháng (C3.3) |
| Kỹ thuật | Backend Purpose chưa có bản chờ duyệt | Gói chỉ yêu cầu lưu giỏ và đề nghị như trang tenant | Hỏi tech lead (C3.4) |
| Pháp lý | Duyệt hai người bị hiểu là đủ căn cứ để mở rộng chia sẻ | Dòng có trường thêm vào purpose mang nhãn "Mở rộng dữ liệu chia sẻ" và câu nhắc căn cứ Legal (Quy tắc 6) | Hỏi Legal/DPO (C3.1) |
| Vận hành | Thay đổi Purpose trước ngày ra mắt không có vết; thay đổi dở ở tab Yêu cầu cũ lúc ra mắt | Dòng mốc ở Lịch sử (Quy tắc 7); luật chuyển đổi (Quy tắc 9) | C1.9 |
| Chi phí và thời gian | Hai trang, một khung chung | Dùng lại giỏ PRD-B, hộp PRD-C | Ước lượng 2–3 phiên gồm nguyên mẫu (em suy luận) |

**Kết luận: Khả thi có điều kiện.** Điều kiện: (1) anh xác nhận quyết định 1; (2) backend và vai trò đối chiếu được ở công ty (C1).

### A4. Quyết định ở Lab

> **Anh duyệt 04/12/2026** (lời anh: "Duyệt, xác nhận các quyết định", Jarvis chuyển, phiếu Jarvis 13). Cả bảng dưới đây (gồm quyết định 1) và câu chữ B11 đã duyệt; cột Người chốt giữ để biết ai đề xuất. Nhãn [ĐỐI CHIẾU] vẫn giữ.

| # | Ngày | Quyết định | Người chốt | Lý do |
|---|---|---|---|---|
| 1 | 04/12/2026 | Purpose & đồng ý chuyển sang qua duyệt hai người; mọi đề nghị loại này là Rủi ro cao | Jarvis quyết theo POC (phiếu Jarvis 03; câu xuyên gói 13) | Đổi trường chia sẻ theo consent hiện lưu ngay, không duyệt, không lịch sử; sai thì lộ dữ liệu cá nhân |
| 2 | 04/12/2026 | PA1, chia 3 lát; lát 1 gồm khung chung, Purpose & đồng ý, Thu thập thông tin. PA2 là phương án lùi | Jarvis quyết theo POC (phiếu 03) | Giải vấn đề gốc; dùng lại hợp đồng đã chốt |
| 3 | 04/12/2026 | Ô số ở Đăng nhập & phiên giả định qua duyệt `[ĐỐI CHIẾU]`; làm ở lát 2 | Jarvis quyết theo POC (phiếu 03) | Công tắc cùng trang đã qua duyệt (quét QC mục 3.4) |
| 4 | 04/12/2026 | Giỏ dùng chung: mỗi người × mỗi loại đề nghị một giỏ; ~~mỗi loại tối đa 1 đề nghị mở~~ (bỏ 09/12, quyết định 14) | Jarvis quyết theo POC (phiếu 03) | Thu thập thông tin có hai loại đề nghị (Thu thập chung, Danh sách giá trị) |
| 5 | 04/12/2026 | Vai trò Cấu hình hệ thống gửi và duyệt; người duyệt khác người gửi `[ĐỐI CHIẾU]` | Jarvis quyết theo POC (phiếu 03) | Ảnh chụp chưa ghi vai trò từng trang; theo trang tenant |
| 6 | 04/12/2026 | Hoãn lát 3 Xoay khoá định danh tới khi anh chép mô tả luồng xoay khoá đã làm sạch | Jarvis quyết theo POC (phiếu 03) | Lab chưa thấy chỗ khởi tạo xoay khoá |
| 7 | 04/12/2026 | Câu cho Legal/DPO ghi vào C3, không chặn | Jarvis quyết theo POC (phiếu 03) | Không đưa ý kiến pháp lý |
| 8 | 04/12/2026 | Thu thập thông tin bỏ tab "Yêu cầu"; thay bằng thanh giỏ và khối "Đề nghị đang mở" ở đầu trang như trang tenant | Vision đề xuất theo POC | Một cách gom thay đổi cho mọi trang; tab Yêu cầu là cùng chức năng |
| 9 | 04/12/2026 | Thu thập chung, Danh sách giá trị là Rủi ro thường (kể cả dòng Thêm trường); Purpose luôn Rủi ro cao | Vision đề xuất; Jarvis giữ theo POC (phiếu Jarvis 05, câu R3) | Thêm trường vào thư viện chưa thu dữ liệu; thu thật khi tenant gắn trường qua đề nghị cấu hình đã có duyệt (A3). Chỉ Purpose quyết định phạm vi chia sẻ |
| 10 | 04/12/2026 | Kiểm "trường đang có app dùng" cho dòng Xoá khỏi thư viện ở cả ba lúc: thêm vào giỏ, gửi, phê duyệt (Must). Lúc phê duyệt không đạt thì cả đề nghị Bị từ chối bởi "Hệ thống" | Vision đề xuất theo POC | Cùng mẫu PRD-B Quy tắc 4 (kiểm lại deeplink lúc Phê duyệt) |
| 11 | 04/12/2026 | Sửa câu chữ S1 ở TRANG-THAI: "Mọi trang mang nhãn 'Qua duyệt hai người'; người gửi không tự duyệt" | Vision đề xuất theo POC | TRANG-THAI mục 6 bước 3: muốn đổi mục S thì ghi thành quyết định |
| 12 | 04/12/2026 | ~~Với loại dùng chung, đề nghị Bị trả lại hết hạn sau 7 ngày kể từ lúc trả lại, chuyển Đã hết hạn~~ (bỏ 09/12, quyết định 14) | Jarvis quyết theo POC (phiếu Jarvis 05, câu T1 phương án a) | Một đề nghị Bị trả lại bỏ đó chặn cả loại cho mọi người; dùng trạng thái đã có, không thêm thao tác |
| 13 | 04/12/2026 | Thêm thao tác "Thêm purpose" (mã và ít nhất một trường). Ở tab Purpose theo nghiệp vụ chỉ chọn mã có trên trang (gồm purpose mới trong giỏ), không gõ mã tự do | Vision đề xuất theo POC | Không để nghiệp vụ dùng purpose chưa có trường; gỡ purpose xong có đường thêm lại |
| 14 | 09/12/2026 | **Bỏ luật 1 đề nghị mở theo loại và bỏ hạn 7 ngày của Bị trả lại.** Nhiều người gửi được đề nghị cho cùng một loại; nút Gửi không bị chặn vì loại đang có đề nghị mở. Bị trả lại chờ tới khi người gửi gửi lại hoặc rút. Khối "Đề nghị đang mở" vẫn liệt kê mọi đề nghị đang mở. Giỏ theo người × loại giữ | Lời anh 09/12/2026 22:31 (phiếu Jarvis 29, bảng 3 feedback v13): "Chốt toàn bộ theo đề xuất"; nguyên tắc phase 1 chỉ cải thiện UI/UX, bản gốc không có hai luật này (quét QC mục 3). PRD-C quyết định 44, 46 | Bản gốc có giỏ ở Thu thập thông tin nhưng không có luật 1 đề nghị mở hay hạn của Bị trả lại |

### A5. Nguyên mẫu đã chứng minh gì

**MVP v17** (`2026-12-09_admin-portal-gop-day-du_mvp_v17.html`, nghiệm thu Đạt 09/12/2026, **chờ anh final check**; biên bản `04-ui-ux/2026-12-09_admin-portal-gop-day-du_mvp_v17_nghiem-thu.md`). Theo quyết định 14: trang Purpose & đồng ý gửi được khi loại đã có đề nghị của người khác đang chờ, không còn câu chặn gửi; khối Đề nghị đang mở liệt kê mọi đề nghị đang mở; đề nghị Bị trả lại quá 7 ngày vẫn Bị trả lại, ô Hạn trống.

MVP v11 (`2026-12-04_admin-portal-cau-hinh-dung-chung_mvp_v11.html`, Dum-E dựng, Vision nghiệm thu **Đạt** 04/12/2026, biên bản `04-ui-ux/2026-12-04_admin-portal-cau-hinh-dung-chung_mvp_v11_nghiem-thu.md`; **chờ anh duyệt**). 64 kịch bản B10 chạy trực tiếp, 0 lỗi JS, 0 request mạng. Nguyên mẫu chứng minh:
- Menu trái có nhóm Cấu hình dùng chung (Purpose & đồng ý, Thu thập thông tin); mỗi trang có nhãn "Qua duyệt hai người" ngay dưới tiêu đề, rê chuột ra câu B11.1.
- Purpose & đồng ý: ba tab; bảng Mã purpose · Trường (chip có ×) · Thêm trường, Gỡ purpose; nút Thêm purpose ở đầu bảng. Mọi thay đổi vào thanh giỏ ở đầu trang ("Purpose và đồng ý: N thay đổi chưa gửi" · Xem lại · Gửi đề nghị · Huỷ mọi thay đổi); dòng và chip có nhãn "Chưa gửi" kèm "Đang hiệu lực: <giá trị>". Bốn luật giữ cấu hình hợp lệ chặn lúc thêm, lúc bỏ dòng và lúc gửi.
- Thu thập thông tin: bốn tab, không còn tab Yêu cầu; hai hàng giỏ độc lập; loại này bị chặn thì loại kia vẫn gửi được.
- Hàng chờ có nhóm Cấu hình dùng chung với ba loại, Quy mô "N thay đổi"; Purpose luôn Rủi ro cao. Hộp Purpose: bảng "Trường theo purpose" (ví dụ SHARE_EMAIL · Email → Email, + Họ tên, nhãn "Mở rộng dữ liệu chia sẻ"), câu nhắc B11.9, khối "Nghiệp vụ bị ảnh hưởng"; chân hộp Từ chối · Trả lại · Phê duyệt; Phê duyệt mở hộp "Phê duyệt đề nghị rủi ro cao?" với câu B11.8.
- Lịch sử một mẫu ở cả hai trang, người hiện bằng tên, dòng mốc trước ngày ra mắt ở Purpose.
- Câu nháp Dum-E tự đặt ở hộp sửa (chờ anh duyệt cùng B11): "Nhập mã purpose." · "Chọn ít nhất một trường." · "Không còn trường nào để thêm." · "Nhập tên trường." · "Nhập một số nguyên dương." · "Không có nghiệp vụ nào bị ảnh hưởng." · nhãn "Cần xem lại" ở dòng gộp.

## B. Nháp gần solution brief (khung v0.2)

### B1. Executive Summary

Đưa trang Purpose & đồng ý vào duyệt hai người và thống nhất cách gửi, duyệt, xem lịch sử cho các trang cấu hình dùng chung. Mỗi trang cho biết thay đổi đi đường nào. Trang qua duyệt dùng một giỏ theo loại đề nghị, gửi ra đề nghị vào hàng chờ chung. Mọi lịch sử mở cùng một hộp đề nghị. Lát này phủ Purpose & đồng ý và Thu thập thông tin; Đăng nhập AuthOM, Đăng nhập & phiên làm ở lát 2, Xoay khoá định danh hoãn.

### B2. Problem Statement

Trang Purpose & đồng ý quyết định trường hồ sơ nào được chia sẻ theo purpose khách đã đồng ý trên ECMP, cho bốn nghiệp vụ gồm Liên kết tài khoản, Đăng nhập SSO và hai nghiệp vụ chia sẻ hồ sơ. Một người sửa là áp ngay cho mọi app, không có người soát và không có lịch sử (quét QC 28/11/2026 mục 3.1). Các trang cấu hình khác qua duyệt nhưng mỗi trang một cách gom và một kiểu lịch sử, nên người vận hành không biết thay đổi đi đường nào và người duyệt phải học nhiều cách (quét QC Q1–Q4).

### B3. Goals & Success Metrics

| Chỉ số | Loại | Cách tính | Nguồn | Baseline | Target | Mốc | Người đo | Đã đo được chưa |
|---|---|---|---|---|---|---|---|---|
| Thay đổi đã áp có người duyệt khác người gửi | Chính | Số thay đổi đã áp ở trang "Qua duyệt hai người" có đề nghị Đã duyệt, người duyệt khác người gửi ÷ tổng số thay đổi đã áp ở các trang đó | Nhật ký hệ thống (nhóm Cấu hình tham số, Đề nghị & phê duyệt) | Purpose: 0% (lưu ngay); Thu thập thông tin: `[CHƯA CÓ]` | 100% | 4 tuần sau ra mắt | PO OneID | Chưa |
| Thay đổi Purpose truy được | Chính | Số thay đổi Purpose có dòng lịch sử đủ người gửi, người duyệt, thời điểm, lý do, Hiện tại → Mới ÷ tổng số thay đổi Purpose | Lịch sử trang Purpose | 0% (không có lịch sử) | 100% | 4 tuần sau ra mắt | PO OneID | Chưa |
| Thời gian chờ duyệt đề nghị cấu hình dùng chung | Guardrail | p50, p90 từ Gửi tới Đã duyệt | Hàng chờ | `[CHƯA CÓ]` | p90 ≤ 2 ngày làm việc `[GIẢ ĐỊNH]` | 4 tuần sau ra mắt | PO OneID | Chưa |
| Đề nghị Bị trả lại để lâu | Guardrail | Số đề nghị dùng chung ở Bị trả lại quá 7 ngày ÷ số đề nghị Bị trả lại (đề nghị không tự hết hạn, quyết định 14) | Hàng chờ | `[CHƯA CÓ]` | ≤ 10% `[GIẢ ĐỊNH]` | 4 tuần sau ra mắt | PO OneID | Chưa |
| Thay đổi Purpose phải đi đường ngoài portal | Guardrail | Số yêu cầu kỹ thuật sửa Purpose trực tiếp / tháng | Yêu cầu kỹ thuật | `[CHƯA CÓ]` | 0 | Hằng tháng | PO OneID | Chưa |

Baseline và target chưa có số ghi vào Open Risks (B15 dòng 3). Cây KPI OneID: chỉ số chính gắn nhánh chất lượng "100% sự kiện consent có bản ghi".

### B4. Business & Process Flows

**AS-IS (ảnh chụp 28/11/2026)**

```mermaid
flowchart LR
  subgraph P[Purpose & đồng ý]
    P1[Sửa trường hoặc mã purpose] --> P2[Lưu ngay<br/>áp cho mọi app] --> P3[Không có lịch sử]
  end
  subgraph T[Thu thập thông tin]
    T1[Sửa, Thêm trường] --> T2[Tab Yêu cầu gom thay đổi] --> T3[Gửi duyệt một lần] --> T4[Hàng chờ chung] --> T5[Lịch sử dạng thẻ theo lô]
  end
```

**TO-BE**

```mermaid
flowchart TD
  A[Người dùng Cấu hình hệ thống<br/>mở trang cấu hình dùng chung] --> B[Nhãn cơ chế đầu trang:<br/>Qua duyệt hai người]
  B --> C[Sửa → Thêm vào thay đổi<br/>kiểm trong trên hiệu lực + giỏ]
  C --> D[Giỏ của loại: N thay đổi chưa gửi]
  D --> E{Loại đang có<br/>đề nghị mở?}
  E -->|Có, không phải của mình bị trả lại| F[Gửi bị chặn<br/>giỏ giữ nguyên]
  E -->|Không| G[Hộp gửi: Trường · Hiện tại · Mới<br/>lý do ≤ 300]
  G --> H{Kiểm lúc gửi:<br/>kiểm trong + ECMP + trường đang dùng}
  H -->|Có dòng lỗi| G
  H -->|ECMP không phản hồi| D
  H -->|Hợp lệ| I[Đề nghị Chờ duyệt<br/>vào hàng chờ chung]
  I --> J{Người duyệt khác người gửi}
  J -->|Phê duyệt: kiểm lại; Purpose qua hộp xác nhận Rủi ro cao| K[Áp dụng]
  J -->|Kiểm lại không đạt| M2[Bị từ chối bởi Hệ thống]
  J -->|Trả lại| L[Bị trả lại → Mở lại để sửa<br/>không hết hạn]
  J -->|Từ chối| M[Bị từ chối]
  K --> N[Lịch sử trang: một dòng, Mở đề nghị]
```

**Vòng đời đề nghị** (theo PRD-C Quy tắc 2, với một bổ sung cho loại dùng chung):

```mermaid
stateDiagram-v2
  [*] --> ChoDuyet: Gửi
  ChoDuyet --> DaDuyet: Phê duyệt (kiểm lại đạt)
  ChoDuyet --> BiTuChoi: Từ chối (người duyệt)
  ChoDuyet --> BiTuChoi: Kiểm lại lúc Phê duyệt không đạt (Hệ thống)
  ChoDuyet --> BiTraLai: Trả lại
  ChoDuyet --> DaRut: Rút
  ChoDuyet --> DaHetHan: Quá 7 ngày từ lúc gửi
  BiTraLai --> ChoDuyet: Gửi lại
  BiTraLai --> DaRut: Rút
  DaDuyet --> [*]
  BiTuChoi --> [*]
  DaRut --> [*]
  DaHetHan --> [*]
```

- Tên trạng thái hiển thị: Chờ duyệt · Bị trả lại · Đã duyệt · Bị từ chối · Đã rút · Đã hết hạn (PRD-C B11.3). "Đã huỷ" không xảy ra với loại dùng chung (không gắn tenant).
- Chuyển bị cấm: Đã duyệt, Bị từ chối, Đã rút, Đã hết hạn không quay lại trạng thái nào; người gửi không chuyển được đề nghị của mình sang Đã duyệt.
- Hạn: 7 ngày `[ĐỐI CHIẾU]` từ lúc gửi hoặc gửi lại (Chờ duyệt). Bị trả lại không hết hạn (quyết định 14). Hết hạn thì giỏ của người gửi không đổi.

### B5. Product Scope

| # | Tính năng | MoSCoW | Quy tắc | Kịch bản |
|---|---|---|---|---|
| 1 | Quy ước nhãn cơ chế; gắn cho Purpose & đồng ý, Thu thập thông tin | Must | 1 | B10.1 |
| 2 | Giỏ dùng chung theo người × loại, thanh giỏ, khối Đề nghị đang mở, Mở lại để sửa | Must | 2, 3 | B10.2, B10.3 |
| 3 | Gửi giỏ: hộp gửi, kiểm lúc gửi, lỗi gửi | Must | 4 | B10.3 |
| 4 | Thẻ loại cho Purpose và đồng ý, Thu thập chung, Danh sách giá trị | Must | 5 | B10.4 |
| 5 | Khối "Nghiệp vụ bị ảnh hưởng" và nhãn "Mở rộng dữ liệu chia sẻ" trong hộp Purpose | Must | 6 | B10.4 |
| 6 | Lịch sử một mẫu ở hai trang, dòng mốc trước ngày ra mắt | Must | 7 | B10.5 |
| 7 | Trang Purpose & đồng ý sau revamp: thao tác vào giỏ, Thêm purpose, luật giữ cấu hình hợp lệ | Must | 8 | B10.2, B10.6 |
| 8 | Trang Thu thập thông tin: bỏ tab Yêu cầu, thao tác vào giỏ, chuyển đổi lúc ra mắt | Must | 9 | B10.2, B10.7 |
| 9 | Lỗi ghi, hết phiên, nhật ký, hai người cùng làm | Must | 10 | B10.6 |
| 10 | Kiểm "trường đang có app dùng" lúc gửi và lúc Phê duyệt | Must | 11 | B10.3, B10.6 |

**Ngoài phạm vi:**
- Đăng nhập AuthOM, Đăng nhập & phiên, gồm nhãn cơ chế của hai trang này `[scheduled PRD-F lát 2]`.
- Xoay khoá định danh, gồm nhãn cơ chế `[scheduled PRD-F lát 3]` (hoãn, quyết định 6).
- Thông số hệ thống, Nhật ký hệ thống, Đối soát IDRS, gồm nhãn cơ chế `[scheduled PRD-G]`.
- Đổi danh sách purpose trên ECMP `[rejected]`: ECMP là nguồn gốc; portal chỉ dùng mã đã có trên ECMP.
- Ô căn cứ pháp lý bắt buộc trong hộp gửi Purpose `[rejected]` cho tới khi Legal trả lời C3.1.

### B6. Assumptions & Constraints

**Giả định:** backend giữ được giỏ và đề nghị cho cấu hình dùng chung như trang tenant `[ĐỐI CHIẾU]` (C1.2); thay đổi Purpose đã duyệt có hiệu lực ngay cho lượt xin đồng ý và chia sẻ kế tiếp `[GIẢ ĐỊNH]`; tab Cấu hình của Thu thập thông tin thuộc loại Thu thập chung `[ĐỐI CHIẾU]` (C1.5).

**Ràng buộc kế thừa:** PRD-B Quy tắc 2–6, 15 (giỏ, lỗi gửi, hết phiên, gửi trùng, gộp khi mở lại); PRD-C Quy tắc 1–9b (thẻ, vòng đời, hàng chờ, hộp, lý do, Rủi ro cao, người gửi, hai người, lỗi ghi); luật lý do S5.

**Quy tắc 1 — Nhãn cơ chế thay đổi**
- **Quy ước (khung chung):** trang cấu hình có một nhãn ở dưới tiêu đề trang, kèm câu khi rê chuột (B11.1). Bộ nhãn:
  - "Qua duyệt hai người": thay đổi đi qua giỏ và đề nghị.
  - "Qua yêu cầu kỹ thuật": trang chỉ xem, đổi qua đội kỹ thuật.
  - "Chỉ xem": trang không có thay đổi.
  - Không có nhãn "Lưu ngay".
- **Lát này gắn nhãn cho đúng hai trang:** Purpose & đồng ý "Qua duyệt hai người"; Thu thập thông tin "Qua duyệt hai người". Câu dẫn cũ của Purpose "Lưu ngay, không qua duyệt." bị bỏ.
- Các trang còn lại không đổi trong lát này: Đăng nhập AuthOM, Đăng nhập & phiên `[scheduled PRD-F lát 2]`; Xoay khoá định danh `[scheduled PRD-F lát 3]`; ba trang Tra cứu & nhật ký `[scheduled PRD-G]`.
- Nguồn gốc: quyết định 1, 2; quét QC Q1. Kịch bản: B10.1.1, B10.1.2.

**Quy tắc 2 — Giỏ dùng chung**
- Mỗi người dùng có **một giỏ cho mỗi loại đề nghị** dùng chung (quyết định 4): Purpose và đồng ý; Thu thập chung; Danh sách giá trị.
- Bấm Sửa, Thêm trường, Thêm purpose, Gỡ… mở hộp sửa; "Thêm vào thay đổi" đưa giá trị mới vào giỏ của loại tương ứng, chưa gửi gì. Kiểm định dạng và kiểm trong (Quy tắc 8, 11) chạy lúc thêm; sai thì không vào giỏ, ô báo lỗi.
- Dòng có thay đổi trong giỏ hiện giá trị mới kèm nhãn "Chưa gửi" và dòng phụ "Đang hiệu lực: <giá trị>" (PRD-B B11.3).
- Thanh giỏ ở đầu nội dung mọi tab của trang, mỗi giỏ có dòng một hàng: "<Tên loại>: N thay đổi chưa gửi" · Xem lại · Gửi đề nghị · Huỷ mọi thay đổi (B11.2). Trang Thu thập thông tin có thể có hai hàng.
- "Huỷ mọi thay đổi" hỏi xác nhận (PRD-B B11.4) rồi làm trống giỏ của loại đó. Bỏ dòng cuối trong hộp gửi cũng làm trống giỏ; hàng giỏ biến mất.
- Giỏ lưu phía server theo người × loại; còn nguyên khi rời trang, đăng nhập lại (như PRD-B Quy tắc 5). Thời hạn giữ giỏ `[CHƯA CÓ]` (cùng câu hỏi của PRD-B).
- Người khác không thấy giỏ của mình: trang của họ không có hàng giỏ, dòng không có nhãn "Chưa gửi".
- **Đảo một thay đổi chưa gửi:** giỏ lưu thay đổi dạng + (thêm) và − (gỡ) cho dòng danh sách (Quy tắc 4). Gỡ một trường đang mang dấu "+ chưa gửi" thì xoá dấu + đó khỏi giỏ, không thêm dấu −; thêm lại một trường đang mang dấu "− chưa gửi" thì xoá dấu − đó. Dòng không còn dấu nào thì rời giỏ; giỏ không còn dòng nào thì hàng giỏ biến mất.
- Nguồn gốc: quyết định 4; PRD-B Quy tắc 2, 5 (S6); quét QC mục 3.2. Kịch bản: B10.2.1, B10.2.5, B10.2.6, B10.2.9–B10.2.12 (gồm 10.2.9b, 10.2.9c), B10.2.19.

**Quy tắc 3 — Giỏ và đề nghị đang mở**
- Một loại dùng chung có thể có nhiều đề nghị mở cùng lúc, của nhiều người (quyết định 14). Nút Gửi đề nghị không bị chặn vì loại đang có đề nghị mở.
- Ở đầu trang, khối "Đề nghị đang mở" (S8) liệt kê mọi đề nghị mở của từng loại: loại, người gửi, Gửi lúc, hạn, Xem; Rút nếu là người gửi.
- Bị trả lại không hết hạn (quyết định 14): đề nghị chờ tới khi người gửi gửi lại hoặc rút.
- Hai đề nghị cùng đổi một trường: mỗi đề nghị lưu giá trị Hiện tại lúc gửi. Đề nghị duyệt sau áp giá trị Mới của nó. Hộp chi tiết của đề nghị duyệt sau có hiện "Hiện tại" đã đổi hay không: giữ hiện trạng `[ĐỐI CHIẾU]` (C1 dòng 12).
- **"Mở lại để sửa" cho loại dùng chung** (mở rộng PRD-C Quy tắc 5, 8, vốn chỉ cho loại tenant):
  - Nút có ở chân hộp cho người gửi khi đề nghị Bị trả lại.
  - Đích: nội dung đề nghị vào giỏ của **chính loại đó** của người gửi; mở trang nguồn trong tab trình duyệt mới. Purpose và đồng ý mở trang Purpose & đồng ý, tab Trường theo purpose. Thu thập chung mở trang Thu thập thông tin, tab Thư viện trường. Danh sách giá trị mở tab Danh sách giá trị.
  - Giỏ của loại đó đã có dòng: hiện hộp gộp như PRD-B Quy tắc 15 (câu PRD-B B11.32; trường có ở cả hai giữ giá trị trong giỏ và đánh dấu dòng).
  - Giỏ gắn với đề nghị Bị trả lại thì gửi là gửi lại chính đề nghị đó; hàng giỏ ghi "Đang sửa đề nghị bị trả lại · Xem" (PRD-B B11.36). Giỏ được gỡ khi gửi lại thành công, Huỷ mọi thay đổi hoặc đề nghị Rút.
- Hai người cùng có giỏ cho một loại: mỗi người gửi giỏ của mình thành một đề nghị riêng.
- Nguồn gốc: quyết định 4, 14; PRD-B Quy tắc 3, 15; PRD-C Quy tắc 5, 8. Kịch bản: B10.3.4–B10.3.6b, B10.3.10, B10.3.11.

**Quy tắc 4 — Gửi giỏ**
- "Xem lại" hoặc "Gửi đề nghị" mở hộp gửi của loại: bảng Trường · Hiện tại · Mới · (Bỏ), nhóm theo tab; ô Lý do bắt buộc, tối đa 300 ký tự, có bộ đếm.
- Không gửi được khi mọi dòng có Mới bằng Hiện tại: nút Gửi tắt, câu PRD-C B11.12.
- Bấm Gửi đề nghị, hệ thống kiểm theo thứ tự:
  1. **Kiểm trong trên cả tập** (giá trị đang hiệu lực lúc gửi cộng mọi dòng trong giỏ): luật Quy tắc 8 (Purpose) và Quy tắc 11 (trường đang có app dùng). Dòng vi phạm luật Quy tắc 8 báo câu của luật (B11.12, B11.13, B11.14, B11.22) và nút "Sửa"; dòng vi phạm Quy tắc 11 báo B11.17 và nút "Bỏ". Không tạo đề nghị; giỏ giữ nguyên.
  2. **Loại Purpose và đồng ý:** mọi mã purpose mới có trên ECMP. Mã không có: dòng báo B11.5 và nút "Sửa"; không tạo đề nghị. ECMP không phản hồi: câu B11.6; không tạo đề nghị; giỏ giữ nguyên.
- Hợp lệ: tạo **một** đề nghị của loại, người gửi là người dùng; làm trống giỏ; câu B11.4.
- Gửi không ghi được (mất kết nối, backend lỗi): không tạo đề nghị, giỏ giữ nguyên, hộp gửi giữ lý do; câu PRD-B B11.30.
- Hết phiên đăng nhập lúc gửi: không tạo đề nghị; câu PRD-B B11.31; giỏ đã lưu phía server nên còn nguyên sau khi đăng nhập lại; lý do đã gõ không được giữ `[ĐỐI CHIẾU]`.
- Sau khi bấm Gửi đề nghị, nút tắt tới khi có kết quả; bấm nhiều lần chỉ tạo một đề nghị (PRD-B Quy tắc 15).
- Giá trị đang hiệu lực đổi sau khi thêm vào giỏ (một đề nghị khác cùng loại vừa được duyệt): như PRD-B Quy tắc 6, câu PRD-B B11.8. Dòng hiện ba giá trị: "Lúc thêm vào thay đổi", "Đang hiệu lực", "Mới". Với dòng danh sách (trường của một purpose, mã của một nghiệp vụ), giỏ lưu **thay đổi** (+ thêm, − gỡ), không lưu cả danh sách: Mới luôn bằng Đang hiệu lực áp các dấu + và −. Ba giá trị là ba danh sách tương ứng. Phải chọn "Giữ giá trị mới" hoặc "Bỏ" trước khi gửi; sau đó kiểm trong trên cả tập vẫn chạy.
- Nguồn gốc: PRD-B Quy tắc 4, 6, 15; kiểm mã ECMP cùng mẫu kiểm mã ECMP của trang tenant. Kịch bản: B10.3.1–B10.3.3, B10.3.7–B10.3.9, B10.3.12, B10.3.13, B10.6.1, B10.6.6, B10.6.7.

**Quy tắc 5 — Thẻ loại** (thay dòng "Cấu hình dùng chung: giữ hiện trạng" của PRD-C Quy tắc 1 cho ba loại này; các loại dùng chung khác giữ dòng cũ)

| Cột | Purpose và đồng ý (loại mới) | Thu thập chung (loại hiện có) | Danh sách giá trị (loại hiện có) |
|---|---|---|---|
| Nhóm | Cấu hình dùng chung | Cấu hình dùng chung | Cấu hình dùng chung |
| Đối tượng | "Purpose & đồng ý" | "Thư viện trường thu thập" | "Danh sách giá trị" |
| Gửi · Duyệt | Cấu hình hệ thống · Cấu hình hệ thống, khác người gửi `[ĐỐI CHIẾU]` | Như bên trái | Như bên trái |
| Thao tác người duyệt | Phê duyệt · Trả lại · Từ chối | Như bên trái | Như bên trái |
| Thao tác người gửi | Rút; Mở lại để sửa khi Bị trả lại (Quy tắc 3) | Như bên trái | Như bên trái |
| Rủi ro | **Cao**, mọi đề nghị (quyết định 1, 9) | Thường (quyết định 9) | Thường |
| Hạn chờ duyệt | 7 ngày `[ĐỐI CHIẾU]`; Bị trả lại 7 ngày (quyết định 12) | Như bên trái | Như bên trái |
| 1 đề nghị mở | Có, theo loại | Có, theo loại | Có, theo loại |
| Tự huỷ khi tenant ngưng | Không áp | Không áp | Không áp |
| Thi hành | Không | Không | Không |
| Kiểm lại lúc Phê duyệt | Luật Quy tắc 8 | Luật Quy tắc 11 | Không |
| Khối đặc thù | "Nghiệp vụ bị ảnh hưởng" (Quy tắc 6) | "App đang dùng" cho dòng Sửa, Xoá trường | "Dùng trong trường" cho dòng Sửa |
| Ai xem | Mọi vai trò mở được hàng chờ | Như bên trái | Như bên trái |
| Quy mô trên dòng hàng chờ | "N thay đổi" | "N thay đổi" | "N thay đổi" |

- Phê duyệt đề nghị Purpose mở hộp xác nhận Rủi ro cao (PRD-C Quy tắc 7) với câu tác động B11.8.
- Nguồn gốc: quyết định 1, 4, 5, 9, 10, 12; PRD-C Quy tắc 1, quyết định 8, 17. Kịch bản: B10.4.

**Quy tắc 6 — Hộp đề nghị Purpose: bảng thay đổi và khối "Nghiệp vụ bị ảnh hưởng"**
- Hộp theo khung PRD-C Quy tắc 5. Bảng Thay đổi có hai nhóm:
  - "Trường theo purpose": mỗi purpose có thay đổi một dòng: purpose · danh sách trường Hiện tại · danh sách trường Mới. Trường thêm đánh dấu "+", trường gỡ đánh dấu "−". Purpose mới: Hiện tại ghi "Chưa có". Purpose bị gỡ: Mới ghi "Gỡ purpose".
  - "Purpose theo nghiệp vụ": mỗi nghiệp vụ có thay đổi một dòng: nghiệp vụ · danh sách mã Hiện tại · danh sách mã Mới.
- Dòng purpose có ít nhất một trường "+" mang nhãn "Mở rộng dữ liệu chia sẻ". Có ít nhất một dòng như vậy thì dưới bảng hiện câu nhắc B11.9.
- Khối "Nghiệp vụ bị ảnh hưởng": liệt kê mọi nghiệp vụ dùng ít nhất một purpose có dòng thay đổi, hoặc có danh sách mã đổi; mỗi dòng: tên nghiệp vụ · purpose liên quan.
- Hộp chỉ hiện tên trường và mã, không hiện dữ liệu khách.
- Nguồn gốc: quyết định 1; A3 góc pháp lý. Kịch bản: B10.4.1, B10.4.3, B10.4.7.

**Quy tắc 7 — Lịch sử một mẫu**
- Trang qua duyệt có tab "Lịch sử". Purpose & đồng ý thêm tab này; Thu thập thông tin đổi dạng thẻ theo lô sang bảng.
- Cột: Gửi lúc · Loại · Quy mô ("N thay đổi") · Người gửi (tên) · Người duyệt (tên, hoặc "Hệ thống", trống khi chưa có) · Trạng thái (bộ chữ PRD-C Quy tắc 2) · Lý do gửi (rút gọn) · "Mở đề nghị" (mở hộp khung chung PRD-C Quy tắc 5, chỉ xem).
- Sắp xếp mới nhất trước; lọc theo Loại, Trạng thái. Người hiện bằng tên (giải P-05 ở trang này).
- Purpose: dòng cuối bảng là dòng mốc B11.10 (thay đổi trước ngày ra mắt không có bản ghi).
- Thu thập thông tin: lô cũ (Đã duyệt, Đã rút) hiện thành dòng bảng như trên `[ĐỐI CHIẾU]` dữ liệu cũ đủ cột (C1.8).
- Không tải được: câu B11.11 và nút "Thử lại". Chưa có dòng nào (Purpose ngày đầu): chỉ dòng mốc.
- Nguồn gốc: quét QC Q3, Q4, Q5. Kịch bản: B10.5.

**Quy tắc 8 — Trang Purpose & đồng ý sau revamp**
- Giữ hai tab hiện có "Trường theo purpose", "Purpose theo nghiệp vụ"; thêm tab "Lịch sử".
- Tab Trường theo purpose. Mọi thao tác đưa vào giỏ Purpose và đồng ý:
  - "Thêm purpose" (quyết định 13): nhập mã purpose và chọn ít nhất một trường. Mã trùng purpose đã có trên trang thì báo B11.19. Mã được kiểm trên ECMP lúc gửi (Quy tắc 4).
  - "Thêm trường" trên dòng purpose: danh sách chọn ẩn trường đã có trong purpose (tính cả giỏ).
  - Gỡ từng trường (nút × trên chip trường; `[ĐỐI CHIẾU]` bản hiện tại có gỡ từng trường không, C1.10).
  - "Gỡ purpose".
- Tab Purpose theo nghiệp vụ: "Sửa" mở hộp chọn mã purpose cho nghiệp vụ, **chỉ chọn từ purpose có trên trang** (gồm purpose mới trong giỏ); không gõ mã tự do (quyết định 13).
- **Luật giữ cấu hình hợp lệ** (Must). Cả bốn luật tính trên **giá trị đang hiệu lực cộng mọi dòng trong giỏ**, chạy ở ba lúc: thêm vào giỏ (sai thì không vào giỏ, ô báo lỗi), gửi (Quy tắc 4 bước 1), Phê duyệt (tính trên giá trị đang hiệu lực lúc duyệt cộng các dòng của đề nghị):
  - Nghiệp vụ phải còn ít nhất một mã purpose (B11.12).
  - Không gỡ purpose đang được nghiệp vụ nào dùng (B11.13).
  - Purpose phải còn ít nhất một trường (B11.14).
  - Mọi mã trong danh sách của một nghiệp vụ phải là purpose có trên trang, tính trên hiệu lực cộng giỏ (B11.22). Luật này chặn ca bỏ dòng "Thêm purpose" trong khi một dòng nghiệp vụ trong giỏ vẫn chọn purpose đó. Lúc bấm "Bỏ" dòng Thêm purpose mà giỏ còn dòng nghiệp vụ chọn mã đó: không bỏ, dòng báo B11.22. "Huỷ mọi thay đổi" xoá cả hai nên không vi phạm.
- Kiểm lúc Phê duyệt không đạt: không áp đề nghị, kể cả các dòng khác; đề nghị chuyển **Bị từ chối**, người thực hiện "Hệ thống", lý do là câu của luật vi phạm; người duyệt thấy B11.15 trong hộp; người gửi thấy lý do ở tab Của tôi; giỏ của người gửi không đổi. (Lúc duyệt chỉ có thể không đạt khi giá trị đang hiệu lực đổi ngoài portal, vì loại này chỉ có 1 đề nghị mở `[ĐỐI CHIẾU]`.)
- Nguồn gốc: quyết định 1, 13; câu dẫn trang "Khách phải đồng ý ít nhất một mã trong danh sách … thì nghiệp vụ mới chạy" (quét QC mục 3.1). Kịch bản: B10.2.1–B10.2.4, B10.2.7, B10.2.13–B10.2.17, B10.2.19, B10.3.12, B10.3.15, B10.6.8.

**Quy tắc 9 — Trang Thu thập thông tin sau revamp**
- Giữ tab Thư viện trường, Danh sách giá trị, Cấu hình, Lịch sử; **bỏ tab Yêu cầu** (quyết định 8). Chức năng của tab này chuyển sang thanh giỏ và khối Đề nghị đang mở ở đầu trang (Quy tắc 2, 3).
- Thư viện trường, Cấu hình: Sửa, Thêm trường, Xoá khỏi thư viện vào giỏ Thu thập chung. Danh sách giá trị: Sửa vào giỏ Danh sách giá trị.
- Nút Xoá chỉ hiện khi chưa app nào dùng trường (giữ hiện trạng, quét QC mục 3.2); kiểm lại lúc gửi và lúc duyệt theo Quy tắc 11. Trường gắn nhãn "Không dùng được" giữ hiện trạng `[ĐỐI CHIẾU]` ý nghĩa nhãn.
- **Chuyển đổi lúc ra mắt** `[ĐỐI CHIẾU]` bản hiện tại gom theo người hay chung (C1.9):
  - Thay đổi đã gom ở tab Yêu cầu mà chưa gửi: chuyển thành dòng trong giỏ của người đã thêm, theo loại (Thu thập chung hoặc Danh sách giá trị). Lần đầu người đó mở trang thấy thông báo B11.20. Nếu bản hiện tại gom chung, không theo người: chuyển vào giỏ của người thêm dòng gần nhất `[GIẢ ĐỊNH]`.
  - Đề nghị đang mở từ trước (Chờ duyệt, Bị trả lại): giữ nguyên tới khi đóng; khối Đề nghị đang mở liệt kê đủ.
- Nguồn gốc: quyết định 4, 8; quét QC mục 3.2, Q2. Kịch bản: B10.2.5, B10.2.6, B10.2.18, B10.7.

**Quy tắc 10 — Lỗi ghi, hết phiên, nhật ký, hai người cùng làm**
- Lưu vào giỏ không được: dòng không vào giỏ, hộp sửa giữ giá trị vừa nhập, câu PRD-B B11.7.
- Hết phiên đăng nhập lúc thêm vào giỏ: không vào giỏ; câu PRD-B B11.31.
- Lỗi gửi, hết phiên lúc gửi: Quy tắc 4.
- Quyết định duyệt không ghi được, hết phiên lúc duyệt, hai người cùng xử lý một đề nghị: theo PRD-C Quy tắc 9, 9b.
- **Nhật ký hệ thống không ghi được** (đề xuất, `[ĐỐI CHIẾU]` cách ghi nhật ký hiện có, C1.11): sự kiện gửi, Phê duyệt, Trả lại, Từ chối, Rút ghi cùng lúc với đề nghị. Không ghi được nhật ký thì thao tác không được ghi: đề nghị không tạo (gửi) hoặc trạng thái không đổi (quyết định), giỏ và lý do giữ nguyên; câu PRD-B B11.30 (gửi) hoặc PRD-C B11.30 (quyết định).
- Nguồn gốc: PRD-B Quy tắc 5, 15; PRD-C Quy tắc 9, 9b; B9 (100% sự kiện có bản ghi). Kịch bản: B10.6.2–B10.6.7.

**Quy tắc 11 — Trường đang có app dùng (Must)**
- Dòng "Xoá khỏi thư viện" chỉ hợp lệ khi trường chưa có app nào dùng. Kiểm ở ba lúc (quyết định 10):
  - Thêm vào giỏ: nút Xoá không hiện khi trường có app dùng (hiện trạng).
  - Gửi: trường đã có app dùng (tenant gắn trường sau khi thêm vào giỏ) thì dòng báo B11.17 và nút "Bỏ"; không tạo đề nghị.
  - Phê duyệt: trường đã có app dùng thì không áp đề nghị, kể cả các dòng khác; đề nghị chuyển **Bị từ chối**, người thực hiện "Hệ thống", lý do "Trường <tên> đang được <N> app dùng."; người duyệt thấy B11.15; người gửi thấy lý do ở tab Của tôi; giỏ của người gửi không đổi.
- Nguồn gốc: quyết định 10; cùng mẫu PRD-B Quy tắc 4 (kiểm lại deeplink lúc Phê duyệt). `[ĐỐI CHIẾU]` hành vi hiện có. Kịch bản: B10.3.9, B10.6.4.

**B6.4 Quyền theo vai trò × hành động** (vai trò theo ảnh chụp 27/11/2026, `[ĐỐI CHIẾU]` cho trang dùng chung, C1.3)

| Vai trò | Hành động | Cần ai duyệt | Nguồn |
|---|---|---|---|
| Mọi vai trò | Xem hai trang, nhãn cơ chế, Lịch sử, mở hộp đề nghị | Không | Vision đề xuất, `[ĐỐI CHIẾU]` |
| Cấu hình hệ thống | Thêm vào giỏ, bỏ dòng, huỷ giỏ của mình | Không | Quyết định 5 |
| Cấu hình hệ thống | Gửi giỏ thành đề nghị; Rút; Mở lại để sửa đề nghị của mình | Người duyệt khác người gửi | Quyết định 5; BR-014 (theo ảnh chụp 14/11) |
| Cấu hình hệ thống, không phải người gửi | Phê duyệt, Trả lại, Từ chối | — | Quyết định 5; PRD-C Quy tắc 5 |
| Chỉ đọc, Quản trị nội dung, Xử lý ca, Duyệt ca | Không thấy nút Sửa, thanh giỏ | — | Vision đề xuất, `[ĐỐI CHIẾU]` |

### B7. Phụ thuộc giữa Epic

`[ĐỐI CHIẾU]` Epic chứa các trang Cấu hình dùng chung. Gói phụ thuộc hợp đồng đề nghị của PRD-C và giỏ của PRD-B (đã chốt ở Lab). Ảnh hưởng chéo (C1.6):
- PRD-C Quy tắc 1: thay một dòng bằng ba dòng thẻ.
- PRD-C Quy tắc 2: chuyển Chờ duyệt → Bị từ chối bởi "Hệ thống" cho Purpose và đồng ý, Thu thập chung. (Hạn 7 ngày của Bị trả lại bỏ 09/12, quyết định 14.)
- PRD-C Quy tắc 5, 8: "Mở lại để sửa" mở rộng cho loại dùng chung, đích là giỏ của loại và trang cấu hình.
- TRANG-THAI S1, S2, S6, S9, S10.

### B8. Dependencies & Integrations

| Hệ thống | Dùng để | Khi lỗi |
|---|---|---|
| ECMP | Kiểm mã purpose lúc gửi; nguồn gốc consent | Không tạo đề nghị, giỏ giữ nguyên, câu B11.6 (fail-closed) |
| OneID Core | Lưu cấu hình purpose, thư viện trường; lưu giỏ, đề nghị; đếm app dùng trường | Lưu giỏ lỗi: PRD-B B11.7; gửi lỗi: PRD-B B11.30 |
| Nhật ký hệ thống | Ghi sự kiện gửi, duyệt, trả lại, từ chối, rút | Không ghi được thì thao tác không được ghi; câu PRD-B B11.30 hoặc PRD-C B11.30 (Quy tắc 10, đề xuất `[ĐỐI CHIẾU]`) |

### B9. Non-Functional Requirements

- NFR đã duyệt: `[ĐỐI CHIẾU]` `docs/architecture/nfr.md`.
- Đề xuất: thay đổi Purpose đã duyệt có hiệu lực cho lượt xin đồng ý kế tiếp trong vòng 1 phút `[GIẢ ĐỊNH]`; mọi sự kiện gửi, duyệt, trả lại, từ chối, rút, hết hạn có bản ghi nhật ký (100%, Quy tắc 10); hộp đề nghị không hiện dữ liệu khách.

### B10. Kịch bản nghiệm thu nghiệp vụ

**Dữ liệu giả.** Người: anh Nam (Cấu hình hệ thống, gửi), chị Lan (Cấu hình hệ thống, duyệt), anh Hùng (Cấu hình hệ thống, người thứ ba), anh Tú (Chỉ đọc).

Purpose và trường (DATA_SHARING, LINK_ACCOUNT theo ảnh chụp; các dòng SHARE_* là dữ liệu giả vì ảnh chụp không liệt kê trường):

| Purpose | Trường |
|---|---|
| DATA_SHARING | Ngày sinh, Email, Họ tên, Giới tính, CCCD, SĐT |
| LINK_ACCOUNT | Ngày sinh, Email, Họ tên, SĐT |
| SHARE_EMAIL | Email |
| SHARE_FULL_NAME | Họ tên |
| SHARE_NATIONAL_ID | CCCD |
| SHARE_PHONE | SĐT |
| SHARE_GENDER (giả, không nghiệp vụ nào dùng) | Giới tính, Ngày sinh |

Nghiệp vụ (theo ảnh chụp): Liên kết tài khoản → LINK_ACCOUNT; Chia sẻ hồ sơ từ app tới OneID → DATA_SHARING, SHARE_EMAIL, SHARE_FULL_NAME, SHARE_NATIONAL_ID, SHARE_PHONE; Chia sẻ hồ sơ từ OneID tới app khác → như trên; Đăng nhập SSO → LINK_ACCOUNT.

Mã giả không có trên ECMP: SHARE_ADDRESS. Trường thư viện giả: "Nghề nghiệp" (chưa app nào dùng), "Thu nhập" (2 app dùng).

**10.1 Nhãn cơ chế**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.1.1 | Happy | Anh Nam ở menu | Mở Purpose & đồng ý | Nhãn "Qua duyệt hai người" dưới tiêu đề; không còn câu "Lưu ngay, không qua duyệt."; rê chuột thấy B11.1 |
| 10.1.2 | Happy | Anh Nam ở menu | Mở Thu thập thông tin | Nhãn "Qua duyệt hai người"; tab: Thư viện trường, Danh sách giá trị, Cấu hình, Lịch sử; không có tab Yêu cầu |

**10.2 Thêm vào giỏ**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.2.1 | Happy | Giỏ Purpose trống; hộp Thêm trường của SHARE_EMAIL đã chọn "Họ tên" | Anh Nam bấm "Thêm vào thay đổi" | Chip "Họ tên" nhãn "Chưa gửi"; thanh giỏ "Purpose và đồng ý: 1 thay đổi chưa gửi" |
| 10.2.2 | Error | Nghiệp vụ Liên kết tài khoản chỉ có LINK_ACCOUNT; hộp Sửa đã bỏ LINK_ACCOUNT | Anh Nam bấm "Thêm vào thay đổi" | Không vào giỏ; ô báo B11.12 |
| 10.2.3 | Error | LINK_ACCOUNT dùng cho Liên kết tài khoản và Đăng nhập SSO | Anh Nam bấm "Gỡ purpose" ở LINK_ACCOUNT | Không vào giỏ; B11.13 nêu hai nghiệp vụ |
| 10.2.4 | Error | SHARE_PHONE chỉ có SĐT | Anh Nam bấm × trên chip SĐT | Không vào giỏ; B11.14 |
| 10.2.5 | Happy | Thu thập thông tin, hai giỏ trống; hộp Sửa mô tả "Nghề nghiệp" đã nhập | Anh Nam bấm "Thêm vào thay đổi" | Thanh giỏ một hàng "Thu thập chung: 1 thay đổi chưa gửi" |
| 10.2.6 | Happy | Như 10.2.5; hộp Sửa một danh sách giá trị đã nhập | Anh Nam bấm "Thêm vào thay đổi" | Thanh giỏ hai hàng: Thu thập chung 1, Danh sách giá trị 1 |
| 10.2.7 | Error | Anh Tú (Chỉ đọc) | Mở Purpose & đồng ý | Không có nút Thêm trường, Thêm purpose, Sửa, Gỡ; không có thanh giỏ |
| 10.2.8 | Alt | Giỏ Purpose của anh Nam có 1 dòng | Anh Nam đăng xuất rồi đăng nhập lại, mở trang | Giỏ còn 1 dòng |
| 10.2.9 | Happy | Giỏ Purpose của anh Nam có 2 dòng | Anh Nam bấm "Huỷ mọi thay đổi" | Hộp xác nhận PRD-B B11.4 ("Huỷ 2 thay đổi chưa gửi?…"), nút "Huỷ thay đổi", "Quay lại"; giỏ chưa đổi |
| 10.2.9b | Happy | Hộp xác nhận của 10.2.9 đang mở | Anh Nam bấm "Huỷ thay đổi" | Giỏ trống; hàng giỏ biến mất; chip về giá trị đang hiệu lực |
| 10.2.9c | Alt | Hộp xác nhận của 10.2.9 đang mở | Anh Nam bấm "Quay lại" | Hộp đóng; giỏ còn 2 dòng |
| 10.2.10 | Happy | Hộp gửi của giỏ Purpose có 1 dòng | Anh Nam bấm "Bỏ" ở dòng đó | Giỏ trống; hộp gửi đóng; hàng giỏ biến mất |
| 10.2.11 | Alt | Giỏ Purpose của anh Nam có 1 dòng | Anh Hùng mở Purpose & đồng ý | Không có hàng giỏ; không có nhãn "Chưa gửi" |
| 10.2.12 | Error | SHARE_EMAIL có Email; giỏ đã có "+ Họ tên" | Anh Nam mở hộp Thêm trường của SHARE_EMAIL | Danh sách chọn không có Email, Họ tên |
| 10.2.13 | Happy | SHARE_GENDER không nghiệp vụ nào dùng | Anh Nam bấm "Gỡ purpose" ở SHARE_GENDER | Vào giỏ; dòng SHARE_GENDER nhãn "Chưa gửi", ghi "Gỡ purpose" |
| 10.2.14 | Happy | SHARE_GENDER có Giới tính, Ngày sinh | Anh Nam bấm × trên chip Ngày sinh | Vào giỏ; chip Ngày sinh gạch ngang, nhãn "Chưa gửi" |
| 10.2.15 | Error | SHARE_GENDER có Giới tính, Ngày sinh; giỏ đã có "− Ngày sinh" | Anh Nam bấm × trên chip Giới tính | Không vào giỏ; B11.14 (luật tính trên hiệu lực cộng giỏ) |
| 10.2.16 | Happy | Hộp Thêm purpose: mã "SHARE_DOB", trường "Ngày sinh" | Anh Nam bấm "Thêm vào thay đổi" | Dòng SHARE_DOB mới nhãn "Chưa gửi"; mã SHARE_DOB có trong danh sách chọn của tab Purpose theo nghiệp vụ |
| 10.2.17 | Error | Hộp Thêm purpose: mã "SHARE_EMAIL" | Anh Nam bấm "Thêm vào thay đổi" | Không vào giỏ; B11.19 |
| 10.2.18 | Happy | Tab Cấu hình của Thu thập thông tin; hộp Sửa một ô đã nhập | Anh Nam bấm "Thêm vào thay đổi" | Vào giỏ Thu thập chung `[ĐỐI CHIẾU]` (C1.5) |
| 10.2.19 | Alt | Giỏ Purpose chỉ có SHARE_EMAIL "+ Họ tên" (chip Họ tên nhãn "Chưa gửi") | Anh Nam bấm × trên chip Họ tên | Dấu + bị xoá, không thêm dấu −; giỏ trống; hàng giỏ biến mất; SHARE_EMAIL về "Email" |

**10.3 Gửi giỏ**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.3.1 | Happy | Giỏ Purpose: SHARE_EMAIL "+ Họ tên"; lý do "Đối tác cần họ tên khi chia sẻ email" | Anh Nam bấm Gửi đề nghị | Đề nghị "Cấu hình dùng chung · Purpose và đồng ý · 1 thay đổi", Chờ duyệt, Rủi ro cao; giỏ trống; câu B11.4 |
| 10.3.2 | Error | Giỏ Purpose: Thêm purpose SHARE_ADDRESS (trường Địa chỉ email) | Anh Nam bấm Gửi đề nghị | Không tạo đề nghị; dòng SHARE_ADDRESS báo B11.5 và nút "Sửa"; giỏ giữ nguyên |
| 10.3.3 | Error | ECMP không phản hồi; giỏ Purpose có 1 dòng, lý do đã nhập | Anh Nam bấm Gửi đề nghị | Không tạo đề nghị; câu B11.6; giỏ và lý do giữ nguyên |
| 10.3.4 | Alt | Đề nghị Purpose của chị Lan Chờ duyệt | Anh Nam thêm một dòng vào giỏ Purpose rồi bấm Gửi đề nghị | Gửi được; hàng chờ có hai đề nghị Purpose Chờ duyệt; khối Đề nghị đang mở liệt kê cả hai (quyết định 14) |
| 10.3.5 | Alt | Như 10.3.4; giỏ Danh sách giá trị của anh Nam có 1 dòng | Anh Nam bấm Gửi ở hàng Danh sách giá trị | Gửi được |
| 10.3.6 | Happy | Đề nghị Purpose của anh Nam Bị trả lại; giỏ Purpose của anh Nam trống | Anh Nam bấm "Mở lại để sửa" trong hộp | Tab mới mở Purpose & đồng ý, tab Trường theo purpose; nội dung đề nghị vào giỏ Purpose; hàng giỏ ghi "Đang sửa đề nghị bị trả lại · Xem" |
| 10.3.6b | Happy | Sau 10.3.6, đã sửa một dòng, lý do đã nhập | Anh Nam bấm Gửi đề nghị | Gửi lại chính đề nghị đó, về Chờ duyệt; lịch sử đề nghị có "Gửi lại" |
| 10.3.7 | Error | Giỏ có 1 dòng, mất kết nối | Anh Nam bấm Gửi đề nghị | Không tạo đề nghị; câu PRD-B B11.30; giỏ và lý do còn nguyên |
| 10.3.8 | Error | Giỏ Purpose của anh Nam: SHARE_EMAIL "+ Họ tên". Sau đó đề nghị của anh Hùng thêm Họ tên vào SHARE_EMAIL được duyệt; anh Nam đã chọn "Giữ giá trị mới" ở hộp gửi (Đang hiệu lực "Email, Họ tên", Mới "Email, Họ tên") | Anh Nam xem nút Gửi đề nghị | Nút Gửi tắt, không tạo được đề nghị; câu PRD-C B11.12 |
| 10.3.9 | Error | Giỏ Thu thập chung: Xoá "Nghề nghiệp"; sau khi thêm vào giỏ, một tenant được duyệt gắn "Nghề nghiệp" | Anh Nam bấm Gửi đề nghị | Không tạo đề nghị; dòng báo B11.17 và nút "Bỏ" |
| 10.3.10 | Edge | Đề nghị Purpose của anh Nam Bị trả lại lúc 09:00 ngày 01/12; anh Nam chưa gửi lại | Mở hộp lúc 09:01 ngày 08/12 | Đề nghị vẫn Bị trả lại, không chuyển Đã hết hạn (quyết định 14); ô Hạn để trống |
| 10.3.11 | Alt | Như 10.3.10; giỏ Purpose của chị Lan có 1 dòng | Chị Lan bấm Gửi đề nghị | Gửi được; đề nghị mới Chờ duyệt; đề nghị Bị trả lại của anh Nam giữ nguyên |
| 10.3.12 | Edge | Dữ liệu riêng cho ca này: Đăng nhập SSO có LINK_ACCOUNT, SHARE_EMAIL. Giỏ của anh Nam: Đăng nhập SSO "− SHARE_EMAIL" (hợp lệ lúc thêm). Sau đó đề nghị của anh Hùng bỏ LINK_ACCOUNT khỏi Đăng nhập SSO được duyệt; anh Nam đã chọn "Giữ giá trị mới" ở hộp gửi (Đang hiệu lực "SHARE_EMAIL", Mới trống) | Anh Nam bấm Gửi đề nghị | Không tạo đề nghị; dòng Đăng nhập SSO báo B11.12 (kiểm trên cả tập lúc gửi) |
| 10.3.13 | Error | Giỏ có 1 dòng; phiên đăng nhập đã hết | Anh Nam bấm Gửi đề nghị | Không tạo đề nghị; câu PRD-B B11.31; đăng nhập lại thấy giỏ còn 1 dòng |
| 10.3.14 | Edge | Hộp gửi hợp lệ | Anh Nam bấm Gửi đề nghị hai lần liên tiếp | Chỉ một đề nghị được tạo; nút Gửi tắt sau lần bấm đầu |
| 10.3.15 | Error | Giỏ Purpose: "Thêm purpose SHARE_DOB (Ngày sinh)" và Đăng nhập SSO "+ SHARE_DOB"; hộp gửi đang mở | Anh Nam bấm "Bỏ" ở dòng Thêm purpose SHARE_DOB | Dòng không bị bỏ; báo B11.22 nêu nghiệp vụ Đăng nhập SSO |

**10.4 Duyệt**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.4.1 | Happy | Đề nghị Purpose của anh Nam (10.3.1) | Chị Lan mở hộp | Huy hiệu Rủi ro cao; nhóm "Trường theo purpose": SHARE_EMAIL · Email · Email, + Họ tên, nhãn "Mở rộng dữ liệu chia sẻ"; câu nhắc B11.9; khối Nghiệp vụ bị ảnh hưởng: hai nghiệp vụ chia sẻ hồ sơ |
| 10.4.2 | Happy | Hộp của 10.4.1 đang mở | Chị Lan bấm Phê duyệt | Hộp xác nhận tiêu đề PRD-C B11.7, câu tác động B11.8 |
| 10.4.2b | Happy | Hộp xác nhận của 10.4.2 | Chị Lan bấm Phê duyệt | Áp; câu PRD-C B11.9; SHARE_EMAIL có Email, Họ tên; Lịch sử có dòng Đã duyệt |
| 10.4.3 | Alt | Đề nghị Purpose chỉ đổi danh sách mã của Đăng nhập SSO | Chị Lan mở hộp | Nhóm "Purpose theo nghiệp vụ"; khối Nghiệp vụ bị ảnh hưởng: Đăng nhập SSO; không có nhãn Mở rộng dữ liệu chia sẻ; vẫn Rủi ro cao |
| 10.4.4 | Error | Đề nghị Purpose của anh Nam Chờ duyệt | Anh Nam mở hộp | Chân hộp chỉ có "Rút"; câu PRD-C B11.5 |
| 10.4.5 | Happy | Đề nghị Thu thập chung sửa mô tả "Nghề nghiệp" | Chị Lan bấm Phê duyệt trên dòng hàng chờ | Áp ngay, không hộp xác nhận (Rủi ro thường) |
| 10.4.6 | Alt | Đề nghị Purpose Chờ duyệt; hộp Trả lại có lý do 20 ký tự | Chị Lan bấm Trả lại | Bị trả lại; anh Nam thấy nhãn "Cần sửa" ở tab Của tôi |
| 10.4.7 | Alt | Đề nghị Purpose: Thêm purpose SHARE_DOB (Ngày sinh); Gỡ purpose SHARE_GENDER | Chị Lan mở hộp | Dòng SHARE_DOB: Hiện tại "Chưa có", Mới "+ Ngày sinh", nhãn "Mở rộng dữ liệu chia sẻ"; dòng SHARE_GENDER: Mới "Gỡ purpose" |

**10.5 Lịch sử**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.5.1 | Happy | Sau 10.4.2b | Anh Tú mở tab Lịch sử của Purpose | Dòng: Gửi lúc · Purpose và đồng ý · 1 thay đổi · Anh Nam · Chị Lan · Đã duyệt · lý do · Mở đề nghị; người hiện bằng tên |
| 10.5.2 | Happy | Như trên | Anh Tú bấm "Mở đề nghị" | Mở hộp khung chung, không có nút quyết định |
| 10.5.3 | Edge | Purpose ngày đầu ra mắt | Mở tab Lịch sử | Chỉ có dòng mốc B11.10 |
| 10.5.4 | Error | Lịch sử không tải được | Mở tab Lịch sử | Câu B11.11 và nút "Thử lại" |
| 10.5.5 | Alt | Thu thập thông tin có lô cũ "Thư viện trường: 3 thay đổi", Đã rút | Mở tab Lịch sử | Lô cũ hiện thành một dòng bảng, Quy mô "3 thay đổi", Đã rút |

**10.6 Lỗi, kiểm lại lúc duyệt, đồng thời**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.6.1 | Edge | Giỏ của anh Nam: SHARE_EMAIL "+ Họ tên" (lúc thêm SHARE_EMAIL có Email). Sau đó đề nghị của anh Hùng thêm Ngày sinh vào SHARE_EMAIL được duyệt | Anh Nam mở hộp gửi | Dòng SHARE_EMAIL đánh dấu PRD-B B11.8; ba giá trị: Lúc thêm vào thay đổi "Email"; Đang hiệu lực "Email, Ngày sinh"; Mới "Email, Ngày sinh, + Họ tên"; nút Gửi tắt tới khi chọn Giữ giá trị mới hoặc Bỏ |
| 10.6.2 | Error | Hộp xác nhận Rủi ro cao của đề nghị Purpose đang mở; mất kết nối | Chị Lan bấm Phê duyệt | Trạng thái không đổi; hộp xác nhận giữ nguyên; câu PRD-C B11.30 |
| 10.6.3 | Edge | Chị Lan và anh Hùng cùng mở một đề nghị; anh Hùng vừa Từ chối | Chị Lan bấm Phê duyệt | Không ghi; câu PRD-C B11.13 |
| 10.6.4 | Edge | Đề nghị Thu thập chung xoá "Nghề nghiệp" Chờ duyệt; trong lúc chờ, một tenant được duyệt gắn trường này | Chị Lan bấm Phê duyệt | Không áp; Bị từ chối bởi "Hệ thống", lý do "Trường Nghề nghiệp đang được 1 app dùng."; câu B11.15 |
| 10.6.5 | Error | Hộp Thêm trường đã chọn; backend lỗi | Anh Nam bấm Thêm vào thay đổi | Không vào giỏ; câu PRD-B B11.7; hộp sửa giữ giá trị |
| 10.6.6 | Error | Hộp Thêm trường đã chọn; phiên đăng nhập đã hết | Anh Nam bấm Thêm vào thay đổi | Không vào giỏ; câu PRD-B B11.31 |
| 10.6.7 | Error | Hộp gửi hợp lệ; nhật ký hệ thống không ghi được | Anh Nam bấm Gửi đề nghị | Không tạo đề nghị; câu PRD-B B11.30; giỏ và lý do giữ nguyên |
| 10.6.8 | Edge | Đề nghị Purpose bỏ SHARE_PHONE khỏi nghiệp vụ Chia sẻ hồ sơ từ app tới OneID Chờ duyệt; trong lúc chờ, ngoài portal nghiệp vụ này bị bỏ hết các mã khác `[GIẢ ĐỊNH]` | Chị Lan bấm Phê duyệt ở hộp xác nhận | Không áp; Bị từ chối bởi "Hệ thống", lý do câu B11.12; câu B11.15 |
| 10.6.9 | Error | Hộp Từ chối đã có lý do; nhật ký hệ thống không ghi được | Chị Lan bấm Từ chối | Trạng thái không đổi; hộp giữ lý do; câu PRD-C B11.30 |

**10.7 Chuyển đổi lúc ra mắt (Thu thập thông tin)**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.7.1 | Edge | Trước ra mắt, anh Nam có 2 thay đổi Thư viện trường chưa gửi ở tab Yêu cầu | Sau ra mắt, anh Nam mở Thu thập thông tin lần đầu | Thông báo B11.20; hàng giỏ "Thu thập chung: 2 thay đổi chưa gửi" |
| 10.7.2 | Edge | Trước ra mắt, có hai đề nghị Thu thập chung Chờ duyệt | Sau ra mắt, anh Nam bấm Gửi ở hàng Thu thập chung | Gửi được; khối Đề nghị đang mở hiện ba đề nghị |

### B11. Câu chữ hiển thị (nháp, Vision đặt theo 6 nguyên tắc rà câu chữ; Jarvis cho đi theo POC, chờ anh xác nhận)

| # | Chỗ | Câu | Kịch bản |
|---|---|---|---|
| 11.1 | Nhãn cơ chế và câu khi rê chuột | "Qua duyệt hai người": "Thay đổi ở trang này vào danh sách chưa gửi, rồi gửi đề nghị. Người khác duyệt thì mới có hiệu lực." · "Qua yêu cầu kỹ thuật": "Trang này chỉ xem. Muốn đổi, gửi yêu cầu cho đội kỹ thuật." · "Chỉ xem": "Trang này không có thay đổi." | 10.1.1 |
| 11.2 | Hàng giỏ | "<Tên loại>: N thay đổi chưa gửi" · "Xem lại" · "Gửi đề nghị" · "Huỷ mọi thay đổi" | 10.2.1, 10.2.6 |
| ~~11.3~~ | Loại đang có đề nghị mở | "<Tên loại> đang có một đề nghị chờ xử lý. Xử lý đề nghị đó trước khi gửi thay đổi mới. · Xem" | 10.3.4, 10.7.2 (bỏ 09/12, quyết định 14) |
| 11.4 | Gửi thành công | "Đã gửi đề nghị gồm N thay đổi. Thay đổi có hiệu lực sau khi được duyệt." (như PRD-B B11.1) | 10.3.1 |
| 11.5 | Mã purpose không có trên ECMP | "Mã <mã> không có trên ECMP. Tạo mã trên ECMP trước, hoặc bỏ dòng này." | 10.3.2 |
| 11.6 | ECMP không phản hồi | "Chưa gửi được vì không kết nối được ECMP. Thay đổi vẫn được giữ lại. Thử gửi lại sau." (như PRD-B B11.6) | 10.3.3 |
| 11.7 | (bỏ ở v0.2) | Gửi không ghi được dùng PRD-B B11.30; hết phiên dùng PRD-B B11.31 | 10.3.7, 10.3.13 |
| 11.8 | Câu tác động, xác nhận Rủi ro cao Purpose | "Thay đổi áp dụng ngay cho mọi app ở các nghiệp vụ: <danh sách>. Trường thêm vào purpose sẽ được chia sẻ theo đồng ý khách đã cho." (bỏ câu sau khi không có trường "+") | 10.4.2 |
| 11.9 | Nhắc khi mở rộng dữ liệu chia sẻ | "Đề nghị này mở rộng dữ liệu được chia sẻ theo purpose. Kiểm tra căn cứ đã được Legal duyệt trước khi phê duyệt." | 10.4.1 |
| 11.10 | Dòng mốc lịch sử Purpose | "Trước <ngày ra mắt>, thay đổi ở trang này lưu ngay và không có lịch sử." | 10.5.3 |
| 11.11 | Lịch sử không tải được | "Chưa tải được lịch sử. Thử lại." | 10.5.4 |
| 11.12 | Nghiệp vụ hết mã | "Nghiệp vụ <tên> cần ít nhất một mã purpose. Thêm mã khác trước khi bỏ mã này." | 10.2.2, 10.3.12, 10.6.8 |
| 11.13 | Gỡ purpose đang dùng | "Purpose <mã> đang dùng cho: <danh sách nghiệp vụ>. Bỏ purpose khỏi các nghiệp vụ này trước." | 10.2.3 |
| 11.14 | Purpose hết trường | "Purpose <mã> cần ít nhất một trường. Muốn bỏ hết, dùng Gỡ purpose." | 10.2.4, 10.2.15 |
| 11.15 | Hệ thống từ chối lúc Phê duyệt | "Không phê duyệt được: <lý do>. Đề nghị đã chuyển Bị từ chối." | 10.6.4, 10.6.8 |
| 11.16 | Nhãn | "Qua duyệt hai người" · "Qua yêu cầu kỹ thuật" · "Chỉ xem" · "Mở rộng dữ liệu chia sẻ" · "Nghiệp vụ bị ảnh hưởng" · tab "Lịch sử" · "Mở đề nghị" · "Thêm purpose" · "Chưa có" · "Gỡ purpose" | 10.1.1, 10.4.1, 10.4.7 |
| 11.17 | Trường đã có app dùng lúc gửi | "Trường <tên> đang được <N> app dùng nên không xoá được. Bỏ dòng này rồi gửi." | 10.3.9 |
| ~~11.18~~ | Bị trả lại hết hạn, người gửi đã mở lại để sửa | "Đề nghị bị trả lại đã hết hạn vì không được gửi lại trong 7 ngày. Các thay đổi vẫn còn trong danh sách chưa gửi của anh." | 10.3.10b (bỏ 09/12, quyết định 14) |
| 11.19 | Thêm purpose trùng mã | "Purpose <mã> đã có trên trang. Dùng Thêm trường ở dòng purpose đó." | 10.2.17 |
| 11.20 | Chuyển đổi lúc ra mắt | "Các thay đổi chưa gửi ở tab Yêu cầu cũ đã chuyển vào danh sách thay đổi chưa gửi của anh." | 10.7.1 |
| ~~11.21~~ | Bị trả lại hết hạn, người gửi chưa mở lại | "Đề nghị bị trả lại đã hết hạn vì không được gửi lại trong 7 ngày. Nội dung vẫn xem được trong đề nghị. Muốn đổi tiếp, thêm lại vào danh sách chưa gửi." | 10.3.10 (bỏ 09/12, quyết định 14) |
| 11.22 | Nghiệp vụ chọn purpose không có trên trang | "Nghiệp vụ <tên> đang chọn purpose <mã> nhưng purpose này không có trên trang. Bỏ mã khỏi nghiệp vụ trước." | 10.3.15 |

Câu kế thừa: PRD-B B11.3, B11.4, B11.7, B11.8, B11.30, B11.31, B11.32, B11.36; PRD-C B11.3, B11.5, B11.7, B11.9, B11.12, B11.13, B11.30.

### B12. Từ dùng trong tài liệu

| Từ | Nghĩa |
|---|---|
| Cấu hình dùng chung | Cấu hình áp cho mọi app, không theo tenant (nhóm menu cùng tên) |
| Purpose | Mục đích xử lý dữ liệu có mã trên ECMP (kiến thức nền mục 5) |
| Nghiệp vụ (ở trang Purpose) | Một trong bốn luồng: Liên kết tài khoản, Chia sẻ hồ sơ từ app tới OneID, Chia sẻ hồ sơ từ OneID tới app khác, Đăng nhập SSO |
| Giỏ dùng chung | Danh sách thay đổi chưa gửi của một người cho một loại đề nghị dùng chung |
| Nhãn cơ chế | Nhãn đầu trang cho biết thay đổi đi đường nào |
| Kiểm trên cả tập | Kiểm luật trên giá trị đang hiệu lực cộng mọi dòng trong giỏ hoặc trong đề nghị |
| GLOSS hiện có | `[ĐỐI CHIẾU]` |

### B13. Persona và dữ liệu mẫu

Cấu hình hệ thống (gửi, duyệt), Chỉ đọc. PERSONA hiện có: `[ĐỐI CHIẾU]`; nếu không có persona cho người vận hành nội bộ thì ghi rõ trong brief. Dữ liệu mẫu ở B10.

### B14. Industry Lens

| Trường | Nội dung |
|---|---|
| Lĩnh vực | Nền tảng định danh dùng chung, quản trị consent |
| Quy định | Luật 91/2025/QH15, NĐ 356/2025/NĐ-CP (đồng ý theo mục đích, thay đổi mục đích xử lý) `unverified-current-source` |
| Thực hành tốt | Maker-checker cho thay đổi ảnh hưởng dữ liệu cá nhân; nhật ký không sửa được; người duyệt thấy tác động trước khi duyệt |
| Rủi ro ngành | Mở rộng phạm vi chia sẻ mà không xin đồng ý lại |
| Câu hỏi Legal/DPO | C3.1, C3.2, C3.5 |

### B15. Rủi ro, Open Risks, Câu hỏi mở

| # | Nội dung | Mức | Đích |
|---|---|---|---|
| 1 | Quyết định 1–13 do Jarvis, Vision quyết theo POC, chưa có lời anh | Cao | Anh xác nhận ở review cuối; không xác nhận quyết định 1 thì chuyển PA2 |
| 2 | Lab chưa thấy luồng sửa thật của hai trang (quét chỉ đọc) | Cao | C1.1, C1.5, C1.9, C1.10; đối chiếu trước khi chép brief |
| 3 | Baseline và target KPI chưa đo được | TB | PO OneID lấy số trước khi chốt brief ở công ty |
| 4 | Thêm trường vào purpose có thể cần Legal duyệt lại (em suy luận từ BRD-BR-006) | Cao | C3.1, chặn sprint nếu Legal yêu cầu căn cứ bắt buộc |
| 5 | Backend chưa có bản chờ duyệt cho Purpose | TB | C3.4, chặn sprint |

### B16. Mã hiện có bị chạm (theo ảnh chụp, chưa đối chiếu repo)

| Mã | Chạm thế nào | Ngày ảnh chụp |
|---|---|---|
| BR-014 | Duyệt hai người, người gửi không tự duyệt: mở rộng sang Purpose | 14/11 |
| BR-004, BR-015, BR-046 | Consent theo app và mục đích: cấu hình purpose quyết định phạm vi | 14/11 |
| BR-005 | Mặc định không chia sẻ: liên quan khi thêm trường | 14/11 |
| BRD-BR-006 (quy tắc BRD, không phải mã PRD) | Điền sẵn chỉ ba trường, mở rộng phải Legal duyệt lại; em suy luận áp cho thêm trường vào purpose | 14/11 |
| BR-050 | Form "Bổ sung thông tin" (gần nhất với BRD-BR-006 theo kiến thức nền) | 14/11 |
| SCREEN của hai trang | `[ĐỐI CHIẾU]`: Lab không có ảnh chụp mã màn cho Cấu hình dùng chung | — |

## C. Việc phải làm ở công ty

### C1. Cần đối chiếu effective truth

| # | Điều gói đang giả định | Theo ảnh chụp ngày | Kiểm ở đâu | Nếu khác thì ảnh hưởng |
|---|---|---|---|---|
| 1 | "Lưu ngay, không qua duyệt" ở Purpose là hiện trạng, không phải lỗi hiển thị | 28/11 | QC, repo | Quyết định 1, toàn gói |
| 2 | Backend giữ được giỏ, đề nghị cho cấu hình dùng chung | — | Tech lead, SAD | Quy tắc 2–4 |
| 3 | Vai trò gửi, duyệt của hai trang là Cấu hình hệ thống; mọi vai trò xem được hai trang và Lịch sử | 27/11 | Repo (PERSONA, BR-014) | B6.4, quyết định 5 |
| 4 | Hạn 7 ngày cho Chờ duyệt của ba loại; Bị trả lại không hết hạn (quyết định 14) | — | Repo | Quy tắc 3, 5 |
| 5 | Tab Cấu hình của Thu thập thông tin thuộc loại Thu thập chung; ý nghĩa nhãn "Không dùng được" | 28/11 | QC, repo | Quy tắc 9 |
| 6 | Ảnh hưởng chéo: PRD-C Quy tắc 1 (ba dòng thẻ), Quy tắc 2 (hạn Bị trả lại, Bị từ chối bởi Hệ thống), Quy tắc 5, 8 (Mở lại để sửa cho loại dùng chung); S1, S2, S6, S9, S10 | 04/12 (Lab) | Gói PRD-C, PRD-B khi chép | Quy tắc 1, 2, 3, 5, 7, 8, 11 |
| 7 | Loại "Purpose và đồng ý" chưa có trong 20 loại hiện tại | 28/11 | Repo | Quy tắc 5 |
| 8 | Lô cũ của lịch sử Thu thập thông tin đủ dữ liệu cho bảng mới | 28/11 | Repo | Quy tắc 7 |
| 9 | Tab Yêu cầu cũ gom thay đổi theo người hay chung; số đề nghị mở mỗi loại lúc ra mắt | 28/11 | Repo, QC | Quy tắc 9 chuyển đổi |
| 10 | Bản hiện tại có gỡ từng trường khỏi purpose không; có thêm purpose mới không | 28/11 (chỉ thấy Thêm trường, Gỡ purpose) | QC, repo | Quy tắc 8, quyết định 13 |
| 11 | Nhật ký hệ thống ghi cùng lúc với đề nghị hay ghi sau | — | Tech lead | Quy tắc 10 |
| 12 | Bỏ luật 1 đề nghị mở (quyết định 14): bản hiện tại xử lý thế nào khi hai đề nghị cùng đổi một trường, đề nghị duyệt sau có báo "Hiện tại" đã đổi không | 09/12 (Lab) | Repo, QC | Quy tắc 3 |

### C2. Ký hiệu cần thay

Không dùng ký hiệu tenant. Tên người (anh Nam, chị Lan, anh Hùng, anh Tú), mã SHARE_ADDRESS, SHARE_DOB, SHARE_GENDER, trường của các purpose SHARE_*, trường "Nghề nghiệp", "Thu nhập" là dữ liệu giả.

### C3. Câu hỏi chỉ trả lời được ở công ty

| # | Câu hỏi | Hỏi ai | Chặn gì |
|---|---|---|---|
| 1 | Thêm trường vào purpose có cần Legal duyệt lại như BRD-BR-006 với trường điền sẵn? Nếu cần, hộp gửi có bắt ô căn cứ không? | Legal/DPO | Quy tắc 6; có thể thêm ô bắt buộc |
| 2 | Gỡ trường khỏi purpose có phải xử lý dữ liệu đã chia sẻ trước đó không? | Legal/DPO | Không chặn lát này |
| 3 | Tần suất và độ gấp của thay đổi Purpose trong 3 tháng qua | Người vận hành | Guardrail B3 |
| 4 | Backend Purpose có bản chờ duyệt tách khỏi giá trị đang hiệu lực không | Tech lead | Chặn sprint |
| 5 | Thêm trường vào thư viện thu thập (chưa tenant nào dùng) có cần căn cứ Legal không, hay chỉ khi tenant gắn trường vào form? | Legal/DPO | Quyết định 9; không chặn lát này |

### C4. Bước tiếp theo ở công ty

1. Đối chiếu C1; xác nhận quyết định 1–13 với anh nếu chưa.
2. Phần A → Discovery summary; quyết định A4 → sổ Quyết định (sau khi anh duyệt).
3. Phần B → solution brief v0.2, chạy danh sách tự kiểm của mẫu brief.
4. Tiếp bước 4–6 của quy trình công ty.

## Tự kiểm trước khi chốt ở Lab

- [x] Không có URL nội bộ, tên tenant hay app thật, số Jira, email, dữ liệu khách thật
- [x] Không có mã mới hay mã tạm; mã cũ ghi theo ảnh chụp và có dòng ở C1 hoặc B16
- [x] Phần A có vấn đề gốc, ≥ 2 phương án, checklist, phản biện 5 góc, kết luận khả thi
- [x] KPI có công thức, nguồn đo, ghi rõ chưa đo được
- [x] Mỗi tính năng Must có ≥ 1 kịch bản Happy và kịch bản Error
- [x] A5 (MVP v11 nghiệm thu Đạt, chờ anh duyệt)
- [x] Không còn "chờ SA / chờ ECMP" trong kịch bản
- [x] File tự đứng được

## Nguồn

- Quét portal QC 28/11/2026 (đã làm sạch) mục 3.1, 3.2, 5, 6
- TRANG-THAI.md của chủ đề, mục 5, 6, 7, 8 (đọc 04/12/2026)
- Gói đã chốt ở Lab: PRD-B v1.5 (Quy tắc 2–7, 15, B11), PRD-C v1.4 (Quy tắc 1–9b, B11)
- Kiến thức nền `00_setup/knowledge/OneID_nen-tang-on-dinh_v0.3-lab.md` (mục 2, 3, 4, 5; mã PRD theo ảnh chụp 14/11/2026)
- Phiếu Jarvis 03, 05 (quyết định theo POC, chưa phải lời anh)

## Nhật ký

| Ngày | Phiên bản | Thay đổi |
|---|---|---|
| 09/12/2026 | v0.7 | Bảng 3 feedback v13 (phiếu Jarvis 29, lời anh 22:31): quyết định 14 bỏ luật 1 đề nghị mở theo loại và hạn Bị trả lại (gạch quyết định 4 phần luật, 12); mục 0, S2, KPI guardrail, sơ đồ, vòng đời, B5 dòng 2, Quy tắc 3, 9, B7; B10.3.4, 10.3.5, 10.3.10, 10.3.11, 10.7.2 (bỏ 10.3.10b); B11.3, 11.18, 11.21 bỏ; C1 dòng 4, thêm dòng 12; A5 thêm MVP v17 (Đạt, chờ anh final check). Bản chốt |
| 04/12/2026 | v0.6 | Anh duyệt 04/12 (phiếu Jarvis 13): ghi ở A4; nhãn chờ xác nhận bỏ ở bản chốt kế tiếp |
| 04/12/2026 | v0.5 | A5 theo nghiệm thu MVP v11 (Đạt); không đổi quy tắc, không chấm lại (cùng cách "ghi A5 không chấm lại" anh duyệt 04/12 ở review cuối hai section). Bản chốt v1.1 |
| 04/12/2026 | v0.4 | Thêm khung nổi bật quyết định 1 và PA2 lùi ở mục 0; nhãn chờ xác nhận cho A4, B11 (phiếu Jarvis 07). Không đổi quy tắc, kịch bản. Tạo bản chốt v1.0 |
| 04/12/2026 | v0.4 | Anh duyệt 04/12 (phiếu Jarvis 13): ghi ở A4; nhãn chờ xác nhận bỏ ở bản chốt kế tiếp |
| 04/12/2026 | v0.3 | Chấm vòng 3 ĐẠT 100/100; sửa chữ "Cả ba luật" thành "Cả bốn luật" theo ghi chú. Sửa theo chấm vòng 2 (70/100, 5 lỗi): luật thứ tư "mã của nghiệp vụ phải là purpose có trên trang", chặn bỏ dòng Thêm purpose còn được chọn, B11.22, 10.3.15 (C1); tách hai ca hết hạn Bị trả lại, B11.21, 10.3.10b (D1); B11.17 đi với nút Bỏ (D2); tách 10.2.9 thành 10.2.9, 10.2.9b, 10.2.9c (G1); luật đảo thay đổi chưa gửi trong Quy tắc 2, 10.2.19, đổi 10.3.8 sang ca dựng được (G2) |
| 04/12/2026 | v0.2 | Sửa theo chấm vòng 1 Happy Hogan (50/100, 15 lỗi): luật giữ cấu hình hợp lệ tính trên cả tập, chạy lúc thêm, gửi, duyệt (R1); Quy tắc 11 lên Must, kiểm lúc gửi (R2); A3 thêm dòng Thu thập thông tin, quyết định 9 (R3, Jarvis giữ Rủi ro thường); Mở lại để sửa cho loại dùng chung, ảnh hưởng chéo PRD-C Quy tắc 5, 8 (N1); sửa tên nguồn BRD-BR-006, ghi "em suy luận" (N2); nguồn quyền xem (N3); Quy tắc 1 theo lát, quyết định 11 cho S1 (N4); Bị trả lại hết hạn 7 ngày, sơ đồ trạng thái (T1, quyết định 12); Thêm purpose, cấm gõ mã tự do (T2, quyết định 13); hết phiên dùng PRD-B B11.30, B11.31 (E1); chuyển đổi tab Yêu cầu (E2); nhật ký không ghi được (E3); thêm kịch bản cho mọi luật, tách kịch bản gộp, khai dữ liệu SHARE_* (K1–K3) |
| 04/12/2026 | v0.1 | Vision viết theo phiếu Jarvis 03 (Jarvis quyết lô 7 câu theo POC, chờ anh xác nhận) |
