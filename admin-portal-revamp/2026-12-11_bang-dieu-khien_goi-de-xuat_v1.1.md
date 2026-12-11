---
doc_type: goi-de-xuat-lab
template_version: v0.1 (27/11/2026)
chu_de: "PRD-I Bảng điều khiển và nhóm menu Theo dõi — OneID Admin Portal revamp"
phien_ban: v1.1
ngay: 2026-12-11
nguoi_chot: Hoàng Hải
trang_thai: Đã chốt ở Lab (thay v1.0)
anh_chup_nguon: "Quét portal QC 28/11/2026 (bản đồ menu, mục 2–5); inventory v1 27/11/2026; gói đã chốt ở Lab PRD-C v1.11 (quyết định 30, 31, 32, 35, 39, 40, 41, 42, 47; bảng quyền), PRD-D v1.4 (Quy tắc 1, 2), PRD-E1 v1.6 (quyết định 13), PRD-G lát 1 v1.1 (B6.4), PRD-H v1.1 (quyết định 4, 9); Nền tảng ổn định v0.3-lab mục 4; MVP v23; file khám phá 02-enhancement/dashboard/de-xuat-chi-so-dashboard_NHAP.md; lời anh 11/12/2026 10:20–11:05 (lô 2026-12-11-de-xuat-dashboard-Q1), 14:38 (lô Q3, chia tab); đánh giá chia tab 02-enhancement/dashboard/danh-gia-chia-tab-bang-dieu-khien_NHAP.md"
dich_o_cong_ty: "OneID-phase0/<thư mục Admin portal revamp>/ → Discovery summary (phần A) + solution brief v0.2 (phần B)"
nguyen_mau: "04-ui-ux/2026-12-11_admin-portal-gop-day-du_mvp_v25.html (Đạt vòng 1 ngày 11/12/2026, biên bản 04-ui-ux/2026-12-11_admin-portal-gop-day-du_mvp_v25_nghiem-thu.md; anh final check Đạt 11/12/2026); v24 anh final check Đạt 11/12/2026"
---

# Gói đề xuất — Bảng điều khiển và nhóm menu Theo dõi (PRD-I)

## 0. Tóm tắt (đọc trong 1 phút)

- **Vấn đề:** portal có nhiều hàng chờ rời nhau (đề nghị, ca, lệnh thu hồi, nội dung, cấu hình) nhưng không có chỗ nhìn chung việc tồn, việc sắp quá hạn và liên kết hỏng. Việc bị sót tới khi hết hạn; khi liên kết của một app hỏng, vận hành không thấy cho tới khi tenant báo.
- **Giải pháp anh chốt 11/12/2026:** trang **Bảng điều khiển** là mục đầu menu và là trang mở đầu sau đăng nhập; một trang, nội dung đổi theo vai. 20 chỉ số, mỗi số bấm được, mở màn tương ứng đã lọc sẵn. Màn mới **Lượt liên kết** (số tổng hợp lượt liên kết thất bại theo bước và nguyên nhân, không có dòng từng khách). Menu gọn: bỏ nhóm "Tra cứu & nhật ký"; nhóm mới **Theo dõi** (Bảng điều khiển · Lượt liên kết · Nhật ký hệ thống · Đối soát IDRS); Thông số hệ thống chuyển sang Cấu hình dùng chung.
- **Bố cục v1.1 (anh chốt 11/12/2026 14:38):** dưới đầu trang là hàng tóm tắt 5 số cố định, rồi 4 tab: Việc của tôi (mặc định) · Hàng chờ & ca · Liên kết & sự cố · Cảnh báo cấu hình. Lý do: MVP v24 dài 1,9–2,4 màn ở 1366 × 768, khối Sự cố nằm ở khoảng 1,8 màn. Không đổi chỉ số, quyền, dữ liệu.
- **Ngoại lệ phase 1 (anh duyệt):** lượt liên kết thất bại cần API mới, dù phase 1 chỉ cải thiện UI/UX. Health check các bên thứ ba không lên portal; để board của TO, ghi thành điều kiện golive.
- **KPI chính:** tỷ lệ đề nghị hết hạn mà không ai xử lý giảm. Chưa đo được.
- **Đối chiếu lớn nhất ở công ty:** hệ thống lưu lượt liên kết ở đâu, có ghi bước và nguyên nhân không (C1.1); ai được xem Đối soát IDRS và Nhật ký hệ thống (C1.4).

### Bảng ảnh hưởng lên các gói đã có

| Gói | Ảnh hưởng | Ghi ở |
|---|---|---|
| PRD-C Yêu cầu phê duyệt | Quyết định 35: nhóm "Tra cứu & nhật ký (Thông số hệ thống)" đổi thành loại Thông số hệ thống thuộc nhóm Cấu hình dùng chung (ô lọc Nhóm, cột Nhóm). Số trên menu (quyết định 41) dùng lại cho chỉ số 1 | C1.8; C1 của PRD-C |
| PRD-F lát 1, lát 2 Cấu hình dùng chung | Nhóm thêm trang Thông số hệ thống ở cuối; nhãn cơ chế đã áp | C1 của PRD-F lát 1 |
| PRD-G lát 1 Nhật ký hệ thống, Đối soát IDRS | Hai trang chuyển vào nhóm Theo dõi; đích "Xem trong Nhật ký hệ thống" giữ nguyên; thêm đường vào từ Bảng điều khiển (lọc sẵn) và từ Lượt liên kết sang Đối soát | C1 của PRD-G lát 1 |
| PRD-G lát 2 Thông số hệ thống | Đổi nhóm menu sang Cấu hình dùng chung; không đổi luật | C1 của PRD-G lát 2 |
| PRD-D Ca xung đột, PRD-H Thu hồi đồng ý, PRD-B, PRD-E1 | Màn đích của chỉ số, nhận bộ lọc từ Bảng điều khiển; không đổi luật | Quy tắc 3 |

## A. Khám phá (ở công ty chuyển thành Discovery summary)

### A1. Vấn đề

- **Ai gặp:** người có vai Cấu hình hệ thống, Quản trị nội dung, Xử lý ca, Duyệt ca, Chỉ đọc; người quản lý vận hành OneID.
- **Khi nào:** đầu ca làm việc; khi tenant báo khách không liên kết được.
- **Mất gì (theo quét QC 28/11/2026, chưa có số đo):**
  - Hàng chờ đề nghị 60 trang, sắp theo ngày gửi; đề nghị gửi sớm nhất và đề nghị IDRS "Rủi ro cao" nằm cuối (quét QC mục 2.1).
  - Đề nghị của ca không vào hàng chờ chung; ca Quá hạn, Thi hành lỗi chỉ thấy khi vào trang ca (mục 2.2).
  - Mức sẵn sàng của tenant rải 3 nơi, không thấy tenant nào đang kẹt kích hoạt (inventory v1, P-09).
  - Lượt liên kết thất bại hệ thống tracking được nhưng portal không hiện ở đâu (lời anh 11/12/2026 10:40). Hiện chưa golive, dev kiểm sự cố bằng log trên hạ tầng và công cụ quản lý DB.
  - Nhóm menu "Tra cứu & nhật ký" trộn một trang cấu hình (Thông số hệ thống) với hai công cụ tra cứu (quét QC mục 4).
- **Vấn đề gốc:** portal không có điểm nhìn chung cho việc tồn, việc sắp quá hạn và ảnh hưởng nghiệp vụ của sự cố, nên việc bị sót và liên kết hỏng bị phát hiện muộn.

### A2. Phương án

| # | Phương án | Ưu | Nhược | Tham khảo | Chọn / Loại |
|---|---|---|---|---|---|
| 1 | Bảng điều khiển "việc của tôi": việc cần làm, số hiện tại, số theo kỳ, sự cố liên kết; một trang đổi theo vai; mọi số bấm được | Dùng dữ liệu sẵn có là chính; gắn với việc phải làm | Cần truy vấn đếm mới cho số theo kỳ; ngoại lệ API lượt liên kết | Trang chủ của công cụ quản trị nhiều hàng chờ (hộp việc, số tồn) | **Chọn** |
| 2 | Bảng KPI sản phẩm (tỷ lệ liên kết, SSO p95, unlink, consent có bản ghi ECMP) | Nói được với lãnh đạo | Portal không có dữ liệu; người vận hành không hành động được trên số đó | Công cụ phân tích sản phẩm | Loại: ngoài phase 1 (B5) |
| 3 | Thêm bảng tình trạng kết nối các bên thứ ba (health check) | Một chỗ nhìn khi sự cố | Người dùng portal không sửa được; hai nguồn sự thật với board TO | Board giám sát hạ tầng | Loại: để board TO (quyết định 7) |
| 4 | Gom trang Nhật ký hệ thống, Đối soát IDRS thành tab của Bảng điều khiển | Menu bớt hai mục | Bảng điều khiển mang dữ liệu đã che và công cụ kiểm toán; quyền theo tab phức tạp | — | Loại (quyết định 8) |

**Bố cục trang (v1.1, đánh giá ngày 11/12/2026 theo số đo MVP v24)**

| # | Phương án | Chọn / Loại |
|---|---|---|
| a | Hàng tóm tắt 5 số cố định + 4 tab | **Chọn** (quyết định 25–27) |
| b | Tab thuần, nhãn tab có số đếm | Loại: thẻ Cảnh báo cấu hình, 12 chỉ hiện khi > 0, nằm ở tab không mở thì bị sót; muốn tô tab phải đặt ngưỡng bất thường chưa có |
| c | Một trang, đưa khối Sự cố lên trên, khối thu gọn được | Loại: vẫn khoảng 1,7–2 màn |
| d | Chỉ chỉnh mật độ thẻ, biểu đồ | Loại: vẫn khoảng 1,6–1,8 màn, Sự cố vẫn dưới |

### A3. Checklist và phản biện

**Checklist**

| Mục | Kết quả | Ghi chú |
|---|---|---|
| Dữ liệu cá nhân | Qua | Bảng điều khiển và màn Lượt liên kết chỉ có số đếm; không mã OneID, mã người dùng, họ tên, số điện thoại |
| Consent | Qua | Không tạo, không đổi consent; chỉ đếm lệnh thu hồi |
| Khách rút lại | Không áp | — |
| Chuyển giữa pháp nhân | Qua | Người xem là nhân sự vận hành OneID; số theo tenant là số vận hành, không phải danh sách khách |
| Phụ thuộc hệ thống | Có điều kiện | Chỉ số 31, 32 phụ thuộc API lượt liên kết mới; lỗi thì thẻ ghi "Chưa tải được", không hiện số 0 |
| Lộ khách có tài khoản ở app khác | Qua | Không có số khách theo ứng dụng; lượt liên kết thất bại theo tenant không nêu khách nào |
| KPI chính, guardrail, cách đo | Có, chưa đo được | B3 |

**Phản biện 5 góc**

| Góc | Rủi ro | Cách kiểm chứng rẻ nhất |
|---|---|---|
| Người vận hành | Quá nhiều số, không biết bắt đầu từ đâu; số cần chú ý nằm ở tab không mở | Tab Việc của tôi mở mặc định, tối đa 7 dòng; hàng tóm tắt 5 số luôn thấy (quyết định 25). Còn hở: thẻ 12 (Ca thi hành lỗi), 15 (Lệnh thu hồi đang treo) không có trên hàng tóm tắt, chỉ thấy khi mở tab (câu D5). Thử với 2 người vận hành trên nguyên mẫu |
| Kỹ thuật | Số trên thẻ lệch với màn đích; API lượt liên kết chưa có bước, nguyên nhân | Một nguồn đếm cho thẻ và màn đích; hỏi đội OneID Core cấu trúc bản ghi lượt liên kết (C1.1) |
| Pháp lý | Màn Lượt liên kết vô tình thành nơi tra khách | Phase 1 không có dòng từng khách (quyết định 10) |
| Vận hành | Người dùng tưởng Bảng điều khiển là nơi theo dõi sự cố hạ tầng | Tab Liên kết & sự cố ghi rõ phạm vi (B11.14); điều kiện golive có board TO |
| Chi phí và thời gian | Truy vấn đếm theo kỳ và API mới vượt phạm vi UI/UX | Chỉ 4 chỉ số cần truy vấn mới (7, 28, 31, 32); anh duyệt ngoại lệ |

**Kết luận khả thi:** Có điều kiện: API lượt liên kết có bước và nguyên nhân (C1.1); truy vấn đếm cho chỉ số 7, 28 (C1.2).

### A4. Quyết định đã chốt ở Lab

Loại D: anh trả lời; lời anh qua Jarvis (lô 2026-12-11-de-xuat-dashboard-Q1 cho 1–10, final check lô Q2 cho 21–24, lô Q3 cho 25–27, final check v1.1 cho 33).

| # | Ngày | Quyết định | Lý do / lời anh |
|---|---|---|---|
| 1 | 11/12/2026 | Một trang, nội dung đổi theo vai người đăng nhập | "Một trang, đổi theo vai" |
| 2 | 11/12/2026 | Phase 1 gồm chỉ số mức 1, thêm hai chỉ số cần truy vấn đếm mới: đề nghị hết hạn trong kỳ, thao tác bị từ chối hoặc lỗi | "Thêm 2 mục: đề nghị hết hạn, thao tác lỗi" |
| 3 | 11/12/2026 | Tên "Bảng điều khiển", mục đầu menu, trang mở đầu sau đăng nhập. Không dùng "Tổng quan" vì đã là tên tab ở trang tenant và Đăng nhập AuthOM | "Bảng điều khiển, mục đầu, trang mở đầu sau đăng nhập" |
| 4 | 11/12/2026 | Giữ 20 chỉ số (Quy tắc 2) | "Giữ 20 mục Nên có (gồm 31, 32)" |
| 5 | 11/12/2026 | Đề nghị "rủi ro cao" gồm: chấm điểm IDRS có nhãn Rủi ro cao, Secret client AuthOM, Xoay khoá định danh, Trạng thái tenant (Kích hoạt, Ngưng sử dụng) | "IDRS Rủi ro cao, Secret AuthOM, Xoay khoá, Trạng thái tenant". Thay bằng quyết định 21 |
| 6 | 11/12/2026 | Hai biểu đồ: đề nghị chờ duyệt theo loại; lượt liên kết thất bại theo bước | "2: chờ duyệt theo loại, liên kết thất bại theo bước" |
| 7 | 11/12/2026 | Health check các bên thứ ba không lên portal, kể cả phase sau; để board TO; ghi thành điều kiện golive | "Không lên portal; board TO, điều kiện golive" |
| 8 | 11/12/2026 | Bỏ nhóm "Tra cứu & nhật ký"; nhóm Theo dõi; Thông số hệ thống sang Cấu hình dùng chung. Mỗi chỉ số bấm được, mở màn tương ứng | "anh đồng ý, và dashboard sẽ có đường dẫn tới màn tương ứng khi user click vào 1 chỉ số trên board" |
| 9 | 11/12/2026 | Lượt liên kết thất bại theo bước và nguyên nhân vào phase 1, ngoại lệ của quy tắc phase 1 chỉ cải thiện UI/UX | "Cái này cần có luôn ở phase này" |
| 10 | 11/12/2026 | Màn Lượt liên kết phase 1 là màn tổng hợp, không có dòng từng khách | "Màn tổng hợp, không có dòng từng khách" |
| 21 | 11/12/2026 | Chỉ số 6 đếm đề nghị mang huy hiệu Rủi ro cao theo danh sách PRD-C quyết định 32 (thay bốn loại ở quyết định 5) | Final check, D1: "Theo danh sách Rủi ro cao 09/12" |
| 22 | 11/12/2026 | Mọi vai xem màn Lượt liên kết và chỉ số 31, 32; liên kết "Xem trong Đối soát IDRS" ẩn với vai không xem được Đối soát | Final check, D2: "Mọi vai, ẩn liên kết sang Đối soát nếu không có quyền" |
| 23 | 11/12/2026 | Chỉ số 12 gồm Thi hành lỗi và Chờ thi hành, tách hai số | Final check, D3: "Có, tách hai số" |
| 24 | 11/12/2026 | Nút "Xem mọi ứng dụng" ở trang ca ẩn với vai Chỉ đọc | Final check, D4: "Ẩn với Chỉ đọc" |
| 25 | 11/12/2026 | Bảng điều khiển chia tab, trên dải tab có hàng tóm tắt 5 số cố định (Quy tắc 1). Thay bố cục một trang cuộn của v1.0 | Lô Q3 câu 1: "Hàng 5 số cố định + tab (đề xuất)" |
| 26 | 11/12/2026 | Bốn tab: Việc của tôi · Hàng chờ & ca · Liên kết & sự cố · Cảnh báo cấu hình; chỉ số chia theo cột "Tab" ở Quy tắc 2 | Lô Q3 câu 2: "4 tab: Việc của tôi, Hàng chờ & ca, Liên kết & sự cố, Cảnh báo cấu hình (đề xuất)" |
| 27 | 11/12/2026 | Mở trang luôn vào tab Việc của tôi; vai không có tab này (Chỉ đọc) vào tab đầu tiên còn hiện | Lô Q3 câu 3: "Luôn là Việc của tôi; vai Chỉ đọc vào tab đầu tiên còn hiện (đề xuất)" |
| 33 | 11/12/2026 | Hàng tóm tắt giữ năm số; thẻ 12, 15 chỉ ở trong tab | Final check v1.1, D5: "Giữ 5 số như anh chọn (đề xuất)" |

Vision tự quyết khi viết gói (loại A, B; anh xác nhận ở final check 11/12/2026, "Đạt, chốt gói"):

| # | Quyết định | Căn cứ |
|---|---|---|
| 11 | Nguyên nhân lượt liên kết thất bại chia 4 nhóm: Lỗi hệ thống hoặc bên thứ ba · Bị chặn theo luật · Không tìm được tài khoản phù hợp · Khách bỏ dở (đếm riêng, không tính vào thất bại). File khám phá có 3 nhóm; thêm nhóm thứ ba vì "không khớp" ở bước đối khớp không phải lỗi, cũng không phải bị chặn | Kết quả Đối soát IDRS (quét QC mục 4.3); suy luận `[ĐỐI CHIẾU]` C1.1 |
| 12 | Màn đích chưa có ô lọc đúng điều kiện thì hiện chip "Từ Bảng điều khiển: <điều kiện>" có nút bỏ, không thêm ô lọc mới vào màn | Mẫu chip "Đề nghị: <mã>" của PRD-G lát 1 |
| 13 | Vai Chỉ đọc thấy số và màn đích như hiện quyền xem, khối Việc cần làm hiện câu B11.3 (phần B11.3 thay bằng quyết định 32 ở v1.1) | Vai Chỉ đọc không có thao tác (PRD-H) |
| 14 | Ngưỡng 20 lượt để tenant vào danh sách tỷ lệ thất bại cao nhất (chỉ số 31) | Tránh tỷ lệ 100% từ 1 lượt; anh chỉnh được |
| 15 | Chỉ số 10–12 dùng tên bước ca của PRD-D v1.4 và nguyên mẫu. (Phần "chỉ số 12 bỏ Chờ thi hành" của v0.2 rút lại: Happy Hogan trả về vì đổi phạm vi anh chọn; thành câu D3 ở B15) | Dum-E phiếu 12 câu 4; PRD-D v1.4 Quy tắc 1, 2 |
| 16 | Màn đích thiếu trong nguyên mẫu v23 dựng theo màn đọc của bản gốc, không thêm luồng: tab Tổng quan của Đăng nhập AuthOM (khối Đang áp dụng, Cần chú ý, bảng Ứng dụng), trang Xoay khoá định danh chỉ đọc, giá trị "Bị từ chối" ở ô Kết quả của Nhật ký hệ thống | Dum-E phiếu 12 câu 1–3; quét QC 28/11 mục 3.3, 3.5, 4.2. Giữ chỉ số 24 anh đã chọn thay vì bỏ |
| 17 | "Xem tất cả" mở rộng danh sách việc tại chỗ, tối đa 50 dòng; phase 1 không có màn chung gom mọi việc | Việc thuộc ba trang khác nhau, chưa có màn chung; tránh thêm màn mới |
| 18 | Thẻ quá 10 giây chưa có số thì coi là lỗi | Chưa có NFR; `[ĐỐI CHIẾU]` C1.9 |
| 19 | Kỳ Tuỳ chọn chỉ trong 90 ngày gần nhất, không chọn ngày tương lai | Bằng kỳ dài nhất có sẵn; `[ĐỐI CHIẾU]` thời gian giữ dữ liệu C1.1 |
| 20 | Chỉ số 1 phần đề nghị và lệnh thu hồi mở màn đích kèm chip "Tôi duyệt được" để số dòng khớp số thẻ (tab Chờ duyệt gồm cả đề nghị của mình) | Quy tắc 3; PRD-C quyết định 41 |

Vision tự quyết khi viết v1.1 (loại B, theo đánh giá chia tab mục 4.2; Happy Hogan đồng ý; anh xác nhận ở final check v1.1 11/12/2026, "Đồng ý cả"):

| # | Quyết định | Căn cứ |
|---|---|---|
| 28 | Số trên hàng tóm tắt bấm thì chuyển sang tab chứa chỉ số đó và cuộn tới thẻ, không mở thẳng màn đích; màn đích mở từ thẻ trong tab | Hàng tóm tắt là lối tắt; một số (Cảnh báo cấu hình) là tổng nhiều thẻ, không có một màn đích |
| 29 | Thẻ 15 chỉ ở tab Hàng chờ & ca; bỏ phần "nhắc lại 15" ở khối Sự cố của v1.0 | Mỗi chỉ số một chỗ trong trang; thẻ 15 thuộc nhóm Ca và thu hồi đồng ý. Thẻ 12, 15 không có trên hàng tóm tắt (năm số anh chọn ở lô Q3); người xử lý ca vẫn thấy ca Thi hành lỗi của mình qua Ca của tôi. Đưa 12 hay 15 lên hàng tóm tắt là câu D5 cho anh (B15) |
| 30 | Tab Liên kết & sự cố và tab Cảnh báo cấu hình luôn hiện, kể cả khi mọi số bằng 0 (hiện B11.12, B11.13) | Tab biến mất thì người dùng không phân biệt "không có sự cố" với "không có quyền" |
| 31 | Trong phiên, quay lại Bảng điều khiển (trình duyệt hoặc menu) giữ tab, kỳ, phạm vi đang chọn; quyết định 27 chỉ áp lúc mở trang sau đăng nhập | Mở rộng Quy tắc 3 |
| 32 | Vai Chỉ đọc không có tab Việc của tôi nên không còn hiện B11.3 (thay một phần quyết định 13) | Quyết định 27; tab chỉ hiện khi vai có việc |

### A5. Nguyên mẫu đã chứng minh gì

**MVP v25 (chia tab)** (`04-ui-ux/2026-12-11_admin-portal-gop-day-du_mvp_v25.html`), nghiệm thu Đạt vòng 1 ngày 11/12/2026 (biên bản `04-ui-ux/2026-12-11_admin-portal-gop-day-du_mvp_v25_nghiem-thu.md`; Vision 80/80, hồi quy v24 34/34); anh final check Đạt 11/12/2026.

- **Mở trang:** anh Nam vào tab Việc của tôi. Hàng tóm tắt "Chờ tôi duyệt 9 · Sắp quá hạn 2 · Tỷ lệ liên kết thất bại 12% · Cảnh báo cấu hình 4". Đầu trang, hàng tóm tắt và dải tab cố định khi cuộn; phần cố định cao 155 px ở 1366 × 768.
- **Bấm ô số:** chuyển đúng tab, thẻ nằm trong khung nhìn và nháy viền; không mở màn đích. Số ô bằng số thẻ.
- **Bốn tab:** Hàng chờ & ca có ba nhóm (Yêu cầu phê duyệt, Ca và thu hồi đồng ý, Ứng dụng). Liên kết & sự cố có thẻ 32, 31, biểu đồ hai, thẻ 12. Cảnh báo cấu hình có bốn thẻ. Mỗi tab cuộn không quá 980 px với 6 người (ngưỡng 998).
- **Theo vai:** anh Tú (Chỉ đọc) không có tab Việc của tôi, mở ở Hàng chờ & ca, ba ô số. Anh Tuấn có bốn ô số, gồm Ca quá hạn 2. Chị Hoa không có nhóm ca.
- **Giữ tab:** từ màn đích quay lại bằng trình duyệt hoặc menu thì về đúng tab. Đổi người hoặc tải lại trang thì về Việc của tôi, kỳ và phạm vi mặc định.
- **Lỗi, rỗng:** ô số lỗi hiện "Lỗi" kèm dấu "!", bấm tới thẻ có "Chưa tải được số này." và Thử lại. Không cảnh báo thì ô là "0", tab vẫn hiện B11.13; không sự cố thì tab vẫn hiện B11.12.

Phần dưới là MVP v24 (bố cục một trang của v1.0). Trừ bố cục, mọi điều v24 chứng minh vẫn giữ.

MVP v24 (`04-ui-ux/2026-12-11_admin-portal-gop-day-du_mvp_v24.html`), nghiệm thu Đạt vòng 3 ngày 11/12/2026 (biên bản `04-ui-ux/2026-12-11_admin-portal-gop-day-du_mvp_v24_nghiem-thu.md`); anh final check Đạt 11/12/2026.

- **Mở portal:** vào thẳng Bảng điều khiển; menu bốn nhóm Theo dõi (Bảng điều khiển · Lượt liên kết · Nhật ký hệ thống · Đối soát IDRS) · Việc cần xử lý · Ứng dụng · Cấu hình dùng chung (Thông số hệ thống ở cuối). Đường dẫn trên đầu trang: "Theo dõi › Bảng điều khiển".
- **Đầu trang:** ô "Phạm vi: Tất cả ứng dụng" (12 ứng dụng), ô "Kỳ: 7 ngày qua", nút Làm mới, dòng "Tính đến 01/12/2026 10:00". Kỳ Tuỳ chọn sai hiện câu dưới ô, không áp.
- **Việc cần làm:** bốn thẻ; danh sách 7 dòng "Đề nghị · Thông số hệ thống · Còn 23 giờ · Mở", việc gần hạn tô đỏ; "Xem tất cả (9)" mở rộng tại chỗ. Thẻ Chờ tôi duyệt có dòng phụ tách Đề nghị, Ca, Lệnh thu hồi, mỗi phần mở màn riêng.
- **Số hiện tại, Cảnh báo cấu hình, Sự cố:** thẻ số lớn, dòng phụ; mọi số bấm được. Em bấm thử: Rủi ro cao 4 → 4 dòng có huy hiệu, chip "Từ Bảng điều khiển: Rủi ro cao"; Hết hạn trong kỳ 2 → chip "Hết hạn từ 25/11/2026 đến 01/12/2026"; Chưa khai application AuthOM 10 → bảng 10 dòng; Thao tác bị từ chối / lỗi 4 → Nhật ký 4 dòng, chip "Bị từ chối, Lỗi"; Ca quá hạn → chip "Chỉ quá hạn" có sẵn của trang ca. Bỏ chip ra danh sách đủ; quay lại giữ kỳ, phạm vi.
- **Hai biểu đồ:** thanh ngang theo Loại; cột chồng theo ngày, mỗi màu một bước, có chú giải và nhãn số; bấm được.
- **Theo vai:** 6 người, mỗi người một bộ thẻ khác; vai Chỉ đọc thấy câu B11.3, thấy thẻ ca và mở trang ca chỉ xem (không nút thao tác, không "Xem mọi ứng dụng", câu D4).
- **Lượt liên kết:** khối số (Lượt kết thúc 1.000 · Thành công · Thất bại 120 · Tỷ lệ 12% · Khách bỏ dở 100), bảng 5 bước × 4 nhóm, bảng theo ứng dụng (Xe Demo 30% đứng đầu), liên kết "Xem trong Đối soát IDRS" lọc sẵn; không có mã OneID, số điện thoại, họ tên.
- **Màn đích dựng thêm theo bản gốc:** Đăng nhập AuthOM tab Tổng quan (Đang áp dụng, Cần chú ý, bảng Ứng dụng · Connection · Đăng nhập OneID); Xoay khoá định danh chỉ đọc (chỉ có "Đếm lại"); Nhật ký có Kết quả "Bị từ chối".
- **Tải, lỗi, rỗng:** khung chờ; thẻ lỗi "Chưa tải được số này." và Thử lại; quá 10 giây là lỗi; Lượt liên kết lỗi tải "Chưa tải được số liệu lượt liên kết.".
- **Câu Dum-E tự đặt (nháp, B11.25):** "Bỏ lọc", "Đang lọc: Chờ tôi duyệt / Sắp quá hạn", "Quá hạn lớn nhất N ngày", "Máy chủ chưa Sẵn sàng N", "Không có mục nào cần chú ý.", "Còn ở version cũ: N dòng".

## B. Nháp gần solution brief (khung v0.2)

### B1. Executive Summary

Thêm trang Bảng điều khiển làm trang mở đầu của OneID Admin Portal, gồm hàng tóm tắt 5 số cố định và bốn tab. Trang gom việc cần làm của người đăng nhập, số tồn và số bất thường của các mục trong portal, và số lượt liên kết thất bại theo bước, nguyên nhân. Mỗi số dẫn tới màn có sẵn đã lọc. Thêm màn Lượt liên kết dạng tổng hợp. Sắp lại menu thành bốn nhóm theo loại việc: Theo dõi, Việc cần xử lý, Ứng dụng, Cấu hình dùng chung.

### B2. Problem Statement

Người vận hành và người duyệt của OneID phải mở từng hàng chờ mới biết việc tồn; đề nghị gửi sớm nhất nằm cuối hàng chờ 60 trang; ca quá hạn, lệnh thu hồi treo chỉ thấy khi vào đúng trang. Lượt liên kết thất bại không hiện ở portal, nên liên kết hỏng của một app chỉ lộ khi tenant báo. Hậu quả: đề nghị hết hạn không ai xử lý, khách chờ lâu, và trước golive chưa có nơi nào nhìn thấy ảnh hưởng nghiệp vụ của sự cố.

### B3. Goals & Success Metrics

| Chỉ số | Loại | Cách tính | Mục tiêu | Nguồn | Người sở hữu | Mốc so sánh | Đã đo được chưa |
|---|---|---|---|---|---|---|---|
| Đề nghị hết hạn không được xử lý | Chính | Đề nghị chuyển Đã hết hạn trong tháng ÷ đề nghị kết thúc trong tháng | Giảm so với baseline; đặt số sau baseline | Hàng chờ Yêu cầu phê duyệt | PO | `[CHƯA CÓ]` baseline 4 tuần sau golive | Chưa |
| Ca quá hạn | Phụ | Số ca Quá hạn cuối mỗi ngày, trung bình tháng | Giảm | Ca xung đột | PO | `[CHƯA CÓ]` | Chưa |
| Số trên thẻ khớp màn đích | Guardrail | Lần kiểm ngẫu nhiên số thẻ = số dòng màn đích ÷ tổng lần kiểm | 100% | Kiểm thử | QC | — | Chưa |
| Thời gian mở Bảng điều khiển | Guardrail | p95 thời gian tới khi mọi thẻ có số | `[CHƯA CÓ]` theo NFR portal `[ĐỐI CHIẾU]` | Đo phía trình duyệt | Kỹ thuật | — | Chưa |

### B4. Business & Process Flows

AS-IS (quét QC 28/11/2026): người dùng đăng nhập vào trang đầu của menu, tự mở Yêu cầu phê duyệt, Ca xung đột, Thu hồi đồng ý, từng trang cấu hình. Lượt liên kết không có trên portal.

TO-BE:

```mermaid
flowchart LR
  L[Đăng nhập] --> D[Bảng điều khiển<br/>theo vai người đăng nhập]
  D -->|dòng việc ở tab Việc của tôi| I[Hộp đề nghị / trang ca / chi tiết lệnh]
  D -->|thẻ số| F[Màn đích đã lọc sẵn<br/>kỳ, phạm vi, điều kiện]
  D -->|chỉ số 31, 32, biểu đồ| LK[Lượt liên kết<br/>số tổng hợp]
  LK -->|ô bước Đối khớp IDRS| DS[Đối soát IDRS đã lọc]
  F -->|Quay lại| D
```

Menu trái sau khi đổi:

| Nhóm | Mục |
|---|---|
| Theo dõi | Bảng điều khiển · Lượt liên kết · Nhật ký hệ thống · Đối soát IDRS |
| Việc cần xử lý | Yêu cầu phê duyệt · Ca xung đột · Thu hồi đồng ý |
| Ứng dụng | Danh sách ứng dụng · Nội dung Mini App · Ưu đãi |
| Cấu hình dùng chung | Purpose & đồng ý · Thu thập thông tin · Đăng nhập AuthOM · Đăng nhập & phiên · Xoay khoá định danh · Thông số hệ thống |

### B5. Product Scope

| # | Tính năng | Ưu tiên |
|---|---|---|
| 1 | Bảng điều khiển là mục đầu menu, trang mở đầu sau đăng nhập | Must |
| 2 | Hàng tóm tắt 5 số cố định và bốn tab (quyết định 25–27) | Must |
| 2b | Tab Việc của tôi (chỉ số 1–4) và danh sách việc | Must |
| 3 | Tab Hàng chờ & ca (chỉ số 5, 6, 7, 10, 11, 15–17, 19) và tab Cảnh báo cấu hình (21, 22, 24, 28) | Must |
| 4 | Tab Liên kết & sự cố (chỉ số 31, 32, 12, biểu đồ hai) | Must |
| 5 | Hai biểu đồ: đề nghị chờ duyệt theo loại (chỉ số 5), lượt liên kết thất bại theo bước (quyết định 4, 6) | Must |
| 6 | Bộ lọc thời gian và Phạm vi | Must |
| 7 | Mọi số bấm được, mở màn đích lọc sẵn | Must |
| 8 | Màn Lượt liên kết dạng tổng hợp | Must |
| 9 | Menu bốn nhóm, nhóm Theo dõi | Must |
| 10 | API lượt liên kết thất bại theo kỳ, bước, nguyên nhân, tenant (ngoại lệ phase 1) | Must |

**Ngoài phạm vi**

| Nội dung | Nhãn |
|---|---|
| KPI sản phẩm: tỷ lệ liên kết, SSO p95, unlink, consent có bản ghi ECMP, thu hồi consent đúng hạn, số khách theo ứng dụng | `[scheduled phase sau]` |
| Health check, tình trạng kết nối ECMP, IDRS, MTP, VNeID, AuthOM, FDP | `[rejected]` trên portal; thuộc board TO (quyết định 7) |
| Danh sách từng lượt liên kết có mã khách | `[scheduled phase sau]`, cần DPO (quyết định 10) |
| 12 chỉ số tuỳ chọn ở file khám phá (8, 9, 13, 14, 18, 20, 23, 25, 26, 27, 29, 30) | `[scheduled phase sau]` |
| Tự làm mới theo thời gian thực | `[scheduled phase sau]` |
| Màn chung gom mọi việc của người đăng nhập | `[scheduled phase sau]`; phase 1 mở rộng tại chỗ (Quy tắc 1) |
| Nhật ký hệ thống, Đối soát IDRS thành tab của Bảng điều khiển | `[rejected]` (quyết định 8); bốn tab của v1.1 chỉ chia nội dung sẵn có của trang |
| Nhãn tab có số đếm hoặc tô màu theo ngưỡng bất thường | `[rejected]` (A2 bố cục, phương án b) |

### B6. Assumptions & Constraints

**B6.1 Giả định**
- Hệ thống lưu từng lượt liên kết kèm thời điểm, tenant, kết quả, bước dừng và nguyên nhân (lời anh 11/12/2026: tracking được thành công / thất bại; bước và nguyên nhân `[ĐỐI CHIẾU]` C1.1).
- Quyền xem từng màn đích có sẵn giữ như hiện tại; Bảng điều khiển không mở quyền mới.

**B6.2 Ràng buộc**
- Không hiện dữ liệu cá nhân ở Bảng điều khiển và màn Lượt liên kết: không mã OneID, mã người dùng, họ tên, số điện thoại, căn cước.
- Phase 1 chỉ cải thiện UI/UX, trừ ngoại lệ API lượt liên kết (quyết định 9) và truy vấn đếm cho chỉ số 7, 28 (quyết định 2).
- Khung màn danh sách cố định và vùng công cụ gọn (PRD-C v1.11 quyết định 30, 31) áp cho màn Lượt liên kết.
- Tên nhóm và mục dùng đúng chữ trên menu trái.

**B6.3 Quy tắc nghiệp vụ**

**Quy tắc 1. Bố cục Bảng điều khiển (từ trên xuống; quyết định 25–27).**
1. **Đầu trang:** tiêu đề "Bảng điều khiển", ô Phạm vi, ô Kỳ, nút "Làm mới", dòng "Tính đến dd/mm/yyyy HH:mm".
2. **Hàng tóm tắt** (một hàng, ngay dưới đầu trang). Năm số theo thứ tự:
   - Chờ tôi duyệt (chỉ số 1);
   - Sắp quá hạn (2);
   - Ca quá hạn (11);
   - Tỷ lệ liên kết thất bại (32);
   - Cảnh báo cấu hình: số thẻ đang > 0 trong 21, 22, 24, 28. Bằng 0 thì hiện "0", không ẩn.
   Trạng thái của mỗi ô số:
   - Đang tải: khung chờ trong ô, không hiện số cũ.
   - Lỗi: chữ "Lỗi" kèm dấu lỗi (B11.27), không hiện 0 (Quy tắc 8).
   - Tỷ lệ liên kết thất bại khi không có lượt nào trong kỳ: "0 lượt"; có lượt nhưng 0 lượt kết thúc: "—" như thẻ 32.
   Số ẩn theo vai như thẻ gốc (Quy tắc 4). Bấm một số thì chuyển sang tab chứa chỉ số đó và cuộn tới thẻ (quyết định 28).
3. **Dải tab:** Việc của tôi · Hàng chờ & ca · Liên kết & sự cố · Cảnh báo cấu hình (B11.26). Đầu trang, hàng tóm tắt và dải tab cố định khi cuộn.
   - Sau đăng nhập, mở trang luôn vào Việc của tôi. Vai không có tab này vào tab đầu tiên còn hiện (quyết định 27).
   - Trong phiên, quay lại từ màn đích (trình duyệt hoặc mục Bảng điều khiển trên menu) giữ tab (quyết định 31).
   - Tải lại trang, hoặc mở Bảng điều khiển ở thẻ trình duyệt mới: vào Việc của tôi như lúc mở trang (quyết định 27); kỳ, phạm vi về mặc định.
   - Đổi tab không tải lại số. Kỳ, Phạm vi, "Làm mới" áp cho hàng tóm tắt và cả bốn tab.
4. **Tab Việc của tôi:** bốn thẻ (chỉ số 1–4) và danh sách việc.
   - Một dòng một việc: Loại việc ("Đề nghị", "Ca", "Lệnh thu hồi") · Tên đối tượng (đề nghị: "[Loại] · [tên cụ thể]" như đầu hộp, PRD-C quyết định 47; ca: mã ca; lệnh thu hồi: mã lệnh) · hạn còn lại (tô đỏ theo PRD-C quyết định 39) · nút "Mở". Không có tên khách, số điện thoại, mã OneID, ứng dụng của ca.
   - Xếp: việc quá hạn trước, rồi hạn gần nhất trước.
   - Hiện 7 dòng đầu. Hơn 7 việc thì có nút "Xem tất cả (N)": mở rộng danh sách **tại chỗ**, tối đa 50 dòng; nút đổi thành "Thu gọn". Quá 50 thì dòng cuối B11.20.
   - "Mở": đề nghị mở hộp đề nghị ở Yêu cầu phê duyệt; đề nghị của ca và ca mở trang ca; lệnh thu hồi mở hộp chi tiết lệnh.
5. **Tab Hàng chờ & ca:** ba nhóm có tiêu đề nhỏ (B11.4):
   - "Yêu cầu phê duyệt": chỉ số 6, 7, 19 và biểu đồ một (chỉ số 5, thanh ngang theo Loại). Chỉ số 7 là số theo kỳ, ghi kỳ đang chọn dưới số.
   - "Ca và thu hồi đồng ý": chỉ số 10, 11, 15.
   - "Ứng dụng": chỉ số 16, 17.
   Nhóm không còn thẻ nào theo vai thì ẩn cả nhóm.
6. **Tab Liên kết & sự cố:** chỉ số 32, 31; biểu đồ hai (lượt liên kết thất bại theo bước, cột chồng theo ngày trong kỳ, mỗi màu một bước); chỉ số 12; câu phạm vi B11.14.
   - Thẻ 32 **luôn hiện**. Thẻ 31 luôn hiện, trừ khi Phạm vi là một ứng dụng (Quy tắc 5, thẻ ẩn).
   - Không có số thì hiện câu trong thẻ: 32 hiện B11.15, hoặc tỷ lệ "—" khi 0 lượt kết thúc; 31 hiện B11.21.
   - Thẻ 12 chỉ hiện khi số > 0. Thẻ 12 không hiện và thẻ 32 có 0 lượt thất bại thì hiện thêm B11.12 dưới thẻ 32.
7. **Tab Cảnh báo cấu hình:** chỉ số 21, 22, 24, 28; mỗi thẻ chỉ hiện khi số > 0. Không có thẻ nào thì hiện B11.13.
- Tab Liên kết & sự cố và tab Cảnh báo cấu hình luôn hiện với mọi vai (quyết định 30). Tab Việc của tôi chỉ hiện với vai có việc duyệt hoặc xử lý (Quy tắc 4).
- Ở 1366 × 768, với cả 6 người anh Nam, anh Tuấn, chị Mai, anh Tú, anh Khoa, chị Hoa, chiều cao cuộn của trang ở mỗi tab (Việc của tôi thu gọn 7 dòng) không quá 1,3 lần chiều cao khung nhìn.

**Quy tắc 2. Hai mươi chỉ số.** "Mình" là người đăng nhập. Ai thấy theo Quy tắc 4. Số thứ tự giữ theo file khám phá để đối chiếu; không phải mã.

| Chỉ số | Tên trên thẻ | Tab | Cách tính | Loại số | Bấm thì mở |
|---|---|---|---|---|---|
| 1 | Chờ tôi duyệt | Việc của tôi | Tổng ba phần, tách ở dòng phụ, mỗi phần một liên kết: (a) đề nghị Chờ duyệt mình duyệt được, không do mình gửi = **số trên menu Yêu cầu phê duyệt** (PRD-C quyết định 41); (b) ca ở bước Chờ duyệt có đề nghị mình duyệt được, không do mình gửi (duyệt ở trang ca, PRD-C quyết định 40); (c) lệnh thu hồi Chờ duyệt mình duyệt được, không do mình gửi = số trên menu Thu hồi đồng ý (PRD-H quyết định 4) | Hiện tại | Số chính: mở rộng danh sách việc tại chỗ, lọc ba loại này. (a) Yêu cầu phê duyệt tab Chờ duyệt, chip "Từ Bảng điều khiển: Tôi duyệt được" (tab Chờ duyệt gồm cả đề nghị của mình, quyết định 41). (b) Ca xung đột, Bước "Chờ duyệt". (c) Thu hồi đồng ý, Danh sách lệnh, Tình trạng Chờ duyệt, chip "Từ Bảng điều khiển: Tôi duyệt được" |
| 2 | Sắp quá hạn | Việc của tôi | Việc của chỉ số 1 và 4 còn ≤ 1 ngày làm việc tới hạn của bước hiện tại (PRD-C quyết định 39), kể cả đã quá hạn | Hiện tại | Mở rộng danh sách việc tại chỗ, chỉ việc sắp quá hạn |
| 3 | Bị trả lại | Việc của tôi | Đề nghị do mình gửi, trạng thái Bị trả lại | Hiện tại | Yêu cầu phê duyệt tab Của tôi, Trạng thái Bị trả lại |
| 4 | Ca của tôi | Việc của tôi | Ca có Người phụ trách là mình, Bước khác Đã đóng | Hiện tại | Ca xung đột, Bước "Chưa đóng", chip "Ca của tôi" bật (PRD-D Quy tắc 2) |
| 5 | Đề nghị chờ duyệt theo loại | Hàng chờ & ca (biểu đồ một) | Đề nghị Chờ duyệt mình xem được, theo cột Loại (Cấu hình · Nội dung · Ưu đãi · Consent, PRD-C quyết định 47) | Hiện tại | Yêu cầu phê duyệt tab Chờ duyệt, ô Loại theo thanh đã bấm |
| 6 | Rủi ro cao đang chờ | Hàng chờ & ca | Đề nghị Chờ duyệt mang huy hiệu Rủi ro cao theo danh sách PRD-C quyết định 32 | Hiện tại | Yêu cầu phê duyệt tab Chờ duyệt, chip "Từ Bảng điều khiển: Rủi ro cao" (bộ lọc Rủi ro đã bỏ ở phase 1, PRD-C quyết định 42) |
| 7 | Hết hạn trong kỳ | Hàng chờ & ca | Đề nghị chuyển Đã hết hạn trong kỳ đang chọn (theo thời điểm hết hạn, không theo ngày gửi) | Theo kỳ | Yêu cầu phê duyệt tab Tất cả, Trạng thái Đã hết hạn, chip "Từ Bảng điều khiển: Hết hạn từ dd/mm/yyyy đến dd/mm/yyyy"; ô Ngày gửi để trống |
| 10 | Ca chưa đóng | Hàng chờ & ca | Ca theo Bước: Chưa nhận, Đang xử lý, Chờ duyệt, Chờ thi hành, Thi hành lỗi (số như bộ lọc Bước của trang ca, PRD-D Quy tắc 2) | Hiện tại | Số chính: Ca xung đột, Bước "Chưa đóng". Từng bước: Bước đó |
| 11 | Ca quá hạn | Hàng chờ & ca | Ca chưa đóng đã quá hạn của bước hiện tại (Hạn xử lý, Hạn duyệt hay Hạn thi hành, PRD-D Quy tắc 1); dòng phụ số ngày quá hạn lớn nhất | Hiện tại | Ca xung đột, Bước "Chưa đóng", chip "Chỉ quá hạn" bật, sắp "Hạn gần nhất trước" |
| 12 | Ca thi hành lỗi | Liên kết & sự cố | (Quyết định 23) Ca ở Bước Thi hành lỗi cộng ca ở Bước Chờ thi hành; dòng phụ tách hai số | Hiện tại | Từng số: Ca xung đột, Bước đó |
| 15 | Lệnh thu hồi đang treo | Hàng chờ & ca | Lệnh Đang thu hồi; dòng phụ số "Cần gửi tay" | Hiện tại | Thu hồi đồng ý, Danh sách lệnh, Tình trạng Đang thu hồi; dòng phụ bật nút "Cần gửi tay" |
| 16 | Ứng dụng | Hàng chờ & ca | Tenant theo Hoạt động · Mới tạo · Ngưng sử dụng | Hiện tại | Danh sách ứng dụng, ô Trạng thái theo số đã bấm |
| 17 | Kẹt kích hoạt | Hàng chờ & ca | Tenant Mới tạo còn điều kiện kích hoạt chưa đạt; dòng phụ tên tối đa 3 tenant kèm "còn N điều kiện" | Hiện tại | Danh sách ứng dụng, Trạng thái Mới tạo, ô Cần xử lý "Còn thiếu điều kiện" (PRD-E1 quyết định 13); tên tenant mở trang tenant tab Tổng quan |
| 19 | Nội dung chờ phát hành | Hàng chờ & ca | Đề nghị Loại Nội dung, Chờ duyệt, mình xem được | Hiện tại | Yêu cầu phê duyệt tab Chờ duyệt, ô Loại Nội dung |
| 21 | Chưa khai application AuthOM | Cảnh báo cấu hình | Số ứng dụng chưa khai application trên AuthOM; dòng phụ "Ứng dụng đã khai application N/M" như khối Đang áp dụng của bản gốc (quét QC 28/11 mục 3.3) | Hiện tại | Đăng nhập AuthOM tab Tổng quan, bảng Ứng dụng lọc "Chưa khai application" |
| 22 | AuthOM cần chú ý | Cảnh báo cấu hình | Số dòng khối "Cần chú ý" | Hiện tại | Đăng nhập AuthOM tab Tổng quan, cuộn tới khối Cần chú ý |
| 24 | Xoay khoá đang dở | Cảnh báo cấu hình | Số dòng dữ liệu còn ở version khoá cũ (khối Số dòng theo version); dòng phụ số máy chủ chưa "Sẵn sàng" (khối Máy chủ đang chạy), theo màn đọc của bản gốc (quét QC 28/11 mục 3.5) | Hiện tại | Xoay khoá định danh (màn chỉ đọc theo bản gốc) |
| 28 | Thao tác bị từ chối / lỗi | Cảnh báo cấu hình | Dòng Nhật ký hệ thống có Kết quả Bị từ chối hoặc Lỗi trong kỳ | Theo kỳ | Nhật ký hệ thống, Kết quả Bị từ chối và Lỗi (chip khi ô chỉ chọn một giá trị), ngày theo kỳ, lọc Phạm vi / App theo phạm vi đang chọn |
| 31 | Ứng dụng liên kết thất bại cao nhất | Liên kết & sự cố | Tối đa năm tenant có tỷ lệ thất bại cao nhất trong kỳ, chỉ tenant có từ 20 lượt kết thúc (quyết định 14). Bằng tỷ lệ thì nhiều lượt thất bại hơn đứng trước. Không tenant nào đủ 20 lượt: B11.21. Phạm vi đang là một ứng dụng: thẻ ẩn | Theo kỳ | Lượt liên kết, lọc tenant đã bấm |
| 32 | Lượt liên kết thất bại | Liên kết & sự cố | Lượt thất bại ÷ lượt kết thúc trong kỳ; khách bỏ dở không tính vào cả hai, hiện ở dòng phụ. Có lượt nhưng 0 lượt kết thúc: tỷ lệ hiện "—", dòng phụ vẫn có số bỏ dở. Không có lượt nào: B11.15 | Theo kỳ | Lượt liên kết với kỳ, phạm vi đang chọn; phần cột ở biểu đồ hai mở màn lọc thêm bước và ngày |

**Quy tắc 3. Bấm số mở màn lọc sẵn.**
- Mọi số, dòng danh sách, thanh và phần cột biểu đồ đều bấm được (quyết định 8).
- Màn đích mở với điều kiện của chỉ số, cộng kỳ và phạm vi đang chọn nếu màn đích có ô tương ứng.
- Màn đích chưa có điều khiển đúng điều kiện thì hiện chip "Từ Bảng điều khiển: {điều kiện}" có nút bỏ (quyết định 12). Màn có sẵn điều khiển (Bước, chip "Ca của tôi", "Chỉ quá hạn") thì bật điều khiển đó, không dùng chip.
- **Số trên thẻ bằng số dòng màn đích sau khi lọc**, cùng một nguồn dữ liệu. Không có ngoại lệ: chỗ màn đích mặc định rộng hơn (tab Chờ duyệt gồm cả đề nghị của mình) thì chip thu hẹp cho khớp.
- Từ màn đích, quay lại của trình duyệt hoặc mục Bảng điều khiển trên menu về Bảng điều khiển với tab, kỳ, phạm vi cũ (quyết định 31).
- Số trên hàng tóm tắt không mở màn đích; nó chuyển tab và cuộn tới thẻ (quyết định 28). Số trên hàng tóm tắt bằng số trên thẻ tương ứng.

**Quy tắc 4. Theo vai.**
- Một trang; tab và thẻ hiện khi vai của người đăng nhập mở được màn đích. Không mở được thì ẩn hẳn, không hiện số 0.
- Người có nhiều vai thấy hợp các tab và thẻ.
- Vai không có việc để duyệt hay xử lý (ví dụ Chỉ đọc, PRD-C quyết định 41: chỉ có Xem): không có tab Việc của tôi, không có số Chờ tôi duyệt, Sắp quá hạn trên hàng tóm tắt; mở trang vào tab Hàng chờ & ca (quyết định 27, 32).
- Số trên hàng tóm tắt hiện khi vai thấy thẻ gốc của số đó.
- Bảng điều khiển không mở quyền mới; số đếm tính trên phạm vi người đó xem được.
- Liên kết "Xem trong Đối soát IDRS" ở màn Lượt liên kết ẩn với vai không mở được Đối soát IDRS.

**Quy tắc 5. Kỳ và phạm vi.**
- Ô Kỳ: Hôm nay · 7 ngày qua (mặc định) · 30 ngày qua · 90 ngày qua · Tuỳ chọn (Từ ngày, Đến ngày).
- Tuỳ chọn: Từ ngày không sớm hơn 90 ngày trước hôm nay (giới hạn giữ dữ liệu giả định, `[ĐỐI CHIẾU]` C1.1); Đến ngày không sau hôm nay; Đến ngày không trước Từ ngày. Sai thì hiện B11.11, B11.22 hoặc B11.23 dưới ô, không áp.
- Kỳ chỉ áp cho chỉ số theo kỳ (7, 28, 31, 32 và biểu đồ hai). Thẻ số hiện tại có dòng "Tính đến HH:mm".
- Ô Phạm vi: Tất cả ứng dụng hoặc một ứng dụng. Chỉ số không tách được theo ứng dụng (21, 22, 24) ghi "Toàn hệ thống" khi đang chọn một ứng dụng. Chỉ số 31 ẩn khi đang chọn một ứng dụng.
- Số làm mới khi mở trang và khi bấm "Làm mới"; không tự chạy.

**Quy tắc 6. Màn Lượt liên kết.**
- Trong nhóm Theo dõi, sau Bảng điều khiển. Khung màn danh sách cố định (PRD-C quyết định 30, 31).
- Công cụ một hàng: Kỳ, Phạm vi, Bước dừng, Nhóm nguyên nhân, "Đặt lại" khi đang lọc. Kỳ Tuỳ chọn theo luật Quy tắc 5.
- Khối số: Lượt kết thúc · Thành công · Thất bại · Tỷ lệ thất bại · Khách bỏ dở (riêng).
- Bảng **Bước × nguyên nhân**: hàng là 5 bước (B11.17); cột là 3 nhóm thất bại và cột Khách bỏ dở (B11.18, quyết định 11), có hàng tổng. Bấm ô lọc cả màn theo bước và nhóm đó.
- Hàng Đối khớp IDRS có liên kết "Xem trong Đối soát IDRS" (ẩn theo Quy tắc 4) mở Đối soát lọc sẵn tenant, kỳ và nhóm kết quả tương ứng.
- Bảng **theo ứng dụng**: Ứng dụng · Lượt kết thúc · Thất bại · Tỷ lệ · Nguyên nhân nhiều nhất; sắp tỷ lệ giảm dần, bằng tỷ lệ thì nhiều lượt thất bại hơn trước. Bấm tên ứng dụng lọc cả màn.
- Không có mã OneID, mã người dùng, họ tên, số điện thoại (quyết định 10).
- Đang tải: khung chờ ở khối số và hai bảng. Lỗi tải: B11.24 và nút "Thử lại" ở giữa màn, không vẽ bảng. Rỗng: B11.15.

**Quy tắc 7. Menu.** Bốn nhóm như B4. Nhóm "Tra cứu & nhật ký" bỏ. Đề nghị loại Thông số hệ thống thuộc nhóm Cấu hình dùng chung ở ô lọc Nhóm và cột Nhóm của Yêu cầu phê duyệt (thay một phần PRD-C quyết định 35). Số trên menu giữ như hiện tại.

**Quy tắc 8. Tải và lỗi.**
- Mỗi thẻ tải riêng. Đang tải: khung chờ trong thẻ, không hiện số cũ.
- Quá 10 giây chưa có số thì coi là lỗi `[ĐỐI CHIẾU]` NFR (C1.9).
- Thẻ lỗi hiện B11.10 và nút "Thử lại" trong thẻ; thẻ khác vẫn hiện. Không hiện số 0 khi lỗi.
- Hàng tóm tắt: số có thẻ gốc lỗi hiện "Lỗi" kèm dấu lỗi (B11.27), kể cả khi tab chứa thẻ đó đang không mở. Số Cảnh báo cấu hình hiện "Lỗi" khi một trong bốn thẻ 21, 22, 24, 28 lỗi. Bấm vẫn chuyển tới thẻ lỗi để Thử lại.
- Lỗi API lượt liên kết làm thẻ 31, 32 và biểu đồ hai cùng lỗi; biểu đồ lỗi hiện B11.10 và "Thử lại" trong khung biểu đồ.
- Biểu đồ không có dữ liệu trong kỳ: khung biểu đồ hiện B11.15 (biểu đồ hai) hoặc B11.2 (biểu đồ một, khi không có đề nghị chờ duyệt).

**B6.4 Quyền vai trò × hành động** (`[ĐỐI CHIẾU]` C1.4)

| Tab / màn | Cấu hình hệ thống | Quản trị nội dung | Xử lý ca | Duyệt ca | Chỉ đọc |
|---|---|---|---|---|---|
| Việc của tôi: đề nghị chờ duyệt (chỉ số 1a), bị trả lại (3) | Có | Có (phát hành nội dung) | Không | Không | Không |
| Việc của tôi: đề nghị của ca (1b) | Không | Không | Không | Có | Không |
| Việc của tôi: ca của tôi (4) | Không | Không | Có | Không | Không |
| Việc của tôi: lệnh thu hồi (1c) | Không | Không | Không | Có (người duyệt, PRD-H quyết định 9) | Không |
| Số nhóm Ca xung đột (10–12) | Không | Không | Có | Có | Có `[ĐỐI CHIẾU]` (PRD-D v1.4 bảng quyền, dòng "Xem sổ ca, trang ca") |
| Số Thu hồi đồng ý (15) | Không | Không | Có | Có | Có |
| Số Yêu cầu phê duyệt (5–7, 19), Ứng dụng (16, 17), Cấu hình dùng chung (21, 22, 24) | Có | Có | Có | Có | Có |
| Nhật ký hệ thống (28) | Có | Có | Có | Có | Có (giữ hiện trạng: mọi vai mở được, PRD-G lát 1 v1.1 B6.4) |
| Màn Lượt liên kết, chỉ số 31, 32 (quyết định 22) | Có | Có | Có | Có | Có |
| Liên kết "Xem trong Đối soát IDRS" | Theo quyền xem Đối soát IDRS hiện có | | | | |

**B6.5 Vòng đời:** không có thực thể mới; chỉ đọc.

### B7. Phụ thuộc giữa Epic `[ĐỐI CHIẾU]`

Epic chứa Bảng điều khiển và màn Lượt liên kết chưa có. Phụ thuộc: Epic liên kết (dữ liệu lượt liên kết), Epic hàng chờ đề nghị, Ca xung đột, Thu hồi đồng ý, Tra cứu & nhật ký (màn đích).

### B8. Dependencies & Integrations

| Hệ thống | Dùng gì | Khi lỗi |
|---|---|---|
| OneID Core: dữ liệu lượt liên kết | Đếm theo kỳ, bước, nguyên nhân, tenant (API mới) | Thẻ 31, 32, biểu đồ hai hiện B11.10; màn Lượt liên kết hiện B11.24 |
| OneID Admin: hàng chờ, ca, lệnh thu hồi, tenant, AuthOM, xoay khoá, nhật ký | Truy vấn đếm có sẵn; 7, 28 cần truy vấn mới | Thẻ đó hiện B11.10 |
| ECMP, IDRS, MTP, VNeID, AuthOM, FDP | Không gọi trực tiếp | Không áp; health check ở board TO |

### B9. Non-Functional Requirements `[ĐỐI CHIẾU]`

| Yêu cầu | Giá trị |
|---|---|
| Thời gian mở Bảng điều khiển | `[CHƯA CÓ]` theo NFR portal |
| Thời gian coi một thẻ là lỗi tải | 10 giây (Vision đặt, `[ĐỐI CHIẾU]` C1.9) |
| Độ tươi của số | Tại lúc mở trang hoặc bấm Làm mới |
| Thời gian giữ dữ liệu lượt liên kết | Ít nhất 90 ngày để chọn kỳ 90 ngày `[ĐỐI CHIẾU]` C1.1 |
| Kiểm quyền | Ở server cho từng số đếm |

### B10. Kịch bản nghiệm thu nghiệp vụ

Dữ liệu giả ở B13 (có số mẫu). Mỗi kịch bản một hành động, một kết quả.

**B10.1 Mở trang và theo vai (Quy tắc 1, 4)**
1. Happy: anh Nam (Cấu hình hệ thống) đăng nhập → mở Bảng điều khiển; mục Bảng điều khiển được chọn, đứng đầu nhóm Theo dõi.
2. Happy: anh Nam thấy tab Việc của tôi đang mở, có Chờ tôi duyệt 9, Bị trả lại 1; không thấy Ca của tôi; tab Hàng chờ & ca không có nhóm Ca và thu hồi đồng ý; tab Liên kết & sự cố không có thẻ 12.
3. Alt: đổi sang anh Tuấn (Xử lý ca) → qua các tab thấy Ca của tôi 3, thẻ 10, 11, 12, Lệnh thu hồi đang treo; không thấy Bị trả lại, Chờ tôi duyệt.
4. Alt: đổi sang chị Mai (Duyệt ca) → tab Việc của tôi có Chờ tôi duyệt 4, dòng phụ "Ca 1 · Lệnh thu hồi 3"; không thấy phần Đề nghị.
5. Edge: đổi sang anh Tú (Chỉ đọc) → không có tab Việc của tôi; trang mở ở tab Hàng chờ & ca; hàng tóm tắt có Ca quá hạn, Tỷ lệ liên kết thất bại, Cảnh báo cấu hình; qua các tab thấy thẻ 5–7, 10–12, 15–17, 19, 21, 22, 24, 28, 31, 32 (trang ca mở được với Chỉ đọc theo PRD-D v1.4).
6. Edge: anh Khoa (Xử lý ca và người duyệt thu hồi) → thấy Ca của tôi và Chờ tôi duyệt có phần Lệnh thu hồi.
7. Alt: đổi sang chị Hoa (Quản trị nội dung) → tab Việc của tôi có Chờ tôi duyệt 0 (4 đề nghị Nội dung đều do chị Hoa gửi); tab Hàng chờ & ca có thẻ Nội dung chờ phát hành 4.
8. Edge (dữ liệu cá nhân): anh Tuấn xem danh sách việc → dòng ca chỉ có mã ca, hạn, "Mở"; không có tên khách, số điện thoại, mã OneID, ứng dụng.

**B10.2 Tab Việc của tôi (chỉ số 1–4)**
1. Happy: anh Nam bấm phần "Đề nghị 9" của Chờ tôi duyệt → Yêu cầu phê duyệt tab Chờ duyệt với chip "Từ Bảng điều khiển: Tôi duyệt được", 9 dòng.
2. Happy: chị Mai bấm "Mở" ở dòng một lệnh thu hồi → hộp chi tiết lệnh đó.
3. Happy: anh Nam bấm Bị trả lại → tab Của tôi, Trạng thái Bị trả lại, 1 dòng.
4. Happy: anh Tuấn bấm Ca của tôi → Ca xung đột, Bước "Chưa đóng", chip "Ca của tôi" bật, 3 dòng.
5. Edge: đề nghị gửi thứ Hai tuần trước, hạn 7 ngày, mốc "bây giờ" là thứ Sáu 15:00 và hạn là thứ Hai 10:00 tuần sau (còn 1 ngày làm việc) → có trong Sắp quá hạn, tô đỏ.
6. Happy: anh Nam bấm "Xem tất cả (9)" → danh sách mở rộng tại chỗ 9 dòng; nút thành "Thu gọn".
7. Edge: anh Nam bấm Sắp quá hạn → danh sách chỉ còn 2 việc sắp quá hạn.
8. Edge: đề nghị do chính anh Nam gửi → không tính vào Chờ tôi duyệt của anh Nam.

**B10.3 Số và màn đích (Quy tắc 2, 3)**
1. Happy: bấm thanh "Cấu hình" ở biểu đồ một (11 đề nghị) → tab Chờ duyệt, Loại Cấu hình, 11 dòng.
2. Happy: bấm Rủi ro cao đang chờ (4) → tab Chờ duyệt, chip "Từ Bảng điều khiển: Rủi ro cao", 4 dòng đều có huy hiệu Rủi ro cao.
3. Happy: chọn Kỳ 30 ngày qua, bấm Hết hạn trong kỳ (3) → tab Tất cả, Trạng thái Đã hết hạn, chip kỳ hết hạn, 3 dòng; có một đề nghị gửi trước kỳ, hết hạn trong kỳ.
4. Happy: anh Tuấn bấm Ca quá hạn (2) → Ca xung đột, chip "Chỉ quá hạn", 2 dòng.
5. Happy: chị Mai bấm dòng phụ "Cần gửi tay 2" → Danh sách lệnh, nút Cần gửi tay bật, 2 dòng.
6. Happy: bấm tên Xe Demo ở Kẹt kích hoạt → trang tenant Xe Demo tab Tổng quan.
7. Happy: bấm Kẹt kích hoạt (3) → Danh sách ứng dụng, Mới tạo, Cần xử lý "Còn thiếu điều kiện", 3 dòng.
8. Happy: bấm Chưa khai application AuthOM (10) → Đăng nhập AuthOM tab Tổng quan, bảng lọc Chưa khai application, 10 dòng.
9. Happy: bấm Thao tác bị từ chối / lỗi (4) → Nhật ký hệ thống, Kết quả Bị từ chối và Lỗi, 4 dòng trong 7 ngày qua.
10. Happy: anh Tuấn bấm "Chờ thi hành" ở Ca chưa đóng → Ca xung đột, Bước Chờ thi hành.
11. Happy: anh Tuấn bấm Ca thi hành lỗi, số Thi hành lỗi (1) → Ca xung đột, Bước Thi hành lỗi, 1 dòng.
12. Happy: bấm Mới tạo (5) ở thẻ Ứng dụng → Danh sách ứng dụng, Trạng thái Mới tạo, 5 dòng.
13. Happy: chị Hoa bấm Nội dung chờ phát hành (4) → tab Chờ duyệt, Loại Nội dung, 4 dòng.
14. Happy: bấm AuthOM cần chú ý (2) → Đăng nhập AuthOM tab Tổng quan, khối Cần chú ý ở giữa màn.
15. Happy: bấm Xoay khoá đang dở (1.200 dòng) → Xoay khoá định danh, khối Số dòng theo version có 1.200 dòng ở version cũ.
16. Alt: ở màn đích của B10.2.1, bấm × trên chip → tab Chờ duyệt đủ dòng, kể cả đề nghị của anh Nam.
17. Alt: ở tab Cảnh báo cấu hình, bấm Chưa khai application AuthOM rồi quay lại → Bảng điều khiển ở tab Cảnh báo cấu hình, Kỳ và Phạm vi như trước.
18. Edge: sau khi đã duyệt một đề nghị ở màn đích, bấm quay lại → Chờ tôi duyệt vẫn 9.
19. Edge: tiếp B10.3.18, bấm Làm mới → Chờ tôi duyệt 8.

**B10.4 Kỳ và phạm vi (Quy tắc 5)**
1. Happy: đổi Kỳ từ 7 ngày qua sang 30 ngày qua → chỉ số 7 từ 2 thành 3; Ca chưa đóng không đổi.
2. Happy: chọn Phạm vi Cafe Demo → qua các tab: thẻ 21, 22, 24 ghi "Toàn hệ thống"; thẻ 31 ẩn; thẻ 28 chỉ đếm dòng nhật ký của Cafe Demo.
3. Error: Tuỳ chọn, Đến ngày trước Từ ngày → B11.11, không áp.
4. Error: Tuỳ chọn, Từ ngày 120 ngày trước → B11.22, không áp.
5. Error: Tuỳ chọn, Đến ngày là ngày mai → B11.23, không áp.
6. Happy: Phạm vi Cafe Demo, bấm Thao tác bị từ chối / lỗi → Nhật ký hệ thống, lọc Phạm vi / App là Cafe Demo.

**B10.5 Lượt liên kết (Quy tắc 6, chỉ số 31, 32)**
1. Happy: bấm Lượt liên kết thất bại (7 ngày qua: 120 thất bại / 1.000 kết thúc, 12%) → màn Lượt liên kết, Thất bại 120.
2. Happy: bấm phần "Đồng ý điều khoản (ECMP)" của cột một ngày ở biểu đồ hai → màn lọc bước đó và ngày đó.
3. Happy: ở màn Lượt liên kết, bấm ô Đối khớp IDRS × Không tìm được tài khoản phù hợp → màn lọc theo ô đó.
4. Happy: tiếp B10.5.3, bấm "Xem trong Đối soát IDRS" → Đối soát IDRS lọc sẵn kỳ và nhóm kết quả.
5. Happy: bấm Xe Demo ở chỉ số 31 (30%) → màn lọc Xe Demo, Tỷ lệ thất bại 30%.
6. Edge: Trà Demo có 12 lượt kết thúc, 6 thất bại → không có ở chỉ số 31; có ở bảng theo ứng dụng.
7. Edge: khách bỏ dở 100 lượt → không tính vào tỷ lệ; khối số ghi Khách bỏ dở 100.
8. Edge: kỳ Hôm nay khi chưa có lượt nào → thẻ 32 và màn hiện B11.15.
9. Error: API lượt liên kết lỗi → thẻ 31, 32, biểu đồ hai hiện B11.10 và Thử lại; thẻ khác vẫn có số.
10. Error: mở màn Lượt liên kết khi API lỗi → B11.24 và Thử lại.
11. Edge: màn không có cột hay ô nào hiện mã OneID, mã người dùng, họ tên, số điện thoại.
12. Edge: kỳ chỉ có Trà Demo dưới 20 lượt và mọi tenant khác dưới 20 → chỉ số 31 hiện B11.21.
13. Edge: anh Tú (Chỉ đọc), giả sử không mở được Đối soát IDRS → hàng Đối khớp IDRS không có liên kết "Xem trong Đối soát IDRS".

**B10.6 Menu (Quy tắc 7)**
1. Happy: menu có bốn nhóm theo B4; không còn "Tra cứu & nhật ký".
2. Happy: Thông số hệ thống mở từ nhóm Cấu hình dùng chung, nội dung như cũ.
3. Happy: ô lọc Nhóm ở Yêu cầu phê duyệt không còn "Tra cứu & nhật ký"; đề nghị Thông số hệ thống ở nhóm Cấu hình dùng chung.
4. Alt: "Xem trong Nhật ký hệ thống" từ hộp đề nghị mở Nhật ký, mục Nhật ký hệ thống được chọn trong nhóm Theo dõi.

**B10.7 Tải, lỗi và rỗng (Quy tắc 1, 8)**
1. Error: thẻ Ca chưa đóng lỗi tải → B11.10 và Thử lại.
2. Happy: tiếp B10.7.1, bấm Thử lại thành công → thẻ hiện số.
3. Edge: thẻ chưa có số sau 10 giây → B11.10.
4. Edge: không có sự cố → tab Liên kết & sự cố vẫn hiện, có B11.12.
5. Edge: không có cảnh báo cấu hình → tab Cảnh báo cấu hình vẫn hiện, có B11.13; số Cảnh báo cấu hình trên hàng tóm tắt là 0.
6. Edge: không có việc → tab Việc của tôi hiện B11.2.
7. Edge: không có đề nghị chờ duyệt → biểu đồ một hiện B11.2 trong khung.
8. Error: thẻ 32 lỗi khi đang ở tab Việc của tôi → ô Tỷ lệ liên kết thất bại trên hàng tóm tắt hiện "Lỗi" kèm dấu lỗi; bấm số → tab Liên kết & sự cố, thẻ 32 có B11.10 và Thử lại.

**B10.8 Hàng tóm tắt và tab (Quy tắc 1, quyết định 25–31)**
1. Happy: anh Nam đăng nhập → tab Việc của tôi đang mở; hàng tóm tắt: Chờ tôi duyệt 9 · Sắp quá hạn 2 · Tỷ lệ liên kết thất bại 12% · Cảnh báo cấu hình 4; không có Ca quá hạn.
2. Happy: anh Nam bấm Tỷ lệ liên kết thất bại 12% → tab Liên kết & sự cố mở, thẻ 32 ở đầu khung nhìn; không mở màn Lượt liên kết.
3. Happy: anh Nam bấm Cảnh báo cấu hình 4 → tab Cảnh báo cấu hình có đúng 4 thẻ.
4. Happy: anh Tuấn bấm Ca quá hạn 2 → tab Hàng chờ & ca, thẻ Ca quá hạn 2; bấm thẻ → Ca xung đột, chip "Chỉ quá hạn", 2 dòng.
5. Happy: ở tab Liên kết & sự cố, đổi Kỳ sang 30 ngày qua → thẻ 32 hiện số của 30 ngày qua, số Tỷ lệ liên kết thất bại trên hàng tóm tắt bằng số thẻ 32, vẫn ở tab Liên kết & sự cố.
6. Alt: đang ở tab Hàng chờ & ca, cuộn xuống → đầu trang, hàng tóm tắt, dải tab vẫn ở trên cùng.
7. Edge: anh Nam đăng xuất khi đang ở tab Cảnh báo cấu hình, đăng nhập lại → mở tab Việc của tôi.
8. Edge: chị Hoa (Quản trị nội dung) → tab Hàng chờ & ca có nhóm Yêu cầu phê duyệt và Ứng dụng, không có nhóm Ca và thu hồi đồng ý.
9. Happy: anh Nam, mở từng tab đối chiếu → Chờ tôi duyệt 9 = thẻ 1 là 9; Sắp quá hạn 2 = thẻ 2 là 2; Tỷ lệ liên kết thất bại 12% = thẻ 32 là 12%; Cảnh báo cấu hình 4 = tab Cảnh báo cấu hình có 4 thẻ.
9b. Happy: anh Tuấn, mở tab Hàng chờ & ca → Ca quá hạn 2 trên hàng tóm tắt = thẻ 11 là 2.
10. Edge: ở 1366 × 768 (khung nhìn cao 768 px), lần lượt 6 người anh Nam, anh Tuấn, chị Mai, anh Tú, anh Khoa, chị Hoa, mở từng tab còn hiện → chiều cao cuộn của trang không quá 998 px (1,3 lần khung nhìn).
11. Edge: anh Nam đang ở tab Cảnh báo cấu hình, tải lại trang → mở tab Việc của tôi, Kỳ 7 ngày qua, Phạm vi Tất cả ứng dụng.
12. Edge: kỳ Hôm nay chưa có lượt liên kết nào → ô Tỷ lệ liên kết thất bại hiện "0 lượt".
12b. Edge: kỳ có lượt nhưng 0 lượt kết thúc → ô Tỷ lệ liên kết thất bại hiện "—".
13. Edge: anh Nam bấm Làm mới → bốn ô số của anh Nam hiện khung chờ tới khi thẻ gốc có số.

### B11. Câu chữ hiển thị

Vision đặt; anh xác nhận ở final check 11/12/2026 ("Đạt, chốt gói"), 11.4, 11.12, 11.14, 11.27 anh xác nhận ở final check v1.1 ("Đồng ý cả"); 11.26 anh chốt ở lô Q3. Tên trạng thái, bước, loại, nhóm dùng nguyên văn portal.

| # | Chỗ | Câu chữ |
|---|---|---|
| 11.1 | Tiêu đề trang, mục menu | "Bảng điều khiển"; nhóm "Theo dõi"; mục "Lượt liên kết" |
| 11.2 | Tab Việc của tôi rỗng; biểu đồ một rỗng | "Không có việc nào đang chờ bạn." · "Không có đề nghị chờ duyệt." |
| 11.3 | Vai không có việc để xử lý | Không dùng từ v1.1 (vai này không có tab Việc của tôi, quyết định 32) |
| 11.4 | Tiêu đề nhóm trong tab Hàng chờ & ca | "Yêu cầu phê duyệt" · "Ca và thu hồi đồng ý" · "Ứng dụng" |
| 11.5 | Tên thẻ | Theo cột "Tên trên thẻ" của Quy tắc 2 |
| 11.6 | Dòng thời điểm | "Tính đến dd/mm/yyyy HH:mm" |
| 11.7 | Nút | "Làm mới" · "Mở" · "Xem tất cả (N)" · "Thu gọn" · "Thử lại" · "Đặt lại" · "Xem trong Đối soát IDRS" |
| 11.8 | Chip màn đích | "Từ Bảng điều khiển: {điều kiện}"; điều kiện dùng: "Tôi duyệt được", "Rủi ro cao", "Hết hạn từ dd/mm/yyyy đến dd/mm/yyyy", "Bị từ chối, Lỗi" |
| 11.9 | Phạm vi không tách được | "Toàn hệ thống" |
| 11.10 | Thẻ, biểu đồ lỗi tải | "Chưa tải được số này." |
| 11.11 | Kỳ sai thứ tự | "Đến ngày phải sau Từ ngày." |
| 11.12 | Không có sự cố | "Không có lượt liên kết thất bại hay ca thi hành lỗi trong kỳ này." |
| 11.13 | Không có cảnh báo cấu hình | "Không có cảnh báo cấu hình." |
| 11.14 | Câu phạm vi tab Liên kết & sự cố | "Theo lượt liên kết và ca. Tình trạng kết nối các hệ thống xem ở công cụ giám sát của kỹ thuật." |
| 11.15 | Lượt liên kết rỗng | "Không có lượt liên kết nào trong kỳ này." |
| 11.16 | Khối số Lượt liên kết | "Lượt kết thúc" · "Thành công" · "Thất bại" · "Tỷ lệ thất bại" · "Khách bỏ dở" |
| 11.17 | Bước dừng | "Xác minh số điện thoại" · "Đồng ý điều khoản (ECMP)" · "Đối khớp IDRS" · "Khách xác nhận" · "Ghi liên kết" |
| 11.18 | Nhóm nguyên nhân | "Lỗi hệ thống hoặc bên thứ ba" · "Bị chặn theo luật" · "Không tìm được tài khoản phù hợp" · "Khách bỏ dở" |
| 11.19 | Ngưỡng chỉ số 31 | "Chỉ tính ứng dụng có từ 20 lượt kết thúc." |
| 11.20 | Quá 50 việc | "Còn {N} việc nữa. Mở từng mục ở menu để xem hết." |
| 11.21 | Không ứng dụng nào đủ ngưỡng | "Chưa có ứng dụng nào đủ 20 lượt kết thúc trong kỳ này." |
| 11.22 | Kỳ quá xa | "Chỉ xem được trong 90 ngày gần nhất." |
| 11.23 | Ngày tương lai | "Đến ngày không được sau hôm nay." |
| 11.24 | Màn Lượt liên kết lỗi tải | "Chưa tải được số liệu lượt liên kết." |
| 11.25 | Câu nguyên mẫu tự đặt (nháp) | "Bỏ lọc" · "Đang lọc: Chờ tôi duyệt" · "Đang lọc: Sắp quá hạn" · "Quá hạn lớn nhất {N} ngày" · "Máy chủ chưa Sẵn sàng {N}" · "Không có mục nào cần chú ý." · "Còn ở version cũ: {N} dòng" |
| 11.26 | Tên tab | "Việc của tôi" · "Hàng chờ & ca" · "Liên kết & sự cố" · "Cảnh báo cấu hình" |
| 11.27 | Nhãn số trên hàng tóm tắt | "Chờ tôi duyệt" · "Sắp quá hạn" · "Ca quá hạn" · "Tỷ lệ liên kết thất bại" · "Cảnh báo cấu hình"; lỗi: "Lỗi"; không có lượt liên kết: "0 lượt" |

### B12. Từ dùng trong tài liệu `[ĐỐI CHIẾU]`

| Từ | Nghĩa |
|---|---|
| Lượt liên kết | Một lần khách bắt đầu liên kết tài khoản app với OneID, tới khi thành công, thất bại hoặc bỏ dở |
| Lượt kết thúc | Lượt thành công hoặc thất bại; không gồm bỏ dở |
| Lượt đối khớp IDRS | Một lần dò tìm tới hộp IDRS; một lượt liên kết có thể có nhiều hoặc không có lượt đối khớp |
| Màn đích | Màn mở ra khi bấm một số trên Bảng điều khiển |

### B13. Persona và dữ liệu mẫu `[ĐỐI CHIẾU]`

Người dùng nội bộ, không thuộc danh sách PERSONA khách hàng.

| Người | Vai | Dùng ở |
|---|---|---|
| Anh Nam, chị Lan, anh Bình | Cấu hình hệ thống | B10.1, B10.2, B10.3 |
| Chị Hoa, chị Thu | Quản trị nội dung | B10.1.7, B10.3.13 |
| Anh Tuấn, chị Vy | Xử lý ca | B10.1.3, B10.2.4 |
| Chị Mai, anh Đức | Duyệt ca; chị Mai duyệt lệnh thu hồi | B10.1.4, B10.2.2 |
| Anh Khoa | Xử lý ca và người duyệt thu hồi | B10.1.6 |
| Anh Tú | Chỉ đọc | B10.1.5 |

Tenant giả: 12 tenant Demo như nguyên mẫu (Cafe Demo, Bánh Demo, Trà Demo, Xe Demo, Gạo Demo…).

**Số mẫu** (mốc "bây giờ" của nguyên mẫu; kỳ mặc định 7 ngày qua):

| Đối tượng | Số |
|---|---|
| Anh Nam: đề nghị Chờ duyệt mình duyệt được, không do mình gửi | 9 (2 sắp quá hạn) |
| Anh Nam: đề nghị Bị trả lại do mình gửi | 1 |
| Chị Mai: ca Chờ duyệt mình duyệt được · lệnh thu hồi Chờ duyệt · lệnh Đang thu hồi (Cần gửi tay) | 1 · 3 · 4 (2) |
| Chị Hoa: đề nghị Nội dung Chờ duyệt (đều do chị Hoa gửi) | 4 |
| Anh Tuấn: ca phụ trách chưa đóng · ca quá hạn · Thi hành lỗi · Chờ thi hành | 3 · 2 · 1 · 1 |
| Đề nghị Chờ duyệt Loại Cấu hình · mang huy hiệu Rủi ro cao | 11 · 4 |
| Đề nghị Đã hết hạn: 7 ngày qua · 30 ngày qua (một cái gửi trước kỳ 30 ngày) | 2 · 3 |
| Tenant Hoạt động · Mới tạo · Ngưng sử dụng | 5 · 5 · 2 |
| Tenant Mới tạo còn thiếu điều kiện (Xe Demo, Health Demo, Hoa Demo) | 3 |
| Dòng dữ liệu còn ở version khoá cũ · máy chủ chưa Sẵn sàng | 1.200 · 1 |
| Ứng dụng đã khai application AuthOM · chưa khai · dòng Cần chú ý | 2/12 · 10 · 2 |
| Nhật ký Bị từ chối hoặc Lỗi trong 7 ngày qua | 4 |
| Lượt liên kết 7 ngày qua: kết thúc · thất bại · bỏ dở | 1.000 · 120 (12%) · 100 |
| Xe Demo 7 ngày qua: tỷ lệ thất bại (cao nhất, phần lớn ở Đồng ý điều khoản (ECMP)) | 30% |
| Trà Demo 7 ngày qua: kết thúc · thất bại | 12 · 6 |

Số trên là số của MVP v24 (đã đối chiếu báo cáo dựng v24).

### B14. Industry Lens

| Trường | Nội dung |
|---|---|
| Ngành và quy định | Dữ liệu cá nhân; Luật 91/2025/QH15, NĐ 356/2025/NĐ-CP `unverified-current-source` |
| Quyền của chủ thể dữ liệu | Không áp trực tiếp; trang không hiện dữ liệu khách |
| Nguyên tắc kiểm soát | Tối thiểu dữ liệu hiển thị; quyền theo vai; không mở quyền mới qua số đếm |
| Rủi ro ngành | Liên kết hỏng không ai thấy khi chưa có giám sát; nhầm Bảng điều khiển với giám sát hạ tầng |
| Câu cho Legal/DPO | Không có câu mới; danh sách từng lượt liên kết (phase sau) cần DPO |

### B15. Rủi ro, Open Risks, Câu hỏi mở

**Câu loại D đã trả lời:** 10 câu ở A4, lời anh 11/12/2026.

**Câu loại D anh đã trả lời ở final check 11/12/2026 (Happy Hogan nêu D1–D3, nghiệm thu nêu D4): phương án (a) cả bốn, thành quyết định 21–24 ở A4**

| # | Câu | Phương án | Đề xuất |
|---|---|---|---|
| D1 | Chỉ số 6 "Rủi ro cao": quyết định 5 (11/12) liệt kê bốn loại, nhưng PRD-C quyết định 32 (09/12, "Chốt theo danh sách hiện có") đã có danh sách Rủi ro cao khác (có Purpose và đồng ý, Tách, Gộp; Kích hoạt là Thường) và huy hiệu trên dòng theo danh sách đó | (a) Thẻ đếm đề nghị mang huy hiệu Rủi ro cao theo PRD-C quyết định 32; (b) giữ bốn loại của quyết định 5, đổi tên thẻ và chip thành "Loại cần chú ý" để không trùng chữ huy hiệu | (a): một chữ một nghĩa trên cùng portal; người duyệt thấy đúng các dòng có huy hiệu |
| D2 | Ai xem màn Lượt liên kết và thẻ 31, 32 (màn mới, chưa có quyền hiện có) | (a) Mọi vai, như Nhật ký hệ thống hiện tại; liên kết sang Đối soát IDRS ẩn với vai không xem được Đối soát; (b) chỉ vai xem được Đối soát IDRS; (c) chỉ Cấu hình hệ thống, Xử lý ca, Duyệt ca | (a): màn chỉ có số tổng hợp, không dữ liệu cá nhân; ai trả lời tenant cũng cần thấy |
| D3 | Chỉ số 12: anh giữ "Ca thi hành lỗi / kỹ thuật chưa thi hành"; "Kỹ thuật chưa thi hành" của bản gốc ứng với bước Chờ thi hành của revamp | (a) Thi hành lỗi cộng Chờ thi hành, tách hai số ở dòng phụ; (b) Thi hành lỗi cộng Chờ thi hành đã quá Hạn thi hành; (c) chỉ Thi hành lỗi | (a): đúng phạm vi anh chọn; người xem tự phân biệt bằng hai số |
| D4 | Vai Chỉ đọc mở được trang ca (PRD-D v1.4) khi bấm thẻ ca. Nút "Xem mọi ứng dụng" ở trang ca cho thấy khách có tài khoản ở app khác; PRD-D để ô Chỉ đọc là `[ĐỐI CHIẾU]` | (a) Ẩn với Chỉ đọc; (b) cho Chỉ đọc bấm, ghi nhật ký truy cập như vai ca | (a): Chỉ đọc không xử lý ca, không cần biết các app khác của khách (nguyên tắc số 5 của BRD); nguyên mẫu v24 đang theo (a) |

**Câu loại D anh đã trả lời ở final check v1.1 (11/12/2026 15:53): phương án (a), thành quyết định 33**

| # | Câu | Phương án | Đề xuất |
|---|---|---|---|
| D5 | Thẻ 12 (Ca thi hành lỗi) và 15 (Lệnh thu hồi đang treo) chỉ có trong tab, không lên hàng tóm tắt; người không mở tab có thể không thấy | (a) Giữ năm số anh chọn; (b) thêm số thứ sáu "Ca thi hành lỗi"; (c) thêm cả "Ca thi hành lỗi" và "Lệnh thu hồi đang treo" | (a): người xử lý ca thấy ca Thi hành lỗi của mình qua Ca của tôi ở tab mặc định; hàng tóm tắt giữ gọn một hàng |

**Open Risks**
- Chưa golive, chưa có board TO và cảnh báo trực; sự cố ECMP (fail-closed, liên kết dừng hẳn) có thể chỉ lộ khi tenant báo. Điều kiện golive: có board health check và cảnh báo trực cho ECMP, IDRS, MTP, VNeID, AuthOM, FDP; ai sở hữu; ngưỡng báo (quyết định 7).
- Dữ liệu lượt liên kết có thể không ghi bước và nguyên nhân; khi đó chỉ số 32 chỉ còn tỷ lệ thất bại chung.

**Câu hỏi mở**

| # | Câu hỏi | Ai | Đích |
|---|---|---|---|
| 1 | Bản ghi lượt liên kết lưu ở đâu, có bước dừng, nguyên nhân, tenant không, giữ bao lâu | Đội OneID Core | Chặn chỉ số 31, 32 |
| 2 | Mẫu số của KPI tỷ lệ liên kết (click link rate) có trùng "lượt kết thúc" không | PO, đội dữ liệu | Phase sau |
| 3 | Ai sở hữu board health check, có kịp trước golive | TO, tech lead | Trước golive |

### B16. Mã hiện có bị chạm (theo ảnh chụp)

Gói Lab không đọc repo cho chủ đề này. Mã nghi bị chạm: AC của hàng chờ đề nghị (số trên menu, bộ lọc Nhóm), AC của Nhật ký hệ thống và Đối soát IDRS (vị trí menu), Epic liên kết (dữ liệu lượt). Ở công ty kiểm file đang hiệu lực, US cha, pack DRAFT.

## C. Việc phải làm ở công ty

### C1. Cần đối chiếu effective truth

| # | Điều gói đang giả định | Theo ảnh chụp ngày | Kiểm ở đâu | Nếu khác thì ảnh hưởng mục nào |
|---|---|---|---|---|
| 1 | Hệ thống lưu từng lượt liên kết có kết quả, bước dừng, nguyên nhân, tenant; giữ ít nhất 90 ngày | Lời anh 11/12/2026 | Repo, đội OneID Core | Quy tắc 2 (31, 32), 6; quyết định 11 |
| 2 | Có thời điểm chuyển Đã hết hạn của đề nghị; Nhật ký có Kết quả Bị từ chối, Lỗi để đếm theo kỳ | Quét QC 28/11 | Repo | Chỉ số 7, 28 |
| 3 | Tên 5 bước, 4 nhóm nguyên nhân là suy luận | Lab 11/12 | Mã kết quả liên kết trong repo | B11.17, B11.18 |
| 4 | Quyền xem Nhật ký hệ thống, Đối soát IDRS và màn Lượt liên kết | Quét QC 28/11; PRD-G lát 1 | Repo, SA | B6.4 |
| 5 | Đề nghị của ca vẫn duyệt ở trang ca ở phase 1 | PRD-C quyết định 40 | Repo | Chỉ số 1 |
| 6 | Người duyệt lệnh thu hồi là vai Duyệt ca | PRD-H quyết định 9 | Repo (OI-RC-27) | Chỉ số 1, B6.4 |
| 7 | Danh sách loại Rủi ro cao của PRD-C quyết định 32 (dùng cho chỉ số 6, quyết định 21) | Lab 09/12 | Repo, gói PRD-C | Chỉ số 6 |
| 8 | Nhóm Thông số hệ thống trong ô lọc Nhóm đổi sang Cấu hình dùng chung (thay một phần PRD-C quyết định 35) | Lab 11/12 | Gói PRD-C | Quy tắc 7 |
| 9 | NFR thời gian mở trang của portal | — | `docs/architecture/nfr.md` | B3, B9 |
| 10 | Tên bước ca theo gói PRD-D và nguyên mẫu (Chưa nhận, Đang xử lý, Chờ duyệt, Chờ thi hành, Thi hành lỗi, Đã đóng; quá hạn là bộ lọc) khác tên trạng thái của bản gốc (Mở, Quá hạn, Kỹ thuật chưa thi hành) | Quét QC 28/11; MVP v23 | Repo, gói PRD-D | Chỉ số 10–12 |

### C2. Ký hiệu cần thay bằng định danh thật

Gói không dùng ký hiệu tenant, Jira hay portal. Tenant và người dùng trong B10, B13 là dữ liệu giả.

### C3. Câu hỏi chỉ trả lời được ở công ty

| # | Câu hỏi | Hỏi ai | Chặn gì |
|---|---|---|---|
| 1 | B15 câu 1 | Đội OneID Core | Chỉ số 31, 32 |
| 2 | B15 câu 3 | TO, tech lead | Điều kiện golive |

### C4. Bước tiếp theo ở công ty

1. Đối chiếu C1.
2. Phần A → Discovery summary; quyết định A4 → sổ Quyết định (sau khi anh duyệt).
3. Phần B → solution brief v0.2, chạy danh sách tự kiểm của mẫu brief.
4. Sửa vị trí menu trong PRD-F, PRD-G và quyết định 35 của PRD-C theo Quy tắc 7.

## Tự kiểm trước khi chốt ở Lab

- [x] Không có URL nội bộ, tên tenant hay app thật, số Jira, email, dữ liệu khách thật
- [x] Không có mã mới hay mã tạm
- [x] Phần A có vấn đề gốc, ≥ 2 phương án, checklist, phản biện 5 góc, kết luận khả thi
- [x] KPI có công thức, nguồn đo, và ghi rõ đã đo được chưa
- [x] Mỗi tính năng Must có ≥ 1 kịch bản Happy và kịch bản Error cho đầu vào sai
- [x] A5 mô tả đủ những gì nguyên mẫu chứng minh
- [x] Không còn "chờ SA / chờ ECMP" trong kịch bản
- [x] File tự đứng được

## Nguồn

- Quét portal QC 28/11/2026 (`01-feature-inventory/admin-portal_quet-qc_28-11-2026.md`); inventory v1 27/11/2026.
- File khám phá `02-enhancement/dashboard/de-xuat-chi-so-dashboard_NHAP.md` (11/12/2026).
- Gói đã chốt ở Lab: PRD-C v1.11, PRD-D v1.4, PRD-E1 v1.6, PRD-G lát 1 v1.1, PRD-H v1.1 (thư mục 99_ban-giao); PRD-G lát 2 nháp.
- Nền tảng ổn định v0.3-lab mục 4.

## Nhật ký phiên bản

| Phiên bản | Ngày | Thay đổi |
|---|---|---|
| v0.1 | 11/12/2026 | Tạo gói sau khi anh chốt 10 câu (lô Q1) |
| v0.8 (chốt v1.1) | 11/12/2026 | Anh final check "Đạt, chốt gói": D5 (a) thành quyết định 33; xác nhận 28–32 và B11.4, 11.12, 11.14, 11.27; bỏ nhãn chờ |
| v0.7 (hướng v1.1), cập nhật 2 | 11/12/2026 | MVP v25 Đạt vòng 1: A5, nguyen_mau. Happy Hogan vòng 2 đợt v1.1: ĐẠT CÓ ĐIỀU KIỆN 100/100 (điều kiện D5); sửa 4 ghi chú |
| v0.7 (hướng v1.1) | 11/12/2026 | Anh góp ý trang dài, chốt lô Q3 (chia tab): quyết định 25–27; Vision quyết định 28–32. A2 bố cục; Quy tắc 1 viết lại (hàng tóm tắt, 4 tab), cột Tab ở Quy tắc 2; Quy tắc 3, 4, 8; B5; B10.1, B10.3.17, B10.7, B10.8 mới; B11.3, 11.4, 11.12, 11.14, 11.26, 11.27. Sửa theo Happy Hogan vòng 1 đợt v1.1 (81,25): T1 căn cứ quyết định 29, A3, câu D5; T2 tải lại trang; T3 trạng thái ô số hàng tóm tắt, "Lỗi" thay "—"; T4 ngưỡng 998 px, B10.8.9–13; chữ "khối" cũ |
| v0.2 | 11/12/2026 | Trả lời Dum-E phiếu 12: chỉ số 10–12 theo bước ca của PRD-D; 21, 24 ghi rõ khối bản gốc; quyết định 15, 16; C1 dòng 10 |
| v0.6 (chốt v1.0) | 11/12/2026 | Anh final check "Đạt, chốt gói": D1–D4 thành quyết định 21–24, bỏ nhãn Tạm thời; C1 dòng 7 |
| v0.5 | 11/12/2026 | MVP v24 Đạt vòng 3: A5; B13, B10 theo số nguyên mẫu; B11.25; câu D4 |
| v0.4 | 11/12/2026 | Happy Hogan vòng 3: ĐẠT CÓ ĐIỀU KIỆN 100/100 (điều kiện: anh trả lời D1–D3). Thêm ngoại lệ thẻ 31 khi Phạm vi một ứng dụng. Sửa theo Happy Hogan vòng 2 (83,75): Chỉ đọc thấy thẻ ca (PRD-D); chỉ số 28 tách theo ứng dụng; thẻ 31, 32 luôn hiện; ghi chú B5, B10.3.15, B10.3.18, B13 |
| v0.3 | 11/12/2026 | Sửa theo Happy Hogan vòng 1 (50/100): cột Khối, cách tính và màn đích chỉ số 1, 2, 4, 7, 11, 12, 17, 31, 32; dòng việc và "Xem tất cả"; tải, lỗi, kỳ Tuỳ chọn; quyền B6.4; B10 viết lại có số mẫu; B11.20–11.24; quyết định 17–20; câu D1–D3 chờ anh |
