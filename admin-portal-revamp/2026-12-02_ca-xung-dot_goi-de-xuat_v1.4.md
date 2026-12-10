---
doc_type: goi-de-xuat-lab
template_version: v0.1 (27/11/2026)
chu_de: "Admin portal revamp — PRD-D Ca xung đột (mã liên quan theo ảnh chụp: SCREEN-045, SCREEN-046, SCREEN-047, SCREEN-048, FR-028, US-034, US-036, US-042)"
phien_ban: v1.4
ngay: 2026-12-03
nguoi_chot: Hoàng Hải
trang_thai: "Đã chốt ở Lab theo lời anh 10/12/2026 16:40 (phiếu Jarvis 22, Bảng 3 feedback DS ứng dụng v13; nháp v0.10), chờ anh final check MVP v21"
anh_chup_nguon: "feature-inventory v1 (UI QC 27/11/2026); quét QC chỉ đọc 28/11/2026; kiểm QC 02/12/2026 (enhancement ca xung đột mục 3.2); enhancement ca xung đột (bước 1–4 chốt 02/12/2026); gói đã chốt ở Lab PRD-C v1.2 (03/12/2026); TRANG-THAI mục 5 (luật dùng chung, 02/12/2026)"
dich_o_cong_ty: "OneID-phase0/<thư mục Epic admin portal>/ → Discovery summary (phần A) + solution brief v0.2 (phần B)"
nguyen_mau: "admin-portal-revamp/04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v21.html (avatar mẫu, nút ⋯ từ 2 mục, số dòng mỗi trang; nghiệm thu Đạt 10/12/2026 vòng 1, chờ anh final check); admin-portal-revamp/04-ui-ux/2026-12-02_tenant-phe-duyet-va-ca_mvp_v6.html (dựng từ v5; nghiệm thu Đạt 02/12/2026)"
---

# Gói đề xuất — Ca xung đột (PRD-D)

## 0. Tóm tắt (đọc trong 1 phút)

- **Vấn đề:** ca xung đột đang "đóng" lúc đề nghị kết luận được duyệt, không phải lúc thay đổi đã áp dụng cho khách. Sau khi duyệt, thi hành chuyển sang đội kỹ thuật ngoài portal, có hạn riêng; thi hành lỗi thì ca đã đóng không còn người phụ trách hay nút xử lý tiếp. Trạng thái ca, đề nghị và thi hành trộn trong một bộ lọc; gần như mọi ca đều quá hạn nên sổ ca không chỉ ra việc cần làm ngay.
- **Vấn đề gốc:** ca chưa có vòng đời riêng gắn với kết quả thật.
- **Phương án anh chốt (PA1):** ca chỉ đóng khi thay đổi đã áp dụng. Vòng đời ca: Chưa nhận → Đang xử lý → Chờ duyệt → Chờ thi hành → Đã đóng; Thi hành lỗi giữ ca ở người phụ trách. Thi hành lỗi do dữ liệu thì người phụ trách gửi đề nghị khác, đề nghị cũ "Đã thay thế". Sổ ca lọc và sắp theo bước tiếp theo; hạn theo bước đang chạy; đỏ chỉ cho việc của người xem.
- **Duyệt đề nghị của ca** nằm ở hàng chờ chung (gói PRD-C lát 2). Gói này giữ trang ca, sổ ca, hai hộp kết luận, theo dõi thi hành.
- **KPI chính:** thời gian từ mở ca tới Đã đóng; tỉ lệ ca Thi hành lỗi quá 3 ngày. Baseline `[CHƯA CÓ]`.
- **Khả thi có điều kiện:** backend báo kết quả thi hành về ca; DPO xác nhận cách che, ẩn app không liên quan, nhật ký truy cập trang ca; thi hành gọi lại an toàn.
- **Đối chiếu lớn nhất ở công ty:** luật đóng ca hiện tại (US-042, SCREEN-048); kiểu đề nghị nào có thi hành kỹ thuật; quyền Chuyển ca và Đóng ca không qua duyệt có chủ ý không.

**Bảng ảnh hưởng luật dùng chung** (TRANG-THAI mục 5, ảnh chụp 02/12/2026)

| Mục | Với PRD-D | Ghi chú |
|---|---|---|
| S1 Duyệt hai người | Kế thừa | Đề nghị kết luận qua Duyệt ca. Đóng ca trực tiếp không qua duyệt: giữ hiện trạng `[ĐỐI CHIẾU]` (quyết định 2) |
| S4 Bảng thẻ loại | Kế thừa | Dòng ca do PRD-C giữ. Gói này cung cấp thông tin cho dòng ca (vai trò gửi, kiểu có thi hành) — đã ghi vào PRD-C quyết định 19–22 |
| S5 Luật lý do | Kế thừa | Lý do gửi đề nghị: bắt buộc, ≤ 300. Trả lại, Từ chối, Rút: 10–1000 (PRD-C Quy tắc 6). Ghi chú Đóng ca giữ tối thiểu 20 ký tự (hiện có), tối đa 1000 |
| S8 Khối "Đề nghị đang mở" | Mở rộng | Trang ca có khối "Đề nghị kết luận" cùng tinh thần: trạng thái, Xem, Rút cho người gửi; thêm trạng thái thi hành |
| S9 Hộp chi tiết khung chung | Kế thừa | Nút Xem ở trang ca mở hộp PRD-C |
| S10 Nhật ký | Mở rộng | Lịch sử thao tác ca dùng cùng tên sự kiện với lịch sử đề nghị (PRD-C B11.29), thêm sự kiện riêng của ca |
| S12 Hướng thiết kế | Kế thừa | Đỏ chỉ cho việc quá hạn của người xem (Quy tắc 3) |
| S2, S3, S6, S7, S11, S13, S14 | Không chạm | — |

## A. Khám phá (ở công ty chuyển thành Discovery summary)

### A1. Vấn đề

**Ai gặp · khi nào · mất gì**
- **Người Xử lý ca:** mở sổ ca thấy gần như mọi ca đều đỏ "Quá hạn" và sắp cũ nhất trước, không biết ca nào phải làm trước. Gửi đề nghị kết luận xong không biết đã được duyệt chưa, thi hành xong chưa.
- **Người Duyệt ca:** duyệt trong trang ca bằng nút gộp "Duyệt và thi hành" (giải ở PRD-C lát 2).
- **Khách:** ca ghi "Đã đóng" nhưng tài khoản có thể chưa được tách hoặc gộp. Thi hành lỗi thì khách vẫn ở tình trạng xung đột và không còn ai phụ trách trên portal.

**Bằng chứng** (QC; tài khoản giả lập; dữ liệu thử)

| # | Bằng chứng | Ảnh chụp |
|---|---|---|
| E1 | Ca đóng ngay lúc duyệt đề nghị: đầu trang ghi "Kết quả đóng: Đóng khi duyệt đề nghị: <kiểu>". Lịch sử một ca Gộp: Gửi đề nghị → Duyệt đề nghị → Chuyển kỹ thuật thi hành → Thi hành đề nghị không được; ca "Đã đóng" từ phút duyệt | 02/12 |
| E2 | Lọc "Kỹ thuật chưa thi hành" 6 ca, "Thi hành lỗi" 6 ca, đều quá "Hạn thi hành" 22–28 ngày. Mỗi đề nghị gắn "việc" (mã việc cho kỹ thuật, người gửi nhập) và "lệnh". Lỗi có câu nghiệp vụ, ví dụ "Hồ sơ đang có ca khác hoặc đang bị khóa. Chưa thi hành được." | 02/12 |
| E3 | Ca Thi hành lỗi hoặc Kỹ thuật chưa thi hành: không vai trò nào có nút, kể cả Toàn quyền | 02/12 |
| E4 | Vai trò trên một ca có đề nghị chờ duyệt: Xử lý ca không phụ trách: không nút. Duyệt ca: Trả lại, Duyệt và thi hành, Chuyển ca. Xử lý ca là người phụ trách: Gửi đề nghị, Đóng ca; không có Chuyển ca | 02/12 |
| E5 | Hộp Gửi đề nghị: kiểu theo loại ca (ví dụ Tách, Gộp); Tách chọn thông tin cần tách, Từ / Sang tài khoản; Gộp có "Gợi ý giữ lại" và điều kiện chặn; chung: Mã việc cho kỹ thuật, Bằng chứng, Lý do chữ tự do. Hộp Gộp hiện câu nội bộ "…chờ PO và Security chốt." | 02/12 |
| E6 | Hộp Đóng ca, không qua duyệt: Lý do đóng (Giữ nguyên — dữ liệu đang đúng · Hết đối tượng · Khách không liên hệ); "Giữ nguyên" bắt chọn bằng chứng; Ghi chú ≥ 20 ký tự | 02/12 |
| E7 | Kiểu "Chặn tài khoản ứng dụng" (ca Gắn nhầm theo báo cáo): Gửi → Duyệt → Đóng ca, không có bước kỹ thuật thi hành | 02/12 |
| E8 | Thẻ tài khoản liệt kê mọi app của tài khoản, kể cả app không liên quan tới xung đột. SĐT che "09******18", căn cước 4 số cuối. Một lý do gửi chứa căn cước che một phần | 02/12 |
| E9 | Chưa đóng 274, Quá hạn 272. Sổ ca mặc định "Cũ nhất trước". Bộ lọc trạng thái trộn: Mở · Đang xử lý · Quá hạn · Kỹ thuật chưa thi hành · Thi hành lỗi · Đã đóng. Người hiện bằng mã | 27/11, 28/11, 02/12 |
| E10 | Đề nghị của ca không vào hàng chờ chung; đề nghị chưa duyệt đã ghi "Kỹ thuật chưa thi hành" | 28/11 |

**Vấn đề gốc:** ca chưa có vòng đời riêng gắn với kết quả thật: (1) "Đóng" đo bằng quyết định, không bằng "Đã áp dụng"; (2) không có chủ cho bước sau duyệt; (3) ba lớp trạng thái ca, đề nghị, thi hành trộn nhau.

**Vấn đề phụ trong phạm vi:** P-16 (đa số quá hạn, đỏ mất tác dụng); dữ liệu cá nhân và nguyên tắc số 5 của BRD ở thẻ tài khoản và ô chữ tự do; câu nội bộ lộ trên giao diện; P-05 người hiện bằng mã.

### A2. Phương án

| # | Phương án | Ưu | Nhược | Tham khảo sản phẩm tương tự | Chọn / Loại |
|---|---|---|---|---|---|
| 1 | **Ca đóng khi thay đổi đã áp dụng.** Vòng đời ca có Chờ duyệt, Chờ thi hành; Thi hành lỗi giữ ca ở người phụ trách | "Đã đóng" đúng nghĩa với khách; một xung đột một ca, một lịch sử; sổ ca chỉ ra việc thật; KPI đo tới lúc áp dụng | Đổi định nghĩa "Đã đóng" và số đếm; backend báo kết quả thi hành về ca; thêm trạng thái ca | Cấp quyền trong IGA (SailPoint, Okta Identity Governance): "đã duyệt" khác "đã cấp", cấp lỗi thì yêu cầu còn mở. ServiceNow Change: duyệt tách khỏi triển khai, đóng sau khi kiểm — theo hiểu biết chung, chưa tra lại | **Chọn** |
| 2 | Giữ đóng lúc duyệt, thêm lọc theo dõi thi hành | Ít đổi backend | "Đã đóng" vẫn sai với khách; người phụ trách mất ca khi lỗi; lỗi dữ liệu phải mở ca mới | Jira Service Management: Resolved rồi Closed | Loại: không giải vấn đề gốc |
| 3 | Đóng lúc duyệt; thi hành lỗi tự mở ca tiếp nối ("Mã ca trước") | Dùng cơ chế có sẵn | Đếm ca phồng; lịch sử gãy; Thử lại ở ca cũ hay mới không rõ | Ticket follow-up của Zendesk | Loại: phân mảnh |

### A3. Checklist và phản biện

**Checklist**

| Mục | Kết quả | Ghi chú |
|---|---|---|
| Dữ liệu cá nhân | Có điều kiện | Trang ca hiện mã OneID, tên che, SĐT che (2 số đầu, 2 số cuối), căn cước che (4 số cuối), mức xác thực, app, bằng chứng VNeID. Không thêm trường. Giữ cách che hiện có và dùng chung cho hộp đề nghị của ca (PRD-C quyết định 21). Nhật ký truy cập mỗi lần mở trang ca (quyết định 7). Ô Lý do, Ghi chú có câu nhắc không ghi số đầy đủ. DPO xác nhận (C3) |
| Consent | Đạt | Không đổi consent. Tách, Gộp xử lý consent đã cấp thế nào là việc backend `[ĐỐI CHIẾU]` |
| Khách rút lại | Không áp dụng | Ca do hệ thống hoặc vận hành mở; khách khiếu nại lại thì mở ca tiếp nối (có sẵn) |
| Chuyển giữa pháp nhân | Có điều kiện | Tài khoản trong ca thuộc app của nhiều đối tác. Dữ liệu chỉ hiện cho nhân sự vận hành OneID. Tách, Gộp có báo cho app đối tác không `[ĐỐI CHIẾU]` |
| Phụ thuộc hệ thống | Có điều kiện | Thi hành do đội kỹ thuật / OneID Core ngoài portal. Cần backend báo kết quả thi hành về ca (lịch sử đã có sự kiện tương ứng). VNeID lỗi thì không có bằng chứng mới, ca đứng ở Đang xử lý |
| Lộ việc khách có tài khoản ở app khác (nguyên tắc số 5 của BRD) | Có điều kiện | Thẻ tài khoản chỉ hiện app liên quan tới xung đột; app khác ẩn sau "Xem mọi ứng dụng", có ghi nhật ký truy cập (quyết định 6). Dòng sổ ca chỉ hiện app phát sinh ca |
| KPI | Đạt (chưa đo được) | B3 |

**Phản biện 5 góc (PA1)**

| Góc | Rủi ro | Cách giảm / kiểm chứng rẻ nhất |
|---|---|---|
| Người vận hành | Thêm trạng thái phải học lại; số "Đã đóng" trong báo cáo giảm | Lọc theo bước tiếp theo; dải "Việc tiếp theo" một câu trên trang ca; kiểm bằng nguyên mẫu với 1–2 người vận hành ca |
| Kỹ thuật | Backend chưa nối kết quả thi hành về ca; đổi luật đóng; "Đã thay thế" phải chặn Thử lại | Dữ liệu đã có trong lịch sử ca; hỏi tech lead công sức `[ĐỐI CHIẾU]` US-042, SCREEN-048 |
| Pháp lý | Trang ca nhiều dữ liệu cá nhân; danh sách app lộ việc khách có tài khoản ở app khác | Che như hiện có, ẩn app không liên quan, nhật ký truy cập; hỏi DPO theo Luật 91/2025/QH15, NĐ 356/2025/NĐ-CP (chỉ nêu câu hỏi) |
| Vận hành | Hạn thi hành thuộc đội kỹ thuật; người phụ trách thấy quá hạn mà không tự làm được | Cột Hạn ghi rõ "Hạn thi hành", không tô đỏ cho Xử lý ca; câu hỏi thông báo ngoài portal (PRD-C B15.3 câu 6) |
| Chi phí, thời gian | Làm cùng PRD-C lát 2; nhiều màn | Một đợt nguyên mẫu tiếp MVP v5; tab Ghi nhận, hộp Mở ca giữ hiện trạng (quyết định 8) |

**Kết luận khả thi:** Khả thi có điều kiện. (1) Backend báo kết quả thi hành về ca, đóng ca theo "Đã áp dụng"; (2) DPO xác nhận cách che, ẩn app không liên quan, nhật ký truy cập trang ca; (3) thi hành gọi lại an toàn, giới hạn số lần Thử lại.

### A4. Quyết định đã chốt ở Lab

| # | Ngày | Quyết định | Lý do |
|---|---|---|---|
| 1 | 02/12/2026 | Vấn đề gốc: ca chưa có vòng đời riêng gắn với kết quả thật | Anh Hải chốt theo đề xuất, sau kiểm QC 02/12 |
| 2 | 02/12/2026 | Giữ vấn đề phụ trong phạm vi: P-16, dữ liệu cá nhân và nguyên tắc số 5 của BRD, câu nội bộ, P-05. Quyền Chuyển ca và Đóng ca không qua duyệt: chỉ ghi `[ĐỐI CHIẾU]`, không thiết kế lại | Chưa biết là chủ ý |
| 3 | 02/12/2026 | PA1: ca đóng khi thay đổi đã áp dụng. Kiểu không có thi hành kỹ thuật đóng khi duyệt. Đóng ca trực tiếp giữ như hiện có | "Đã đóng" đúng nghĩa với khách |
| 4 | 02/12/2026 | Thi hành lỗi do dữ liệu: người phụ trách gửi đề nghị khác trong cùng ca; đề nghị cũ "Đã thay thế", không Thử lại được nữa | Không bắt chờ kỹ thuật gỡ lỗi dữ liệu |
| 5 | 02/12/2026 | PA1 Khả thi có điều kiện (3 điều kiện ở A3) | Anh Hải chốt |
| 6 | 02/12/2026 | Thẻ tài khoản chỉ hiện app liên quan tới xung đột; app khác ẩn sau "Xem mọi ứng dụng", ghi nhật ký truy cập | Nguyên tắc số 5 của BRD |
| 7 | 02/12/2026 | Ghi nhật ký truy cập mỗi lần mở trang ca | Dữ liệu cá nhân |
| 8 | 02/12/2026 | Tab Ghi nhận và hộp Mở ca giữ hiện trạng; chỉ sửa P-05 và câu chữ | Phạm vi gọn |
| 9 | 02/12/2026 | Đề nghị kết luận Bị trả lại: người phụ trách không Gửi đề nghị khác, không Đóng ca. Phải Rút (đề nghị Đã rút, ca về Đang xử lý) hoặc Sửa và gửi lại | Giữ mỗi ca một đề nghị mở; lịch sử rõ. Không dùng "Đã huỷ" cho đề nghị của ca. Anh Hải chốt theo đề xuất sau câu hỏi dựng MVP v6 |
| 10 | 02/12/2026 | Câu chữ B11 chốt sau nghiệm thu MVP v6: giữ B11.1–B11.16; thêm B11.17–B11.20 từ câu nguyên mẫu v6 tự đặt. Chữ "khóa" trong lý do lỗi thi hành giữ đúng câu hệ thống trả về | Anh Hải giao em rà và chốt ("tiếp đi, anh kiểm sau", 02/12) |
| 11 | 10/12/2026 | Sổ ca mặc định 15 dòng mỗi trang (PRD-C quyết định 52). Nút ⋯ trên dòng (nếu có) theo PRD-C quyết định 53 | Lời anh 10/12/2026 16:40 (phiếu Jarvis 22, feedback dòng 14): "Em để mặc định mỗi page 10 items cho các màn danh sách ở toàn bộ các luồng tính năng riêng với màn danh sách yêu cầu phê duyệt và ca xung đột thì em để mỗi page 15 items" |

**Jarvis quyết theo uỷ quyền POC của anh** (anh nói 03/12/2026: "những câu hỏi mà em có thông tin có thể tự quyết được thì anh cho phép em quyết"), chờ anh xác nhận:

| # | Điểm | Jarvis quyết | Căn cứ |
|---|---|---|---|
| J5 | Rút và gửi lại sau Chuyển ca | Người phụ trách hiện tại được Rút và Sửa và gửi lại đề nghị đang mở của ca; lần gửi lại ghi họ là người gửi; người duyệt phải khác người gửi mới (Quy tắc 1, 4, bảng quyền) | Chấm Happy Hogan 03/12 lỗi D1; cùng mẫu "người gửi lần gần nhất" của PRD-E2 J2; không để ca kẹt khi người gửi cũ vắng |

### A5. Nguyên mẫu đã chứng minh gì

**MVP v21** (`2026-12-10_admin-portal-gop-day-du_mvp_v21.html`; dựng tiếp v20; nghiệm thu độc lập Đạt vòng 1, 10/12/2026, biên bản `04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v21_nghiem-thu.md`; chờ anh final check):
- Quyết định 11: sổ ca mặc định 15 dòng mỗi trang (dữ liệu mẫu 7 ca, một trang); không có nút ⋯.

**MVP v6** (`2026-12-02_tenant-phe-duyet-va-ca_mvp_v6.html`, dựng từ v5; nghiệm thu Đạt 02/12/2026). Dữ liệu giả: 6 ca (1024–1029), 4 người vai trò ca, giờ xem 10:00 01/12/2026.

- **Sổ ca:** hai tab Ca cần xử lý · Ghi nhận. Thanh lọc hai hàng ở 1366: ô tìm, dropdown Bước (có số đếm), Nhóm ca, Loại ca, Ứng dụng; hàng 2 Sắp xếp và chip "Ca của tôi", "Chỉ quá hạn", "Vận hành mở". Cột Mã ca (kèm ngày mở) · Loại (nhóm · loại, app phát sinh) · Trạng thái (huy hiệu bước, dòng phụ "Đề nghị <kiểu>") · Người phụ trách (tên) · Hạn (nhãn theo bước, "Còn N ngày" / "Quá hạn N ngày"). Sắp mặc định đưa Thi hành lỗi lên đầu rồi hạn gần nhất. Đỏ chỉ khi việc của người xem; việc của người khác có biểu tượng đồng hồ, chữ thường. Dòng không có SĐT, căn cước, tên khách. Có màn lỗi tải và màn rỗng.
- **Trang ca:** đầu trang (nhóm, huy hiệu bước, mã ca có nút chép, loại, ngày mở, hạn theo bước hoặc ngày đóng và kết quả đóng, người phụ trách, phát hiện); dải "Việc tiếp theo" một câu theo bước và người xem; khối "Đề nghị kết luận" (kiểu, huy hiệu đề nghị và thi hành, Rủi ro cao, người gửi, gửi lúc, mã việc, lý do; nút Xem, Rút, Sửa và gửi lại, Gửi đề nghị khác, Thử lại thi hành theo vai trò); lịch sử đề nghị; tài khoản liên quan che dữ liệu, chỉ app liên quan, "Xem mọi ứng dụng (N)"; tab Lịch sử thao tác. Không có nút Phê duyệt, Trả lại, Từ chối.
- **Vòng đời:** trạng thái ca suy ra từ đề nghị mới nhất bằng một hàm; khớp nhau ở sổ ca, trang ca, hàng chờ qua 75 bước chạy trọn luồng. Chặn đóng ngay khi duyệt; Tách, Gộp qua Chờ thi hành; Thi hành lỗi giữ ca ở người phụ trách; Thử lại về Chờ thi hành; Gửi đề nghị khác làm đề nghị cũ "Đã thay thế". Bị trả lại ẩn Gửi đề nghị, Đóng ca tới khi Rút (quyết định 9).
- **Hai hộp kết luận:** Gửi đề nghị (kiểu theo loại ca, Rủi ro cao trên kiểu, Tách chọn thông tin và tài khoản, Gộp có Gợi ý giữ lại, Gộp khoá với loại "Số ở OneID này, căn cước ở OneID khác", bằng chứng, mã việc, lý do ≤ 300 có bộ đếm, câu nhắc không ghi số đầy đủ, chân hộp nói điều còn thiếu); Đóng ca (3 lý do, bằng chứng cho "Giữ nguyên", ghi chú 20–1000).
- **Dữ liệu cá nhân:** nhật ký truy cập ghi mỗi lần mở trang ca, mở hộp đề nghị ca, xem mọi ứng dụng (màn của nguyên mẫu để xem).
- **Câu chữ:** B11.1–B11.20 nguyên văn (B11.17–B11.20 là câu nguyên mẫu tự đặt, đã rà 02/12/2026).

**Chưa chứng minh:** tab Ghi nhận và hộp Mở ca (giữ hiện trạng, chỉ có bảng tĩnh); Chuyển ca khi đang Chờ duyệt (B15.3 câu 8).

Chưa chạy trên nguyên mẫu (thêm từ v0.5, v0.6): Quy tắc 9 và nhóm B10.8; giới hạn 3 lần Thử lại (10.5.6); nhật ký truy cập không ghi được (10.7.5, 10.7.6); kịch bản 10.1.10–10.1.13, 10.4.9, 10.4.10.

## B. Nháp gần solution brief (khung v0.2)

### B1. Executive Summary

Gói này đặt vòng đời cho ca xung đột trong OneID Admin Portal: ca chỉ đóng khi thay đổi đã áp dụng cho khách, sau khi duyệt vẫn có người phụ trách, và ba lớp trạng thái (ca, đề nghị, thi hành) tách nhau. Sổ ca lọc và sắp theo bước tiếp theo, hạn theo bước đang chạy. Trang ca hiện việc tiếp theo, khối đề nghị kết luận và trạng thái thi hành; không còn nút duyệt (duyệt ở hàng chờ chung, gói PRD-C lát 2). Dữ liệu cá nhân trên trang ca giữ cách che hiện có, ẩn app không liên quan, ghi nhật ký truy cập.

### B2. Problem Statement

- Ca đóng lúc đề nghị được duyệt, trước khi thi hành; thi hành lỗi thì ca đã đóng không còn ai xử lý (A1 E1–E3).
- Sổ ca trộn trạng thái ca, đề nghị, thi hành; gần như mọi ca đều quá hạn; mặc định sắp cũ nhất trước (E9).
- Trang ca hiện mọi app của tài khoản, kể cả app không liên quan (E8).
- Hệ quả: định danh của khách có thể sai kéo dài trong khi báo cáo ghi đã xử lý xong.
- Tác động có số: `[CHƯA CÓ]`. QC có 274 ca chưa đóng, 12 ca chờ thi hành hoặc lỗi, phần lớn là dữ liệu thử.

### B3. Goals & Success Metrics

| KPI | Loại | Công thức | Nguồn | Baseline | Target | Mốc | Người đo | Đã đo được chưa |
|---|---|---|---|---|---|---|---|---|
| Thời gian từ mở ca tới Đã đóng (trung vị, theo nhóm ca) | Chính | Lúc Đã đóng − lúc mở ca | Lịch sử thao tác ca | `[CHƯA CÓ]` | `[CHƯA CÓ]` (đặt sau 1 tháng đo) | 1 tháng sau phát hành | PO OneID | Chưa |
| Tỉ lệ ca Thi hành lỗi quá 3 ngày | Chính | Ca ở Thi hành lỗi > 3 ngày / ca có thi hành trong kỳ | Sổ ca | `[CHƯA CÓ]` | `[CHƯA CÓ]` | Như trên | PO OneID, đội Ca xung đột | Chưa |
| Tỉ lệ ca tiếp nối trong 30 ngày | Bảo vệ | Ca có "Mã ca trước" mở trong 30 ngày sau ca gốc đóng / ca đã đóng | Sổ ca | `[CHƯA CÓ]` | Không tăng | Như trên | PO OneID | Chưa |
| Tỉ lệ ca Đang xử lý quá hạn | Bảo vệ | Ca Đang xử lý quá hạn xử lý / ca Đang xử lý | Sổ ca | `[CHƯA CÓ]` (QC 272/274 là dữ liệu thử) | `[CHƯA CÓ]` | Như trên | Đội Ca xung đột | Chưa |

- Cây KPI OneID: nhánh chất lượng (liên kết đúng người; unlink ≤ 5%/tháng gián tiếp).
- Cần đo: thời điểm mở ca, thời điểm Đã áp dụng, thời điểm Thi hành lỗi và Thử lại. Nơi đo: `[CHƯA CÓ]`, hỏi đội dữ liệu (C3).

### B4. Business & Process Flows

**AS-IS (theo ảnh chụp 27/11–02/12/2026)**
- Hệ thống hoặc vận hành mở ca. Xử lý ca nhận ca, xem tài khoản và bằng chứng.
- Kết luận: Gửi đề nghị (kiểu theo loại ca, mã việc kỹ thuật, bằng chứng, lý do) hoặc Đóng ca (lý do đóng, ghi chú; không qua duyệt).
- Duyệt ca duyệt trong trang ca: Trả lại hoặc "Duyệt và thi hành". Ca đóng ngay. Đề nghị chuyển "Kỹ thuật chưa thi hành"; đội kỹ thuật thi hành ngoài portal; lỗi thì "Không thi hành được", không ai có nút.

**TO-BE — vòng đời ca (Quy tắc 1)**

```mermaid
stateDiagram-v2
    [*] --> ChuaNhan: Mở ca (hệ thống / vận hành)
    ChuaNhan --> DangXuLy: Nhận ca
    DangXuLy --> ChoDuyet: Gửi đề nghị kết luận
    DangXuLy --> DaDong: Đóng ca (lý do đóng)
    ChoDuyet --> DangXuLy: Đề nghị bị trả lại / bị từ chối / đã rút / hết hạn
    ChoDuyet --> ChoThiHanh: Phê duyệt (kiểu có thi hành)
    ChoDuyet --> DaDong: Phê duyệt (kiểu không có thi hành)
    ChoThiHanh --> DaDong: Đã áp dụng
    ChoThiHanh --> ThiHanhLoi: Thi hành không thành
    ThiHanhLoi --> ChoThiHanh: Thử lại thi hành (Duyệt ca, tối đa 3 lần, PRD-C Quy tắc 11)
    ThiHanhLoi --> ThiHanhLoi: Thử lại lần 3 không thành (nút Thử lại tắt; chỉ còn Gửi đề nghị khác)
    ThiHanhLoi --> ChoDuyet: Gửi đề nghị khác (đề nghị cũ Đã thay thế)
    DaDong --> [*]
```

**TO-BE — ba lớp trạng thái**

| Lớp | Trạng thái | Chủ sở hữu luật |
|---|---|---|
| Ca | Chưa nhận · Đang xử lý · Chờ duyệt · Chờ thi hành · Thi hành lỗi · Đã đóng | Gói này, Quy tắc 1 |
| Đề nghị | Chờ duyệt · Bị trả lại · Đã duyệt · Bị từ chối · Đã rút · Đã hết hạn · Đã huỷ | PRD-C Quy tắc 2 |
| Thi hành (khi đề nghị Đã duyệt, kiểu có thi hành) | Đang thi hành · Đã áp dụng · Thi hành lỗi · Đã thay thế | PRD-C Quy tắc 2, 11 (quyết định 20) |

Trạng thái ca suy ra từ đề nghị mới nhất của ca: không có đề nghị mở → Đang xử lý (hoặc Chưa nhận); đề nghị Chờ duyệt → Chờ duyệt; Đã duyệt · Đang thi hành → Chờ thi hành; Đã duyệt · Thi hành lỗi → Thi hành lỗi; Đã duyệt · Đã áp dụng hoặc kiểu không có thi hành → Đã đóng. Bị trả lại → Đang xử lý (dải việc tiếp theo nói rõ đề nghị bị trả lại).

### B5. Product Scope

| # | Tính năng | MoSCoW | Vai trò | Giải |
|---|---|---|---|---|
| 1 | Vòng đời ca 6 trạng thái, đóng khi Đã áp dụng (Quy tắc 1) | Must | Mọi vai trò | Vấn đề gốc, E1 |
| 2 | Thi hành lỗi giữ ca ở người phụ trách; Gửi đề nghị khác, đề nghị cũ Đã thay thế (Quy tắc 1, 4) | Must | Xử lý ca | E3 |
| 3 | Sổ ca: lọc theo bước có số đếm; sắp mặc định "Ưu tiên (việc cần làm, hạn)"; cột Hạn theo bước (Quy tắc 2, 3) | Must | Mọi vai trò | E9, P-16 |
| 4 | Đỏ chỉ cho việc quá hạn của người xem (Quy tắc 3) | Must | Mọi vai trò | P-16 |
| 5 | Trang ca: dải "Việc tiếp theo", nút theo vai trò và bước, khối "Đề nghị kết luận" có trạng thái đề nghị và thi hành, Xem mở hộp chung; không còn nút duyệt (Quy tắc 4) | Must | Mọi vai trò | E3, E10 |
| 6 | Hộp Gửi đề nghị: giữ trường; bỏ câu nội bộ; nhắc không ghi số đầy đủ; Lý do ≤ 300 (Quy tắc 5) | Must | Xử lý ca | E5 |
| 7 | Hộp Đóng ca: giữ trường; chỉ từ Đang xử lý (Quy tắc 6) | Must | Xử lý ca | E6 |
| 8 | Thẻ tài khoản chỉ app liên quan; "Xem mọi ứng dụng" có nhật ký truy cập; nhật ký truy cập khi mở trang ca (Quy tắc 7) | Must | Mọi vai trò xem ca | E8, nguyên tắc số 5 |
| 9 | Người hiện bằng tên ở sổ ca, trang ca, lịch sử, Ghi nhận (Quy tắc 8) | Must | Mọi vai trò | P-05 |
| 10 | Lọc nhanh "Ca của tôi" (Quy tắc 2) | Should | Xử lý ca | E9 |
| 11 | Lịch sử thao tác ca dùng tên sự kiện chung với lịch sử đề nghị (Quy tắc 8) | Should | Mọi vai trò | S10 |
| 12 | Tab Ghi nhận, hộp Mở ca, Nhận ca, Chuyển ca: giữ hiện trạng (quyết định 8) | — | — | Ngoài thay đổi |

**Ngoài phạm vi**
- Duyệt đề nghị của ca: gói PRD-C lát 2 (`[scheduled PRD-C v1.2]`).
- Quyền Chuyển ca, Đóng ca không qua duyệt: giữ hiện trạng `[ĐỐI CHIẾU]` (quyết định 2).
- Thông báo ngoài portal khi Thi hành lỗi, quá hạn thi hành: `[rejected]` ở bản này, câu hỏi PRD-C B15.3 câu 6.
- Luật gộp cho loại ca "Số ở OneID này, căn cước ở OneID khác": `[ĐỐI CHIẾU]` (E5).

### B6. Assumptions & Constraints

**B6.1 Giả định**

> Assumption: Backend biết kết quả thi hành của từng đề nghị (lịch sử ca đã ghi "Chuyển kỹ thuật thi hành", "Thi hành đề nghị không được"). / Validate: tech lead. / Change trigger: không có thì cần đội kỹ thuật cập nhật kết quả qua portal (thêm thao tác "Ghi kết quả thi hành" cho vai trò kỹ thuật).

> Assumption: Kiểu "Chặn tài khoản ứng dụng" có hiệu lực ngay khi duyệt, không cần thi hành kỹ thuật (QC 02/12). Rút số, Gỡ chặn tương tự `[ĐỐI CHIẾU]`. / Validate: effective truth US-042. / Change trigger: kiểu nào có thi hành thì đi qua Chờ thi hành.

> Assumption: Mỗi ca tối đa một đề nghị kết luận mở (Chờ duyệt hoặc Bị trả lại) (QC: nút Gửi đề nghị không hiện khi có đề nghị chờ duyệt). / Validate: effective truth. / Change trigger: nếu cho nhiều đề nghị song song, khối "Đề nghị kết luận" thành danh sách.

**B6.2 Ràng buộc**

| Loại | Nội dung | Nguồn |
|---|---|---|
| Nguyên tắc | Duyệt hai người cho đề nghị kết luận; Xử lý ca gửi, Duyệt ca duyệt; người duyệt khác người gửi | BR-014 [ĐỐI CHIẾU]; QC 02/12 |
| Nguyên tắc | Đề nghị, thi hành dùng vòng đời và bộ chữ của PRD-C | Gói PRD-C Quy tắc 2, 11 |
| Pháp lý | Dữ liệu cá nhân của khách chỉ hiện cho người có nhiệm vụ | Luật 91/2025/QH15, NĐ 356/2025/NĐ-CP — câu hỏi cho DPO, không kết luận |
| Nguyên tắc | Không lộ việc khách có tài khoản ở app khác | Nguyên tắc số 5 của BRD [ĐỐI CHIẾU link Confluence BRD] |

**B6.3 Quy tắc nghiệp vụ**

**Quy tắc 1 — Vòng đời ca**
- Sáu trạng thái: **Chưa nhận** · **Đang xử lý** · **Chờ duyệt** · **Chờ thi hành** · **Thi hành lỗi** · **Đã đóng**. Huy hiệu ca chỉ dùng sáu chữ này. "Quá hạn" không phải trạng thái; là dấu hiệu trên cột Hạn.
- Chuyển trạng thái theo sơ đồ B4. Trạng thái ca suy ra từ đề nghị mới nhất của ca (bảng ba lớp, B4).
- Đóng ca:
  - Kiểu có thi hành (Tách, Gộp; các kiểu khác `[ĐỐI CHIẾU]`): đóng khi thi hành "Đã áp dụng". Kết quả đóng: "Đã áp dụng: <kiểu>".
  - Kiểu không có thi hành (Chặn tài khoản ứng dụng…): đóng khi Phê duyệt. Kết quả đóng: "Đã áp dụng: <kiểu>".
  - Đóng ca trực tiếp từ Đang xử lý: kết quả đóng "Đóng ca: <lý do đóng>".
- Thi hành lỗi: ca giữ người phụ trách. Duyệt ca bấm Thử lại thi hành (PRD-C quyết định 13) → Chờ thi hành. Tối đa 3 lần Thử lại (PRD-C Quy tắc 11; giả định do Jarvis quyết theo uỷ quyền POC, `[ĐỐI CHIẾU]` đội OneID Core); hết lượt thì ca ở Thi hành lỗi tới khi người phụ trách Gửi đề nghị khác. Hoặc người phụ trách bấm "Gửi đề nghị khác": đề nghị cũ chuyển thi hành "Đã thay thế", không Thử lại được nữa; đề nghị mới Chờ duyệt → ca Chờ duyệt.
- Chuyển bị cấm:
  - Đã đóng không mở lại; khách khiếu nại lại thì mở ca tiếp nối ("Mã ca trước", có sẵn).
  - Chờ duyệt, Chờ thi hành, Thi hành lỗi: không Đóng ca trực tiếp, không gửi đề nghị thứ hai (trừ "Gửi đề nghị khác" khi Thi hành lỗi).
  - Chờ thi hành: không Gửi đề nghị khác (chờ kết quả).
  - Đang xử lý mà đề nghị mới nhất Bị trả lại: không Gửi đề nghị mới, không Đóng ca. **Người phụ trách hiện tại** Rút (ca về Đang xử lý thường) hoặc Sửa và gửi lại (quyết định 9), kể cả khi ca đã được Chuyển và người gửi là người phụ trách cũ (J5).
- Hạn (cột Hạn và đầu trang): Chưa nhận, Đang xử lý → "Hạn xử lý" của ca; Chờ duyệt → "Hạn duyệt" của đề nghị (thẻ PRD-C, `[ĐỐI CHIẾU]`); Chờ thi hành, Thi hành lỗi → "Hạn thi hành" `[ĐỐI CHIẾU]`; Đã đóng → ngày đóng, không có hạn.
- Nguồn gốc: quyết định 3, 4; giải E1–E3.
- Kịch bản: B10.4 (gồm hết hạn 10.4.9, Rút khi Chờ duyệt 10.4.10), B10.5.

**Quy tắc 2 — Sổ ca: lọc, tìm, sắp**
- Hai tab giữ nguyên: "Ca cần xử lý" · "Ghi nhận".
- Lọc **Bước** (thay bộ lọc trạng thái hiện có): "Chưa đóng" (mặc định; gồm mọi trạng thái trừ Đã đóng) · "Chưa nhận" · "Đang xử lý" · "Chờ duyệt" · "Chờ thi hành" · "Thi hành lỗi" · "Đã đóng". Mỗi mục có số đếm theo các lọc khác đang chọn.
- Chip bật tắt: "Ca của tôi" (Should; ca người đăng nhập phụ trách) · "Chỉ quá hạn" (thay mục "Quá hạn" trong lọc trạng thái) · "Vận hành mở" (giữ).
- Lọc nhóm ca, loại ca, ứng dụng: giữ.
- Tìm: giữ (mã ca, mã OneID, SĐT, căn cước). Kết quả không hiện số đầy đủ.
- Sắp: "Ưu tiên (việc cần làm, hạn)" (mặc định) · "Hạn gần nhất trước" · "Mới nhất trước" · "Cũ nhất trước". "Ưu tiên": Thi hành lỗi trước; trong nhóm còn lại, hạn của bước hiện tại gần nhất trước (đã quá hạn lâu nhất đứng đầu). Lựa chọn giữ khi đổi lọc, phân trang, quay lại từ trang ca.
- Cột: Mã ca (kèm "Mở dd/mm/yyyy") · Loại (nhóm + loại; app phát sinh ca) · Trạng thái (huy hiệu Quy tắc 1; dòng phụ "Đề nghị <kiểu>" khi có đề nghị mở hoặc thi hành) · Người phụ trách (tên; "Chưa nhận") · Hạn (nhãn theo bước + "Còn N ngày" / "Còn N giờ" / "Quá hạn N ngày").
- Dòng không hiện SĐT, căn cước, tên khách.
- Nguồn gốc: quyết định 3; giải E9; PRD-C quyết định 7 (cùng tinh thần sắp xếp).
- Kịch bản: B10.1 (gồm tìm 10.1.12, số đếm 10.1.13, lỗi tải 10.1.11).

**Quy tắc 3 — Hạn và màu**
- Ô Hạn ghi nhãn của bước ("Hạn xử lý", "Hạn duyệt", "Hạn thi hành") và thời gian còn lại; rê chuột hoặc Tab tới thì thấy ngày giờ hết hạn.
- **Đỏ** chỉ khi đã quá hạn (hoặc còn < 24 giờ) **và** bước hiện tại là việc của người xem:
  - Chưa nhận: người có vai trò Xử lý ca.
  - Đang xử lý: người phụ trách ca.
  - Chờ duyệt: người có vai trò Duyệt ca (không phải người gửi).
  - Thi hành lỗi: người phụ trách và người có vai trò Duyệt ca.
  - Chờ thi hành: không ai (việc của đội kỹ thuật ngoài portal).
- Không phải việc của người xem: chữ thường kèm biểu tượng đồng hồ, cùng nội dung "Quá hạn N ngày".
- Trạng thái và hạn có chữ, không chỉ màu (S12).
- Nguồn gốc: giải P-16.
- Kịch bản: B10.1.4, B10.1.5, B10.1.10.

**Quy tắc 4 — Trang ca**
- Đầu trang: nhóm ca · huy hiệu trạng thái · mã ca (nút chép) · loại ca · Ngày mở · Hạn theo bước (hoặc Ngày đóng) · Người phụ trách (tên) · Phát hiện · Kết quả đóng (khi Đã đóng). Nút theo bảng quyền và bước (dưới).
- **Dải "Việc tiếp theo"** ngay dưới đầu trang: một câu theo trạng thái và người xem (B11.3).
- **Khối "Đề nghị kết luận"** (thay khối "Đề nghị chờ duyệt" hiện có): kiểu đề nghị · người gửi (tên) · gửi lúc · huy hiệu trạng thái đề nghị và huy hiệu thi hành (PRD-C) · huy hiệu Rủi ro cao (Tách, Gộp) · mã việc cho kỹ thuật · lý do. Thi hành lỗi: câu lỗi nghiệp vụ (PRD-C B11.15). Nút:
  - "Xem": mở hộp chi tiết khung chung PRD-C (Quy tắc 5 của PRD-C), mọi người xem được ca.
  - "Rút": **người phụ trách hiện tại** của ca, khi Chờ duyệt hoặc Bị trả lại (hộp lý do PRD-C Quy tắc 6). Sau Chuyển ca, người phụ trách mới Rút được đề nghị do người cũ gửi; lịch sử ghi tên người Rút (J5).
  - "Sửa và gửi lại": người phụ trách hiện tại, khi Bị trả lại. Mở hộp Gửi đề nghị điền sẵn; gửi là "Gửi lại" của cùng đề nghị. Người bấm thành **người gửi của lần gửi lại đó**: khối đề nghị, tab Của tôi, chân hộp (câu PRD-C B11.5) và luật duyệt hai người theo người gửi mới (J5).
  - Chuyển ca khi đang Chờ duyệt: đề nghị giữ nguyên người gửi cũ; người phụ trách mới thấy "Rút" (J5).
  - "Gửi đề nghị khác": người phụ trách, khi Thi hành lỗi.
  - "Thử lại thi hành": người có vai trò Duyệt ca, khi Thi hành lỗi (PRD-C quyết định 13).
  - **Không** có Phê duyệt, Trả lại, Từ chối trên trang ca (PRD-C Quy tắc 11).
- Khối "Lịch sử đề nghị": mọi đề nghị đã gửi trong ca, mới nhất trên, mỗi dòng trạng thái đề nghị và thi hành, nút Xem.
- Thi hành lỗi: khối đề nghị hiện câu PRD-C B11.15 cho người có quyền Thử lại; người khác thấy câu B11.16.
- Tài khoản liên quan, Bằng chứng, Đang tạm khoá: giữ, theo Quy tắc 7. Đối tượng của ca: giữ hiện trạng, không thuộc phạm vi thay đổi.
- Tab "Lịch sử thao tác": giữ, theo Quy tắc 8.
- Nguồn gốc: quyết định 3, 4; PRD-C quyết định 6, 13; giải E3, E10.
- Kịch bản: B10.2, B10.5.

**Nút trên đầu trang ca theo bước**

| Bước | Người phụ trách (Xử lý ca) | Xử lý ca khác | Duyệt ca | Chỉ đọc |
|---|---|---|---|---|
| Chưa nhận | — | Nhận ca | Nhận ca `[ĐỐI CHIẾU]` | — |
| Đang xử lý | Gửi đề nghị · Đóng ca (không có khi đề nghị Bị trả lại: chỉ Rút, Sửa và gửi lại trong khối đề nghị — quyết định 9) | — | Chuyển ca `[ĐỐI CHIẾU]` | — |
| Chờ duyệt | — | — | Chuyển ca `[ĐỐI CHIẾU]` | — |
| Chờ thi hành | — | — | — | — |
| Thi hành lỗi | (trong khối đề nghị) Gửi đề nghị khác | — | (trong khối đề nghị) Thử lại thi hành | — |
| Đã đóng | — | — | — | — |

**Quy tắc 5 — Hộp Gửi đề nghị kết luận**
- Giữ trường hiện có: Kiểu đề nghị (theo loại ca `[ĐỐI CHIẾU]`) · trường riêng theo kiểu (Tách: thông tin cần tách, Từ / Sang tài khoản; Gộp: Từ / Sang tài khoản, Gợi ý giữ lại) · Mã việc cho kỹ thuật (bắt buộc với kiểu có thi hành `[ĐỐI CHIẾU]`) · Bằng chứng · Lý do.
- Sửa:
  - Tiêu đề và câu đầu hộp B11.5.
  - Kiểu Rủi ro cao (Tách, Gộp) có huy hiệu "Rủi ro cao" cạnh tên kiểu.
  - Điều kiện chặn viết bằng câu nghiệp vụ; không hiện câu nội bộ (E5). Kiểu chưa mở cho loại ca: không có trong danh sách, hoặc có kèm câu B11.7 `[ĐỐI CHIẾU]` luật gộp.
  - Lý do: bắt buộc, ≤ 300, có bộ đếm (S5); câu nhắc B11.6 dưới ô.
  - Chân hộp nói điều còn thiếu (giữ, câu theo B11).
- "Gửi đề nghị khác" (Thi hành lỗi) mở cùng hộp, thêm dòng đầu B11.8; gửi xong đề nghị cũ chuyển thi hành "Đã thay thế".
- Gửi xong: câu B11.9; ca → Chờ duyệt; đề nghị vào hàng chờ chung (PRD-C).
- Nguồn gốc: quyết định 4; S5; giải E5.
- Kịch bản: B10.3, B10.5.3.

**Quy tắc 6 — Hộp Đóng ca**
- Giữ trường hiện có: Lý do đóng (Giữ nguyên — dữ liệu đang đúng · Hết đối tượng · Khách không liên hệ) · bằng chứng cho "Giữ nguyên" (chọn ít nhất một) · Ghi chú 20–1000 ký tự, có bộ đếm.
- Chỉ người phụ trách, chỉ khi Đang xử lý (Quy tắc 1).
- Câu nhắc B11.6 dưới ô Ghi chú.
- Đóng xong: ca Đã đóng, kết quả đóng "Đóng ca: <lý do đóng>", câu B11.10.
- Không qua duyệt hai người: giữ hiện trạng `[ĐỐI CHIẾU]` (quyết định 2).
- Kịch bản: B10.6.

**Quy tắc 7 — Dữ liệu cá nhân trên trang ca**
- Che như hiện có ở mọi nơi trên portal (trang ca, hộp đề nghị PRD-C, kết quả tìm): tên che bớt; SĐT giữ 2 số đầu và 2 số cuối; căn cước giữ 4 số cuối. Không có chỗ nào hiện số đầy đủ `[ĐỐI CHIẾU]` nút hiện đầy đủ ở hiện trạng.
- Thẻ tài khoản chỉ hiện **app liên quan tới xung đột**: app đã cung cấp số hoặc căn cước đang xung đột, và app phát sinh ca. Còn app khác thì nút "Xem mọi ứng dụng (N)"; bấm thì hiện đủ và ghi một dòng nhật ký truy cập (người, thời điểm, ca, "xem mọi ứng dụng").
- Mỗi lần mở trang ca ghi một dòng nhật ký truy cập (người, thời điểm, ca). Nơi lưu, thời gian lưu `[ĐỐI CHIẾU]` (cùng nơi với PRD-C Quy tắc 10).
- **Nhật ký truy cập không ghi được** (hành vi tạm, `[ĐỐI CHIẾU]` C3 câu 2): trang ca vẫn mở phần không có dữ liệu khách (đầu trang, trạng thái, khối đề nghị, lịch sử); thẻ tài khoản không hiện tên, SĐT, căn cước, app mà hiện câu B11.23 và nút "Thử lại". Bấm "Xem mọi ứng dụng" mà không ghi được thì danh sách không mở, câu B11.23. Ghi được thì dữ liệu hiện như thường.
- Tìm theo SĐT, căn cước: giữ hiện trạng, không ghi nhật ký truy cập; câu hỏi cho DPO ở C3 câu 1.
- Ô chữ tự do (Lý do đề nghị, Ghi chú đóng ca) có câu nhắc B11.6; không chặn.
- Vai trò không có quyền xem ca không thấy menu Ca xung đột `[ĐỐI CHIẾU]` vai trò Chỉ đọc hiện có.
- Nguồn gốc: quyết định 6, 7; nguyên tắc số 5 của BRD; giải E8.
- Kịch bản: B10.7 (gồm 10.7.5, 10.7.6).

**Quy tắc 8 — Người, lịch sử, tab Ghi nhận, Mở ca**
- Người hiện bằng tên (mã trong tooltip) ở sổ ca, trang ca, lịch sử, tab Ghi nhận (P-05). Hệ thống hiện "Hệ thống".
- Lịch sử thao tác ca, mỗi sự kiện một dòng (người, thời điểm, chi tiết): Mở ca · Nhận ca · Chuyển ca · Thêm bằng chứng · Gửi đề nghị · Gửi lại · Rút · Trả lại · Phê duyệt · Từ chối · Hết hạn · Thi hành lỗi · Thử lại thi hành · Đã áp dụng · Thay thế · Đóng ca. Tên trùng lịch sử đề nghị PRD-C B11.29.
- Tab Ghi nhận và hộp Mở ca: giữ hiện trạng (quyết định 8).
- Nhận ca, Chuyển ca: giữ hành vi hiện có; thông báo B11.11.
- Kịch bản: B10.2.6.

**Quy tắc 9 — Thao tác trên ca không ghi được, hai người cùng thao tác**
- Phát biểu:
  - Nhận ca, Chuyển ca, Gửi đề nghị, Gửi lại, Rút, Đóng ca mà không ghi được (mất kết nối, backend lỗi): trạng thái ca và đề nghị không đổi; hộp đang mở giữ mọi giá trị đã nhập; câu B11.20. Hết phiên đăng nhập: câu B11.21. Không có câu thành công.
  - Sau khi bấm, nút tắt tới khi có kết quả; bấm nhiều lần chỉ ghi một lần.
  - Hai người cùng Nhận một ca Chưa nhận: người bấm sau không nhận được; trang ca tải lại, thấy người phụ trách mới và câu B11.22.
  - Thao tác trên ca mà ca vừa đổi trạng thái do người khác (ví dụ Đóng ca khi đề nghị vừa được gửi): không ghi; trang tải lại; câu B11.22.
  - Quyết định của người duyệt trên đề nghị của ca không ghi được: PRD-C Quy tắc 9b.
- Nguồn gốc: Vision đề xuất sau chấm Happy Hogan PRD-C 03/12 (loại lỗi "thiếu ca lỗi và câu chữ", "thiếu cơ chế chặn"); không đổi quyết định của anh.
- Kịch bản: B10.8.

**Quyền vai trò × hành động** (theo QC 02/12; đối chiếu ở công ty)

| Hành động | Xử lý ca | Duyệt ca | Chỉ đọc | Ghi chú |
|---|---|---|---|---|
| Xem sổ ca, trang ca | Có | Có | Có `[ĐỐI CHIẾU]` | Mỗi lần mở trang ca ghi nhật ký |
| Nhận ca | Có | `[ĐỐI CHIẾU]` | Không | |
| Chuyển ca | Không (QC 02/12) | Có, kể cả ca người khác (QC 02/12) | Không | Giữ hiện trạng `[ĐỐI CHIẾU]` |
| Gửi đề nghị kết luận, Sửa và gửi lại, Gửi đề nghị khác | Người phụ trách | Không | Không | |
| Đóng ca | Người phụ trách | Không | Không | Không qua duyệt `[ĐỐI CHIẾU]` |
| Rút đề nghị | Người phụ trách hiện tại của ca (J5) | Không | Không | |
| Phê duyệt, Trả lại, Từ chối đề nghị của ca | Không | Có (không phải người gửi), ở hàng chờ chung | Không | PRD-C |
| Thử lại thi hành | Không | Có | Không | PRD-C quyết định 13 |
| Xem mọi ứng dụng | Có | Có | `[ĐỐI CHIẾU]` | Ghi nhật ký |

Một người có nhiều vai trò thì có hợp các quyền.

**Vòng đời thực thể:** B4. Chuyển bị cấm, timeout: Quy tắc 1.

### B7. Phụ thuộc giữa Epic

- PRD-C lát 2 (hàng chờ chung cho đề nghị của ca, tách duyệt và thi hành, "Đã thay thế"): phát hành cùng gói này.
- Epic gốc của Ca xung đột (US-034, US-036, US-042 theo ảnh chụp 27/11) `[ĐỐI CHIẾU]`.

### B8. Dependencies & Integrations

| Hệ thống | Dùng làm gì | Khi lỗi |
|---|---|---|
| OneID Core / đội kỹ thuật | Thi hành Tách, Gộp | Thi hành lỗi; Thử lại hoặc Gửi đề nghị khác |
| VNeID | Bằng chứng xác thực của khách | Không có bằng chứng mới; ca ở Đang xử lý |
| Nhật ký truy cập | Ghi lượt mở trang ca, xem mọi ứng dụng | Không ghi được: không hiện dữ liệu tài khoản và danh sách đầy đủ app, câu B11.23, nút Thử lại (Quy tắc 7, hành vi tạm `[ĐỐI CHIẾU]` C3 câu 2) |

### B9. Non-Functional Requirements

| NFR | Mức | Nguồn |
|---|---|---|
| Tải sổ ca, trang ca | `[ĐỐI CHIẾU]` NFR đã duyệt | `docs/architecture/nfr.md` |
| Kết quả thi hành về ca | Ca đổi trạng thái khi có kết quả; người đang xem thấy khi tải lại trang `[ĐỐI CHIẾU]` có tự làm mới không | Quy tắc 1 |
| Nhật ký truy cập | 100% lượt mở trang ca và xem mọi ứng dụng; thời gian lưu `[ĐỐI CHIẾU]` | Quyết định 6, 7 |
| Trạng thái, hạn | Có chữ và biểu tượng, không chỉ màu; tooltip hiện khi rê chuột và khi Tab tới | S12 |

### B10. Kịch bản nghiệm thu nghiệp vụ

Dữ liệu mẫu (giả, dùng chung với PRD-C B10):
- **Người dùng:** anh Tuấn, chị Vy (Xử lý ca); chị Mai, anh Đức (Duyệt ca); chị Lan (Cấu hình hệ thống, không có vai trò ca).
- **App giả:** Cafe Demo, Shop Demo, Sách Demo.
- **Ca** (hạn xử lý mặc định 4 ngày; hạn thi hành 3 ngày sau Phê duyệt; giờ xem 10:00 ngày 01/12/2026, cùng giờ với PRD-C B10):

| Ca | Nhóm · loại | Tài khoản | Trạng thái | Phụ trách | Hạn |
|---|---|---|---|---|---|
| 1024 | Có thể là cùng một người · Cùng số, hai căn cước khác nhau | TK1 Cafe Demo, SĐT 0912 345 678, căn cước 001 090 123 789; TK2 Shop Demo (TK2 còn dùng Sách Demo) | Chờ duyệt (đề nghị Tách của anh Tuấn, gửi 30/11 09:00) | Anh Tuấn | Hạn duyệt 07/12 09:00 |
| 1025 | Gắn nhầm theo báo cáo | TK1 Shop Demo | Đang xử lý | Anh Tuấn | Hạn xử lý 30/11 00:00 (quá hạn 1 ngày) |
| 1026 | Có thể là cùng một người · Số ở OneID này, căn cước ở OneID khác | TK1 Cafe Demo, TK2 Sách Demo | Chưa nhận | — | Hạn xử lý 03/12 00:00 |
| 1027 | Có thể là cùng một người · Không gộp được: số và căn cước ở hai OneID | TK1 Cafe Demo, TK2 Shop Demo | Thi hành lỗi (Gộp, duyệt 27/11 09:00, lỗi "Hồ sơ đang có ca khác hoặc đang bị khóa.") | Chị Vy | Hạn thi hành 30/11 09:00 (quá hạn 1 ngày) |
| 1028 | Có thể là cùng một người · Cùng số, hai căn cước khác nhau | TK1 Shop Demo, TK2 Cafe Demo | Chờ thi hành (Tách, duyệt 01/12 08:00) | Chị Vy | Hạn thi hành 04/12 08:00 |
| 1029 | Gắn nhầm theo báo cáo | TK1 Cafe Demo | Đã đóng 29/11 ("Đã áp dụng: Chặn tài khoản ứng dụng") | Anh Tuấn | — |
| 1030 | Gắn nhầm theo báo cáo | TK1 Sách Demo | Đang xử lý | Anh Tuấn | Hạn xử lý 01/12 20:00 (còn 10 giờ) |

**B10.1 Sổ ca**

| # | Nhãn | Bối cảnh | Hành động | Kết quả nhìn thấy được |
|---|---|---|---|---|
| 10.1.1 | Happy | Dữ liệu mẫu | Anh Tuấn mở Ca xung đột | Tab Ca cần xử lý; lọc Bước "Chưa đóng (6)"; sắp "Ưu tiên (việc cần làm, hạn)". Thứ tự: 1027 (Thi hành lỗi), 1025, 1030, 1026, 1028, 1024 — sắp theo hạn của bước: 1025 quá hạn, 1030 hạn 01/12 20:00, 1026 hạn 03/12, 1028 hạn 04/12, 1024 hạn 07/12 |
| 10.1.2 | Happy | Như trên | Chọn Bước = Thi hành lỗi | Chỉ 1027; số đếm "Thi hành lỗi (1)" |
| 10.1.3 | Happy | Như trên | Bật "Ca của tôi" | 1024, 1025, 1030 |
| 10.1.4 | Happy | Như trên | Xem cột Hạn | 1025 "Hạn xử lý · Quá hạn 1 ngày" đỏ (anh Tuấn phụ trách). 1027 "Hạn thi hành · Quá hạn 1 ngày" không đỏ, có biểu tượng đồng hồ (không phải việc của anh Tuấn). 1024 "Hạn duyệt · Còn 5 ngày" |
| 10.1.5 | Alt | Chị Mai (Duyệt ca) mở sổ ca | Xem cột Hạn | 1027 "Hạn thi hành · Quá hạn 1 ngày" đỏ (Duyệt ca Thử lại được). 1025 không đỏ |
| 10.1.6 | Happy | Như 10.1.1 | Bật "Chỉ quá hạn" | 1025, 1027 |
| 10.1.7 | Edge | Như trên | Chọn Bước = Đã đóng | 1029, kết quả "Đã áp dụng: Chặn tài khoản ứng dụng" ở dòng phụ |
| 10.1.8 | Error | Như trên | Tìm "9999" | Không có dòng; câu B11.13 |
| 10.1.9 | Edge | Như trên | Xem các dòng | Không dòng nào có SĐT, căn cước, tên khách |
| 10.1.10 | Happy | Ca 1030 (thêm ở dữ liệu mẫu): Đang xử lý, anh Tuấn phụ trách, hạn xử lý 01/12 20:00 (còn 10 giờ lúc 10:00 01/12) | Anh Tuấn xem cột Hạn | "Hạn xử lý · Còn 10 giờ", chữ đỏ |
| 10.1.11 | Error | Danh sách ca không tải được | Anh Tuấn mở Ca xung đột | Câu "Chưa tải được danh sách ca. Thử lại." (B11.13), nút Thử lại |
| 10.1.12 | Happy | Như 10.1.1 | Tìm "0900000078" | Ra 1024; dòng không hiện SĐT; trang ca hiện SĐT che "09******78" |
| 10.1.13 | Alt | Như 10.1.1 | Bật "Ca của tôi" rồi xem lọc Bước | Số đếm theo lọc khác: "Chưa đóng (3)" gồm 1024, 1025, 1030 của anh Tuấn |

**B10.2 Trang ca và nút theo vai trò**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.2.1 | Happy | 1025 Đang xử lý | Anh Tuấn mở | Huy hiệu "Đang xử lý"; dải Việc tiếp theo B11.3 dòng Đang xử lý; nút "Gửi đề nghị", "Đóng ca"; nhật ký truy cập thêm 1 dòng |
| 10.2.2 | Happy | 1024 Chờ duyệt | Anh Tuấn mở | Huy hiệu "Chờ duyệt"; khối Đề nghị kết luận: Tách, "Rủi ro cao", Chờ duyệt, anh Tuấn, 30/11 09:00; nút "Xem", "Rút"; không có Phê duyệt, Trả lại, Từ chối; không có Gửi đề nghị, Đóng ca |
| 10.2.3 | Happy | Như trên | Chị Mai mở | Như 10.2.2 nhưng không có "Rút"; có "Xem"; dải Việc tiếp theo nói duyệt ở Yêu cầu phê duyệt |
| 10.2.4 | Happy | Như trên | Chị Mai bấm Xem | Hộp chi tiết khung chung PRD-C, chân hộp Từ chối · Trả lại · Phê duyệt |
| 10.2.5 | Alt | 1026 Chưa nhận, chị Vy đang ở trang ca 1026 | Chị Vy bấm Nhận ca | Câu "Đã nhận ca."; Đang xử lý, người phụ trách chị Vy; lịch sử "Nhận ca" |
| 10.2.6 | Happy | 1024 | Mở tab Lịch sử thao tác | Dòng "Gửi đề nghị · Tuấn · 30/11 09:00 · Tách"; người hiện bằng tên |

**B10.3 Gửi đề nghị kết luận**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.3.1 | Happy | 1025; hộp Gửi đề nghị đang mở, đã chọn Chặn tài khoản ứng dụng, chọn bằng chứng, nhập lý do 40 ký tự | Anh Tuấn bấm Gửi đề nghị trong hộp | Câu B11.9; ca Chờ duyệt; khối Đề nghị kết luận hiện đề nghị Chờ duyệt |
| 10.3.2 | Error | Như trên | Để trống Lý do | Nút Gửi đề nghị tắt; chân hộp "Nhập lý do" |
| 10.3.3 | Error | Như trên | Gõ lý do 301 ký tự | Không nhận ký tự thứ 301; bộ đếm "300/300" |
| 10.3.4 | Alt | 1027 (loại Không gộp được), chị Vy bấm Gửi đề nghị khác | Mở hộp | Tách, Gộp có huy hiệu "Rủi ro cao", chọn được cả hai; dưới ô Lý do có câu B11.6; không có câu nội bộ |
| 10.3.5 | Edge | 1026 (loại Số ở OneID này, căn cước ở OneID khác) sau khi chị Vy nhận | Mở hộp Gửi đề nghị, xem Gộp | Gộp kèm câu B11.7, không chọn được `[ĐỐI CHIẾU]` luật gộp; Tách chọn được |

**B10.4 Sau quyết định**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.4.1 | Happy | 1024; hộp xác nhận Rủi ro cao của đề nghị Tách đang mở | Chị Mai bấm Phê duyệt trong hộp xác nhận | Ca 1024 "Chờ thi hành"; hạn "Hạn thi hành"; khối đề nghị: Đã duyệt · Đang thi hành; dải Việc tiếp theo dòng Chờ thi hành |
| 10.4.2 | Happy | Như trên, thi hành xong | Tải lại trang ca | "Đã đóng"; Kết quả đóng "Đã áp dụng: Tách"; lịch sử "Phê duyệt", "Đã áp dụng", "Đóng ca"; ca rời lọc Chưa đóng |
| 10.4.3 | Alt | 1025 đề nghị Chặn | Chị Mai Phê duyệt | Ca 1025 "Đã đóng" ngay; "Đã áp dụng: Chặn tài khoản ứng dụng"; không có Chờ thi hành |
| 10.4.4 | Alt | 1024 | Chị Mai Trả lại, lý do 20 ký tự | Ca 1024 "Đang xử lý"; khối đề nghị "Bị trả lại", lý do trả lại; anh Tuấn có "Sửa và gửi lại", "Rút"; dải Việc tiếp theo dòng Bị trả lại |
| 10.4.5 | Alt | Như 10.4.4; anh Tuấn đã bấm Sửa và gửi lại và sửa lý do trong hộp | Anh Tuấn bấm Gửi | Ca "Chờ duyệt"; lịch sử "Gửi lại" |
| 10.4.7 | Error | Như 10.4.4 | Anh Tuấn tìm Gửi đề nghị, Đóng ca ở đầu trang | Không có (quyết định 9) |
| 10.4.8 | Alt | Như 10.4.4 | Anh Tuấn bấm Rút, lý do 15 ký tự | Đề nghị "Đã rút"; ca "Đang xử lý"; đầu trang có "Gửi đề nghị", "Đóng ca" |
| 10.4.6 | Alt | 1024 | Chị Mai Từ chối | Ca "Đang xử lý"; khối đề nghị "Bị từ chối"; anh Tuấn gửi được đề nghị mới hoặc Đóng ca |
| 10.4.9 | Edge | 1024 Chờ duyệt, quá hạn duyệt | Hệ thống (không ai bấm) | Đề nghị "Đã hết hạn"; ca 1024 về "Đang xử lý"; anh Tuấn có "Gửi đề nghị", "Đóng ca"; lịch sử "Hết hạn" |
| 10.4.10 | Alt | 1024 Chờ duyệt | Anh Tuấn (người gửi) bấm Rút, lý do 15 ký tự | Đề nghị "Đã rút"; ca "Đang xử lý"; đầu trang có "Gửi đề nghị", "Đóng ca" |
| 10.4.11 | Alt | 1024 Bị trả lại (anh Tuấn gửi); chị Mai Chuyển ca 1024 cho chị Vy | Chị Vy bấm Rút, lý do 15 ký tự | Đề nghị "Đã rút", lịch sử "Rút · Vy"; ca "Đang xử lý", chị Vy có "Gửi đề nghị", "Đóng ca" |
| 10.4.12 | Alt | Như trên, chị Vy bấm "Sửa và gửi lại" thay vì Rút | Chị Vy sửa lý do, bấm Gửi | Ca "Chờ duyệt"; lịch sử "Gửi lại · Vy"; khối đề nghị ghi người gửi chị Vy; tab Của tôi của chị Vy có đề nghị; anh Tuấn không còn nút Rút |
| 10.4.13 | Edge | 1024 Chờ duyệt (anh Tuấn gửi); chị Mai Chuyển ca cho chị Vy | Chị Vy mở trang ca | Khối đề nghị ghi người gửi anh Tuấn; chị Vy có nút "Rút"; anh Tuấn không còn nút Rút |

**B10.5 Thi hành lỗi**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.5.1 | Happy | 1027 Thi hành lỗi | Chị Vy mở | Huy hiệu "Thi hành lỗi"; câu B11.16 với lý do "Hồ sơ đang có ca khác hoặc đang bị khóa."; nút "Gửi đề nghị khác"; không có "Thử lại thi hành" (chị Vy không có vai trò Duyệt ca) |
| 10.5.2 | Happy | Như trên | Anh Đức (Duyệt ca) bấm Thử lại thi hành | Ca "Chờ thi hành"; lịch sử "Thử lại thi hành · Đức" |
| 10.5.3 | Alt | 1027 Thi hành lỗi; chị Vy đã mở hộp Gửi đề nghị khác, chọn Tách, đủ trường | Chị Vy bấm Gửi | Hộp có dòng đầu B11.8. Gửi xong: đề nghị Gộp cũ "Đã duyệt · Đã thay thế", không còn Thử lại; đề nghị Tách mới Chờ duyệt; ca Chờ duyệt |
| 10.5.4 | Error | Như 10.5.3, đã thay thế | Anh Đức mở hộp đề nghị Gộp cũ | Không có nút Thử lại thi hành; huy hiệu "Đã thay thế" |
| 10.5.5 | Edge | 1028 Chờ thi hành | Chị Vy mở | Không có Gửi đề nghị khác, Đóng ca; dải Việc tiếp theo dòng Chờ thi hành |
| 10.5.6 | Error | 1027 Thi hành lỗi, đã Thử lại 3 lần không thành | Anh Đức mở trang ca 1027 | Không có nút Thử lại thi hành; câu PRD-C B11.32; chị Vy vẫn có "Gửi đề nghị khác" |

**B10.6 Đóng ca**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.6.1 | Happy | 1025 Đang xử lý; hộp Đóng ca đang mở, đã chọn "Khách không liên hệ", ghi chú 30 ký tự | Anh Tuấn bấm Đóng ca trong hộp | Câu B11.10; "Đã đóng"; Kết quả đóng "Đóng ca: Khách không liên hệ" |
| 10.6.2 | Error | Như trên | Chọn "Giữ nguyên — dữ liệu đang đúng", không chọn bằng chứng | Nút Đóng ca tắt; chân hộp "Chọn bằng chứng" |
| 10.6.3 | Error | Như trên | Ghi chú 10 ký tự | Nút tắt; bộ đếm "10/1000" |
| 10.6.4 | Edge | 1024 Chờ duyệt | Anh Tuấn tìm nút Đóng ca | Không có |

**B10.7 Dữ liệu cá nhân**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.7.1 | Happy | 1024 | Chị Mai mở trang ca | TK1: SĐT "09******78", căn cước "********3789", app "Cafe Demo". TK2: app "Shop Demo" và nút "Xem mọi ứng dụng (2)"; không thấy "Sách Demo" |
| 10.7.2 | Happy | Như trên | Bấm "Xem mọi ứng dụng (2)" | Hiện "Shop Demo, Sách Demo"; nhật ký truy cập thêm dòng "xem mọi ứng dụng" |
| 10.7.3 | Happy | Như trên | Mở hộp đề nghị Tách từ hàng chờ | Khối tóm tắt ca che như trang ca; chỉ app liên quan; không có "Xem mọi ứng dụng" |
| 10.7.4 | Error | Chị Lan (không có vai trò ca) | Mở menu | Không thấy Ca xung đột `[ĐỐI CHIẾU]`; không thấy đề nghị của ca ở hàng chờ (PRD-C 10.6.6) |
| 10.7.5 | Error | Nhật ký truy cập không ghi được | Chị Mai mở trang ca 1024 | Đầu trang, trạng thái, khối đề nghị hiện; thẻ tài khoản không có tên, SĐT, căn cước, app, thay bằng câu B11.23 và nút "Thử lại" |
| 10.7.6 | Error | Như trên, trang ca đã mở được dữ liệu; nhật ký lại không ghi được | Chị Mai bấm "Xem mọi ứng dụng (2)" | Danh sách không mở; câu B11.23 |

**B10.8 Lỗi ghi và hai người cùng thao tác**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.8.1 | Error | 1026 Chưa nhận; chị Vy và anh Tuấn cùng mở; chị Vy bấm Nhận ca lúc 10:05 | Anh Tuấn bấm Nhận ca | Không nhận được; trang tải lại, người phụ trách chị Vy; câu B11.22 |
| 10.8.2 | Error | Hộp Gửi đề nghị của 1025 đã điền đủ; mất kết nối | Anh Tuấn bấm Gửi đề nghị | Ca vẫn Đang xử lý; hộp giữ mọi giá trị; câu B11.20 |
| 10.8.3 | Error | Hộp Đóng ca của 1025 đang mở; phiên đăng nhập đã hết | Anh Tuấn bấm Đóng ca | Ca vẫn Đang xử lý; câu B11.21 |
| 10.8.4 | Edge | 1025 Đang xử lý; chị Vy (cùng nhóm) vừa được chuyển ca và đã Gửi đề nghị; anh Tuấn còn mở trang cũ | Anh Tuấn bấm Đóng ca | Không ghi; trang tải lại, ca Chờ duyệt; câu B11.22 |

### B11. Câu chữ hiển thị (rà 02/12/2026; B11.20–B11.23 thêm 03/12, rà câu chữ đợt 2 (`04-ui-ux/2026-12-03_ra-cau-chu_ket-qua.md`, Vision theo uỷ quyền POC; chờ anh duyệt ở review cuối), giữ nguyên)

Xưng "anh" theo quy ước portal [ĐỐI CHIẾU]; dùng "Phê duyệt", "Huỷ", "điều kiện" như B11 đã duyệt 02/12 của PRD-A, B, C, E1.

| # | Màn / tình huống | Câu nguyên văn | Kịch bản |
|---|---|---|---|
| 11.1 | Trạng thái ca | "Chưa nhận" · "Đang xử lý" · "Chờ duyệt" · "Chờ thi hành" · "Thi hành lỗi" · "Đã đóng" | 10.1.1 |
| 11.2 | Lọc, sắp, chip | Nhãn "Bước": "Chưa đóng" · "Chưa nhận" · "Đang xử lý" · "Chờ duyệt" · "Chờ thi hành" · "Thi hành lỗi" · "Đã đóng" (kèm "(N)"). Chip "Ca của tôi" · "Chỉ quá hạn" · "Vận hành mở". Sắp "Ưu tiên (việc cần làm, hạn)" · "Hạn gần nhất trước" · "Mới nhất trước" · "Cũ nhất trước" | 10.1.1–10.1.6 |
| 11.3 | Dải Việc tiếp theo | Chưa nhận: "Ca chưa có người phụ trách. Bấm Nhận ca để bắt đầu xử lý." · Đang xử lý (người phụ trách): "Kiểm tra tài khoản và bằng chứng, rồi gửi đề nghị kết luận hoặc đóng ca." · Đang xử lý (người khác): "<Tên> đang xử lý ca này." · Bị trả lại (người phụ trách): "Đề nghị bị trả lại và cần sửa. Bấm Sửa và gửi lại, hoặc Rút đề nghị." · Chờ duyệt: "Đề nghị <kiểu> đang chờ phê duyệt trong Yêu cầu phê duyệt. Hạn duyệt HH:mm dd/mm/yyyy." · Chờ thi hành: "Đề nghị đã được phê duyệt và đang được thi hành. Ca sẽ tự đóng khi thay đổi đã áp dụng." · Thi hành lỗi (người phụ trách): "Chưa thi hành được. Người có vai trò Duyệt ca có thể thử lại, hoặc anh gửi đề nghị khác." · Thi hành lỗi (Duyệt ca): "Chưa thi hành được. Bấm Thử lại thi hành khi đã xử lý nguyên nhân." · Đã đóng: "Ca đã đóng lúc HH:mm dd/mm/yyyy." | 10.2.1, 10.4, 10.5 |
| 11.4 | Hạn, kết quả đóng | "Hạn xử lý" · "Hạn duyệt" · "Hạn thi hành" · "Còn N ngày" · "Còn N giờ" · "Quá hạn N ngày" · tooltip "Hết hạn HH:mm dd/mm/yyyy". Kết quả đóng: "Đã áp dụng: <kiểu>" · "Đóng ca: <lý do đóng>" | 10.1.4, 10.4.2 |
| 11.5 | Hộp Gửi đề nghị | Tiêu đề "Gửi đề nghị kết luận" · câu đầu "Người có vai trò Duyệt ca sẽ phê duyệt đề nghị trước khi thi hành." · nút "Huỷ", "Gửi đề nghị" | 10.3.1 |
| 11.6 | Nhắc dưới ô chữ tự do | "Không ghi số điện thoại hoặc số căn cước đầy đủ." | 10.3.4 |
| 11.7 | Kiểu chưa mở cho loại ca | "Chưa gộp được với loại ca này." [ĐỐI CHIẾU luật gộp] | 10.3.5 |
| 11.8 | Dòng đầu hộp Gửi đề nghị khác | "Đề nghị <kiểu cũ> sẽ chuyển sang Đã thay thế và không thử lại được nữa." | 10.5.3 |
| 11.9 | Gửi xong | "Đã gửi đề nghị <kiểu>. Ca chuyển sang Chờ duyệt." | 10.3.1, 10.5.3 |
| 11.23 | Nhật ký truy cập không ghi được | "Chưa hiện được thông tin khách vì hệ thống chưa ghi được lượt xem. Thử lại." · nút "Thử lại" | 10.7.5, 10.7.6 |
| 11.20 | Thao tác trên ca không ghi được | "Chưa lưu được. Kiểm tra kết nối rồi thử lại." | 10.8.2 |
| 11.21 | Hết phiên đăng nhập | "Phiên đăng nhập đã hết. Anh đăng nhập lại rồi làm lại thao tác." (như PRD-C B11.31) | 10.8.3 |
| 11.22 | Ca vừa đổi do người khác | "Ca này vừa được <tên> cập nhật lúc HH:mm. Thao tác của anh không được ghi nhận." | 10.8.1, 10.8.4 |
| 11.10 | Đóng ca xong | "Đã đóng ca." | 10.6.1 |
| 11.11 | Nhận, chuyển ca | "Đã nhận ca." · "Đã chuyển ca cho <tên>." | 10.2.5 |
| 11.12 | Khối đề nghị, nút | Tiêu đề "Đề nghị kết luận" · "Lịch sử đề nghị" · nút "Xem" · "Rút" · "Sửa và gửi lại" · "Gửi đề nghị khác" · "Thử lại thi hành" · "Xem mọi ứng dụng (N)" (tooltip "Lượt xem được ghi vào nhật ký truy cập.") | 10.2.2, 10.7.2 |
| 11.13 | Danh sách rỗng, lỗi tải | "Không có ca nào." · "Chưa tải được danh sách ca. Thử lại." | 10.1.8, 10.1.11 |
| 11.14 | Sự kiện lịch sử thao tác | "Mở ca" · "Nhận ca" · "Chuyển ca" · "Thêm bằng chứng" · "Gửi đề nghị" · "Gửi lại" · "Rút" · "Trả lại" · "Phê duyệt" · "Từ chối" · "Hết hạn" · "Thi hành lỗi" · "Thử lại thi hành" · "Đã áp dụng" · "Thay thế" · "Đóng ca" | 10.2.6 |
| 11.15 | Chân hộp còn thiếu | "Chọn mục cần xử lý" · "Nhập mã việc cho kỹ thuật" · "Chọn bằng chứng" · "Nhập lý do" | 10.3.2, 10.6.2 |
| 11.16 | Thi hành lỗi, người không có quyền Thử lại (khối đề nghị trên trang ca) | "Chưa thi hành được: <lý do nghiệp vụ>" | 10.5.1 |
| 11.17 | Đầu trang ca, tab (lấy từ nguyên mẫu v6) | Nút "Chép mã" · thông báo "Đã chép mã ca." · nhãn "Ngày mở" · "Người phụ trách" · "Phát hiện" ("Hệ thống" / "Vận hành mở") · "Ngày đóng" · "Kết quả đóng" · tab "Chi tiết" · "Lịch sử thao tác"; bảng lịch sử cột "Sự kiện" · "Người thực hiện" · "Thời điểm" · "Chi tiết" | 10.2.1, 10.2.6 |
| 11.18 | Thẻ tài khoản, khối đề nghị (lấy từ nguyên mẫu v6) | Thẻ "TK1", "TK2" · "Tên" · "Số điện thoại" · "Căn cước" · "Ứng dụng". Khối đề nghị "Người gửi" · "Gửi lúc" · "Mã việc cho kỹ thuật" · "Lý do" · "Lý do trả lại". Hộp chi tiết đề nghị ca: khối "Tóm tắt ca", nhãn "Loại ca" | 10.2.2, 10.7.1 |
| 11.19 | Hộp Gửi đề nghị, Đóng ca, Chuyển ca (lấy từ nguyên mẫu v6) | Dòng phụ "Ca <mã>" · "Kiểu đề nghị" · "Thông tin cần tách" · "Từ tài khoản" · "Sang tài khoản" · "Bằng chứng" · "Lý do" · lựa chọn rỗng "Chọn tài khoản", "Chọn bằng chứng" · gợi ý "Bắt buộc, tối đa 300 ký tự." · Đóng ca: "Lý do đóng", "Ghi chú", gợi ý "Tối thiểu 20 ký tự" · Chuyển ca: tiêu đề và nút "Chuyển ca", nhãn "Người nhận" | 10.3.1, 10.6.1 |
| 11.20 | Sổ ca (lấy từ nguyên mẫu v6) | Phân trang "N ca" · ô Hạn của ca Đã đóng "Ngày đóng dd/mm/yyyy" · lựa chọn rỗng của dropdown "Tất cả" | 10.1.7 |

Câu kế thừa: PRD-C B11.3 (trạng thái đề nghị, thi hành, thêm "Đã thay thế"), B11.6 (hộp lý do), B11.8 (tác động Tách, Gộp), B11.15 (Thi hành lỗi).

### B12. Từ dùng trong tài liệu

| Từ | Nghĩa |
|---|---|
| Ca | Một xung đột định danh cần người xử lý |
| Bước | Trạng thái ca theo Quy tắc 1, cho biết việc tiếp theo |
| Đề nghị kết luận | Đề nghị Tách, Gộp, Rút số, Chặn, Gỡ chặn của một ca |
| Thi hành | Bước thực hiện thay đổi sau khi đề nghị được duyệt |
| App liên quan tới xung đột | App đã cung cấp số hoặc căn cước đang xung đột, và app phát sinh ca |

GLOSS hiện có: `[ĐỐI CHIẾU]`.

### B13. Persona và dữ liệu mẫu

Người dùng là nhân sự vận hành nội bộ: Xử lý ca, Duyệt ca, Chỉ đọc. PERSONA tương ứng `[ĐỐI CHIẾU]`; không có thì ghi là người dùng nội bộ ngoài danh sách persona. Dữ liệu mẫu: B10.

### B14. Industry Lens

| Trường | Nội dung |
|---|---|
| Ngành / bối cảnh | Nền tảng định danh dùng chung; xử lý xung đột định danh (trùng số, trùng căn cước giữa các tài khoản) |
| Quy định liên quan | Luật 91/2025/QH15, NĐ 356/2025/NĐ-CP: chỉ người có nhiệm vụ xử lý dữ liệu cá nhân; ghi nhật ký truy cập — `unverified-current-source` |
| Chuẩn ngành tham khảo | Tách "đã duyệt" khỏi "đã thực hiện" trong quản trị định danh và quản lý thay đổi; duyệt hai người cho thao tác trên định danh |
| Sản phẩm tương tự | SailPoint, Okta Identity Governance (yêu cầu chỉ xong khi đã cấp); ServiceNow Change — theo hiểu biết chung, chưa tra lại |
| Rủi ro đặc thù | Tách, Gộp sai làm khách mất tài khoản hoặc lộ dữ liệu sang người khác; ca đóng trên giấy trong khi định danh vẫn sai |

### B15. Rủi ro, Open Risks, Câu hỏi mở

**B15.1 Rủi ro**

| Rủi ro | Mức | Giảm thiểu |
|---|---|---|
| Backend không biết kết quả thi hành | Cao | Giả định B6.1: thêm thao tác ghi kết quả cho đội kỹ thuật |
| Ca kẹt ở Chờ thi hành lâu, không ai thấy | Trung bình | Lọc Chờ thi hành; KPI; thông báo ngoài portal (câu hỏi) |
| DPO không đồng ý ẩn app hoặc yêu cầu che thêm | Trung bình | Quy tắc 7 đã ẩn mặc định; đổi cách che chỉ đổi hàm hiển thị |

**B15.2 Open Risks**
- Mọi baseline KPI: PO OneID lấy số nền từ sổ ca hiện có (3 tháng trước revamp) trước khi chốt brief ở công ty; không có dữ liệu thì đo 1 tháng sau phát hành.
- Hạn xử lý, hạn duyệt, hạn thi hành thật của môi trường thật.

**B15.3 Câu hỏi mở**

| # | Câu hỏi | Hỏi ai | Đích |
|---|---|---|---|
| 1 | Đóng ca không qua duyệt hai người có chủ ý không | Effective truth / anh Hải | Hoãn tới khi viết brief |
| 2 | Duyệt ca chuyển được ca của người khác; Xử lý ca không chuyển được: chủ ý? Duyệt ca nhận ca được không | Effective truth | Hoãn tới khi viết brief |
| 3 | Kiểu nào có thi hành kỹ thuật (Rút số, Gỡ chặn) | Effective truth (US-042) | Chặn brief |
| 4 | Thi hành lỗi rồi dữ liệu tự đúng lại: có cho Đóng ca "Giữ nguyên" từ Thi hành lỗi không (hiện cấm) | Anh Hải | Hoãn, sau nguyên mẫu |
| 7 | Bằng chứng bắt buộc khi gửi đề nghị: ca chưa có bằng chứng (khách chưa tự xác thực) không gửi được đề nghị, không đóng được bằng "Giữ nguyên" — đúng hiện trạng QC; giữ? | Effective truth | Hoãn tới khi viết brief |
| 8 | ~~Chuyển ca khi có đề nghị mở: ai Rút, ai gửi lại~~ | Jarvis theo uỷ quyền POC | **Đã đóng 03/12 (J5):** người phụ trách hiện tại Rút, Sửa và gửi lại, thành người gửi của lần gửi lại |
| 5 | Ai thấy và xử lý khi quá hạn thi hành (đội kỹ thuật ngoài portal) | Anh Hải / đội OneID Core | Hoãn tới khi viết brief |
| 6 | P-16 do dữ liệu QC hay hạn xử lý thật không thực tế | Đội Ca xung đột | Hoãn tới khi có số liệu thật |

### B16. Mã hiện có bị chạm (theo ảnh chụp 27/11 — kiểm lại toàn bộ ở công ty)

| Mã | Nội dung theo ảnh chụp | Gói này chạm thế nào |
|---|---|---|
| SCREEN-045 · FR-028 · US-034 | Sổ ca, lọc, tìm, Ghi nhận | Lọc theo bước, sắp, hạn, màu |
| SCREEN-046 · US-036 | Mở tay ca | Chỉ P-05, câu chữ |
| SCREEN-047 · US-034 | Xem ca, lịch sử | Dải việc tiếp theo, khối đề nghị kết luận, che dữ liệu, app liên quan, nhật ký truy cập |
| SCREEN-047 · US-042 | Nhận ca, Chuyển ca | Giữ hành vi |
| SCREEN-048 · US-042 | Kết luận ca, thi hành | Đóng ca khi Đã áp dụng; Gửi đề nghị khác; bỏ nút duyệt khỏi trang ca |
| BR-014 | Duyệt hai người | Xử lý ca gửi, Duyệt ca duyệt |

## C. Việc phải làm ở công ty

### C1. Cần đối chiếu effective truth

| # | Điều gói đang giả định | Theo ảnh chụp ngày | Kiểm ở đâu | Nếu khác thì ảnh hưởng mục nào |
|---|---|---|---|---|
| 1 | Hiện tại ca đóng khi đề nghị được duyệt | 02/12 (QC) | Repo US-042, SCREEN-048 | Quy tắc 1; mức thay đổi backend |
| 2 | Backend biết kết quả thi hành từng đề nghị | 02/12 (QC lịch sử ca) | Tech lead | Quy tắc 1, B6.1 |
| 3 | Kiểu đề nghị theo loại ca; kiểu nào có thi hành kỹ thuật | 02/12 (QC: Tách, Gộp có; Chặn không) | Repo US-042 | Quy tắc 1, 5; PRD-C Quy tắc 1 |
| 4 | Mỗi ca tối đa một đề nghị mở | 02/12 (QC) | Repo | B6.1 |
| 5 | Quyền Nhận ca, Chuyển ca, Đóng ca theo vai trò | 02/12 (QC) | Repo, BR-014 | Bảng quyền |
| 6 | Cách che SĐT, căn cước; có nút hiện đầy đủ không | 02/12 (QC) | Repo | Quy tắc 7 |
| 7 | Vai trò Chỉ đọc xem được trang ca | 27/11 (inventory) | Repo | Bảng quyền, Quy tắc 7 |
| 8 | Hạn xử lý, hạn duyệt, hạn thi hành | 02/12 (QC) | Repo | Quy tắc 1, 3 |
| 9 | Luật gộp cho loại "Số ở OneID này, căn cước ở OneID khác" | 02/12 (QC câu trong hộp) | Repo, PO / Security | Quy tắc 5, B11.7 |
| 10 | **Ảnh hưởng chéo lên PRD-C v1.2 (J5):** với đề nghị của ca, Rút do người phụ trách hiện tại (không chỉ người gửi); "Sửa và gửi lại" đổi người gửi của lần gửi lại; tab Của tôi, tab Chờ duyệt, chân hộp xét theo người gửi lần gần nhất (cùng PRD-E2 J2) | Lab 03/12 | Gói PRD-C v1.2 | PRD-C Quy tắc 3, 5, 8; bảng quyền |

### C2. Ký hiệu cần thay bằng định danh thật

Gói không dùng ký hiệu tenant, Jira hay portal. App, người, ca trong B10 là dữ liệu giả.

### C3. Câu hỏi chỉ trả lời được ở công ty

| # | Câu hỏi | Hỏi ai | Chặn gì |
|---|---|---|---|
| 1 | Trang ca hiện mã OneID, tên che, SĐT và căn cước che, mức xác thực, bằng chứng VNeID; chỉ app liên quan tới xung đột, app khác ẩn sau "Xem mọi ứng dụng" có ghi nhật ký; ghi nhật ký mỗi lần mở trang ca; ô chữ tự do chỉ có câu nhắc. Như vậy có đủ theo Luật 91/2025/QH15, NĐ 356/2025/NĐ-CP và nguyên tắc số 5 của BRD không? Tìm theo SĐT, căn cước có cần ghi nhật ký truy cập không | DPO / Legal | Điều kiện khả thi 2 |
| 2 | Nhật ký truy cập lưu ở đâu, bao lâu; ghi không được thì có chặn mở trang không | Kiến trúc sư | Quy tắc 7, B9 |
| 3 | Công sức đổi luật đóng ca theo "Đã áp dụng" và nối kết quả thi hành | Tech lead | Điều kiện khả thi 1 |
| 4 | Thử lại thi hành an toàn, giới hạn số lần | Đội OneID Core | Điều kiện khả thi 3 (cùng PRD-C C3 câu 3) |
| 5 | Đo KPI ở đâu | Đội dữ liệu | B3 |

### C4. Bước tiếp theo ở công ty

1. Đối chiếu C1.
2. Phần A → Discovery summary trên Notion công ty; quyết định A4 → sổ Quyết định (sau khi anh duyệt).
3. Phần B → solution brief v0.2 trong thư mục Epic ở OneID-phase0, chạy danh sách tự kiểm của mẫu brief.
4. Tiếp bước 4–6 của quy trình công ty.

## Tự kiểm trước khi chốt ở Lab

- [x] Không có URL nội bộ, tên tenant hay app thật, số Jira, email, dữ liệu khách thật
- [x] Không có mã mới hay mã tạm; mã cũ đều ghi "theo ảnh chụp" và có dòng ở C1 hoặc B16
- [x] Phần A có vấn đề gốc, ≥ 2 phương án, checklist, phản biện 5 góc, kết luận khả thi
- [x] KPI có công thức, nguồn đo, và ghi rõ đã đo được chưa
- [x] Mỗi tính năng Must có ≥ 1 kịch bản Happy và kịch bản Error cho đầu vào sai
- [x] A5 mô tả đủ những gì nguyên mẫu chứng minh (MVP v6, nghiệm thu Đạt 02/12/2026)
- [x] Không còn "chờ SA / chờ ECMP" trong kịch bản; chỗ đó nằm ở B15 hoặc C3
- [x] File tự đứng được: không "như đã bàn", sơ đồ mermaid, không nhúng ảnh

## Nguồn

- `admin-portal-revamp/01-feature-inventory/admin-portal_feature-inventory_v1_viec-can-xu-ly_ung-dung.md` (UI QC 27/11/2026)
- `admin-portal-revamp/01-feature-inventory/admin-portal_quet-qc_28-11-2026.md` (quét QC chỉ đọc 28/11/2026)
- `admin-portal-revamp/02-enhancement/ca-xung-dot/enhancement_ca-xung-dot_NHAP.md` (bước 1–4, kiểm QC 02/12/2026)
- Gói đã chốt ở Lab (`99_ban-giao/admin-portal-revamp/`): PRD-C Yêu cầu phê duyệt v1.2 (Quy tắc 2, 9, 9b, 10, 11; B11.13, B11.31, B11.32)
- `admin-portal-revamp/TRANG-THAI.md` mục 5 (02/12/2026)

## Nhật ký

| Ngày | Phiên bản | Thay đổi |
|---|---|---|
| 10/12/2026 | v0.10 | Lời anh 10/12 16:40 (phiếu Jarvis 22): quyết định 11 (sổ ca 15 dòng mỗi trang; nút ⋯ theo PRD-C quyết định 53); A5 MVP v21 (nghiệm thu Đạt vòng 1) |
| 03/12/2026 | v0.9 | B10.1.12 đổi số tìm thành "0900000078" (dải số giả, khớp kiểm dữ liệu giả của nguyên mẫu MVP v9); kết quả che "09******78" giữ nguyên |
| 03/12/2026 | v0.8 | Câu chữ rà câu chữ đợt 2 (`04-ui-ux/2026-12-03_ra-cau-chu_ket-qua.md`, Vision theo uỷ quyền POC; chờ anh duyệt ở review cuối): giữ B11.20–11.23 |
| 03/12/2026 | v0.7 | Chấm vòng 2 ĐẠT 92,5/100. Sửa F1: B10.1.1 "Chưa đóng (6)" và thứ tự có 1030; B10.1.3 có 1030. Ca 1030 chỉ có ở gói, chưa có trong nguyên mẫu (A5) |
| 03/12/2026 | v0.6 | Sửa theo chấm Happy Hogan vòng 1 (70/100): nhật ký truy cập không ghi được (Quy tắc 7, B8, B11.23, 10.7.5–6); 6 kịch bản (hạn dưới 24 giờ với ca 1030, lỗi tải, tìm SĐT, số đếm, hết hạn, Rút khi Chờ duyệt); B11.7, B11.13 trỏ đúng; tách 10.2.5, 10.4.1; A5, B15.2, C3 câu 1, nhãn PRD-C v1.2. D1 do Jarvis quyết theo uỷ quyền POC (J5): người phụ trách hiện tại Rút, Sửa và gửi lại, thành người gửi; Quy tắc 1, 4, bảng quyền, B15.3 câu 8 đóng, C1 ảnh hưởng chéo PRD-C, 3 kịch bản 10.4.11–10.4.13 |
| 03/12/2026 | v0.5 | (bổ sung trước khi gửi chấm) mục Nguồn dẫn PRD-C v1.2 |
| 03/12/2026 | v0.5 | Vision rà trước theo 5 loại lỗi lặp của Happy Hogan, không đổi quyết định của anh: sơ đồ vòng đời ca thêm giới hạn Thử lại (PRD-C v1.2, J3, chờ anh xác nhận); Quy tắc 9 (thao tác trên ca không ghi được, bấm trùng, hai người cùng Nhận ca, ca đổi giữa chừng; B11.20–B11.22); nhóm kịch bản B10.8, 10.5.6; tách 10.2.5, 10.3.1, 10.4.5, 10.5.3, 10.6.1; nguồn dẫn PRD-C v1.2 |
