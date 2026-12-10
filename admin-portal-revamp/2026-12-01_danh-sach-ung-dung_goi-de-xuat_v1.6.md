---
doc_type: goi-de-xuat-lab
template_version: v0.1 (27/11/2026)
chu_de: "PRD-E1 Danh sách ứng dụng — OneID Admin Portal revamp (SCREEN-062 theo ảnh chụp 27/11)"
phien_ban: v1.6
ngay: 2026-12-10
nguoi_chot: Hoàng Hải
trang_thai: "Đã chốt ở Lab theo lời anh 10/12/2026 16:40 (phiếu Jarvis 22, Bảng 3 feedback DS ứng dụng v13; nháp v0.13), chờ anh final check MVP v21"
anh_chup_nguon: "feature-inventory v1 (UI QC 27/11/2026: UD-01, UD-02, P-07); quét QC 28/11/2026; gói đã chốt ở Lab PRD-A v1.0, PRD-B v1.0, PRD-C v1.2, PRD-E2 v1.0; feedback DS ứng dụng v13 (08/12/2026, so portal QC 08/12/2026); lời anh 10/12/2026"
dich_o_cong_ty: "OneID-phase0/<thư mục Admin portal revamp>/ → Discovery summary (phần A) + solution brief v0.2 (phần B)"
nguyen_mau: "admin-portal-revamp/04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v21.html (avatar mẫu, nút ⋯ từ 2 mục, số dòng mỗi trang; nghiệm thu Đạt 10/12/2026 vòng 1, chờ anh final check); admin-portal-revamp/04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v20.html (Ngưng sử dụng không huỷ đề nghị cấu hình, chỉ huỷ Kích hoạt; nghiệm thu Đạt 10/12/2026 vòng 2, anh duyệt 10/12/2026 16:15); admin-portal-revamp/04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v19.html (feedback DS ứng dụng v13: Kích hoạt lại, hộp chặn Ngưng sử dụng, lọc Chưa phát hành / Đã phát hành, đang tải, chưa có tenant, Mã host; nghiệm thu Đạt 10/12/2026 vòng 3, anh duyệt 10/12/2026 16:15); admin-portal-revamp/04-ui-ux/2026-12-01_tenant-va-phe-duyet_mvp_v5.html (anh duyệt 01/12/2026; câu chữ đã duyệt, nghiệm thu Đạt 02/12/2026); bản bàn giao: 99_ban-giao/admin-portal-revamp/prototype/"
---

# Gói đề xuất — Danh sách ứng dụng (PRD-E1)

## 0. Tóm tắt (đọc trong 1 phút)

- **Vấn đề:** màn Danh sách ứng dụng chỉ cho biết trạng thái tenant. Người vận hành không biết tenant nào còn thiếu điều kiện hay đang có đề nghị chờ duyệt, nên phải mở từng tenant để xem. Menu ⋯ cho gửi Kích hoạt mà không kiểm điều kiện trước (P-07).
- **Phương án chốt (PA1 Danh sách làm việc):**
  - Thêm cột **Sẵn sàng**, đọc cùng nguồn checklist với trang tenant.
  - Thêm dấu hiệu đề nghị đang mở trên từng dòng.
  - Thêm nhóm lọc "Cần xử lý".
  - Menu ⋯ mở đúng hộp Kích hoạt / Ngưng sử dụng / Kích hoạt lại của trang tenant. Ngưng sử dụng không phải trạng thái cuối (quyết định 15).
  - Dữ liệu các cột và bộ lọc mới lấy theo hiện trạng khi tích hợp; phase 1 chỉ đặc tả tính năng và trải nghiệm (quyết định 19).
- **Gần như không có luật mới:** gói kế thừa luật của PRD-A (checklist, 1 đề nghị mở, Ngưng sử dụng là ngoại lệ), PRD-B (chip tách số) và PRD-C (khung hộp chung).
- **KPI chính:** tỉ lệ đề nghị Kích hoạt bị từ chối vì thiếu điều kiện, mục tiêu gần 0. Chưa có baseline.
- **Cần đối chiếu nhiều nhất ở công ty:**
  - Danh sách lấy trạng thái checklist của mọi tenant thế nào mà không chậm.
  - Phân quyền menu ⋯.

## A. Khám phá (ở công ty chuyển thành Discovery summary)

### A1. Vấn đề

| # | Ai | Khi nào | Mất gì | Bằng chứng |
|---|---|---|---|---|
| V1 | Cấu hình hệ thống | Muốn biết tenant Mới tạo nào sắp kích hoạt được | Phải mở từng tenant để xem checklist | Chip chỉ chia theo trạng thái (inventory v1 UD-01, ảnh chụp 27/11). QC có 24/39 tenant Mới tạo, là dữ liệu thử |
| V2 | Cấu hình hệ thống | Bấm ⋯ → Kích hoạt | Gửi đề nghị thiếu điều kiện rồi bị từ chối. Mất một vòng gửi và một lượt người duyệt | P-07, mức Cao (inventory v1, 27/11). Hộp chỉ báo "thiếu thì bị từ chối", không nói thiếu gì |
| V3 | Cấu hình hệ thống | Bấm ⋯ → Kích hoạt khi tenant đang có đề nghị mở | Không thấy trước là bị chặn | Danh sách không có dấu hiệu đề nghị mở |
| V4 | Người duyệt, Cấu hình hệ thống | Tìm tenant liên quan một việc | Không lọc được theo Kiểu danh tính hay "có đề nghị mở" | UD-01: chỉ tìm theo tên hoặc mã |
| V5 | Mọi vai trò | Đọc chip lọc | Chip "Chưa có nội dung" nằm chung hàng với chip trạng thái. Tổng các chip vượt "Tất cả" | Chip QC: 24 + 9 + 6 = 39, thêm 26 thì vượt |
| V6 | Mọi vai trò | Đọc bảng | Hai cột "Tham số đặt riêng", "Trường thu thập" không giúp chọn việc tiếp theo | Suy luận của em; anh Hải chốt bỏ hai cột ngày 01/12 |

**Vấn đề gốc:**
- **G1 — Thiếu tín hiệu trên dòng:** mức sẵn sàng và đề nghị đang mở không hiện ở danh sách.
- **G2 — Lối tắt lệch luật:** menu ⋯ dùng hộp cũ, đi vòng qua checklist và luật đề nghị mở mà PRD-A, PRD-B đã đặt.

### A2. Phương án

| # | Phương án | Ưu | Nhược | Tham khảo | Chọn / Loại |
|---|---|---|---|---|---|
| 1 | Danh sách làm việc: cột Sẵn sàng, dấu hiệu đề nghị, lọc "Cần xử lý", menu ⋯ mở hộp của trang tenant | Giải G1, G2 và V1–V6 | Danh sách phải trả thêm trạng thái checklist và đề nghị mở cho từng dòng | Trang quản trị ứng dụng của nhà cung cấp định danh thường cảnh báo cấu hình ngay trên dòng (nhận xét chung, chưa tra sản phẩm cụ thể) | **Chọn** |
| 2 | Chỉ sửa menu ⋯ sang hộp mới | Rẻ | G1 còn nguyên | — | Loại: không giải vấn đề gốc G1 |
| 3 | Bỏ Kích hoạt, Ngưng sử dụng khỏi menu ⋯; danh sách chỉ dẫn vào trang tenant | Một nơi duy nhất đổi trạng thái | Dừng app khi có sự cố mất thêm một bước | Cách phổ biến ở trang quản trị ứng dụng | Loại: Ngưng sử dụng là đường dừng app khẩn (PRD-A quyết định 14) |

### A3. Checklist và phản biện

**Checklist:**

| Mục | Kết quả | Ghi chú |
|---|---|---|
| Dữ liệu cá nhân | Đạt | Chỉ có dữ liệu cấu hình tenant |
| Consent, mục đích | Đạt | Không đổi |
| Khách rút lại | Không áp | — |
| Chuyển giữa pháp nhân | Đạt | Không phát sinh |
| Phụ thuộc hệ thống (ECMP, IDRS, JWKS) | Có điều kiện | Danh sách đọc trạng thái checklist đã tính, không gọi kiểm ngoài theo từng dòng |
| Lộ việc khách có tài khoản ở app khác (nguyên tắc "Mặc định không chia sẻ" theo PRD Living Truth, ảnh chụp 27/11) | Đạt | Không có dữ liệu khách |
| Duyệt hai người | Đạt | Kích hoạt, Ngưng sử dụng vẫn là đề nghị |
| Quyền vai trò × hành động | Có điều kiện | Xem B6.4; [ĐỐI CHIẾU] |
| KPI chính, guardrail, cách đo | Có điều kiện | Xem B3; chưa đo được |

**Phản biện 5 góc (PA1):**

| Góc | Rủi ro | Cách kiểm chứng rẻ nhất |
|---|---|---|
| Người vận hành | Thêm cột làm bảng rối | Nghiệm thu MVP v5 ở 1366: không tràn ngang, đọc được ô Sẵn sàng |
| Kỹ thuật | Tính checklist cho mọi dòng có thể chậm, nhất là khi lọc "Còn thiếu điều kiện" | Hỏi tech lead: có lưu sẵn trạng thái checklist được không, lọc phía server được không (C3) |
| Pháp lý | Không phát sinh | — |
| Vận hành | Số trên danh sách lệch số trên trang tenant | Kịch bản B10.2.1, B10.2.2: so ô Sẵn sàng với chip trang tenant |
| Chi phí và thời gian | Lab 1–2 phiên. Dev: API danh sách thêm trường và lọc | Báo cáo dựng v5 |

**Kết luận khả thi:** Có điều kiện.
1. Danh sách đọc cùng nguồn trạng thái checklist với trang tenant, không gọi kiểm ngoài theo từng dòng.
2. Phân quyền menu ⋯ đối chiếu ở công ty.

### A4. Quyết định đã chốt ở Lab

| # | Ngày | Quyết định | Lý do |
|---|---|---|---|
| 1 | 01/12/2026 | Vấn đề gốc G1 (thiếu tín hiệu trên dòng), G2 (lối tắt menu ⋯ lệch luật) | Anh Hải chốt theo đề xuất |
| 2 | 01/12/2026 | Màn danh sách làm thành gói E1 rút gọn, dựng MVP v5 | Gần như mọi luật đã có từ PRD-A, PRD-B, PRD-C |
| 3 | 01/12/2026 | Cột "Nội dung Mini App" giữ dữ liệu. Chip "Chưa có nội dung" tách thành nhóm lọc riêng. Bỏ hay giữ cột do gói Nội dung Mini App (PRD-E2) quyết | Giải V5, không lấn phạm vi E2 |
| 4 | 01/12/2026 | Gửi Ngưng sử dụng từ menu ⋯ không thêm xác nhận phía người gửi. Xác nhận Rủi ro cao chỉ ở bước Phê duyệt (PRD-C Quy tắc 7) | Lý do bắt buộc đủ chặn bấm nhầm |
| 5 | 01/12/2026 | Chọn PA1 Danh sách làm việc; giữ Kích hoạt, Ngưng sử dụng trong menu ⋯ | Giải G1, G2; giữ đường dừng app khẩn |
| 6 | 01/12/2026 | Ô "Sẵn sàng" hiện theo trạng thái tenant (Quy tắc 2) | Cùng cách Tổng quan trang tenant (PRD-B Quy tắc 8) |
| 7 | 01/12/2026 | Bỏ hai cột "Tham số đặt riêng", "Trường thu thập" khỏi danh sách; xem trong trang tenant | V6 |
| 8 | 01/12/2026 | Kết luận Khả thi có điều kiện, hai điều kiện ở A3 | Anh Hải chốt |
| 9 | 01/12/2026 | Giữ Mô tả thành một cột; mỗi ô hiện tối đa 2 dòng, dài hơn thì cắt bằng dấu "…" và hiện đủ câu ở tooltip. **Đã thay bởi quyết định 12** | Anh Hải chốt (giữ cột, tối đa 2 dòng). Tooltip khi bị cắt là em đề xuất, cùng cách PRD-A quyết định 32 |
| 10 | 01/12/2026 | Kích hoạt khi tenant đang có đề nghị mở: mở hộp có câu B11.10 (PRD-A) và nút "Xem đề nghị", nút Gửi tắt; thay thông báo nổi. Áp cả trang tenant | Anh Hải chốt khi duyệt nghiệm thu MVP v5. Khớp PRD-A kịch bản 10.3.8; người dùng mở được đề nghị đang chặn ngay tại chỗ |
| 11 | 01/12/2026 | Ngưng sử dụng khi đã có một đề nghị Ngưng sử dụng chờ duyệt: không mở hộp, hiện thông báo nổi câu B11.7. Giữ luật tối đa 1 đề nghị Ngưng sử dụng chờ duyệt (PRD-A quyết định 23). Áp cả trang tenant. **Đã thay bởi quyết định 16** | Anh Hải chốt khi duyệt nghiệm thu MVP v5 (không đồng nhất với hộp chặn của Kích hoạt) |
| 12 | 01/12/2026 | **Thay quyết định 9:** bỏ cột Mô tả khỏi danh sách. Mô tả xem ở tab Tổng quan của trang tenant (PRD-B, mục Thông tin ứng dụng) | Anh Hải chốt khi duyệt nghiệm thu MVP v5; bảng gọn hơn |
| 13 | 01/12/2026 | Thanh lọc thành một hàng: ô tìm thu nhỏ + 4 dropdown Trạng thái · Kiểu danh tính · Cần xử lý · Nội dung Mini App, số đếm nằm trong lựa chọn (PA1). Thay chip trạng thái, chip "Cần xử lý" và chip "Chưa có nội dung" | Anh Hải chốt PA1 theo đề xuất. Ở 1366, chip không vừa một hàng; cột Sẵn sàng vẫn báo việc cần làm trên từng dòng |
| 14 | 02/12/2026 | Câu chữ B11 chốt theo đợt rà câu chữ chung. **Thay câu B11.7 của quyết định 11:** "Tenant đã có một đề nghị ngưng sử dụng chờ duyệt. Xem trong Yêu cầu phê duyệt." (bỏ "Vui lòng"; đề nghị Ngưng sử dụng không có Trả lại nên luôn ở Chờ duyệt). Thêm B11.8–B11.14 từ câu MVP v5 tự đặt | Anh Hải chốt 02/12 khi rà câu chữ |
| 15 | 10/12/2026 | **Ngưng sử dụng không phải trạng thái cuối** (giữ logic bản gốc): tenant Ngưng sử dụng có "Kích hoạt lại" trong menu ⋯ (vai trò Cấu hình hệ thống) và ở đầu trang tenant. Kích hoạt lại gửi đề nghị Kích hoạt, dùng hộp Kích hoạt (checklist điều kiện kích hoạt, lý do bắt buộc), duyệt hai người; Phê duyệt thì tenant về Hoạt động (PRD-A quyết định 46) | Feedback DS ứng dụng v13 dòng 5, 12: bản gốc có "Kích hoạt lại". Lời anh 10/12/2026 11:00 (phiếu Jarvis 01): "Bảng 1 -> anh duyệt, em sửa đi". Cách gửi: Jarvis chốt 10/12/2026 (phiếu Vision 02, dòng 1) |
| 16 | 10/12/2026 | **Thay quyết định 11 và câu B11.7 của quyết định 14:** bấm Ngưng sử dụng khi tenant đã có đề nghị Ngưng sử dụng chờ duyệt thì vẫn mở hộp Ngưng sử dụng; hộp hiện câu B11.7 và nút "Xem đề nghị" (mở hộp chi tiết của đề nghị đang chặn), nút Gửi tắt. Không còn thông báo nổi tự tắt. Cùng một kiểu hộp chặn với Kích hoạt (quyết định 10). Áp cả trang tenant | Feedback dòng 12. Lời anh 10/12/2026 11:00 |
| 17 | 10/12/2026 | Bộ lọc Nội dung Mini App đổi chữ thành "Chưa phát hành" · "Đã phát hành", khớp chữ của cột Nội dung Mini App ("Bản #N" / "Chưa phát hành", PRD-E2). Áp luôn ảnh hưởng chéo của PRD-E2 vào cột (C1 dòng 7) | Feedback dòng 9. Lời anh 10/12/2026 11:00 |
| 18 | 10/12/2026 | Màn đang tải và màn chưa có tenant nào giữ như bản gốc: đang tải hiện khung chờ; chưa có tenant nào hiện "Chưa có tenant nào." kèm nút "Tạo tenant" | Feedback dòng 13. Lời anh 10/12/2026 11:00 |
| 19 | 10/12/2026 | Dữ liệu của các cột và bộ lọc mới (Kiểu danh tính, Sẵn sàng, Cập nhật lần cuối, đề nghị đang mở, bản nội dung) lấy theo hiện trạng khi tích hợp. Phase 1 chỉ đặc tả tính năng và trải nghiệm trên UI, không đặc tả API mới. Nguyên mẫu giữ các cột, bộ lọc này | Feedback dòng 7, 8, 11, 15–19. Lời anh 10/12/2026 11:00: "Phần dữ liệu sẽ follow theo hiện trạng. scope UI/UX này em chỉ cần thể hiện đúng tính năng và trải nghiệm như thế nào là được. dữ liệu thì khi tích hợp dev sẽ cần trả đúng theo hiện trạng" |
| 20 | 10/12/2026 | Ngưng sử dụng được duyệt không huỷ đề nghị cấu hình đang mở; dòng phụ đề nghị cấu hình trên danh sách giữ nguyên sau khi tenant ngưng. Hộp Ngưng sử dụng chỉ nhắc đề nghị Kích hoạt sẽ bị huỷ (PRD-A quyết định 51) | Lời anh 10/12/2026 12:18 (phiếu Jarvis 12): "Giữ Chờ duyệt như nội dung. ... -> Chốt theo phương án này. App đang ngừng sử dụng vẫn có thể thay đổi thông tin để chuẩn bị cho việc kích hoạt lại. context này sẽ có trong thực tế" |
| 21 | 10/12/2026 | Nút ⋯ chỉ hiện khi menu có từ 2 mục (PRD-C quyết định 53): Cấu hình hệ thống thấy ⋯ (Xem chi tiết + một hành động trạng thái); vai trò khác không thấy ⋯. Xem chi tiết bằng bấm tên hoặc bấm vào dòng | Lời anh 10/12/2026 16:40 (phiếu Jarvis 22, feedback dòng 12): "... Anh nghĩ tool-tip ở button ... chỉ nên có khi có từ 2 menu item trở lên" |
| 22 | 10/12/2026 | Ô Ứng dụng: app đã cài avatar thì hiện logo, chưa cài thì hiện avatar chữ, ở mọi chỗ có avatar (danh sách, đầu trang tenant, Thông tin ứng dụng, các danh sách khác). Nguyên mẫu có avatar mẫu (ảnh vuông vẽ bằng hình khối, không dùng logo thương hiệu thật) cho một số tenant | Lời anh 10/12/2026 16:40 (phiếu Jarvis 22, feedback dòng 4): "ok, đồng ý hiển thị như hiện tại. tuy nhiên phải lưu ý việc hiển thị logo chữ này là do app chưa được cài avatar. với app được cài avatar thì nên hiển thị logo ra. Em có thể giúp anh tạo ra 1 vài avatar app ví dụ để prototype cover đủ các case" |

### A5. Nguyên mẫu đã chứng minh gì

**MVP v21** (`2026-12-10_admin-portal-gop-day-du_mvp_v21.html`; dựng tiếp v20; nghiệm thu độc lập Đạt vòng 1, 10/12/2026, biên bản `04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v21_nghiem-thu.md`; chờ anh final check):
- Quyết định 22: 4 tenant mẫu có logo (Cafe Demo, Gạo Demo, Phở Demo, Book Demo; SVG hình khối, không thương hiệu thật); logo giống nhau ở danh sách, đầu trang tenant, Thông tin ứng dụng, Nội dung Mini App; tenant khác giữ avatar chữ và câu "Avatar chữ, chưa tải ảnh".
- Quyết định 21: anh Nam thấy ⋯ (Xem chi tiết + một hành động trạng thái) ở mọi dòng; chị Hoa, anh Tú và các vai không phải Cấu hình hệ thống không có ⋯; bấm tên hoặc vùng trống của dòng mở trang tenant; bấm vào ô cột ⋯ để trống không mở.
- Mặc định 10 dòng mỗi trang (PRD-C quyết định 52).

**MVP v20** (`2026-12-10_admin-portal-gop-day-du_mvp_v20.html`; dựng tiếp v19; nghiệm thu độc lập Đạt vòng 2, 10/12/2026, biên bản `04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v20_nghiem-thu.md`; anh duyệt 10/12/2026 16:15: "Đạt, đóng việc") chứng minh quyết định Ngưng không huỷ đề nghị cấu hình:
- Quyết định 20: ⋯ → Ngưng sử dụng ở Book Demo (có đề nghị cấu hình Chờ duyệt): hộp không có câu huỷ, gửi được.

**MVP v19** (`2026-12-10_admin-portal-gop-day-du_mvp_v19.html`; dựng tiếp v18; nghiệm thu độc lập Đạt vòng 2, 10/12/2026, biên bản `04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v19_nghiem-thu.md`; anh duyệt 10/12/2026 16:15 cùng MVP v20) chứng minh phần feedback DS ứng dụng v13:
- **Kích hoạt lại** (quyết định 15): tenant Ngưng sử dụng có menu ⋯ "Xem chi tiết · Kích hoạt lại" cho Cấu hình hệ thống; vai trò khác chỉ "Xem chi tiết". Hộp "Kích hoạt lại tenant Phở Demo" có checklist 7/7 Đạt, lý do bắt buộc; gửi xong ở lại danh sách, dòng hiện "Chờ duyệt: Kích hoạt · Xem", trạng thái vẫn Ngưng sử dụng; người duyệt thấy bảng Trạng thái Ngưng sử dụng → Hoạt động; Phê duyệt thì về Hoạt động và menu có lại Ngưng sử dụng. Thiếu điều kiện (Travel Demo thiếu khoá IDRS) thì hộp báo câu PRD-A B11.8, dòng thiếu kèm "Sửa", Gửi tắt.
- **Hộp chặn Ngưng sử dụng** (quyết định 16): menu ⋯ và đầu trang Trà Demo mở cùng một hộp: băng vàng câu B11.7, nút "Xem đề nghị" mở đúng đề nghị Ngưng sử dụng đang chờ, nút Gửi tắt, không ô lý do, không thông báo nổi. Bố cục như hộp chặn Kích hoạt.
- **Lọc nội dung** (quyết định 17): "Tất cả (12)" · "Chưa phát hành (6)" · "Đã phát hành (6)"; kết quả lọc như v18.
- **Đang tải, chưa có tenant** (quyết định 18): đang tải giữ thanh lọc, bảng 10 dòng xám 7 cột, vùng bảng `aria-busy` và nhãn B11.19. Chưa có tenant: "0 tenant", câu B11.17 giữa vùng bảng kèm nút "Tạo tenant" (mở trang Tạo tenant), không Xoá bộ lọc, không phân trang; chị Hoa chỉ thấy câu. Hai màn mở qua màn dựng sẵn.
- Ô Sẵn sàng của 12 tenant mẫu giống hệt v18 sau khi bỏ Mã host khỏi điều kiện (PRD-A quyết định 47). 0 lỗi JS, 0 request mạng, không tràn ngang ở 1366 và 1440.

MVP v5 (dựng trên MVP v4, nghiệm thu Đạt 01/12/2026, biên bản `04-ui-ux/2026-12-01_tenant-va-phe-duyet_mvp_v5_nghiem-thu.md`) đã chứng minh:

- **Bảng 7 cột** theo Quy tắc 1 (quyết định 12, sửa tại chỗ v5 và nghiệm thu Đạt 01/12, biên bản mục 7): không còn cột Mô tả; Cập nhật lần cuối nằm một dòng, ví dụ "01/12/2026 08:00 · Chị Lan". Bản trước (8 cột, Mô tả 2 dòng có tooltip) cũng đã dựng và nghiệm thu, rồi bỏ.
- **Ô Sẵn sàng** theo bảng Quy tắc 2, tính bằng đúng hàm của chip trang tenant. Ở mọi bước có Cafe Demo, số trên danh sách bằng số trên chip (ví dụ "Còn thiếu 3 · Đang chờ duyệt 4").
- **Dòng phụ đề nghị đang mở** dưới ô Trạng thái. Ngưng sử dụng đứng trên. "Xem" mở hộp chi tiết khung chung.
- **Thanh lọc một hàng** (quyết định 13): ô tìm 220 px · 4 dropdown Trạng thái · Kiểu danh tính · Cần xử lý · Nội dung Mini App · "Xoá bộ lọc" (chỉ hiện khi đang lọc).
  - Nút hiện "<Tên lọc>: <giá trị>"; "Tất cả" trên nút không kèm số, trong danh sách lựa chọn thì có ("Tất cả (12)"). Đang lọc thì viền, chữ và nền màu nhấn.
  - Số trong lựa chọn đúng dữ liệu (12 · 5/5/2 · 10/2 · 4/4 · 6/6) và không đổi khi đang lọc. Các lọc kết hợp theo "và". Không còn dòng nào thì hiện câu B11.4 và nút "Xoá bộ lọc".
  - Mỗi nút rộng tối đa 260 px; khi nhiều lọc cùng chọn giá trị dài, chữ trên nút cắt bằng "…" và rê chuột thấy đủ chữ. Dropdown là `<select>` gốc nên dùng được bằng bàn phím.
- **Menu ⋯** theo vai trò và trạng thái. Kích hoạt mở đúng hộp của trang tenant:
  - còn thiếu thì hiện câu B11.8 kèm danh sách dòng thiếu, nút Gửi tắt;
  - có đề nghị mở thì hiện câu B11.10 kèm "Xem đề nghị".

  Ngưng sử dụng gửi được kể cả khi có đề nghị mở (hiện câu B11.11), không có bước xác nhận. Đã có đề nghị Ngưng sử dụng chờ duyệt thì bấm Ngưng sử dụng (menu ⋯ và nút đầu trang tenant) chỉ hiện thông báo nổi B11.7, không mở hộp, không tạo đề nghị (quyết định 11). Gửi xong thì ở lại danh sách, dòng hiện ngay "Chờ duyệt: …", hàng chờ của người duyệt tăng.
- **Trọn vòng:** gửi Kích hoạt từ danh sách → người duyệt Phê duyệt → danh sách đổi sang Hoạt động, ô Sẵn sàng tính theo chặng 2. Gửi Ngưng sử dụng → người duyệt xác nhận Rủi ro cao → Ngưng sử dụng, ô trống.

- **Câu chữ đã duyệt (02/12/2026):** MVP v5 `2026-12-01_tenant-va-phe-duyet_mvp_v5.html` đã áp toàn bộ câu B11 của gói (biên bản v5 mục 10, Đạt 02/12/2026): mọi câu cũ đã thay, 76 màn dựng sẵn và chạy trọn luồng 60 bước không lỗi.

Chưa chứng minh hoặc nguyên mẫu chỉ giả lập:
- Tính trạng thái checklist phía server cho mọi dòng (C3 câu 1). Nguyên mẫu tính tại chỗ.
- Bố cục 1366 và cắt 2 dòng: chỉ Claude Code kiểm trên Chromium; em kiểm bằng đọc mã.
- Bố cục thanh lọc ở 1920 và trên Safari, Firefox (cách đè `<select>` trong suốt lên nút): chưa kiểm.

## B. Nháp gần solution brief (khung v0.2)

### B1. Executive Summary

Màn Danh sách ứng dụng của OneID Admin được đổi từ bảng tra cứu thành chỗ chọn việc tiếp theo:
- Mỗi dòng cho biết tenant còn thiếu mấy điều kiện (kích hoạt hoặc nhận liên kết) và có đề nghị nào đang mở.
- Bộ lọc "Cần xử lý" gom các tenant cần làm tiếp.
- Menu ⋯ dùng chung hộp Kích hoạt / Ngưng sử dụng với trang tenant. Kích hoạt được kiểm điều kiện trước khi gửi.

Phần đã có (theo ảnh chụp 27/11, [ĐỐI CHIẾU]): màn danh sách SCREEN-062, FR-043, US-070.

### B2. Problem Statement

Người vận hành với vai trò Cấu hình hệ thống dùng Danh sách ứng dụng để chọn tenant cần làm tiếp và để Kích hoạt hay Ngưng sử dụng nhanh. Danh sách chỉ cho biết trạng thái. Nó không cho biết tenant còn thiếu điều kiện gì hay đang có đề nghị chờ duyệt, nên phải mở từng tenant. Hộp Kích hoạt ở menu ⋯ không kiểm điều kiện trước khi gửi. Vì vậy đề nghị thiếu điều kiện vẫn được gửi, và người duyệt mất một lượt từ chối.

### B3. Goals & Success Metrics

| Loại | Chỉ số | Cách tính | Nguồn | Baseline | Mục tiêu | Người đo | Đo được chưa |
|---|---|---|---|---|---|---|---|
| Chính | Tỉ lệ đề nghị Kích hoạt bị từ chối vì thiếu điều kiện | Đề nghị Kích hoạt bị từ chối vì thiếu điều kiện / Đề nghị Kích hoạt đã gửi, theo tháng | Nhật ký đề nghị | [CHƯA CÓ] | Gần 0 sau 1 tháng | PO OneID | Chưa: lý do từ chối cần có loại "thiếu điều kiện" |
| Phụ | Thời gian từ Mới tạo tới Hoạt động (trung vị) | Ngày duyệt Kích hoạt − ngày tạo tenant | Nhật ký thay đổi | [CHƯA CÓ] | Giảm so với baseline | PO OneID | Chưa |
| Bảo vệ | Thời gian tải danh sách | p95 | Giám sát hệ thống | [CHƯA CÓ] | Theo NFR đã duyệt [ĐỐI CHIẾU] | Tech lead | Chưa |

### B4. Business & Process Flows

**AS-IS (theo ảnh chụp 27/11):**
- Danh sách có 7 cột: Ứng dụng, Mô tả, Trạng thái, Nội dung Mini App, Tham số đặt riêng, Trường thu thập, Thao tác ⋯.
- Chip đếm theo trạng thái và "Chưa có nội dung" nằm cùng một hàng.
- Menu ⋯ → Kích hoạt mở hộp có Hiện tại → Sau khi duyệt và Lý do, không có checklist.

**TO-BE:**

```mermaid
flowchart TD
  L[Danh sách ứng dụng] -->|lọc Cần xử lý| F[Tenant còn thiếu điều kiện<br/>hoặc có đề nghị đang mở]
  L -->|bấm ô Sẵn sàng| T[Trang tenant · Tổng quan · checklist]
  L -->|bấm Xem ở dấu hiệu đề nghị| H[Hộp chi tiết đề nghị · khung chung]
  L -->|⋯ Kích hoạt| K{Có đề nghị đang mở?}
  K -->|Có| B[Chặn · câu B11.10 · Xem đề nghị]
  K -->|Không| C{Checklist chặng 1 Đạt hết?}
  C -->|Không| M[Hộp liệt kê dòng thiếu · không gửi được]
  C -->|Có| S[Nhập lý do · Gửi đề nghị Kích hoạt]
  L -->|⋯ Ngưng sử dụng| N{Đã có đề nghị Ngưng sử dụng chờ duyệt?}
  N -->|Có| NB[Hộp chặn · câu B11.7 · Xem đề nghị]
  N -->|Không| NS[Hộp Ngưng sử dụng · lý do · gửi được kể cả khi có đề nghị mở]
  S --> Q[Dòng hiện Chờ duyệt: Kích hoạt]
  NS --> Q2[Dòng hiện Chờ duyệt: Ngưng sử dụng]
  L -->|⋯ Kích hoạt lại, tenant Ngưng sử dụng| K
```

### B5. Product Scope

| # | Tính năng | MoSCoW | Kịch bản |
|---|---|---|---|
| 1 | Cột Sẵn sàng theo trạng thái tenant (Quy tắc 2) | Must | B10.1, B10.2 |
| 2 | Menu ⋯ mở hộp Kích hoạt / Ngưng sử dụng của trang tenant, có checklist và chặn theo luật đề nghị (Quy tắc 5) | Must | B10.3 |
| 3 | Dấu hiệu đề nghị đang mở trên dòng, Xem mở hộp chi tiết chung (Quy tắc 3) | Must | B10.1.4, B10.4.4 |
| 4 | Lọc "Cần xử lý": Còn thiếu điều kiện · Có đề nghị đang mở (Quy tắc 4) | Should | B10.4 |
| 5 | Lọc Kiểu danh tính; cột Kiểu danh tính (Quy tắc 1, 4) | Should | B10.4.3 |
| 6 | Lọc "Nội dung Mini App" thành dropdown riêng (quyết định 3, 13) | Should | B10.4.5 |
| 7 | Bỏ cột Tham số đặt riêng, Trường thu thập, Mô tả (Quy tắc 1) | Should | B10.1.1 |
| 8 | Thanh lọc một hàng: ô tìm + 4 dropdown (Quy tắc 4, quyết định 13) | Should | B10.4.1, B10.4.8 |
| 9 | Kích hoạt lại tenant Ngưng sử dụng từ menu ⋯ (Quy tắc 5, quyết định 15) | Must | B10.1.7, B10.3.11–B10.3.13 |
| 10 | Màn đang tải, màn chưa có tenant nào (Quy tắc 4, quyết định 18) | Should | B10.5.5–B10.5.7 |

**Ngoài phạm vi:**
- Nút Tạo tenant: đã chốt ở PRD-A (mở trang riêng). `[scheduled PRD-A]`
- Dữ liệu và việc bỏ hay giữ cột Nội dung Mini App: `[scheduled PRD-E2]`.
- Hành động hàng loạt trên nhiều dòng: chưa có nhu cầu. `[rejected]`
- Đề nghị phát hành nội dung Mini App không hiện trong dấu hiệu đề nghị trên dòng, vì không tính vào luật 1 đề nghị mở (PRD-A quyết định 20). `[scheduled PRD-E2]`

### B6. Assumptions & Constraints

**B6.1 Giả định**
- Trạng thái checklist của từng tenant đã được tính và lưu khi cấu hình hoặc đề nghị đổi, nên danh sách đọc được mà không gọi hệ thống ngoài. [ĐỐI CHIẾU, C3 câu 1]
- Menu ⋯: Mới tạo có Kích hoạt; Hoạt động có Ngưng sử dụng; Ngưng sử dụng có Kích hoạt lại như bản gốc (feedback DS ứng dụng v13 dòng 12, so portal QC 08/12/2026). Mới tạo không có Ngưng sử dụng trong menu để tránh bấm nhầm, vẫn ngưng được ở trang tenant. [ĐỐI CHIẾU C1 dòng 5]
- Dữ liệu của các cột và bộ lọc lấy theo hiện trạng khi tích hợp (quyết định 19). [ĐỐI CHIẾU C1 dòng 8]

**B6.2 Ràng buộc kế thừa (không định nghĩa lại)**
- PRD-A: Quy tắc 4 (điều kiện kích hoạt theo Kiểu danh tính), 6 (chặng 2), 7 (trạng thái dòng checklist), 8 (kiểm lúc gửi Kích hoạt), 9 (tối đa 1 đề nghị mở, Ngưng sử dụng là ngoại lệ); quyết định 23 (tối đa 1 đề nghị Ngưng sử dụng chờ duyệt), 38 (bảng thay đổi trong hộp Kích hoạt / Ngưng sử dụng).
- PRD-B: Quy tắc 8 (Tổng quan theo trạng thái), quyết định 17 (tách "Còn thiếu" và "Đang chờ duyệt").
- PRD-C: Quy tắc 1 (bảng thẻ loại), 2 (vòng đời đề nghị), 5 (khung hộp chung), 7 (xác nhận Rủi ro cao khi Phê duyệt), 9, 9b (hai người cùng xử lý; quyết định không ghi được).
- PRD-A Quy tắc 12 (thao tác không ghi được, bấm trùng).

**B6.3 Quy tắc nghiệp vụ**

**Quy tắc 1 — Cột của danh sách**
- Thứ tự: Ứng dụng · Kiểu danh tính · Trạng thái · Sẵn sàng · Nội dung Mini App · Cập nhật lần cuối · ⋯ (7 cột).
- Ứng dụng: logo (avatar app) khi app đã cài avatar; avatar chữ 2 ký tự khi chưa cài (PRD-A quyết định 5; quyết định 22); tên dạng liên kết, mã. Bấm tên hoặc bấm vào dòng (ngoài các nút trên dòng) mở trang tenant (quyết định 21).
- Cập nhật lần cuối: thời gian và tên người (người hiện bằng tên).
- Bỏ: Tham số đặt riêng, Trường thu thập (quyết định 7); Mô tả (quyết định 12, xem ở tab Tổng quan của trang tenant).
- Nguồn gốc: quyết định 5, 7, 12.
- Kịch bản: B10.1.1.

**Quy tắc 2 — Ô "Sẵn sàng"**
- Đọc cùng nguồn checklist với trang tenant. Điều kiện "Đang chờ duyệt" không tính là Đạt (PRD-A Quy tắc 7).

| Trạng thái · Kiểu | Tình huống | Ô hiện | Màu |
|---|---|---|---|
| Mới tạo | Còn thiếu, không có điều kiện chờ duyệt | "Còn thiếu N" | Đỏ nhạt |
| Mới tạo | Còn thiếu và có điều kiện chờ duyệt | "Còn thiếu N · Đang chờ duyệt M" | Đỏ nhạt |
| Mới tạo | Không còn thiếu, có điều kiện chờ duyệt | "Đang chờ duyệt M" | Vàng nhạt |
| Mới tạo | Đủ | "Đủ để kích hoạt" | Xanh nhạt |
| Hoạt động · Liên kết tài khoản | Chặng 2 còn thiếu | "Nhận liên kết: còn thiếu N", thêm " · đang chờ duyệt M" nếu có | Đỏ nhạt |
| Hoạt động · Liên kết tài khoản | Chặng 2 không còn thiếu, có điều kiện chờ duyệt | "Nhận liên kết: đang chờ duyệt M" | Vàng nhạt |
| Hoạt động · Liên kết tài khoản | Chặng 2 đủ | "Đang nhận liên kết" | Xanh nhạt |
| Hoạt động · Dùng danh tính OneID | — | "Đã sẵn sàng" | Xanh nhạt |
| Ngưng sử dụng | — | Để trống | — |

- N, M trên danh sách phải bằng N, M trên chip đầu trang tenant (PRD-B Quy tắc 9) ở cùng thời điểm.
- Bấm ô thì mở trang tenant ở tab Tổng quan.
- Nguồn gốc: quyết định 6.
- Kịch bản: B10.1.2–B10.1.7, B10.1.9–B10.1.12, B10.2.

**Quy tắc 3 — Dấu hiệu đề nghị đang mở**
- Dòng phụ dưới ô Trạng thái, mỗi đề nghị một dòng:
  - "Chờ duyệt: <Loại đề nghị> · Xem" cho đề nghị Chờ duyệt.
  - "Bị trả lại: <Loại đề nghị> · Xem" cho đề nghị Bị trả lại.
- Tính đề nghị cấu hình, Cấu hình khởi chạy, Kích hoạt, Ngưng sử dụng. Không tính đề nghị phát hành nội dung Mini App.
- Tenant có đề nghị Ngưng sử dụng và một đề nghị khác: Ngưng sử dụng đứng trên.
- "Xem" mở hộp chi tiết đề nghị theo khung chung (PRD-C Quy tắc 5). Thao tác trong hộp theo bảng thẻ loại và vai trò người xem.
- Tên loại theo bảng thẻ loại PRD-C Quy tắc 1.
- Kịch bản: B10.1.4, B10.3.1b, B10.4.4.

**Quy tắc 4 — Tìm và lọc**
- **Bố cục (quyết định 13):** một hàng, từ trái sang: ô tìm (rộng cố định, nhỏ) · dropdown Trạng thái · dropdown Kiểu danh tính · dropdown Cần xử lý · dropdown Nội dung Mini App · nút "Xoá bộ lọc" (chỉ hiện khi đang lọc). Không xuống dòng ở 1366. Khi chật, chữ trên nút cắt bằng "…" và rê chuột thấy đủ chữ; "Tất cả" trên nút không kèm số.
- Ô tìm theo tên hoặc mã, không phân biệt hoa thường.
- Mỗi dropdown chọn một giá trị, mặc định "Tất cả". Nút hiện "<Tên lọc>: <giá trị>", ví dụ "Trạng thái: Mới tạo (5)". Dropdown khác "Tất cả" thì tô màu nhấn.
  - **Trạng thái:** Tất cả (12) · Mới tạo · Hoạt động · Ngưng sử dụng, mỗi lựa chọn kèm số. Tổng ba trạng thái bằng Tất cả.
  - **Kiểu danh tính:** Tất cả · Liên kết tài khoản · Dùng danh tính OneID, kèm số.
  - **Cần xử lý:** Tất cả · Còn thiếu điều kiện · Có đề nghị đang mở, kèm số.
    - "Còn thiếu điều kiện": tenant có ô Sẵn sàng còn thiếu N > 0, theo chặng của trạng thái.
    - "Có đề nghị đang mở": tenant có ít nhất một dòng ở Quy tắc 3.
  - **Nội dung Mini App:** Tất cả · Chưa phát hành · Đã phát hành, kèm số (quyết định 3, 17). "Đã phát hành": app có bản đang chạy. "Chưa phát hành": app chưa có bản đang chạy, kể cả app đang có bản nháp.
- Các dropdown kết hợp theo "và".
- Số trong lựa chọn tính trên toàn bộ danh sách, không đổi theo lọc khác.
- Không còn dòng nào: câu B11.4 và nút "Xoá bộ lọc". "Xoá bộ lọc" đưa mọi dropdown về "Tất cả" và xoá ô tìm.
- Phân trang 10/15/20, mặc định 10 dòng (PRD-C quyết định 52). Sắp xếp mặc định: Cập nhật lần cuối, mới nhất trên cùng [ĐỐI CHIẾU sắp xếp hiện tại].
- Danh sách không tải được: câu B11.15 và nút "Thử lại"; thanh lọc giữ giá trị đang chọn.
- Đang tải danh sách: bảng hiện khung chờ (dòng xám giữ chỗ, cùng số cột), thanh lọc vẫn hiện; trình đọc màn hình nghe câu B11.19 (quyết định 18).
- Chưa có tenant nào (danh sách rỗng khi chưa lọc, chưa tìm): câu B11.17 và nút "Tạo tenant" mở trang Tạo tenant (PRD-A). Vai trò không tạo được tenant chỉ thấy câu. Không có nút "Xoá bộ lọc" (quyết định 18).
- Kịch bản: B10.4 (gồm sắp xếp 10.4.9, số đếm khi lọc 10.4.10, phân trang 10.4.11, 10.4.12), B10.5.1, B10.5.5–B10.5.7.

**Quy tắc 5 — Menu ⋯**
- Mọi vai trò: "Xem chi tiết". Nút ⋯ chỉ hiện khi menu có từ 2 mục (PRD-C quyết định 53; quyết định 21): vai trò không có hành động trạng thái (ví dụ Quản trị nội dung, Chỉ đọc) không thấy nút ⋯, xem chi tiết bằng bấm tên hoặc dòng.
- Vai trò Cấu hình hệ thống: thêm hành động trạng thái theo trạng thái tenant: Kích hoạt cho Mới tạo; Ngưng sử dụng cho Hoạt động; Kích hoạt lại cho Ngưng sử dụng (quyết định 15, như bản gốc). [ĐỐI CHIẾU C1 dòng 5]
- **Kích hoạt** mở đúng hộp Kích hoạt của trang tenant:
  - Có checklist chặng 1. Còn dòng không Đạt thì không gửi được, hộp hiện câu B11.8 của PRD-A và liệt kê dòng thiếu (PRD-A Quy tắc 8).
  - Tenant đang có đề nghị mở: vẫn mở hộp, hộp hiện câu B11.10 của PRD-A và nút "Xem đề nghị" (mở hộp chi tiết của đề nghị đang chặn), nút Gửi tắt (PRD-A Quy tắc 9; quyết định 10). Áp cả trang tenant.
  - Lý do bắt buộc, tối đa 300 ký tự. Bố cục hộp đúng như hộp Kích hoạt của trang tenant (sửa 01/12 sau nghiệm thu v5: bảng dòng Trạng thái của PRD-A quyết định 38 thuộc hộp xem và duyệt đề nghị, không thuộc hộp gửi).
- **Ngưng sử dụng** mở đúng hộp Ngưng sử dụng của trang tenant:
  - Luôn gửi được. Có đề nghị Kích hoạt chờ duyệt thì hộp hiện câu B11.11 (phần hộp gửi) của PRD-A; đề nghị cấu hình đang mở không được nhắc và giữ nguyên khi Ngưng được duyệt (quyết định 20).
  - Đã có đề nghị Ngưng sử dụng chờ duyệt: vẫn mở hộp Ngưng sử dụng; hộp hiện câu B11.7 và nút "Xem đề nghị" (mở hộp chi tiết của đề nghị Ngưng sử dụng đang chờ), nút Gửi tắt, không có ô lý do. Cùng kiểu hộp chặn với Kích hoạt (PRD-A quyết định 23; quyết định 16). Áp cả trang tenant: nút Ngưng sử dụng ở đầu trang tenant không bị tắt, bấm thì mở hộp này.
  - Chữ đỏ trong menu. Không có bước xác nhận phía người gửi (quyết định 4).
- **Kích hoạt lại** (tenant Ngưng sử dụng) mở hộp Kích hoạt của trang tenant, tiêu đề theo câu B11.18: cùng checklist điều kiện kích hoạt (PRD-A Quy tắc 4, 8), cùng chặn khi còn thiếu, lý do bắt buộc tối đa 300 ký tự. Gửi tạo đề nghị Kích hoạt; bảng thay đổi ghi dòng Trạng thái "Ngưng sử dụng" → "Hoạt động". Phê duyệt thì tenant về Hoạt động (quyết định 15; PRD-A quyết định 46).
- Gửi xong: ở lại danh sách. Dòng hiện ngay dấu hiệu "Chờ duyệt: Kích hoạt" hoặc "Chờ duyệt: Ngưng sử dụng". Thông báo nổi dùng câu của trang tenant.
- Nhật ký thay đổi ghi sự kiện "Gửi đề nghị" như khi gửi từ trang tenant.
- Gửi không ghi được, hết phiên, bấm trùng: như trang tenant (PRD-A Quy tắc 12); hộp giữ lý do.
- Trạng thái tenant đổi giữa lúc danh sách tải và lúc bấm menu (người khác vừa Ngưng sử dụng, hoặc vừa gửi đề nghị): hộp mở theo trạng thái mới nhất; nếu hành động không còn hợp lệ thì không mở hộp, hiện câu B11.16 và tải lại dòng đó.
- Kịch bản: B10.3 (gồm Nhật ký 10.3.10, Kích hoạt lại 10.3.11–10.3.13), B10.5.2–B10.5.4.

**Quy tắc 6 — Cùng một nguồn**
- Ô Sẵn sàng, dấu hiệu đề nghị và các chặn trong menu ⋯ đọc cùng dữ liệu với trang tenant và hàng chờ.
- Danh sách không tự gọi kiểm ngoài (ECMP, JWKS, IDRS) theo từng dòng.
- Kịch bản: B10.2.

**B6.4 Quyền vai trò × hành động** [ĐỐI CHIẾU]

| Hành động | Cấu hình hệ thống | Vai trò khác có quyền xem danh sách |
|---|---|---|
| Xem danh sách, tìm, lọc, Xem chi tiết (bấm tên hoặc dòng) | Có | Có |
| Bấm "Xem" ở dấu hiệu đề nghị | Có | Có (thao tác trong hộp theo bảng thẻ loại) |
| Kích hoạt, Ngưng sử dụng, Kích hoạt lại trong menu ⋯ | Có | Không hiện |
| Nút "Tạo tenant" ở màn chưa có tenant nào | Có | Không hiện |

**B6.5 Vòng đời:** gói này không thêm thực thể hay trạng thái. Kế thừa vòng đời tenant, đề nghị Kích hoạt, Ngưng sử dụng (PRD-A B6.5, gồm chuyển Ngưng sử dụng → Hoạt động qua Kích hoạt lại theo PRD-A quyết định 46) và vòng đời đề nghị chung (PRD-C Quy tắc 2).

### B7. Phụ thuộc giữa Epic [ĐỐI CHIẾU]

- PRD-A (Tạo mới tenant): hộp Kích hoạt, Ngưng sử dụng; checklist.
- PRD-B (Trang tenant gọn): Tổng quan theo trạng thái, chip.
- PRD-C (Yêu cầu phê duyệt): hộp chi tiết khung chung, bảng thẻ loại.
- PRD-E2 (Nội dung Mini App): cột và lọc nội dung.

### B8. Dependencies & Integrations

- Không gọi thêm hệ thống ngoài. Trạng thái checklist dựa trên kết quả kiểm ECMP, JWKS, IDRS đã có (PRD-A).
- Dữ liệu cho cột và bộ lọc lấy theo hiện trạng khi tích hợp (quyết định 19); gói không đặc tả API mới. Giao diện cần các trường: trạng thái checklist theo chặng (N thiếu, M chờ duyệt), các đề nghị đang mở (loại, trạng thái), Kiểu danh tính, thời gian và người cập nhật lần cuối, bản nội dung đang chạy và bản nháp. Trường nào hiện trạng chưa có thì dev báo khi tích hợp. [C1 dòng 8; C3 câu 1]

### B9. Non-Functional Requirements

- Thời gian tải danh sách: theo NFR đã duyệt [ĐỐI CHIẾU]. Lọc "Cần xử lý" và Kiểu danh tính chạy phía server.
- Không tràn ngang ở màn 1366 px.

### B10. Kịch bản nghiệm thu nghiệp vụ

Dữ liệu mẫu (giả): 12 tenant ở B13. Người: anh Nam, chị Lan (Cấu hình hệ thống); chị Hoa (Quản trị nội dung).

**B10.1 Bảng và ô Sẵn sàng**

| # | Loại | Tiền đề | Hành động | Kết quả |
|---|---|---|---|---|
| 10.1.1 | Happy | Dữ liệu mẫu | Anh Nam mở danh sách | 7 cột theo Quy tắc 1, không có cột Mô tả; trang 1 có 10 dòng; không tràn ngang ở 1366 |
| 10.1.2 | Happy | Xe Demo Mới tạo, thiếu deeplink, JWKS, khoá IDRS | Mở danh sách | Ô Sẵn sàng "Còn thiếu 4", đỏ nhạt (thiếu JWKS kéo theo dòng "Chính sách tích hợp") |
| 10.1.3 | Happy | Sách Demo Mới tạo, đủ | Mở danh sách | "Đủ để kích hoạt", xanh nhạt |
| 10.1.4 | Happy | Trà Demo có Ngưng sử dụng Chờ duyệt và đề nghị cấu hình Bị trả lại | Mở danh sách | Hai dòng phụ: "Chờ duyệt: Ngưng sử dụng · Xem" ở trên, "Bị trả lại: Đề nghị cấu hình · Xem" ở dưới |
| 10.1.5 | Alt | Book Demo Hoạt động, Dùng danh tính OneID | Mở danh sách | "Đã sẵn sàng" |
| 10.1.6 | Alt | Gạo Demo Hoạt động, Liên kết tài khoản, Nhận liên kết đang tắt | Mở danh sách | "Nhận liên kết: còn thiếu 1" |
| 10.1.7 | Edge | Phở Demo Ngưng sử dụng | Anh Nam mở danh sách, bấm ⋯ ở dòng Phở Demo | Ô Sẵn sàng trống; menu có "Xem chi tiết" và "Kích hoạt lại"; không có Kích hoạt, Ngưng sử dụng |
| 10.1.9 | Happy | Biến thể V-Sach-ChoDuyet | Mở danh sách | Ô Sẵn sàng của Sách Demo "Đang chờ duyệt 2", vàng nhạt |
| 10.1.10 | Happy | Biến thể V-Gao-ThieuVaCho | Mở danh sách | Ô của Gạo Demo "Nhận liên kết: còn thiếu 1 · đang chờ duyệt 1", đỏ nhạt |
| 10.1.11 | Alt | Biến thể V-Gao-Cho | Mở danh sách | Ô của Gạo Demo "Nhận liên kết: đang chờ duyệt 1", vàng nhạt |
| 10.1.12 | Happy | Dữ liệu mẫu | Mở danh sách, xem dòng Bánh Demo | Ô Sẵn sàng "Đang nhận liên kết", xanh nhạt |
| 10.1.8 | — | Bỏ theo quyết định 12 (không còn cột Mô tả) | — | — |

**B10.2 Cùng nguồn với trang tenant**

| # | Loại | Tiền đề | Hành động | Kết quả |
|---|---|---|---|---|
| 10.2.1 | Happy | Biến thể V-Cafe-MoiTao | Mở danh sách | Ô Sẵn sàng của Cafe Demo "Còn thiếu 3 · Đang chờ duyệt 4", đỏ nhạt |
| 10.2.2 | Happy | Như trên | Bấm ô Sẵn sàng của Cafe Demo | Mở trang tenant, tab Tổng quan; chip "Còn thiếu 3 · Đang chờ duyệt 4 · Xem" (cùng số) |
| 10.2.3 | Alt | Biến thể V-Cafe-DaDuyet | Quay lại danh sách | Ô Sẵn sàng "Đủ để kích hoạt", xanh nhạt; chip trang tenant "Đủ điều kiện kích hoạt · Kích hoạt" |

**B10.3 Menu ⋯**

| # | Loại | Tiền đề | Hành động | Kết quả |
|---|---|---|---|---|
| 10.3.1 | Happy | Sách Demo đủ, không có đề nghị mở | Anh Nam: ⋯ → Kích hoạt | Hộp Kích hoạt mở, checklist 7/7 Đạt, ô lý do trống, nút Gửi tắt |
| 10.3.1b | Happy | Hộp của 10.3.1, đã nhập lý do 20 ký tự | Bấm Gửi | Đề nghị Kích hoạt tạo; dòng hiện "Chờ duyệt: Kích hoạt · Xem"; có trong hàng chờ của chị Lan |
| 10.3.2 | Error | Xe Demo thiếu deeplink, JWKS, khoá IDRS | ⋯ → Kích hoạt | Hộp hiện câu B11.8 (PRD-A) và 4 dòng thiếu; nút Gửi không dùng được |
| 10.3.3 | Error | Shop Demo có đề nghị Kích hoạt Chờ duyệt | ⋯ → Kích hoạt | Hộp mở với câu B11.10 (PRD-A) và nút "Xem đề nghị"; nút Gửi tắt. Bấm "Xem đề nghị" mở hộp chi tiết đề nghị Kích hoạt đang chờ |
| 10.3.4 | Happy | Bánh Demo Hoạt động, không có đề nghị mở; hộp Ngưng sử dụng mở từ ⋯, đã nhập lý do | Bấm Gửi | Gửi được, không có bước xác nhận; dòng hiện "Chờ duyệt: Ngưng sử dụng · Xem" |
| 10.3.5 | Alt | Book Demo có đề nghị cấu hình Chờ duyệt | ⋯ → Ngưng sử dụng | Hộp không có câu huỷ (đề nghị cấu hình giữ nguyên, quyết định 20); gửi được |
| 10.3.6 | Error | Trà Demo đã có Ngưng sử dụng Chờ duyệt | ⋯ → Ngưng sử dụng | Hộp Ngưng sử dụng mở với câu B11.7 và nút "Xem đề nghị"; nút Gửi tắt; không có thông báo nổi; không tạo đề nghị mới. Bấm "Xem đề nghị" mở hộp chi tiết đề nghị Ngưng sử dụng đang chờ |
| 10.3.6b | Error | Như trên, ở trang tenant Trà Demo | Bấm nút Ngưng sử dụng ở đầu trang | Như 10.3.6 |
| 10.3.7 | Error | Chị Hoa (Quản trị nội dung) | Mở danh sách | Không có nút ⋯ ở dòng nào; bấm tên hoặc dòng Cafe Demo mở trang tenant (quyết định 21) |
| 10.3.8 | Edge | Bánh Demo có Ngưng sử dụng Chờ duyệt (sau 10.3.4); hộp xác nhận Rủi ro cao đang mở | Chị Lan bấm Phê duyệt trong hộp xác nhận | Bánh Demo Ngưng sử dụng; ô Sẵn sàng trống; dòng phụ biến mất |
| 10.3.9 | Error | Đề nghị Kích hoạt Sách Demo gửi từ danh sách | Anh Nam (người gửi) mở hàng chờ | Không có nút Phê duyệt cho chính mình (duyệt hai người) |
| 10.3.10 | Happy | Sau 10.3.1b (anh Nam gửi Kích hoạt Sách Demo từ danh sách) | Mở trang tenant Sách Demo, tab Nhật ký thay đổi | Dòng Sự kiện "Gửi đề nghị", người thực hiện anh Nam, giống khi gửi từ trang tenant |
| 10.3.11 | Happy | Phở Demo Ngưng sử dụng, đủ điều kiện kích hoạt, không có đề nghị mở | Anh Nam: ⋯ → Kích hoạt lại, nhập lý do 20 ký tự, bấm Gửi | Hộp tiêu đề "Kích hoạt lại tenant Phở Demo", checklist 7/7 Đạt; gửi được, câu B11.18; dòng hiện "Chờ duyệt: Kích hoạt · Xem"; trạng thái vẫn Ngưng sử dụng tới khi được duyệt |
| 10.3.12 | Happy | Sau 10.3.11 | Chị Lan Phê duyệt đề nghị Kích hoạt của Phở Demo | Phở Demo về Hoạt động; ô Sẵn sàng tính theo chặng 2; menu ⋯ có Ngưng sử dụng, không còn Kích hoạt lại |
| 10.3.13 | Error | Biến thể V-Travel-Thieu | Anh Nam: ⋯ → Kích hoạt lại ở dòng Travel Demo | Hộp hiện câu PRD-A B11.8 và dòng "Khoá công khai hộp IDRS" thiếu; nút Gửi không dùng được |

**B10.4 Tìm và lọc**

| # | Loại | Tiền đề | Hành động | Kết quả |
|---|---|---|---|---|
| 10.4.1 | Happy | Danh sách mặc định | Mở dropdown Trạng thái | Tất cả (12) · Mới tạo (5) · Hoạt động (5) · Ngưng sử dụng (2); tổng ba trạng thái bằng 12 |
| 10.4.2 | Happy | Như trên | Cần xử lý = "Còn thiếu điều kiện" | 4 dòng: Xe, Health, Hoa, Gạo; nút hiện "Cần xử lý: Còn thiếu điều kiện (4)", tô màu nhấn |
| 10.4.3 | Happy | Như trên | Kiểu danh tính = Dùng danh tính OneID | 2 dòng: Book, Health |
| 10.4.4 | Happy | Như trên | Cần xử lý = "Có đề nghị đang mở" | 4 dòng: Cafe, Shop, Trà, Book |
| 10.4.5 | Alt | Như trên | Nội dung Mini App = "Chưa phát hành" và Trạng thái = Mới tạo | 5 dòng Mới tạo, ô Nội dung Mini App đều "Chưa phát hành"; lựa chọn của dropdown là "Chưa phát hành" · "Đã phát hành" |
| 10.4.6 | Edge | Như trên | Tìm "khong-co" | Câu B11.4, nút "Xoá bộ lọc" |
| 10.4.6b | Alt | Sau 10.4.6 | Bấm "Xoá bộ lọc" | Về đủ 12 dòng; ô tìm trống |
| 10.4.7 | Alt | Như trên | Tìm "SHOP" | Ra Shop Demo (không phân biệt hoa thường) |
| 10.4.8 | Happy | Màn 1366 | Mở danh sách | Ô tìm và 4 dropdown nằm trên một hàng, không xuống dòng; chưa lọc thì không có nút "Xoá bộ lọc" |
| 10.4.9 | Happy | Danh sách mặc định, chưa lọc | Mở danh sách | Sắp theo Cập nhật lần cuối, mới nhất trên cùng `[ĐỐI CHIẾU]`; dòng đầu là tenant có Cập nhật lần cuối gần nhất trong B13 |
| 10.4.10 | Alt | Đang lọc Trạng thái = Mới tạo | Mở dropdown Kiểu danh tính | Số trong lựa chọn vẫn tính trên toàn danh sách: Liên kết tài khoản (10), Dùng danh tính OneID (2), không đổi theo lọc Trạng thái |
| 10.4.11 | Alt | Danh sách mặc định, 10 dòng mỗi trang | Bấm "Trang sau" | Trang 2/2, 2 dòng còn lại; bộ lọc giữ nguyên |
| 10.4.12 | Alt | Đang ở trang 2 | Đổi "Số dòng mỗi trang" sang 15 | Một trang, đủ 12 dòng |

**B10.5 Lỗi và thay đổi đồng thời**

| # | Loại | Tiền đề | Hành động | Kết quả |
|---|---|---|---|---|
| 10.5.1 | Error | API danh sách không phản hồi | Anh Nam mở Danh sách ứng dụng | Câu B11.15, nút "Thử lại"; bấm khi API đã phản hồi thì danh sách hiện |
| 10.5.2 | Error | Hộp Kích hoạt Sách Demo mở từ ⋯, có lý do; mất kết nối | Bấm Gửi | Không tạo đề nghị; hộp giữ lý do; câu PRD-A B11.36 |
| 10.5.3 | Edge | Danh sách tải lúc Bánh Demo còn Hoạt động; sau đó Ngưng sử dụng của Bánh Demo được duyệt | Anh Nam: ⋯ ở dòng Bánh Demo → Ngưng sử dụng | Không mở hộp; câu B11.16; dòng Bánh Demo tải lại, trạng thái Ngưng sử dụng |
| 10.5.4 | Edge | Danh sách tải lúc Sách Demo chưa có đề nghị mở; chị Lan vừa gửi Kích hoạt Sách Demo | Anh Nam: ⋯ → Kích hoạt | Hộp mở với câu PRD-A B11.10 và "Xem đề nghị"; nút Gửi tắt |
| 10.5.5 | Alt | API danh sách chưa trả về | Anh Nam mở Danh sách ứng dụng | Bảng hiện khung chờ, thanh lọc vẫn hiện; có dữ liệu thì khung chờ thay bằng các dòng |
| 10.5.6 | Edge | Biến thể V-Rong (chưa có tenant nào) | Anh Nam mở Danh sách ứng dụng | Câu B11.17 và nút "Tạo tenant"; không có nút "Xoá bộ lọc"; bấm "Tạo tenant" mở trang Tạo tenant |
| 10.5.7 | Edge | Biến thể V-Rong | Chị Hoa (Quản trị nội dung) mở danh sách | Chỉ có câu B11.17, không có nút "Tạo tenant" |

Số ở B10.4 tính khi Cafe Demo ở trạng thái mặc định của nguyên mẫu: Hoạt động, Liên kết tài khoản, chặng 2 đủ, có đề nghị cấu hình Chờ duyệt.

### B11. Câu chữ hiển thị (đã duyệt 02/12/2026)

| # | Chỗ | Câu nguyên văn | Kịch bản |
|---|---|---|---|
| 11.1 | Ô Sẵn sàng | Theo bảng Quy tắc 2 | 10.1, 10.2 |
| 11.2 | Dấu hiệu đề nghị | "Chờ duyệt: <Loại> · Xem" · "Bị trả lại: <Loại> · Xem" | 10.1.4 |
| 11.3 | Nhãn dropdown và lựa chọn | "Trạng thái" · "Kiểu danh tính" · "Cần xử lý" · "Nội dung Mini App" · "Tất cả" · "Còn thiếu điều kiện" · "Có đề nghị đang mở" · "Chưa phát hành" · "Đã phát hành" (quyết định 17); nút hiện "<Tên lọc>: <giá trị> (<số>)" | 10.4 |
| 11.4 | Không có dòng khớp | "Không có tenant nào khớp bộ lọc." · nút "Xoá bộ lọc" | 10.4.6 |
| 11.5 | Tooltip tiêu đề cột Sẵn sàng | "Tenant Mới tạo: số điều kiện còn thiếu để kích hoạt. Tenant Hoạt động: số điều kiện còn thiếu để nhận liên kết. Cùng nguồn với checklist trong trang tenant." | 10.1 |
| 11.6 | Câu kế thừa | PRD-A B11.8, B11.10, B11.11; PRD-C B11.9 (sau Phê duyệt) | 10.3 |
| 11.7 | Hộp Ngưng sử dụng bị chặn (danh sách và trang tenant) | "Tenant đã có một đề nghị ngưng sử dụng chờ duyệt. Xem đề nghị đó trước khi gửi đề nghị mới." · nút "Xem đề nghị" · nút "Gửi đề nghị ngưng sử dụng" tắt (quyết định 16; thay thông báo nổi "Tenant đã có một đề nghị ngưng sử dụng chờ duyệt. Xem trong Yêu cầu phê duyệt." của quyết định 14) | 10.3.6 |
| 11.8 | Dưới tiêu đề màn | "N tenant" | 10.4.1 |
| 11.9 | Ô tìm | Chữ gợi ý "Tìm theo tên hoặc mã" · đọc màn hình "Tìm tenant" | 10.4 |
| 11.10 | Lựa chọn trong dropdown | Trạng thái: "Mới tạo" · "Hoạt động" · "Ngưng sử dụng". Kiểu danh tính: "Liên kết tài khoản" · "Dùng danh tính OneID" | 10.4 |
| 11.11 | Ô Nội dung Mini App | "Bản #N" (bản đang chạy) · "Chưa phát hành"; dòng phụ "Có bản nháp" khi có bản đang soạn (PRD-E2; quyết định 17) | 10.1, 10.4.5 |
| 11.12 | Menu ⋯ (chỉ khi có từ 2 mục) | "Xem chi tiết" · "Kích hoạt" · "Ngưng sử dụng" · "Kích hoạt lại"; đọc màn hình "Thao tác cho <tên>" | 10.3 |
| 11.13 | Phân trang | "Số dòng mỗi trang" · "Trang trước" · "Trang N/M" · "Trang sau" | — |
| 11.14 | Thanh lọc (đọc màn hình) | "Tìm và lọc tenant" | 10.4 |
| 11.15 | Danh sách không tải được | "Chưa tải được danh sách ứng dụng. Thử lại." · nút "Thử lại" | 10.5.1 |
| 11.16 | Trạng thái tenant vừa đổi | "Trạng thái tenant vừa đổi. Danh sách đã cập nhật. Anh xem lại rồi thao tác." | 10.5.3 |
| 11.17 | Chưa có tenant nào | "Chưa có tenant nào." · nút "Tạo tenant" | 10.5.6 |
| 11.18 | Hộp Kích hoạt lại | Tiêu đề "Kích hoạt lại tenant <tên>" · nút "Gửi đề nghị kích hoạt" · sau khi gửi: "Đã gửi đề nghị kích hoạt lại. Tenant chuyển sang Hoạt động sau khi được duyệt." | 10.3.11 |
| 11.19 | Đang tải (đọc màn hình) | "Đang tải danh sách ứng dụng" | 10.5.5 |

Câu chữ đã duyệt 02/12/2026 (rà câu chữ chung A, B, C, E1; `04-ui-ux/2026-12-02_ra-cau-chu_ket-qua.md`). Xưng hô "anh" theo quy ước portal [ĐỐI CHIẾU]. B11.15, B11.16 thêm 03/12: rà câu chữ đợt 2 (`04-ui-ux/2026-12-03_ra-cau-chu_ket-qua.md`, Vision theo uỷ quyền POC; chờ anh duyệt ở review cuối). B11.3, 11.7, 11.11, 11.12 sửa và B11.17–B11.19 thêm 10/12/2026 theo quyết định 15–18; câu của B11.7, 11.18, 11.19 do Vision đặt, cùng khuôn câu B11.10 của PRD-A, ghi trong danh sách tự quyết của việc feedback DS ứng dụng v13.

### B12. Từ dùng trong tài liệu

- **Sẵn sàng:** số điều kiện còn thiếu theo chặng checklist phù hợp trạng thái tenant.
- **Đề nghị đang mở:** đề nghị ở trạng thái Chờ duyệt hoặc Bị trả lại (PRD-A Quy tắc 9).
- GLOSS hiện có: [ĐỐI CHIẾU].

### B13. Persona và dữ liệu mẫu

- Người dùng: vai trò Cấu hình hệ thống, Quản trị nội dung. PERSONA hiện có: [ĐỐI CHIẾU].
- Dữ liệu mẫu (giả):

| Tenant | Mã | Kiểu | Trạng thái | Sẵn sàng | Đề nghị đang mở | Nội dung |
|---|---|---|---|---|---|---|
| Cafe Demo | cafe-demo | Liên kết tài khoản | Hoạt động (mặc định) | Đang nhận liên kết | Đề nghị cấu hình Chờ duyệt | Chưa có |
| Shop Demo | shop-demo | Liên kết tài khoản | Mới tạo | Đủ để kích hoạt | Kích hoạt Chờ duyệt | Chưa có |
| Xe Demo | xe-demo | Liên kết tài khoản | Mới tạo | Còn thiếu 4 (deeplink, JWKS Host Backend, chính sách tích hợp, khoá IDRS) | — | Chưa có |
| Sách Demo | sach-demo | Liên kết tài khoản | Mới tạo | Đủ để kích hoạt | — | Chưa có |
| Health Demo | health-demo | Dùng danh tính OneID | Mới tạo | Còn thiếu 2 (địa chỉ Mini App, mã touchpoint ECMP) | — | Chưa có |
| Hoa Demo | hoa-demo | Liên kết tài khoản | Mới tạo | Còn thiếu 7 | — | Chưa có |
| Trà Demo | tra-demo | Liên kết tài khoản | Hoạt động | Đang nhận liên kết | Ngưng sử dụng Chờ duyệt; đề nghị cấu hình Bị trả lại | Đã có |
| Bánh Demo | banh-demo | Liên kết tài khoản | Hoạt động | Đang nhận liên kết | — | Đã có |
| Gạo Demo | gao-demo | Liên kết tài khoản | Hoạt động | Nhận liên kết: còn thiếu 1 | — | Đã có |
| Book Demo | book-demo | Dùng danh tính OneID | Hoạt động | Đã sẵn sàng | Đề nghị cấu hình Chờ duyệt | Đã có |
| Phở Demo | pho-demo | Liên kết tài khoản | Ngưng sử dụng | — | — | Đã có |
| Travel Demo | travel-demo | Liên kết tài khoản | Ngưng sử dụng | — | — | Đã có |

**Biến thể dữ liệu theo kịch bản** (áp riêng cho kịch bản ghi tên biến thể; không đổi số đếm ở B10.4, vốn tính trên bảng trên):

| Biến thể | Tenant | Thay đổi so với bảng trên | Ô Sẵn sàng |
|---|---|---|---|
| V-Cafe-MoiTao | Cafe Demo | Mới tạo; 4/7 điều kiện chặng 1 đã có hiệu lực, 3 điều kiện Thiếu; Cấu hình khởi chạy Chờ duyệt sửa 4 điều kiện đã có hiệu lực; 3 điều kiện Thiếu chưa nằm trong đề nghị nào | "Còn thiếu 3 · Đang chờ duyệt 4" |
| V-Cafe-DaDuyet | Cafe Demo | Như V-Cafe-MoiTao, sau khi đề nghị đó được Phê duyệt và một đề nghị Cấu hình thứ hai bổ sung 3 điều kiện Thiếu cũng được Phê duyệt: 7/7 điều kiện Đạt | "Đủ để kích hoạt" |
| V-Sach-ChoDuyet | Sách Demo | Mới tạo; không còn điều kiện Thiếu; Cấu hình khởi chạy Chờ duyệt sửa 2 điều kiện | "Đang chờ duyệt 2" |
| V-Gao-ThieuVaCho | Gạo Demo | Hoạt động; Nhận liên kết tắt; khoá IDRS không Hợp lệ, đề nghị cấu hình Chờ duyệt chứa khoá IDRS mới | "Nhận liên kết: còn thiếu 1 · đang chờ duyệt 1" |
| V-Gao-Cho | Gạo Demo | Hoạt động; đề nghị cấu hình Chờ duyệt bật Nhận liên kết; mọi điều kiện khác Đạt | "Nhận liên kết: đang chờ duyệt 1" |
| V-Travel-Thieu | Travel Demo | Ngưng sử dụng; khoá công khai hộp IDRS không còn Hợp lệ | Để trống (hộp Kích hoạt lại báo thiếu 1) |
| V-Rong | (không có) | Chưa có tenant nào | — |

Cột Nội dung của bảng trên: "Đã có" nghĩa là có bản đang chạy (ô hiện "Bản #N", lọc "Đã phát hành"); "Chưa có" nghĩa là ô hiện "Chưa phát hành".

### B14. Industry Lens

| Trường | Nội dung |
|---|---|
| Ngành / bối cảnh | Nền tảng định danh dùng chung cho nhiều ứng dụng trong hệ sinh thái |
| Thực hành tham khảo | Trang quản trị ứng dụng hiện cảnh báo cấu hình ngay trên dòng; thao tác vòng đời đi qua kiểm điều kiện (nhận xét chung, unverified-current-source) |
| Ràng buộc pháp lý | Không phát sinh dữ liệu cá nhân mới; căn cứ BRD (Luật 91/2025/QH15, NĐ 356/2025/NĐ-CP) không bị chạm |
| Rủi ro ngành | Kích hoạt app thiếu cấu hình liên kết làm hỏng trải nghiệm liên kết tài khoản của khách |
| Nguồn | [ĐỐI CHIẾU Know-house] |

### B15. Rủi ro, Open Risks, Câu hỏi mở

**B15.1 Rủi ro**
- Tốc độ danh sách khi tính trạng thái checklist cho mọi dòng (C3 câu 1).
- Lệch số giữa danh sách và trang tenant nếu hai nơi tính khác nhau (Quy tắc 6).

**B15.2 Open Risks:** KPI chưa có baseline. Lý do từ chối chưa phân loại "thiếu điều kiện".

**B15.3 Câu hỏi mở**

| # | Câu hỏi | Hỏi ai | Đích |
|---|---|---|---|
| 1 | Mô tả chuyển vào tooltip tên ứng dụng, hay giữ thành cột? | Anh Hải | Đóng 01/12: giữ cột (quyết định 9), sau đó bỏ cột (quyết định 12) |
| 2 | Có cần sắp xếp theo "Sẵn sàng" (thiếu nhiều lên trên) không? | Anh Hải | Hoãn; mặc định không |

### B16. Mã hiện có bị chạm (theo ảnh chụp 27/11)

| Mã | Chạm thế nào |
|---|---|
| SCREEN-062 | Đổi cột, lọc, menu ⋯ của màn danh sách |
| FR-043 | Danh sách tenant: thêm lọc, cột Sẵn sàng |
| US-070 | Menu ⋯ đổi trạng thái: dùng hộp có checklist |

## C. Việc phải làm ở công ty

### C1. Cần đối chiếu effective truth

| # | Điều gói đang giả định | Theo ảnh chụp ngày | Kiểm ở đâu | Nếu khác thì ảnh hưởng |
|---|---|---|---|---|
| 1 | Danh sách có 7 cột như AS-IS, chip như B4 | 27/11 | QC, SCREEN-062 | B4, Quy tắc 1 |
| 2 | Menu ⋯ chỉ dành cho Cấu hình hệ thống | 27/11 | US-070, effective truth | B6.4 |
| 3 | Mã SCREEN-062, FR-043, US-070 | 27/11 | Repo | B16 |
| 4 | Sắp xếp mặc định hiện tại | — | QC | Quy tắc 4 |
| 5 | Hành động trạng thái: bản gốc có "Kích hoạt lại" cho tenant Ngưng sử dụng (feedback DS ứng dụng v13, so portal QC 08/12/2026); gói giữ theo bản gốc (quyết định 15). Mới tạo không có Ngưng sử dụng trong menu | 08/12 | Effective truth, QC | Quy tắc 5, 10.1.7 |
| 6 | NFR thời gian tải danh sách | — | `docs/architecture/nfr.md` | B3, B9 |
| 7 | **Ảnh hưởng chéo từ PRD-E2 v1.0** (C1 dòng 9 của PRD-E2), **đã áp 10/12/2026** (quyết định 17): cột Nội dung Mini App ghi "Bản #N" / "Chưa phát hành" + "Có bản nháp" thay "Đã có" / "Chưa có" (B11.11); lọc "Đã có nội dung" = có bản đang chạy; B10.4.5 | Lab 03/12 | Gói PRD-E2 v1.0 | Quy tắc 1, 4; B11.11 |
| 8 | Dữ liệu cho các cột, bộ lọc mới (Kiểu danh tính, Sẵn sàng, Cập nhật lần cuối, đề nghị đang mở, bản nội dung) có trong API hiện trạng hay chưa (quyết định 19) | 10/12 | Repo, API danh sách hiện trạng | Quy tắc 1–4; B8 |

### C2. Ký hiệu cần thay bằng định danh thật

Không có. Tên tenant trong gói là dữ liệu giả (… Demo), không thay.

### C3. Câu hỏi chỉ trả lời được ở công ty

| # | Câu hỏi | Hỏi ai | Chặn gì |
|---|---|---|---|
| 1 | Trạng thái checklist có lưu sẵn để danh sách đọc và lọc phía server không? Nếu không, chi phí tính tại chỗ thế nào? | Tech lead | Quy tắc 2, 4, 6 |
| 2 | Hộp Kích hoạt / Ngưng sử dụng của trang tenant có dùng lại được từ danh sách không (cùng component) | Tech lead | Quy tắc 5 |
| 3 | Như C1 câu 5 | Effective truth | Quy tắc 5 |

### C4. Bước tiếp theo ở công ty

1. Đối chiếu C1.
2. Phần A → Discovery summary trên Notion công ty; quyết định A4 → sổ Quyết định (sau khi anh duyệt).
3. Phần B → solution brief v0.2, chạy danh sách tự kiểm của mẫu brief.
4. Tiếp bước 4–6 của quy trình công ty. Cân nhắc gộp vào brief của PRD-A hoặc PRD-B khi import, vì gói này nhỏ.

## Tự kiểm trước khi chốt ở Lab

- [x] Không có URL nội bộ, tên tenant hay app thật, số Jira, email, dữ liệu khách thật
- [x] Không có mã mới hay mã tạm; mã cũ đều ghi "theo ảnh chụp" và có dòng ở C1
- [x] Phần A có vấn đề gốc, ≥ 2 phương án, checklist, phản biện 5 góc, kết luận khả thi
- [x] KPI có công thức, nguồn đo, và ghi rõ đã đo được chưa
- [x] Mỗi tính năng Must có ≥ 1 kịch bản Happy và kịch bản Error cho đầu vào sai (Must 1, 3 chỉ hiển thị, không có đầu vào: dùng kịch bản Edge 10.1.7, 10.2.3)
- [x] A5 mô tả đủ những gì nguyên mẫu chứng minh (MVP v5, câu chữ đã duyệt, nghiệm thu 02/12/2026; gói đứng được khi không có HTML)
- [x] Không còn "chờ SA / chờ ECMP" trong kịch bản; chỗ đó nằm ở B15 hoặc C3
- [x] File tự đứng được: không "như đã bàn", sơ đồ mermaid, không nhúng ảnh

## Nguồn

- Feature inventory v1, Việc cần xử lý & Ứng dụng (UI QC 27/11/2026): UD-01, UD-02, P-07.
- Quét portal QC 28/11/2026.
- Gói đã chốt ở Lab (`99_ban-giao/admin-portal-revamp/`): PRD-A Tạo mới tenant v1.2, PRD-B Trang tenant gọn v1.1, PRD-C Yêu cầu phê duyệt v1.2, PRD-E2 Nội dung Mini App v1.0.
- Enhancement Danh sách ứng dụng (Lab, 01/12/2026).

## Nhật ký

| Ngày | Phiên bản | Thay đổi |
|---|---|---|
| 10/12/2026 | v0.13 | Lời anh 10/12 16:40 (phiếu Jarvis 22): quyết định 21 (nút ⋯ chỉ khi có từ 2 mục, bấm tên hoặc dòng), 22 (logo khi đã cài avatar, avatar chữ khi chưa); Quy tắc 1, 4, 5; B6.4; B10.3.7; B11.12; A5 MVP v21 (nghiệm thu Đạt vòng 1) |
| 10/12/2026 | v0.12 | Lời anh 10/12 12:18 (phiếu Jarvis 12): quyết định 20 (Ngưng không huỷ đề nghị cấu hình); Quy tắc 5; B10.3.5; A5 MVP v20 (nghiệm thu Đạt vòng 2) |
| 10/12/2026 | v0.11 | Feedback DS ứng dụng v13, Bảng 1 anh duyệt 10/12 11:00 (phiếu Jarvis 01): quyết định 15 (Kích hoạt lại, Ngưng không phải trạng thái cuối), 16 (thay 11: hộp chặn Ngưng sử dụng có "Xem đề nghị"), 17 (lọc "Chưa phát hành" / "Đã phát hành", áp C1 dòng 7), 18 (màn đang tải, chưa có tenant nào), 19 (dữ liệu theo hiện trạng); Quy tắc 4, 5; B5 dòng 9, 10; B6.1, B6.4, B6.5, B8; B10.1.7, 10.3.6, 10.3.11–10.3.13, 10.4.5, 10.5.5–10.5.7; B11.3, 11.7, 11.11, 11.12 sửa, 11.17–11.19 thêm; B13 biến thể V-Travel-Thieu, V-Rong; C1 dòng 5, 7, 8; A5 MVP v19 (nghiệm thu Đạt vòng 3) |
| 03/12/2026 | v0.10 | B13 sửa dữ liệu V-Cafe-MoiTao, V-Cafe-DaDuyet cho khớp Quy tắc 2 và PRD-B quyết định 17 (điều kiện đang chờ duyệt không đếm vào Còn thiếu): đề nghị của MoiTao chỉ sửa 4 điều kiện đã có; DaDuyet qua hai đề nghị. Phát hiện khi dựng MVP v9, v10 (câu hỏi 1 của Dum-E) |
| 03/12/2026 | v0.9 | Câu chữ rà câu chữ đợt 2 (`04-ui-ux/2026-12-03_ra-cau-chu_ket-qua.md`, Vision theo uỷ quyền POC; chờ anh duyệt ở review cuối): sửa B11.16 |
| 03/12/2026 | v0.8 | Chấm vòng 1 ĐẠT 92,5/100. Sửa E1, E2: biến thể dữ liệu theo kịch bản (B13); kịch bản cho 4 dạng ô Sẵn sàng, sắp xếp mặc định, số đếm khi lọc, phân trang, Nhật ký khi gửi từ danh sách; B10.2 ghi số cụ thể; A3 trỏ đúng kịch bản; mục Nguồn dẫn bản chốt |
| 03/12/2026 | v0.7 | Vision rà trước theo 5 loại lỗi lặp của Happy Hogan, không đổi quyết định của anh: mỗi quy tắc có dòng Kịch bản; B6.5 ghi rõ kế thừa vòng đời; danh sách không tải được, gửi không ghi được, trạng thái đổi giữa chừng (Quy tắc 4, 5; B11.15, B11.16); nhóm kịch bản B10.5; tách 10.3.1, 10.3.6, 10.4.6; kịch bản 10.1.x có hành động; kế thừa PRD-A Quy tắc 12, PRD-C Quy tắc 2, 9, 9b; C1 dòng ảnh hưởng chéo PRD-E2; nguồn dẫn bản chốt |
