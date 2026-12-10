---
doc_type: goi-de-xuat-lab
template_version: v0.1 (27/11/2026)
chu_de: "Admin portal revamp — PRD-C Yêu cầu phê duyệt (mã liên quan theo ảnh chụp: SCREEN-044, FR-032, US-049, BR-014)"
phien_ban: v1.11
ngay: 2026-12-10
nguoi_chot: Hoàng Hải
trang_thai: "Đã chốt ở Lab theo lời anh 10/12/2026 16:40 (phiếu Jarvis 22, Bảng 3 feedback DS ứng dụng v13; nháp v0.27), chờ anh final check MVP v21"
anh_chup_nguon: "feedback so sánh MVP v13 với portal QC (ảnh chụp 08/12/2026); feature-inventory v1 (UI QC ngày 27/11/2026); quét QC chỉ đọc 28/11/2026; kiểm QC 02/12/2026 (lát 2); enhancement yêu cầu phê duyệt (bước 1–4 chốt 27–30/11/2026); gói đã chốt ở Lab: PRD-A v1.0, PRD-B v1.0, PRD-D v1.0 (99_ban-giao); TRANG-THAI mục 5 (02/12/2026); rà câu chữ 02/12/2026"
dich_o_cong_ty: "OneID-phase0/<thư mục Epic admin portal>/ → Discovery summary (phần A) + solution brief v0.2 (phần B)"
nguyen_mau: "admin-portal-revamp/04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v21.html (avatar mẫu, nút ⋯ từ 2 mục, số dòng mỗi trang; nghiệm thu Đạt 10/12/2026 vòng 1, chờ anh final check); admin-portal-revamp/04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v20.html (Ngưng sử dụng không huỷ đề nghị cấu hình, chỉ huỷ Kích hoạt; nghiệm thu Đạt 10/12/2026 vòng 2, anh duyệt 10/12/2026 16:15); admin-portal-revamp/04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v18.html (bỏ ô lọc Nhóm cấu hình thay đổi, lọc dừng ở Loại; nghiệm thu Đạt 10/12/2026 vòng 1, anh duyệt 10/12/2026 10:45); 2026-12-09_admin-portal-gop-day-du_mvp_v17.html (bảng 3 feedback v13: tab mặc định Chờ duyệt, sắp xếp mặc định, bỏ bộ lọc Rủi ro, cột Loại bốn chữ, cột Thay đổi, Secret áp ngay; nghiệm thu Đạt 09/12/2026 vòng 1, anh duyệt 09/12/2026 23:30); 2026-12-09_admin-portal-gop-day-du_mvp_v16.html (bảng 2 feedback v13: nhóm theo menu, ô tìm đứng đầu, tô đỏ theo ngày làm việc, bộ nút theo loại, ca gắn Phase sau; nghiệm thu Đạt 09/12/2026, anh duyệt 09/12/2026 16:50); 2026-12-09_admin-portal-gop-day-du_mvp_v15.html (khung danh sách cố định, vùng công cụ gọn; nghiệm thu Đạt 09/12/2026, anh duyệt 09/12/2026 16:01); 2026-12-09_admin-portal-gop-day-du_mvp_v14.html (sửa 9 điểm feedback v13, nghiệm thu Đạt 09/12/2026, anh duyệt 09/12/2026 16:01); 2026-12-02_tenant-phe-duyet-va-ca_mvp_v6.html (lát 2, nghiệm thu Đạt 02/12/2026); 2026-12-01_tenant-va-phe-duyet_mvp_v5.html (bản mới nhất, gồm lát 1; câu chữ đã duyệt, nghiệm thu Đạt 02/12/2026); 2026-11-30_tenant-va-phe-duyet_mvp_v4.html (lát 1, nghiệm thu Đạt 30/11/2026, anh duyệt 01/12/2026); nền: 2026-11-30_vong-doi-tenant_mvp_v3.html"
---

# Gói đề xuất — Yêu cầu phê duyệt (PRD-C)

## 0. Tóm tắt (đọc trong 1 phút)

- **Vấn đề:** người duyệt ra quyết định trên một hàng chờ mà mỗi loại đề nghị lại có nhãn nút, trạng thái, hộp chi tiết và luật lý do riêng. Họ không thấy ngay đang duyệt gì, rủi ro cỡ nào, còn bao lâu. Phê duyệt chỉ cần một cú bấm, kể cả thay đổi rủi ro cao. Hàng chờ chỉ sắp theo ngày gửi nên việc gấp nằm cuối. Đề nghị của ca xung đột lại được duyệt ở chỗ khác, với bộ nút khác.
- **Vấn đề gốc:** đề nghị chưa có một hợp đồng chung: loại → thao tác → trạng thái → hộp chi tiết → luật lý do.
- **Phương án anh chốt (PA1):** một **bảng thẻ loại đề nghị** do gói này giữ. Mỗi PRD tính năng tự quyết dòng của loại mình, nhưng ghi vào bảng này. Một vòng đời, một bộ chữ trạng thái. Một khung hộp chi tiết có khe cho khối đặc thù, kèm nút "Mở trong trang nguồn". Một hàng chờ cho mọi loại, kể cả đề nghị của ca.
- **Chia hai lát:**
  - **Lát 1:** hàng chờ, hộp chung, sắp xếp, lọc, xác nhận Rủi ro cao cho đề nghị tenant và phát hành nội dung.
  - **Từ 09/12 (bảng 3 feedback v13, quyết định 41–49):** phase 1 chỉ cải thiện UI/UX; logic mà bản gốc không có thì không đưa vào, trừ phần anh đã chốt ở bảng 2. Tách duyệt khỏi thi hành nay chỉ còn cho đề nghị của ca, tức là phase sau.
  - **Lát 2:** đề nghị của ca, quyền xem và che dữ liệu khách, tách duyệt khỏi thi hành. Làm cùng PRD-D Ca xung đột (gói PRD-D v1.0, 02/12; gói này v0.7 là bản thêm lát 2): vai trò gửi và duyệt đã thấy trên QC; thêm trạng thái thi hành "Đã thay thế"; che dữ liệu theo trang ca; kiểu Chặn không có thi hành kỹ thuật (quyết định 19–22).
- **KPI chính:** thời gian từ gửi tới quyết định; tỉ lệ đề nghị quá hạn; tỉ lệ đề nghị Rủi ro cao được xử lý trước hạn 24 giờ. Baseline `[CHƯA CÓ]` (sản phẩm mới).
- **Khả thi có điều kiện**, với 3 điều kiện:
  - DPO xác nhận cách che dữ liệu khách trong đề nghị của ca.
  - Backend khai báo được loại đề nghị ở một chỗ.
  - Thi hành tách khỏi duyệt được, và thử lại an toàn.
- **Đối chiếu lớn nhất ở công ty:** BR-014 có cho vai trò duyệt khác vai trò gửi không (đề nghị của ca). Danh sách 20 loại đề nghị hiện có ứng với bảng thẻ ra sao.

**Bảng ảnh hưởng luật dùng chung** (TRANG-THAI mục 5, ảnh chụp 30/11/2026)

| Mục | Với PRD-C | Ghi chú |
|---|---|---|
| S1 Duyệt hai người | Kế thừa | Mở rộng: vai trò duyệt có thể khác vai trò gửi theo thẻ loại (đề nghị của ca) `[ĐỐI CHIẾU]` BR-014 |
| S2 Một đề nghị mở / tenant | Kế thừa | Cột "Tính luật 1 đề nghị mở" trong thẻ loại. Loại dùng chung không có luật này (quyết định 46) |
| S3 Ngưng sử dụng, "Đã huỷ" | Mở rộng | "Đã huỷ" vào bộ chữ trạng thái chung, vào lọc và huy hiệu |
| S4 Bảng loại × thao tác | **Sở hữu** | Thành Quy tắc 1. Các dòng PRD-A, PRD-B đã chốt giữ nguyên |
| S5 Luật lý do | Mở rộng | Một mẫu hộp lý do cho Trả lại, Từ chối, Rút (Quy tắc 6) |
| S8 Khối "Đề nghị đang mở" | Kế thừa | Nút Xem mở hộp chi tiết chung |
| S9 Hộp duyệt | **Sở hữu** | Thành Quy tắc 5. Bảng Trường · Hiện tại · Mới giữ nguyên |
| S10 Nhật ký | Mở rộng | Thêm sự kiện "Thi hành lỗi", "Thử lại thi hành", "Đã áp dụng", "Thay thế" cho loại có thi hành (đề nghị của ca, phase sau; quyết định 43) |
| S12 Hướng thiết kế | Kế thừa | — |
| S6, S7, S11, S13, S14 | Không chạm | — |

## A. Khám phá (ở công ty chuyển thành Discovery summary)

### A1. Vấn đề

- **Ai gặp:** người duyệt (vai trò Cấu hình hệ thống, Quản trị nội dung, Duyệt ca) và người gửi đề nghị.
- **Khi nào:** mỗi lần mở trang Yêu cầu phê duyệt. Đây là trang đầu tiên sau khi đăng nhập. Hàng chờ QC có 857 đề nghị, 20 loại (ảnh chụp 27–28/11/2026).
- **Bằng chứng** (quan sát trên QC 27–28/11/2026):

| # | Quan sát | Hệ quả |
|---|---|---|
| E1 | Cùng một đề nghị: trên dòng "Trả lại / Duyệt", trong hộp "Từ chối / Phê duyệt"; nút Trả lại trên dòng chỉ mở hộp | Người duyệt không chắc nút làm gì |
| E2 | Lọc "Bị trả lại" ra dòng có huy hiệu "Đã từ chối"; nhãn lọc và huy hiệu khác bộ chữ | Không tin được bộ lọc |
| E3 | Hộp mỗi loại một kiểu: phát hành nội dung chỉ có một câu, không có lý do, không có bảng đối chiếu | Duyệt mà không thấy thay đổi gì |
| E4 | Đề nghị gửi hôm qua và hôm nay cùng ghi "Còn 7 ngày" | Không biết đề nghị nào sắp hết hạn |
| E5 | Người gửi hiện bằng mã thô | Không biết ai gửi |
| E6 | Lý do Trả lại và Rút 10–1000 ký tự; Từ chối tối đa 300, không có tối thiểu | Luật khác nhau cho cùng một việc |
| E7 | Phê duyệt áp dụng ngay sau một cú bấm, kể cả đề nghị "Rủi ro cao" | Dễ duyệt nhầm thay đổi đang chạy |
| E8 | Bộ lọc loại thiếu "Nhận liên kết" và "Phát hành nội dung" | Không lọc được |
| E9 | Hàng chờ chỉ sắp theo ngày gửi mới nhất trước; đề nghị Rủi ro cao và hạn gần nhất nằm cuối | Việc gấp bị đẩy xuống |
| E10 | Trang Ca xung đột có ô sắp theo hạn; hàng chờ phê duyệt thì không | Hai hàng chờ cùng mục menu khác luật |
| E11 | Đề nghị của ca không có trong hàng chờ; người duyệt ca phải vào trang ca, lọc tay | Việc chờ duyệt bị phân tán |
| E12 | Đề nghị của ca duyệt trong trang ca bằng "Trả lại / Duyệt và thi hành", không có Từ chối | Bộ thao tác khác hàng chờ chung |
| E13 | Đề nghị Tách chưa ai duyệt đã ghi "Kỹ thuật chưa thi hành" | Trạng thái đề nghị và thi hành bị trộn |

- **Lỗi cũ đã đóng trên Jira, dễ quay lại khi dựng lại giao diện:**
  - Đề nghị bị trả lại không hướng dẫn bước tiếp.
  - Đề nghị Đã rút vẫn ghi "Lý do trả lại".
  - Đề nghị không đổi gì vẫn gửi được.
  - Số chờ duyệt trên menu cập nhật chậm.
  - Huỷ hộp Trả lại không xoá lý do đã gõ.
- **Vấn đề gốc:** đề nghị chưa có một hợp đồng chung quy định loại đề nghị → thao tác được phép → trạng thái → nội dung tối thiểu của hộp chi tiết → luật lý do. Tới nay, từng tính năng tự định nghĩa các thứ này khi build.
- **Chưa có số:** thời gian duyệt, tỉ lệ duyệt nhầm, số đề nghị mỗi ngày trên môi trường thật. Dữ liệu QC phần lớn là dữ liệu thử.

### A2. Phương án

| # | Phương án | Ưu | Nhược | Tham khảo | Chọn / Loại |
|---|---|---|---|---|---|
| 1 | **Thẻ loại tập trung, một hàng chờ**: bảng thẻ loại chung; một vòng đời; khung hộp chi tiết có khe khối đặc thù | Giải đủ 5 thành phần hợp đồng; nút trên dòng và trong hộp cùng nguồn; bộ lọc sinh từ bảng thẻ; khớp hộp duyệt PRD-A, PRD-B đã dựng; thêm loại mới rẻ | Công sức build lần đầu trung bình–cao; ngữ cảnh hẹp hơn duyệt tại trang nguồn | ServiceNow (một bảng phê duyệt cho nhiều loại bản ghi); Okta Identity Governance, SailPoint (loại yêu cầu khai báo tập trung, rủi ro hiện trong hàng chờ) | **Chọn**, kèm nút "Mở trong trang nguồn" mượn từ PA3 |
| 2 | **Khung tối thiểu**: chỉ chuẩn hoá trạng thái, nhãn nút, luật lý do, đầu hộp; thân hộp do từng tính năng tự định | Rẻ nhất lúc làm; khớp nguyên văn quyết định 27/11 cho P-01 | Hộp mỗi loại một kiểu dễ quay lại (E3); không có chỗ duy nhất biết loại nào rủi ro cao | Jira Service Management (phê duyệt theo quy trình từng dự án) | Loại: để lại đúng kẽ hở gây E3 |
| 3 | **Duyệt tại nơi phát sinh**: hàng chờ chỉ điều hướng; duyệt trong trang tenant, trang nội dung, trang ca | Ngữ cảnh đầy đủ nhất | Ít nhất ba nơi duyệt, dễ lệch lại; không duyệt nhanh được; phải sửa hộp duyệt PRD-A, PRD-B | GitHub pull request (duyệt cạnh toàn bộ thay đổi) | Loại: phân tán nơi duyệt; giữ lại ý "mở trang nguồn" |

Tham khảo sản phẩm tương tự theo hiểu biết chung, chưa tra lại tài liệu hiện hành.

### A3. Checklist và phản biện

**Checklist**

| Mục | Kết quả | Ghi chú |
|---|---|---|
| Dữ liệu cá nhân | Có điều kiện | Đề nghị cấu hình và nội dung không có dữ liệu khách. Đề nghị của ca có mã OneID, số điện thoại, số căn cước. Cách giảm (quyết định 10): dòng đề nghị của ca chỉ hiện với vai trò Xử lý ca, Duyệt ca; trong hộp che một phần số điện thoại và căn cước; mỗi lần mở hộp ghi nhật ký truy cập. DPO xác nhận |
| Consent ở đâu, theo mục đích nào | Đạt | Không đổi consent; chỉ đổi nơi và cách duyệt |
| Khách rút lại thế nào | Không áp dụng | — |
| Chuyển giữa các pháp nhân | Đạt | Dữ liệu khách không ra ngoài OneID; người duyệt là nhân sự vận hành OneID |
| Phụ thuộc hệ thống và khi lỗi | Có điều kiện | Thi hành đề nghị của ca gọi OneID Core / IDRS. Lỗi thì vào "Thi hành lỗi", có "Thử lại thi hành". Thử lại không được làm hai lần cùng một thao tác `[ĐỐI CHIẾU]`. Đề nghị cấu hình giữ cách kiểm ECMP, JWKS như PRD-A, PRD-B |
| Lộ việc khách có tài khoản ở app khác (nguyên tắc số 5 của BRD) | Có điều kiện | Dòng đề nghị của ca trên hàng chờ không hiện tên app của khách. Chi tiết tài khoản chỉ có trong hộp, chỉ với vai trò được phép |
| KPI chính, guardrail, cách đo | Đạt (chưa đo được) | B3 |

**Phản biện 5 góc** (PA1)

| Góc | Rủi ro | Cách giảm / kiểm chứng rẻ nhất |
|---|---|---|
| Người vận hành | Bước xác nhận làm chậm người duyệt nhiều đề nghị; hộp chung có thể thiếu bối cảnh | Xác nhận chỉ cho loại Rủi ro cao, một bước, không gõ lại (quyết định 12); nút "Mở trong trang nguồn". Kiểm bằng nguyên mẫu với 1–2 người vận hành |
| Kỹ thuật | Loại đề nghị có thể đang viết riêng trong code; tách duyệt và thi hành cần trạng thái mới và tác vụ chạy nền | Hỏi tech lead nơi khai báo loại đề nghị; `[ĐỐI CHIẾU]` FR-032, US-049 |
| Pháp lý | Dữ liệu cá nhân của ca hiện trên màn dùng chung | Quyền xem theo vai trò, che dữ liệu, nhật ký truy cập. Hỏi DPO theo Luật 91/2025/QH15 và NĐ 356/2025/NĐ-CP (chỉ nêu câu hỏi) |
| Vận hành | Một hàng chờ cho nhiều vai trò dễ nhiễu; chỉ sắp theo hạn có thể đẩy việc rủi ro thấp lên trước | Tab Chờ duyệt chỉ hiện việc mình duyệt được (quyết định 10); sắp Rủi ro cao trước rồi tới hạn (quyết định 7) |
| Chi phí, thời gian | Đề nghị của ca kéo theo phần thi hành, trong khi Ca xung đột làm sau | Chia hai lát (quyết định 11); hợp đồng khai báo đủ loại của ca từ lát 1 |

**Kết luận khả thi:** Khả thi có điều kiện. Điều kiện: (1) DPO xác nhận cách che và quyền xem dữ liệu khách của đề nghị ca; (2) backend khai báo được loại đề nghị tập trung, hoặc chấp nhận bảng thẻ ở mức tài liệu và code dùng chung; (3) tách duyệt và thi hành làm được, thử lại không làm hai lần.

### A4. Quyết định đã chốt ở Lab

| # | Ngày | Quyết định | Lý do |
|---|---|---|---|
| 1 | 27/11/2026 | Vấn đề gốc là thiếu hợp đồng chung cho đề nghị | Anh Hải xác nhận |
| 2 | 27/11/2026 | Đề nghị của ca (vai trò Duyệt ca) đi vào hàng chờ chung (từ 09/12: phase sau, quyết định 40) | Một nơi duyệt cho mục Việc cần xử lý |
| 3 | 27/11/2026 | Baseline KPI ghi `[CHƯA CÓ]`; KPI đo từ khi phát hành | Sản phẩm mới |
| 4 | 27/11/2026 | Yêu cầu phê duyệt và Ca xung đột làm ở hai thread, hai file | Mỗi thread một chủ đề |
| 5 | 30/11/2026 | Chọn PA1, kèm nút "Mở trong trang nguồn" mượn từ PA3 | Giải đủ hợp đồng; khớp hộp duyệt PRD-A, PRD-B |
| 6 | 30/11/2026 | Đề nghị của ca có Từ chối như mọi loại. Tách "Duyệt và thi hành": người duyệt bấm Phê duyệt, hệ thống tự thi hành; trạng thái thi hành riêng: Đang thi hành · Đã áp dụng · Thi hành lỗi; lỗi thì có "Thử lại thi hành" | Gỡ việc trộn trạng thái (E12, E13) |
| 7 | 30/11/2026 | Sắp xếp hàng chờ vào phạm vi: tab Chờ duyệt mặc định Rủi ro cao trước, rồi hạn gần nhất; có ô chọn cách sắp | E9, E10 |
| 8 | 30/11/2026 | Mỗi PRD tính năng tự quyết dòng của loại đề nghị mình, nhưng ghi vào bảng thẻ loại chung do PRD-C giữ | Cách hiểu quyết định 27/11 cho P-01 |
| 9 | 30/11/2026 | PA1 Khả thi có điều kiện; sang bước viết gói | Anh Hải chốt |
| 10 | 30/11/2026 | Tab Chờ duyệt mặc định chỉ hiện đề nghị người đăng nhập có quyền duyệt. Đề nghị của ca chỉ hiện với Xử lý ca và Duyệt ca; trong hộp, số điện thoại và căn cước che một phần; mỗi lần mở hộp ghi nhật ký truy cập | Điều kiện dữ liệu cá nhân |
| 11 | 30/11/2026 | (Từ 09/12: lát 2 phần của ca là phase sau, quyết định 40.) Chia hai lát: lát 1 đề nghị tenant và phát hành nội dung; lát 2 đề nghị của ca và thi hành. Hợp đồng khai báo đủ loại của ca từ lát 1. Nguyên mẫu lát 2 làm cùng Ca xung đột | Hợp ưu tiên 30/11 |
| 12 | 30/11/2026 | Phê duyệt đề nghị Rủi ro cao: hộp xác nhận một bước có câu tóm tắt tác động, không bắt gõ lại | Giải E7, không làm chậm loại thường |
| 13 | 30/11/2026 | "Thử lại thi hành": người có vai trò Duyệt ca bấm được, không cần đúng người đã duyệt | Tránh đề nghị kẹt khi người duyệt vắng |
| 14 | 30/11/2026 | Tab Chờ duyệt: "Phê duyệt" và "Từ chối" nằm ngay trên dòng; "Trả lại" chỉ có trong hộp chi tiết, với loại thẻ cho phép. Phê duyệt trên dòng với đề nghị Rủi ro cao vẫn qua hộp xác nhận; Từ chối trên dòng vẫn qua hộp lý do | Anh Hải ưu tiên tốc độ duyệt. Hai lớp chặn giữ lại cho việc rủi ro |
| 15 | 30/11/2026 | Rủi ro cao: Ngưng sử dụng, Tách, Gộp. Thường: Rút số, Chặn, Gỡ chặn | Anh Hải chốt theo đề xuất. Ngưng sử dụng thêm hộp xác nhận so với PRD-A |
| 16 | 30/11/2026 | "Mở trong trang nguồn" mở tab trình duyệt mới; hàng chờ và hộp giữ nguyên | Anh Hải chốt theo đề xuất |
| 17 | 01/12/2026 | Cột "Quy mô" ghi "N thay đổi" cho mọi loại có bảng thay đổi theo trường (Cấu hình khởi chạy, Đề nghị cấu hình, Thông số hệ thống); Kích hoạt, Ngưng sử dụng, Phát hành nội dung để trống | Phê duyệt nằm trên dòng, người duyệt cần biết quy mô trước khi bấm. Anh Hải chốt theo đề xuất sau nghiệm thu MVP v4 |
| 18 | 02/12/2026 | Câu chữ B11 chốt theo đợt rà câu chữ chung (B11.5, 11.8, 11.10, 11.13, 11.15, 11.21 sửa; thêm 11.22–11.29 từ câu nguyên mẫu v4 tự đặt). Bộ lọc "Nhóm cấu hình bị đổi" đổi tên thành "Nhóm cấu hình thay đổi". Lịch sử đề nghị ghi "Gửi đề nghị" thay "Gửi". Câu tác động Ngưng sử dụng không đếm số đề nghị (mỗi tenant tối đa 1 đề nghị cấu hình hoặc Kích hoạt đang mở) | Anh Hải giao rà câu chữ 02/12 |
| 19 | 02/12/2026 | Đề nghị của ca: người gửi là Xử lý ca đang phụ trách ca; người duyệt là Duyệt ca, khác người gửi. Vai trò Duyệt ca không gửi đề nghị của ca | Đã thấy trên QC 02/12 (đăng nhập giả lập từng vai trò). BR-014 vẫn đối chiếu ở công ty (C1 mục 1) |
| 20 | 02/12/2026 | Trạng thái thi hành thêm "Đã thay thế": đề nghị Đã duyệt · Thi hành lỗi bị thay bằng đề nghị khác của cùng ca. Không Thử lại được nữa. Bộ chữ trạng thái đề nghị (7 chữ) không đổi | PRD-D quyết định 4. Đặt ở lớp thi hành để không đổi vòng đời chung |
| 21 | 02/12/2026 | Che dữ liệu trong hộp đề nghị của ca theo trang ca: tên che bớt; SĐT giữ 2 số đầu và 2 số cuối; căn cước giữ 4 số cuối (thay "3 số cuối"). Khối tóm tắt ca chỉ hiện app liên quan tới xung đột; không có "Xem mọi ứng dụng" trong hộp | QC 02/12; PRD-D quyết định 6 |
| 22 | 02/12/2026 | Cột "Thi hành" của thẻ ca theo kiểu: Tách, Gộp có thi hành; Chặn không có (hiệu lực khi Phê duyệt); Rút số, Gỡ chặn `[ĐỐI CHIẾU]`. Phê duyệt kiểu không có thi hành dùng câu "Đã phê duyệt. Thay đổi đã có hiệu lực." | QC 02/12 (ca Chặn đóng ngay khi duyệt, không chuyển kỹ thuật) |

| 23 | 09/12/2026 | Câu danh sách trống tách theo tình huống, không xưng "anh": Chờ duyệt trống (B11.2), Của tôi trống, Tất cả trống, trống do lọc hoặc tìm (B11.20). Trống do lọc có nút "Xoá bộ lọc" đưa mọi ô lọc và ô tìm về mặc định | Feedback MVP v13 dòng 14: một câu chung làm người duyệt tưởng hết việc khi chỉ đang lọc. Anh giao sửa 09/12 |
| 24 | 09/12/2026 | Câu B11.5 chỉ hiện khi đề nghị đang Chờ duyệt. Đề nghị đã đóng (Đã duyệt, Bị từ chối, Đã rút, Đã hết hạn, Đã huỷ) không có câu này; Bị trả lại dùng B11.10 | Feedback dòng 22: câu "Người khác có quyền duyệt sẽ xử lý" sai với đề nghị đã đóng |
| 25 | 09/12/2026 | Một kiểu ngày giờ cho cả portal: "dd/mm/yyyy HH:mm" (ngày trước giờ), chỉ ngày thì "dd/mm/yyyy". Áp mọi màn, kể cả tooltip Hạn (B11.4) | Feedback dòng 20: nguyên mẫu lẫn giờ trước ngày và ngày trước giờ; bản cũ dùng ngày trước giờ |
| 26 | 09/12/2026 | Ô "Gửi từ ngày", "Đến ngày" luôn hiện và nhận "dd/mm/yyyy", không theo ngôn ngữ của máy; gõ tay hoặc chọn trên lịch | Feedback dòng 6: ô ngày của trình duyệt đổi sang mm/dd/yyyy trên máy cài tiếng Anh |
| 27 | 09/12/2026 | Tab Của tôi không có cột Người gửi. Tab Tất cả ghi "(bạn)" sau tên người gửi ở đề nghị của chính mình | Feedback dòng 12, 13 |
| 28 | 09/12/2026 | Tab mở sẵn: người có vai trò duyệt → Chờ duyệt; người gửi được đề nghị nhưng không duyệt → Của tôi; vai trò Chỉ đọc → Tất cả | Feedback dòng 10: Chỉ đọc không gửi được nên tab Của tôi luôn trống |
| 29 | 09/12/2026 | Sắp xếp "Ưu tiên (rủi ro, hạn)" ở mọi tab: đề nghị Chờ duyệt lên trước đề nghị ở trạng thái khác; trong mỗi phần: Rủi ro cao trước, rồi hạn gần nhất, rồi mới nhất | Feedback dòng 9: ở tab Tất cả, đề nghị Rủi ro cao đã đóng đứng trên đề nghị thường đang chờ |

Quyết định 23–29: Vision quyết theo lời anh 09/12/2026 14:17 (phiếu Jarvis 01): "Anh trao quyền cho em quyết định hoàn thành các đề xuất ở bảng này"; anh duyệt 09/12/2026 16:01 ("Đạt, đóng việc"). Chi tiết Vision đề xuất, Jarvis chốt 09/12/2026 theo quyền anh trao:
- Bị trả lại không hiện B11.5 (đã có B11.10).
- "Đang chờ" trong sắp Ưu tiên chỉ là Chờ duyệt.
- Câu ô ngày sai kiểu B11.35.
- Ghi "[tên] (bạn)", không ghi "Bạn" thay tên.
- Ô ngày dd/mm/yyyy áp cả Nhật ký hệ thống và Đối soát IDRS.
- Không làm bản chốt mới cho các gói khác chỉ để đổi kiểu ngày giờ; rà ở công ty (C1 dòng 14).

| # | Ngày | Quyết định | Lý do |
|---|---|---|---|
| 30 | 09/12/2026 | **Khung màn danh sách cho cả portal.** Màn có công cụ lọc, tìm hoặc tab lọc ở trên và danh sách ở dưới: vùng tiêu đề trang, tab và công cụ cố định; chỉ danh sách cuộn; hàng tiêu đề cột dính trên đầu danh sách; phân trang dính đáy vùng danh sách | Lời anh 09/12/2026 15:18 khi final check MVP v14 (phiếu Jarvis 05): "anh chỉ muốn danh sách item scroll và view chứa các công cụ filter, search phải giữ cố định" |
| 31 | 09/12/2026 | **Vùng công cụ gọn.** Ba tab Chờ duyệt · Của tôi · Tất cả gộp thành một nút chọn một (segmented) đặt cùng hàng với tiêu đề trang. Nhãn bộ lọc đặt trong ô ("Nhóm: Tất cả"), không đặt trên ô. Hai ô ngày gộp thành một ô "Ngày gửi" mở khung chọn có "Gửi từ ngày", "Đến ngày". Ô tìm, các ô lọc, ô Sắp xếp chung một hàng; màn hẹp mới xuống hàng thứ hai | Lời anh cùng lúc: "gộp tab Chờ duyệt, của tôi, tất cả vào thành 1 filter, hoặc 1 dạng toogle gì đó để giảm bớt độ cao của view container" |

Quyết định 30–31: Vision quyết theo lời anh 09/12/2026 15:18 (phiếu Jarvis 05; anh trao quyền cho Jarvis quyết để hoàn thành); anh duyệt 09/12/2026 16:01 ("Đạt, đóng việc"). Chi tiết Vision đề xuất, Jarvis chốt 09/12/2026 theo quyền anh trao:
- Ba tab thành nút chọn một cùng hàng tiêu đề, không làm ô thả xuống "Phạm vi".
- Nhãn bộ lọc nằm trong ô; chữ nhãn giữ B11.23.
- Hai ô ngày gộp thành ô "Ngày gửi" (B11.37).
- Tab của trang mà mỗi tab là một nội dung khác giữ dạng tab, thấp, nằm trong vùng cố định; chỉ tab lọc cùng một danh sách đổi sang nút chọn một.
- "Màn danh sách" gồm mọi màn có ô lọc, ô tìm hoặc tab lọc trên một danh sách, kể cả tab Lịch sử của trang cấu hình; không gồm bảng cấu hình không có lọc.
- Phân trang dính đáy vùng danh sách.
- Chỉ ghi ở gói này; gói khác rà ở công ty (C1 dòng 15).

| # | Ngày | Quyết định | Lý do |
|---|---|---|---|
| 32 | 09/12/2026 | **Danh sách loại Rủi ro cao giữ như hiện có** (cột Rủi ro của bảng thẻ, Quy tắc 1): luôn Cao với Ngưng sử dụng, Purpose và đồng ý, Secret client AuthOM, Tách, Gộp; Cao theo nội dung với Cấu hình khởi chạy và Đề nghị cấu hình (dòng chấm điểm IDRS), nội dung Mini App (chữ ở màn đồng ý chia sẻ dữ liệu, điều khoản), màn giới thiệu host app (đoạn về chia sẻ dữ liệu, lần phát hành đầu), Đăng nhập và phiên, Thông số hệ thống (dòng nới lỏng, đầu số). Không thêm, không bớt | Feedback MVP v13 dòng 25. Lời anh 09/12/2026 (bảng 2 điểm 5, phiếu Jarvis 13): "Chốt theo danh sách hiện có" |
| 33 | 09/12/2026 | **Từ chối, Phê duyệt, Trả lại là ba thao tác khác nhau, cùng vào phase 1.** Từ chối đóng hẳn đề nghị. Trả lại để người gửi sửa rồi gửi lại chính đề nghị đó. Mọi loại có Từ chối và Phê duyệt; Trả lại chỉ có ở loại mà thẻ cho phép. **PRD của từng luồng phải ghi rõ mỗi loại đề nghị của mình có những nút nào** (Phê duyệt, Từ chối, Trả lại) | Feedback dòng 11, 18, 26. Lời anh 09/12/2026 (bảng 2 điểm 6): "Phân biệt rõ: Từ chối, Phê duyệt và Trả lại. Như anh mô tả trong tài liệu. Việc trả lại sẽ hiển thị tuỳ từng case phê duyêt. không phải tất cả. và khi PO làm PRD cho từng luồng thì sẽ cần note rõ từng loại phê duyệt có những button nào" |
| 34 | 09/12/2026 | **Trạng thái "Đã huỷ" vào phase 1** (Quy tắc 2: hệ thống tự huỷ đề nghị đang mở của tenant khi Ngưng sử dụng được duyệt). **Phần đề nghị cấu hình đã thay bởi quyết định 51: chỉ đề nghị Kích hoạt bị huỷ** | Feedback dòng 27. Lời anh 09/12/2026 (bảng 2 điểm 7): "Theo đề xuất của em" |

| 35 | 09/12/2026 | **Nhóm đề nghị dùng đúng tên nhóm trên menu trái:** Ứng dụng (Cấu hình khởi chạy, Đề nghị cấu hình, Kích hoạt, Ngưng sử dụng, ba loại phát hành: nội dung Mini App, màn giới thiệu host app, cấu hình ưu đãi) · Cấu hình dùng chung · Tra cứu & nhật ký (Thông số hệ thống) · Ca xung đột. Bỏ nhóm "Tenant", "Nội dung". Thứ tự trong ô lọc theo thứ tự trên. Áp cho ô lọc Nhóm, cột Nhóm trên dòng, "Nhóm · Loại" ở đầu hộp | Feedback dòng 1. Lời anh (bảng 2 điểm 1): "Đồng ý đổi nhãn nhóm theo menu. Việc hiển thị wording đồng nhất rất quan trọng với team vận hành" |
| 36 | 09/12/2026 | **Thêm hai loại vào bảng thẻ và ô lọc Loại:** Xoay khoá định danh, OneID trên AuthOM, nhóm Cấu hình dùng chung (trên menu, Xoay khoá định danh và Đăng nhập AuthOM nằm ở nhóm này). Gửi, duyệt, nút, rủi ro, hạn ghi "Giữ hiện trạng `[ĐỐI CHIẾU]`", không đặt bộ nút khi chưa có nguồn. Nguyên mẫu không có đề nghị mẫu của hai loại | Feedback dòng 2. Lời anh (bảng 2 điểm 2): "ĐỒng ý bổ sung" |
| 37 | 09/12/2026 | **Bảng thẻ ghi bộ nút ở hai cột:** "Nút trong hộp (người duyệt)" và "Nút trên dòng (tab Chờ duyệt)", mọi loại có nguồn. Ba loại phát hành (nội dung Mini App, host app, ưu đãi) trên dòng chỉ Xem, Từ chối (PRD-E2 J1). Đề nghị của ca giữ Phê duyệt trên dòng như Quy tắc 3 | Cách ghi yêu cầu của quyết định 33 |
| 38 | 09/12/2026 | **Ô tìm đứng đầu thanh công cụ ở mọi màn danh sách**, kể cả khi màn hẹp xuống hai hàng (ô cuối hàng xuống trước). Giữ trần vùng đầu của quyết định 31 | Feedback dòng 8. Lời anh (bảng 2 điểm 3): "Nếu trải nghiệm vẫn đảm bảo thì em có thể đưa lên đầu" |
| 39 | 09/12/2026 | **Hạn tô đỏ theo ngày làm việc:** đỏ khi phần thời gian còn lại rơi vào thứ Hai đến thứ Sáu ≤ 24 giờ (còn 1 ngày làm việc). Chữ vẫn theo lịch thường ("Còn N ngày" / "Còn N giờ"); hạn 7 ngày của thẻ vẫn tính theo lịch. Chưa tính ngày lễ (B15.3). Áp cho hàng chờ, đầu hộp và sổ Ca xung đột | Feedback dòng 19: hạn sáng thứ Hai thì Chủ nhật mới đỏ. Lời anh (phiếu Jarvis 15): "Theo ngày làm việc (còn 1 ngày làm việc thì đỏ)" |

Quyết định 32–34 theo lời anh trong bảng 2 (phiếu Jarvis 13, 15). Quyết định 35–39: anh chọn hướng, chi tiết Vision đề xuất, Jarvis chốt 09/12/2026 theo quyền anh trao (phiếu Vision 16, câu 1, 2, 3, 4, 6, phương án a). Điểm 7: quyết định 34 (Đã huỷ) và 40 (Ca xung đột).

| # | Ngày | Quyết định | Lý do |
|---|---|---|---|
| 40 | 09/12/2026 | **Đề nghị của ca trong hàng chờ chung để phase sau.** Phase 1 duyệt đề nghị của ca ở trang ca như hiện trạng. B5 dòng 15 và phần của ca ở dòng 16 gắn `[scheduled phase sau]`; tách duyệt khỏi thi hành vẫn ở phase 1 vì Secret client AuthOM dùng. Gói PRD-D không làm bản mới ở Lab, ghi C1 dòng 17. Nguyên mẫu giữ ca trong hàng chờ, gắn nhãn "Phase sau" (cạnh nhóm Ca xung đột trên dòng và đầu hộp; ô Nhóm ghi "Ca xung đột · Phase sau"; khối đề nghị trên trang ca). Quyết định 2, 11 nay là hướng của phase sau | Feedback dòng 28. Lời anh (phiếu Jarvis 15): "Giữ, gắn nhãn Phase sau"; (phiếu Jarvis 17, 09/12/2026 16:12): "Ở trang ca như hiện trạng; gói Ca xung đột ghi đối chiếu ở công ty, không làm bản mới" |

| # | Ngày | Quyết định | Lý do |
|---|---|---|---|
| 41 | 09/12/2026 | **Ba tab giữ như bản gốc, mặc định Chờ duyệt cho mọi vai trò.** Tab Chờ duyệt chứa mọi đề nghị Chờ duyệt mà người đăng nhập được xem, kể cả đề nghị của chính mình và đề nghị mình không duyệt được. Những dòng đó chỉ có nút Xem. Thứ tự tab giữ như v16 (Chờ duyệt · Của tôi · Tất cả). Số trên menu vẫn đếm đề nghị mình duyệt được. Thay phần tab của quyết định 10 và quyết định 28 | Bảng 3 điểm 5. Bản gốc có ba tab, tab Chờ duyệt gồm cả đề nghị của mình (feedback dòng 10, 11; inventory VC-01) |
| 42 | 09/12/2026 | **Bỏ bộ lọc Rủi ro ở phase 1.** Huy hiệu Rủi ro cao, hộp xác nhận và danh sách loại Rủi ro cao giữ (quyết định 12, 32) | Bảng 3 điểm 3. Bản gốc không có bộ lọc này (feedback dòng 5) |
| 43 | 09/12/2026 | **Secret client AuthOM không có bước thi hành.** Phê duyệt là áp ngay, như bản gốc. Tách duyệt khỏi thi hành (Quy tắc 11) nay chỉ còn cho đề nghị của ca, nên cả quy tắc sang phase sau. Thay vế "tách duyệt khỏi thi hành vẫn ở phase 1" của quyết định 40 | Bản gốc không có bước thi hành cho loại này (quét QC 3.3) |
| 44 | 09/12/2026 | **Bị trả lại không hết hạn.** Bỏ luật loại dùng chung Bị trả lại hết hạn sau 7 ngày (PRD-F lát 1 quyết định 12). Đề nghị Bị trả lại chờ tới khi người gửi gửi lại hoặc rút. Hạn 7 ngày của Chờ duyệt giữ | Bản gốc không có luật này (quét QC mục 3) |
| 45 | 09/12/2026 | **Sắp xếp giữ ô Sắp xếp và đủ 4 lựa chọn; mọi tab mặc định "Mới nhất trước"** như bản gốc. Thay phần mặc định của quyết định 7, 29; cách xếp của "Ưu tiên (rủi ro, hạn)" giữ | Bảng 3 việc 4 dòng 6. Bản gốc xếp theo ngày gửi, mới nhất trước (quét QC 2.1, feedback dòng 9) |
| 46 | 09/12/2026 | **Bỏ luật 1 đề nghị mở cho loại dùng chung** (mọi loại không gắn tenant: Purpose và đồng ý, Thu thập chung, Danh sách giá trị, Đăng nhập và phiên, Client AuthOM, Secret client AuthOM, Thông số hệ thống). Nút Gửi và nút Xoay secret không bị chặn vì đã có đề nghị mở. Luật 1 đề nghị mở của tenant giữ | Bảng 3 việc 4 dòng 15. Bản gốc không có luật này (quét QC 3.2) |
| 47 | 09/12/2026 | **Cột Loại dùng bốn chữ: Cấu hình · Nội dung · Ưu đãi · Consent** theo bảng 16 loại của anh (bảng dưới Quy tắc 1). Đề nghị của ca giữ tên loại (Tách, Gộp…). Cột "Quy mô" đổi thành "Thay đổi": loại qua giỏ ghi "N thay đổi", loại một thao tác ghi tên thao tác. Đầu hộp ghi "[Loại] · [tên cụ thể]", không ghi Nhóm. Ô Loại đổi theo Nhóm. Thay quyết định 17 và phần đầu hộp của quyết định 35 | Bảng 3 điểm 8: "wording của loại nên viết lại để tránh bị nhiều và trùng lặp với tên đối tượng" |
| 48 | 09/12/2026 | ~~Ô "Nhóm cấu hình thay đổi" hiện khi Loại là Cấu hình, có 19 lựa chọn theo Nhóm.~~ **Đã thay bằng quyết định 50 (10/12/2026): bỏ ô này** | Bảng 3 điểm 1: "em rà lại PRD xem có thể có những nhóm nào thì liệt kê trong dropdown đó" |
| 49 | 09/12/2026 | **Giữ ba logic chặn lỗi:** hai người cùng xử lý thì người sau không ghi được (Quy tắc 9); quyết định không ghi được thì giữ trạng thái và lý do đã gõ (Quy tắc 9b); không gửi được đề nghị không đổi gì (Quy tắc 8). Ba logic này chặn ghi đè và đề nghị rỗng, không đổi điều người dùng thấy | Bảng 3 việc 4 dòng 12, 13, 16 |
| 50 | 10/12/2026 | **Bỏ ô lọc "Nhóm cấu hình thay đổi".** Lọc trên hàng chờ dừng ở Nhóm → Loại. Ô Loại (bốn chữ, đổi theo Nhóm), cột Thay đổi và đầu hộp "[Loại] · [tên cụ thể]" giữ như quyết định 47. Thay quyết định 48 và phần ô lọc này của quyết định 18 | Lời anh 10/12/2026 09:40 (phiếu Jarvis 37): "Ở màn danh sách yêu cầu phê duyệt, em bỏ filter Nhóm cấu hình thay đổi đi. filter đến loại là được rồi". Đúng nguyên tắc chỉ cải thiện UI/UX: bản gốc không có ô này |
| 51 | 10/12/2026 | **Thay phần tự huỷ đề nghị cấu hình của quyết định 34 và Quy tắc 2:** Ngưng sử dụng được duyệt chỉ huỷ đề nghị Kích hoạt đang mở; Cấu hình khởi chạy và đề nghị cấu hình giữ trạng thái, duyệt tiếp được (cột "Tự huỷ khi ngưng" = Không). Trạng thái "Đã huỷ" vẫn có ở phase 1, chỉ cho đề nghị Kích hoạt. Câu B11.8, B11.21 chỉ nhắc đề nghị Kích hoạt | PRD-A quyết định 51. Lời anh 10/12/2026 12:18 (phiếu Jarvis 12): "Giữ Chờ duyệt như nội dung. ... -> Chốt theo phương án này. App đang ngừng sử dụng vẫn có thể thay đổi thông tin để chuẩn bị cho việc kích hoạt lại. context này sẽ có trong thực tế". Đề nghị Kích hoạt vẫn tự huỷ: Jarvis quyết 10/12/2026 (phiếu Jarvis 12; Kích hoạt trái với Ngưng, muốn chạy lại thì dùng Kích hoạt lại) |
| 52 | 10/12/2026 | **Số dòng mỗi trang cho cả portal:** mọi màn danh sách mặc định 10 dòng mỗi trang; riêng Yêu cầu phê duyệt và Ca xung đột mặc định 15. Ô "Số dòng mỗi trang" (nơi đang có) giữ lựa chọn 10 · 15 · 20. Danh sách màn áp dụng ghi ở A5 | Lời anh 10/12/2026 16:40 (phiếu Jarvis 22, feedback dòng 14): "Em để mặc định mỗi page 10 items cho các màn danh sách ở toàn bộ các luồng tính năng riêng với màn danh sách yêu cầu phê duyệt và ca xung đột thì em để mỗi page 15 items" |
| 53 | 10/12/2026 | **Nút ⋯ cho cả portal:** nút ⋯ trên dòng chỉ hiện khi menu có từ 2 mục trở lên. Còn 1 mục (thường chỉ "Xem chi tiết") thì ẩn nút; xem chi tiết bằng bấm tên (liên kết) hoặc bấm vào dòng. Áp cho mọi màn danh sách có nút ⋯; danh sách màn ghi ở A5 | Lời anh 10/12/2026 16:40 (phiếu Jarvis 22, feedback dòng 12): "... Anh nghĩ tool-tip ở button ... chỉ nên có khi có từ 2 menu item trở lên" Cách xem chi tiết khi ẩn nút: Jarvis ghi trong phiếu 22 ("bấm vào dòng/tên app") |

Quyết định 41–49: lời anh 09/12/2026 22:31 (phiếu Jarvis 29): "Chốt toàn bộ theo đề xuất"; nguyên tắc anh nêu ở bảng 3 điểm 3: "mindset chúng là chúng ta chỉ cải thiện UI và UX. những logic business nào ở bản gốc không có thì không nên đưa vào ở phase này". Chi tiết Vision đề xuất ở phiếu Vision 31, Jarvis chốt phương án (a) cả 8 câu ngày 09/12/2026 theo quyền anh trao: nội dung tab Chờ duyệt, thứ tự tab, ô Sắp xếp, Loại của ca, chữ cột Thay đổi, đầu hộp, ô Loại theo Nhóm, ô Nhóm cấu hình thay đổi.

**Jarvis quyết theo uỷ quyền POC của anh** (anh nói 03/12/2026: "những câu hỏi mà em có thông tin có thể tự quyết được thì anh cho phép em quyết"), chờ anh xác nhận:

| # | Điểm | Jarvis quyết | Căn cứ |
|---|---|---|---|
| J3 | Giới hạn Thử lại thi hành | Tối đa 3 lần, rồi nút tắt (Quy tắc 11). Giả định, chưa có nguồn; `[ĐỐI CHIẾU]` đội OneID Core | Chấm Happy Hogan 03/12 lỗi C3; giữ quyết định 13 |

### A5. Nguyên mẫu đã chứng minh gì

**MVP v21** (`2026-12-10_admin-portal-gop-day-du_mvp_v21.html`; dựng tiếp v20; nghiệm thu độc lập Đạt vòng 1, 10/12/2026, biên bản `04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v21_nghiem-thu.md`; chờ anh final check):
- Số dòng mỗi trang (quyết định 52) đã áp: Yêu cầu phê duyệt (cả ba tab) 15; Ca xung đột (sổ ca) 15; Danh sách ứng dụng 10 (ô Số dòng mỗi trang 10 · 15 · 20); Nội dung Mini App (danh sách tenant) 10; Nhật ký hệ thống 10. Màn không phân trang giữ như cũ: danh sách Host app, Thông số hệ thống, các bảng cấu hình.
- Nút ⋯ (quyết định 53): trong nguyên mẫu chỉ Danh sách ứng dụng có nút ⋯; vai Cấu hình hệ thống thấy ⋯ (2 mục) ở mọi dòng, các vai khác không có nút, bấm tên hoặc dòng mở trang tenant. Không màn nào còn menu 1 mục.

**MVP v20** (`2026-12-10_admin-portal-gop-day-du_mvp_v20.html`; dựng tiếp v19; nghiệm thu độc lập Đạt vòng 2, 10/12/2026, biên bản `04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v20_nghiem-thu.md`; anh duyệt 10/12/2026 16:15: "Đạt, đóng việc") chứng minh quyết định Ngưng không huỷ đề nghị cấu hình:
- Quyết định 51: câu tác động Ngưng chỉ có vế "Đề nghị kích hoạt đang chờ của tenant sẽ bị huỷ." khi có đề nghị Kích hoạt; khối đặc thù chỉ liệt kê đề nghị Kích hoạt; "Đã huỷ" chỉ còn gặp ở đề nghị Kích hoạt.

**MVP v18** (`2026-12-10_admin-portal-gop-day-du_mvp_v18.html`, nghiệm thu Đạt 10/12/2026 vòng 1, anh duyệt 10/12/2026 10:45). Theo lời anh 10/12/2026 09:40 (quyết định 50). Đã chứng minh:
- Thanh công cụ hàng chờ chỉ có ô tìm, Nhóm, Loại, Trạng thái, Ngày gửi, Sắp xếp. Chọn Loại = Cấu hình không hiện thêm ô nào, ở mọi vai, tab và Nhóm.
- Lọc Nhóm → Loại = Cấu hình ra đúng tập đề nghị như v17 khi ô cũ để "Tất cả". Ở nhóm Ứng dụng, đề nghị Kích hoạt, Ngưng sử dụng vẫn nhận ra qua cột Thay đổi.
- Xoá bộ lọc đưa Nhóm, Loại, Trạng thái về "Tất cả", giữ tab và ô Sắp xếp. Vùng đầu khi Loại = Cấu hình thấp hơn v17 (78 px so với 118 px).
- Ô Loại theo Nhóm, cột Loại, cột Thay đổi, đầu hộp giữ như v17.

**MVP v17** (`2026-12-09_admin-portal-gop-day-du_mvp_v17.html`, nghiệm thu Đạt 09/12/2026 vòng 1, anh duyệt 09/12/2026 23:30; ô "Nhóm cấu hình thay đổi" đã bỏ ở v18). Theo bảng 3 feedback MVP v13 (quyết định 41–49). Đã chứng minh:
- Mọi vai trò mở hàng chờ đều vào Chờ duyệt, kể cả khi đổi người ngay trên trang. Tab này có cả đề nghị của mình và loại mình không duyệt; những dòng đó chỉ có "Xem". Menu chỉ đếm việc mình duyệt được (chị Lan: 8 dòng, 3 dòng có nút, menu ghi 3). Anh Tú (Chỉ đọc) thấy các đề nghị đang chờ, mọi dòng chỉ "Xem".
- Sắp xếp mặc định "Mới nhất trước" ở cả ba tab, vẫn đủ 4 lựa chọn.
- Thanh công cụ không có ô Rủi ro; huy hiệu và hộp xác nhận Rủi ro cao giữ. Vùng đầu 77 px ở 1440, ở 1366 giảm từ 117 px xuống 77 px vì thanh công cụ về một hàng.
- Cột Loại chỉ có Cấu hình, Nội dung, Ưu đãi, Consent (đề nghị ca giữ tên loại). Cột "Thay đổi" ghi "N thay đổi", "Kích hoạt", "Ngưng sử dụng", "Xoay secret", "Phát hành bản #N". Đầu hộp ghi "[Loại] · [tên cụ thể]", ví dụ "Cấu hình · Secret client AuthOM".
- Ô Loại đổi theo Nhóm. Ô "Nhóm cấu hình thay đổi" chỉ hiện khi Loại là Cấu hình, có 13 / 5 / 1 / 19 lựa chọn theo Nhóm, "Thông tin ứng dụng" đứng đầu.
- Xoay secret: gửi hai đề nghị liền nhau cho cùng connection được; Phê duyệt qua hộp xác nhận là áp ngay, câu "Đã phê duyệt. Thay đổi đã có hiệu lực.", mã rút gọn đổi ngay; không còn chữ thi hành ở loại này.
- Purpose & đồng ý: gửi được khi đã có đề nghị của người khác đang chờ; khối Đề nghị đang mở liệt kê cả hai. Đề nghị Bị trả lại quá 7 ngày vẫn Bị trả lại.

**MVP v16** (`2026-12-09_admin-portal-gop-day-du_mvp_v16.html`, nghiệm thu Đạt 09/12/2026 vòng 2, anh duyệt 09/12/2026 16:50). Theo bảng 2 feedback MVP v13 (quyết định 32–40). Đã chứng minh:
- Ô Nhóm và cột Nhóm dùng tên nhóm trên menu trái: Ứng dụng · Cấu hình dùng chung · Tra cứu & nhật ký · Ca xung đột. Nhóm Ứng dụng gồm bốn loại của tenant và ba loại phát hành.
- Xoay khoá định danh, OneID trên AuthOM có trong ô Loại; chưa có đề nghị nên chọn vào ra B11.20 và "Xoá bộ lọc".
- Ô tìm đứng đầu thanh công cụ ở mọi màn danh sách, cả ở 1366. Vùng đầu Yêu cầu phê duyệt giữ 77 px ở 1440, 117 px ở 1366.
- Hạn tô đỏ theo ngày làm việc: đồng hồ thứ Sáu 04/12/2026 10:00, đề nghị hết hạn 09:00 thứ Hai đỏ dù chữ ghi "Còn 2 ngày"; hết hạn thứ Ba không đỏ. "Còn 23 giờ" vẫn đỏ. Sổ Ca xung đột cùng luật.
- Bộ nút theo bảng thẻ: ba loại phát hành trên dòng chỉ Xem, Từ chối; Kích hoạt, Ngưng sử dụng, Secret client AuthOM không có Trả lại trong hộp.
- Đề nghị của ca chạy đủ như v15, mang nhãn "Phase sau" ở dòng, ô Nhóm ("Ca xung đột · Phase sau"), đầu hộp và khối đề nghị trên trang ca.

**MVP v15** (`2026-12-09_admin-portal-gop-day-du_mvp_v15.html`, nghiệm thu Đạt 09/12/2026, anh duyệt 09/12/2026 16:01). Theo góp ý của anh khi final check v14 (quyết định 30, 31). Đã chứng minh:
- Mọi màn danh sách có vùng đầu cố định (tiêu đề, tab, thanh công cụ). Chỉ vùng danh sách cuộn; ô tiêu đề cột dính ở đỉnh; phân trang dính đáy; trang không còn thanh cuộn chung.
- Yêu cầu phê duyệt:
  - Nút chọn một "Chờ duyệt · Của tôi · Tất cả" đặt cùng hàng tiêu đề.
  - Thanh công cụ một hàng ở 1440: ô tìm · Nhóm · Loại · Trạng thái · Rủi ro · Ngày gửi · Sắp xếp. Nhãn nằm trong ô.
  - Vùng đầu 78 px ở 1440, 118 px ở 1366 (v14: 226). Ở 1366 ô tìm xuống hàng hai.
- Ô "Ngày gửi" gộp hai ô ngày, bấm mở khung "Gửi từ ngày", "Đến ngày"; ô hiện khoảng đã chọn, ví dụ "Ngày gửi: 30/11/2026 – 30/11/2026".
- Màn khác dùng cùng khuôn. Ô ngày gộp ở Nhật ký hệ thống, Đối soát IDRS, Nhật ký thay đổi của tenant mang nhãn "Thời gian". Tab của trang mà mỗi tab là một nội dung khác giữ dạng tab. Khối tóm tắt trang nằm đầu vùng cuộn.
- Khi lọc ra trống có nút "Xoá bộ lọc" ở cả thanh công cụ và dòng trống.

**MVP v14** (`2026-12-09_admin-portal-gop-day-du_mvp_v14.html`, nghiệm thu Đạt 09/12/2026, anh duyệt 09/12/2026 16:01). Sửa 9 điểm feedback MVP v13 theo quyết định 23–29; phần khác giữ như v13. Đã chứng minh:
- Danh sách trống có bốn câu theo tình huống (B11.2, B11.33, B11.34, B11.20). Chỉ câu "trống vì đang lọc" có nút "Xoá bộ lọc"; nút đưa mọi ô lọc về mặc định, giữ tab và cách sắp.
- Tab mở sẵn theo vai: có vai duyệt vào Chờ duyệt (chị Lan, anh Nam); gửi được mà không duyệt vào Của tôi (anh Tuấn); Chỉ đọc vào Tất cả (anh Tú). Đổi người ngay trên trang cũng đặt lại tab.
- Tab Của tôi bỏ cột Người gửi (9 cột). Tab Tất cả ghi "Chị Lan (bạn)" ở đề nghị của mình.
- Sắp xếp "Ưu tiên (rủi ro, hạn)" ở tab Tất cả: 8 đề nghị Chờ duyệt đứng đầu, rồi các trạng thái khác.
- Hộp chi tiết: câu B11.5 chỉ có khi đề nghị của mình đang Chờ duyệt; không có ở Bị trả lại, Bị từ chối, Đã rút, Đã duyệt, Đã hết hạn, Đã huỷ.
- Ô ngày là ô chữ "dd/mm/yyyy" kèm lịch nhỏ, không đổi theo ngôn ngữ máy. Gõ "30112026" tự thành "30/11/2026". Ngày sai ("31/02/2026") viền đỏ, câu B11.35, chưa lọc. Áp cho hàng chờ, Nhật ký hệ thống, Đối soát IDRS.
- Mọi ngày giờ trong nguyên mẫu ghi "dd/mm/yyyy HH:mm".

**MVP v4 lát 1** (`2026-11-30_tenant-va-phe-duyet_mvp_v4.html`, nghiệm thu Đạt 30/11/2026, anh duyệt 01/12/2026). Cột Quy mô theo quyết định 17 đã sửa và nghiệm thu Đạt 01/12/2026. Dữ liệu giả 12 đề nghị, 4 người dùng (2 người duyệt Cấu hình hệ thống, 1 người gửi, 1 Quản trị nội dung).

- **Hàng chờ:**
  - 3 tab Chờ duyệt · Của tôi · Tất cả.
  - Tab Chờ duyệt chỉ gồm đề nghị người đang đăng nhập có quyền duyệt và không do họ gửi. Người không có đề nghị nào chờ thì thấy câu B11.2.
  - Số trên menu bằng số dòng tab Chờ duyệt, giảm ngay sau mỗi quyết định, ẩn khi bằng 0.
  - Cột: Rủi ro cao · Nhóm · Loại · Đối tượng (tên và mã) · Quy mô ("N thay đổi") · Người gửi (tên) · Gửi lúc · Hạn · Trạng thái · Hành động.
  - Dòng ở tab Chờ duyệt có Xem · Từ chối · Phê duyệt, không có Trả lại. Nút Phê duyệt của Ngưng sử dụng đỏ đặc. Tab khác chỉ có Xem.
  - Phê duyệt trên dòng: đề nghị thường áp ngay; Rủi ro cao mở hộp xác nhận. Từ chối trên dòng mở thẳng hộp lý do.
  - Sắp xếp 4 lựa chọn, mặc định Rủi ro cao trước rồi hạn gần nhất; giữ lựa chọn qua phân trang, đổi lọc, đóng hộp.
  - Lọc Nhóm → Loại sinh từ bảng thẻ; Trạng thái 7 mục; Rủi ro; ngày gửi; tìm; "Nhóm cấu hình thay đổi" khi chọn Đề nghị cấu hình.
  - Hạn "Còn N ngày" / "Còn N giờ" (v4: đỏ dưới 24 giờ; từ quyết định 39 đỏ khi còn 1 ngày làm việc), tooltip "Hết hạn HH:mm dd/mm/yyyy" khi rê chuột và khi Tab tới. Dòng đã đóng và dòng Bị trả lại để trống ô Hạn.
  - Lỗi tải: câu B11.14 và nút Thử lại. Phân trang 10 dòng (từ 10/12/2026 mặc định 15 dòng, quyết định 52).
- **Hộp chi tiết khung chung:**
  - Một khung cho mọi loại, cả khi mở từ khối "Đề nghị đang mở" trên trang tenant.
  - Thứ tự: đầu hộp (Nhóm · Loại, đối tượng, "Mở trong trang nguồn", huy hiệu trạng thái và Rủi ro cao, người gửi kèm vai trò, gửi lúc, hết hạn kèm còn lại) → lý do gửi → bảng Trường · Hiện tại · Mới → khối đặc thù → lịch sử đề nghị → chân hộp.
  - Chân hộp theo thẻ và người xem: người duyệt thấy Từ chối · Trả lại · Phê duyệt (Kích hoạt, Ngưng sử dụng không có Trả lại); người gửi thấy Rút, Mở lại để sửa (khi Bị trả lại) và câu B11.5; người khác không có nút quyết định.
  - "Mở trong trang nguồn" mở tab trình duyệt mới; hộp ở tab cũ giữ nguyên.
  - Lịch sử ghi nhãn lý do theo đúng sự kiện; đề nghị Đã rút không còn chữ "trả lại".
- **Hộp xác nhận Rủi ro cao:** tiêu đề B11.7, một câu tác động B11.8, Quay lại · Phê duyệt, không có ô nhập. Áp như nhau ở dòng, hộp, và trang tenant. Ngưng sử dụng nút đỏ đặc; duyệt xong thì đề nghị Kích hoạt đang mở (nếu có) chuyển Đã huỷ, người thực hiện "Hệ thống"; đề nghị cấu hình và phát hành giữ nguyên (quyết định 51).
- **Hộp lý do:** một mẫu cho Trả lại, Từ chối, Rút; bộ đếm "N/1000"; nút tắt dưới 10 ký tự; Quay lại thì xoá lý do.
- **Hai người cùng xử lý:** người bấm sau không ghi được; thấy câu B11.13 và lý do đã gõ trong ô chỉ đọc.
- **Góc người gửi:** dòng Bị trả lại có nhãn "Cần sửa"; hộp có lý do trả lại ở đầu và câu B11.10; "Mở lại để sửa" đưa nội dung về giỏ và mở trang tenant.
- **Bảng thẻ loại** là nguồn duy nhất trong mã: đổi thao tác hoặc rủi ro của một thẻ thì nút dòng, chân hộp, thứ tự và hộp xác nhận đổi theo.

**Kế thừa từ MVP v3** (nghiệm thu Đạt 30/11/2026): bảng thay đổi (hàng nhóm, ô "Chưa có", bỏ hàng nhóm khi trùng tên trừ nhóm Rủi ro cao), hộp duyệt Kích hoạt có checklist chặng 1, tự huỷ đề nghị khi Ngưng sử dụng được duyệt.

- **Câu chữ đã duyệt (02/12/2026):** MVP v5 `2026-12-01_tenant-va-phe-duyet_mvp_v5.html` đã áp toàn bộ câu B11 của gói (biên bản v5 mục 10, Đạt 02/12/2026): mọi câu cũ đã thay, 76 màn dựng sẵn và chạy trọn luồng 60 bước không lỗi.

**MVP v6 lát 2** (`2026-12-02_tenant-phe-duyet-va-ca_mvp_v6.html`, nghiệm thu Đạt 02/12/2026):
- Thẻ ca trong bảng thẻ: Tách, Gộp (Rủi ro cao, có thi hành), Chặn tài khoản ứng dụng (thường, không có thi hành), Rút số, Gỡ chặn (khai báo, chưa có dữ liệu).
- Đề nghị của ca chỉ hiện với Xử lý ca, Duyệt ca: vai trò khác không thấy dòng, nhóm, loại trong bộ lọc, số đếm và tab của họ giữ nguyên như v5. Dòng ghi "Ca xung đột · <kiểu> · ca <mã>", không có app, SĐT, tên khách.
- Hộp chi tiết có khối "Tóm tắt ca": tài khoản che như trang ca (SĐT 2 số đầu, 2 số cuối; căn cước 4 số cuối), chỉ app liên quan, bằng chứng, mã việc. Mỗi lần mở hộp ghi nhật ký truy cập.
- Phê duyệt Tách, Gộp qua hộp xác nhận Rủi ro cao, rồi "Đã phê duyệt. Hệ thống đang thi hành."; Chặn áp ngay. Huy hiệu thi hành cạnh "Đã duyệt": Đang thi hành, Đã áp dụng, Thi hành lỗi (kèm câu B11.15 và "Thử lại thi hành" cho Duyệt ca), Đã thay thế (không còn Thử lại). Lịch sử có "Thi hành lỗi", "Thử lại thi hành", "Đã áp dụng", "Thay thế".
- Trang ca không còn nút duyệt (PRD-D).

**Chưa chứng minh:** bảng 11 tham số IDRS trong hộp (X1); trang nguồn của tenant khác và của nội dung (nguyên mẫu chỉ có trang Cafe Demo).

## B. Nháp gần solution brief (khung v0.2)

### B1. Executive Summary

Gói này đặt một hợp đồng chung cho mọi đề nghị trong OneID Admin Portal và dựng lại hàng chờ Yêu cầu phê duyệt theo hợp đồng đó. Hợp đồng gồm năm phần:
- bảng thẻ loại đề nghị: ai gửi, ai duyệt, thao tác nào, rủi ro, hạn, có thi hành không;
- một vòng đời và một bộ chữ trạng thái;
- một khung hộp chi tiết;
- một mẫu hộp lý do;
- luật sắp xếp và lọc hàng chờ.

Đề nghị của ca xung đột vào cùng hàng chờ, có quyền xem riêng và che dữ liệu khách. Làm hai lát: lát 1 cho đề nghị tenant và phát hành nội dung, lát 2 cho đề nghị của ca và thi hành.

### B2. Problem Statement

- Người duyệt (Cấu hình hệ thống, Quản trị nội dung, Duyệt ca) ra quyết định trên một hàng chờ mà mỗi loại đề nghị có nhãn nút, trạng thái, hộp chi tiết và luật lý do riêng (A1, E1–E3, E6).
- Họ không thấy ngay mình đang duyệt gì, rủi ro cỡ nào, còn bao lâu, ai gửi (E3–E5).
- Phê duyệt một cú bấm, kể cả thay đổi rủi ro cao (E7).
- Hàng chờ không đưa việc gấp lên trước (E9).
- Đề nghị của ca được duyệt ở trang ca với bộ nút khác và trạng thái lẫn với thi hành (E11–E13).
- Hệ quả: duyệt chậm, dễ duyệt nhầm cấu hình đang chạy, không tin được bộ lọc và huy hiệu.
- Tác động có số: `[CHƯA CÓ]`. Sản phẩm mới, chưa có số liệu vận hành thật. QC có 857 đề nghị, 20 loại, nhưng phần lớn là dữ liệu thử.

### B3. Goals & Success Metrics

| KPI | Loại | Công thức | Nguồn | Baseline | Target | Mốc | Người đo | Đã đo được chưa |
|---|---|---|---|---|---|---|---|---|
| Thời gian từ gửi tới quyết định (trung vị, theo nhóm loại) | Chính | Trung vị (lúc Phê duyệt / Trả lại / Từ chối − lúc gửi) | Hàng chờ, Nhật ký | `[CHƯA CÓ]` | `[CHƯA CÓ]` (đặt sau 1 tháng đo) | 1 tháng sau phát hành lát 1 | PO OneID | Chưa |
| Tỉ lệ đề nghị quá hạn | Chính | Đề nghị Đã hết hạn / đề nghị đã đóng trong kỳ | Hàng chờ | `[CHƯA CÓ]` | `[CHƯA CÓ]` | Như trên | PO OneID | Chưa |
| Tỉ lệ đề nghị Rủi ro cao có quyết định trước hạn ≥ 24 giờ | Chính | Đề nghị Rủi ro cao có quyết định khi còn ≥ 24 giờ / đề nghị Rủi ro cao đã đóng | Hàng chờ | `[CHƯA CÓ]` | `[CHƯA CÓ]` | Như trên | PO OneID | Chưa |
| Tỉ lệ thay đổi phải hoàn nguyên trong 7 ngày sau duyệt | Bảo vệ | Đề nghị đảo lại giá trị vừa duyệt trong 7 ngày / đề nghị cấu hình đã duyệt | Nhật ký thay đổi | `[CHƯA CÓ]` | Không tăng so với tháng đầu | Như trên | PO OneID | Chưa |
| Tỉ lệ Thi hành lỗi | Bảo vệ | Đề nghị của ca Thi hành lỗi / đề nghị của ca đã duyệt | Hàng chờ | `[CHƯA CÓ]` | `[CHƯA CÓ]` | 1 tháng sau lát 2 | PO OneID, đội Ca xung đột | Chưa |

- Đây là chỉ số vận hành nội bộ, không thuộc nhánh khách hàng của cây KPI OneID. Nhánh chất lượng liên quan gián tiếp: thay đổi cấu hình duyệt đúng thì giữ được SSO, liên kết ổn định.
- Cần đo: thời điểm gửi và quyết định của mỗi đề nghị (đã có trong Nhật ký `[ĐỐI CHIẾU]`), mức rủi ro lúc gửi, sự kiện hoàn nguyên. Nơi đo: `[CHƯA CÓ]`, hỏi đội dữ liệu (C3).

### B4. Business & Process Flows

**AS-IS (theo ảnh chụp 27–28/11/2026)**
- Đề nghị tenant, nội dung, cấu hình dùng chung vào một hàng chờ, sắp theo ngày gửi. Trên dòng có "Trả lại / Duyệt". Trong hộp có "Từ chối / Phê duyệt". Mỗi loại một kiểu hộp.
- Đề nghị của ca nằm trong trang ca, nút "Trả lại / Duyệt và thi hành", không vào hàng chờ.

**TO-BE — một đề nghị đi qua hàng chờ**

```mermaid
flowchart TD
  G[Người gửi gửi đề nghị<br/>từ trang tenant, trang nội dung hoặc trang ca] --> T{Thẻ loại}
  T -->|vai trò duyệt, rủi ro, hạn| Q[Hàng chờ chung<br/>tab Chờ duyệt của người có quyền duyệt]
  Q --> H[Hộp chi tiết khung chung<br/>bảng Trường · Hiện tại · Mới + khối đặc thù]
  H -->|Mở trong trang nguồn| N[Trang tenant / nội dung / ca<br/>tab trình duyệt mới]
  H --> D{Quyết định}
  D -->|Phê duyệt, loại thường| A[Đã duyệt]
  D -->|Phê duyệt, Rủi ro cao| X[Hộp xác nhận một bước<br/>câu tóm tắt tác động] --> A
  D -->|Trả lại, nếu thẻ cho phép| R[Bị trả lại → người gửi Mở lại để sửa hoặc Rút]
  D -->|Từ chối| F[Bị từ chối]
  A -->|Loại có thi hành, lát 2| E[Đang thi hành → Đã áp dụng / Thi hành lỗi]
  E -->|Thi hành lỗi| RT[Duyệt ca bấm Thử lại thi hành] --> E
  E -->|Thi hành lỗi, gửi đề nghị khác| TT[Đã thay thế, trạng thái cuối]
```

**TO-BE — vòng đời đề nghị** (Quy tắc 2)

```mermaid
stateDiagram-v2
    [*] --> ChoDuyet: Gửi
    ChoDuyet --> DaDuyet: Phê duyệt
    ChoDuyet --> BiTraLai: Trả lại (thẻ cho phép)
    ChoDuyet --> BiTuChoi: Từ chối
    ChoDuyet --> DaRut: Người gửi rút
    ChoDuyet --> DaHetHan: Quá hạn chờ duyệt
    ChoDuyet --> DaHuy: Hệ thống huỷ (Kích hoạt, khi tenant Ngưng sử dụng)
    BiTraLai --> ChoDuyet: Mở lại để sửa, gửi lại
    BiTraLai --> DaRut: Người gửi rút
    DaDuyet --> [*]
    BiTuChoi --> [*]
    DaRut --> [*]
    DaHetHan --> [*]
    DaHuy --> [*]
```

Với loại có thi hành, "Đã duyệt" mang thêm trạng thái thi hành:

```mermaid
stateDiagram-v2
    [*] --> DangThiHanh: Đề nghị được duyệt
    DangThiHanh --> DaApDung: Thi hành xong
    DangThiHanh --> ThiHanhLoi: Thi hành không thành
    ThiHanhLoi --> DangThiHanh: Thử lại thi hành (Duyệt ca)
    ThiHanhLoi --> DaThayThe: Người phụ trách ca gửi đề nghị khác (quyết định 20)
    DaApDung --> [*]
    DaThayThe --> [*]
```

### B5. Product Scope

| # | Tính năng | MoSCoW | Lát | Vai trò | Giải |
|---|---|---|---|---|---|
| 1 | Bảng thẻ loại đề nghị; mọi loại hiện có có thẻ (Quy tắc 1) | Must | 1 | — | Vấn đề gốc, P-01 |
| 2 | Một vòng đời, một bộ chữ trạng thái cho lọc và huy hiệu, có "Đã huỷ" (Quy tắc 2) | Must | 1 | Mọi vai trò | E2, S3 |
| 3 | Hàng chờ 3 tab, mặc định Chờ duyệt; Chờ duyệt gồm mọi đề nghị đang chờ mình được xem; số đếm menu là số đề nghị mình duyệt được (Quy tắc 3) | Must | 1 | Mọi vai trò | E11, lỗi cũ số đếm |
| 4 | Sắp xếp: ô chọn 4 cách sắp, mặc định "Mới nhất trước" (Quy tắc 4) | Must | 1 | Người duyệt | E9, E10 |
| 5 | Lọc theo nhóm → loại sinh từ bảng thẻ; trạng thái; ngày gửi; tìm theo tên tenant, mã ca, người gửi (Quy tắc 4) | Must | 1 | Mọi vai trò | E8 |
| 6 | Hạn hiện theo giờ còn lại và ngày giờ hết hạn (Quy tắc 4) | Must | 1 | Mọi vai trò | E4 |
| 7 | Hộp chi tiết khung chung, người gửi hiện bằng tên, nút từ thẻ loại (Quy tắc 5) | Must | 1 | Mọi vai trò | E1, E3, E5 |
| 8 | Nút "Mở trong trang nguồn" (Quy tắc 5) | Must | 1 | Mọi vai trò | Quyết định 5 |
| 9 | Một mẫu hộp lý do cho Trả lại, Từ chối, Rút (Quy tắc 6) | Must | 1 | Người duyệt, người gửi | E6, lỗi cũ |
| 10 | Xác nhận một bước khi Phê duyệt đề nghị Rủi ro cao (Quy tắc 7) | Must | 1 | Người duyệt | E7 |
| 11 | Người gửi: Của tôi, Rút, Mở lại để sửa, xem lý do theo đúng sự kiện (Quy tắc 8) | Must | 1 | Người gửi | Lỗi cũ |
| 12 | Hai người duyệt cùng lúc: người sau thấy kết quả của người trước, không ghi đè (Quy tắc 9) | Must | 1 | Người duyệt | — |
| 13 | Lọc loại Cấu hình theo nhóm cấu hình thay đổi `[rejected]` (quyết định 50; xem Ngoài phạm vi) | — | — | — | Quyết định 48 đã bị thay |
| 14 | Hộp chi tiết đề nghị cấu hình cho biết số người đang chờ gửi giỏ cho tenant đó (Quy tắc 5) | Could | 1 | Cấu hình hệ thống | S2 "việc bị chặn" |
| 15 | Đề nghị của ca trong hàng chờ, quyền xem riêng, che dữ liệu, nhật ký truy cập (Quy tắc 10) `[scheduled phase sau]` | Must | Phase sau (quyết định 40) | Xử lý ca, Duyệt ca | E11, quyết định 2, 10 |
| 16 | Tách duyệt khỏi thi hành; trạng thái thi hành; Thử lại thi hành (Quy tắc 11), chỉ cho đề nghị của ca `[scheduled phase sau]`. Secret client AuthOM không có thi hành (quyết định 43) | Must | Phase sau | Duyệt ca | E12, E13 |
| 17 | Hộp chi tiết phát hành nội dung có bảng so sánh bản | Must | 1 (khung) | Quản trị nội dung | E3. Phần thân `[scheduled PRD-E2]` |

**Ngoài phạm vi**

| Mục | Nhãn | Ghi chú |
|---|---|---|
| Hộp kết luận ca, phần còn lại của trang ca | `[scheduled PRD-D Ca xung đột]` | Ca xung đột chỉ giữ kết luận và theo dõi thi hành (X7) |
| Thân hộp so sánh bản nội dung Mini App; đề nghị phát hành tự huỷ khi tenant ngưng (X2) | `[scheduled PRD-E2]` | Gói này chỉ cấp khung và dòng thẻ. PRD-E2 v1.0 đã điền; ảnh hưởng chéo ngược lại ở C1 dòng 11 |
| Nội dung khối kiểm IDRS, bảng 11 tham số và bảng phiên bản (X1; VC-05, UD-14) | Đặc tả ở PRD-B Quy tắc 16 (khối "Chấm điểm IDRS") | Gói này chỉ khai khối ở thẻ (Quy tắc 1). X1 đã đóng 03/12 bằng PRD-B Quy tắc 16 |
| Bộ lọc Rủi ro | `[rejected]` | Phase 1 chỉ cải thiện UI/UX, bản gốc không có (quyết định 42) |
| Bộ lọc "Nhóm cấu hình thay đổi" (lọc sâu dưới Loại Cấu hình) | `[rejected]` | Anh bỏ 10/12/2026: lọc tới Loại là đủ (quyết định 50). Đề nghị Kích hoạt, Ngưng sử dụng, Xoay secret vẫn nhận ra qua cột Thay đổi |
| Bị trả lại hết hạn; luật 1 đề nghị mở cho loại dùng chung | `[rejected]` | Bản gốc không có (quyết định 44, 46) |
| Duyệt hàng loạt nhiều đề nghị một lần | `[rejected]` | Đi ngược mục tiêu giảm duyệt nhầm (E7). Có thể xem lại sau khi có số liệu |
| Thông báo ngoài portal (email, chat) khi có đề nghị mới | `[CHƯA CÓ]` | Chưa bàn; B15.3 câu 6 |
| Đổi cách duyệt của các loại Cấu hình dùng chung (Purpose, Thông số hệ thống) | `[CHƯA CÓ]` | Câu hỏi xuyên gói 13, 14, 16; gói này chỉ yêu cầu chúng có thẻ |

### B6. Assumptions & Constraints

**B6.1 Giả định**

> Assumption: Người duyệt thường duyệt từ hàng chờ, ít khi đi từ trang tenant. / Validate: đếm trong Nhật ký hệ thống số lần mở hộp từ hàng chờ so với từ trang tenant (`[ĐỐI CHIẾU]` có ghi nguồn mở không). / Change trigger: nếu đa số duyệt từ trang nguồn, cân nhắc lại PA3 cho loại đó.

> Assumption: Bảng thẻ loại khai báo được ở một chỗ trong backend (cấu hình hoặc code dùng chung). / Validate: tech lead. / Change trigger: không được thì giữ bảng thẻ ở mức tài liệu, mỗi tính năng tự cài theo bảng, và thêm kiểm khi review.

> Assumption: Thi hành đề nghị của ca gọi lại được an toàn (không làm hai lần). / Validate: đội OneID Core. / Change trigger: không được thì "Thử lại thi hành" chuyển thành tạo việc cho kỹ thuật, không bấm thẳng.

> Assumption: Hạn chờ duyệt hiện là 7 ngày cho mọi loại (QC hiện "Còn 7 ngày" với đề nghị mới gửi). / Validate: effective truth. / Change trigger: khác thì điền đúng hạn vào cột Hạn của từng thẻ.

**B6.2 Ràng buộc**

| Loại | Nội dung | Nguồn |
|---|---|---|
| Nguyên tắc | Duyệt hai người; người gửi không tự duyệt | BR-014 [ĐỐI CHIẾU] |
| Nguyên tắc | Mỗi tenant tối đa 1 đề nghị cấu hình hoặc Kích hoạt đang mở; Ngưng sử dụng là ngoại lệ; khi Ngưng sử dụng được duyệt thì đề nghị Kích hoạt đang mở tự huỷ, đề nghị cấu hình giữ nguyên (quyết định 51) | Gói PRD-A Quy tắc 9 (30/11/2026; quyết định 51 của PRD-A 10/12/2026) |
| Nguyên tắc | Lý do gửi bắt buộc, ≤ 300. Trả lại, Từ chối, Rút: 10–1000, có bộ đếm | Gói PRD-A quyết định 16, 18; PRD-B quyết định 8 |
| Nguyên tắc | Hộp duyệt đề nghị cấu hình dùng bảng Trường · Hiện tại · Mới | Gói PRD-A quyết định 36, PRD-B quyết định 19 |
| Pháp lý | Dữ liệu cá nhân của khách chỉ hiện cho người có nhiệm vụ | Luật 91/2025/QH15, NĐ 356/2025/NĐ-CP — câu hỏi cho DPO, không kết luận |
| Thứ tự làm | Lát 1 sau PRD-A, PRD-B; lát 2 cùng Ca xung đột | Quyết định 11 |

**B6.3 Quy tắc nghiệp vụ**

**Quy tắc 1 — Bảng thẻ loại đề nghị**
- Phát biểu:
  - Mỗi loại đề nghị có đúng một thẻ trong bảng dưới.
  - Hàng chờ, bộ lọc, nút, hạn, xác nhận Rủi ro cao, quyền xem đều lấy từ thẻ.
  - Không có thẻ thì không gửi được đề nghị loại đó.
  - PRD tính năng thêm loại mới thì thêm một dòng vào bảng này, trong chính PRD đó (quyết định 8).
- Cột của thẻ: Nhóm · Loại · Đối tượng · Vai trò gửi · Vai trò duyệt · Nút trong hộp (người duyệt) · Nút trên dòng (tab Chờ duyệt) · Rủi ro · Hạn chờ duyệt · Tính luật 1 đề nghị mở · Tự huỷ khi tenant Ngưng sử dụng · Có thi hành · Khối đặc thù trong hộp · Ai xem được.
- **Nhóm** dùng đúng tên nhóm trên menu trái: Ứng dụng · Cấu hình dùng chung · Tra cứu & nhật ký · Ca xung đột (quyết định 35).
- **Bộ nút theo loại** (quyết định 33, 37): mọi loại có Từ chối và Phê duyệt; Trả lại chỉ có ở loại mà cột "Nút trong hộp" ghi Trả lại. Trả lại không bao giờ có trên dòng. Nút trong hộp xếp Từ chối · Trả lại · Phê duyệt. PRD của từng luồng thêm loại mới phải ghi đủ hai cột nút, nói rõ có Trả lại hay không.

| Nhóm | Loại | Đối tượng | Gửi | Duyệt | Nút trong hộp (người duyệt) | Nút trên dòng (tab Chờ duyệt) | Rủi ro | Hạn | Luật 1 đề nghị mở | Tự huỷ khi ngưng | Thi hành | Khối đặc thù | Ai xem | Nguồn |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Ứng dụng | Cấu hình khởi chạy | Tenant | Cấu hình hệ thống | Cấu hình hệ thống | Từ chối · Trả lại · Phê duyệt | Xem · Từ chối · Phê duyệt | Thường; Cao khi có dòng chấm điểm IDRS | 7 ngày [ĐỐI CHIẾU] | Có | Không (quyết định 51) | Không | Không | Mọi vai trò mở được hàng chờ | PRD-A quyết định 9, 12 |
| Ứng dụng | Đề nghị cấu hình (từ giỏ) | Tenant | Cấu hình hệ thống | Cấu hình hệ thống | Từ chối · Trả lại · Phê duyệt | Xem · Từ chối · Phê duyệt | Thường; Cao khi có dòng chấm điểm IDRS | 7 ngày [ĐỐI CHIẾU] | Có | Không (quyết định 51) | Không | Khối "Chấm điểm IDRS" khi có dòng chấm điểm IDRS (đặc tả ở PRD-B Quy tắc 16) | Như trên | PRD-B Quy tắc 7 |
| Ứng dụng | Kích hoạt | Tenant | Cấu hình hệ thống | Cấu hình hệ thống | Từ chối · Phê duyệt (không Trả lại) | Xem · Từ chối · Phê duyệt | Thường | 7 ngày [ĐỐI CHIẾU] | Có | Có | Không | Checklist chặng 1 lúc gửi và lúc mở hộp | Như trên | PRD-A quyết định 21 |
| Ứng dụng | Ngưng sử dụng | Tenant | Cấu hình hệ thống | Cấu hình hệ thống | Từ chối · Phê duyệt (không Trả lại; Phê duyệt đỏ đặc) | Xem · Từ chối · Phê duyệt (đỏ đặc) | **Cao** (quyết định 15) | 7 ngày [ĐỐI CHIẾU] | Không (ngoại lệ); tối đa 1 chờ duyệt | — | Không | Đề nghị Kích hoạt đang mở sẽ bị huỷ (nếu có; quyết định 51) | Như trên | PRD-A quyết định 14, 23, 24 |
| Ứng dụng | Phát hành nội dung Mini App | Bản nội dung của tenant | Quản trị nội dung | Quản trị nội dung | Từ chối · Trả lại · Phê duyệt | Xem · Từ chối (không Phê duyệt: phải mở hộp xem bảng thay đổi) | Thường; Cao khi bản đổi chữ ở màn khách đồng ý chia sẻ dữ liệu hoặc điều khoản | 7 ngày [ĐỐI CHIẾU] | Không | Theo PRD-E2 (X2) | Không [ĐỐI CHIẾU] | So sánh bản đang chạy và bản mới (PRD-E2) | Như trên | PRD-A quyết định 20; UD-21; PRD-E2 J1 |
| Ứng dụng | Phát hành màn giới thiệu host app | Bản màn giới thiệu của host app | Quản trị nội dung | Quản trị nội dung | Từ chối · Trả lại · Phê duyệt | Xem · Từ chối (như PRD-E2 J1) | Thường; Cao khi khối "Đoạn về chia sẻ dữ liệu" có dòng thay đổi, hoặc lần phát hành đầu | 7 ngày [ĐỐI CHIẾU] | Như PRD-E2 | Như PRD-E2 | Không | So sánh bản | Như trên | PRD-E4 V4 |
| Ứng dụng | Phát hành cấu hình ưu đãi | "Cấu hình ưu đãi · Bản #N" | Quản trị nội dung | Quản trị nội dung (khác người gửi lần gần nhất) | Từ chối · Trả lại · Phê duyệt | Xem · Từ chối (như PRD-E2 J1) | Thường | 7 ngày [ĐỐI CHIẾU] | Không (không gắn tenant) | Không áp | Không | So sánh bản | Như trên | PRD-E3 V3 |
| Cấu hình dùng chung | Purpose và đồng ý | "Purpose & đồng ý" | Cấu hình hệ thống | Cấu hình hệ thống, khác người gửi [ĐỐI CHIẾU] | Từ chối · Trả lại · Phê duyệt | Xem · Từ chối · Phê duyệt | **Cao**, mọi đề nghị | 7 ngày [ĐỐI CHIẾU] | Không (quyết định 46) | Không áp | Không | Bảng "Trường theo purpose" | Như trên | PRD-F lát 1 Quy tắc 5 |
| Cấu hình dùng chung | Thu thập chung; Danh sách giá trị | "Thư viện trường thu thập"; "Danh sách giá trị" | Cấu hình hệ thống | Như trên | Từ chối · Trả lại · Phê duyệt | Xem · Từ chối · Phê duyệt | Thường | Như trên | Không (quyết định 46) | Không áp | Không | Bảng Trường · Hiện tại · Mới | Như trên | PRD-F lát 1 Quy tắc 5 |
| Cấu hình dùng chung | Đăng nhập và phiên | "Đăng nhập & phiên" | Cấu hình hệ thống | Như trên | Từ chối · Trả lại · Phê duyệt | Xem · Từ chối · Phê duyệt | Thường; Cao khi có dòng nới lỏng | Như trên | Không (quyết định 46) | Không áp | Không | "Ứng dụng đặt riêng"; nhãn "Nới lỏng an toàn" | Như trên | PRD-F lát 2 Quy tắc 6 |
| Cấu hình dùng chung | Client AuthOM | "<tên connection>" | Cấu hình hệ thống | Như trên | Từ chối · Trả lại · Phê duyệt | Xem · Từ chối · Phê duyệt | Thường | Như trên | Không (quyết định 46) | Không áp | Không | "Ứng dụng dùng connection" | Như trên | PRD-F lát 2 Quy tắc 6 |
| Cấu hình dùng chung | Secret client AuthOM | "<tên connection>" | Cấu hình hệ thống | Như trên | Từ chối · Phê duyệt (không Trả lại: không có gì để sửa) | Xem · Từ chối · Phê duyệt | **Cao** | 7 ngày [ĐỐI CHIẾU] | Không (quyết định 46) | Không áp | Không (quyết định 43) | "Ứng dụng dùng connection" | Như trên | PRD-F lát 2 Quy tắc 6 |
| Cấu hình dùng chung | Xoay khoá định danh | Giữ hiện trạng [ĐỐI CHIẾU] | Giữ hiện trạng [ĐỐI CHIẾU] | Giữ hiện trạng [ĐỐI CHIẾU] | Giữ hiện trạng [ĐỐI CHIẾU] | Giữ hiện trạng [ĐỐI CHIẾU] | Giữ hiện trạng [ĐỐI CHIẾU] | Giữ hiện trạng [ĐỐI CHIẾU] | [ĐỐI CHIẾU] | Không áp | [ĐỐI CHIẾU] | [ĐỐI CHIẾU] | Như trên | Quyết định 36; trang thuộc PRD-F lát 3 (hoãn) |
| Cấu hình dùng chung | OneID trên AuthOM | Giữ hiện trạng [ĐỐI CHIẾU] | Giữ hiện trạng [ĐỐI CHIẾU] | Giữ hiện trạng [ĐỐI CHIẾU] | Giữ hiện trạng [ĐỐI CHIẾU] | Giữ hiện trạng [ĐỐI CHIẾU] | Giữ hiện trạng [ĐỐI CHIẾU] | Giữ hiện trạng [ĐỐI CHIẾU] | [ĐỐI CHIẾU] | [ĐỐI CHIẾU] theo tenant hay dùng chung | [ĐỐI CHIẾU] | [ĐỐI CHIẾU] | Như trên | Quyết định 36; PRD-F lát 2 quyết định 5 |
| Cấu hình dùng chung | Các loại hiện có khác (Cấu hình kết nối dịch vụ…, bảng dưới) | Theo loại | Giữ hiện trạng | Giữ hiện trạng | Giữ hiện trạng, đổi nhãn theo Quy tắc 2, 5; ghi rõ có Trả lại hay không | Giữ hiện trạng | Giữ hiện trạng | Giữ hiện trạng | Không | Không | Giữ hiện trạng | Bảng Trường · Hiện tại · Mới | Giữ hiện trạng | Điền ở công ty (C1) |
| Tra cứu & nhật ký | Thông số hệ thống | "Thông số hệ thống" | Cấu hình hệ thống | Cấu hình hệ thống, khác người gửi [ĐỐI CHIẾU] | Từ chối · Trả lại · Phê duyệt | Xem · Từ chối · Phê duyệt | Thường; Cao khi có dòng nới lỏng hoặc đầu số | 7 ngày [ĐỐI CHIẾU] | Không (quyết định 46) | Không áp | Không | "Ứng dụng đặt riêng"; nhãn "Nới lỏng an toàn" | Như trên | PRD-G lát 2 Quy tắc 5 |
| Ca xung đột | Tách | Ca | Xử lý ca (người phụ trách ca) | Duyệt ca | Từ chối · Trả lại · Phê duyệt | Xem · Từ chối · Phê duyệt | **Cao** (quyết định 15) | `[ĐỐI CHIẾU]` | Không | Không | Có | Tóm tắt ca: loại ca, tài khoản liên quan (che dữ liệu, chỉ app liên quan tới xung đột), bằng chứng, mã việc cho kỹ thuật | Chỉ Xử lý ca, Duyệt ca | Quyết định 2, 6, 10, 19, 21 |
| Ca xung đột | Gộp | Ca | Xử lý ca (người phụ trách ca) | Duyệt ca | Từ chối · Trả lại · Phê duyệt | Xem · Từ chối · Phê duyệt | **Cao** (quyết định 15) | `[ĐỐI CHIẾU]` | Không | Không | Có | Như trên | Chỉ Xử lý ca, Duyệt ca | Như trên |
| Ca xung đột | Chặn tài khoản ứng dụng | Ca | Xử lý ca (người phụ trách ca) | Duyệt ca | Từ chối · Trả lại · Phê duyệt | Xem · Từ chối · Phê duyệt | Thường (quyết định 15) | `[ĐỐI CHIẾU]` | Không | Không | Không (quyết định 22) | Như trên, không có mã việc | Chỉ Xử lý ca, Duyệt ca | Quyết định 19, 22 |
| Ca xung đột | Rút số; Gỡ chặn | Ca | Xử lý ca (người phụ trách ca) | Duyệt ca | Từ chối · Trả lại · Phê duyệt | Xem · Từ chối · Phê duyệt | Thường (quyết định 15) | `[ĐỐI CHIẾU]` | Không | Không | `[ĐỐI CHIẾU]` | Như trên | Chỉ Xử lý ca, Duyệt ca | Như trên; danh sách kiểu theo loại ca `[ĐỐI CHIẾU]` |

- **Loại hiển thị và cột Thay đổi** (quyết định 47; ô "Nhóm cấu hình thay đổi" đã bỏ theo quyết định 50). Cột "Loại" của bảng thẻ ở trên là **tên cụ thể**. Trên hàng chờ, cột Loại và ô lọc Loại dùng chữ ở cột "Loại hiển thị" dưới đây. Đầu hộp ghi "[Loại hiển thị] · [tên cụ thể]", ví dụ "Cấu hình · Ngưng sử dụng".

| Tên cụ thể | Loại hiển thị | Cột "Thay đổi" |
|---|---|---|
| Cấu hình khởi chạy | Cấu hình | "N thay đổi" |
| Đề nghị cấu hình | Cấu hình | "N thay đổi" |
| Kích hoạt | Cấu hình | "Kích hoạt" |
| Ngưng sử dụng | Cấu hình | "Ngưng sử dụng" |
| Thu thập chung | Cấu hình | "N thay đổi" |
| Danh sách giá trị | Cấu hình | "N thay đổi" |
| Đăng nhập và phiên | Cấu hình | "N thay đổi" |
| Client AuthOM | Cấu hình | "N thay đổi" |
| Secret client AuthOM | Cấu hình | "Xoay secret" |
| Xoay khoá định danh | Cấu hình | Giữ hiện trạng [ĐỐI CHIẾU] |
| OneID trên AuthOM | Cấu hình | Giữ hiện trạng [ĐỐI CHIẾU] |
| Thông số hệ thống | Cấu hình | "N thay đổi" |
| Phát hành nội dung Mini App | Nội dung | "Phát hành bản #N"; không có số bản thì "Phát hành" |
| Phát hành màn giới thiệu host app | Nội dung | Như trên |
| Phát hành cấu hình ưu đãi | Ưu đãi | Như trên |
| Purpose và đồng ý | Consent | "N thay đổi" |
| Tách · Gộp · Chặn tài khoản ứng dụng · Rút số · Gỡ chặn (ca, phase sau) | Giữ tên cụ thể | Để trống |

- **20 loại đang có trên QC** (ảnh chụp 28/11/2026) ứng với bảng thẻ như sau. Đây là đề xuất của em, đối chiếu ở công ty:

| Loại hiện có | Thuộc thẻ mới |
|---|---|
| Thông tin khởi chạy · Deeplink ứng dụng · Trust Host Backend · Mã ECMP · Địa chỉ hộp IDRS · Tham số chấm điểm IDRS · Thu thập tenant · Địa chỉ nhận đăng xuất · Đăng nhập qua OneID | Đề nghị cấu hình (từ giỏ, PRD-B). Nhận liên kết (đang thiếu trong bộ lọc) cũng vào đây |
| Trạng thái tenant | Kích hoạt hoặc Ngưng sử dụng |
| Quản trị nội dung | Phát hành nội dung Mini App |
| Tham số theo app | Đề nghị cấu hình tenant `[ĐỐI CHIẾU]` (PRD-G lát 2 quyết định 2) |
| Client AuthOM · Secret client AuthOM | Thẻ cùng tên, nhóm Cấu hình dùng chung (PRD-F lát 2) |
| OneID trên AuthOM | Thẻ cùng tên, nhóm Cấu hình dùng chung, giữ hiện trạng `[ĐỐI CHIẾU]` theo tenant hay dùng chung (quyết định 36) |
| Thu thập chung · Danh sách giá trị | Thẻ cùng tên, nhóm Cấu hình dùng chung (PRD-F lát 1) |
| Thông số hệ thống | Thẻ cùng tên, nhóm Tra cứu & nhật ký (PRD-G lát 2; quyết định 35) |
| Xoay khoá định danh | Thẻ cùng tên, nhóm Cấu hình dùng chung, giữ hiện trạng `[ĐỐI CHIẾU]` (quyết định 36) |
| Cấu hình kết nối dịch vụ | Cấu hình dùng chung, giữ hiện trạng (có thể là Đăng nhập và phiên, PRD-F lát 2 C1.2) |

- Nguồn gốc: PA1, quyết định 5, 8; dòng tenant theo S4.
- Kịch bản: B10.2.2, B10.4.8, B10.6.1.

**Quy tắc 2 — Vòng đời và bộ chữ trạng thái**
- Phát biểu:
  - Mọi loại dùng một vòng đời (B4). Bộ chữ trạng thái dùng **giống nhau** ở bộ lọc, huy hiệu dòng, đầu hộp, khối "Đề nghị đang mở" và Nhật ký: Chờ duyệt · Bị trả lại · Đã duyệt · Bị từ chối · Đã rút · Đã hết hạn · Đã huỷ.
  - Loại có thi hành (thẻ cột Thi hành = Có; từ quyết định 43 chỉ còn đề nghị của ca, phase sau) mang thêm **trạng thái thi hành** khi đã duyệt: Đang thi hành · Đã áp dụng · Thi hành lỗi · Đã thay thế. Trạng thái thi hành hiện thành huy hiệu thứ hai, cạnh "Đã duyệt". Không có trạng thái thi hành khi đề nghị chưa được duyệt.
  - "Đã thay thế": chỉ đi từ Thi hành lỗi, khi người phụ trách ca gửi đề nghị khác cho cùng ca (quyết định 20; PRD-D Quy tắc 1). Là trạng thái cuối; không Thử lại được.
  - Chuyển bị cấm:
    - Đề nghị đã đóng (Đã duyệt, Bị từ chối, Đã rút, Đã hết hạn, Đã huỷ) không mở lại được.
    - Bị trả lại không chuyển thẳng sang Đã duyệt; phải gửi lại thành Chờ duyệt.
    - Đã duyệt không rút được.
  - Timeout:
    - Chờ duyệt quá hạn của thẻ thì hệ thống chuyển sang Đã hết hạn, người thực hiện "Hệ thống".
    - Bị trả lại không hết hạn, ở mọi loại (quyết định 44). Đề nghị chờ tới khi người gửi gửi lại hoặc rút.
  - Đã huỷ: chỉ hệ thống tạo, khi tenant Ngưng sử dụng được duyệt, và chỉ cho đề nghị Kích hoạt (S3; quyết định 51). Người gửi thấy câu B11.11.
- Nguồn gốc: quyết định 6; S3; giải E2, E13.
- Kịch bản: B10.2.3, B10.5.3, B10.5.4, B10.6.3.

**Quy tắc 3 — Hàng chờ và ba tab**
- Phát biểu:
  - Ba tab: **Chờ duyệt** · **Của tôi** · **Tất cả**, hiện bằng một nút chọn một (segmented) cùng hàng với tiêu đề trang (quyết định 31). Vùng tiêu đề, nút chọn tab và thanh công cụ cố định; chỉ danh sách cuộn (quyết định 30).
  - Tab mở sẵn: **Chờ duyệt**, với mọi vai trò (quyết định 41).
  - **Chờ duyệt:** mọi đề nghị ở trạng thái Chờ duyệt mà người đăng nhập được xem theo cột "Ai xem" của thẻ, kể cả đề nghị do chính họ gửi và đề nghị họ không duyệt được (quyết định 41, như bản gốc). Dòng mà người đăng nhập không quyết định được chỉ có nút Xem.
  - **Của tôi:** đề nghị do người đăng nhập gửi, mọi trạng thái.
  - **Tất cả:** mọi đề nghị người đăng nhập được xem theo cột "Ai xem" của thẻ. Đề nghị của ca chỉ hiện với Xử lý ca, Duyệt ca (Quy tắc 10).
  - Số trên menu "Yêu cầu phê duyệt" bằng số đề nghị Chờ duyệt mà người đăng nhập duyệt được (thuộc thẻ họ có vai trò duyệt, không do chính họ gửi). Số cập nhật ngay sau mỗi quyết định hoặc thao tác của chính người dùng, và mỗi khi tải trang.
  - Mỗi dòng gồm: huy hiệu Rủi ro cao (nếu có) · Nhóm · Loại (loại hiển thị: Cấu hình, Nội dung, Ưu đãi, Consent; quyết định 47) · Đối tượng (tên tenant và mã, hoặc mã ca) · Thay đổi ("N thay đổi" với loại qua giỏ; tên thao tác với loại một thao tác: "Kích hoạt", "Ngưng sử dụng", "Xoay secret", "Phát hành bản #N"; bảng dưới Quy tắc 1) · Người gửi (tên) · Gửi lúc · Hạn · Trạng thái · Hành động.
    - Tab Của tôi bỏ cột Người gửi, vì mọi dòng đều do mình gửi (quyết định 27).
    - Tab Tất cả: đề nghị do chính mình gửi ghi "(bạn)" sau tên, ví dụ "Chị Lan (bạn)" (quyết định 27).
  - **Hành động trên dòng** (quyết định 14):
    - Tab Chờ duyệt, dòng người đăng nhập quyết định được: nút theo cột "Nút trên dòng" của thẻ (Quy tắc 1, quyết định 37), cùng nhãn với chân hộp. Dòng còn lại (đề nghị của mình, loại mình không có vai trò duyệt): chỉ "Xem" (quyết định 41). Phần lớn loại có "Xem" · "Từ chối" · "Phê duyệt"; ba loại phát hành (nội dung Mini App, màn giới thiệu host app, cấu hình ưu đãi) chỉ có "Xem" · "Từ chối". "Trả lại" không có trên dòng; người duyệt mở hộp để Trả lại (chỉ loại mà thẻ cho phép).
    - Phê duyệt trên dòng: đề nghị thường áp ngay, câu B11.9; đề nghị Rủi ro cao mở hộp xác nhận (Quy tắc 7), giống bấm trong hộp.
    - Từ chối trên dòng: mở hộp lý do (Quy tắc 6), không mở hộp chi tiết.
    - Bấm vào phần còn lại của dòng cũng mở hộp chi tiết như nút "Xem".
    - Tab Của tôi và Tất cả: chỉ "Xem". Quyết định chỉ làm ở tab Chờ duyệt hoặc trong hộp.
  - Cột "Thay đổi" giúp người duyệt biết đề nghị làm gì và lớn cỡ nào trước khi duyệt (quyết định 14, 47).
  - Danh sách trống (quyết định 23), mỗi tình huống một câu:
    - Chờ duyệt trống khi không lọc: B11.2.
    - Của tôi trống khi không lọc: B11.33.
    - Tất cả trống khi không lọc: B11.34.
    - Trống vì đang lọc hoặc tìm (ở bất kỳ tab nào): B11.20 kèm nút "Xoá bộ lọc". Bấm nút thì mọi ô lọc về "Tất cả", ô tìm và hai ô ngày để trống; giữ tab và cách sắp đang chọn.
- Nguồn gốc: quyết định 2, 10, 14, 23, 27, 41, 47; giải E1, E11, lỗi cũ số đếm.
- Kịch bản: B10.1.1–B10.1.5.

**Quy tắc 4 — Sắp xếp, lọc, tìm và hạn**
- Sắp xếp:
  - Ô "Sắp xếp" có 4 lựa chọn: "Ưu tiên (rủi ro, hạn)" · "Hạn gần nhất trước" · "Mới nhất trước" · "Cũ nhất trước".
  - "Ưu tiên (rủi ro, hạn)" (quyết định 29), ở tab nào cũng xếp như sau:
    1. Đề nghị Chờ duyệt lên trước mọi đề nghị ở trạng thái khác.
    2. Trong mỗi phần: Rủi ro cao trước.
    3. Rồi hạn gần nhất trước (đề nghị không có hạn đứng sau).
    4. Rồi gửi mới nhất trước.
  - Mọi tab mặc định "Mới nhất trước", như bản gốc (quyết định 45).
  - Lựa chọn giữ nguyên khi chuyển trang trong phân trang, đổi bộ lọc hoặc quay lại từ hộp.
- Bố cục thanh công cụ (quyết định 31, 38): một hàng gồm ô tìm, các ô lọc (nhãn nằm trong ô, ví dụ "Nhóm: Tất cả"), ô "Ngày gửi", ô Sắp xếp, và "Xoá bộ lọc" khi đang lọc. Ô tìm luôn đứng đầu. Màn hẹp thì xuống tối đa hai hàng; các ô cuối hàng xuống trước, ô tìm không xuống. Áp cho mọi màn danh sách có ô tìm.
- Lọc:
  - **Nhóm** (Ứng dụng · Cấu hình dùng chung · Tra cứu & nhật ký · Ca xung đột, đúng tên nhóm trên menu trái, quyết định 35) rồi **Loại** (loại hiển thị, quyết định 47). Ô Loại đổi theo Nhóm: Ứng dụng có Cấu hình · Nội dung · Ưu đãi; Cấu hình dùng chung có Cấu hình · Consent; Tra cứu & nhật ký có Cấu hình; Ca xung đột có tên 5 loại của ca; Tất cả có Cấu hình · Nội dung · Ưu đãi · Consent, người có vai trò ca thấy thêm 5 loại của ca. Chỉ gồm loại người dùng được xem.
  - **Trạng thái:** 7 trạng thái của Quy tắc 2. Phase sau (đề nghị của ca) thêm "Thi hành lỗi".
  - Không có bộ lọc Rủi ro (quyết định 42).
  - **Ngày gửi:** một ô "Ngày gửi" (hiện "Tất cả" hoặc khoảng đã chọn, ví dụ "30/11/2026 – 30/11/2026"); bấm thì mở khung có "Gửi từ ngày", "Đến ngày"; từ ngày, đến ngày, tính cả ngày cuối. Hai ô luôn hiện và nhận "dd/mm/yyyy", không theo ngôn ngữ của máy; gõ tay hoặc chọn trên lịch. Gõ sai kiểu thì ô viền đỏ, câu B11.35, chưa lọc (quyết định 26).
  - Không có ô "Nhóm cấu hình thay đổi" (quyết định 50, thay quyết định 48). Lọc dừng ở Loại.
- Tìm: theo tên hoặc mã tenant, mã ca, tên người gửi.
- Hạn:
  - Cột Hạn hiện thời gian còn lại, tính từ thời điểm hết hạn chính xác:
    - còn ≥ 24 giờ: "Còn N ngày", N là số ngày làm tròn xuống;
    - còn < 24 giờ: "Còn N giờ";
    - quá hạn: trạng thái Đã hết hạn.
  - Chữ đỏ khi còn 1 ngày làm việc (quyết định 39): chỉ đếm phần thời gian còn lại rơi vào thứ Hai đến thứ Sáu; phần đó ≤ 24 giờ thì đỏ. Ví dụ hạn 09:00 thứ Hai thì đỏ từ 09:00 thứ Sáu, khi chữ vẫn là "Còn 3 ngày". Chữ luôn tính theo lịch thường. Chưa tính ngày lễ (B15.3). Sổ Ca xung đột dùng cùng luật màu.
  - Rê chuột hoặc Tab tới ô Hạn thì thấy ngày giờ hết hạn. Đầu hộp chi tiết luôn ghi ngày giờ hết hạn.
- Ngày giờ hiển thị (quyết định 25, áp cho cả portal, không riêng hàng chờ): "dd/mm/yyyy HH:mm", ngày trước giờ, ví dụ "30/11/2026 09:00"; chỉ ngày thì "dd/mm/yyyy". Gồm cột Gửi lúc, tooltip Hạn, đầu hộp, lịch sử đề nghị, nhật ký và mọi màn khác.
- Nguồn gốc: quyết định 7, 25, 26, 29, 42, 45, 47, 50; giải E4, E8, E9, E10.
- Kịch bản: B10.2.1–B10.2.5.

**Quy tắc 5 — Hộp chi tiết khung chung**
- Phát biểu: mọi loại mở cùng một khung hộp giữa màn, theo thứ tự:
  1. **Đầu hộp:**
     - "[Loại hiển thị] · [tên cụ thể]", ví dụ "Cấu hình · Ngưng sử dụng" (quyết định 47). Đề nghị của ca: "Ca xung đột · [tên loại]".
     - Đối tượng (tên và mã) kèm nút "Mở trong trang nguồn".
     - Huy hiệu trạng thái; huy hiệu thi hành (đề nghị của ca, phase sau); huy hiệu "Rủi ro cao".
     - Người gửi (tên, vai trò), Gửi lúc, Hết hạn lúc (ngày giờ, kèm "còn N ngày / N giờ").
  2. **Lý do gửi.**
  3. **Thay đổi:** bảng Trường · Hiện tại · Mới, hàng nhóm theo nhóm cấu hình, như PRD-A quyết định 36, PRD-B quyết định 19, 21. Loại không có trường để so (Kích hoạt, Ngưng sử dụng) hiện bảng "Cấu hình sẽ có hiệu lực" hoặc danh sách tác động theo khối đặc thù.
  4. **Khối đặc thù** do thẻ khai báo (Quy tắc 1). Không có thì bỏ.
  5. **Lịch sử đề nghị:** mỗi sự kiện một dòng: Gửi đề nghị · Trả lại · Gửi lại · Rút · Phê duyệt · Từ chối · Hết hạn · Huỷ · (đề nghị của ca, phase sau) Thi hành lỗi · Thử lại thi hành · Đã áp dụng. Mỗi dòng có người thực hiện, thời điểm, và lý do nếu sự kiện có lý do. Nhãn lý do theo đúng sự kiện: "Lý do trả lại", "Lý do từ chối", "Lý do rút".
  6. **Chân hộp:**
     - Người có quyền duyệt và không phải người gửi: chỉ có nút theo cột "Thao tác người duyệt" của thẻ, thứ tự Từ chối · Trả lại · Phê duyệt.
     - Người gửi: chỉ có "Rút" (khi Chờ duyệt hoặc Bị trả lại) và "Mở lại để sửa" (khi Bị trả lại, loại tenant). Kèm câu B11.5, chỉ khi đề nghị đang Chờ duyệt (quyết định 24). Đề nghị đã đóng không có câu này; Bị trả lại dùng câu B11.10.
     - Người khác: không có nút quyết định.
- "Mở trong trang nguồn":
  - Mở trang tenant (đúng tab của nhóm cấu hình đầu tiên trong bảng thay đổi), trang nội dung hoặc trang ca, trong **tab trình duyệt mới**. Hộp và hàng chờ giữ nguyên (quyết định 16).
  - Trang nguồn không có nút quyết định cho đề nghị. Khối "Đề nghị đang mở" chỉ có Xem (mở lại hộp này) và Rút cho người gửi (S8).
- Could: hộp Đề nghị cấu hình hoặc Kích hoạt ghi "N người đang có thay đổi chưa gửi cho tenant này" (việc bị chặn, S2).
- Nút Phê duyệt màu nhấn; Từ chối viền đỏ. Riêng Ngưng sử dụng, nút Phê duyệt đỏ đặc (PRD-A quyết định 24).
- Nguồn gốc: PA1, quyết định 5, 16; S8, S9; giải E1, E3, E5, lỗi cũ "Đã rút vẫn ghi lý do trả lại".
- Kịch bản: B10.3.1–B10.3.6.

**Quy tắc 6 — Hộp lý do**
- Phát biểu:
  - Trả lại, Từ chối, Rút dùng một mẫu hộp: tiêu đề theo thao tác (B11.6), ô "Lý do" 10–1000 ký tự có bộ đếm "N/1000", nút xác nhận và "Quay lại".
  - Nút xác nhận tắt khi lý do dưới 10 ký tự. Gõ quá 1000 thì không nhận thêm.
  - Bấm "Quay lại" hoặc đóng hộp thì **xoá** lý do đã gõ.
  - Nút xác nhận Từ chối màu đỏ; Trả lại và Rút màu thường.
- Nguồn gốc: S5; giải E6, lỗi cũ huỷ không xoá lý do.
- Kịch bản: B10.4.3–B10.4.5.

**Quy tắc 7 — Xác nhận khi Phê duyệt đề nghị Rủi ro cao**
- Phát biểu:
  - Đề nghị mang huy hiệu Rủi ro cao (theo thẻ, hoặc theo nội dung như dòng chấm điểm IDRS) thì bấm Phê duyệt mở hộp xác nhận một bước:
    - tiêu đề B11.7;
    - một câu tóm tắt tác động theo loại (B11.8);
    - nút "Phê duyệt" và "Quay lại".
  - Không bắt gõ lại tên, mã hay lý do.
  - Đề nghị không Rủi ro cao: bấm Phê duyệt là áp ngay, hiện câu B11.9.
  - Áp như nhau cho nút Phê duyệt trên dòng và trong hộp (quyết định 14).
  - **Thay hành vi PRD-A:** Ngưng sử dụng nay là Rủi ro cao (quyết định 15). Hiện PRD-A: bấm Phê duyệt (nút đỏ) trong hộp duyệt là áp ngay. Sau gói này: bấm Phê duyệt mở hộp xác nhận ghi tên tenant và báo đề nghị đang mở sẽ bị huỷ (nếu có); bấm Phê duyệt lần nữa mới áp. Nút Phê duyệt trong hộp xác nhận cũng đỏ đặc. Đã ghi vào PRD-A (quyết định 41, Quy tắc 11) và PRD-B (quyết định 24, Quy tắc 14) khi gom luật 01/12/2026 (TRANG-THAI X8).
- Nguồn gốc: quyết định 12, 14, 15; giải E7.
- Kịch bản: B10.4.1, B10.4.2.

**Quy tắc 8 — Góc người gửi**
- Phát biểu:
  - Tab Của tôi liệt kê mọi đề nghị mình gửi.
  - Bị trả lại thì:
    - dòng có nhãn "Cần sửa";
    - hộp hiện lý do trả lại ở đầu thân hộp và câu B11.10;
    - nút "Mở lại để sửa" đưa nội dung về giỏ của tenant (PRD-B), rồi mở trang tenant.
  - Gửi lại chính đề nghị đó thì giữ nguyên đề nghị, thêm sự kiện "Gửi lại", trạng thái về Chờ duyệt, hạn tính lại từ lúc gửi lại `[ĐỐI CHIẾU]`.
  - Không gửi được đề nghị mà mọi dòng có Mới bằng Hiện tại (câu B11.12).
  - Đề nghị bị huỷ do tenant Ngưng sử dụng: trạng thái Đã huỷ, câu B11.11.
- Nguồn gốc: S3, S8; PRD-A Quy tắc 9; lỗi cũ "không hướng dẫn bước tiếp", "không đổi gì vẫn gửi được".
- Kịch bản: B10.5.1–B10.5.4.

**Quy tắc 9 — Hai người cùng xử lý một đề nghị**
- Phát biểu:
  - Người duyệt bấm một quyết định trên đề nghị đã được người khác xử lý, đã rút, hết hạn hoặc bị huỷ thì quyết định không được ghi.
  - Hộp lý do đóng; hộp chi tiết mở lại với nội dung mới (thấy trạng thái người kia đã đặt) và câu B11.13 với tên người và thời điểm ở đầu hộp.
  - Lý do đã gõ hiện trong một ô chỉ đọc ngay dưới câu B11.13, để người duyệt sao chép nếu cần.
- Nguồn gốc: em đề xuất; cách giữ lý do theo nguyên mẫu v4 (nghiệm thu 30/11/2026).
- Kịch bản: B10.4.7.

**Quy tắc 9b — Quyết định không ghi được**
- Phát biểu:
  - Phê duyệt, Trả lại, Từ chối, Rút, Thử lại thi hành mà không ghi được (mất kết nối, hết phiên đăng nhập, backend lỗi) thì trạng thái đề nghị **không đổi**.
  - Có hộp đang mở (hộp lý do, hộp xác nhận) thì hộp giữ nguyên, lý do đã gõ còn nguyên; hiện câu B11.30 trong hộp. Bấm từ dòng (Phê duyệt, Từ chối trên dòng) thì hiện thông báo nổi B11.30, dòng giữ nguyên.
  - Hết phiên đăng nhập: câu B11.31; sau khi đăng nhập lại, người dùng làm lại thao tác. Lý do đã gõ không được giữ qua lần đăng nhập lại `[ĐỐI CHIẾU]`.
  - Không có thông báo thành công (B11.9, B11.19) khi quyết định chưa ghi.
- Nguồn gốc: em đề xuất sau chấm Happy Hogan 03/12 (lỗi C4); cùng nguyên tắc "trạng thái không đổi khi không ghi" của Quy tắc 9.
- Kịch bản: B10.4.10–B10.4.12.

**Quy tắc 10 — Đề nghị của ca: quyền xem và che dữ liệu (lát 2)**
- Phát biểu:
  - Dòng và hộp của nhóm Ca xung đột chỉ hiện với vai trò Xử lý ca và Duyệt ca. Vai trò khác không thấy dòng, không thấy loại trong bộ lọc, và số đếm không tính các đề nghị này.
  - Trên dòng: chỉ mã ca, loại ca, loại đề nghị. Không có tên app, số điện thoại, căn cước hay tên khách.
  - Trong hộp, khối tóm tắt ca:
    - mã OneID của các tài khoản liên quan;
    - tên che bớt;
    - số điện thoại giữ 2 số đầu và 2 số cuối, căn cước giữ 4 số cuối, như trang ca (quyết định 21; QC 02/12);
    - app liên quan tới xung đột (PRD-D Quy tắc 7); không có "Xem mọi ứng dụng" trong hộp;
    - mức xác thực.
  - Muốn xem đầy đủ thì "Mở trong trang nguồn", theo quyền của trang ca (PRD-D).
  - Mỗi lần mở hộp đề nghị của ca ghi một dòng nhật ký truy cập: người, thời điểm, đề nghị. Mở trang ca cũng ghi (PRD-D Quy tắc 7). Nơi lưu và thời gian lưu: `[ĐỐI CHIẾU]`.
  - Người duyệt phải khác người gửi. Vai trò duyệt (Duyệt ca) khác vai trò gửi (Xử lý ca), như đã thấy trên QC 02/12 (quyết định 19); `[ĐỐI CHIẾU]` BR-014.
- Nguồn gốc: quyết định 2, 10; checklist A3.
- Kịch bản: B10.6.1, B10.6.2, B10.6.6.

**Quy tắc 11 — Duyệt và thi hành tách nhau (đề nghị của ca) `[scheduled phase sau]`**
- Từ quyết định 43, chỉ đề nghị của ca có thi hành. Secret client AuthOM duyệt là áp ngay. Quy tắc này giữ làm hướng cho phase sau.
- Phát biểu:
  - Với thẻ có thi hành, người duyệt chỉ bấm Phê duyệt. Đề nghị chuyển Đã duyệt, hệ thống tự thi hành, trạng thái thi hành là Đang thi hành.
  - Thi hành xong → Đã áp dụng. Thi hành không thành → Thi hành lỗi, kèm câu nghiệp vụ về lý do (không có mã lỗi kỹ thuật) và nút "Thử lại thi hành".
  - "Thử lại thi hành": người có vai trò Duyệt ca bấm được, không cần là người đã duyệt (quyết định 13). Mỗi lần bấm ghi sự kiện "Thử lại thi hành" vào lịch sử. Thử lại không làm hai lần thao tác đã thành `[ĐỐI CHIẾU]`.
  - Thử lại chỉ được nhận khi đề nghị đang **Thi hành lỗi**. Bấm khi đề nghị đã Đang thi hành, Đã áp dụng hoặc Đã thay thế (người khác vừa bấm, hoặc bấm hai lần) thì không ghi; hộp mở lại với trạng thái mới và câu B11.13, như Quy tắc 9. Khi đang Đang thi hành, nút Thử lại tắt.
  - **Tối đa 3 lần Thử lại** cho một đề nghị (giả định mặc định, Jarvis quyết theo uỷ quyền POC 03/12, chưa có nguồn; `[ĐỐI CHIẾU]` đội OneID Core). Lần thử thứ 3 không thành thì nút Thử lại tắt, hộp hiện câu B11.32; ca giữ ở người phụ trách, người phụ trách có thể "Gửi đề nghị khác" như quyết định 20.
  - Thi hành lỗi do dữ liệu: người phụ trách ca bấm "Gửi đề nghị khác" trên trang ca; đề nghị cũ chuyển "Đã thay thế", hộp của nó không còn "Thử lại thi hành"; lịch sử thêm sự kiện "Thay thế" (quyết định 20).
  - Kiểu không có thi hành (thẻ cột Thi hành = Không, ví dụ Chặn): Phê duyệt là có hiệu lực, không có trạng thái thi hành, câu B11.9 dòng đầu (quyết định 22).
  - Trang ca không còn nút duyệt. Trang ca hiện trạng thái đề nghị và thi hành, kèm Xem mở hộp này (X7). Vòng đời ca, nút trên trang ca, Thử lại trên trang ca: gói PRD-D Quy tắc 1, 4.
- Nguồn gốc: quyết định 6, 13, 43; giải E12, E13.
- Kịch bản: B10.6.3–B10.6.5.

**Quyền vai trò × hành động**

| Hành động | Cấu hình hệ thống | Quản trị nội dung | Xử lý ca | Duyệt ca |
|---|---|---|---|---|
| Xem đề nghị nhóm Ứng dụng, Cấu hình dùng chung, Tra cứu & nhật ký | Có | Có | Có | Có |
| Xem đề nghị nhóm Ca xung đột | Không | Không | Có | Có |
| Gửi đề nghị loại của tenant (nhóm Ứng dụng) | Có | Không | Không | Không |
| Duyệt đề nghị loại của tenant (nhóm Ứng dụng, không phải của mình) | Có | Không | Không | Không |
| Gửi / duyệt phát hành nội dung | Không | Có (người duyệt khác người gửi) | Không | Không |
| Gửi đề nghị của ca | Không | Không | Có (người phụ trách ca; QC 02/12) | Không (QC 02/12) [ĐỐI CHIẾU] |
| Duyệt đề nghị của ca (không phải của mình) | Không | Không | Không | Có |
| Thử lại thi hành | Không | Không | Không | Có |
| Rút đề nghị | Chỉ người gửi, khi Chờ duyệt hoặc Bị trả lại | | | |

Một người có nhiều vai trò thì có hợp các quyền. Nhóm Cấu hình dùng chung giữ quyền hiện có `[ĐỐI CHIẾU]`.

**Vòng đời thực thể:** B4. Chuyển bị cấm và timeout: Quy tắc 2.

**Quy tắc hiện có bị ảnh hưởng:** B16.

### B7. Phụ thuộc giữa Epic

- PRD-A, PRD-B: dùng bảng thẻ (dòng Tenant) và khung hộp của gói này. Sau khi gói này chốt, hai gói bỏ nhãn `[scheduled luồng b]` ở phần khung hộp chi tiết.
- PRD-D Ca xung đột: kế thừa Quy tắc 10, 11; giữ kết luận ca và theo dõi thi hành.
- PRD-E2 Nội dung Mini App: điền thân hộp so sánh bản, quyết định X2.
- Epic chứa SCREEN-044, US-049 ở công ty: `[ĐỐI CHIẾU]`.

### B8. Dependencies & Integrations

| Hệ thống | Dùng cho | Khi lỗi |
|---|---|---|
| Backend Admin Portal (hàng chờ) | Bảng thẻ, vòng đời, số đếm | Hàng chờ không tải được: câu B11.14, nút Thử lại |
| OneID Core / IDRS | Thi hành đề nghị của ca (lát 2) | Thi hành lỗi, Thử lại thi hành (Quy tắc 11) |
| ECMP, Host Backend (JWKS) | Kiểm khi gửi đề nghị cấu hình (PRD-A, PRD-B) | Theo PRD-A, PRD-B; không đổi ở gói này |
| Nhật ký hệ thống | Nhật ký truy cập đề nghị của ca | `[ĐỐI CHIẾU]` |

### B9. Non-Functional Requirements

| NFR | Mức | Nguồn |
|---|---|---|
| Thời gian tải hàng chờ, mở hộp | `[ĐỐI CHIẾU]` NFR đã duyệt | `docs/architecture/nfr.md` |
| Số đếm menu | Cập nhật ngay sau thao tác của chính người dùng; người khác thao tác thì cập nhật khi tải trang `[ĐỐI CHIẾU]` có làm mới định kỳ không | Lỗi cũ đã đóng |
| Trạng thái | Có chữ và biểu tượng, không chỉ màu | S12 |
| Tooltip, hạn | Hiện khi rê chuột và khi Tab tới | PRD-A quyết định 32 |
| Nhật ký truy cập đề nghị của ca | Ghi 100% lần mở hộp; thời gian lưu `[ĐỐI CHIẾU]` | Quyết định 10 |
| Thử lại thi hành | Không làm hai lần thao tác đã thành; chỉ nhận khi Thi hành lỗi (Quy tắc 11) | Điều kiện khả thi 3 |

### B10. Kịch bản nghiệm thu nghiệp vụ

Dữ liệu mẫu (giả):
- **Người dùng:**
  - Anh Nam: Cấu hình hệ thống, người gửi.
  - Chị Lan, anh Bình: Cấu hình hệ thống, người duyệt.
  - Chị Hoa: Quản trị nội dung.
  - Anh Tuấn: Xử lý ca.
  - Chị Mai, anh Đức: Duyệt ca.
  - Anh Tú: Chỉ đọc (xem mọi đề nghị không thuộc ca, không gửi, không duyệt).
- **Tenant:** "Cafe Demo" (`cafe-demo`), "Shop Demo" (`shop-demo`), "Sách Demo" (`sach-demo`). Mỗi tenant có tối đa một đề nghị cấu hình hoặc Kích hoạt đang mở (PRD-A Quy tắc 9).
- **Ca:** ca 1024 loại "Cùng số, hai căn cước khác nhau". Số điện thoại giả 0912 345 678, căn cước giả 001 090 123 789.
- **Hạn** mặc định 7 ngày.
- **Hàng chờ của chị Lan lúc 10:00 ngày 01/12:**
  - (a) Đề nghị cấu hình Cafe Demo, anh Nam gửi 30/11 09:00, có dòng chấm điểm IDRS.
  - (b) Kích hoạt Shop Demo, anh Nam gửi 25/11 11:00.
  - (c) Đề nghị cấu hình Sách Demo (chỉ đổi Deeplink), chị Lan gửi 30/11 14:00.
  - (d) Phát hành nội dung Cafe Demo, chị Hoa gửi 29/11 16:00.
  - (e) Đề nghị Tách ca 1024, của anh Tuấn.

**B10.1 Hàng chờ và tab**

| # | Nhãn | Bối cảnh | Hành động | Kết quả nhìn thấy được |
|---|---|---|---|---|
| 10.1.1 | Happy | Dữ liệu mẫu | Chị Lan mở Yêu cầu phê duyệt | Vào tab Chờ duyệt; có (a), (b), (c), (d); không có (e). Dòng (a), (b) có nút quyết định; dòng (c) (chị là người gửi) và (d) (chị không có vai trò Quản trị nội dung) chỉ có "Xem". Menu ghi 2 |
| 10.1.2 | Happy | Như trên | Chị Lan mở tab Của tôi | Có (c), trạng thái Chờ duyệt |
| 10.1.3 | Happy | Như trên | Chị Lan mở tab Tất cả | Có (a), (b), (c), (d); không có (e) |
| 10.1.4 | Alt | Hệ thống không còn đề nghị nào Chờ duyệt | Chị Hoa (Quản trị nội dung) mở trang | Tab Chờ duyệt trống, câu B11.2 "Không còn đề nghị nào chờ duyệt."; không có nút "Xoá bộ lọc"; menu không có số |
| 10.1.5 | Happy | Chị Lan vừa Phê duyệt (b) | Nhìn menu | Menu ghi 1 ngay, không cần tải lại |
| 10.1.6 | Happy | Tab Chờ duyệt | Xem dòng (a) và (b) | Mỗi dòng có "Xem", "Từ chối", "Phê duyệt"; không có "Trả lại". Dòng (a) ghi "3 thay đổi", dòng (b) ghi "Kích hoạt" ở cột Thay đổi; cột Loại của cả hai ghi "Cấu hình" |
| 10.1.7 | Happy | Như trên | Chị Lan bấm Phê duyệt trên dòng (b) | Áp ngay, câu B11.9; dòng rời tab Chờ duyệt |
| 10.1.8 | Alt | Như trên | Chị Lan bấm Phê duyệt trên dòng (a) (Rủi ro cao) | Mở hộp xác nhận B11.7 với câu tác động chấm điểm IDRS; chưa áp cho tới khi bấm Phê duyệt trong hộp xác nhận |
| 10.1.9 | Alt | Như trên | Chị Lan bấm Từ chối trên dòng (b) | Mở hộp lý do "Từ chối đề nghị"; dưới 10 ký tự thì nút xác nhận tắt |
| 10.1.10 | Alt | Tab Tất cả | Xem dòng (a) | Chỉ có "Xem" |
| 10.1.11 | Happy | Anh Tú, vai trò Chỉ đọc | Anh Tú mở Yêu cầu phê duyệt | Vào tab Chờ duyệt; có (a), (b), (c), (d), mỗi dòng chỉ "Xem"; menu không có số |
| 10.1.12 | Happy | Chị Lan, tab Của tôi | Xem tiêu đề cột | Không có cột "Người gửi"; dòng (c) vẫn đủ các cột khác |
| 10.1.13 | Happy | Chị Lan, tab Tất cả | Xem cột Người gửi | Dòng (c) ghi "Chị Lan (bạn)"; dòng (a), (b) ghi "Anh Nam", không có "(bạn)" |
| 10.1.14 | Alt | Anh Tú chưa gửi đề nghị nào | Anh Tú mở tab Của tôi | Bảng trống, câu B11.33 "Chưa gửi đề nghị nào." |

**B10.2 Sắp xếp, lọc, hạn**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.2.1 | Happy | Dữ liệu mẫu, tab Chờ duyệt | Xem thứ tự | (c), (a), (d), (b), theo giờ gửi mới nhất trước. Ô Sắp xếp ghi "Mới nhất trước" |
| 10.2.1b | Alt | Như trên | Chọn Sắp xếp "Ưu tiên (rủi ro, hạn)" | (a) đứng trước (b) vì Rủi ro cao, dù (b) hạn gần hơn |
| 10.2.2 | Happy | Như trên | Mở ô Nhóm, rồi lọc Nhóm = Ứng dụng, mở danh sách Loại | Ô Nhóm có Tất cả · Ứng dụng · Cấu hình dùng chung · Tra cứu & nhật ký (không có Ca xung đột vì chị Lan không có vai trò ca). Loại gồm Cấu hình khởi chạy, Đề nghị cấu hình, Kích hoạt, Ngưng sử dụng, Phát hành nội dung Mini App, Phát hành màn giới thiệu host app, Phát hành cấu hình ưu đãi |
| 10.2.2b | Alt | Như trên | Lọc Nhóm = Cấu hình dùng chung, chọn Loại = Xoay khoá định danh | Bảng trống, câu B11.20 và nút "Xoá bộ lọc" (loại có thẻ nhưng chưa có đề nghị, quyết định 36) |
| 10.2.3 | Happy | Tab Tất cả | Lọc Trạng thái = Bị trả lại | Mọi dòng ra đều có huy hiệu "Bị trả lại" |
| 10.2.4 | Edge | (b) hết hạn 11:00 02/12; (a) hết hạn 09:00 07/12; giờ hiện tại 10:00 01/12 | Xem cột Hạn | (b) "Còn 1 ngày"; (a) "Còn 5 ngày" |
| 10.2.4b | Edge | Như trên, giờ hiện tại 12:00 01/12 (thứ Ba) | Xem cột Hạn của (b) | "Còn 23 giờ", chữ đỏ |
| 10.2.4d | Edge | Giờ hiện tại 10:00 04/12/2026 (thứ Sáu). (f) hết hạn 09:00 07/12 (thứ Hai); (g) hết hạn 11:00 08/12 (thứ Ba) | Xem cột Hạn | (f) "Còn 2 ngày", chữ đỏ (phần còn lại trong ngày làm việc: 14 giờ thứ Sáu + 9 giờ thứ Hai = 23 giờ ≤ 24 giờ); (g) "Còn 4 ngày", chữ thường (14 + 24 + 11 = 49 giờ). Sổ Ca xung đột cùng luật màu (quyết định 39) |
| 10.2.4c | Alt | Như trên | Rê chuột vào ô Hạn của (b) | Tooltip "Hết hạn 02/12/2026 11:00" |
| 10.2.5 | Alt | Tab Chờ duyệt đã chọn "Mới nhất trước" và đang ở trang 2 | Bấm sang trang 1 | Ô Sắp xếp vẫn "Mới nhất trước" |
| 10.2.6 | Alt | Tab Tất cả, chị Lan | Lọc Nhóm = Ứng dụng, Loại = Cấu hình | Ra (a), (b), (c); không ra (d). Thanh công cụ không có ô "Nhóm cấu hình thay đổi" (quyết định 50) |
| 10.2.7 | Happy | Tab Tất cả, chị Lan | Gõ "shop" vào ô tìm | Ra (b) (Shop Demo); không ra (a), (c) |
| 10.2.8 | Happy | Tab Tất cả, chị Lan | Gõ "Nam" vào ô tìm | Ra (a), (b) (anh Nam gửi) |
| 10.2.9 | Error | Tab Tất cả, chị Lan (không có vai trò ca) | Gõ "1024" vào ô tìm | Không ra (e); câu B11.20 và nút "Xoá bộ lọc". Gợi ý ô tìm là câu lát 1 (B11.24) |
| 10.2.10 | Happy | Tab Chờ duyệt, chị Lan | Xem thanh công cụ | Có ô tìm, Nhóm, Loại, Trạng thái, Ngày gửi, Sắp xếp; không có ô Rủi ro. Dòng (a) vẫn có huy hiệu Rủi ro cao |
| 10.2.11 | Happy | Tab Tất cả, chị Lan | Lọc Gửi từ ngày 30/11 đến 30/11 | Còn (a) (gửi 30/11 09:00) và (c) (gửi 30/11 14:00) |
| 10.2.12 | Alt | Tab Tất cả | Lọc Trạng thái = Đã huỷ khi không có đề nghị nào Đã huỷ | Bảng trống, câu B11.20 và nút "Xoá bộ lọc" |
| 10.2.14 | Happy | Tab Chờ duyệt của chị Lan còn (a), (b), (c); (d) đã duyệt; chị lọc Nhóm = Ứng dụng, Loại = Nội dung | Xem bảng | Bảng trống, câu B11.20 "Không có đề nghị nào khớp bộ lọc.", nút "Xoá bộ lọc"; không có câu B11.2 |
| 10.2.15 | Happy | Như 10.2.14 | Bấm "Xoá bộ lọc" | Nhóm, Loại về "Tất cả"; (a), (b), (c) hiện lại; vẫn ở tab Chờ duyệt, ô Sắp xếp giữ nguyên |
| 10.2.16 | Happy | Tab Tất cả, chị Lan; (a) đã Đã duyệt, có Rủi ro cao; (b) Chờ duyệt, không Rủi ro cao | Chọn Sắp xếp "Ưu tiên (rủi ro, hạn)" | (b) đứng trước (a) vì đang Chờ duyệt |
| 10.2.17 | Edge | Máy cài tiếng Anh | Mở ô "Gửi từ ngày", chọn ngày 30 tháng 11 trên lịch | Ô hiện "30/11/2026", không hiện "11/30/2026" |
| 10.2.18 | Error | Tab Tất cả | Gõ "31/02/2026" vào "Gửi từ ngày" | Ô viền đỏ, câu B11.35; danh sách chưa lọc |
| 10.2.19 | Happy | Dữ liệu mẫu | Xem cột Gửi lúc của (a) và đầu hộp (a) | Cùng một kiểu "30/11/2026 09:00" |
| 10.2.20 | Happy | Tab Tất cả, 16 đề nghị, màn 1366 × 768 | Cuộn danh sách xuống cuối | Tiêu đề trang, nút chọn tab, thanh công cụ và hàng tiêu đề cột đứng yên; chỉ các dòng cuộn |
| 10.2.21 | Happy | Như trên | Bấm "Của tôi" trên nút chọn tab | Danh sách đổi sang tab Của tôi; thanh công cụ vẫn một hàng ở 1440 |
| 10.2.13 | Error | Backend hàng chờ không phản hồi | Chị Lan mở Yêu cầu phê duyệt | Câu B11.14, nút "Thử lại"; bấm khi backend đã phản hồi thì danh sách hiện |

**B10.3 Hộp chi tiết**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.3.1 | Happy | Tab Chờ duyệt | Chị Lan bấm Xem ở (a) | Đầu hộp: "Cấu hình · Đề nghị cấu hình", "Cafe Demo (cafe-demo)", Chờ duyệt, Rủi ro cao, "Anh Nam · Cấu hình hệ thống", gửi 30/11/2026 09:00, hết hạn 07/12/2026 09:00 (còn 5 ngày). Có lý do gửi, bảng Trường · Hiện tại · Mới (có dòng chấm điểm IDRS), lịch sử 1 dòng "Gửi đề nghị". Khối "Chấm điểm IDRS" theo PRD-B Quy tắc 16: dòng kiểm X1, bảng 11 tham số "Phiên bản N (lúc gửi)" · "Giá trị đề nghị". Chân hộp: Từ chối · Trả lại · Phê duyệt |
| 10.3.2 | Happy | Như trên | Bấm "Mở trong trang nguồn" | Tab trình duyệt mới mở trang Cafe Demo ở tab chứa nhóm Liên kết & IDRS; hộp ở tab cũ vẫn mở |
| 10.3.3 | Happy | Chị Lan mở (c) ở tab Chờ duyệt hoặc Của tôi | Xem chân hộp | Không có Phê duyệt, Trả lại, Từ chối; có Rút; câu B11.5 |
| 10.3.4 | Happy | Chị Lan mở (b) | Xem hộp | Chân hộp chỉ Từ chối · Phê duyệt; thân hộp có checklist chặng 1 |
| 10.3.5 | Happy | Chị Lan mở (d) ở tab Tất cả | Xem hộp | Cùng khung; không có nút quyết định vì chị không có vai trò Quản trị nội dung |
| 10.3.6 | Edge | Đề nghị đã bị trả lại một lần rồi gửi lại | Mở hộp | Lịch sử: Gửi đề nghị · Trả lại (có "Lý do trả lại") · Gửi lại |
| 10.3.7 | Alt | (c) đã bị chị Lan rút (Đã rút) | Chị Lan mở (c) ở tab Của tôi | Không có câu B11.5, không có nút Rút; lịch sử có "Rút" kèm "Lý do rút" |
| 10.3.8 | Alt | Đề nghị của anh Nam Bị từ chối | Anh Nam mở ở tab Của tôi | Không có câu B11.5; lịch sử có "Từ chối" kèm người từ chối và "Lý do từ chối" |

**B10.4 Quyết định**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.4.1 | Happy | Hộp (a) | Bấm Phê duyệt | Hộp xác nhận B11.7, câu tác động B11.8 cho chấm điểm IDRS; bấm Phê duyệt → (a) Đã duyệt, câu B11.9 |
| 10.4.2 | Alt | Hộp (b) (không Rủi ro cao) | Bấm Phê duyệt | Áp ngay, không có hộp xác nhận; câu B11.9 |
| 10.4.3 | Happy | Hộp lý do Trả lại của (a) đã gõ 25 ký tự | Bấm xác nhận Trả lại | (a) Bị trả lại; lịch sử thêm "Trả lại" kèm "Lý do trả lại"; câu B11.19 |
| 10.4.4 | Error | Hộp lý do Từ chối | Gõ 5 ký tự | Bộ đếm "5/1000", nút Từ chối tắt |
| 10.4.5 | Edge | Hộp lý do Trả lại đã gõ 30 ký tự | Bấm Quay lại, mở lại Trả lại | Ô lý do trống |
| 10.4.6 | Edge | Hộp (b) Kích hoạt | Tìm nút Trả lại | Không có |
| 10.4.7 | Error | Chị Lan và anh Bình cùng mở (a); anh Bình Phê duyệt trước, lúc 10:05 | Chị Lan bấm Từ chối và xác nhận | Không ghi; câu B11.13 "…đã được Bình xử lý lúc 10:05…"; hộp tải lại thấy Đã duyệt |
| 10.4.8 | Alt | Hộp Ngưng sử dụng Shop Demo, khi đang có (b) mở | Bấm Phê duyệt | Hộp xác nhận B11.7 với câu tác động B11.8 dòng Ngưng sử dụng (có vế đề nghị đang chờ bị huỷ). Không đếm số đề nghị (quyết định 18) |
| 10.4.9 | Happy | Hộp xác nhận của 10.4.8 đang mở | Bấm Phê duyệt (đỏ) | Shop Demo Ngưng sử dụng; (b) Đã huỷ, người thực hiện "Hệ thống" |
| 10.4.10 | Error | Hộp lý do Từ chối của (b) đã gõ 20 ký tự; mất kết nối | Bấm xác nhận Từ chối | (b) vẫn Chờ duyệt; hộp lý do còn mở, lý do còn nguyên; câu B11.30 |
| 10.4.11 | Error | Tab Chờ duyệt; mất kết nối | Chị Lan bấm Phê duyệt trên dòng (b) | (b) vẫn Chờ duyệt, dòng còn ở tab; thông báo nổi B11.30; không có câu B11.9 |
| 10.4.12 | Error | Phiên đăng nhập của chị Lan đã hết | Chị Lan bấm Phê duyệt trong hộp (b) | (b) vẫn Chờ duyệt; câu B11.31 |

**B10.5 Người gửi**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.5.1 | Happy | (a) Bị trả lại | Anh Nam mở tab Của tôi | Dòng (a) nhãn "Cần sửa"; hộp hiện lý do trả lại ở đầu và câu B11.10; nút "Mở lại để sửa", "Rút" |
| 10.5.2 | Happy | Như trên | Bấm "Mở lại để sửa" | Nội dung về giỏ của Cafe Demo, mở trang tenant; giỏ có các dòng của (a) |
| 10.5.3 | Happy | (c) Chờ duyệt | Chị Lan bấm Rút, gõ lý do 15 ký tự | (c) Đã rút; lịch sử ghi "Lý do rút", không có chữ "trả lại" |
| 10.5.4 | Edge | (b) Chờ duyệt, tới 11:00 02/12 chưa ai quyết | Hệ thống (không ai bấm) | (b) Đã hết hạn; lịch sử dòng "Hết hạn", người thực hiện "Hệ thống" |
| 10.5.5 | Error | Anh Nam gửi lại (a) mà không đổi dòng nào so với giá trị đang hiệu lực | Bấm gửi | Không gửi được; câu B11.12 |

**B10.6 Đề nghị của ca (lát 2)**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.6.1 | Happy | (e) Chờ duyệt | Chị Mai (Duyệt ca) mở tab Chờ duyệt | Có (e); dòng ghi "Ca xung đột · Tách · ca 1024", không có tên app hay số điện thoại |
| 10.6.2 | Happy | Như trên | Chị Mai mở hộp (e) | Khối tóm tắt ca: số điện thoại "09******78", căn cước "********3789"; chỉ app liên quan tới xung đột, không có "Xem mọi ứng dụng"; nhật ký truy cập thêm 1 dòng (chị Mai, thời điểm, (e)) |
| 10.6.3 | Happy | Như trên | Chị Mai Phê duyệt (Rủi ro cao, quyết định 15), xác nhận | (e) Đã duyệt · Đang thi hành; sau đó Đã duyệt · Đã áp dụng. Trang ca 1024 hiện cùng trạng thái, không có nút duyệt |
| 10.6.4 | Error | Thi hành (e) không thành | Xem hộp | Đã duyệt · Thi hành lỗi; câu B11.15; nút "Thử lại thi hành" |
| 10.6.5 | Alt | Như 10.6.4, chị Mai nghỉ | Anh Đức (Duyệt ca) bấm Thử lại thi hành | Đang thi hành → Đã áp dụng; lịch sử ghi "Thử lại thi hành · Đức" |
| 10.6.6 | Error | Chị Lan (Cấu hình hệ thống) mở tab Tất cả, lọc Nhóm | Xem danh sách | Không có nhóm Ca xung đột; không có dòng (e) |
| 10.6.7 | Happy | (e) Chờ duyệt | Chị Mai bấm Từ chối, lý do 20 ký tự | (e) Bị từ chối; không có trạng thái thi hành |
| 10.6.8 | Alt | (e) Đã duyệt · Thi hành lỗi; anh Tuấn gửi đề nghị Gộp cho cùng ca từ trang ca (PRD-D B10.5.3) | Chị Mai mở hộp (e) | Huy hiệu "Đã duyệt" · "Đã thay thế"; không có "Thử lại thi hành"; lịch sử có "Thay thế"; tab Chờ duyệt có đề nghị Gộp mới |
| 10.6.9 | Alt | Đề nghị Chặn tài khoản ứng dụng của ca 1025, anh Tuấn gửi | Chị Mai Phê duyệt trên dòng | Áp ngay, không hộp xác nhận; câu "Đã phê duyệt. Thay đổi đã có hiệu lực."; không có trạng thái thi hành |
| 10.6.10 | Error | (e) Chờ duyệt | Anh Tuấn (người gửi, Xử lý ca) mở tab Chờ duyệt | Có (e), dòng chỉ "Xem"; chân hộp chỉ "Rút" và câu B11.5 (quyết định 41) |
| 10.6.11 | Error | (e) Thi hành lỗi; chị Mai và anh Đức cùng mở hộp; chị Mai bấm Thử lại thi hành lúc 10:05 | Anh Đức bấm Thử lại thi hành | Không ghi lần thứ hai; câu B11.13 "…đã được Mai xử lý lúc 10:05…"; hộp thấy Đang thi hành, nút Thử lại tắt; lịch sử chỉ một dòng "Thử lại thi hành" |
| 10.6.12 | Error | (e) đã Thử lại 3 lần, lần 3 vẫn Thi hành lỗi | Chị Mai mở hộp (e) | Không có nút Thử lại thi hành (tắt); câu B11.32; lịch sử có 3 dòng "Thử lại thi hành" |

### B11. Câu chữ hiển thị (đã duyệt 02/12/2026)

| # | Màn / tình huống | Câu nguyên văn | Kịch bản |
|---|---|---|---|
| 11.1 | Tab, ô sắp xếp | Tab "Chờ duyệt" · "Của tôi" · "Tất cả". Sắp xếp: "Ưu tiên (rủi ro, hạn)" · "Hạn gần nhất trước" · "Mới nhất trước" · "Cũ nhất trước" | 10.1.1, 10.2.1 |
| 11.2 | Tab Chờ duyệt trống (không lọc) | "Không còn đề nghị nào chờ duyệt." | 10.1.4 |
| 11.3 | Trạng thái | "Chờ duyệt" · "Bị trả lại" · "Đã duyệt" · "Bị từ chối" · "Đã rút" · "Đã hết hạn" · "Đã huỷ". Thi hành: "Đang thi hành" · "Đã áp dụng" · "Thi hành lỗi" · "Đã thay thế" | 10.2.3, 10.6.8 |
| 11.4 | Hạn | "Còn N ngày" · "Còn N giờ" · tooltip "Hết hạn dd/mm/yyyy HH:mm" | 10.2.4 |
| 11.5 | Người gửi xem đề nghị của mình đang Chờ duyệt | "Anh là người gửi đề nghị này nên không duyệt được. Người khác có quyền duyệt sẽ xử lý." | 10.3.3 |
| 11.6 | Tiêu đề hộp lý do | "Trả lại đề nghị" · "Từ chối đề nghị" · "Rút đề nghị"; nhãn "Lý do"; bộ đếm "N/1000"; gợi ý "Tối thiểu 10 ký tự" | 10.4.3, 10.4.4 |
| 11.7 | Tiêu đề hộp xác nhận Rủi ro cao | "Phê duyệt đề nghị rủi ro cao?" · nút "Phê duyệt", "Quay lại" | 10.4.1 |
| 11.8 | Câu tác động | Chấm điểm IDRS: "Tham số chấm điểm mới áp dụng ngay cho mọi lượt chấm điểm của <tên tenant>." · Ngưng sử dụng: "Khách sẽ không mở được Mini App <tên tenant>. Đề nghị kích hoạt đang chờ của tenant sẽ bị huỷ." (không có đề nghị Kích hoạt chờ duyệt thì bỏ câu sau; quyết định 51) · Tách: "Tài khoản sẽ được tách khỏi OneID hiện tại ngay sau khi duyệt." · Gộp: "Hai OneID sẽ được gộp làm một ngay sau khi duyệt." | 10.4.1, 10.4.8, 10.6.3 |
| 11.9 | Phê duyệt xong | "Đã phê duyệt. Thay đổi đã có hiệu lực." · loại có thi hành (đề nghị của ca, phase sau): "Đã phê duyệt. Hệ thống đang thi hành." | 10.4.2, 10.6.3 |
| 11.10 | Người gửi, đề nghị Bị trả lại | "Đề nghị bị trả lại và cần sửa. Bấm nút Mở lại để sửa, chỉnh nội dung rồi gửi lại." | 10.5.1 |
| 11.11 | Đề nghị bị huỷ (dùng lại PRD-A) | "Đề nghị đã bị huỷ vì tenant đã ngưng sử dụng." | 10.4.8 |
| 11.12 | Đề nghị không có thay đổi | "Đề nghị chưa có thay đổi nào so với cấu hình đang hiệu lực." | 10.5.5 |
| 11.13 | Người khác đã xử lý | "Đề nghị này đã được <tên> xử lý lúc HH:mm. Quyết định của anh không được ghi nhận." | 10.4.7 |
| 11.14 | Hàng chờ không tải được | "Chưa tải được danh sách đề nghị. Thử lại." | 10.2.13 |
| 11.15 | Thi hành lỗi | "Chưa thi hành được: <lý do nghiệp vụ>. Bấm Thử lại thi hành, hoặc báo đội kỹ thuật nếu lỗi lặp lại." | 10.6.4 |
| 11.16 | Nút | "Xem" · "Mở trong trang nguồn" · "Phê duyệt" · "Trả lại" · "Từ chối" · "Rút" · "Mở lại để sửa" · "Thử lại thi hành" | — |
| 11.17 | Nhãn dòng Bị trả lại (Của tôi) | "Cần sửa" | 10.5.1 |
| 11.18 | Cột Thay đổi (quyết định 47) | "N thay đổi" · "Kích hoạt" · "Ngưng sử dụng" · "Xoay secret" · "Phát hành bản #N" · "Phát hành" | 10.1.6 |
| 11.19 | Sau Từ chối, Trả lại, Rút (lấy từ nguyên mẫu v3, v4) | "Đã từ chối đề nghị." · "Đã trả lại đề nghị cho <tên người gửi>." · "Đã rút đề nghị. Thay đổi trong đề nghị không được áp dụng." | 10.4.3, 10.5.3 |
| 11.20 | Danh sách trống vì đang lọc hoặc tìm (mọi tab) | "Không có đề nghị nào khớp bộ lọc." · nút "Xoá bộ lọc" | 10.2.9, 10.2.12, 10.2.14 |
| 11.21 | Khối đặc thù của Ngưng sử dụng trong hộp (chỉ khi có đề nghị Kích hoạt chờ duyệt, quyết định 51) | "Tenant đang có một đề nghị kích hoạt chờ duyệt. Đề nghị đó sẽ bị huỷ khi đề nghị ngưng sử dụng được duyệt." (cùng câu hộp gửi, PRD-A B11.11) · mỗi đề nghị sẽ huỷ một dòng "<loại> của <người gửi> · gửi lúc <thời điểm> · <trạng thái>" | 10.4.8 |
| 11.22 | Tiêu đề màn, đường dẫn | "Yêu cầu phê duyệt" · "Việc cần xử lý › Yêu cầu phê duyệt" | 10.1.1 |
| 11.23 | Nhãn bộ lọc | "Nhóm" · "Loại" · "Trạng thái" · "Gửi từ ngày" · "Đến ngày" · "Tìm" · "Sắp xếp"; lựa chọn rỗng "Tất cả" | 10.2.1, 10.2.2 |
| 11.24 | Ô tìm | Lát 1: "Tên, mã tenant hoặc người gửi". Lát 2 (người có vai trò ca): "Tên, mã tenant, mã ca hoặc người gửi" | 10.2.7–10.2.9 |
| 11.30 | Quyết định không ghi được | "Chưa ghi được quyết định. Kiểm tra kết nối rồi thử lại." | 10.4.10, 10.4.11 |
| 11.31 | Hết phiên đăng nhập khi quyết định | "Phiên đăng nhập đã hết. Anh đăng nhập lại rồi làm lại thao tác." | 10.4.12 |
| 11.32 | Hết lượt Thử lại thi hành | "Đã thử lại 3 lần nhưng chưa thi hành được. Báo đội kỹ thuật, hoặc người phụ trách ca gửi đề nghị khác." | 10.6.12 |
| 11.33 | Tab Của tôi trống (không lọc) | "Chưa gửi đề nghị nào." | 10.1.14 |
| 11.34 | Tab Tất cả trống (không lọc) | "Chưa có đề nghị nào." | — |
| 11.35 | Ô ngày gõ sai kiểu | "Nhập ngày theo dd/mm/yyyy." | 10.2.18 |
| 11.36 | Đề nghị của chính mình ở tab Tất cả | "<tên> (bạn)" | 10.1.13 |
| 11.37 | Ô ngày gộp trên thanh công cụ | "Ngày gửi: Tất cả" · "Ngày gửi: dd/mm/yyyy – dd/mm/yyyy"; trong khung: "Gửi từ ngày" · "Đến ngày" | 10.2.11 |
| 11.38 | Nhãn nguyên mẫu cho phần để phase sau (quyết định 40); không phải câu của sản phẩm | "Phase sau"; ô Nhóm: "Ca xung đột · Phase sau" | — |
| 11.39 | Tên nhóm trong ô lọc Nhóm, cột Nhóm (quyết định 35) | "Ứng dụng" · "Cấu hình dùng chung" · "Tra cứu & nhật ký" · "Ca xung đột" | 10.2.2 |
| 11.40 | Loại hiển thị (quyết định 47) | "Cấu hình" · "Nội dung" · "Ưu đãi" · "Consent"; đầu hộp "[Loại] · [tên cụ thể]", ví dụ "Cấu hình · Ngưng sử dụng" | 10.1.6, 10.3.1 |
| 11.41 | ~~Lựa chọn ô Nhóm cấu hình thay đổi~~ | Bỏ theo quyết định 50 (ô lọc đã bỏ). Giữ số câu để không đánh lại số | — |
| 11.25 | Tiêu đề cột hàng chờ | "Nhóm" · "Loại" · "Đối tượng" · "Thay đổi" · "Người gửi" · "Gửi lúc" · "Hạn" · "Trạng thái" · "Hành động" | 10.1.1 |
| 11.26 | Phân trang | "N đề nghị" · "Trang trước" · "Trang N/M" · "Trang sau" | — |
| 11.27 | Nhãn trong hộp | "Người gửi" · "Gửi lúc" · "Hết hạn" · "Lý do gửi" · "Thay đổi" · "Lịch sử đề nghị" · "Đóng" | 10.3.1 |
| 11.28 | Khối checklist trong hộp Kích hoạt | "Chặng 1 · Đủ để kích hoạt N/N Đạt" | 10.3.4 |
| 11.29 | Tên sự kiện lịch sử | "Gửi đề nghị" · "Trả lại" · "Gửi lại" · "Rút" · "Phê duyệt" · "Từ chối" · "Hết hạn" · "Huỷ"; lát 2 thêm "Thi hành lỗi" · "Thử lại thi hành" · "Đã áp dụng" · "Thay thế". Trùng tên với cột Sự kiện của Nhật ký trang tenant (PRD-B B11.29) | 10.3.6 |

Câu chữ đã duyệt 02/12/2026 (rà câu chữ chung A, B, C, E1; `04-ui-ux/2026-12-02_ra-cau-chu_ket-qua.md`), trừ: chữ thêm ở lát 2 sau đợt rà ("Đã thay thế", "Thay thế", vế loại có thi hành của B11.9, B11.15) và B11.30–B11.32 thêm 03/12 — rà câu chữ đợt 2 (`04-ui-ux/2026-12-03_ra-cau-chu_ket-qua.md`, Vision theo uỷ quyền POC; chờ anh duyệt ở review cuối). Xưng hô "anh" theo quy ước portal [ĐỐI CHIẾU]. Đợt sửa 09/12/2026 (quyết định 23–29): B11.2, B11.4, B11.20 sửa; B11.33–B11.36 thêm. B11.2, B11.20, B11.33, B11.34 lấy nguyên văn đề xuất của feedback MVP v13 dòng 14; B11.35, B11.36 Vision đặt; chờ anh final check.

### B12. Từ dùng trong tài liệu

| Từ | Nghĩa trong gói |
|---|---|
| Đề nghị | Một yêu cầu thay đổi chờ người thứ hai duyệt |
| Thẻ loại | Một dòng của bảng Quy tắc 1, khai báo mọi luật của một loại đề nghị |
| Hàng chờ | Trang Yêu cầu phê duyệt, ba tab |
| Rủi ro cao | Mức rủi ro của thẻ hoặc của nội dung đề nghị; bật xác nhận khi Phê duyệt |
| Thi hành | Bước hệ thống thực hiện thay đổi sau khi duyệt, chỉ với loại có thi hành |
| Trang nguồn | Trang tenant, trang nội dung hoặc trang ca nơi đề nghị phát sinh |

GLOSS hiện có cho các từ này: `[ĐỐI CHIẾU]`.

### B13. Persona và dữ liệu mẫu

- Người dùng là nhân sự vận hành nội bộ OneID theo vai trò: Cấu hình hệ thống, Quản trị nội dung, Xử lý ca, Duyệt ca. PERSONA tương ứng trong effective truth: `[ĐỐI CHIẾU]`. Nếu không có, ghi rõ trong brief là người dùng nội bộ ngoài danh sách persona.
- Dữ liệu mẫu: B10.

### B14. Industry Lens

| Trường | Nội dung |
|---|---|
| Ngành / bối cảnh | Nền tảng định danh dùng chung trong hệ sinh thái nhiều ứng dụng; vận hành nội bộ |
| Quy định liên quan | Luật 91/2025/QH15, NĐ 356/2025/NĐ-CP: chỉ người có nhiệm vụ được xử lý dữ liệu cá nhân của khách — `unverified-current-source` |
| Chuẩn ngành tham khảo | Duyệt hai người (maker-checker) cho thay đổi cấu hình; phân quyền theo vai trò; ghi nhật ký truy cập dữ liệu nhạy cảm |
| Sản phẩm tương tự | ServiceNow (phê duyệt chung), Okta Identity Governance, SailPoint (loại yêu cầu tập trung, rủi ro trong hàng chờ) — theo hiểu biết chung, chưa tra lại |
| Rủi ro đặc thù | Duyệt nhầm cấu hình đang chạy làm hỏng SSO hoặc liên kết của cả tenant; lộ việc khách có tài khoản ở app khác qua đề nghị của ca |

### B15. Rủi ro, Open Risks, Câu hỏi mở

**B15.1 Rủi ro**

| Rủi ro | Mức | Giảm thiểu |
|---|---|---|
| Backend không khai báo được loại tập trung | Trung bình | Bảng thẻ ở mức tài liệu, kiểm khi review (B6.1) |
| DPO không đồng ý hiện đề nghị của ca trên hàng chờ chung | Trung bình | Lát 2 tách riêng; có thể giữ đề nghị của ca ở tab riêng chỉ vai trò ca thấy |
| Thử lại thi hành làm hai lần | Cao nếu xảy ra | Điều kiện khả thi 3; chưa xác nhận thì Thử lại thành tạo việc cho kỹ thuật |
| Người duyệt thấy bước xác nhận phiền | Thấp | Chỉ áp cho Rủi ro cao; đo KPI thời gian quyết định |

**B15.2 Open Risks (chưa đo được)**
- Mọi baseline KPI (B3): PO OneID lấy số nền từ hàng chờ hiện có (3 tháng trước revamp) trước khi chốt brief ở công ty; không có dữ liệu thì đo 1 tháng sau phát hành lát 1 rồi đặt mục tiêu.
- Số đề nghị mỗi ngày và phân bố theo loại trên môi trường thật.

**B15.3 Câu hỏi mở**

| # | Câu hỏi | Hỏi ai | Đích |
|---|---|---|---|
| 1 | ~~Nút trên dòng~~ | Anh Hải | **Đã đóng 30/11:** Phê duyệt, Từ chối trên dòng; Trả lại trong hộp (quyết định 14) |
| 2 | ~~Mức rủi ro~~ | Anh Hải | **Đã đóng 30/11** (quyết định 15). Đội Ca xung đột xác nhận lại ở PRD-D |
| 3 | ~~Cách mở trang nguồn~~ | Anh Hải | **Đã đóng 30/11:** tab trình duyệt mới (quyết định 16) |
| 4 | ~~Bị trả lại có hết hạn không~~ | Anh Hải | **Đã đóng 09/12:** không hết hạn (quyết định 44) |
| 5 | Gửi lại đề nghị Bị trả lại: hạn tính lại từ đầu hay giữ hạn cũ? | Effective truth | Hoãn tới khi viết brief |
| 6 | Có thông báo ngoài portal khi có đề nghị mới, sắp hết hạn, thi hành lỗi không? | Anh Hải | Hoãn, ngoài lát 1 |
| 7 | Giới hạn số lần Thử lại thi hành: gói giả định 3 lần (Jarvis quyết theo uỷ quyền POC 03/12); đội OneID Core xác nhận con số và việc thử lại an toàn | Đội OneID Core | Hoãn tới khi viết brief |
| 8 | Tô đỏ theo ngày làm việc có tính ngày lễ không? Nếu có thì lịch lễ do ai khai, ở đâu (quyết định 39) | Anh Hải, đội vận hành | Không chặn phase 1: phase 1 tính thứ Hai đến thứ Sáu; hoãn tới khi viết brief |

### B16. Mã hiện có bị chạm (theo ảnh chụp 27/11 — kiểm lại toàn bộ ở công ty)

| Mã | Nội dung theo ảnh chụp | Gói này chạm thế nào |
|---|---|---|
| SCREEN-044 | Hàng chờ Yêu cầu phê duyệt | Tab, sắp xếp, lọc, hộp chi tiết |
| FR-032 | Hàng chờ chung | Bảng thẻ loại, vòng đời |
| US-049 | Gửi, theo dõi, duyệt đề nghị | Tab Chờ duyệt theo quyền; góc người gửi |
| BR-014 | Duyệt hai người | Vai trò duyệt khác vai trò gửi theo thẻ (đề nghị của ca) |
| US-080 | Chi tiết đề nghị chấm điểm IDRS | Khối đặc thù trong hộp đề nghị cấu hình |
| US-114 · FR-058 | Phê duyệt / Từ chối đề nghị sửa thông tin | Thành Đề nghị cấu hình, có Trả lại (X3) |
| US-112 | Sửa thông tin app | Qua giỏ (PRD-B) |
| SCREEN-047 · SCREEN-048 · US-042 | Xem ca, kết luận ca, thi hành | Duyệt rời khỏi trang ca; trạng thái thi hành tách riêng |
| SCREEN-041 · SCREEN-042 · AC-079 | Gửi duyệt phát hành nội dung | Vào nhóm Ứng dụng của bảng thẻ (quyết định 35) |

## C. Việc phải làm ở công ty

### C1. Cần đối chiếu effective truth

| # | Điều gói đang giả định | Theo ảnh chụp ngày | Kiểm ở đâu | Nếu khác thì ảnh hưởng mục nào |
|---|---|---|---|---|
| 1 | BR-014 cho phép vai trò duyệt khác vai trò gửi (Xử lý ca gửi, Duyệt ca duyệt) — QC 02/12 đã thấy đúng như vậy | 02/12 | Repo (BR-014, US-042) | Quy tắc 1 dòng ca, Quy tắc 10 |
| 2 | 20 loại đề nghị hiện có ứng với bảng thẻ như Quy tắc 1; nhóm của Tham số theo app và ba loại AuthOM | 28/11 | Repo, Confluence | Quy tắc 1, bộ lọc |
| 3 | Hạn chờ duyệt 7 ngày cho mọi loại; hạn của đề nghị ca | 28/11 | Repo | Quy tắc 1 cột Hạn, B10.2.4 |
| 4 | Danh sách kiểu đề nghị theo loại ca (QC 02/12: Tách, Gộp cho ca "Số ở OneID này, căn cước ở OneID khác"; "Chặn tài khoản ứng dụng" cho ca Gắn nhầm theo báo cáo); kiểu nào có thi hành kỹ thuật | 02/12 | Repo (US-042), QC | Quy tắc 1, quyết định 22 |
| 5 | Cách che số điện thoại, căn cước (QC 02/12: SĐT 2 số đầu, 2 số cuối; căn cước 4 số cuối) | 02/12 | Repo | Quy tắc 10, quyết định 21 |
| 6 | Nơi ghi và thời gian lưu nhật ký truy cập | — | Kiến trúc sư | Quy tắc 10, B9 |
| 7 | Thi hành đề nghị ca gọi lại an toàn | — | Đội OneID Core | Quy tắc 11 |
| 8 | Phát hành nội dung có bước thi hành riêng không | 27/11 | Repo (AC-079) | Quy tắc 1 dòng Nội dung |
| 9 | Thời điểm gửi và quyết định có trong Nhật ký để đo KPI | — | Repo, đội dữ liệu | B3 |
| 10 | Quyền hiện có của nhóm Cấu hình dùng chung | 28/11 | Repo | Quy tắc 1, bảng quyền |
| 11 | **Ảnh hưởng chéo từ PRD-E2 v1.0 (C1 dòng 6 của PRD-E2), chưa áp vào gói này:** dòng thẻ Nội dung (thao tác, Rủi ro theo nội dung, tự huỷ "Có", khối "Xem trước hai bản"); loại Nội dung không có Phê duyệt trên dòng; người gửi là người gửi lần gần nhất; thay bản nháp Bị trả lại đóng đề nghị "Đã rút" không qua hộp lý do; câu sau Phê duyệt riêng | Lab 03/12 | Gói PRD-E2 v1.0 | Quy tắc 1, 3, 5, 6, 8; B11.9, B11.21 |
| 12 | Khi hết phiên đăng nhập, lý do đã gõ có giữ lại được không | — | Repo, kỹ thuật | Quy tắc 9b |
| 13 | Giới hạn Thử lại thi hành 3 lần (giả định, Jarvis quyết theo uỷ quyền POC) | Lab 03/12 | Đội OneID Core | Quy tắc 11, B11.32, B10.6.12 |
| 14 | Kiểu ngày giờ "dd/mm/yyyy HH:mm" cho cả portal (quyết định 25) chưa áp vào câu chữ và kịch bản của các gói khác đã chốt (PRD-A, B, D, E, F, G) còn ghi "HH:mm dd/mm/yyyy" hay "lúc HH:mm"; ở công ty rà một lượt theo quy ước này | Lab 09/12 | Các gói đã chốt, portal hiện tại (bản cũ dùng ngày trước giờ) | B11 các gói |
| 15 | Khung màn danh sách cố định và vùng công cụ gọn (quyết định 30, 31) áp mọi màn danh sách của nguyên mẫu, nhưng chỉ ghi ở gói này; các gói khác (PRD-A, B, D, E, F, G) chưa ghi bằng chữ. Ở công ty đưa thành quy ước giao diện chung hoặc ghi vào từng gói | Lab 09/12 | Design system portal, các gói đã chốt | Bố cục các màn danh sách |
| 16 | Tên nhóm theo menu trái (quyết định 35): các gói khác (PRD-A, B, E2, E3, E4, F, G) còn ghi nhóm "Tenant", "Nội dung", và Thông số hệ thống thuộc "Cấu hình dùng chung". Ở công ty đổi theo quy ước này | Lab 09/12 | Các gói đã chốt | Bảng thẻ của từng gói, câu chữ đầu hộp |
| 17 | **Phase 1 chưa đưa đề nghị của ca vào hàng chờ** (quyết định 40): gói PRD-D Ca xung đột v1.0 bỏ nút duyệt khỏi trang ca vì giả định ca đã sang hàng chờ. Phase 1 duyệt ca ở trang ca như hiện trạng; PRD-D không làm bản mới ở Lab, ở công ty đối chiếu và sửa phạm vi phase 1 của PRD-D | Lab 09/12 | Gói PRD-D, QC | PRD-D Quy tắc 1, 4; X7; B5 dòng 15, 16 |
| 19 | Bảng 3 feedback v13 (quyết định 41–49) chỉ ghi ở gói này và PRD-F lát 1, lát 2. Gói PRD-G lát 2 (Thông số hệ thống: bỏ luật 1 đề nghị mở, bỏ hạn Bị trả lại), PRD-E2, E3, E4 (chữ cột Thay đổi của loại phát hành) chưa sửa. Ở công ty rà theo quyết định 41–49 | Lab 09/12 | Gói PRD-G, E2, E3, E4 | Quy tắc 1, 3, 4 |
| 18 | Tô đỏ theo ngày làm việc (quyết định 39): cách tính ngày làm việc ở backend, múi giờ | — | Kỹ thuật | Quy tắc 4, B10.2.4d |

### C2. Ký hiệu cần thay bằng định danh thật

Gói không dùng ký hiệu tenant, Jira hay portal. Tenant, người dùng và ca trong B10 đều là dữ liệu giả, không cần thay.

### C3. Câu hỏi chỉ trả lời được ở công ty

| # | Câu hỏi | Hỏi ai | Chặn gì |
|---|---|---|---|
| 1 | Loại đề nghị đang khai báo ở đâu trong backend; khai báo tập trung được không | Tech lead | Điều kiện khả thi 2 |
| 2 | Hiện đề nghị của ca trên hàng chờ chung với quyền xem riêng (chỉ Xử lý ca, Duyệt ca), dòng không có dữ liệu khách, hộp che dữ liệu (SĐT 2 số đầu, 2 số cuối; căn cước 4 số cuối; tên che), chỉ app liên quan tới xung đột, nhật ký truy cập mỗi lần mở hộp: có đủ theo Luật 91/2025/QH15, NĐ 356/2025/NĐ-CP và nguyên tắc số 5 của BRD không? (Câu cho trang ca: gói PRD-D C3 câu 1) | DPO / Legal | Lát 2 |
| 3 | Thử lại thi hành có an toàn, giới hạn số lần | Đội OneID Core | Lát 2 |
| 4 | Đo KPI ở đâu | Đội dữ liệu | B3 |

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
- [x] A5 mô tả đủ những gì nguyên mẫu chứng minh (lát 1 ở MVP v4, v5, câu chữ đã duyệt 02/12/2026; lát 2 ở MVP v6, nghiệm thu Đạt 02/12/2026); sửa feedback v13 ở MVP v14, khung danh sách ở MVP v15, nghiệm thu Đạt 09/12/2026
- [x] Không còn "chờ SA / chờ ECMP" trong kịch bản; chỗ đó nằm ở B15 hoặc C3
- [x] File tự đứng được: không "như đã bàn", sơ đồ mermaid, không nhúng ảnh

## Nguồn

- `admin-portal-revamp/01-feature-inventory/admin-portal_feature-inventory_v1_viec-can-xu-ly_ung-dung.md` (UI QC 27/11/2026)
- `admin-portal-revamp/01-feature-inventory/admin-portal_quet-qc_28-11-2026.md` (quét QC chỉ đọc 28/11/2026)
- `admin-portal-revamp/02-enhancement/yeu-cau-phe-duyet/enhancement_yeu-cau-phe-duyet_NHAP.md` (bước 1–4, 27–30/11/2026)
- Gói đã chốt ở Lab (`99_ban-giao/admin-portal-revamp/`): PRD-A v1.0 (quyết định 41), PRD-B v1.0 (quyết định 24), PRD-D v1.0
- Kiểm QC 02/12/2026 (khám phá ca xung đột mục 3.2); rà câu chữ `04-ui-ux/2026-12-02_ra-cau-chu_ket-qua.md`
- `admin-portal-revamp/TRANG-THAI.md` mục 5 (02/12/2026)

## Nhật ký

| Ngày | Phiên bản | Thay đổi |
|---|---|---|
| 10/12/2026 | v0.27 | Lời anh 10/12 16:40 (phiếu Jarvis 22): quyết định 52 (10 dòng mặc định, Yêu cầu phê duyệt và Ca xung đột 15), 53 (nút ⋯ chỉ khi có từ 2 mục) cho cả portal; A5 MVP v21 (nghiệm thu Đạt vòng 1) |
| 10/12/2026 | v0.26 | Lời anh 10/12 12:18 (phiếu Jarvis 12): quyết định 51 (Ngưng chỉ huỷ đề nghị Kích hoạt); Quy tắc 1 (bảng thẻ: Tự huỷ khi ngưng của Cấu hình khởi chạy, Đề nghị cấu hình = Không; khối đặc thù Ngưng), Quy tắc 2, 7; B4 sơ đồ; B11.8, 11.21; A5 MVP v20 (nghiệm thu Đạt vòng 2) |
| 10/12/2026 | v0.25 | Anh duyệt MVP v18 và quyết định 50 lúc 10:45 ("Đạt, đóng việc", qua Jarvis); bỏ nhãn chờ final check ở A5, front matter |
| 10/12/2026 | v0.24 | A5 thêm MVP v18 (nghiệm thu Đạt 10/12/2026 vòng 1, chờ anh final check); front matter nguyên mẫu. Bản chốt v1.9 |
| 10/12/2026 | v0.23 | Bỏ ô lọc "Nhóm cấu hình thay đổi" (phiếu Jarvis 37, lời anh 10/12/2026 09:40): thêm quyết định 50, gạch quyết định 48; B5 dòng 13 `[rejected]`, thêm dòng Ngoài phạm vi; bảng "Loại hiển thị" bỏ cột cuối; Quy tắc 4; B10.2.6 đổi, bỏ 10.2.6b; B11.23 bỏ nhãn, B11.41 gạch. A5 chờ MVP v18 |
| 09/12/2026 | v0.22 | Anh duyệt MVP v17 và quyết định 41–49 lúc 23:30 ("Đạt, đóng việc", qua Jarvis); bỏ nhãn chờ final check ở A5, front matter |
| 09/12/2026 | v0.21 | A5 thêm MVP v17 (nghiệm thu Đạt vòng 1, chờ anh final check); B10.2.6 sửa ví dụ: dòng chấm điểm IDRS thuộc nhóm "Tham số chấm điểm IDRS", không thuộc "Liên kết & IDRS". Bản chốt v1.8 |
| 09/12/2026 | v0.20 | Sửa theo bảng 3 feedback v13 (phiếu Jarvis 29, lời anh 22:31 "Chốt toàn bộ theo đề xuất"; chi tiết phiếu Vision 31, Jarvis chốt (a)): quyết định 41–49; tóm tắt; B5 dòng 3, 4, 5, 13, 16 và Ngoài phạm vi; Quy tắc 1 (luật 1 đề nghị mở, thi hành Secret, bảng loại hiển thị), 2, 3, 4, 5, 11; B10.1.1, 10.1.4, 10.1.6, 10.1.11, 10.2.1, 10.2.1b, 10.2.6, 10.2.6b, 10.2.10, 10.2.14, 10.2.15, 10.3.1, 10.3.3, 10.6.10; B11.9, 11.18, 11.23, 11.25, 11.39, thêm 11.40, 11.41; B15.3 câu 4 đóng; C1 dòng 19. A5 chờ MVP v17 |
| 09/12/2026 | v0.19 | Anh duyệt MVP v16 và quyết định 32–40 lúc 16:50 ("Đạt, đóng việc", qua Jarvis); bỏ nhãn chờ final check ở A5, front matter |
| 09/12/2026 | v0.18 | A5 thêm MVP v16 (nghiệm thu Đạt 09/12/2026, vòng 2) |
| 09/12/2026 | v0.17 | Bảng 2 feedback MVP v13 (phiếu Jarvis 13, 15, 17; phiếu Vision 16): quyết định 32–40; Quy tắc 1 (nhóm theo menu, hai cột nút, thêm dòng thẻ ba loại phát hành, sáu loại dùng chung, Thông số hệ thống, Xoay khoá định danh, OneID trên AuthOM); Quy tắc 3 (nút trên dòng theo thẻ); Quy tắc 4 (nhóm, ô tìm đứng đầu, tô đỏ theo ngày làm việc); B5 dòng 15, 16 phase sau; B10.2.2, 10.2.2b, 10.2.4d, 10.2.14, 10.2.15, 10.3.1; B15.3 câu 8; C1 dòng 16–18 |
| 09/12/2026 | v0.16 | A5 thêm MVP v15 (nghiệm thu Đạt 09/12/2026); A4 thêm 7 chi tiết Jarvis chốt cho quyết định 30, 31 |
| 09/12/2026 | v0.15 | Final check MVP v14 (phiếu Jarvis 05): quyết định 30 (khung màn danh sách cố định), 31 (vùng công cụ gọn, tab thành nút chọn một, ô Ngày gửi gộp); Quy tắc 3, 4; B10.2.20–21; B11.37; C1 dòng 15 |
| 09/12/2026 | v0.14 | A5 thêm MVP v14 (nghiệm thu Đạt 09/12/2026); A4 bổ sung chi tiết Jarvis chốt (dưới quyết định 23–29) |
| 09/12/2026 | v0.13 | Sửa theo feedback MVP v13 (anh giao 09/12, phiếu Jarvis 01): quyết định 23–29; Quy tắc 3 (tab mở sẵn, cột theo tab, câu trống theo tình huống, Xoá bộ lọc), Quy tắc 4 (Ưu tiên, ô ngày dd/mm/yyyy, ngày giờ toàn portal), Quy tắc 5 (B11.5 chỉ khi Chờ duyệt); B10 thêm 10.1.11–14, 10.2.14–19, 10.3.7–8; B11.2, 11.4, 11.20 sửa, 11.33–11.36 thêm; C1 dòng 14 |
| 03/12/2026 | v0.12 | Câu chữ rà câu chữ đợt 2 (`04-ui-ux/2026-12-03_ra-cau-chu_ket-qua.md`, Vision theo uỷ quyền POC; chờ anh duyệt ở review cuối): sửa B11.32; các câu lát 2 và B11.30–11.32 đã rà |
| 03/12/2026 | v0.11 | Chấm phần đổi X1 ĐẠT 92,5/100. Sửa H1: B10.2.11 ra cả (a) và (c); nhãn cột "Phiên bản N (lúc gửi)" |
| 03/12/2026 | v0.10 | Đóng X1: khối kiểm IDRS chuyển từ Ngoài phạm vi sang đặc tả ở PRD-B Quy tắc 16 (khối "Chấm điểm IDRS"); B10.3.1 và dòng thẻ Đề nghị cấu hình trỏ tới đó |
| 03/12/2026 | v0.9 (sau chấm vòng 2) | Chấm vòng 2 ĐẠT 92,5/100. Sửa D1: (c) chuyển sang Sách Demo để không vi phạm luật 1 đề nghị mở; ghi người gửi và giờ gửi của (a)–(d) |
| 03/12/2026 | v0.9 | Vision sửa theo chấm Happy Hogan vòng 1 (50/100), không đổi quyết định của anh: sơ đồ thi hành thêm "Đã thay thế"; khối kiểm IDRS chuyển Ngoài phạm vi `[scheduled gói bổ sung X1]`; Quy tắc 9b quyết định không ghi được (B11.30, B11.31); Thử lại thi hành chỉ nhận khi Thi hành lỗi, chặn bấm trùng (giới hạn 3 lần: giả định, Jarvis quyết theo uỷ quyền POC, B15.3 câu 7, C1 dòng 13); 13 kịch bản thêm hoặc tách; B10.4.8 dẫn số câu; C1 dòng 11, 12; nguồn dẫn bản chốt |
