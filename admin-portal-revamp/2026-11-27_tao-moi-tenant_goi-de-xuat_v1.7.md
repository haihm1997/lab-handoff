---
doc_type: goi-de-xuat-lab
template_version: v0.1 (27/11/2026)
chu_de: "Admin portal revamp — PRD-A Tạo mới tenant (Epic liên quan theo ảnh chụp: US-070, US-116)"
phien_ban: v1.7
ngay: 2026-12-12
nguoi_chot: Hoàng Hải
trang_thai: "Đã chốt ở Lab theo lời anh 12/12/2026 19:19 (final check MVP v26, phiếu Jarvis 11; nháp v0.27): quyết định 52–60 anh xác nhận"
anh_chup_nguon: "feature-inventory v1 (UI QC ngày 27/11/2026); enhancement tạo mới tenant v1 (27/11/2026); Hướng dẫn onboarding tenant OneID (cập nhật 26/11/2026); quyết định anh Hải 27/11–02/12/2026; gói đã chốt ở Lab PRD-B v1.0, PRD-C v1.2, PRD-E1 v1.0, PRD-E2 v1.0; feedback DS ứng dụng v13 (08/12/2026, so portal QC 08/12/2026); lời anh 10/12/2026; lời anh 12/12/2026 (phiếu Jarvis 01, nút Kiểm tra mã ECMP)"
dich_o_cong_ty: "OneID-phase0/<thư mục Epic admin portal>/ → Discovery summary (phần A) + solution brief v0.2 (phần B)"
nguyen_mau: "admin-portal-revamp/04-ui-ux/2026-12-12_admin-portal-gop-day-du_mvp_v26.html (nút Kiểm tra mã touchpoint ECMP, Quy tắc 13; nghiệm thu Đạt 12/12/2026 vòng 1; chờ anh final check); admin-portal-revamp/04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v20.html (Ngưng sử dụng không huỷ đề nghị cấu hình, chỉ huỷ Kích hoạt; nghiệm thu Đạt 10/12/2026 vòng 2, anh duyệt 10/12/2026 16:15); admin-portal-revamp/04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v19.html (feedback DS ứng dụng v13: Kích hoạt lại, hộp chặn Ngưng sử dụng, lọc Chưa phát hành / Đã phát hành, đang tải, chưa có tenant, Mã host; nghiệm thu Đạt 10/12/2026 vòng 3, anh duyệt 10/12/2026 16:15); admin-portal-revamp/04-ui-ux/2026-12-01_tenant-va-phe-duyet_mvp_v5.html (anh duyệt 01/12/2026; hộp khung chung và xác nhận Rủi ro cao theo PRD-C); 2026-11-30_vong-doi-tenant_mvp_v3.html (nghiệm thu Đạt 30/11/2026); 2026-11-27_vong-doi-tenant_mvp_v2.html (anh duyệt 27/11/2026); bản trước: 2026-11-27_tao-moi-tenant_v1.html, 2026-11-27_vong-doi-tenant_mvp_v1.html"
---

# Gói đề xuất — Tạo mới tenant (PRD-A)

## 0. Tóm tắt (đọc trong 1 phút)

- **Vấn đề:** người vận hành tạo tenant bằng một hộp nhỏ, rồi phải tự tìm các ô cấu hình ở nhiều tab. Theo ảnh chụp, mỗi tab gửi một đề nghị riêng, nên cần ít nhất 3 đề nghị cấu hình và 1 đề nghị kích hoạt. Mức sẵn sàng nằm rải 3 nơi. Hộp Kích hoạt không cho biết trước còn thiếu gì.
- **Giải pháp đã chốt ở Lab:**
  - Màn tạo thành **trang riêng**, chia **4 section dạng toggle** trên cùng một trang. Section 1 "Thông tin tổng quan" chứa mọi trường bắt buộc để tạo; ba section sau chứa cấu hình cần để kích hoạt. Mỗi section có trạng thái ở đầu (Đủ · Còn thiếu · Lỗi) và dòng tóm tắt khi thu lại. Thanh đáy cố định giữ câu "Còn thiếu N mục để kích hoạt" và nút Tạo (quyết định 25–30, thay quyết định 8).
  - Checklist sẵn sàng 2 chặng (đủ để kích hoạt, đủ để nhận liên kết) ở tab Tổng quan và hộp Kích hoạt.
  - Tạo tenant **không cần duyệt**. Cấu hình nhập trên màn tạo **tự gửi thành một đề nghị gộp "Cấu hình khởi chạy"**. Kích hoạt vẫn là đề nghị riêng.
  - Điều kiện kích hoạt **đổi theo Kiểu danh tính**: "Dùng danh tính OneID" không cần khoá IDRS và mã điều khoản ECMP.
  - **Avatar thành tuỳ chọn ở cả hai chặng**.
- **Mỗi tenant tối đa 1 đề nghị cấu hình hoặc Kích hoạt đang mở** (Chờ duyệt hoặc Bị trả lại); Ngưng sử dụng luôn gửi được; khi được duyệt thì đề nghị Kích hoạt đang mở tự huỷ, đề nghị cấu hình và phát hành nội dung giữ nguyên (quyết định 50, 51). Kiểu "Dùng danh tính OneID" chỉ có chặng "đủ để kích hoạt".
- **Gom luật theo PRD-C (01/12/2026):** hộp đề nghị theo khung chung của PRD-C, thao tác người duyệt theo bảng thẻ loại, Phê duyệt Ngưng sử dụng qua hộp xác nhận Rủi ro cao, câu sau quyết định dùng chung. Kích hoạt khi có đề nghị mở vẫn mở hộp, có nút "Xem đề nghị", nút Gửi tắt; Ngưng sử dụng khi đã có đề nghị Ngưng sử dụng chờ duyệt hiện thông báo nổi (quyết định 39–44).
- **Nút Kiểm tra mã ECMP (anh chốt 12/12/2026, quyết định 52–60):** cạnh ô Mã touchpoint ECMP có nút "Kiểm tra mã"; portal tra ECMP theo mã và tự điền 4 trường (Mã điều khoản ECMP, Consent SSO, Consent gộp — app, Consent gộp — OneID), điền xong thì chỉ đọc. Không bắt buộc kiểm trước khi Tạo. Trang tenant có cùng nút ở hộp sửa thẻ ECMP (PRD-B quyết định 34). Gọi ECMP lúc nhập là ngoại lệ phase 1 anh đã xác nhận. Cần API tra theo touchpoint ở công ty.
- **KPI chính:** số đề nghị trên mỗi tenant từ lúc tạo tới lúc kích hoạt. Target là 2 (một cấu hình, một kích hoạt).
- **Điều cần đối chiếu lớn nhất ở công ty:** luật kiểm điều kiện kích hoạt và Mức sẵn sàng nhận liên kết hiện đang cố định 8 điều kiện cho mọi tenant và có tính avatar. Gói này đổi cả hai, nên cần đội backend xác nhận.

## A. Khám phá (ở công ty chuyển thành Discovery summary)

### A1. Vấn đề

- **Ai gặp:**
  - Người vận hành vai trò Cấu hình hệ thống, khi onboard một app đối tác.
  - Người duyệt, vì phải duyệt nhiều đề nghị lẻ của cùng một tenant.
- **Khi nào:** từ lúc tạo tenant tới lúc tenant Hoạt động và lên danh mục Mini App.
- **Mất gì:**
  - Hộp tạo chỉ có Mã, Tên, Mô tả, Kiểu danh tính, Lý do. Mọi thứ còn lại nằm ở 4 tab khác (feature-inventory v1, UD-03, UD-05; theo ảnh chụp 27/11).
  - Mỗi tab cấu hình gửi đề nghị theo lô riêng: Tổng quan, Kết nối kỹ thuật, Liên kết & IDRS. Như vậy là ít nhất 3 đề nghị cấu hình rồi mới tới đề nghị Kích hoạt (UD-07, UD-13, UD-15). Đây là **em suy luận** từ mô tả UI, cần đếm lại trên QC.
  - Hộp Kích hoạt chỉ báo "thiếu thì đề nghị bị từ chối", không nói thiếu gì (P-07).
  - Mức sẵn sàng nằm rải 3 nơi: băng điều kiện kích hoạt, Mức sẵn sàng đăng nhập, Mức sẵn sàng liên kết (P-09).
  - Nhãn "Kiểu danh tính" chồng lên radio đầu tiên trong hộp tạo (P-06).
  - Băng "đang chờ duyệt" không ghi người gửi, không có Xem hay Rút (P-20).
- **Bằng chứng:**
  - Feature-inventory v1, mục 4.2 và mục 5 (ảnh chụp UI QC 27/11/2026).
  - Hướng dẫn onboarding tenant OneID (26/11/2026): 8 điều kiện kích hoạt, 6 điều kiện nhận liên kết, mọi ô điều kiện đều "Qua duyệt".
- **Vấn đề gốc:** thứ tự onboarding (cần gì, theo thứ tự nào, đã đủ chưa) không có trên giao diện. Nó chỉ nằm trong tài liệu hướng dẫn và trong đầu người vận hành.

### A2. Phương án

| # | Phương án | Ưu | Nhược | Chọn / Loại |
|---|---|---|---|---|
| 1 | **Checklist tối thiểu + trang tạo mới** (trường bắt buộc để tạo, các trường kích hoạt nhập được nhưng không chặn, checklist ngay trên màn tạo) | Tạo được sớm khi chưa đủ thông tin kỹ thuật từ đối tác; thấy ngay còn thiếu gì | Phải định nghĩa đường duyệt cho cấu hình nhập lúc tạo | **Chọn** |
| 2 | Wizard bắt buộc nhập đủ mới cho tạo | Một lần là xong | Đối tác thường chưa có JWKS, deeplink, khoá IDRS → tạo trễ hoặc nhập giá trị giả | Loại |
| 3 | Giữ hộp tạo, chỉ thêm checklist dẫn link tới từng tab | Ít thay đổi | Không đạt mục tiêu "bổ sung trường trên màn tạo" | Loại |

**Đường duyệt cho cấu hình nhập lúc tạo:**

| # | Cách | Chọn / Loại |
|---|---|---|
| a2 | Tạo tenant là một đề nghị | Loại: thêm một vòng duyệt ngay từ đầu |
| i | Lưu cấu hình ở trạng thái chưa hiệu lực, đề nghị Kích hoạt duyệt tất cả | Loại: phải dựng trạng thái mới, việc sửa trước kích hoạt khó định nghĩa |
| **ii** | **Tạo tenant ngay (không duyệt), phần cấu hình tự gửi thành một đề nghị gộp "Cấu hình khởi chạy"** | **Chọn**: giữ luật "cấu hình qua duyệt" (BR-014), dùng lại cơ chế đề nghị theo lô |
| iii | Màn tạo chỉ nhận trường tạo | Loại: trùng phương án 3 |

### A3. Checklist và phản biện

**Checklist**

| Mục | Kết quả | Ghi chú |
|---|---|---|
| Dữ liệu cá nhân | Đạt | Chỉ cấu hình kỹ thuật của app (địa chỉ, khoá công khai, mã ECMP). Không có dữ liệu khách |
| Consent ở đâu, theo mục đích nào | Đạt | Chỉ lưu mã tham chiếu ECMP. Portal kiểm mã có trên ECMP lúc gửi (theo tài liệu onboarding). Từ 12/12/2026 portal còn đọc điều khoản và consent theo touchpoint khi bấm Kiểm tra mã; chỉ đọc, không tạo hay sửa consent (Quy tắc 13) |
| Khách rút lại thế nào | Không áp dụng | Không chạm consent của khách |
| Chuyển giữa các pháp nhân | Đạt | Cấu hình do vận hành OneID nhập; không chuyển dữ liệu khách |
| Phụ thuộc hệ thống và khi lỗi | Có điều kiện | ECMP (kiểm mã), endpoint JWKS của Host Backend, hộp IDRS. Không phản hồi lúc bấm Tạo: vẫn tạo tenant, cấu hình giữ lại để gửi lại (Quy tắc 3 ngoại lệ 2, quyết định 11). Trả lời "không hợp lệ": không tạo, chỉ ô sai (Quy tắc 3 ngoại lệ 1). Kiểm tra mã lúc nhập (Quy tắc 13): ECMP lỗi thì nhập tay, không chặn tạo; cần API tra theo touchpoint `[ĐỐI CHIẾU]` |
| Lộ việc khách có tài khoản ở app khác | Đạt | Không liên quan |
| Có KPI chính, guardrail, cách đo | Có điều kiện | Đo được từ Nhật ký thay đổi và hàng chờ đề nghị; baseline chưa có |

**Phản biện 5 góc (phương án được chọn)**

| Góc | Rủi ro | Cách kiểm chứng rẻ nhất |
|---|---|---|
| Người vận hành | Form dài 5 khối, nhập dở rồi bỏ; hiểu nhầm "Tạo tenant" là đã xong | Nguyên mẫu HTML, cho 1–2 người vận hành onboard thử một tenant giả, đo thời gian và chỗ dừng |
| Kỹ thuật | Luật kiểm kích hoạt và Mức sẵn sàng nhận liên kết đang cố định 8 và 6 điều kiện; đổi theo kiểu danh tính và bỏ avatar cần sửa backend | Hỏi tech lead: luật kiểm nằm ở đâu, có cấu hình theo kiểu được không |
| Pháp lý | Thấp. Mã điều khoản ECMP bỏ khỏi điều kiện với kiểu "Dùng danh tính OneID": cần chắc kiểu này không cần điều khoản liên kết | Hỏi ECMP / Legal ở công ty (C3) |
| Vận hành | Đề nghị gộp lớn, người duyệt khó soát; một ô sai làm cả đề nghị bị từ chối | Hộp duyệt chia nhóm theo khối; nút Trả lại hay Từ chối định nghĩa riêng (B15) |
| Chi phí, thời gian | Thêm trang mới, component checklist dùng ở 3 nơi, đổi luật backend | Ước lượng với dev ở công ty; tách Should khỏi Must (B5) |

**Kết luận khả thi:** Có điều kiện. Điều kiện là backend xác nhận đổi được luật kiểm theo kiểu danh tính và bỏ avatar ở hai chặng.

### A4. Quyết định đã chốt ở Lab

| # | Ngày | Quyết định | Lý do |
|---|---|---|---|
| 1 | 27/11/2026 | Phương án checklist tối thiểu + làm lại màn tạo, checklist ngay trên màn tạo | Giải P-06, P-07, P-09 |
| 2 | 27/11/2026 | Tạo tenant không cần duyệt | Tenant Mới tạo chưa phục vụ khách |
| 3 | 27/11/2026 | Cấu hình nhập trên màn tạo tự gửi thành một đề nghị gộp "Cấu hình khởi chạy"; Kích hoạt là đề nghị riêng | Giữ BR-014, giảm số đề nghị |
| 4 | 27/11/2026 | Bảng trường: xem Quy tắc 2 và Quy tắc 4 (mục B6.3) | Theo tài liệu onboarding 26/11 |
| 5 | 27/11/2026 | Avatar tuỳ chọn ở cả hai chặng; thiếu thì dùng avatar chữ, kể cả trên danh mục Mini App | Anh Hải chốt |
| 6 | 27/11/2026 | Kiểu "Dùng danh tính OneID" bỏ khoá IDRS và mã điều khoản ECMP khỏi điều kiện kích hoạt | Kiểu này không dò IDRS, không tạo liên kết |
| 7 | 27/11/2026 | "Chính sách tích hợp" không phải ô nhập, do đề nghị Trust Host Backend sinh ra; Consent SSO và Consent gộp là tuỳ chọn | Theo tài liệu onboarding 26/11 |
| 8 | 27/11/2026 | Màn tạo là trang riêng: form trái, checklist phải | Đủ chỗ cho 5 khối và checklist |
| 9 | 27/11/2026 | Giữ duyệt hai người (BR-014); nút Trả lại ẩn/hiện theo từng loại đề nghị, định nghĩa trong PRD từng tính năng | Quyết định chung của revamp |
| 10 | 27/11/2026 | Kiểu "Dùng danh tính OneID" không có chặng 2 "Đủ để nhận liên kết"; chỉ cần Hoạt động | Kiểu này không bật Nhận liên kết |
| 11 | 27/11/2026 | ECMP hoặc JWKS không phản hồi lúc bấm Tạo: vẫn tạo tenant, phần cấu hình chưa gửi và được giữ lại để gửi lại | Tạo trước, bổ sung sau |
| 12 | 27/11/2026 | Đề nghị gộp "Cấu hình khởi chạy" có nút Trả lại | Người gửi sửa và gửi lại trên cùng đề nghị |
| 13 | 27/11/2026 | Mỗi tenant tối đa 1 đề nghị đang mở; chỉ tính đề nghị cấu hình tenant và Kích hoạt; Bị trả lại vẫn tính là đang mở | Giải xung đột khi đổi cấu hình lúc đang chờ duyệt; chấm điểm IDRS và nội dung Mini App có hàng chờ riêng |
| 14 | 27/11/2026 | Ngưng sử dụng luôn gửi được, bất kể tenant đang có đề nghị mở | Đường duy nhất để dừng app khi có sự cố |
| 15 | 27/11/2026 | Khi Ngưng sử dụng được duyệt, đề nghị cấu hình hoặc Kích hoạt đang mở của tenant tự huỷ. Đề nghị phát hành nội dung không tự huỷ (quyết định 50). **Phần đề nghị cấu hình đã thay bởi quyết định 51** | Tránh tenant đã ngưng bị duyệt Kích hoạt trở lại |
| 16 | 27/11/2026 | Lý do cho Trả lại, Từ chối, Rút dùng một luật: 10–1000 ký tự, có bộ đếm | Giải P-17 |
| 17 | 27/11/2026 | Nguyên mẫu theo thiết kế mới, đơn giản, tập trung vận hành hiệu quả; không bám giao diện portal hiện tại | Revamp mở về UI/UX |
| 18 | 27/11/2026 | Đề nghị Kích hoạt cần lý do: bắt buộc, tối đa 300 ký tự như hiện nay (cùng luật với mọi ô lý do khi gửi đề nghị) | Anh Hải chốt khi xem nguyên mẫu v1 |
| 19 | 27/11/2026 | Khi có PRD-B (giỏ thay đổi): tenant có đề nghị mở vẫn được thêm vào giỏ, chỉ chặn gửi | Gói PRD-B quyết định 7 |
| 20 | 27/11/2026 | **Thay một phần quyết định 13:** tham số chấm điểm IDRS và form thu thập là cấu hình tenant, đi qua giỏ và tính vào luật 1 đề nghị mở. Chỉ nội dung Mini App giữ hàng chờ riêng. Đề nghị có dòng chấm điểm IDRS mang huy hiệu "Rủi ro cao" | Anh Hải chốt sau khi xem nguyên mẫu (màn B8) |
| 21 | 27/11/2026 | Đề nghị Kích hoạt chỉ có Phê duyệt hoặc Từ chối, không có Trả lại | Anh Hải chốt |
| 22 | 27/11/2026 | Dòng "Huỷ" trong Nhật ký thay đổi (khi Ngưng sử dụng được duyệt) ghi người thực hiện là "Hệ thống", lý do là câu B11.11. Từ 10/12/2026 chỉ áp cho đề nghị Kích hoạt (quyết định 51) | Anh Hải duyệt theo nguyên mẫu MVP v2 |
| 23 | 27/11/2026 | Mỗi tenant tối đa 1 đề nghị Ngưng sử dụng chờ duyệt; khi đang có, nút Ngưng sử dụng bị chặn kèm lý do | Anh Hải duyệt theo nguyên mẫu MVP v2 |
| 24 | 27/11/2026 | Nút Phê duyệt trong hộp duyệt Ngưng sử dụng màu đỏ như nút Ngưng sử dụng | Duyệt việc này dừng app với khách và huỷ đề nghị đang mở; anh Hải chốt |
| 25 | 30/11/2026 | **Thay quyết định 8:** trang tạo chia 4 section dạng toggle trên cùng một trang; bỏ cột checklist bên phải; thanh đáy cố định giữ câu "Còn thiếu N mục để kích hoạt" và nút Hủy / Tạo tenant | Trang dài, khó kiểm soát nội dung đã nhập; trạng thái ở đầu section đã thay vai trò cột checklist. Anh Hải chốt |
| 26 | 30/11/2026 | Trạng thái section có 3 mức: **Đủ** (tick xanh) · **Còn thiếu** ("Còn thiếu N mục để kích hoạt") · **Lỗi** ("N lỗi"). Section 1 xét "đủ để tạo"; section 2–4 xét "đủ để kích hoạt" | Phần lớn trường là "bắt buộc để kích hoạt"; tick chỉ theo "đủ để tạo" sẽ báo xanh khi còn trống. Anh Hải chốt |
| 27 | 30/11/2026 | Section 1 "Thông tin tổng quan" gồm Mã, Tên hiển thị, Mô tả, Avatar, Kiểu danh tính, Lý do nghiệp vụ. Xong section 1 là bấm Tạo được | Gom mọi trường bắt buộc để tạo vào một chỗ; giữ nhánh "tạo trước, bổ sung sau". Anh Hải chốt |
| 28 | 30/11/2026 | Điều hướng gợi ý, không khoá: mỗi section có "Tiếp tục" và (section 2–4) "Bỏ qua, bổ sung sau"; bấm tiêu đề mở được section bất kỳ; mỗi lần mở một section; có "Mở tất cả" / "Thu gọn tất cả" | Người tạo thường chưa đủ thông tin kỹ thuật (B6.1). Anh Hải chốt |
| 29 | 30/11/2026 | Section thu lại hiện dòng tóm tắt: giá trị chính đã nhập, hoặc mục còn thiếu, hoặc lỗi | Người dùng kiểm được đã nhập gì mà không phải mở lại. Anh Hải chốt |
| 30 | 30/11/2026 | Đổi Kiểu danh tính sang "Dùng danh tính OneID": section 4 ẩn, giá trị đã nhập được giữ trên form (đổi lại thì hiện lại) nhưng không gửi. Bấm Tạo có lỗi: tự mở section có lỗi, cuộn tới ô lỗi đầu tiên, section khác giữ nguyên | Tránh mất dữ liệu khi đổi qua lại; lỗi luôn nhìn thấy được. Anh Hải chốt |
| 31 | 30/11/2026 | **Thay một phần quyết định 30:** bấm Tạo mà có lỗi thì mở **mọi** section có lỗi, đánh dấu từng ô lỗi, đưa con trỏ tới ô lỗi đầu tiên; mọi section không có lỗi thu lại. Đây là ngoại lệ duy nhất của luật "mỗi lần mở một section" | Người dùng thấy hết chỗ cần sửa cùng lúc, không phải mở từng section. Anh Hải chốt khi nghiệm thu MVP v3 |
| 32 | 30/11/2026 | Tiêu đề mỗi section có tooltip mô tả ngắn section đó dùng để làm gì (câu B11.16). Dòng tóm tắt bị cắt có tooltip hiện đủ câu. Tooltip hiện khi rê chuột và khi đưa con trỏ bàn phím tới tiêu đề | Người dùng mới hiểu từng section mà không phải đọc tài liệu; không mất thông tin khi tóm tắt bị cắt. Anh Hải chốt khi nghiệm thu MVP v3 |
| 33 | 30/11/2026 | **Thay một phần quyết định 27:** Kiểu danh tính tách khỏi section 1, thành khối riêng ở đầu trang tạo, ngay dưới tiêu đề, trên section 1. Khối luôn hiện, không đánh số, không thu gọn. Giữ mặc định "Liên kết tài khoản". Section 1 còn Mã, Tên hiển thị, Mô tả, Avatar, Lý do nghiệp vụ | Kiểu danh tính quyết định section và ô nào hiện ở cả trang; đặt đầu trang để người dùng thấy nguyên nhân trước khi nhập. Anh Hải chốt (phương án A) |
| 34 | 30/11/2026 | Mỗi thẻ chọn Kiểu danh tính ghi rõ hệ quả (câu B11.18). Không thêm dòng báo khi đổi kiểu giữa chừng | Người dùng biết trước kiểu nào cần gì; anh Hải thấy dòng báo khi đổi chưa cần |
| 35 | 30/11/2026 | **Thay một phần quyết định 28:** bỏ "Mở tất cả" / "Thu gọn tất cả" khỏi trang tạo. Người dùng xem nội dung đã nhập qua dòng tóm tắt khi section thu | Hai nút nằm trên khối Kiểu danh tính dễ bị hiểu là tác động cả khối; dòng tóm tắt đã đủ để kiểm soát. Anh Hải chốt |
| 36 | 30/11/2026 | Hộp chi tiết / duyệt đề nghị (Cấu hình khởi chạy, đề nghị cấu hình) hiện thay đổi bằng bảng cột Trường · Hiện tại · Mới, không dùng "Hiện tại → Mới" trên một dòng. Đề nghị Cấu hình khởi chạy: cột Hiện tại ghi "Chưa có". Dùng chung bảng với hộp gửi giỏ và Nhật ký (PRD-B quyết định 19) | Nhiều dòng thì dấu mũi tên khó phân biệt cũ và mới. Anh Hải chốt |
| 37 | 30/11/2026 | **Thay một phần quyết định 28:** bỏ nút "Bỏ qua, bổ sung sau". Mỗi section chỉ có "Tiếp tục": thu section hiện tại, mở section kế tiếp, không kiểm, không chặn, kể cả khi section còn thiếu | Hai nút cùng hành vi gây phân vân; trạng thái section, thanh đáy và dòng mô tả đầu trang đã cho biết được phép bổ sung sau. Anh Hải chốt |
| 38 | 30/11/2026 | Hộp đề nghị Kích hoạt và Ngưng sử dụng cũng dùng bảng thay đổi (dòng Trạng thái: Trường · Hiện tại · Mới), như mọi hộp đề nghị khác (PRD-B quyết định 19, 21) | Một kiểu cho mọi hộp đề nghị. Anh Hải chốt theo đề xuất khi nghiệm thu v3 (biên bản mục 10.3) |
| 39 | 01/12/2026 | **Thay nhãn `[scheduled luồng b]`** ở Ngoài phạm vi và B7: hộp chi tiết / duyệt đề nghị Cấu hình khởi chạy, Kích hoạt, Ngưng sử dụng dùng khung chung PRD-C Quy tắc 5 (đầu hộp, lý do gửi, thay đổi, khối đặc thù, lịch sử đề nghị, chân hộp). Bảng Trường · Hiện tại · Mới (quyết định 36, 38) là phần "Thay đổi" của khung | Gom luật X8: PRD-C sở hữu khung hộp. Đã có trong MVP v4, v5 |
| 40 | 01/12/2026 | **Thay một phần quyết định 9, 12, 21:** thao tác người duyệt của Cấu hình khởi chạy (Phê duyệt · Trả lại · Từ chối), Kích hoạt và Ngưng sử dụng (Phê duyệt · Từ chối) ghi ở bảng thẻ loại PRD-C Quy tắc 1, không định nghĩa lại ở gói này. Nội dung các dòng giữ nguyên | PRD-C quyết định 8: bảng loại × thao tác nay là bảng thẻ loại |
| 41 | 01/12/2026 | **Thay một phần quyết định 24:** bấm Phê duyệt đề nghị Ngưng sử dụng mở hộp xác nhận Rủi ro cao (PRD-C Quy tắc 7): câu tác động có tên tenant và báo đề nghị đang mở sẽ bị huỷ (nếu có); bấm Phê duyệt lần nữa mới áp. Nút Phê duyệt đỏ đặc ở cả hộp duyệt và hộp xác nhận. Áp ở hàng chờ, hộp chi tiết và trang tenant | PRD-C quyết định 15. MVP v4 đã dựng |
| 42 | 01/12/2026 | Câu sau quyết định dùng chung PRD-C: sau Phê duyệt là PRD-C B11.9; sau Từ chối, Trả lại, Rút là PRD-C B11.19. Thay các câu MVP v2, v3 tự đặt (A5) | Một bộ câu cho mọi loại đề nghị |
| 43 | 01/12/2026 | **Thay một phần Quy tắc 9** (câu "Các nút Sửa, Kích hoạt hiện câu B11.10 và liên kết tới đề nghị đang mở"): bấm Kích hoạt khi tenant đang có đề nghị mở thì vẫn mở hộp Kích hoạt; hộp hiện câu B11.10 và nút "Xem đề nghị" (mở hộp chi tiết của đề nghị đang chặn), nút Gửi tắt. Áp ở trang tenant và menu ⋯ của danh sách | Ảnh hưởng chéo X9 từ PRD-E1 quyết định 10 (anh Hải chốt khi duyệt MVP v5) |
| 44 | 01/12/2026 | **Thay một phần quyết định 23:** khi đã có một đề nghị Ngưng sử dụng chờ duyệt, nút Ngưng sử dụng không tắt; bấm thì không mở hộp, hiện thông báo nổi câu B11.19 (nguyên văn PRD-E1 B11.7). Giữ luật tối đa 1 đề nghị Ngưng sử dụng chờ duyệt. Áp ở trang tenant và menu ⋯ của danh sách. **Phần thông báo nổi đã thay bởi quyết định 49** | Ảnh hưởng chéo X9 từ PRD-E1 quyết định 11 |
| 45 | 02/12/2026 | Câu chữ B11 chốt theo đợt rà câu chữ chung (B11.11, 11.13, 11.14, 11.18, 11.19 sửa; thêm 11.21–11.35 từ câu nguyên mẫu tự đặt). **Thay chữ trong quyết định 25, 26:** "Còn thiếu N mục để kích hoạt" thành "Còn thiếu N điều kiện để kích hoạt" (section 1 giữ "Còn thiếu N mục để tạo"). **Thay chữ trong quyết định 41:** câu tác động không đếm số đề nghị, vì mỗi tenant có tối đa 1 đề nghị cấu hình hoặc Kích hoạt đang mở (Quy tắc 9). Nút "Hủy" ở thanh đáy viết "Huỷ" như mọi chỗ khác. Nhật ký ghi sự kiện "Phê duyệt" thay "Duyệt" | Anh Hải giao rà câu chữ 02/12; chốt "điều kiện" và câu B11.19 "…chờ duyệt…" |
| 46 | 10/12/2026 | **Ngưng sử dụng không phải trạng thái cuối** (giữ logic bản gốc): tenant Ngưng sử dụng có nút "Kích hoạt lại" ở đầu trang tenant và trong menu ⋯ của danh sách (PRD-E1 quyết định 15). Kích hoạt lại gửi đề nghị Kích hoạt, dùng hộp Kích hoạt (checklist chặng 1 Quy tắc 4, chặn khi còn thiếu theo Quy tắc 8, lý do bắt buộc tối đa 300 ký tự), duyệt hai người; Phê duyệt thì tenant về Hoạt động. Thay câu "gói này không định nghĩa" ở B6.5 | Feedback DS ứng dụng v13 dòng 5, 12: portal QC 08/12/2026 có "Kích hoạt lại". Lời anh 10/12/2026 11:00 (phiếu Jarvis 01): "Bảng 1 -> anh duyệt, em sửa đi". Dùng lại đề nghị Kích hoạt: Jarvis chốt 10/12/2026 (phiếu Vision 02, dòng 1) |
| 47 | 10/12/2026 | **Mã host không là điều kiện kích hoạt** (theo bản gốc). Điều kiện "JWKS Host Backend" và "Chính sách tích hợp" chỉ xét JWKS. Ô Mã host trên trang tạo và tab Khởi chạy & kết nối không có nhãn "Cần để kích hoạt"; vẫn nhập được | Tài liệu onboarding 26/11 (bản gốc của Quy tắc 4): 8 điều kiện kích hoạt không có mã host (7 điều kiện ở Quy tắc 4 cộng avatar). Feedback dòng 20: ô Mã host ghi "Cần để kích hoạt" nhưng không nằm trong 7 điều kiện. Lời anh 10/12/2026 11:00: "Em tra lại cho anh ở bản gốc, nó có phải điều kiện kích hoạt không. Ưu tiên follow theo bản gốc". `[ĐỐI CHIẾU]` C1 dòng 16 |
| 48 | 10/12/2026 | Tooltip tiêu đề section ghi rõ ô bắt buộc và ô tuỳ chọn (B11.16): Thông tin tổng quan ghi Mã tenant, Tên hiển thị, Lý do nghiệp vụ bắt buộc, Mô tả, Avatar app tuỳ chọn; Khởi chạy Mini App ghi Địa chỉ Mini App cần để kích hoạt, Mô tả ngắn trên Mini App tuỳ chọn | Feedback dòng 20: câu cũ nghe như Mô tả và Mô tả ngắn bắt buộc. Lời anh 10/12/2026 11:00 (phiếu Jarvis 01): "Bảng 1 -> anh duyệt, em sửa đi" |
| 49 | 10/12/2026 | **Thay phần thông báo nổi của quyết định 44:** khi đã có đề nghị Ngưng sử dụng chờ duyệt, bấm Ngưng sử dụng vẫn mở hộp Ngưng sử dụng; hộp hiện câu B11.19 và nút "Xem đề nghị", nút Gửi tắt, không có ô lý do. Cùng kiểu hộp chặn với Kích hoạt (quyết định 43) | Ảnh hưởng chéo từ PRD-E1 quyết định 16 (feedback dòng 12). Lời anh 10/12/2026 11:00 (phiếu Jarvis 01): "Bảng 1 -> anh duyệt, em sửa đi" |
| 50 | 10/12/2026 | Ngưng sử dụng được duyệt **không** huỷ đề nghị phát hành nội dung Mini App (theo bản gốc). Đề nghị Kích hoạt đang mở vẫn tự huỷ; đề nghị cấu hình xem quyết định 51. Bỏ ảnh hưởng chéo C1 dòng 12 | Bản gốc không có luật này (PRD-E2 A1). Ngưng không còn là trạng thái cuối (quyết định 46). Jarvis chốt 10/12/2026 (phiếu Vision 02, dòng 3) |
| 51 | 10/12/2026 | **Thay phần đề nghị cấu hình của quyết định 15 và 22:** Ngưng sử dụng được duyệt không huỷ đề nghị cấu hình (Cấu hình khởi chạy, đề nghị cấu hình từ giỏ) đang Chờ duyệt hoặc Bị trả lại; đề nghị giữ trạng thái và duyệt tiếp được như đề nghị phát hành nội dung (quyết định 50); duyệt thì giá trị có hiệu lực, tenant vẫn Ngưng sử dụng. Chỉ đề nghị Kích hoạt đang mở tự huỷ. Hộp gửi, hộp duyệt Ngưng sử dụng và câu tác động chỉ nhắc đề nghị Kích hoạt (B11.11, PRD-C B11.8, 11.21) | Lời anh 10/12/2026 12:18 (phiếu Jarvis 12): "Giữ Chờ duyệt như nội dung. ... -> Chốt theo phương án này. App đang ngừng sử dụng vẫn có thể thay đổi thông tin để chuẩn bị cho việc kích hoạt lại. context này sẽ có trong thực tế". Đề nghị Kích hoạt vẫn tự huỷ: Jarvis quyết 10/12/2026 (phiếu Jarvis 12; Kích hoạt trái với Ngưng, muốn chạy lại thì dùng Kích hoạt lại) |
| 52 | 12/12/2026 | Vision đề xuất theo uỷ quyền của anh (phiếu Jarvis 01); Anh xác nhận 12/12/2026 19:19 (final check MVP v26: "Đạt, chốt gói"). Section 3 có nút "Kiểm tra mã" cạnh ô Mã touchpoint ECMP, cùng kiểu nút "Kiểm tra JWKS". Bấm nút hoặc nhấn Enter trong ô thì portal tra ECMP theo mã và tự điền 4 trường. Ô trống thì báo câu B11.44, không gọi ECMP | Lời anh 12/12/2026: "bên cạnh field Mã touch point ECMP có button kiểm tra để user khi input xong mã thì client gọi sang ECMP để lấy thông tin và auto fill khi có kết quả" |
| 53 | 12/12/2026 | Anh xác nhận 12/12/2026 19:19 (final check MVP v26: "Đạt, chốt gói"). Bỏ khối thu gọn "Tuỳ chọn ECMP". Ngay dưới ô Mã touchpoint là nhóm "Thông tin từ ECMP" luôn hiện, gồm 4 trường: Mã điều khoản ECMP (điều khoản liên kết tài khoản; chỉ kiểu Liên kết tài khoản; Cần để kích hoạt), Consent SSO, Consent gộp — app, Consent gộp — OneID (ba trường sau tuỳ chọn). Trường "Liên kết tài khoản" trong lời anh được hiểu là Mã điều khoản ECMP | 4 trường anh nêu trùng 4 trường ECMP đang có trên màn; giữ tên trường cũ để checklist, đề nghị và Nhật ký không đổi chữ |
| 54 | 12/12/2026 | Anh xác nhận 12/12/2026 19:19 (final check MVP v26: "Đạt, chốt gói"). Kết quả của nút có 4 trạng thái: **Đang kiểm** (nút đổi chữ "Đang kiểm…" và tắt, ô mã và 4 trường tạm khoá) · **Thành công** (điền 4 trường, dòng xanh B11.45) · **Không tìm thấy** (ô mã báo câu B11.6, section 3 Lỗi) · **Không kết nối được** (gồm ECMP trả lỗi khác: dòng vàng, bấm lại nút để thử lại). Kết quả khi 4 trường đang giữ giá trị từ lần kiểm trước, khi mất kết nối tới portal hoặc hết phiên: xem bảng Quy tắc 13 | Cùng mẫu dòng kết quả dưới ô của Kiểm tra JWKS và Kiểm tra kết nối hộp IDRS |
| 55 | 12/12/2026 | Anh chốt 12/12/2026 19:19: "Chấp nhận ở phase 1, đưa bước so vào Backlog". Kiểm thành công thì 4 trường **chỉ đọc**, có nhãn "Từ ECMP"; giá trị nhập tay trước đó bị thay bằng giá trị ECMP, kể cả thay bằng trống. Trường ECMP không trả giá trị thì để trống, chỉ đọc, dòng phụ B11.47; riêng Mã điều khoản trống ở kiểu Liên kết tài khoản thì dòng phụ B11.48 và section 3 Còn thiếu. **Chỉ đọc là tiện ích chống gõ nhầm, không phải ràng buộc:** vẫn nhập tay được khi không kiểm hoặc sau khi sửa mã, lúc Tạo không so 4 trường với touchpoint, trang tenant cũng cho nhập tay; rủi ro mã lệch ghi ở B15 rủi ro 5, bước so 4 trường vào Product Backlog (B5) | Lời anh chỉ nói tự điền; khoá trường để tránh gõ nhầm sau khi đã có giá trị đúng từ ECMP |
| 56 | 12/12/2026 | Anh xác nhận 12/12/2026 19:19 (final check MVP v26: "Đạt, chốt gói"). Sửa ô Mã touchpoint khi 4 trường đang giữ giá trị **từ ECMP** thì kết quả hết hiệu lực ngay: 4 trường xoá giá trị và mở lại cho nhập tay, dưới ô mã hiện câu B11.49. Sửa ô mã sau lần kiểm không thành công thì giá trị nhập tay giữ nguyên; lỗi B11.6 (và trạng thái Lỗi của section 3 do lỗi này) hoặc dòng vàng mất ngay khi ô mã đổi | Giá trị từ ECMP thuộc mã cũ; giá trị nhập tay là của người dùng |
| 57 | 12/12/2026 | Anh xác nhận 12/12/2026 19:19 (final check MVP v26: "Đạt, chốt gói"). Tạo tenant **không bắt buộc** đã bấm Kiểm tra mã (giữ quyết định 11, 27 và Quy tắc 10 dòng thanh đáy: nút Tạo luôn bấm được). Bấm Tạo vẫn kiểm mã touchpoint và mã điều khoản trên ECMP như Quy tắc 3; lúc Tạo không tự điền. Bấm Tạo khi đang kiểm: lần kiểm bị bỏ, Tạo chạy theo Quy tắc 3 với giá trị đang có trên form | ECMP lỗi vẫn tạo được tenant; không đổi luồng tạo đã duyệt |
| 58 | 12/12/2026 | Anh xác nhận 12/12/2026 19:19 (final check MVP v26: "Đạt, chốt gói"). Kiểu "Dùng danh tính OneID": ô Mã điều khoản ẩn; giá trị ECMP trả về được giữ trên form nhưng không vào đề nghị (cùng luật trường ẩn của quyết định 30); đổi kiểu không phải kiểm lại | Cùng luật trường ẩn |
| 59 | 12/12/2026 | Gọi ECMP lúc nhập là **ngoại lệ** của giới hạn "phase 1 chỉ cải thiện UI/UX" (giới hạn ghi ở PRD-I v1.1 quyết định 9); anh xác nhận 12/12/2026 19:19: "Xác nhận là ngoại lệ". Cần API tra theo touchpoint `[ĐỐI CHIẾU]` (C1 dòng 17). Đề xuất portal gọi qua backend của portal, không gọi thẳng từ trình duyệt (câu hỏi kiến trúc, C3 câu 5). Lần bấm Kiểm tra mã không ghi Nhật ký vì chỉ đọc | Cách gọi là việc của kiến trúc sư |
| 60 | 12/12/2026 | **Thay bản Tạm thời trước đó (chỉ trang tạo):** anh chốt 12/12/2026 19:19 "Thêm luôn, dựng thêm MVP v27": nút Kiểm tra mã cũng có ở hộp sửa thẻ ECMP, tab Khởi chạy & kết nối của trang tenant. Luật ở trang tenant: PRD-B quyết định 34, Quy tắc 19 | Đồng nhất hai nơi nhập mã touchpoint |

**Jarvis quyết theo uỷ quyền POC của anh** (anh nói 03/12/2026: "những câu hỏi mà em có thông tin có thể tự quyết được thì anh cho phép em quyết"), chờ anh xác nhận:

| # | Điểm | Jarvis quyết | Căn cứ |
|---|---|---|---|
| J4 | Deeplink trùng giữa hai đề nghị đang chờ | Kiểm lại luật không trùng lúc Phê duyệt; trùng thì không áp, hệ thống chuyển đề nghị Bị từ chối (PRD-A Quy tắc 3, 11; PRD-B Quy tắc 4) | Chấm Happy Hogan PRD-B 03/12 lỗi B3; cùng mẫu PRD-A Quy tắc 8; không chặn oan người gửi sau |

### A5. Nguyên mẫu đã chứng minh gì

**MVP v26** (`2026-12-12_admin-portal-gop-day-du_mvp_v26.html`; dựng tiếp v25; nghiệm thu độc lập Đạt vòng 1, 12/12/2026, biên bản `04-ui-ux/2026-12-12_admin-portal-gop-day-du_mvp_v26_nghiem-thu.md`, 62/62 ca ở 1366 và 1440; chờ anh final check) chứng minh Quy tắc 13 (quyết định 52–60):
- Bố cục: ô Mã touchpoint ECMP và nút "Kiểm tra mã" cùng hàng. Dưới ô là ghi chú B11.50, rồi dòng kết quả, rồi nhóm "Thông tin từ ECMP" có viền nhạt gồm Mã điều khoản ECMP (chỉ Liên kết tài khoản), Consent SSO, Consent gộp — app, Consent gộp — OneID. Khối thu gọn "Tuỳ chọn ECMP" không còn.
- Trạng thái:
  - Đang kiểm khoảng 1 giây: nút "Đang kiểm…" tắt, ô mã và 4 trường tạm khoá.
  - Thành công: 4 trường được điền, nền xám chỉ đọc, nhãn "Từ ECMP", dòng xanh B11.45.
  - Không tìm thấy: B11.6, đầu section 3 báo lỗi.
  - Không kết nối được ECMP: B11.46 khi 4 trường nhập tay hoặc trống; B11.51 khi 4 trường đang từ ECMP, giữ giá trị chỉ đọc.
  - Mất kết nối tới portal: B11.52. Hết phiên: B11.37.
- Luật sửa mã: khi 4 trường đang từ ECMP thì xoá 4 trường, mở lại, hiện B11.49; khi 4 trường đang nhập tay thì giữ nguyên, lỗi và dòng vàng mất.
- Trường ECMP không trả: trống, chỉ đọc, B11.47 (Mã điều khoản: B11.48, section 3 Còn thiếu). Thanh đáy giảm sau khi kiểm thành công, tăng lại khi sửa mã.
- Đổi Kiểu danh tính giữ giá trị và trạng thái chỉ đọc. Bấm Tạo khi đang kiểm: tenant được tạo với giá trị đang có. Đề nghị Cấu hình khởi chạy nhận giá trị tự điền và giá trị nhập tay như nhau.
- Chưa chứng minh: API ECMP thật (nguyên mẫu dùng bảng ECMP giả ở đầu B10); trình đọc màn hình thật; màn 375.

**MVP v20** (`2026-12-10_admin-portal-gop-day-du_mvp_v20.html`; dựng tiếp v19; nghiệm thu độc lập Đạt vòng 2, 10/12/2026, biên bản `04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v20_nghiem-thu.md`; anh duyệt 10/12/2026 16:15: "Đạt, đóng việc") chứng minh quyết định Ngưng không huỷ đề nghị cấu hình:
- Quyết định 51: Trà Demo duyệt Ngưng xong, đề nghị cấu hình giữ Bị trả lại, gửi lại và Phê duyệt được, giá trị có hiệu lực, tenant vẫn Ngưng; Kích hoạt lại bị chặn bằng câu B11.10 khi đề nghị còn mở. Shop Demo: hộp gửi và hộp duyệt Ngưng có câu B11.11 mới; duyệt từ hàng chờ hay từ trang tenant đều huỷ đề nghị Kích hoạt (Hệ thống, Nhật ký "Huỷ", băng huỷ cho người gửi).

**MVP v19** (`2026-12-10_admin-portal-gop-day-du_mvp_v19.html`; dựng tiếp v18; nghiệm thu độc lập Đạt vòng 2, 10/12/2026, biên bản `04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v19_nghiem-thu.md`; anh duyệt 10/12/2026 16:15 cùng MVP v20) chứng minh phần feedback DS ứng dụng v13:
- **Kích hoạt lại** (quyết định 46): nút "Kích hoạt lại" ở đầu trang tenant Ngưng sử dụng (mọi tab) và menu ⋯ của danh sách; hộp Kích hoạt tiêu đề "Kích hoạt lại tenant <tên>", cùng checklist chặng 1, cùng chặn khi thiếu; đề nghị Kích hoạt ghi Trạng thái Ngưng sử dụng → Hoạt động; Phê duyệt về Hoạt động.
- **Mã host** (quyết định 47): ô Mã host trên trang tạo và hộp sửa không còn nhãn "Cần để kích hoạt"; Mã host trống, JWKS đủ thì "JWKS Host Backend" và "Chính sách tích hợp" Đạt, section Kết nối kỹ thuật "Đủ"; số Còn thiếu của 12 tenant mẫu không đổi.
- **Tooltip** (quyết định 48): hai câu B11.16 mới hiện khi rê chuột và khi dùng phím Tab.
- **Hộp chặn Ngưng sử dụng** (quyết định 49) và **không huỷ đề nghị phát hành** (quyết định 50): hộp Ngưng sử dụng chỉ liệt kê đề nghị cấu hình hoặc Kích hoạt, câu B11.11 số ít; sau Phê duyệt, đề nghị cấu hình Đã huỷ, đề nghị phát hành giữ Chờ duyệt.

Bản anh duyệt ngày 27/11/2026: MVP v2 gộp PRD-A và PRD-B (`admin-portal-revamp/04-ui-ux/2026-11-27_vong-doi-tenant_mvp_v2.html`), dữ liệu giả, màn M1–M13 và B1–B9, có chế độ "Chạy trọn luồng" 30 bước. Bản trước: `2026-11-27_tao-moi-tenant_v1.html` (anh chốt thêm quyết định 18), `2026-11-27_vong-doi-tenant_mvp_v1.html`. Em chạy bằng trình duyệt không giao diện ngày 27/11: 30/30 bước, 22 màn dựng sẵn, 18 ca biên đạt, không lỗi.

Đã chứng minh (mô tả bằng chữ, gói không kèm ảnh):
- **Màn tạo (bố cục cũ, MVP v2):** trang riêng, form bên trái, checklist hai chặng bên phải, vừa màn 1366 px. Đổi Kiểu danh tính thì checklist đổi ngay (7 điều kiện ↔ 5 điều kiện; "Dùng danh tính OneID" không có chặng 2). Bố cục này được thay bằng 4 section dạng toggle (quyết định 25–30).
- **Màn tạo dạng section (MVP v3 `2026-11-30_vong-doi-tenant_mvp_v3.html`, nghiệm thu Đạt 30/11/2026):**
  - Một cột, 4 section dạng toggle, không còn cột checklist.
  - Vào trang chỉ section 1 mở. Trạng thái Đủ / Còn thiếu / Lỗi / Chưa nhập có biểu tượng kèm chữ; có dòng tóm tắt khi section thu.
  - Tiếp tục và điều hướng giữa các section hoạt động đúng ("Bỏ qua, bổ sung sau" và Mở tất cả / Thu gọn tất cả đã bỏ theo quyết định 35, 37). Thanh đáy theo câu B11.13, kể cả khi N = 0.
  - Đổi Kiểu danh tính thì giá trị ẩn được giữ và không vào đề nghị gộp.
  - 14/14 kịch bản 10.1.1–10.1.14 đạt; chạy trọn luồng 34/34 bước.
  - Hành vi lỗi theo quyết định 31 và tooltip theo quyết định 32: đã sửa và nghiệm thu Đạt 30/11/2026 (biên bản v3 mục 7).
  - Chỉ giữ "Tiếp tục" (quyết định 37), bảng thay đổi cho hộp Kích hoạt / Ngưng sử dụng (quyết định 38): đã sửa và nghiệm thu Đạt 30/11/2026 (biên bản v3 mục 11). Nguyên mẫu không còn gọi tài nguyên mạng ngoài.
  - Bỏ "Mở tất cả / Thu gọn tất cả" (quyết định 35): đã sửa và nghiệm thu Đạt 30/11/2026 (biên bản v3 mục 9).
  - Khối Kiểu danh tính ở đầu trang (quyết định 33, 34): đã sửa và nghiệm thu Đạt 30/11/2026 (biên bản v3 mục 8). Khối nằm trên section 1, chọn sẵn "Liên kết tài khoản", hai thẻ có câu B11.18; đổi kiểu không tự mở section 1, không có dòng báo.
- **Sau khi tạo:** tenant Mới tạo, đề nghị gộp "Cấu hình khởi chạy" Chờ duyệt; các dòng checklist liên quan hiện "Đang chờ duyệt". Duyệt xong thì checklist lên 5/7.
- **Hộp Kích hoạt:** còn thiếu thì liệt kê từng điều kiện kèm nút Sửa dẫn về đúng mục, nút gửi bị tắt; đủ thì hiện bảng "Cấu hình sẽ có hiệu lực" và ô lý do (bắt buộc, tối đa 300). Hộp duyệt Kích hoạt chỉ có Phê duyệt / Từ chối (quyết định 21).
- **Quy tắc 9:** đang có đề nghị cấu hình hoặc Kích hoạt mở thì không gửi được đề nghị mới, kể cả bấm cố; vẫn thêm vào giỏ được. Gửi lại đề nghị Bị trả lại giữ nguyên đề nghị cũ (Bị trả lại → Mở lại để sửa → Chờ duyệt).
- **Ngưng sử dụng:** gửi được khi đang có đề nghị mở, hộp gửi hiện câu cảnh báo B11.11; hộp duyệt chỉ có Phê duyệt / Từ chối. Duyệt → tenant Ngưng sử dụng, đề nghị đang mở chuyển Đã huỷ, Nhật ký có dòng "Huỷ" do Hệ thống ghi, người gửi thấy băng "Đề nghị đã bị huỷ vì tenant đã ngưng sử dụng." kèm nút "Đã hiểu". Từ chối hoặc Rút → đề nghị đang mở giữ nguyên (kịch bản 10.3.7, 10.3.10). Đề nghị Ngưng sử dụng thứ hai bị chặn (quyết định 23).
- **Lỗi hệ thống ngoài:** ECMP không phản hồi thì đề nghị chưa gửi, thay đổi còn nguyên.
- **Rủi ro cao:** đề nghị có dòng chấm điểm IDRS mang huy hiệu ở cả hộp gửi và hộp duyệt (quyết định 20).
- **Gom luật theo PRD-C (quyết định 39–44)** — MVP v4 `2026-11-30_tenant-va-phe-duyet_mvp_v4.html` (anh duyệt 01/12/2026) và MVP v5 `2026-12-01_tenant-va-phe-duyet_mvp_v5.html` (anh duyệt 01/12/2026):
  - Hộp Cấu hình khởi chạy, Kích hoạt, Ngưng sử dụng mở theo khung chung, từ hàng chờ cũng như từ khối "Đề nghị đang mở" trên trang tenant. Chân hộp theo bảng thẻ loại: Kích hoạt, Ngưng sử dụng không có Trả lại.
  - Phê duyệt Ngưng sử dụng mở hộp xác nhận đỏ đặc, câu có tên tenant và báo đề nghị đang mở sẽ bị huỷ; xác nhận xong thì tenant Ngưng sử dụng, đề nghị đang mở chuyển Đã huỷ do "Hệ thống".
  - Câu sau Phê duyệt theo PRD-C B11.9 ở mọi nơi, kể cả trang tenant.
  - Kích hoạt khi có đề nghị mở: hộp mở với câu B11.10 và "Xem đề nghị", nút Gửi tắt. Ngưng sử dụng khi đã có đề nghị Ngưng sử dụng chờ duyệt: không mở hộp, thông báo nổi câu B11.19.

- **Câu chữ đã duyệt (02/12/2026):** MVP v5 `2026-12-01_tenant-va-phe-duyet_mvp_v5.html` đã áp toàn bộ câu B11 của gói (biên bản v5 mục 10, Đạt 02/12/2026): mọi câu cũ đã thay, 76 màn dựng sẵn và chạy trọn luồng 60 bước không lỗi.

Chưa chứng minh hoặc nguyên mẫu chỉ giả lập:
- Lưu giỏ phía server: nguyên mẫu lưu trong trình duyệt, nên không thể hiện hai người dùng khác nhau.
- Trạng thái "Đã hết hạn" của đề nghị; luật Quy tắc 4, 8 kiểm lại lúc duyệt Kích hoạt (B10.4.3).
- Quy tắc 12 và các kịch bản thêm ở v0.15, v0.16 (10.1.9b, 10.1.9c, 10.1.19–10.1.26, 10.3.5b–c, 10.3.6b, 10.3.7b, 10.3.14, 10.4.3b–10.4.5) và v0.17, v0.18 (10.1.13c, 10.3.15): chưa chạy trên nguyên mẫu.
- Khoá khẩn tắt và cổng liên kết chỉ để xem, ghi "Ngoài trang tenant — cần đối chiếu" (C1 mục 10).
- Câu chữ nguyên mẫu tự đặt (trang tạo, hộp Kích hoạt, Ngưng sử dụng, băng huỷ): đã rà 02/12/2026 và đưa vào B11.21–B11.35 (quyết định 45).

## B. Nháp gần solution brief (khung v0.2)

### B1. Executive Summary

Màn tạo mới tenant trên OneID Admin trở thành điểm vào duy nhất của việc onboard một app đối tác. Một trang chia 4 section dạng toggle; mỗi section cho biết đã đủ, còn thiếu hay có lỗi, và thanh đáy luôn cho biết còn thiếu bao nhiêu mục để kích hoạt. Từ lúc tạo tới lúc kích hoạt chỉ cần 2 đề nghị. Cùng một bộ điều kiện sẵn sàng được dùng ở trang tạo (trạng thái section, thanh đáy), tab Tổng quan và hộp Kích hoạt (checklist hai chặng).

Quan hệ với phần đã có (theo ảnh chụp 27/11, [ĐỐI CHIẾU]):
- Tạo tenant, đổi trạng thái: US-070, SCREEN-062, SCREEN-063.
- Kiểu danh tính: US-116, BR-101.
- Sửa thông tin ứng dụng và khởi chạy: US-112, FR-058; avatar: US-113, BR-096.
- Kết nối kỹ thuật và IDRS: US-018, SCREEN-064, SCREEN-066.
- Nhận liên kết: US-090, US-091, FR-051.
- Trạng thái tenant: GLOSS-059, BR-052. Duyệt hai người: BR-014.

### B2. Problem Statement

- **Ai gặp:** người vận hành vai trò Cấu hình hệ thống (tạo, gửi đề nghị) và người duyệt. PERSONA tương ứng: [ĐỐI CHIẾU].
- **Khi nào / ở đâu:** Danh sách ứng dụng → hộp Tạo tenant → các tab của trang tenant → hộp Kích hoạt.
- **Cách xử lý hiện tại:** theo trang hướng dẫn onboarding 8 phần, nhập từng tab, gửi đề nghị theo từng tab, gửi Kích hoạt. Thiếu thì bị từ chối và sửa lại.
- **Tác động có số:** [CHƯA CÓ]. Cần đo: số đề nghị trên mỗi tenant tới kích hoạt, số đề nghị Kích hoạt bị từ chối vì thiếu điều kiện, thời gian từ tạo tới Hoạt động. Nguồn: Nhật ký thay đổi và hàng chờ đề nghị.
- **Cái giá nếu không làm:** mỗi tenant mới tốn nhiều vòng duyệt; người vận hành mới phụ thuộc tài liệu ngoài portal; người duyệt soát cấu hình rời rạc.
- **Bằng chứng / nguồn:** feature-inventory v1 (P-06, P-07, P-09, P-20); Hướng dẫn onboarding tenant OneID (26/11/2026).

### B3. Goals & Success Metrics

| KPI | Loại | Công thức | Baseline | Target tối thiểu | Target mong muốn | Mốc | Nguồn đo | Đã đo được chưa |
|---|---|---|---|---|---|---|---|---|
| Số đề nghị trên mỗi tenant từ tạo tới Hoạt động | Chính | Tổng đề nghị cấu hình + kích hoạt của các tenant kích hoạt trong kỳ / số tenant kích hoạt trong kỳ | [CHƯA CÓ] (em ước ≥ 4) | ≤ 3 | 2 | 1 tháng sau phát hành | Hàng chờ đề nghị, lọc theo tenant | Chưa |
| Tỉ lệ đề nghị Kích hoạt bị từ chối vì thiếu điều kiện | Chính | Đề nghị Kích hoạt bị từ chối do thiếu điều kiện / tổng đề nghị Kích hoạt | [CHƯA CÓ] | ≤ 10% | 0% | 1 tháng | Hàng chờ đề nghị | Chưa |
| Thời gian từ tạo tới Hoạt động (trung vị, ngày) | Bảo vệ | Trung vị (thời điểm Hoạt động − thời điểm tạo) | [CHƯA CÓ] | Không tăng so với baseline | Giảm 30% | 1 quý | Nhật ký thay đổi | Chưa |
| Tỉ lệ đề nghị Cấu hình khởi chạy bị Trả lại / Từ chối vì sai mã ECMP (Quy tắc 13) | Bảo vệ | Đề nghị Cấu hình khởi chạy bị Trả lại hoặc Từ chối có lý do nêu mã ECMP / tổng đề nghị Cấu hình khởi chạy | [CHƯA CÓ] | Không tăng | Giảm | 1 quý | Hàng chờ đề nghị (lý do) | Chưa; xem B15.2 dòng 4 |
| Tỉ lệ tenant Hoạt động mà liên kết thử lần đầu lỗi | Bảo vệ | Tenant có lỗi ở bước dò IDRS lần đầu / tenant Hoạt động | [CHƯA CÓ] | Không tăng | — | 1 quý | Log liên kết | Chưa |

### B4. Business & Process Flows

**B4.1 Hiện trạng (theo ảnh chụp 27/11 và tài liệu onboarding 26/11)**

```mermaid
flowchart LR
  A[Hộp Tạo tenant<br/>Mã, Tên, Mô tả,<br/>Kiểu danh tính, Lý do] --> B[Mới tạo]
  B --> C[Tab Tổng quan<br/>avatar, Mini App<br/>→ đề nghị 1]
  B --> D[Tab Kết nối kỹ thuật<br/>Trust, ECMP, Deeplink<br/>→ đề nghị 2]
  B --> E[Tab Liên kết & IDRS<br/>khoá công khai<br/>→ đề nghị 3]
  C & D & E --> F[Hộp Kích hoạt<br/>không báo thiếu gì]
  F -->|thiếu| G[Bị từ chối, sửa lại]
  F -->|đủ| H[Duyệt → Hoạt động]
  H --> I[Bật Nhận liên kết<br/>→ đề nghị]
```

**B4.2 Mục tiêu (TO-BE)**

```mermaid
flowchart LR
  A[Trang Tạo tenant<br/>4 section toggle + thanh đáy] -->|Tạo tenant| B[Mới tạo<br/>không duyệt]
  A -->|có nhập cấu hình| C[Đề nghị gộp<br/>Cấu hình khởi chạy<br/>Chờ duyệt]
  C -->|duyệt| D[Cấu hình có hiệu lực<br/>checklist kích hoạt xanh]
  C -->|từ chối / rút| E[Sửa trong tab,<br/>gửi lại]
  D --> F[Hộp Kích hoạt<br/>checklist + toàn bộ cấu hình]
  F -->|duyệt| G[Hoạt động]
  G --> H[Checklist chặng 2<br/>Đủ để nhận liên kết]
```

- Nhánh chính: tạo kèm đủ cấu hình → duyệt đề nghị gộp → gửi Kích hoạt → duyệt → Hoạt động.
- Nhánh tạo trước, bổ sung sau: tạo chỉ với trường bắt buộc → không có đề nghị gộp → bổ sung ở tab Khởi chạy & kết nối (PRD-B) → gửi Kích hoạt.
- Nhánh lỗi: ECMP báo mã không tồn tại, deeplink trùng tenant khác, mã tenant trùng → báo ngay trên form, không tạo gì.
- Trường hợp biên: đổi Kiểu danh tính sau khi tạo → checklist đổi danh sách điều kiện; dữ liệu đổi giữa lúc gửi và lúc duyệt Kích hoạt → bước duyệt từ chối (hành vi hiện có theo tài liệu onboarding).

### B5. Product Scope

| # | Tính năng | MoSCoW | Persona | Kịch bản |
|---|---|---|---|---|
| 1 | Người vận hành mở trang Tạo tenant, nhập trường bắt buộc, bấm Tạo → tenant ở Mới tạo ngay, mở trang tenant | Must | Cấu hình hệ thống | B10.1 |
| 2 | Trang tạo chia 4 section dạng toggle (Thông tin tổng quan · Khởi chạy Mini App · Kết nối kỹ thuật · Liên kết & IDRS); section Liên kết & IDRS ẩn khi chọn "Dùng danh tính OneID"; trạng thái 3 mức và dòng tóm tắt ở đầu mỗi section; thanh đáy cố định (Quy tắc 10) | Must | Cấu hình hệ thống | B10.1 |
| 3 | Checklist sẵn sàng 2 chặng, cập nhật ngay khi nhập; ở tab Tổng quan (tenant Mới tạo) và hộp Kích hoạt. Trên trang tạo, cùng nguồn điều kiện được thể hiện bằng trạng thái section và thanh đáy | Must | Cấu hình hệ thống, người duyệt | B10.1, B10.2 |
| 4 | Cấu hình nhập lúc tạo tự gửi thành một đề nghị gộp "Cấu hình khởi chạy" | Must | Cấu hình hệ thống | B10.1, B10.3 |
| 5 | Hộp chi tiết / duyệt đề nghị gộp theo khung chung PRD-C Quy tắc 5; phần Thay đổi chia nhóm theo khối, bảng cột Trường · Hiện tại · Mới (quyết định 36); thao tác theo bảng thẻ loại PRD-C Quy tắc 1: Phê duyệt, Trả lại, Từ chối (Quy tắc 11) | Must | Người duyệt | B10.3 |
| 6 | Điều kiện kích hoạt và Mức sẵn sàng nhận liên kết theo Kiểu danh tính; avatar không là điều kiện ở cả hai chặng | Must | — | B10.2, B10.4 |
| 7 | Hộp Kích hoạt hiện checklist (đạt / thiếu) và liên kết tới chỗ sửa; thiếu thì nút gửi báo rõ mục thiếu; tenant có đề nghị mở thì hộp vẫn mở với câu B11.10 và nút "Xem đề nghị", nút Gửi tắt (quyết định 43) | Must | Cấu hình hệ thống | B10.4, B10.3.8 |
| 8 | Nút Kiểm tra JWKS và Kiểm tra kết nối hộp IDRS ngay trên form | Should | Cấu hình hệ thống | B10.1 |
| 9 | Khối "Đề nghị đang chờ" ở Tổng quan: người gửi, thời gian, Xem, Rút (nếu là mình) | Should | Cấu hình hệ thống | B10.3 |
| 10 | Lưu nháp trang tạo khi chưa bấm Tạo | Could | Cấu hình hệ thống | — (B15 câu hỏi) |
| 11 | Mỗi tenant tối đa 1 đề nghị đang mở; nút gửi đề nghị khác hiện lý do và liên kết tới đề nghị đang mở | Must | Cấu hình hệ thống | B10.3.6 |
| 12 | Điều hướng giữa các section: Tiếp tục (không chặn khi còn thiếu), mở bất kỳ section; lỗi lúc bấm Tạo mở mọi section có lỗi, thu các section khác | Must | Cấu hình hệ thống | B10.1.10–10.1.15 |
| 13 | Tooltip mô tả ở tiêu đề section; tooltip đủ câu cho dòng tóm tắt bị cắt | Should | Cấu hình hệ thống | B10.1.16, 10.1.17 |
| 14 | Ngưng sử dụng: luôn gửi được; Phê duyệt qua hộp xác nhận Rủi ro cao; đã có một đề nghị Ngưng sử dụng chờ duyệt thì bấm nút hiện thông báo nổi, không mở hộp (quyết định 41, 44) | Must | Cấu hình hệ thống, người duyệt | B10.3.7, 10.3.12, 10.3.13 |
| 15 | Nút "Kiểm tra mã" cạnh ô Mã touchpoint ECMP: tra ECMP, tự điền 4 trường (Mã điều khoản ECMP, Consent SSO, Consent gộp — app, Consent gộp — OneID), điền xong chỉ đọc; ECMP lỗi thì nhập tay (Quy tắc 13) | Should | Cấu hình hệ thống | B10.1.27–10.1.45 |

**Ngoài phạm vi**

| Hạng mục | Nhãn | Lý do |
|---|---|---|
| Gom tab trang tenant theo T1 (4 tab) | `[scheduled PRD-B]` | Tách sang PRD-B "Trang tenant gọn" |
| Nhóm "Màn đăng nhập" (Hỏi thêm thông tin, Banner mời OneID, Nút VNeID, Đăng nhập bằng SĐT) | `[rejected]` cho milestone này | Tạm ẩn, ngoài scope |
| Cấu hình Đăng nhập qua OneID, token và phiên, client OIDC, AuthOM, form thu thập, tham số chấm điểm trên màn tạo | `[rejected]` | Có giá trị chung hoặc làm sau kích hoạt |

Đề xuất đưa vào Product Backlog: nhập cấu hình từ một tệp mẫu do đối tác điền; nhắc tự động khi tenant Mới tạo quá N ngày chưa kích hoạt; lúc Tạo tenant hoặc gửi giỏ, so 4 trường (Mã điều khoản ECMP, 3 consent) với kết quả ECMP của touchpoint, hoặc hộp đề nghị ghi nguồn "Từ ECMP" / "Nhập tay" (anh chốt 12/12/2026, quyết định 55).

### B6. Assumptions & Constraints

**B6.1 Giả định**

> Assumption: Người tạo tenant thường chưa có đủ thông tin kỹ thuật lúc tạo. / Validate: hỏi 1–2 người vận hành đã onboard app; đếm trên QC các tenant Mới tạo lâu ngày. / Change trigger: nếu đa số có đủ thông tin lúc tạo, cân nhắc bắt buộc nhập đủ.

> Assumption: Đề nghị gộp dùng lại được cơ chế đề nghị theo lô đang có ở các tab. / Validate: tech lead ở công ty. / Change trigger: không dùng lại được thì ước lượng lại phần Must 4.

> Assumption: Kiểu "Dùng danh tính OneID" không cần mã điều khoản ECMP. / Validate: ECMP và Legal ở công ty. / Change trigger: cần thì đưa mã điều khoản trở lại điều kiện của kiểu này.

**B6.2 Ràng buộc**

| Loại | Nội dung | Nguồn |
|---|---|---|
| Nguyên tắc | Mọi thay đổi cấu hình tenant qua duyệt hai người; người gửi không tự duyệt | BR-014 [ĐỐI CHIẾU] |
| Nguyên tắc | Mã tenant 2–64 ký tự chữ thường, số, gạch nối; không trùng mã cũ khi coi gạch nối và gạch dưới như nhau; không sửa sau khi tạo | Tài liệu onboarding 26/11; UD-03 |
| Nền tảng | Mã ECMP được kiểm trên ECMP lúc gửi đề nghị | Tài liệu onboarding 26/11 |
| Nền tảng | Khoá HMAC và chứng chỉ mTLS do DevOps đặt qua CI/CD; portal chỉ hiện trạng thái | Tài liệu onboarding 26/11 |
| Thứ tự làm | PRD-A trước PRD-B; bộ điều kiện sẵn sàng (checklist) là component chung của cả hai | Quyết định 27/11 |

**B6.3 Quy tắc nghiệp vụ**

**Quy tắc 1 — Tạo tenant không qua duyệt**
- Phát biểu: bấm Tạo tenant với đủ trường bắt buộc để tạo thì tenant vào trạng thái Mới tạo ngay, không tạo đề nghị cho phần tạo.
- Thực thể: tenant.
- Nguồn gốc: hành vi hiện có (UD-03); anh Hải chốt giữ ngày 27/11/2026.
- Kịch bản: B10.1.1.

**Quy tắc 2 — Trường bắt buộc để tạo**
- Phát biểu: thiếu một trong 4 trường Mã tenant, Tên hiển thị (≤ 128), Kiểu danh tính, Lý do nghiệp vụ (≤ 300) thì nút Tạo không thực hiện và form chỉ ra ô thiếu. Mô tả (≤ 200) là tuỳ chọn.
- Nguồn gốc: UD-03; anh Hải chốt 27/11/2026.
- Kịch bản: B10.1.5.

**Quy tắc 3 — Cấu hình nhập lúc tạo thành một đề nghị gộp**
- Phát biểu: khi bấm Tạo, mọi ô cấu hình đã nhập (ngoài 4 trường tạo và Mô tả) được gửi thành **một** đề nghị "Cấu hình khởi chạy" của tenant đó, người gửi là người tạo. Ô để trống không vào đề nghị. Không nhập ô cấu hình nào thì không tạo đề nghị.
- Ngoại lệ 1: một ô sai định dạng hoặc kiểm ngoài trả lời "không hợp lệ" (mã ECMP không tồn tại, deeplink trùng; JWKS không hợp lệ theo hành vi tạm `[ĐỐI CHIẾU]`, B15.3 câu 4) thì không tạo tenant, form chỉ ra ô sai.
- Ngoại lệ 2: ECMP hoặc endpoint JWKS **không phản hồi** lúc bấm Tạo thì vẫn tạo tenant; phần cấu hình **không gửi**, được giữ lại trên trang tenant kèm câu B11.9 (ECMP) hoặc B11.9b (JWKS) để người tạo bấm "Gửi cấu hình". Không có trường hợp bỏ ngầm cấu hình mà không báo.
- Nguồn gốc: anh Hải chốt phương án (ii) ngày 27/11/2026.
- Nguồn gốc ngoại lệ 2: anh Hải chốt 27/11/2026.
- Deeplink trong đề nghị gộp chỉ được kiểm không trùng lúc bấm Tạo, so với giá trị đang hiệu lực. Lúc Phê duyệt, hệ thống kiểm lại (Quy tắc 11, J4).
- Kịch bản: B10.1.2, B10.1.6, B10.1.7, B10.1.9.

**Quy tắc 4 — Điều kiện kích hoạt theo Kiểu danh tính**
- Phát biểu:
  - Kiểu "Liên kết tài khoản" kích hoạt được khi đủ 7 điều kiện: địa chỉ Mini App hợp lệ; deeplink iOS hoặc Android; JWKS Host Backend đã đăng ký; chính sách tích hợp đọc được; khoá công khai hộp IDRS Hợp lệ; mã touchpoint ECMP; mã điều khoản ECMP.
  - Kiểu "Dùng danh tính OneID" cần 5 điều kiện, không có khoá IDRS và mã điều khoản ECMP.
  - Điều kiện chỉ tính Đạt khi giá trị **đã có hiệu lực** (đề nghị chứa nó đã được duyệt).
  - Mã host không là điều kiện kích hoạt (quyết định 47). "JWKS Host Backend" và "Chính sách tích hợp" chỉ xét JWKS; thiếu Mã host không làm thiếu dòng nào.
  - Áp như nhau cho Kích hoạt tenant Mới tạo và Kích hoạt lại tenant Ngưng sử dụng (quyết định 46).
- Nguồn gốc: tài liệu onboarding 26/11 (8 điều kiện cho mọi kiểu, không có mã host); anh Hải chốt bỏ avatar và bỏ 2 điều kiện theo kiểu ngày 27/11/2026. **Khác hành vi hiện tại.** Mã host: quyết định 47.
- Kịch bản: B10.2.1, B10.2.2, B10.4.1, B10.4.2, B10.4.6–B10.4.8.

**Quy tắc 5 — Avatar không là điều kiện**
- Phát biểu: thiếu avatar không chặn kích hoạt và không chặn Mức sẵn sàng nhận liên kết. Tenant không có avatar hiển thị avatar chữ ở mọi nơi, kể cả danh mục Mini App phía khách.
- Nguồn gốc: anh Hải chốt 27/11/2026. **Khác hành vi hiện tại** (tài liệu onboarding 26/11 tính avatar ở cả hai chặng).
- Kịch bản: B10.2.3.

**Quy tắc 6 — Mức sẵn sàng nhận liên kết (chặng 2 của checklist)**
- Phát biểu: tenant hiện trên danh mục Mini App khi đủ: trạng thái Hoạt động; khoá khẩn tắt; Nhận liên kết bật; khoá công khai hộp IDRS Hợp lệ; cổng liên kết mở. Bỏ điều kiện avatar theo Quy tắc 5.
- Kiểu "Dùng danh tính OneID" **không có chặng này**: tenant Hoạt động là đủ, checklist chỉ hiện chặng 1 (anh Hải chốt 27/11/2026).
- Nguồn gốc: tài liệu onboarding 26/11 (6 điều kiện, có avatar).
- Kịch bản: B10.2.4, B10.2.6.

**Quy tắc 7 — Trạng thái mỗi dòng checklist**
- Phát biểu: mỗi dòng có một trong bốn trạng thái: Đạt · Thiếu · Sai định dạng · Đang chờ duyệt. "Đang chờ duyệt" không tính là Đạt. Bấm vào dòng thì đưa tới tab tương ứng. Áp dụng ở tab Tổng quan và hộp Kích hoạt; trang tạo dùng trạng thái section theo Quy tắc 10.
- Kịch bản: B10.2.

**Quy tắc 8 — Kiểm lúc gửi Kích hoạt**
- Phát biểu: hộp Kích hoạt hiện checklist trước khi gửi. Còn dòng không Đạt thì không gửi được, hộp liệt kê từng dòng thiếu. Bước duyệt kiểm lại checklist chặng 1 lúc người duyệt bấm Phê duyệt. Còn đủ thì tenant sang Hoạt động. Không còn đủ (một điều kiện đổi ngoài luồng đề nghị, ví dụ mã touchpoint bị gỡ trên ECMP, khoá IDRS không còn Hợp lệ): không áp; đề nghị chuyển **Bị từ chối**, người thực hiện "Hệ thống", lý do hệ thống ghi "Điều kiện kích hoạt không còn đủ: <tên điều kiện>, …"; người duyệt thấy câu B11.38 trong hộp; người gửi thấy câu B11.39 ở khối Đề nghị đang mở. Hành vi "bước duyệt từ chối" theo ghi chú trên QC (inventory UD-02); người ghi và câu chữ là đề xuất, `[ĐỐI CHIẾU]` (C1 dòng 13).
- Nguồn gốc: tài liệu onboarding 26/11; giải P-07.
- Kịch bản: B10.4.

**Quy tắc 9 — Mỗi tenant tối đa 1 đề nghị đang mở**
- Phát biểu: tenant đang có một đề nghị **cấu hình tenant hoặc Kích hoạt** ở trạng thái Chờ duyệt hoặc Bị trả lại thì không gửi được đề nghị cấu hình hay Kích hoạt mới cho tenant đó. Nút Sửa hiện câu B11.10 và liên kết tới đề nghị đang mở. Bấm Kích hoạt vẫn mở hộp Kích hoạt: hộp hiện câu B11.10 và nút "Xem đề nghị" (mở hộp chi tiết của đề nghị đang chặn), nút Gửi tắt (quyết định 43). Đổi Kiểu danh tính là đề nghị cấu hình, nên bị chặn theo quy tắc này.
- Không tính: đề nghị phát hành nội dung Mini App (có hàng chờ riêng). Tham số chấm điểm IDRS và form thu thập là cấu hình tenant, **có tính** (quyết định 20, thay quyết định 13).
- Gửi lại chính đề nghị Bị trả lại (sau "Mở lại để sửa") không tính là đề nghị mới.
- Khi có PRD-B: các nút Sửa không bị chặn, người dùng vẫn thêm vào giỏ; chỉ nút gửi đề nghị bị chặn (quyết định 19).
- Ngoại lệ: **Ngưng sử dụng luôn gửi được**, bất kể tenant đang có đề nghị mở. Khi đề nghị Ngưng sử dụng **được duyệt**, đề nghị **Kích hoạt** đang mở của tenant **tự huỷ**; đề nghị cấu hình và đề nghị phát hành nội dung giữ nguyên, duyệt tiếp được (quyết định 50, 51): ghi Nhật ký thay đổi, người gửi đề nghị bị huỷ thấy câu B11.11. Ngưng sử dụng bị từ chối hoặc rút thì đề nghị đang mở giữ nguyên.
- Dòng huỷ trong Nhật ký ghi người thực hiện "Hệ thống" (quyết định 22). Mỗi tenant tối đa 1 đề nghị Ngưng sử dụng chờ duyệt (quyết định 23); khi đang có, nút Ngưng sử dụng không tắt, bấm thì mở hộp Ngưng sử dụng với câu B11.19 và nút "Xem đề nghị", nút Gửi tắt (quyết định 49, thay phần thông báo nổi của quyết định 44).
- Nguồn gốc: anh Hải chốt 27/11/2026; cách chặn theo PRD-E1 quyết định 10, 11 (01/12/2026).
- Kịch bản: B10.3.6, B10.3.7, B10.3.8, B10.3.12.

**Quy tắc 10 — Section trên trang tạo**
- Phát biểu:
  - Trang tạo có 4 section dạng toggle, theo thứ tự: (1) Thông tin tổng quan: Mã tenant, Tên hiển thị, Mô tả, Avatar, Lý do nghiệp vụ · (2) Khởi chạy Mini App: Địa chỉ Mini App, Mô tả ngắn · (3) Kết nối kỹ thuật: Deeplink iOS / Android, Mã host (không là điều kiện kích hoạt, quyết định 47), JWKS, Mã touchpoint ECMP kèm nút "Kiểm tra mã", nhóm "Thông tin từ ECMP" gồm Mã điều khoản ECMP (chỉ Liên kết tài khoản), Consent SSO, Consent gộp — app, Consent gộp — OneID (Quy tắc 13; thay khối "Tuỳ chọn ECMP", quyết định 53) · (4) Liên kết & IDRS: Khoá công khai hộp IDRS, Địa chỉ hộp IDRS. Section 4 chỉ hiện khi Kiểu danh tính là "Liên kết tài khoản".
  - **Khối Kiểu danh tính** (quyết định 33, 34) đứng trên section 1: tiêu đề "Kiểu danh tính *", hai thẻ chọn, mặc định "Liên kết tài khoản", mỗi thẻ có câu B11.18. Khối luôn hiện, không thu gọn, không có trạng thái. Đổi kiểu thì section và ô bên dưới ẩn hoặc hiện ngay, không có dòng báo riêng.
  - Trạng thái ở đầu section, có cả biểu tượng và chữ: **Đủ** · **Còn thiếu** · **Lỗi**. Section 1 Đủ khi đủ Mã tenant, Tên hiển thị, Lý do nghiệp vụ (Kiểu danh tính ở khối đầu trang luôn có giá trị, Quy tắc 2). Section 2–4 Đủ khi mọi điều kiện kích hoạt (Quy tắc 4) nằm trong section đã nhập đúng định dạng. Lỗi khi có ô sai định dạng hoặc bị kiểm ngoài từ chối; Lỗi đứng trên Còn thiếu. Section 2–4 chưa nhập ô nào hiện "Chưa nhập" (mức thứ tư: đầu vào nguyên mẫu `04-ui-ux/2026-11-27_tao-moi-tenant_dau-vao-nguyen-mau_NHAP.md` mục 6.14, dựng ở MVP v3 và nghiệm thu Đạt 30/11/2026; câu B11.14 duyệt 02/12/2026).
  - "Đủ" trên trang tạo chỉ nghĩa là đã nhập đủ và đúng định dạng; điều kiện chỉ tính Đạt khi đề nghị chứa nó đã được duyệt (Quy tắc 4).
  - Section thu lại hiện một dòng tóm tắt: giá trị chính đã nhập, hoặc tên mục còn thiếu, hoặc nội dung lỗi.
  - Vào trang thì chỉ section 1 mở. Mỗi lần mở một section; bấm tiêu đề mở được section bất kỳ. Không có "Mở tất cả" / "Thu gọn tất cả" (quyết định 35).
  - Cuối section: một nút "Tiếp tục" thu section hiện tại và mở section kế tiếp; không kiểm, không chặn, kể cả khi section còn thiếu (quyết định 37). Không có thứ tự bắt buộc.
  - Thanh đáy cố định: câu B11.13, nút "Huỷ" và nút chính "Tạo tenant". Nút Tạo luôn bấm được: section 1 chưa Đủ thì không tạo, section 1 tự mở và chỉ ra ô thiếu (Quy tắc 2); section 2–4 còn thiếu không chặn tạo.
  - Bấm Tạo mà có lỗi (Quy tắc 3 ngoại lệ 1, Quy tắc 2): **mọi** section có lỗi tự mở, mỗi ô lỗi được đánh dấu và có câu lỗi; con trỏ tới ô lỗi đầu tiên; mọi section không có lỗi thu lại. Đây là ngoại lệ duy nhất của luật mỗi lần mở một section (quyết định 31).
  - Tooltip: rê chuột hoặc đưa con trỏ bàn phím tới tiêu đề section thì hiện câu mô tả B11.16. Dòng tóm tắt bị cắt thì tooltip hiện đủ câu (quyết định 32).
  - Đổi Kiểu danh tính sang "Dùng danh tính OneID": section 4 ẩn, giá trị đã nhập được giữ trên form nhưng không vào đề nghị; đổi lại thì hiện lại. Mã điều khoản ECMP ở section 3 xử lý như vậy.
- Nguồn gốc: anh Hải chốt 30/11/2026 (quyết định 25–37).
- Kịch bản: B10.1.3, B10.1.5, B10.1.6, B10.1.10–10.1.18.

**Quy tắc 11 — Hộp đề nghị và thao tác duyệt (theo PRD-C)**
- Phát biểu:
  - Hộp chi tiết / duyệt của Cấu hình khởi chạy, Kích hoạt và Ngưng sử dụng dùng khung chung PRD-C Quy tắc 5. Phần "Thay đổi" là bảng Trường · Hiện tại · Mới (quyết định 36, 38). Khối đặc thù theo thẻ: Kích hoạt có checklist chặng 1; Ngưng sử dụng có danh sách đề nghị đang mở sẽ bị huỷ.
  - Thao tác người duyệt, mức rủi ro và hạn lấy từ bảng thẻ loại PRD-C Quy tắc 1: Cấu hình khởi chạy có Phê duyệt · Trả lại · Từ chối; Kích hoạt và Ngưng sử dụng có Phê duyệt · Từ chối (quyết định 40).
  - Ngưng sử dụng là Rủi ro cao. Bấm Phê duyệt ở hàng chờ, trong hộp chi tiết hay trên trang tenant đều mở hộp xác nhận PRD-C Quy tắc 7 (tiêu đề PRD-C B11.7, câu tác động PRD-C B11.8). Nút Phê duyệt đỏ đặc ở cả hai hộp (quyết định 24, 41).
  - Câu sau quyết định: Phê duyệt dùng PRD-C B11.9; Từ chối, Trả lại, Rút dùng PRD-C B11.19 (quyết định 42).
  - **Kiểm lại lúc Phê duyệt đề nghị gộp:** deeplink trong đề nghị đã thuộc tenant khác (đề nghị của tenant kia được duyệt trước) thì không áp; đề nghị chuyển Bị từ chối, người thực hiện "Hệ thống", lý do "Deeplink <giá trị> đã thuộc tenant khác."; người duyệt thấy câu PRD-B B11.34, người gửi thấy PRD-B B11.35. Jarvis quyết theo uỷ quyền POC 03/12 (J4), `[ĐỐI CHIẾU]`.
- Nguồn gốc: gom luật X8; PRD-C quyết định 8, 15; quyết định 39–42.
- Kịch bản: B10.3.1, B10.3.3, B10.3.7, B10.3.13, B10.3.15.

**Quy tắc 12 — Thao tác không ghi được và bấm trùng**
- Phát biểu:
  - Bấm Tạo tenant, Gửi Kích hoạt, Gửi Ngưng sử dụng hoặc "Gửi cấu hình" (Quy tắc 3 ngoại lệ 2) mà không ghi được (mất kết nối, hết phiên đăng nhập, backend lỗi): không tạo tenant, không tạo đề nghị; form hoặc hộp giữ nguyên mọi giá trị và lý do đã nhập; hiện câu B11.36 (hết phiên: B11.37). Không có câu thành công.
  - Sau khi bấm Tạo tenant hoặc Gửi, nút tắt tới khi có kết quả. Bấm nhiều lần chỉ tạo một tenant hoặc một đề nghị.
  - Hai người cùng tạo tenant cùng mã: người bấm sau bị chặn với câu B11.3 (Quy tắc 2, mã không trùng).
  - Hai người cùng gửi Kích hoạt cho một tenant: người gửi sau bị chặn theo Quy tắc 9, câu B11.10. Hai người cùng gửi Ngưng sử dụng: người gửi sau thấy thông báo nổi B11.19.
  - Quyết định của người duyệt không ghi được: theo PRD-C Quy tắc 9b.
- Nguồn gốc: Vision đề xuất sau chấm Happy Hogan PRD-C 03/12 (loại lỗi "thiếu ca lỗi và câu chữ", "thiếu cơ chế chặn"); không đổi quyết định của anh.
  - Nút "Kiểm tra mã" (Quy tắc 13): mất kết nối tới portal hiện B11.52, hết phiên hiện B11.37; form giữ nguyên.
- Kịch bản: B10.1.19–B10.1.21, B10.4.4, B10.4.5, B10.1.43, B10.1.44.

**Quy tắc 13 — Kiểm tra mã touchpoint ECMP và tự điền (quyết định 52–60)**
- Phát biểu:
  - Ô Mã touchpoint ECMP (section 3) có nút "Kiểm tra mã" bên phải. Bấm nút hoặc nhấn Enter trong ô thì portal tra ECMP theo mã. Ô trống: câu B11.44, không gọi ECMP.
  - Ngay dưới ô là nhóm "Thông tin từ ECMP", luôn hiện, gồm: Mã điều khoản ECMP (chỉ kiểu Liên kết tài khoản, Cần để kích hoạt), Consent SSO, Consent gộp — app, Consent gộp — OneID (tuỳ chọn).
  - Kết quả. "Trước khi bấm" là tình trạng của 4 trường: **nhập tay / trống** (chưa kiểm, hoặc lần kiểm trước không thành công) hay **từ ECMP** (lần kiểm trước thành công, cùng mã):

    | Kết quả | Trước khi bấm | Dòng dưới ô mã | 4 trường | Section 3 |
    |---|---|---|---|---|
    | Đang kiểm | Bất kỳ | Nút "Đang kiểm…", tắt; ô mã tạm khoá | Tạm khoá | Không đổi |
    | Có mã | Bất kỳ | Dòng xanh B11.45 | Thay toàn bộ bằng giá trị ECMP (kể cả thay bằng trống), chỉ đọc, nhãn "Từ ECMP"; trường không có giá trị: dòng phụ B11.47 (Mã điều khoản: B11.48) | Theo Quy tắc 10; Mã điều khoản trống ở kiểu Liên kết tài khoản thì Còn thiếu |
    | Không có mã | Nhập tay / trống | Ô mã báo câu B11.6 | Giữ nguyên, nhập tay được | Lỗi |
    | Không có mã | Từ ECMP (mã đã bị gỡ trên ECMP) | Ô mã báo câu B11.6 | Xoá giá trị, mở lại cho nhập tay | Lỗi |
    | Không phản hồi, hoặc ECMP trả lỗi khác (lỗi máy chủ, từ chối quyền gọi) | Nhập tay / trống | Dòng vàng B11.46; bấm lại nút để thử lại | Giữ nguyên, nhập tay được | Không đổi |
    | Như trên | Từ ECMP | Dòng vàng B11.51; bấm lại nút để thử lại | Giữ giá trị lần trước, vẫn chỉ đọc, giữ nhãn "Từ ECMP"; dòng xanh cũ mất | Không đổi |
    | Mất kết nối tới portal | Bất kỳ | Dòng vàng B11.52 | Giữ nguyên | Không đổi |
    | Hết phiên đăng nhập | Bất kỳ | Câu B11.37 (Quy tắc 12) | Giữ nguyên, form giữ mọi giá trị | Không đổi |

  - Sửa ô mã (gõ thêm, xoá hay dán):
    - 4 trường đang **từ ECMP**: kết quả hết hiệu lực, 4 trường xoá giá trị và mở lại cho nhập tay, câu B11.49 dưới ô mã. Gõ lại đúng mã cũ cũng phải kiểm lại.
    - 4 trường **nhập tay / trống**: giữ nguyên; lỗi B11.6 (và trạng thái Lỗi của section 3 do lỗi này) hoặc dòng vàng mất ngay khi ô mã đổi.
  - **Chỉ đọc là tiện ích chống gõ nhầm, không phải ràng buộc** (quyết định 55): lúc Tạo không so 4 trường với touchpoint; ở trang tenant cũng nhập tay được (PRD-B Quy tắc 19). Rủi ro mã lệch: B15 rủi ro 5; anh chấp nhận ở phase 1, bước so 4 trường vào Product Backlog.
  - Không bắt buộc kiểm trước khi Tạo. Bấm Tạo vẫn kiểm mã như Quy tắc 3 (ngoại lệ 1, 2); lúc Tạo không tự điền. Bấm Tạo khi đang kiểm: lần kiểm bị bỏ, Tạo chạy với giá trị đang có trên form. Giá trị trong 4 trường (tự điền hoặc nhập tay) vào đề nghị gộp như các ô khác.
  - Kiểu "Dùng danh tính OneID": Mã điều khoản ẩn, giá trị giữ trên form nhưng không vào đề nghị.
  - Lần bấm Kiểm tra mã không tạo đề nghị và không ghi Nhật ký.
  - Trang tenant: cùng nút ở hộp sửa thẻ ECMP, luật riêng của giỏ ở PRD-B Quy tắc 19 (quyết định 60).
- Nguồn gốc: lời anh 12/12/2026 (phiếu Jarvis 01): "bên cạnh field Mã touch point ECMP có button kiểm tra … auto fill khi có kết quả". Các điểm cụ thể Vision đề xuất theo uỷ quyền; anh xác nhận ở final check 12/12/2026 19:19.
- Phụ thuộc: API ECMP tra theo touchpoint trả về điều khoản liên kết và 3 consent `[ĐỐI CHIẾU]` (B8, C1 dòng 17, C3 câu 5–6).
- Kịch bản: B10.1.27–10.1.45.

**Quy tắc hiện có bị ảnh hưởng:** xem B16.

**B6.4 Quyền theo vai trò × hành động** (vai trò theo ảnh chụp 27/11)

| Vai trò | Hành động | Cần ai duyệt | Nguồn |
|---|---|---|---|
| Cấu hình hệ thống | Mở trang Tạo tenant, tạo tenant | Không | UD-03 |
| Cấu hình hệ thống | Gửi đề nghị gộp Cấu hình khởi chạy (tự động khi tạo) | Người duyệt khác người gửi | BR-014 |
| Cấu hình hệ thống | Rút đề nghị gộp của mình | Không | VC-08 |
| Cấu hình hệ thống | Gửi đề nghị Kích hoạt | Người duyệt khác người gửi | UD-02 |
| Cấu hình hệ thống (người tạo tenant) | Bấm "Gửi cấu hình" cho cấu hình giữ lại (Quy tắc 3 ngoại lệ 2) | Người duyệt khác người gửi | Quyết định 11 |
| Người duyệt (Cấu hình hệ thống, không phải người gửi) | Thao tác theo bảng thẻ loại PRD-C Quy tắc 1: đề nghị gộp (Phê duyệt, Trả lại, Từ chối); Kích hoạt, Ngưng sử dụng (Phê duyệt, Từ chối) | — | VC-07, VC-18 |
| Mọi vai trò | Xem trang tenant, checklist | Không | UD-05 |
| Chỉ đọc, Quản trị nội dung, Xử lý ca, Duyệt ca | Không thấy nút Tạo tenant | — | [ĐỐI CHIẾU] |

**B6.5 Vòng đời thực thể**

**Tenant**

```mermaid
stateDiagram-v2
    [*] --> MoiTao: Cấu hình hệ thống bấm Tạo tenant (Quy tắc 1, 2)
    MoiTao --> HoatDong: Đề nghị Kích hoạt được Phê duyệt (đủ Quy tắc 4 lúc duyệt)
    MoiTao --> NgungSuDung: Đề nghị Ngưng sử dụng được Phê duyệt
    HoatDong --> NgungSuDung: Đề nghị Ngưng sử dụng được Phê duyệt
    NgungSuDung --> HoatDong: Kích hoạt lại: đề nghị Kích hoạt được Phê duyệt (đủ Quy tắc 4 lúc duyệt)
```

| Từ → Đến | Trigger / actor / điều kiện |
|---|---|
| (chưa có) → Mới tạo | Cấu hình hệ thống bấm Tạo tenant, đủ Quy tắc 2 |
| Mới tạo → Hoạt động | Đề nghị Kích hoạt được duyệt, đủ Quy tắc 4 lúc duyệt |
| Mới tạo / Hoạt động → Ngưng sử dụng | Đề nghị Ngưng sử dụng được duyệt (hiện có), qua hộp xác nhận Rủi ro cao (quyết định 41) |
| Ngưng sử dụng → Hoạt động | Kích hoạt lại: đề nghị Kích hoạt được duyệt, đủ Quy tắc 4 lúc duyệt (quyết định 46, như bản gốc) |

- Chuyển bị cấm: Mới tạo → Hoạt động và Ngưng sử dụng → Hoạt động khi checklist chặng 1 chưa đủ; Hoạt động hoặc Ngưng sử dụng → Mới tạo; xoá tenant (không có).
- Ngưng sử dụng không phải trạng thái cuối: dùng lại tenant đã ngưng bằng Kích hoạt lại (quyết định 46), giữ mã và cấu hình cũ. `[ĐỐI CHIẾU]` C1 dòng 11.
- Liên quan: BR-052, GLOSS-059 [ĐỐI CHIẾU].

**Đề nghị gộp "Cấu hình khởi chạy"**

| Từ → Đến | Trigger / actor |
|---|---|
| (chưa có) → Chờ duyệt | Tạo tenant có nhập ô cấu hình |
| Chờ duyệt → Đã duyệt | Người duyệt khác người gửi bấm Phê duyệt; giá trị có hiệu lực ngay |
| Chờ duyệt → Bị từ chối | Người duyệt từ chối kèm lý do; hoặc Hệ thống, khi lúc Phê duyệt deeplink đã thuộc tenant khác (Quy tắc 11, J4) |
| Chờ duyệt → Đã rút | Người gửi rút kèm lý do |
| Chờ duyệt → Bị trả lại | Người duyệt trả lại kèm lý do |
| Bị trả lại → Chờ duyệt | Người gửi mở lại để sửa rồi gửi lại |
| Bị trả lại → Đã rút | Người gửi rút |
| Chờ duyệt / Bị trả lại → Đã huỷ | **Bỏ từ 10/12/2026 (quyết định 51):** Ngưng sử dụng được duyệt không huỷ đề nghị cấu hình; đề nghị giữ trạng thái và duyệt tiếp được |
| Chờ duyệt → Đã hết hạn | Quá hạn chờ duyệt (hiện hàng chờ ghi "Còn N ngày"; giá trị hạn [ĐỐI CHIẾU]) |

- Chuyển bị cấm: người gửi tự duyệt; sửa nội dung đề nghị khi đang Chờ duyệt; đề nghị đã đóng (Đã duyệt, Bị từ chối, Đã rút, Đã hết hạn, Đã huỷ) không mở lại được (PRD-C Quy tắc 2).
- Bị trả lại có hết hạn không: theo PRD-C B15.3 câu 4, `[CHƯA CÓ]`.
- Có nút Trả lại (anh Hải chốt 27/11/2026). Lý do cho Trả lại, Từ chối, Rút: 10–1000 ký tự, có bộ đếm (anh Hải chốt 27/11/2026, giải P-17; khác QC hiện tại: Từ chối tối đa 300, không có tối thiểu).
- Khi đề nghị gộp đang Chờ duyệt: các ô của nó trên checklist hiện "Đang chờ duyệt"; nút gửi Kích hoạt chưa gửi được vì Quy tắc 4.

**Đề nghị Kích hoạt**

| Từ → Đến | Trigger / actor |
|---|---|
| (chưa có) → Chờ duyệt | Cấu hình hệ thống gửi từ hộp Kích hoạt, checklist chặng 1 đủ, không có đề nghị mở (Quy tắc 8, 9). Tenant Mới tạo (Kích hoạt) hoặc Ngưng sử dụng (Kích hoạt lại, quyết định 46) |
| Chờ duyệt → Đã duyệt | Người duyệt khác người gửi Phê duyệt; kiểm lại Quy tắc 4; tenant sang Hoạt động |
| Chờ duyệt → Bị từ chối | Người duyệt Từ chối kèm lý do; hoặc Hệ thống, khi người duyệt bấm Phê duyệt mà checklist chặng 1 không còn đủ (Quy tắc 8) |
| Chờ duyệt → Đã rút | Người gửi rút kèm lý do |
| Chờ duyệt → Đã hết hạn | Quá hạn chờ duyệt, người thực hiện "Hệ thống" |
| Chờ duyệt → Đã huỷ | Hệ thống, khi Ngưng sử dụng của tenant được duyệt |

- Không có Trả lại (quyết định 21, PRD-C Quy tắc 1), nên không có Bị trả lại.

**Đề nghị Ngưng sử dụng**

| Từ → Đến | Trigger / actor |
|---|---|
| (chưa có) → Chờ duyệt | Cấu hình hệ thống gửi; luôn gửi được; tối đa 1 đề nghị Ngưng sử dụng chờ duyệt (quyết định 23) |
| Chờ duyệt → Đã duyệt | Người duyệt khác người gửi Phê duyệt qua hộp xác nhận Rủi ro cao; tenant sang Ngưng sử dụng; đề nghị Kích hoạt đang mở tự huỷ; đề nghị cấu hình và phát hành nội dung giữ nguyên (quyết định 50, 51) |
| Chờ duyệt → Bị từ chối | Người duyệt Từ chối kèm lý do; đề nghị đang mở khác giữ nguyên |
| Chờ duyệt → Đã rút | Người gửi rút; đề nghị đang mở khác giữ nguyên |
| Chờ duyệt → Đã hết hạn | Quá hạn chờ duyệt |

- Không có Trả lại (quyết định 40; PRD-C Quy tắc 1), nên không có Bị trả lại.

### B7. Phụ thuộc giữa Epic

| Phần | Phụ thuộc | Lý do |
|---|---|---|
| PRD-B Trang tenant gọn | Dùng chung component checklist và khối "Đề nghị đang chờ" | Một component, ba nơi dùng |
| PRD-C Yêu cầu phê duyệt | Hộp theo khung chung (Quy tắc 5), thao tác theo bảng thẻ loại (Quy tắc 1), xác nhận Rủi ro cao (Quy tắc 7), câu B11.7–B11.9, B11.19 | P-03; quyết định 39–42 |
| PRD-E1 Danh sách ứng dụng | Menu ⋯ mở cùng hộp Kích hoạt, Ngưng sử dụng; thông báo nổi B11.7 dùng chung | Quyết định 43, 44 |
| Kiểu danh tính (US-116) | Quy tắc 4 đọc Kiểu danh tính | [ĐỐI CHIẾU] |

### B8. Dependencies & Integrations

| Hệ thống | Vai trò | Hướng | Realtime | Khi lỗi người vận hành thấy gì | Rủi ro nếu thiếu |
|---|---|---|---|---|---|
| ECMP | Kiểm mã touchpoint, mã điều khoản lúc gửi | Portal → ECMP | Realtime | Không hợp lệ: ô báo câu B11.6, không tạo (Quy tắc 3 ngoại lệ 1). Không phản hồi lúc tạo: tạo tenant, cấu hình giữ lại, câu B11.9 (ngoại lệ 2) | Mã sai lọt vào đề nghị |
| ECMP (tra theo touchpoint) | Trả điều khoản liên kết và 3 consent của một mã touchpoint khi bấm Kiểm tra mã (Quy tắc 13; ngoại lệ phase 1 anh xác nhận; cả hộp sửa thẻ ECMP ở trang tenant, PRD-B Quy tắc 19) | Portal → ECMP (đề xuất qua backend portal, C3 câu 5) | Realtime | Không có mã: câu B11.6. Không phản hồi hoặc lỗi: câu B11.46 (4 trường đang từ ECMP: B11.51), nhập tay được khi 4 trường không từ ECMP, không chặn tạo | Phải nhập tay như trước; API chưa có thì bỏ Quy tắc 13 `[ĐỐI CHIẾU]` |
| Host Backend (JWKS) | Kiểm JWKS trước khi gửi; nguồn khoá cho chính sách tích hợp | Portal → Host Backend | Realtime | Không phản hồi lúc tạo: như ECMP, câu B11.9b. Trả lời không hợp lệ: tạm xử lý như ngoại lệ 1 (chặn tạo, ô JWKS báo câu B11.40) `[ĐỐI CHIẾU]` (B15.3 câu 4) | Không sinh được chính sách tích hợp |
| Hộp IDRS | Kiểm kết nối khi nhập địa chỉ riêng (chỉ cảnh báo) | Portal → hộp | Realtime | Cảnh báo, vẫn gửi được (tài liệu onboarding) | Liên kết thử lỗi sau kích hoạt |
| Vault / CI-CD | Khoá HMAC, chứng chỉ mTLS | — | — | Checklist hiện cảnh báo "chưa nạp", không chặn | Liên kết thử lỗi |
| OneID Core | Lưu cấu hình tenant, luật kiểm kích hoạt | — | — | — | Phải sửa luật (Quy tắc 4, 5, 6) |
| Danh mục Mini App | Hiện app khi đủ chặng 2, ≤ 60 giây | Core → Mini App | Gần realtime | — | — |

**Di chuyển dữ liệu cũ:** không có. Tenant Mới tạo đang có (QC ghi nhận 24 tenant ngày 27/11) sẽ thấy checklist theo luật mới. Tenant Hoạt động không có avatar vẫn giữ trạng thái và bắt đầu lên danh mục nếu đủ chặng 2.

### B9. Non-Functional Requirements

NFR đã duyệt áp dụng: [ĐỐI CHIẾU] trong `docs/architecture/nfr.md`.

| NFR | Giá trị | Nguồn / lý do |
|---|---|---|
| Trạng thái section, thanh đáy và checklist cập nhật sau khi nhập | ≤ 1 giây, chạy phía trình duyệt cho kiểm định dạng | Em đề xuất |
| Kiểm ECMP, JWKS lúc gửi | Timeout [CHƯA CÓ] | Hỏi kỹ thuật |
| Kiểm tra mã ECMP (tra theo touchpoint) | Trạng thái Đang kiểm hiện ngay khi bấm; timeout [CHƯA CÓ], hết hạn thì xử như không phản hồi (B11.46; 4 trường đang từ ECMP: B11.51) | Em đề xuất; số timeout hỏi kỹ thuật |
| Lên danh mục Mini App sau khi đủ chặng 2 | ≤ 60 giây | Tài liệu onboarding 26/11 |
| Dữ liệu cá nhân | Không có | Chỉ cấu hình kỹ thuật |

### B10. Kịch bản nghiệm thu nghiệp vụ

Dữ liệu mẫu (giả):
- Người vận hành: anh Nam gửi, chị Lan duyệt (cùng vai trò Cấu hình hệ thống).
- Tenant mẫu: mã `cafe-demo`, tên "Cafe Demo".
- Tenant khác đã có: mã `shop_demo`, deeplink iOS `cafedemo://open`.
- ECMP giả (Quy tắc 13): mã bắt đầu `TP-` là có trên ECMP, mã khác không có.

  | Mã touchpoint | Mã điều khoản ECMP | Consent SSO | Consent gộp — app | Consent gộp — OneID |
  |---|---|---|---|---|
  | `TP-CAFE-DEMO` | `TERM-CAFE-DEMO` | `CS-SSO-CAFE-DEMO` | `CG-APP-CAFE-DEMO` | `CG-ONEID-CAFE-DEMO` |
  | `TP-SHOP-DEMO` | `TERM-SHOP-DEMO` | (trống) | `CG-APP-SHOP-DEMO` | `CG-ONEID-SHOP-DEMO` |
  | `TP-TRA-DEMO` | (trống) | `CS-SSO-TRA-DEMO` | `CG-APP-TRA-DEMO` | `CG-ONEID-TRA-DEMO` |
  | Mã khác dạng `TP-<X>` | `TERM-<X>` | `CS-SSO-<X>` | `CG-APP-<X>` | `CG-ONEID-<X>` |

**B10.1 Trang Tạo tenant**

| # | Nhãn | Bối cảnh | Hành động | Kết quả nhìn thấy được |
|---|---|---|---|---|
| 10.1.1 | Happy | Anh Nam nhập Mã `cafe-demo`, Tên, Kiểu "Liên kết tài khoản", Lý do; không nhập cấu hình | Bấm Tạo tenant | Mở trang tenant Cafe Demo, trạng thái Mới tạo; câu B11.1; checklist chặng 1: 0/7 Đạt; không có đề nghị nào |
| 10.1.2 | Happy | Như trên, nhập thêm địa chỉ Mini App, deeplink Android, mã touchpoint ECMP | Bấm Tạo tenant | Tenant Mới tạo; một đề nghị "Cấu hình khởi chạy" Chờ duyệt, người gửi anh Nam; câu B11.2; checklist 3 dòng "Đang chờ duyệt", 4 dòng "Thiếu" |
| 10.1.3 | Alt | Ở khối Kiểu danh tính đầu trang, đổi sang "Dùng danh tính OneID" | Chọn thẻ | Section Liên kết & IDRS ẩn; ô Mã điều khoản ECMP ẩn; thanh đáy tính trên 5 điều kiện, không có khoá IDRS và mã điều khoản ECMP |
| 10.1.4 | Edge | Đã có tenant `shop_demo` | Nhập mã `shop-demo` rồi Tạo | Không tạo; ô Mã báo câu B11.3 |
| 10.1.5 | Error | Bỏ trống Lý do nghiệp vụ; đang mở section 3 | Bấm Tạo tenant | Không tạo; section 1 tự mở, đầu section hiện Lỗi, cuộn tới ô Lý do, ô báo câu B11.4; section 3 thu lại |
| 10.1.6 | Error | Nhập deeplink iOS `cafedemo://open` đã thuộc tenant khác; section 3 đang thu | Bấm Tạo tenant | Không tạo tenant, không tạo đề nghị; section Kết nối kỹ thuật tự mở, đầu section "1 lỗi", ô deeplink báo câu B11.5; các section không có lỗi thu lại |
| 10.1.7 | Error | Nhập mã touchpoint ECMP không có trên ECMP | Bấm Tạo tenant | Không tạo; ô mã báo câu B11.6 |
| 10.1.8 | Error | Nhập mã tenant `Cafe Demo` (có chữ hoa, dấu cách) | Rời ô | Ô báo câu B11.7 |
| 10.1.9 | Edge | Nhập đủ cấu hình; ECMP không phản hồi | Bấm Tạo tenant | Tenant Mới tạo; không có đề nghị; trang tenant hiện câu B11.9 và nút Gửi cấu hình, các giá trị đã nhập còn nguyên |
| 10.1.9b | Edge | Nhập đủ cấu hình; endpoint JWKS không phản hồi | Bấm Tạo tenant | Tenant Mới tạo; không có đề nghị; câu B11.9b và nút Gửi cấu hình |
| 10.1.9c | Error | Nhập địa chỉ JWKS mà Host Backend trả lời không hợp lệ | Bấm Tạo tenant | Không tạo (hành vi tạm `[ĐỐI CHIẾU]`); section Kết nối kỹ thuật mở, ô JWKS báo câu B11.40 |
| 10.1.10 | Happy | Vào trang tạo; nhập đủ section 1 | Bấm Tiếp tục | Section 1 thu lại, đầu section Đủ, dòng tóm tắt "Cafe Demo · cafe-demo"; section 2 mở; thanh đáy câu B11.13 với N = 7 |
| 10.1.11 | Alt | Section 3 đang mở, chưa có thông tin JWKS và ECMP, đã nhập deeplink Android | Bấm Tiếp tục | Section 3 thu lại, đầu section Còn thiếu, dòng tóm tắt nêu các mục còn thiếu; section 4 mở; bấm Tạo vẫn tạo được tenant |
| 10.1.12 | Alt | Section 1 và 2 đã nhập | Bấm tiêu đề section 1 | Section 1 mở để sửa, section đang mở thu lại; không mất giá trị nào |
| 10.1.13 | Edge | Đã nhập khoá công khai IDRS ở section 4 | Đổi Kiểu danh tính sang "Dùng danh tính OneID" | Section 4 ẩn |
| 10.1.13c | Edge | Sau 10.1.13 | Đổi lại "Liên kết tài khoản" | Section 4 hiện lại với khoá đã nhập |
| 10.1.13b | Edge | Đã nhập khoá IDRS; Kiểu đang là "Dùng danh tính OneID" | Bấm Tạo tenant | Đề nghị gộp không có dòng khoá IDRS |
| 10.1.14 | — | (Bỏ theo quyết định 35: không còn Mở tất cả / Thu gọn tất cả) | — | Trang tạo không có hai nút này |
| 10.1.15 | Error | Lý do trống và deeplink iOS trùng; đang mở section 2 | Bấm Tạo tenant | Không tạo; section 1 và section 3 cùng mở, mỗi section "1 lỗi", ô Lý do và ô Deeplink iOS được đánh dấu; con trỏ ở ô Lý do; section 2 và 4 thu lại |
| 10.1.16 | Alt | Trang tạo đang mở | Rê chuột vào tiêu đề section 3 | Tooltip hiện câu B11.16 của section Kết nối kỹ thuật |
| 10.1.16b | Alt | Như trên | Dùng phím Tab tới tiêu đề section 3 | Như 10.1.16 |
| 10.1.18 | Happy | Mở trang Tạo tenant | Xem đầu trang | Khối Kiểu danh tính nằm trên section 1, chọn sẵn "Liên kết tài khoản"; mỗi thẻ có câu B11.18; section 1 không còn ô Kiểu danh tính |
| 10.1.17 | Edge | Section 3 thu, tóm tắt dài bị cắt bằng "…" | Rê chuột lên dòng tóm tắt | Tooltip hiện đủ câu tóm tắt |
| 10.1.19 | Error | Anh Nam đã nhập đủ section 1 và vài ô cấu hình; mất kết nối | Bấm Tạo tenant | Không tạo tenant; mọi giá trị còn trên form; câu B11.36; nút Tạo bấm lại được |
| 10.1.20 | Error | Như trên, phiên đăng nhập đã hết | Bấm Tạo tenant | Không tạo; câu B11.37 |
| 10.1.21 | Edge | Anh Nam và chị Lan cùng nhập mã `banh-demo`; chị Lan bấm Tạo trước | Anh Nam bấm Tạo tenant | Không tạo; ô Mã báo câu B11.3; tenant của chị Lan không đổi |
| 10.1.22 | Happy | Section 3 có địa chỉ JWKS hợp lệ | Bấm "Kiểm tra JWKS" | Ô JWKS báo "Đọc được JWKS" (B11.41); ghi chú B11.28 dưới ô |
| 10.1.23 | Error | Địa chỉ JWKS trả lời không đọc được | Bấm "Kiểm tra JWKS" | Ô JWKS báo câu B11.40; vẫn bấm Tạo được (kết quả kiểm khi Tạo theo Quy tắc 3) |
| 10.1.24 | Alt | Section 4 có địa chỉ hộp IDRS không kết nối được | Bấm "Kiểm tra kết nối" | Cảnh báo B11.42; không chặn tạo (tài liệu onboarding 26/11) |
| 10.1.25 | Error | Dán khoá IDRS không phải JSON có mảng "keys" | Rời ô | Ô báo câu B11.23; section 4 Lỗi |
| 10.1.26 | Happy | Section 3 đang mở | Xem cuối section | Ô lưu ý B11.29 liệt kê khoá HMAC, chứng chỉ mTLS "Do DevOps đặt", "Chưa nạp" |
| 10.1.27 | Happy | Section 3, kiểu Liên kết tài khoản; anh Nam nhập `TP-CAFE-DEMO` | Bấm "Kiểm tra mã" | Nút "Đang kiểm…" rồi dòng xanh B11.45; Mã điều khoản ECMP `TERM-CAFE-DEMO`, Consent SSO `CS-SSO-CAFE-DEMO`, Consent gộp — app `CG-APP-CAFE-DEMO`, Consent gộp — OneID `CG-ONEID-CAFE-DEMO`, cả 4 chỉ đọc, nhãn "Từ ECMP"; section 3 không còn thiếu mục ECMP |
| 10.1.28 | Error | Nhập `CAFE-DEMO` (không có trên ECMP); 4 trường trống | Bấm "Kiểm tra mã" | Ô mã báo câu B11.6; section 3 Lỗi; 4 trường trống, nhập tay được |
| 10.1.29 | Error | ECMP không phản hồi; nhập `TP-CAFE-DEMO`; 4 trường trống | Bấm "Kiểm tra mã" | Dòng vàng B11.46; 4 trường trống, nhập tay được; section 3 không đổi |
| 10.1.29b | Happy | Sau 10.1.29, ECMP có lại | Bấm "Kiểm tra mã" | Như kết quả 10.1.27 |
| 10.1.30 | Edge | Sau 10.1.27 | Sửa ô mã thành `TP-CAFE-DEMO-2` | 4 trường trống, mở lại cho nhập tay; câu B11.49 dưới ô mã; không còn dòng xanh |
| 10.1.31 | Alt | Nhập `TP-SHOP-DEMO` (ECMP không có Consent SSO) | Bấm "Kiểm tra mã" | Mã điều khoản `TERM-SHOP-DEMO`, Consent gộp — app `CG-APP-SHOP-DEMO`, Consent gộp — OneID `CG-ONEID-SHOP-DEMO`, chỉ đọc; Consent SSO trống, chỉ đọc, dòng phụ B11.47; section 3 không tính thiếu vì Consent SSO tuỳ chọn |
| 10.1.32 | Edge | Kiểu Liên kết tài khoản; nhập `TP-TRA-DEMO` (ECMP không có điều khoản liên kết) | Bấm "Kiểm tra mã" | Mã điều khoản trống, chỉ đọc, dòng phụ B11.48; Consent SSO `CS-SSO-TRA-DEMO`, Consent gộp — app `CG-APP-TRA-DEMO`, Consent gộp — OneID `CG-ONEID-TRA-DEMO`, chỉ đọc; section 3 Còn thiếu "Mã điều khoản ECMP" |
| 10.1.32b | Edge | Sau 10.1.32; section 1 đủ | Bấm Tạo tenant | Tạo được tenant Mới tạo; đề nghị Cấu hình khởi chạy có 3 consent, không có Mã điều khoản; checklist dòng "Mã điều khoản ECMP" Thiếu |
| 10.1.33 | Alt | Sau 10.1.27 | Đổi Kiểu danh tính sang "Dùng danh tính OneID" | Ô Mã điều khoản ẩn; 3 consent giữ giá trị, chỉ đọc |
| 10.1.33b | Alt | Sau 10.1.33 | Đổi lại "Liên kết tài khoản" | Mã điều khoản hiện lại `TERM-CAFE-DEMO`, chỉ đọc, nhãn "Từ ECMP" |
| 10.1.33c | Alt | Sau 10.1.33; section 1 đủ | Bấm Tạo tenant | Đề nghị Cấu hình khởi chạy có mã touchpoint và 3 consent, không có Mã điều khoản |
| 10.1.34 | Happy | Sau 10.1.27; section 1 đủ | Bấm Tạo tenant | Đề nghị "Cấu hình khởi chạy" chứa `TP-CAFE-DEMO`, `TERM-CAFE-DEMO`, `CS-SSO-CAFE-DEMO`, `CG-APP-CAFE-DEMO`, `CG-ONEID-CAFE-DEMO`; câu B11.2 |
| 10.1.35 | Alt | Nhập `TP-CAFE-DEMO`, không bấm Kiểm tra mã; nhập tay Mã điều khoản `TERM-CAFE-DEMO`, Consent SSO `CS-SSO-TAY`; section 1 đủ | Bấm Tạo tenant | Tạo như Quy tắc 3; đề nghị chứa `TP-CAFE-DEMO`, `TERM-CAFE-DEMO`, `CS-SSO-TAY`; không tự điền Consent gộp |
| 10.1.36 | Error | Ô Mã touchpoint trống | Bấm "Kiểm tra mã" | Câu B11.44 dưới ô; không gọi ECMP |
| 10.1.37 | Happy | Con trỏ trong ô Mã touchpoint, đã nhập `TP-CAFE-DEMO` | Nhấn Enter | Như kết quả 10.1.27; form không gửi, không tạo tenant |
| 10.1.38 | Alt | Đã nhập tay Consent SSO `CS-SSO-TAY`; nhập `TP-SHOP-DEMO` | Bấm "Kiểm tra mã" | Consent SSO thành trống, chỉ đọc, dòng phụ B11.47 (giá trị nhập tay bị thay); 3 trường kia như 10.1.31 |
| 10.1.39 | Edge | Sau 10.1.32; anh Nam đã bổ sung điều khoản trên ECMP (ECMP giả nay trả `TERM-TRA-DEMO`) | Bấm "Kiểm tra mã" | Mã điều khoản `TERM-TRA-DEMO`, chỉ đọc; dòng B11.48 mất; section 3 hết Còn thiếu mục ECMP |
| 10.1.40 | Error | Sau 10.1.27; ECMP không phản hồi | Bấm "Kiểm tra mã" | Dòng vàng B11.51; 4 trường giữ giá trị 10.1.27, chỉ đọc, nhãn "Từ ECMP"; dòng xanh mất |
| 10.1.41 | Error | Sau 10.1.27; mã đã bị gỡ trên ECMP (giả lập "ECMP báo không có mã") | Bấm "Kiểm tra mã" | Ô mã báo câu B11.6; 4 trường trống, mở lại cho nhập tay; section 3 Lỗi |
| 10.1.42 | Edge | Sau 10.1.28; anh Nam đã nhập tay Consent SSO `CS-SSO-TAY` | Sửa ô mã thành `TP-CAFE-DEMO` | Lỗi B11.6 mất, section 3 hết Lỗi; Consent SSO giữ `CS-SSO-TAY`; không có câu B11.49 |
| 10.1.43 | Error | Mất kết nối tới portal; nhập `TP-CAFE-DEMO` | Bấm "Kiểm tra mã" | Dòng vàng B11.52; form giữ nguyên |
| 10.1.44 | Error | Phiên đăng nhập đã hết; nhập `TP-CAFE-DEMO` | Bấm "Kiểm tra mã" | Câu B11.37; form giữ nguyên |
| 10.1.45 | Edge | Nút đang "Đang kiểm…"; section 1 đủ | Bấm Tạo tenant | Tenant được tạo theo Quy tắc 3; đề nghị Cấu hình khởi chạy chứa giá trị 4 trường như trước khi bấm Kiểm tra mã; không có dòng kết quả kiểm nào hiện sau đó |

**B10.2 Checklist sẵn sàng**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.2.1 | Happy | Tenant "Liên kết tài khoản", đề nghị gộp đã duyệt đủ 7 ô | Mở tab Tổng quan | Checklist chặng 1: 7/7 Đạt; nút Kích hoạt gửi được |
| 10.2.2 | Alt | Tenant "Dùng danh tính OneID", đủ 5 ô | Mở tab Tổng quan | 5/5 Đạt; không có dòng khoá IDRS, mã điều khoản |
| 10.2.3 | Edge | Đủ 7 điều kiện, không có avatar | Mở tab Tổng quan | 7/7 Đạt; dòng avatar không có trong checklist; avatar chữ ở đầu trang |
| 10.2.4 | Happy | Tenant Hoạt động, Nhận liên kết bật, khoá IDRS Hợp lệ, không có avatar | Mở tab Tổng quan | Chặng 2 "Đủ để nhận liên kết" Đạt; app hiện trên danh mục bằng avatar chữ trong ≤ 60 giây |
| 10.2.5 | Edge | Đề nghị gộp đang Chờ duyệt | Bấm dòng "Mã touchpoint ECMP" | Dòng ghi "Đang chờ duyệt"; bấm vào mở hộp chi tiết đề nghị |
| 10.2.6 | Alt | Tenant "Dùng danh tính OneID" đã Hoạt động | Mở tab Tổng quan | Không có chặng 2; checklist ghi tenant đã sẵn sàng |

**B10.3 Đề nghị gộp Cấu hình khởi chạy**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.3.1 | Happy | Đề nghị gộp của anh Nam Chờ duyệt | Chị Lan mở hộp, bấm Phê duyệt | Giá trị có hiệu lực; câu B11.9 (PRD-C); checklist các dòng chuyển Đạt; Nhật ký thay đổi có dòng Phê duyệt |
| 10.3.11 | Alt | Đề nghị gộp có 3 thay đổi Chờ duyệt | Chị Lan mở hộp chi tiết | Bảng 3 cột Trường · Hiện tại · Mới, nhóm theo khối; cột Hiện tại ghi "Chưa có"; không có dấu mũi tên |
| 10.3.2 | Error | Như trên | Anh Nam mở hộp đề nghị của mình | Có câu cảnh báo không tự duyệt (như VC-08); chỉ có nút Rút |
| 10.3.3 | Alt | Như trên | Chị Lan Từ chối kèm lý do | Đề nghị Bị từ chối; câu B11.19 (PRD-C); checklist các dòng về Thiếu; giá trị không áp dụng |
| 10.3.4 | Alt | Như trên | Anh Nam Rút kèm lý do | Đề nghị Đã rút; checklist các dòng về Thiếu |
| 10.3.5 | Alt | Đề nghị gộp Chờ duyệt | Chị Lan Trả lại kèm lý do 20 ký tự | Đề nghị Bị trả lại; câu B11.19 (PRD-C) |
| 10.3.5b | Alt | Đề nghị gộp Bị trả lại | Anh Nam mở hộp, bấm Mở lại để sửa | Nội dung đề nghị về giỏ của Cafe Demo, mở trang tenant (PRD-B) |
| 10.3.5c | Alt | Như trên, đã sửa trong giỏ | Anh Nam gửi lại | Cùng đề nghị về Chờ duyệt; lịch sử thêm "Gửi lại" |
| 10.3.6 | Error | Đề nghị gộp đang Chờ duyệt; chưa có PRD-B (nút Sửa mở hộp gửi thẳng) | Anh Nam bấm Sửa ở khối Deeplink | Không mở hộp sửa; câu B11.10 kèm liên kết Xem đề nghị |
| 10.3.6b | Error | Như trên | Anh Nam đổi Kiểu danh tính | Như 10.3.6 |
| 10.3.7 | Edge | Đề nghị gộp đang Chờ duyệt; anh Nam đã gửi Ngưng sử dụng | Chị Lan bấm Phê duyệt đề nghị Ngưng sử dụng | Hộp xác nhận Rủi ro cao mở, câu tác động PRD-C B11.8 không có vế huỷ (đề nghị gộp giữ nguyên, quyết định 51), nút Phê duyệt đỏ đặc |
| 10.3.7b | Edge | Hộp xác nhận của 10.3.7 đang mở | Chị Lan bấm Phê duyệt trong hộp xác nhận | Tenant Ngưng sử dụng; đề nghị gộp vẫn Chờ duyệt, chị Lan Phê duyệt tiếp được (giá trị có hiệu lực, tenant vẫn Ngưng sử dụng); không có dòng huỷ (quyết định 51) |
| 10.3.7c | Edge | Shop Demo Mới tạo có đề nghị Kích hoạt Chờ duyệt; anh Nam gửi Ngưng sử dụng; chị Lan Phê duyệt qua hộp xác nhận | Xem hàng chờ và trang Shop Demo | Hộp gửi và hộp duyệt Ngưng có câu B11.11 vế sau; tenant Ngưng sử dụng; đề nghị Kích hoạt Đã huỷ, người thực hiện "Hệ thống"; anh Nam thấy câu B11.11 vế đầu |
| 10.3.10 | Alt | Như 10.3.7 | Chị Lan từ chối đề nghị Ngưng sử dụng | Tenant giữ trạng thái; đề nghị gộp vẫn Chờ duyệt |
| 10.3.8 | Error | Đề nghị gộp Bị trả lại, anh Nam chưa sửa | Anh Nam bấm Kích hoạt | Hộp Kích hoạt mở với câu B11.10 và nút "Xem đề nghị"; nút Gửi tắt. Bấm "Xem đề nghị" mở hộp chi tiết đề nghị Bị trả lại |
| 10.3.9 | Alt | Đề nghị gộp đang Chờ duyệt | Anh Nam sửa ngưỡng chấm điểm IDRS | Vào giỏ được (khi có PRD-B); nút gửi bị chặn theo Quy tắc 9 như mọi cấu hình khác (quyết định 20) |
| 10.3.12 | Error | Tenant đã có đề nghị Ngưng sử dụng Chờ duyệt | Anh Nam bấm Ngưng sử dụng ở đầu trang tenant | Nút không bị tắt; hộp Ngưng sử dụng mở với câu B11.19 và nút "Xem đề nghị"; nút Gửi tắt; không tạo đề nghị mới |
| 10.3.13 | Alt | Hộp xác nhận Rủi ro cao của đề nghị Ngưng sử dụng đang mở (chị Lan đã bấm Phê duyệt) | Chị Lan bấm "Quay lại" | Hộp xác nhận đóng; đề nghị vẫn Chờ duyệt; tenant giữ trạng thái |
| 10.3.14 | Edge | Đề nghị gộp Chờ duyệt quá hạn chờ duyệt | Hệ thống (không ai bấm) | Đề nghị "Đã hết hạn", người thực hiện "Hệ thống"; checklist các dòng về Thiếu; Nhật ký có dòng "Hết hạn" |
| 10.3.15 | Edge | Đề nghị gộp Cafe Demo có deeplink iOS `cafedemo://new`, Chờ duyệt; đề nghị cấu hình của Shop Demo cùng deeplink vừa được Phê duyệt | Chị Lan bấm Phê duyệt đề nghị gộp Cafe Demo | Không áp; đề nghị Bị từ chối, người thực hiện "Hệ thống", lý do "Deeplink cafedemo://new đã thuộc tenant khác."; câu PRD-B B11.34; checklist các dòng về Thiếu |

**B10.4 Kích hoạt**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.4.1 | Happy | Checklist chặng 1 Đạt hết | Anh Nam bấm Kích hoạt | Hộp hiện checklist xanh và toàn bộ cấu hình; gửi được đề nghị Kích hoạt |
| 10.4.2 | Error | Thiếu deeplink | Anh Nam bấm Kích hoạt | Hộp liệt kê "Deeplink ứng dụng: Thiếu" kèm liên kết tới chỗ sửa; câu B11.8; không gửi được |
| 10.4.3 | Edge | Đề nghị Kích hoạt Cafe Demo Chờ duyệt; sau khi gửi, khoá IDRS của Cafe Demo chuyển "không Hợp lệ" (thay đổi ngoài luồng đề nghị) | Chị Lan bấm Phê duyệt | Tenant giữ Mới tạo; đề nghị Bị từ chối, người thực hiện "Hệ thống", lý do "Điều kiện kích hoạt không còn đủ: Khoá công khai hộp IDRS"; câu B11.38 trong hộp |
| 10.4.3b | Edge | Sau 10.4.3 (khoá IDRS không còn Hợp lệ) | Anh Nam (người gửi) mở tab Tổng quan Cafe Demo | Khối Đề nghị đang mở không còn; thông báo câu B11.39; checklist dòng "Khoá công khai hộp IDRS" ở trạng thái "Sai định dạng" |
| 10.4.4 | Error | Hộp Kích hoạt đủ điều kiện, đã nhập lý do; mất kết nối | Anh Nam bấm Gửi | Không có đề nghị; hộp giữ nguyên lý do; câu B11.36 |
| 10.4.5 | Edge | Chị Lan vừa gửi Kích hoạt cho Cafe Demo; anh Nam đang mở hộp Kích hoạt của Cafe Demo từ trước | Anh Nam bấm Gửi | Không tạo đề nghị thứ hai; câu B11.10 với nút "Xem đề nghị" |
| 10.4.6 | Happy | Phở Demo Ngưng sử dụng, đủ 7 điều kiện, không có đề nghị mở | Anh Nam bấm "Kích hoạt lại" ở đầu trang tenant, nhập lý do, bấm Gửi | Hộp tiêu đề B11.43, checklist 7/7 Đạt; tạo đề nghị Kích hoạt (Trạng thái Ngưng sử dụng → Hoạt động); câu B11.43 sau khi gửi; tenant giữ Ngưng sử dụng tới khi được duyệt |
| 10.4.7 | Happy | Sau 10.4.6 | Chị Lan Phê duyệt | Phở Demo về Hoạt động; đầu trang có nút Ngưng sử dụng, không còn Kích hoạt lại |
| 10.4.8 | Alt | Tenant Mới tạo, Liên kết tài khoản; đủ 7 điều kiện đã có hiệu lực; Mã host trống | Anh Nam bấm Kích hoạt | Checklist 7/7 Đạt; dòng "JWKS Host Backend" và "Chính sách tích hợp" Đạt; gửi được (quyết định 47) |

### B11. Câu chữ hiển thị (đã duyệt 02/12/2026)

| # | Màn / tình huống | Câu nguyên văn | Kịch bản |
|---|---|---|---|
| 11.1 | Sau khi tạo, không có cấu hình | "Đã tạo tenant Cafe Demo. Tenant ở trạng thái Mới tạo, còn thiếu 7 điều kiện để kích hoạt." | 10.1.1 |
| 11.2 | Sau khi tạo, có cấu hình | "Đã tạo tenant Cafe Demo. Cấu hình khởi chạy đã gửi duyệt và có hiệu lực sau khi được duyệt." | 10.1.2 |
| 11.3 | Mã trùng | "Mã này trùng với tenant đã có. Gạch nối và gạch dưới được coi là như nhau." | 10.1.4 |
| 11.4 | Thiếu trường bắt buộc | "Nhập lý do nghiệp vụ." | 10.1.5 |
| 11.5 | Deeplink trùng | "Deeplink này đang thuộc tenant khác." | 10.1.6 |
| 11.6 | Mã ECMP không có | "Không tìm thấy mã này trên ECMP. Kiểm tra lại mã." | 10.1.7, 10.1.28, 10.1.41 |
| 11.7 | Mã sai định dạng | "Mã gồm 2–64 ký tự: chữ thường, số, gạch nối." | 10.1.8 |
| 11.8 | Hộp Kích hoạt còn thiếu | "Chưa kích hoạt được. Còn thiếu N điều kiện:" | 10.4.2 |
| 11.8b | Hộp Kích hoạt — lý do | Nhãn "Lý do" · bộ đếm "N/300", bắt buộc | 10.4.1 |
| 11.9 | Tạo được, cấu hình chưa gửi | "Đã tạo tenant. Cấu hình chưa gửi được vì không kết nối được ECMP. Thử gửi lại sau." | 10.1.9 |
| 11.9b | Tạo được, cấu hình chưa gửi (JWKS) | "Đã tạo tenant. Cấu hình chưa gửi được vì không kết nối được địa chỉ JWKS. Thử gửi lại sau." | 10.1.9b |
| 11.10 | Có đề nghị đang mở (nút Sửa; hộp Kích hoạt, kèm nút "Xem đề nghị", nút Gửi tắt) | "Tenant đang có một đề nghị chờ xử lý. Xử lý đề nghị đó trước khi gửi thay đổi mới." · nút "Xem đề nghị" | 10.3.6, 10.3.8 |
| 11.11 | Đề nghị bị huỷ do tenant ngưng sử dụng | "Đề nghị đã bị huỷ vì tenant đã ngưng sử dụng." Hộp gửi Ngưng sử dụng khi có đề nghị Kích hoạt chờ duyệt: "Tenant đang có một đề nghị kích hoạt chờ duyệt. Đề nghị đó sẽ bị huỷ khi đề nghị ngưng sử dụng được duyệt." Đề nghị cấu hình đang mở không được nhắc (quyết định 51) | 10.3.7 |
| 11.12 | Tiêu đề section | "Thông tin tổng quan" · "Khởi chạy Mini App" · "Kết nối kỹ thuật" · "Liên kết & IDRS" | 10.1.10 |
| 11.13 | Thanh đáy | "Tenant sẽ ở trạng thái Mới tạo · Còn thiếu N điều kiện để kích hoạt". Khi N = 0: "Tenant sẽ ở trạng thái Mới tạo · Đã nhập đủ thông tin để gửi kích hoạt sau khi cấu hình được duyệt" · nút "Huỷ", "Tạo tenant" | 10.1.10 |
| 11.14 | Trạng thái section | "Đủ" · "Còn thiếu N điều kiện để kích hoạt" (section 1: "Còn thiếu N mục để tạo") · "N lỗi" · "Chưa nhập" | 10.1.10, 10.1.11, 10.1.6 |
| 11.15 | Nút trong section | "Tiếp tục" | 10.1.10, 10.1.11 |
| 11.16 | Tooltip tiêu đề section | Thông tin tổng quan: "Mã tenant, Tên hiển thị, Lý do nghiệp vụ bắt buộc; Mô tả, Avatar app tuỳ chọn. Đủ phần bắt buộc là tạo được tenant." · Khởi chạy Mini App: "Địa chỉ Mini App cần để kích hoạt; Mô tả ngắn trên Mini App tuỳ chọn." (quyết định 48) · Kết nối kỹ thuật: "Deeplink, khoá ký của Host Backend và mã ECMP để OneID kết nối với app. Cần để kích hoạt." · Liên kết & IDRS: "Khoá hộp IDRS để dò và liên kết tài khoản khách. Chỉ có ở kiểu Liên kết tài khoản. Cần để kích hoạt." | 10.1.16 |
| 11.18 | Câu trên thẻ chọn Kiểu danh tính | Liên kết tài khoản: "Khách giữ tài khoản ở app và liên kết với OneID. Cần thêm: khoá hộp IDRS, mã điều khoản ECMP." · Dùng danh tính OneID: "App dùng thẳng tài khoản OneID, không cần liên kết. Không có phần Liên kết & IDRS." | 10.1.18 |
| 11.19 | Ngưng sử dụng bị chặn (đã có đề nghị Ngưng sử dụng chờ duyệt) — hộp Ngưng sử dụng, dùng chung PRD-E1 B11.7 | "Tenant đã có một đề nghị ngưng sử dụng chờ duyệt. Xem đề nghị đó trước khi gửi đề nghị mới." · nút "Xem đề nghị" · nút Gửi tắt (quyết định 49) | 10.3.12 |
| 11.20 | Câu dùng chung từ PRD-C | Hộp xác nhận Rủi ro cao: PRD-C B11.7, B11.8 · sau Phê duyệt: PRD-C B11.9 · sau Từ chối, Trả lại, Rút: PRD-C B11.19 · nút trong hộp chi tiết: PRD-C B11.16 | 10.3.1, 10.3.3, 10.3.7 |
| 11.21 | Thiếu Mã, Tên khi bấm Tạo | "Nhập mã tenant." · "Nhập tên hiển thị." | 10.1.5 |
| 11.22 | Địa chỉ JWKS sai định dạng | "Địa chỉ phải bắt đầu bằng https:// và có tên miền." (như PRD-B B11.5) | 10.1.6 |
| 11.23 | Khoá IDRS sai định dạng | "Khoá không đúng định dạng: cần JSON có mảng "keys"." | 10.1.25 |
| 11.24 | Dòng dưới tiêu đề trang tạo | "Nhập phần Thông tin tổng quan để tạo tenant. Các mục có nhãn "Cần để kích hoạt" có thể bổ sung sau." | 10.1.18 |
| 11.25 | Cuối section cuối | "Kiểm tra lại các phần rồi bấm Tạo tenant." | 10.1.11 |
| 11.26 | Nhãn khi section đang mở | "Thu gọn" | 10.1.12 |
| 11.27 | Tóm tắt khi section thu | Còn thiếu: "Còn thiếu: <tên mục>, <tên mục>". Có lỗi: "<Tên ô> trùng với tenant khác" · "<Tên ô> sai định dạng" · "<Tên ô> không có trên ECMP" · "Thiếu <Tên ô>", nhiều lỗi nối bằng " · " | 10.1.11, 10.1.15 |
| 11.28 | Ghi chú dưới ô JWKS | "Chính sách tích hợp được tạo tự động khi JWKS được duyệt." | 10.1.22 |
| 11.29 | Ô lưu ý cuối Kết nối kỹ thuật | Tiêu đề "Lưu ý · Không cần để kích hoạt"; mỗi dòng "<Tên> · Do DevOps đặt", "Chưa nạp" | 10.1.26 |
| 11.30 | Gửi lại cấu hình sau lỗi ECMP | "Đã gửi cấu hình. Cấu hình khởi chạy có hiệu lực sau khi được duyệt." | 10.1.9 |
| 11.31 | Đã gửi Kích hoạt | "Đã gửi đề nghị kích hoạt. Tenant chuyển sang Hoạt động sau khi được duyệt." | 10.4.1 |
| 11.32 | Tiêu đề hộp Ngưng sử dụng | "Ngưng sử dụng tenant <tên>" | 10.3.7 |
| 11.33 | Hộp gửi Ngưng sử dụng, câu tác động | "Khi được duyệt, khách không mở được Mini App <tên>." | 10.3.7 |
| 11.34 | Đã gửi Ngưng sử dụng | "Đã gửi đề nghị ngưng sử dụng. Tenant chuyển sang Ngưng sử dụng sau khi được duyệt." | 10.3.7 |
| 11.36 | Thao tác không ghi được | "Chưa lưu được. Kiểm tra kết nối rồi thử lại." | 10.1.19, 10.4.4 |
| 11.37 | Hết phiên đăng nhập | "Phiên đăng nhập đã hết. Anh đăng nhập lại rồi làm lại thao tác." (như PRD-C B11.31) | 10.1.20, 10.1.44 |
| 11.38 | Hộp duyệt Kích hoạt khi điều kiện không còn đủ | "Không kích hoạt được: điều kiện kích hoạt không còn đủ (<tên điều kiện>). Đề nghị đã chuyển sang Bị từ chối." | 10.4.3 |
| 11.39 | Người gửi, Kích hoạt bị hệ thống từ chối | "Đề nghị kích hoạt bị từ chối vì điều kiện không còn đủ: <tên điều kiện>. Bổ sung điều kiện rồi gửi đề nghị kích hoạt mới." | 10.4.3b |
| 11.40 | JWKS không đọc được | "Không đọc được JWKS ở địa chỉ này. Kiểm tra lại địa chỉ." | 10.1.9c, 10.1.23 |
| 11.41 | Kiểm tra JWKS đạt | "Đọc được JWKS." | 10.1.22 |
| 11.42 | Kiểm tra kết nối hộp IDRS không đạt | "Chưa kết nối được hộp IDRS. Vẫn tạo được tenant. Kiểm tra lại trước khi gửi kích hoạt." | 10.1.24 |
| 11.43 | Kích hoạt lại (dùng chung PRD-E1 B11.18) | Nút "Kích hoạt lại" · tiêu đề hộp "Kích hoạt lại tenant <tên>" · nút "Gửi đề nghị kích hoạt" · sau khi gửi: "Đã gửi đề nghị kích hoạt lại. Tenant chuyển sang Hoạt động sau khi được duyệt." (quyết định 46) | 10.4.6 |
| 11.44 | Kiểm tra mã khi ô trống | "Nhập mã touchpoint trước khi kiểm tra." | 10.1.36 |
| 11.45 | Kiểm tra mã thành công | "Đã lấy thông tin từ ECMP. Các trường bên dưới được điền tự động." | 10.1.27 |
| 11.46 | Kiểm tra mã, không kết nối được ECMP hoặc ECMP trả lỗi (4 trường nhập tay / trống) | "Chưa kết nối được ECMP. Thử lại, hoặc nhập tay các trường bên dưới." | 10.1.29 |
| 11.47 | Trường ECMP không trả giá trị | "ECMP chưa có giá trị này cho mã touchpoint." | 10.1.31 |
| 11.48 | ECMP không có điều khoản liên kết | "ECMP chưa có điều khoản liên kết cho mã này. Bổ sung trên ECMP rồi kiểm tra lại." | 10.1.32 |
| 11.51 | Kiểm tra lại, không kết nối được ECMP, 4 trường đang từ ECMP | "Chưa kết nối được ECMP. Đang giữ thông tin của lần kiểm trước." | 10.1.40 |
| 11.52 | Kiểm tra mã, mất kết nối tới portal | "Chưa kiểm tra được. Kiểm tra kết nối rồi thử lại." | 10.1.43 |
| 11.49 | Sửa mã sau khi đã kiểm | "Mã đã đổi. Bấm Kiểm tra mã để lấy lại thông tin." | 10.1.30 |
| 11.50 | Nhãn quanh nút Kiểm tra mã | Nút "Kiểm tra mã" · khi đang kiểm "Đang kiểm…" · tiêu đề nhóm "Thông tin từ ECMP" · nhãn trường "Từ ECMP" · ghi chú ô Mã touchpoint "Bấm Kiểm tra mã để lấy điều khoản và consent từ ECMP. Mã được kiểm lại khi bấm Tạo tenant." · ghi chú nhóm "Tự điền khi kiểm tra mã. Chưa kiểm tra được thì nhập tay." | 10.1.27 |
| 11.35 | Băng huỷ cho người gửi | Câu B11.11 · dòng phụ "<Loại> gửi lúc <thời điểm> · N thay đổi · Trạng thái: Đã huỷ" · nút "Đã hiểu" | 10.3.7 |

Câu 11.6: nguyên văn hiện tại trên portal [ĐỐI CHIẾU]. Câu 11.3 nói gạch nối và gạch dưới như nhau vì mã cũ có thể có gạch dưới (B6.2); mã mới chỉ nhận gạch nối (11.7).

Câu chữ đã duyệt 02/12/2026 (rà câu chữ chung A, B, C, E1; `04-ui-ux/2026-12-02_ra-cau-chu_ket-qua.md`), B11.9b, B11.36–B11.42 thêm 03/12: rà câu chữ đợt 2 (`04-ui-ux/2026-12-03_ra-cau-chu_ket-qua.md`, Vision theo uỷ quyền POC; chờ anh duyệt ở review cuối). Xưng hô "anh" theo quy ước portal [ĐỐI CHIẾU].

### B12. Từ dùng trong tài liệu

| Từ chuẩn | Nghĩa | Không dùng | GLOSS hiện có |
|---|---|---|---|
| Tenant | Một app tích hợp OneID quản lý trên OneID Admin | ứng dụng (trong ngữ cảnh cấu hình) | GLOSS-059 [ĐỐI CHIẾU] |
| Đề nghị | Thay đổi chờ người khác duyệt | yêu cầu, request | [ĐỐI CHIẾU] |
| Cấu hình khởi chạy | Đề nghị gộp tạo ra khi tạo tenant có nhập cấu hình | đề nghị onboarding | Chưa có — thuật ngữ mới |
| Mức sẵn sàng | Checklist điều kiện của tenant, gồm 2 chặng | readiness, checklist (trên UI) | [ĐỐI CHIẾU] |
| Kiểu danh tính | Liên kết tài khoản / Dùng danh tính OneID | identity mode | [ĐỐI CHIẾU] |
| Avatar chữ | Ảnh thay thế 2 ký tự khi tenant không có avatar | logo mặc định | [ĐỐI CHIẾU] |

### B13. Persona và dữ liệu mẫu

- **Persona:** người vận hành vai trò Cấu hình hệ thống; người duyệt. Đây là người dùng nội bộ. PERSONA hiện có: [ĐỐI CHIẾU].
- **Dữ liệu mẫu:** như đầu mục B10.

### B14. Industry Lens

- Detected vertical: identity platform — partner / tenant onboarding console
- Detection confidence: medium
- Items surfaced: 2 [industry-standard] / 2 [common] / 0 [niche]
- Region-specific items global-only: none
- Cross-domain tension: yes — giảm số vòng duyệt để onboard nhanh đi ngược mong muốn kiểm soát từng thay đổi cấu hình.

| Hạng mục | Nhãn | Nguồn / đã xác minh chưa |
|---|---|---|
| Maker-checker cho thay đổi cấu hình | [industry-standard] | BR-014 [ĐỐI CHIẾU] |
| Kiểm khoá công khai / JWKS trước khi tin | [industry-standard] | `unverified-current-source` |
| Checklist sẵn sàng khi onboard tenant | [common] | `unverified-current-source` |
| Gộp thay đổi thành một bộ để duyệt | [common] | `unverified-current-source` |

### B15. Rủi ro, Open Risks, Câu hỏi mở

**B15.1 Rủi ro**

| # | Rủi ro | Tác động | Mức | Biện pháp | Trạng thái |
|---|---|---|---|---|---|
| 1 | Backend không đổi được luật kiểm theo Kiểu danh tính trong phạm vi sprint | Quy tắc 4 không thực hiện được | Cao | Tách Must 6 thành hạng mục riêng; giữ 7 điều kiện chung nếu chưa đổi được | Mở |
| 2 | Bỏ avatar ở chặng 2 làm danh mục Mini App phía khách có nhiều avatar chữ | Trải nghiệm khách | TB | Xác nhận với Product / chủ danh mục | Mở |
| 3 | Đề nghị gộp lớn, một ô sai làm cả đề nghị bị từ chối | Thêm vòng | TB | Kiểm định dạng và kiểm ngoài (ECMP, deeplink) ngay trên form trước khi tạo | Mở |
| 4 | ECMP không có API tra theo touchpoint, hoặc một touchpoint có nhiều điều khoản liên kết | Quy tắc 13 không làm được hoặc phải thêm bước chọn | TB | Hỏi ECMP ở công ty trước khi viết brief (C1 dòng 17; nhiều điều khoản: C3 câu 6); chưa có API thì giữ nhập tay | Mở |
| 5 | Mã consent lệch với touchpoint: nhập tay khi không kiểm hoặc sau khi sửa mã; lúc Tạo không so 4 trường với touchpoint (Quy tắc 13, chỉ đọc chỉ là tiện ích) | Consent gắn sai mục đích | TB | Người duyệt đề nghị gộp đối chiếu; đề xuất Backlog: lúc Tạo so 4 trường với kết quả ECMP của touchpoint, hoặc hộp đề nghị ghi nguồn "Từ ECMP" / "Nhập tay". Anh chấp nhận ở phase 1 (12/12/2026, quyết định 55); bước so vào Product Backlog (B5) | Đã chấp nhận |

**B15.2 Open Risks (chưa có số)**

| # | Cái gì còn thiếu | Vì sao quan trọng | Ai xác nhận | Trạng thái |
|---|---|---|---|---|
| 1 | Baseline 4 KPI ở B3 | Test, đánh giá | PO OneID lấy số nền từ hàng chờ và Nhật ký (tenant tạo 3 tháng trước revamp) trước khi chốt brief ở công ty; không có dữ liệu thì đo 1 tháng sau phát hành | Mở |
| 2 | Timeout kiểm ECMP, JWKS; timeout của Kiểm tra mã ECMP (Quy tắc 13) | Architecture | Tech lead | Mở |
| 3 | Hạn chờ duyệt của đề nghị | Vòng đời | Tech lead | Mở |
| 4 | Baseline tỉ lệ đề nghị Cấu hình khởi chạy bị Trả lại / Từ chối vì sai mã ECMP (B3) | Đo tác dụng nút Kiểm tra mã | PO OneID, lấy từ lý do Trả lại / Từ chối trong hàng chờ | Mở |

**B15.3 Câu hỏi mở**

| # | Câu hỏi | Owner | Tác động | Đích |
|---|---|---|---|---|
| 1 | Đề nghị gộp có nút Trả lại không? | Anh Hải | — | **Đã đóng 27/11:** có |
| 2 | Kiểu "Dùng danh tính OneID" có chặng 2 không? | Anh Hải | — | **Đã đóng 27/11:** không |
| 3 | ECMP hoặc JWKS không phản hồi lúc bấm Tạo? | Anh Hải | — | **Đã đóng 27/11:** vẫn tạo tenant, giữ cấu hình để gửi lại |
| 4 | Kiểm tra JWKS lỗi: chặn gửi hay chỉ cảnh báo (như kiểm kết nối hộp IDRS)? | Kỹ thuật | TB | Hoãn tới khi viết brief |
| 5 | Cần lưu nháp trang tạo không (Could 10)? | Anh Hải | Thấp | Hoãn |
| 6 | Đổi Kiểu danh tính khi đề nghị gộp đang chờ? | Anh Hải | — | **Đã đóng 27/11:** chặn, theo Quy tắc 9 |
| 7 | Ngưng sử dụng có được gửi khi tenant đang có đề nghị mở không? | Anh Hải | — | **Đã đóng 27/11:** luôn gửi được |
| 8 | Đề nghị Bị trả lại có tính là "đang mở" không? | Anh Hải | — | **Đã đóng 27/11:** có |
| 9 | Loại đề nghị nào tính vào giới hạn? | Anh Hải | — | **Đã đóng 27/11:** cấu hình tenant (gồm cả chấm điểm IDRS và form thu thập, theo quyết định 20) và Kích hoạt; không tính nội dung Mini App |
| 10 | Cấu hình chưa gửi được (Quy tắc 3, ngoại lệ 2) được giữ ở đâu, bao lâu? | Kỹ thuật | TB | Hoãn tới khi viết brief |
| 11 | Khi Ngưng sử dụng được duyệt, đề nghị đang mở xử lý thế nào? | Anh Hải | — | **Đã đóng 27/11:** tự huỷ |
| 12 | Đề nghị Kích hoạt có nút Trả lại không? | Anh Hải | — | **Đã đóng 27/11:** không; chỉ Phê duyệt hoặc Từ chối |
| 13 | Nút Kiểm tra mã có áp cho tab sửa ở trang tenant (PRD-B) không? | Anh Hải | — | **Đã đóng 12/12:** có (quyết định 60; PRD-B quyết định 34) |

### B16. Mã hiện có bị chạm (theo ảnh chụp 27/11 — kiểm lại toàn bộ ở công ty)

| Mã | Thao tác dự kiến | Sửa gì |
|---|---|---|
| US-070 | Sửa | Tạo tenant chuyển từ hộp sang trang riêng; thêm trường cấu hình; đề nghị gộp; nút Kiểm tra mã ECMP tự điền điều khoản và consent (Quy tắc 13) |
| SCREEN-062 | Sửa | Danh sách ứng dụng: nút Tạo tenant mở trang mới |
| SCREEN-063 | Sửa | Trang tenant: checklist ở Tổng quan |
| AC-970 | Sửa | Băng điều kiện kích hoạt được thay bằng checklist |
| US-116, BR-101 | Dẫn chiếu / có thể sửa | Kiểu danh tính quyết định danh sách điều kiện |
| US-113, BR-096 | Sửa | Avatar không còn là điều kiện kích hoạt và nhận liên kết |
| BR-014 | Chỉ dẫn chiếu | Duyệt hai người giữ nguyên |
| BR-052, GLOSS-059 | Chỉ dẫn chiếu | Trạng thái tenant không đổi |
| US-112, FR-058 | Dẫn chiếu | Cùng cơ chế đề nghị cho thông tin ứng dụng và khởi chạy |
| US-018, SCREEN-064, SCREEN-066 | Dẫn chiếu | Trường Kết nối kỹ thuật và IDRS xuất hiện trên trang tạo |
| US-090, US-091, FR-051 | Có thể sửa | Mức sẵn sàng nhận liên kết bỏ avatar; không áp cho kiểu "Dùng danh tính OneID" |
| US-049 | Có thể sửa | Theo dõi, rút đề nghị: thêm giới hạn 1 đề nghị đang mở mỗi tenant |
| BR-052 | Dẫn chiếu | Ngưng sử dụng là ngoại lệ của Quy tắc 9 |

Phạm vi đã đối chiếu pack DRAFT: chưa (Lab không truy cập repo).

## C. Việc phải làm ở công ty

### C1. Cần đối chiếu effective truth

| # | Điều gói đang giả định | Theo ảnh chụp ngày | Kiểm ở đâu | Nếu khác thì ảnh hưởng |
|---|---|---|---|---|
| 1 | Điều kiện kích hoạt hiện là 8 điều kiện cho mọi kiểu, có avatar | 26/11 (tài liệu onboarding) | Repo: AC của US-070 / tenant activation; code luật kiểm | Quy tắc 4, 5 |
| 2 | Mức sẵn sàng nhận liên kết có 6 điều kiện, có avatar | 26/11 | Repo: US-090, US-091, FR-051 | Quy tắc 6 |
| 3 | Mỗi tab gửi đề nghị theo lô riêng (≥ 3 đề nghị cấu hình) | 27/11 (UI QC) | QC; repo SCREEN-064, SCREEN-066 | KPI baseline, B1 |
| 4 | Toàn bộ mã PRD ở B1 và B16 | 27/11 | `docs/product` + proposal APPROVED sprint chưa seal | B16 |
| 5 | Hạn chờ duyệt đề nghị | 27/11 (QC ghi "Còn 7 ngày") | Repo BR liên quan hàng chờ | B6.5 |
| 6 | Câu chữ hiện có cho lỗi ECMP, deeplink trùng, mã trùng | — | AC hiện có | B11 |
| 7 | PERSONA, GLOSS cho người vận hành, "đề nghị", "Mức sẵn sàng" | — | `docs/product` | B12, B13 |
| 8 | Change pack DRAFT đang mở chạm US-070, US-116, FR-051 | — | `docs/sprint-v*/changes/` | B16 |
| 9 | Hiện tại mỗi tenant có thể có nhiều đề nghị đang chờ cùng lúc (mỗi tab một lô) | 27/11 (UI QC) | QC; BR hàng chờ | Quy tắc 9 |
| 10 | "Khoá khẩn tắt" và "cổng liên kết" (2 trong 5 điều kiện chặng 2) được bật tắt ở đâu, bởi ai; có thuộc trang tenant không | 26/11 (tài liệu onboarding) | Repo, tech lead | Quy tắc 6; nguyên mẫu đang để chỉ xem |
| 11 | Tenant Ngưng sử dụng dùng lại được bằng "Kích hoạt lại" (bản gốc có, feedback DS ứng dụng v13 dòng 5, 12); gói chọn dùng lại đề nghị Kích hoạt (quyết định 46). Kiểm đề nghị hiện trạng của Kích hoạt lại là loại nào | 08/12 | Repo BR-052, GLOSS-059; QC | B6.5 |
| 12 | **Không còn áp từ 10/12/2026 (quyết định 50): đề nghị phát hành không tự huỷ.** Ảnh hưởng chéo từ PRD-E2 v1.0 (C1 dòng 7 của PRD-E2): luật tự huỷ (quyết định 15) phủ cả đề nghị phát hành nội dung; hộp Ngưng sử dụng có thể liệt kê hai đề nghị; câu B11.11 vế sau đổi theo PRD-E2 B11.17 | Lab 03/12 | Gói PRD-E2 v1.0 | Quy tắc 9, B11.11 |
| 13 | Duyệt Kích hoạt khi điều kiện không còn đủ: hệ thống chuyển Bị từ chối, người thực hiện "Hệ thống", lý do liệt kê điều kiện hụt (Quy tắc 8) | 27/11 (ghi chú hộp QC) | Repo AC của US-070, QC | Quy tắc 8, B11.38, B11.39 |
| 14 | Kiểm lại luật không trùng deeplink lúc Phê duyệt đề nghị gộp; trùng thì hệ thống chuyển Bị từ chối (Jarvis quyết theo uỷ quyền POC) | — | Repo, QC | Quy tắc 3, 11 |
| 15 | **Ảnh hưởng chéo lên PRD-C v1.2 (J4):** đề nghị cấu hình (gồm Cấu hình khởi chạy) có thêm chuyển Chờ duyệt → Bị từ chối do "Hệ thống" khi lúc Phê duyệt deeplink đã thuộc tenant khác; PRD-C Quy tắc 2 (vòng đời), Quy tắc 1 (thẻ) và Quy tắc 7, 9 cần ghi nhận người thực hiện "Hệ thống" cho Bị từ chối | Lab 03/12 | Gói PRD-C v1.2 | PRD-C Quy tắc 1, 2 |
| 16 | Luật kiểm điều kiện kích hoạt hiện tại có đòi mã host (host_id) không; đăng ký Trust Host Backend có bắt buộc mã host không | 26/11 (tài liệu onboarding: 8 điều kiện, không có mã host) | Code luật kiểm, AC của US-070 | Quy tắc 4, quyết định 47 |
| 17 | ECMP có API tra theo mã touchpoint, trả về điều khoản liên kết và 3 consent (SSO, gộp — app, gộp — OneID); portal được gọi API này lúc người vận hành đang nhập (anh yêu cầu 12/12/2026; anh xác nhận là ngoại lệ phase 1) | — (lời anh 12/12/2026: "hệ thống có thể trả về đủ 4 trường") | Tài liệu tích hợp ECMP, tech lead, đội ECMP | Quy tắc 13, B8, B11.44–11.52; không có API thì bỏ Quy tắc 13 |

### C2. Ký hiệu cần thay bằng định danh thật

Không dùng ký hiệu thay định danh. Dữ liệu mẫu ở B10 (`cafe-demo`, `shop_demo`, anh Nam, chị Lan) là dữ liệu giả, giữ nguyên hoặc đổi theo persona chuẩn.

### C3. Câu hỏi chỉ trả lời được ở công ty

| # | Câu hỏi | Hỏi ai | Chặn gì |
|---|---|---|---|
| 1 | Luật kiểm kích hoạt và Mức sẵn sàng nhận liên kết có đổi theo Kiểu danh tính được không, công sức bao nhiêu? | Tech lead | Must 6 |
| 2 | Đề nghị gộp dùng lại cơ chế đề nghị theo lô được không? | Tech lead | Must 4 |
| 3 | Kiểu "Dùng danh tính OneID" có cần mã điều khoản ECMP cho mục đích nào khác ngoài liên kết không? | ECMP, Legal | Quy tắc 4 |
| 4 | Bỏ avatar ở danh mục Mini App phía khách có ảnh hưởng gì tới chủ danh mục / host app? | Product chủ danh mục | Quy tắc 5 |
| 5 | Portal gọi ECMP lúc nhập qua backend của portal hay thẳng từ trình duyệt; xác thực với ECMP thế nào? | Kiến trúc sư | Quy tắc 13 |
| 6 | Một touchpoint có thể có nhiều điều khoản liên kết hay nhiều consent cùng loại không? Có thì cần bước chọn | Đội ECMP | Quy tắc 13 |

### C4. Bước tiếp theo ở công ty

1. Đối chiếu C1, trả lời C3.
2. Phần A → Discovery summary; quyết định A4 → sổ Quyết định (sau khi anh duyệt).
3. Phần B → solution brief v0.2 trong thư mục Epic ở OneID-phase0, chạy danh sách tự kiểm của mẫu brief.
4. Tiếp bước 4–6 của quy trình công ty.

## Tự kiểm trước khi chốt ở Lab

- [x] Không có URL nội bộ, tên tenant hay app thật, số Jira, email, dữ liệu khách thật
- [x] Không có mã mới hay mã tạm; mã cũ đều ghi "theo ảnh chụp" và có dòng ở C1
- [x] Phần A có vấn đề gốc, ≥ 2 phương án, checklist, phản biện 5 góc, kết luận khả thi
- [x] KPI có công thức, nguồn đo, và ghi rõ đã đo được chưa
- [x] Mỗi tính năng Must có ≥ 1 kịch bản Happy và kịch bản Error cho đầu vào sai
- [x] A5 mô tả đủ những gì nguyên mẫu chứng minh: MVP v2, v3 (tới quyết định 38), v4, v5 (quyết định 39–45, câu chữ đã duyệt; nghiệm thu 02/12/2026)
- [x] Không còn "chờ SA / chờ ECMP" trong kịch bản; chỗ đó nằm ở B15 hoặc C3
- [x] File tự đứng được: không "như đã bàn", sơ đồ mermaid, không nhúng ảnh
- [x] Câu hỏi Chặn bàn giao đã đóng hết (còn số 4, 5, 10 hoãn tới khi viết brief)

## Nguồn

- Feature inventory v1 — Việc cần xử lý & Ứng dụng (UI QC 27/11/2026): `admin-portal-revamp/01-feature-inventory/admin-portal_feature-inventory_v1_viec-can-xu-ly_ung-dung.md`
- Enhancement — Tạo mới tenant & gom tab trang tenant v1 (27/11/2026): `admin-portal-revamp/02-enhancement/tao-moi-tenant/enhancement_tao-moi-tenant_v1.md`
- Hướng dẫn onboarding tenant OneID (cập nhật 26/11/2026), Notion cá nhân của Lab, trang "Hướng dẫn onboarding tenant OneID" (link không đưa vào gói bàn giao)
- Sổ Quyết định OneID Lab (27/11/2026), Notion cá nhân của Lab (link không đưa vào gói bàn giao)
- Gói đã chốt ở Lab (`99_ban-giao/admin-portal-revamp/`): PRD-B v1.0, PRD-C v1.2 (Quy tắc 1, 2, 5, 7, 9b), PRD-E1 v1.0, PRD-E2 v1.0

## Nhật ký

| Ngày | Phiên bản | Thay đổi |
|---|---|---|
| 12/12/2026 | v0.27 | Anh final check MVP v26 "Đạt, chốt gói" (12/12/2026 19:19, phiếu Jarvis 11): bỏ nhãn Tạm thời ở quyết định 52–59; 55 chấp nhận ở phase 1, bước so 4 trường vào Product Backlog (B5, B15 rủi ro 5); 59 xác nhận ngoại lệ; 60 đổi: áp cả hộp sửa thẻ ECMP ở trang tenant (PRD-B quyết định 34, MVP v27); B15 câu 13 đóng |
| 12/12/2026 | v0.26 | A5 MVP v26 (nghiệm thu Đạt vòng 1, 62/62); front matter nguyen_mau. Bản chốt v1.6 tạo từ nháp này, chờ anh final check |
| 12/12/2026 | v0.25 | Happy Hogan vòng 2 ĐẠT CÓ ĐIỀU KIỆN 100/100 (phiếu 08); sửa ghi chú chữ: C1 dòng 17 (B11.44–11.52), B8, B9 nêu B11.51, cột kịch bản B11.6, B11.37, kết quả 10.1.45 nhìn thấy được. Điều kiện D1 (quyết định 55) vào lô final check của anh |
| 12/12/2026 | v0.24 | Sửa theo chấm Happy Hogan vòng 1 (70/100, phiếu 05): Quy tắc 13 bảng kết quả theo tình trạng 4 trường trước khi bấm (L1), luật sửa mã chỉ xoá giá trị từ ECMP (L2), chỉ đọc là tiện ích + B15 rủi ro 5, quyết định 55 cho anh xác nhận riêng (L3), lời anh và phần Jarvis xếp ngoại lệ phase 1 tách rõ (L4: tóm tắt, quyết định 59, B8, C1 dòng 17), mất kết nối, hết phiên, ECMP trả lỗi, bấm Tạo khi đang kiểm (L5; Quy tắc 12; B11.51, 11.52), tách kịch bản và thêm 10.1.29b, 10.1.32b, 10.1.33b–c, 10.1.37–10.1.45 (L6, L7), giá trị cụ thể và bảng ECMP giả ở đầu B10 (L8); dẫn chiếu quyết định 57, 58, B15 rủi ro 4; KPI bảo vệ ở B3, B15.2 dòng 4 |
| 12/12/2026 | v0.23 | Lời anh 12/12/2026 (phiếu Jarvis 01, anh cho đội tự quyết): nút "Kiểm tra mã" cạnh ô Mã touchpoint ECMP, tự điền 4 trường. Quyết định 52–60 (Tạm thời); tóm tắt; A3; Quy tắc 10 (section 3), Quy tắc 13 mới; B5 dòng 15; B8, B9; B10.1.27–10.1.36; B11.44–11.50; B15 rủi ro 4, câu 13; B16 US-070; C1 dòng 17; C3 câu 5, 6 |
| 10/12/2026 | v0.22 | Lời anh 10/12 12:18 (phiếu Jarvis 12): quyết định 51 (Ngưng không huỷ đề nghị cấu hình, chỉ huỷ Kích hoạt); tóm tắt; quyết định 15, 50; Quy tắc 9; B6.5; B10.3.7, 10.3.7b sửa, 10.3.7c thêm; B11.11; A5 MVP v20 (nghiệm thu Đạt vòng 2) |
| 10/12/2026 | v0.21 | Feedback DS ứng dụng v13, Bảng 1 và Bảng 2 câu 1 (lời anh 10/12 11:00, phiếu Jarvis 01): quyết định 46 (Kích hoạt lại, Ngưng không phải trạng thái cuối; B6.5 sơ đồ và bảng), 47 (Mã host không là điều kiện kích hoạt, theo tài liệu onboarding), 48 (tooltip B11.16 ghi rõ bắt buộc, tuỳ chọn), 49 (hộp chặn Ngưng sử dụng có "Xem đề nghị", thay phần thông báo nổi của 44), 50 (không tự huỷ đề nghị phát hành nội dung); Quy tắc 4, 9, 10; B10.3.12, 10.4.6–10.4.8; B11.16, 11.19 sửa, 11.43 thêm; C1 dòng 11, 12, 16; A5 MVP v19 (nghiệm thu Đạt vòng 3) |
| 03/12/2026 | v0.20 | Câu chữ rà câu chữ đợt 2 (`04-ui-ux/2026-12-03_ra-cau-chu_ket-qua.md`, Vision theo uỷ quyền POC; chờ anh duyệt ở review cuối): sửa B11.38, 11.39, 11.42 |
| 03/12/2026 | v0.19 | Chấm vòng 3 (phần đổi J4) ĐẠT 100/100. Ghi chú: A5 thêm 10.1.13c, 10.3.15 chưa chạy trên nguyên mẫu; C1 dòng ảnh hưởng chéo J4 lên PRD-C |
| 03/12/2026 | v0.18 | J4 (Jarvis quyết theo uỷ quyền POC, sau chấm PRD-B lỗi B3): kiểm lại luật không trùng deeplink lúc Phê duyệt đề nghị gộp (Quy tắc 3, 11; kịch bản 10.3.15; C1 dòng 14) |
| 03/12/2026 | v0.17 | Chấm vòng 2 ĐẠT 100/100. Sửa 4 ghi chú: nguồn quyết định 40; tách 10.1.13; 10.4.3b một kết quả; nguồn trạng thái "Chưa nhập" |
| 03/12/2026 | v0.16 | Sửa theo chấm Happy Hogan vòng 1 (72,5/100): đưa ghi chú "Có nút Trả lại" về dưới bảng Đề nghị gộp, ghi rõ Kích hoạt và Ngưng sử dụng không có Trả lại; Quy tắc 8 hành vi khi duyệt Kích hoạt mà điều kiện không còn đủ (B11.38, 11.39); B8 và A3 dẫn Quy tắc 3; nhánh JWKS (B11.9b, 11.40–11.42); sửa B10.4.3; 9 kịch bản mới hoặc tách; B6.4 thêm quyền Gửi cấu hình; nguồn; C1 dòng 13 |
| 03/12/2026 | v0.15 | Vision rà trước theo 5 loại lỗi lặp của Happy Hogan, không đổi quyết định của anh: sơ đồ vòng đời tenant, vòng đời đề nghị Kích hoạt và Ngưng sử dụng; Quy tắc 12 (thao tác không ghi được, bấm trùng, hai người cùng tạo hoặc cùng gửi; B11.36, B11.37); 5 kịch bản mới, tách 10.1.13, 10.3.5, 10.3.7; B15.2 ai lấy số nền; C1 dòng 11, 12; nguồn dẫn bản chốt |
