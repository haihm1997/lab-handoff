---
doc_type: goi-de-xuat-lab
template_version: v0.1 (27/11/2026)
chu_de: "Admin portal revamp — PRD-B Trang tenant gọn (mã liên quan theo ảnh chụp: SCREEN-063, US-112, US-116)"
phien_ban: v1.10
ngay: 2026-12-12
nguoi_chot: Hoàng Hải
trang_thai: "Đã chốt ở Lab theo lời anh 12/12/2026 19:52 (final check MVP v27: \"Đạt, chốt gói\", phiếu Jarvis 23; nháp v0.29): quyết định 34–41 anh xác nhận"
anh_chup_nguon: "feature-inventory v1 (UI QC ngày 27/11/2026); enhancement tạo mới tenant v1 (27/11/2026); quyết định anh Hải 27/11–02/12/2026; gói đã chốt ở Lab PRD-A v1.0, PRD-C v1.2, PRD-E1 v1.0, PRD-E2 v1.0; feedback DS ứng dụng v13 (08/12/2026, so portal QC 08/12/2026); lời anh 10/12/2026"
dich_o_cong_ty: "OneID-phase0/<thư mục Epic admin portal>/ → Discovery summary (phần A) + solution brief v0.2 (phần B)"
nguyen_mau: "admin-portal-revamp/04-ui-ux/2026-12-12_admin-portal-gop-day-du_mvp_v27.html (nút Kiểm tra mã ở hộp sửa thẻ ECMP, Quy tắc 19; nghiệm thu Đạt 12/12/2026 vòng 1; anh duyệt 12/12/2026 19:52, sửa nhãn trong v27 theo quyết định 41); admin-portal-revamp/04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v23.html (thẻ Tham số đặt riêng, một nguồn dữ liệu token; nghiệm thu Đạt 10/12/2026 vòng 2, anh duyệt 10/12/2026 23:40); admin-portal-revamp/04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v20.html (Ngưng sử dụng không huỷ đề nghị cấu hình, chỉ huỷ Kích hoạt; nghiệm thu Đạt 10/12/2026 vòng 2, anh duyệt 10/12/2026 16:15); admin-portal-revamp/04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v19.html (feedback DS ứng dụng v13: Kích hoạt lại, hộp chặn Ngưng sử dụng, lọc Chưa phát hành / Đã phát hành, đang tải, chưa có tenant, Mã host; nghiệm thu Đạt 10/12/2026 vòng 3, anh duyệt 10/12/2026 16:15); admin-portal-revamp/04-ui-ux/2026-12-01_tenant-va-phe-duyet_mvp_v5.html (anh duyệt 01/12/2026; hộp khung chung và xác nhận Rủi ro cao theo PRD-C); 2026-11-30_vong-doi-tenant_mvp_v3.html (nghiệm thu Đạt 30/11/2026, quyết định 13–21); bản đã duyệt trước: 2026-11-27_vong-doi-tenant_mvp_v2.html (27/11/2026)"
---

# Gói đề xuất — Trang tenant gọn (PRD-B)

## 0. Tóm tắt (đọc trong 1 phút)

- **Vấn đề:**
  - Trang tenant có 6 tab, chia theo hệ thống kỹ thuật (IDRS, AuthOM, ECMP), không chia theo việc của người vận hành.
  - Cấu hình cần để kích hoạt nằm rải ở 3 tab.
  - Có hai mẫu sửa song song: tab Tổng quan gửi đề nghị ngay, các tab khác "Thêm vào đề nghị" rồi mới gửi.
  - Băng điều kiện kích hoạt lặp lại ở mọi tab. Tiêu đề trang vẫn ghi "Danh sách ứng dụng".
- **Giải pháp đã chốt ở Lab:**
  - **4 tab:** Tổng quan · Khởi chạy & kết nối · Trải nghiệm khách · Nhật ký thay đổi.
  - **Một giỏ thay đổi chung cho cả trang:** nút Sửa ở mọi tab chỉ thêm thay đổi vào giỏ. Gửi giỏ tạo đúng một đề nghị cấu hình.
  - **Chip điều kiện:** băng điều kiện được thay bằng một chip ở đầu trang. Checklist đầy đủ chỉ nằm ở Tổng quan.
  - **Tổng quan đổi theo trạng thái tenant**, không có chỉ số vận hành.
  - **Tab Khởi chạy & kết nối dùng cùng tên nhóm với trang Tạo tenant** (PRD-A). Tenant Mới tạo có trạng thái từng nhóm trên mục lục; tiêu đề nhóm có tooltip mô tả (quyết định 13–16).
  - **Gom luật theo PRD-C (01/12/2026):** hộp đề nghị theo khung chung của PRD-C, thao tác người duyệt theo bảng thẻ loại, Phê duyệt Ngưng sử dụng qua hộp xác nhận Rủi ro cao, câu sau quyết định dùng chung; nút Ngưng sử dụng không tắt khi đã có đề nghị Ngưng sử dụng chờ duyệt mà hiện thông báo nổi (quyết định 22–26).
- **Nút Kiểm tra mã ECMP ở hộp sửa thẻ ECMP (anh chốt 12/12/2026, quyết định 34–41):** cùng luật trang Tạo tenant (PRD-A Quy tắc 13); thay đổi vào giỏ như thẻ khác; ECMP trả trống không ghi đè giá trị hiện tại (Quy tắc 19).
- **KPI chính:**
  - Tỉ lệ đề nghị cấu hình bị Trả lại hoặc Từ chối.
  - Thời gian từ lần Sửa đầu tiên tới lúc gửi đề nghị.
- **Điều cần đối chiếu lớn nhất ở công ty:**
  - Giỏ thay đổi phải lưu phía server theo người dùng và tenant.
  - Một đề nghị phải chứa được thay đổi từ mọi khu vực cấu hình.
  - Hôm nay mỗi trang gom lô riêng. Cần tech lead xác nhận.

## A. Khám phá (ở công ty chuyển thành Discovery summary)

### A1. Vấn đề

- **Ai gặp:**
  - Người vận hành vai trò Cấu hình hệ thống: onboard app, chỉnh cấu hình sau khi app Hoạt động.
  - Người duyệt.
  - Các vai trò chỉ xem.
- **Khi nào:** mỗi lần mở trang tenant để xem tình trạng hoặc đổi cấu hình.
- **Mất gì** (theo feature-inventory v1, UI QC ngày 27/11/2026):
  - **6 tab theo hệ thống:** Tổng quan · Đăng nhập qua OneID · Liên kết & IDRS · Kết nối kỹ thuật · Thu thập thông tin · Nhật ký thay đổi (UD-05).
  - **Cấu hình kích hoạt rải 3 tab:**
    - Địa chỉ Mini App ở Tổng quan (UD-06).
    - Host Backend, ECMP, Deeplink ở Kết nối kỹ thuật (UD-15).
    - Khoá công khai hộp IDRS ở Liên kết & IDRS (UD-13).
  - **Hai mẫu sửa song song (P-12):**
    - Tổng quan: "Gửi đề nghị" ngay (UD-07).
    - Các tab khác: "Thêm vào đề nghị" rồi gửi chung ở thanh đầu trang (UD-09, UD-12, UD-13).
    - Người dùng phải nhớ tab nào theo mẫu nào.
  - **Kiểu danh tính nằm sai chỗ:** đang ở tab Liên kết & IDRS (UD-12). Nhưng Kiểu danh tính quyết định danh sách điều kiện kích hoạt của cả tenant.
  - **Mức sẵn sàng rải nhiều nơi (P-09):**
    - Băng điều kiện kích hoạt lặp lại ở mọi tab của tenant Mới tạo.
    - Mức sẵn sàng đăng nhập ở tab Đăng nhập (UD-09).
    - Mức sẵn sàng liên kết ở tab Liên kết (UD-11).
  - **Đầu trang:** tiêu đề vẫn là "Danh sách ứng dụng" (P-08). Băng "đang chờ duyệt" không ghi người gửi, không có Xem hay Rút (P-20).
  - **Nhật ký thay đổi:** luôn ghi "1 tham số:" dù một dòng có nhiều thay đổi. Sự kiện Gửi và Rút lệch cột (P-11).
- **Bằng chứng:** feature-inventory v1, mục 4.2 "Trang tenant" (UD-05…UD-17) và mục 5 (P-08, P-09, P-11, P-12, P-20). Ảnh chụp ngày 27/11/2026.
- **Vấn đề gốc:**
  - Trang tenant được tổ chức theo hệ thống phía sau, không theo hai việc của người vận hành: "onboard một lần" và "chỉnh theo thời gian".
  - Mỗi khu vực lại có cách gửi đề nghị riêng.
  - Kết quả là người dùng phải biết cả nơi đặt ô lẫn cách gửi của từng ô.

### A2. Phương án

**A2.1 Bố cục tab** (T1 đã chốt cùng PRD-A ngày 27/11/2026)

| # | Phương án | Ưu | Nhược | Chọn / Loại |
|---|---|---|---|---|
| T1 | 4 tab: Tổng quan · Khởi chạy & kết nối (làm một lần) · Trải nghiệm khách (chỉnh theo thời gian) · Nhật ký | Khớp checklist kích hoạt; tách người làm kỹ thuật với người làm Product | Tab Trải nghiệm khách dài (chấm điểm IDRS, form thu thập) | **Chọn** |
| T2 | 3 tab, cấu hình là một trang dài có mục lục | Một chỗ cho mọi cấu hình | Trang rất dài; tìm bằng cuộn | Loại: quá dài |
| T0 | Giữ 6 tab, chỉ sửa lỗi P-08, P-20 | Ít việc | Không giải P-09, P-12 | Loại: không giải vấn đề gốc |

**A2.2 Mẫu sửa**

| # | Phương án | Ưu | Nhược | Tham khảo | Chọn / Loại |
|---|---|---|---|---|---|
| E1 | **Giỏ thay đổi chung**: Sửa ở mọi tab thêm vào một giỏ; gửi giỏ = 1 đề nghị | Một mẫu duy nhất; khớp luật "mỗi tenant tối đa 1 đề nghị đang mở" của PRD-A; Bị trả lại thì nội dung quay về giỏ để sửa | Đổi một ô nhỏ tốn thêm một bước; giỏ phải lưu được khi rời trang | Mẫu "change set / pending changes" phổ biến ở console cấu hình có duyệt (em suy luận, chưa trích sản phẩm cụ thể) | **Chọn** |
| E2 | Gửi thẳng từng thẻ | Đơn giản nhất | Với luật 1 đề nghị mở, lúc onboard phải chờ duyệt xong thẻ này mới sửa được thẻ khác | — | Loại |
| E3 | Gửi theo từng tab | Ở giữa | Sửa ở 2 tab vẫn vướng luật 1 đề nghị mở | — | Loại |

**A2.3 Băng điều kiện kích hoạt**

| # | Phương án | Chọn / Loại |
|---|---|---|
| 1 | **Chip ở đầu trang**, thấy ở mọi tab, bấm về checklist ở Tổng quan | **Chọn**: luôn thấy còn thiếu gì mà không chiếm chỗ |
| 2 | Chỉ ở Tổng quan | Loại: ở tab Khởi chạy & kết nối không biết còn thiếu gì |
| 3 | Giữ băng ở mọi tab | Loại: lặp, chiếm chỗ |

**A2.4 Tổng quan khi tenant Hoạt động**

| # | Phương án | Chọn / Loại |
|---|---|---|
| 1 | **Gọn, không chỉ số**: thông tin ứng dụng, Kiểu danh tính, chặng 2 "Đủ để nhận liên kết", đề nghị đang mở, 5 thay đổi gần nhất | **Chọn**: không cần nguồn số liệu mới |
| 2 | Thêm chỉ số vận hành (số liên kết, lượt đăng nhập, lỗi SSO 7 ngày) | Loại ở milestone này: OneID chưa có nguồn số liệu; đưa vào Backlog |
| 3 | Giống lúc Mới tạo | Loại: checklist đã xanh không còn giúp gì |

### A3. Checklist và phản biện

**Checklist**

| Mục | Kết quả | Ghi chú |
|---|---|---|
| Dữ liệu cá nhân | Đạt | Trang chỉ chứa cấu hình kỹ thuật của app. Form thu thập cấu hình loại dữ liệu app hỏi khách nhưng gói này không đổi nội dung form, chỉ đổi vị trí |
| Consent ở đâu, theo mục đích nào | Đạt | Chỉ lưu mã tham chiếu ECMP, không đổi luật. Từ 12/12/2026 portal còn đọc điều khoản và consent theo touchpoint khi bấm Kiểm tra mã ở hộp sửa thẻ ECMP; chỉ đọc, không tạo hay sửa consent (Quy tắc 19) |
| Khách rút lại thế nào | Không áp dụng | Không chạm consent của khách |
| Chuyển giữa các pháp nhân | Đạt | Không chuyển dữ liệu khách |
| Phụ thuộc hệ thống và khi lỗi | Có điều kiện | OneID Core lưu giỏ thay đổi; ECMP, Host Backend kiểm lúc gửi (như PRD-A). Hành vi khi lưu giỏ lỗi: B6.3 Quy tắc 5. Kiểm tra mã ở hộp sửa thẻ ECMP gọi ECMP lúc sửa (Quy tắc 19): ECMP lỗi thì nhập tay, không chặn thêm vào giỏ; cần API tra theo touchpoint `[ĐỐI CHIẾU]` (C1 dòng 15) |
| Lộ việc khách có tài khoản ở app khác | Đạt | Không liên quan |
| Có KPI chính, guardrail, cách đo | Có điều kiện | Tỉ lệ Trả lại / Từ chối đo được từ hàng chờ; thời gian thao tác cần sự kiện phân tích trên portal, chưa có |

**Phản biện 5 góc (phương án được chọn)**

| Góc | Rủi ro | Cách kiểm chứng rẻ nhất |
|---|---|---|
| Người vận hành | Quên giỏ còn thay đổi chưa gửi, tưởng đã sửa xong; người quen 6 tab mất phương hướng | Nguyên mẫu HTML: cho 1–2 người vận hành đổi deeplink và Nhận liên kết rồi gửi; xem có nhận ra thanh giỏ không |
| Kỹ thuật | Giỏ cần lưu phía server; một đề nghị chứa trường từ nhiều khu vực (hôm nay mỗi trang một lô); URL tab cũ trong tài liệu và ticket bị gãy | Hỏi tech lead về mô hình đề nghị theo lô; chuyển hướng URL cũ (Quy tắc 10) |
| Pháp lý | Thấp. Không đổi dữ liệu, consent | — |
| Vận hành | Đề nghị lớn hơn, người duyệt soát lâu hơn; giỏ của hai người cùng sửa một tenant | Hộp duyệt chia nhóm theo thẻ (dùng khung của PRD-A); luật 1 đề nghị mở chặn người gửi sau (Quy tắc 3) |
| Chi phí, thời gian | Đổi điều hướng, URL, mẫu sửa của mọi thẻ cùng lúc | Tách Must (tab, giỏ, chip) khỏi Should (nhật ký, liên kết sâu); làm sau PRD-A, dùng lại checklist và khối đề nghị |

**Kết luận khả thi:** Có điều kiện. Cần tech lead xác nhận hai điều:
- Giỏ lưu được phía server theo người dùng và tenant.
- Một đề nghị cấu hình chứa được trường của mọi khu vực trong giỏ.

### A4. Quyết định đã chốt ở Lab

| # | Ngày | Quyết định | Lý do |
|---|---|---|---|
| 1 | 27/11/2026 | Gom tab theo T1: Tổng quan · Khởi chạy & kết nối · Trải nghiệm khách · Nhật ký thay đổi | Tách "làm một lần" và "chỉnh theo thời gian"; khớp checklist |
| 2 | 27/11/2026 | Một mẫu sửa cho cả trang: giỏ thay đổi chung, gửi ra một đề nghị cấu hình | Giải P-12; khớp luật 1 đề nghị mở của PRD-A |
| 3 | 27/11/2026 | Băng điều kiện kích hoạt thay bằng chip ở đầu trang; checklist đầy đủ chỉ ở Tổng quan | Giải P-09 mà không lặp ở mọi tab |
| 4 | 27/11/2026 | Tổng quan khi Hoạt động: gọn, không chỉ số vận hành | Chưa có nguồn số liệu |
| 5 | 27/11/2026 | Kế thừa từ PRD-A: luật mỗi tenant tối đa 1 đề nghị cấu hình hoặc Kích hoạt đang mở; Ngưng sử dụng là ngoại lệ; lý do Trả lại, Từ chối, Rút 10–1000 ký tự | Một bộ luật cho cả hai PRD |
| 6 | 27/11/2026 | Kích hoạt cần lý do | Anh Hải chốt khi xem nguyên mẫu PRD-A |
| 7 | 27/11/2026 | Tenant có đề nghị mở: vẫn được thêm vào giỏ, chỉ chặn nút Gửi | Không đứng việc khi chờ duyệt; vẫn giữ luật 1 đề nghị mở |
| 8 | 27/11/2026 | Lý do khi gửi đề nghị (gửi giỏ, Kích hoạt, Ngưng sử dụng): bắt buộc, tối đa 300 ký tự như hiện nay. Trả lại, Từ chối, Rút giữ 10–1000 | Giữ hành vi gửi hiện có |
| 9 | 27/11/2026 | Mức sẵn sàng đăng nhập: một dòng tóm tắt ở Tổng quan, chi tiết trong mục Đăng nhập qua OneID | Một chỗ xem tổng thể, không lặp chi tiết |
| 10 | 27/11/2026 | Mọi thay đổi cấu hình trên trang tenant đi qua giỏ, kể cả tham số chấm điểm IDRS và form thu thập; thay một phần quyết định 13 của PRD-A (PRD-A quyết định 20) | Anh Hải chốt sau khi xem nguyên mẫu màn B8 |
| 11 | 27/11/2026 | Đề nghị Kích hoạt chỉ có Phê duyệt hoặc Từ chối | Anh Hải chốt (PRD-A quyết định 21) |
| 12 | 27/11/2026 | Kế thừa PRD-A quyết định 22–24: dòng Huỷ do "Hệ thống" ghi; tối đa 1 đề nghị Ngưng sử dụng chờ duyệt; nút Phê duyệt Ngưng sử dụng màu đỏ | Anh Hải duyệt theo nguyên mẫu MVP v2 |
| 13 | 30/11/2026 | **Thay một phần Quy tắc 1:** tab Khởi chạy & kết nối gom thẻ theo đúng tên và thứ tự section của trang Tạo tenant (PRD-A Quy tắc 10): Kiểu danh tính · Khởi chạy Mini App · Kết nối kỹ thuật (Deeplink, Host Backend, ECMP) · Liên kết & IDRS (Hộp IDRS) · Tích hợp khác (Client OIDC, Application trên AuthOM, Thông tin tích hợp OneID). Thẻ bên trong giữ nguyên | Tạo xong sang tab bổ sung thì tìm được nhóm theo cách đã nhập. Anh Hải chốt |
| 14 | 30/11/2026 | Tenant Mới tạo: mục lục và tiêu đề nhóm của tab Khởi chạy & kết nối hiện trạng thái nhóm (Đủ · Còn thiếu N · Đang chờ duyệt), lấy cùng nguồn với checklist chặng 1. Tenant Hoạt động hoặc Ngưng sử dụng thì không hiện | Người chọn "Bỏ qua, bổ sung sau" biết ngay còn thiếu gì ở đâu. Anh Hải chốt |
| 15 | 30/11/2026 | Tiêu đề nhóm trong tab có tooltip mô tả, dùng lại câu PRD-A B11.16 cho nhóm trùng tên, thêm câu cho Kiểu danh tính và Tích hợp khác (B11.16) | Hai trang giải thích một nhóm bằng cùng một câu (PRD-A quyết định 32). Anh Hải chốt |
| 16 | 30/11/2026 | Dòng lỗi trong hộp gửi giỏ (kiểm ngoài báo không hợp lệ) có nút "Sửa": đóng hộp gửi, mở đúng thẻ với giá trị trong giỏ, ô lỗi được đánh dấu | Người dùng sửa ngay chỗ lỗi; cùng tinh thần PRD-A quyết định 31. Anh Hải chốt |
| 17 | 30/11/2026 | **Thay một phần Quy tắc 9:** chip tách hai số "Còn thiếu N" và "Đang chờ duyệt M" khi có điều kiện đang nằm trong đề nghị chờ duyệt | Chip đếm gộp lệch với trạng thái nhóm (nghiệm thu v3 mục 7.3); tách ra thì N khớp tổng "Còn thiếu" các nhóm. Anh Hải chốt |
| 18 | 30/11/2026 | Nhóm có đúng một thẻ và thẻ trùng tên nhóm (Kiểu danh tính, Khởi chạy Mini App) thì không hiện tiêu đề thẻ; nút Sửa nằm trên dòng tiêu đề nhóm | Bỏ hai tiêu đề giống nhau chồng lên nhau. Anh Hải chốt |
| 19 | 30/11/2026 | Mọi nơi hiện thay đổi (hộp gửi giỏ, hộp chi tiết / duyệt đề nghị cấu hình, dòng mở rộng của Nhật ký) dùng bảng cột Trường · Hiện tại · Mới; hộp gửi giỏ thêm cột Bỏ. Không dùng "Hiện tại → Mới" trên một dòng (B11.18) | Nhiều dòng thì dấu mũi tên khó phân biệt cũ và mới. Anh Hải chốt cho hộp gửi và hộp duyệt; em đề xuất áp cả Nhật ký cho nhất quán |
| 20 | 30/11/2026 | Nhật ký thay đổi dùng bảng thay đổi ở dòng mở rộng, nhãn cột "Trường · Trước · Sau" | Ở dòng nhật ký cũ, "Hiện tại" dễ hiểu nhầm là giá trị đang hiệu lực. Anh Hải chốt theo đề xuất (biên bản v3 mục 10.3) |
| 21 | 30/11/2026 | Trong bảng thay đổi, nhóm chỉ có một trường trùng tên nhóm thì bỏ hàng tiêu đề nhóm (cùng tinh thần quyết định 18) | Bỏ chữ lặp. Anh Hải chốt theo đề xuất (biên bản v3 mục 10.3) |
| 22 | 01/12/2026 | **Thay nhãn `[scheduled luồng b]`** ở Ngoài phạm vi và B7: hộp chi tiết / duyệt đề nghị cấu hình (mở từ khối "Đề nghị đang mở", dòng gọn "Có đề nghị đang chờ duyệt · Xem" và hàng chờ) dùng khung chung PRD-C Quy tắc 5. Bảng Trường · Hiện tại · Mới (quyết định 19, 21) là phần "Thay đổi" của khung | Gom luật X8: PRD-C sở hữu khung hộp. Đã có trong MVP v4, v5 |
| 23 | 01/12/2026 | **Thay một phần quyết định 5, 11:** thao tác người duyệt của Đề nghị cấu hình (Phê duyệt · Trả lại · Từ chối), Kích hoạt và Ngưng sử dụng (Phê duyệt · Từ chối) lấy từ bảng thẻ loại PRD-C Quy tắc 1, không còn kế thừa trực tiếp từ PRD-A. Nội dung các dòng giữ nguyên | PRD-C quyết định 8: bảng loại × thao tác nay là bảng thẻ loại |
| 24 | 01/12/2026 | **Thay một phần quyết định 12** (phần nút Phê duyệt Ngưng sử dụng): bấm Phê duyệt mở hộp xác nhận Rủi ro cao (PRD-C Quy tắc 7; PRD-A quyết định 41); bấm Phê duyệt lần nữa mới áp. Nút đỏ đặc ở cả hai hộp | PRD-C quyết định 15 |
| 25 | 01/12/2026 | Câu sau quyết định dùng chung PRD-C: sau Phê duyệt là PRD-C B11.9; sau Từ chối, Trả lại, Rút là PRD-C B11.19. Thay câu MVP v2, v3 tự đặt sau Duyệt, Trả lại (A5) | Một bộ câu cho mọi loại đề nghị (PRD-A quyết định 42) |
| 26 | 01/12/2026 | **Thay một phần quyết định 12** (phần tối đa 1 đề nghị Ngưng sử dụng chờ duyệt): nút Ngưng sử dụng ở đầu trang không tắt; bấm khi đã có đề nghị Ngưng sử dụng chờ duyệt thì không mở hộp, hiện thông báo nổi câu B11.19 (nguyên văn PRD-E1 B11.7) **(phần thông báo nổi đã thay bởi quyết định 30)**. Nút Kích hoạt ở Tổng quan khi tenant có đề nghị mở: vẫn mở hộp, hộp có câu B11.10 và nút "Xem đề nghị", nút Gửi tắt (PRD-A quyết định 43, 44) | Ảnh hưởng chéo X9 từ PRD-E1 quyết định 10, 11 (áp cả trang tenant) |
| 27 | 02/12/2026 | Câu chữ B11 chốt theo đợt rà câu chữ chung (B11.6, 11.7, 11.8, 11.19 sửa; thêm 11.21–11.29). **Thay chữ trong Quy tắc 11:** sự kiện "Duyệt" trong Nhật ký thành "Phê duyệt", cùng tên với lịch sử trong hộp đề nghị (PRD-C B11.29). Nhãn riêng "Gửi lại" trong Nhật ký vẫn là câu hỏi (TRANG-THAI câu hỏi 8), không đổi ở đợt này | Anh Hải giao rà câu chữ 02/12 |
| 28 | 10/12/2026 | **Tenant Ngưng sử dụng có nút "Kích hoạt lại"** ở đầu trang (mọi tab), mở hộp Kích hoạt với tiêu đề "Kích hoạt lại tenant <tên>" (PRD-A quyết định 46). Ngưng sử dụng không phải trạng thái cuối | Feedback DS ứng dụng v13 dòng 5: bản gốc có Kích hoạt lại. Lời anh 10/12/2026 11:00 (phiếu Jarvis 01): "Bảng 1 -> anh duyệt, em sửa đi" |
| 29 | 10/12/2026 | **Tenant Ngưng sử dụng sửa được cấu hình:** hiện các nút Sửa như tenant Hoạt động; gửi được đề nghị cấu hình từ giỏ; thay đổi có hiệu lực khi được duyệt, tenant vẫn Ngưng sử dụng tới khi Kích hoạt lại. Bỏ câu chặn B11.37. Đóng câu hỏi mở 6 | Feedback dòng 5 ("ẩn nút Sửa" là dấu hiệu coi Ngưng là trạng thái cuối). Lời anh 10/12/2026 11:00 (phiếu Jarvis 01): "Bảng 1 -> anh duyệt, em sửa đi". Chi tiết: Jarvis chốt 10/12/2026 (phiếu Vision 02, dòng 2) |
| 30 | 10/12/2026 | **Thay phần thông báo nổi của quyết định 26:** bấm Ngưng sử dụng khi đã có đề nghị Ngưng sử dụng chờ duyệt thì mở hộp Ngưng sử dụng với câu B11.19 và nút "Xem đề nghị", nút Gửi tắt; cùng kiểu hộp chặn với Kích hoạt | Ảnh hưởng chéo từ PRD-E1 quyết định 16, PRD-A quyết định 49. Lời anh 10/12/2026 11:00 (phiếu Jarvis 01): "Bảng 1 -> anh duyệt, em sửa đi" |
| 31 | 10/12/2026 | Ô Mã host ở tab Khởi chạy & kết nối không có nhãn "Cần để kích hoạt" và không tính vào "Còn thiếu" của nhóm Kết nối kỹ thuật | Ảnh hưởng chéo từ PRD-A quyết định 47 (theo bản gốc) |
| 32 | 10/12/2026 | Tenant Ngưng sử dụng giữ đề nghị cấu hình đang Chờ duyệt hoặc Bị trả lại: Ngưng sử dụng được duyệt không huỷ đề nghị cấu hình; người duyệt xử lý tiếp như tenant Hoạt động; Nhật ký không có dòng "Huỷ" cho đề nghị cấu hình. Kế thừa PRD-A quyết định 51 | Lời anh 10/12/2026 12:18 (phiếu Jarvis 12): "Giữ Chờ duyệt như nội dung. ... -> Chốt theo phương án này. App đang ngừng sử dụng vẫn có thể thay đổi thông tin để chuẩn bị cho việc kích hoạt lại. context này sẽ có trong thực tế" |
| 33 | 10/12/2026 | **Thẻ "Tham số đặt riêng" ở tab Tổng quan** (dưới thẻ Kiểu danh tính, mọi vai trò, mọi trạng thái, chỉ xem): liệt kê thông số app đang đặt giá trị riêng, kèm giá trị chung để so; không đặt riêng thì ghi "Theo cấu hình chung". Một nguồn dữ liệu với ô token ở tab Trải nghiệm khách và cột "Ứng dụng đặt riêng" của Đăng nhập & phiên, Thông số hệ thống. Không thêm tab mới (giữ quyết định 1); Danh sách ứng dụng không đưa lại cột | Feedback DS ứng dụng v13 Bảng 3 dòng 2: bản gốc có cột "N giá trị riêng" / "Theo cấu hình chung" trên danh sách. Lời anh 10/12/2026 (phiếu Jarvis 32): "Thêm vào trang chi tiết app". Một nguồn dữ liệu: Jarvis quyết 10/12/2026 22:25 theo uỷ quyền POC (phiếu Vision 35, phương án a). Vị trí thẻ, cột, cách hiện: Vision quyết loại B, anh xác nhận ở final check 10/12/2026 23:40 ("Đạt, đóng việc", phiếu Jarvis 43) |
| 34 | 12/12/2026 | **Nút "Kiểm tra mã" ở hộp sửa thẻ ECMP** (tab Khởi chạy & kết nối), cùng luật với trang Tạo tenant (PRD-A Quy tắc 13). Anh chốt 12/12/2026 19:19: "Thêm luôn, dựng thêm MVP v27" (PRD-A quyết định 60) | Đồng nhất hai nơi nhập mã touchpoint |
| 35 | 12/12/2026 | Vision đề xuất theo uỷ quyền của anh (phiếu Jarvis 01, 11); Anh xác nhận 12/12/2026 19:52 (final check MVP v27: "Đạt, chốt gói"). Hộp "Sửa ECMP": ô Mã touchpoint và nút "Kiểm tra mã" cùng hàng; dưới là nhóm "Thông tin từ ECMP" gồm Mã điều khoản ECMP (chỉ Liên kết tài khoản), Consent SSO, Consent gộp — app, Consent gộp — OneID. Mỗi trường giữ dòng phụ "Đang hiệu lực: …" như các hộp sửa khác | Cùng bố cục trang tạo; giữ mẫu hộp sửa của trang tenant |
| 36 | 12/12/2026 | Anh xác nhận 12/12/2026 19:52 (final check MVP v27: "Đạt, chốt gói"). Mở hộp: 4 trường hiện giá trị hiện tại (trong giỏ nếu có, không thì giá trị đang hiệu lực) và **nhập được**, coi như "nhập tay" theo PRD-A Quy tắc 13. Hộp không nhớ nguồn "Từ ECMP" giữa các lần mở: mở lại sau khi đã thêm vào thay đổi thì 4 trường nhập được; muốn khoá lại thì bấm Kiểm tra mã lần nữa | Hệ thống không lưu nguồn của giá trị (PRD-A quyết định 55 chấp nhận ở phase 1) |
| 37 | 12/12/2026 | Anh xác nhận 12/12/2026 19:52 (final check MVP v27: "Đạt, chốt gói"). Trạng thái của nút và luật chỉ đọc như PRD-A Quy tắc 13. Khác trang tạo: hộp không có trạng thái section, lỗi chỉ hiện dưới ô mã; mã không có trên ECMP **vẫn thêm vào thay đổi được** (lúc gửi giỏ, ECMP kiểm lại và chặn theo Quy tắc 4). **Sửa ô mã khi 4 trường đang từ ECMP, hoặc ECMP báo không còn mã:** 4 trường **về giá trị lúc mở hộp** (trong giỏ nếu có, không thì đang hiệu lực) và nhập được, không về trống | Không đổi luật giỏ; tránh dòng đổi sang trống mà người dùng không gõ (chấm Happy Hogan phiếu 14, P1) |
| 38 | 12/12/2026 | Anh xác nhận 12/12/2026 19:52 (final check MVP v27: "Đạt, chốt gói"). Bấm "Thêm vào thay đổi": chỉ trường có giá trị khác giá trị đang hiệu lực mới vào giỏ (luật giỏ hiện có). Bấm khi đang kiểm: lần kiểm bị bỏ, giỏ nhận giá trị đang có trong hộp | Luật giỏ hiện có; cùng mẫu PRD-A quyết định 57 |
| 39 | 12/12/2026 | Anh xác nhận 12/12/2026 19:52 (final check MVP v27: "Đạt, chốt gói"). Bấm Huỷ hoặc đóng hộp thì bỏ kết quả kiểm, giỏ không đổi. Bấm Kiểm tra mã không vào giỏ, không tạo đề nghị, không ghi Nhật ký; tenant đang có đề nghị mở vẫn kiểm được (Quy tắc 3 chỉ chặn Gửi) | Kiểm tra mã chỉ đọc |
| 40 | 12/12/2026 | Anh chốt 12/12/2026 19:52: "Giữ giá trị đang có, muốn gỡ thì tự xoá ô". Ở hộp sửa, trường ECMP **không trả giá trị** thì **giữ giá trị lúc mở hộp**, nhập được (không nhãn "Từ ECMP"), dòng phụ "ECMP chưa có giá trị này cho mã touchpoint." (Mã điều khoản: "ECMP chưa có điều khoản liên kết cho mã này. Bổ sung trên ECMP rồi kiểm tra lại."). Kết quả ECMP không bao giờ tự tạo dòng gỡ giá trị trong giỏ; muốn gỡ thì người dùng tự xoá ô | Mã điều khoản là điều kiện kích hoạt (PRD-A Quy tắc 4); tenant Hoạt động không bị gỡ điều kiện do hệ thống điền trống. Chọn phương án (a) của Happy Hogan (phiếu 14, P2), Vision tự quyết theo uỷ quyền |
| 41 | 12/12/2026 | **Nhãn trường và tiêu đề hộp đồng nhất với trang tạo:** ở mọi nơi trên trang tenant (thẻ ECMP, hộp sửa, giỏ, hộp gửi, hộp chi tiết đề nghị, Nhật ký thay đổi) trường ghi "Mã touchpoint ECMP", "Mã điều khoản ECMP" thay cho "Mã touchpoint", "Mã điều khoản liên kết"; tiêu đề hộp sửa thẻ ECMP là "Sửa ECMP". Anh chốt 12/12/2026 19:52: "Sửa ngay trong v27 cho đồng nhất", "Đổi ngay trong v27" | Một trường một tên ở mọi màn |

**Jarvis quyết theo uỷ quyền POC của anh** (anh nói 03/12/2026: "những câu hỏi mà em có thông tin có thể tự quyết được thì anh cho phép em quyết"), chờ anh xác nhận:

| # | Điểm | Jarvis quyết | Căn cứ |
|---|---|---|---|
| J4 | Deeplink trùng giữa hai đề nghị đang chờ | Kiểm lại luật không trùng lúc Phê duyệt; trùng thì không áp, hệ thống chuyển đề nghị Bị từ chối (PRD-A Quy tắc 3, 11; PRD-B Quy tắc 4) | Chấm Happy Hogan PRD-B 03/12 lỗi B3; cùng mẫu PRD-A Quy tắc 8; không chặn oan người gửi sau |

### A5. Nguyên mẫu đã chứng minh gì

**MVP v27** (`2026-12-12_admin-portal-gop-day-du_mvp_v27.html`; dựng tiếp v26; nghiệm thu độc lập Đạt vòng 1, 12/12/2026, biên bản `04-ui-ux/2026-12-12_admin-portal-gop-day-du_mvp_v27_nghiem-thu.md`, 58/58 ca ở 1366 và 1440, trang Tạo tenant hồi quy 62/62; chờ anh final check) chứng minh Quy tắc 19 (quyết định 34–40):
- Hộp "Sửa ECMP" ở tab Khởi chạy & kết nối: ô Mã touchpoint ECMP và nút "Kiểm tra mã" cùng hàng; dòng "Đang hiệu lực", ghi chú "Bấm Kiểm tra mã để lấy điều khoản và consent từ ECMP. Mã được kiểm lại khi gửi đề nghị.", dòng kết quả; nhóm "Thông tin từ ECMP" có viền với 4 trường, mỗi trường có dòng "Đang hiệu lực". Thân hộp cuộn, chân hộp (Huỷ, Thêm vào thay đổi) cố định.
- Cùng trạng thái và câu chữ với trang tạo (B11.48). Trường ECMP không trả giá trị giữ giá trị lúc mở hộp, nhập được, có dòng phụ; sửa mã hoặc mã bị gỡ trên ECMP thì 4 trường về giá trị lúc mở hộp. Không có trường hợp nào kết quả ECMP tự tạo dòng gỡ giá trị trong giỏ.
- Giỏ chỉ nhận trường khác giá trị đang hiệu lực: kiểm `TP-CAFE-DEMO` cho Cafe Demo thì giỏ có 3 dòng consent; mã sai vẫn vào giỏ; Huỷ không đổi giỏ; mở lại hộp thì 4 trường nhập được.
- Tenant có đề nghị mở vẫn kiểm và thêm được, nút Gửi bị chặn. Tenant Dùng danh tính OneID không có ô Mã điều khoản.
- Anh duyệt Đạt 12/12/2026 19:52 kèm sửa ngay trong v27: nhãn trường đồng nhất "Mã touchpoint ECMP", "Mã điều khoản ECMP" ở mọi nơi, tiêu đề hộp "Sửa ECMP" (quyết định 41; nghiệm thu lại vòng 2, biên bản v27).

**MVP v23** (`2026-12-10_admin-portal-gop-day-du_mvp_v23.html`; dựng tiếp v22; nghiệm thu độc lập Đạt vòng 2, 10/12/2026, biên bản `04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v23_nghiem-thu.md`; chờ anh final check). Bản này chứng minh quyết định 33 và Quy tắc 18:
- **Thẻ "Tham số đặt riêng"** nằm ở tab Tổng quan, cột trái, dưới thẻ Kiểu danh tính, trên thẻ Thay đổi gần nhất. Thẻ có ở cả ba trạng thái tenant và với mọi vai trò.
  - Ví dụ Cafe Demo: đầu thẻ ghi "2 giá trị riêng". Bảng có cột Thông số · Giá trị đặt riêng · Giá trị chung. Dòng 1: Hạn access token khi OneID tự cấp, 15 phút, chung 10 phút, dòng phụ "Đăng nhập & phiên · Token & phiên". Dòng 2: Hiệu lực mã, 180 giây, chung 120 giây, dòng phụ "Thông số hệ thống · Mã bảo mật OTP".
  - App không đặt riêng: thẻ chỉ có câu B11.46.
  - Không có nút Sửa trên thẻ.
- **Đường dẫn:**
  - Dòng phụ mở trang thông số chung đúng tab hoặc nhóm, dòng thông số được đánh dấu; trang đó có "← Quay lại <tên app>".
  - "Sửa ở Trải nghiệm khách" chỉ hiện với Cấu hình hệ thống, mở tab Trải nghiệm khách và cuộn tới mục Đăng nhập qua OneID.
  - "Mở trang tenant" ở hộp Ứng dụng đặt riêng mở đúng app, tab Tổng quan, cuộn tới thẻ và đánh dấu thẻ. Tab mới giữ người đang đăng nhập.
- **Một nguồn dữ liệu:**
  - App đặt riêng mới qua giỏ (Bánh Demo 20 phút) được Phê duyệt: thẻ, ô Trải nghiệm khách (nhãn "Đặt riêng"), cột "2 ứng dụng đặt riêng" và hộp cùng đổi.
  - Nhập bằng giá trị chung: app về theo cấu hình chung.
  - Đổi giá trị chung 10 → 30 qua đề nghị Rủi ro cao: hộp xác nhận liệt kê đúng app đặt riêng; app theo chung đi theo 30, app đặt riêng giữ giá trị riêng.
- **Ô token ở Trải nghiệm khách:** dòng phụ "Giá trị chung: <giá trị>" (B11.47). Ô "Số lần làm mới token" giữ như cũ.
- **Hệ quả còn để anh biết:** danh sách đặt riêng của Thông số hệ thống là dữ liệu cố định (chưa có nơi sửa), nên Cafe Demo ở trạng thái Mới tạo vẫn hiện "1 giá trị riêng".


**MVP v20** (`2026-12-10_admin-portal-gop-day-du_mvp_v20.html`; dựng tiếp v19; nghiệm thu độc lập Đạt vòng 2, 10/12/2026, biên bản `04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v20_nghiem-thu.md`; anh duyệt 10/12/2026 16:15: "Đạt, đóng việc") chứng minh quyết định Ngưng không huỷ đề nghị cấu hình:
- Quyết định 32: tenant ngưng giữ đề nghị cấu hình đang mở ở khối "Đề nghị đang mở"; Nhật ký không có dòng "Huỷ" cho đề nghị cấu hình.

**MVP v19** (`2026-12-10_admin-portal-gop-day-du_mvp_v19.html`; dựng tiếp v18; nghiệm thu độc lập Đạt vòng 2, 10/12/2026, biên bản `04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v19_nghiem-thu.md`; anh duyệt 10/12/2026 16:15 cùng MVP v20) chứng minh phần feedback DS ứng dụng v13:
- Tenant Ngưng sử dụng (Phở Demo): đầu trang chỉ có nút "Kích hoạt lại" (quyết định 28); nút Sửa hiện ở Tổng quan, Khởi chạy & kết nối, Trải nghiệm khách; giỏ gửi được đề nghị cấu hình, tenant vẫn Ngưng sử dụng; không còn câu B11.37 (quyết định 29).
- Nút Ngưng sử dụng khi đã có đề nghị Ngưng sử dụng chờ duyệt mở hộp chặn có "Xem đề nghị" (quyết định 30). Mục lục nhóm và chip không tính Mã host (quyết định 31).

Bản anh duyệt ngày 27/11/2026: MVP v2 gộp PRD-A và PRD-B (`admin-portal-revamp/04-ui-ux/2026-11-27_vong-doi-tenant_mvp_v2.html`, màn B1–B9 cùng M1–M13, chế độ "Chạy trọn luồng" 30 bước). Bản trước: `2026-11-27_vong-doi-tenant_mvp_v1.html`. Em chạy bằng trình duyệt không giao diện ngày 27/11: 30/30 bước, 22 màn dựng sẵn, 18 ca biên đạt, không lỗi.

Đã chứng minh (mô tả bằng chữ, gói không kèm ảnh):
- **Giỏ:** thanh giỏ và nhãn "Chưa gửi" thấy ở mọi tab; mục lục có chấm báo mục đang có thay đổi. Hộp gửi nhóm theo thẻ, cũ → mới, bỏ từng dòng, xử lý Quy tắc 6 và Quy tắc 12. Lý do gửi bắt buộc, ô tự dừng ở 300 ký tự (quyết định 8).
- **Quy tắc 3:** đang có đề nghị mở vẫn thêm vào giỏ được; hộp gửi báo chặn kèm "Xem đề nghị", nút Gửi tắt, bấm cố cũng không gửi.
- **Quy tắc 5:** tải lại trang giỏ còn nguyên, hiện câu 11.9. Lưu giỏ lỗi thì hộp sửa báo câu 11.7, giá trị vẫn trong ô.
- **Quy tắc 7:** chấm điểm IDRS và form thu thập đi qua giỏ; đề nghị có dòng chấm điểm IDRS mang huy hiệu "Rủi ro cao" ở hộp gửi và hộp duyệt.
- **Trả lại → Mở lại để sửa → Gửi lại:** nội dung đề nghị về giỏ, gửi lại đúng đề nghị cũ.
- **Quy tắc 8, Tổng quan theo trạng thái:** Mới tạo (checklist chặng 1, nút Kích hoạt), Hoạt động · Liên kết tài khoản (checklist chặng 2, dòng tóm tắt mức sẵn sàng đăng nhập), Ngưng sử dụng (băng "Ngưng sử dụng từ …" kèm lý do, người gửi, người duyệt; không có chip, nút Kích hoạt, nút Ngưng sử dụng hay nút Sửa ở mọi tab). **Từ 10/12/2026 (quyết định 28, 29):** tenant Ngưng sử dụng có nút "Kích hoạt lại" và các nút Sửa; dựng ở MVP v19.
- **Chip điều kiện** dẫn về đúng dòng checklist. **Nhật ký** có cột Sự kiện, đếm đúng số tham số, có dòng Huỷ do Hệ thống ghi.

Bổ sung MVP v3 (`2026-11-30_vong-doi-tenant_mvp_v3.html`, nghiệm thu Đạt 30/11/2026, biên bản v3 mục 7–9):
- **Quy tắc 13, quyết định 13–16:**
  - Tab Khởi chạy & kết nối có 5 nhóm cùng tên với trang tạo. Tenant Mới tạo có trạng thái nhóm ở mục lục và ở tiêu đề nhóm.
  - Tooltip nhóm khi rê chuột và khi Tab tới.
  - Dòng lỗi trong hộp gửi có "Sửa", mở đúng hộp sửa với ô viền đỏ.
  - `?tab=tech` dẫn tới thẻ Host Backend.
- **Quyết định 17:** chip tách "Còn thiếu N · Đang chờ duyệt M". N khớp tổng "Còn thiếu" các nhóm ở mọi trạng thái đã kiểm (B10 a–b, M4, bước 7 chạy trọn luồng).
- **Quyết định 18:** nhóm một thẻ trùng tên chỉ còn tiêu đề nhóm, nút Sửa ở dòng tiêu đề nhóm.
- **Quyết định 19–21:** bảng thay đổi Trường · Hiện tại · Mới ở hộp gửi giỏ và hộp đề nghị; Nhật ký dùng "Trường · Trước · Sau"; bỏ hàng nhóm khi nhóm chỉ có một trường trùng tên (biên bản v3 mục 10–11).

- **Câu chữ đã duyệt (02/12/2026):** MVP v5 `2026-12-01_tenant-va-phe-duyet_mvp_v5.html` đã áp toàn bộ câu B11 của gói (biên bản v5 mục 10, Đạt 02/12/2026): mọi câu cũ đã thay, 76 màn dựng sẵn và chạy trọn luồng 60 bước không lỗi.

- **Gom luật theo PRD-C (quyết định 22–26)** — MVP v4 `2026-11-30_tenant-va-phe-duyet_mvp_v4.html` và MVP v5 `2026-12-01_tenant-va-phe-duyet_mvp_v5.html` (anh duyệt 01/12/2026): hộp đề nghị cấu hình mở theo khung chung từ khối "Đề nghị đang mở" và từ hàng chờ; Phê duyệt Ngưng sử dụng qua hộp xác nhận đỏ đặc; câu sau Phê duyệt theo PRD-C B11.9; nút Ngưng sử dụng ở đầu trang không tắt, bấm khi đã có đề nghị chờ duyệt thì hiện thông báo nổi câu B11.19.
- Câu chữ nguyên mẫu tự đặt (Huỷ giỏ, Mở lại để sửa, giỏ trống, Tổng quan, băng Ngưng sử dụng, dòng gọn): đã rà 02/12/2026 và đưa vào B11.21–B11.29 (quyết định 27).

- **Quy tắc 16 (X1) ở MVP v8** (`2026-12-03_tenant-phe-duyet-noi-dung-va-idrs_mvp_v8.html`; nghiệm thu Đạt vòng 2, 03/12/2026; **biên bản chờ anh duyệt khi review cuối**): hộp sửa 11 tham số (Ngưỡng X, 7 p, 3 δ) mã như QC; kiểm X1 chỉ xét p, dòng xanh hoặc đỏ dính đầu hộp, không đạt thì "Thêm vào thay đổi" tắt; khối "Chấm điểm IDRS" trong hộp gửi và hộp chi tiết (dòng X1, bảng "Phiên bản N (lúc gửi)" · "Giá trị đề nghị", dòng đổi lên đầu, Rủi ro cao); Phê duyệt tạo Phiên bản N+1, bản cũ "Đã thay", Từ chối không tạo; "Xem đề nghị" mở hộp đã duyệt.

Chưa chứng minh hoặc nguyên mẫu chỉ giả lập:
- Quy tắc 17 (UD-10): dựng ở MVP v9.

- Quy tắc 15, ngoại lệ gửi lại (Quy tắc 3), kiểm lại deeplink lúc Phê duyệt (Quy tắc 4), giỏ khi tenant Ngưng sử dụng (Quy tắc 8) và các kịch bản thêm ở v0.11, v0.12: chưa chạy trên nguyên mẫu.
- Chuyển hướng URL tab cũ (Quy tắc 10).
- Lưu giỏ phía server theo người dùng × tenant: nguyên mẫu lưu trong trình duyệt.
- Ẩn nút Sửa khi Ngưng sử dụng là cách dựng tạm tới MVP v18; câu hỏi mở 6 đã đóng 10/12 (quyết định 29), MVP v19 hiện nút Sửa.
- Nhật ký ghi lần gửi lại là "Gửi đề nghị". Nhãn riêng "Gửi lại" rõ hơn; em đề xuất, chưa chốt.

Mục tiêu ban đầu của nguyên mẫu:
- Thanh giỏ thay đổi nhìn thấy được khi đi qua 2 tab, và người dùng nhận ra còn thay đổi chưa gửi.
- Hộp gửi giỏ: thay đổi nhóm theo thẻ, cũ → mới, bỏ từng dòng được.
- Chip điều kiện ở đầu trang dẫn về đúng dòng checklist.
- Tổng quan ở 3 trạng thái: Mới tạo · Hoạt động (Liên kết tài khoản) · Ngưng sử dụng.

## B. Nháp gần solution brief (khung v0.2)

### B1. Executive Summary

Trang tenant trên OneID Admin được tổ chức lại quanh việc của người vận hành:
- **4 tab:** Tổng quan trả lời "app đang ở đâu, việc tiếp theo là gì". Khởi chạy & kết nối chứa mọi thứ cần để kích hoạt. Trải nghiệm khách chứa các công tắc và tham số chỉnh theo thời gian. Nhật ký thay đổi giữ nguyên chức năng.
- **Một giỏ thay đổi:** mọi chỉnh sửa đi qua giỏ chung và gửi thành một đề nghị cấu hình.
- **Dùng lại từ PRD-A:** checklist sẵn sàng, khối "Đề nghị đang mở", luật mỗi tenant tối đa 1 đề nghị đang mở.

Quan hệ với phần đã có (theo ảnh chụp 27/11, [ĐỐI CHIẾU]):
- Trang tenant và 6 tab: SCREEN-063, AC-970.
- Sửa thông tin ứng dụng và khởi chạy: US-112, FR-058. Avatar: US-113, BR-096.
- Kiểu danh tính: US-116, BR-101.
- Đăng nhập qua OneID, IDRS: SCREEN-064, SCREEN-069, US-018, US-033.
- Kết nối kỹ thuật: SCREEN-066.
- Nhận liên kết: US-090, US-091, FR-051.
- Chấm điểm IDRS: US-080.
- Thu thập thông tin: SCREEN-065, US-059.
- Nhật ký: DS-COMP-029.
- Duyệt hai người: BR-014.

### B2. Problem Statement

- **Ai gặp:** người vận hành vai trò Cấu hình hệ thống, người duyệt, các vai trò chỉ xem. PERSONA: [ĐỐI CHIẾU].
- **Khi nào / ở đâu:** trang tenant `/configs/tenants/{mã}`, mọi tab.
- **Cách xử lý hiện tại:**
  - Người dùng tự nhớ ô nằm ở tab nào: 6 tab, cấu hình kích hoạt rải ở 3 tab.
  - Người dùng tự nhớ tab nào gửi ngay, tab nào gom lô.
  - Băng điều kiện lặp lại ở mọi tab.
- **Tác động có số:** [CHƯA CÓ]. Cần đo:
  - Số đề nghị cấu hình bị Trả lại hoặc Từ chối.
  - Số đề nghị trên mỗi lần chỉnh cấu hình.
  - Thời gian từ lần Sửa đầu tiên tới lúc gửi.
- **Cái giá nếu không làm:** người vận hành mới phụ thuộc tài liệu hướng dẫn. Đề nghị tách lẻ làm tăng vòng duyệt. Luật 1 đề nghị mở của PRD-A sẽ chặn người dùng nhiều hơn nếu vẫn gửi theo từng thẻ.
- **Bằng chứng / nguồn:** feature-inventory v1 (UD-05…UD-17; P-08, P-09, P-11, P-12, P-20), UI QC ngày 27/11/2026.

### B3. Goals & Success Metrics

| KPI | Loại | Công thức | Baseline | Target tối thiểu | Target mong muốn | Mốc | Nguồn đo | Đã đo được chưa |
|---|---|---|---|---|---|---|---|---|
| Tỉ lệ đề nghị cấu hình tenant bị Trả lại hoặc Từ chối | Chính | Đề nghị cấu hình tenant Bị trả lại hoặc Bị từ chối / tổng đề nghị cấu hình tenant đã xử lý trong kỳ | [CHƯA CÓ] | Không tăng | Giảm 30% | 1 tháng sau phát hành | Hàng chờ đề nghị | Chưa (có dữ liệu, chưa đếm) |
| Thời gian từ lần Sửa đầu tiên tới lúc gửi đề nghị (trung vị) | Chính | Trung vị (thời điểm gửi − thời điểm thêm thay đổi đầu tiên vào giỏ) | [CHƯA CÓ] | ≤ baseline | Giảm 30% | 1 quý | Sự kiện phân tích trên portal (chưa có) | Chưa |
| Số lần người dùng gặp câu "đang có đề nghị chờ xử lý" mỗi tuần | Bảo vệ | Số lần câu B11.10 hiện / tuần | [CHƯA CÓ] | Theo dõi, ngưỡng đặt sau 2 tuần | — | 2 tuần | Sự kiện phân tích | Chưa |
| Thời gian duyệt đề nghị cấu hình (trung vị) | Bảo vệ | Trung vị (thời điểm duyệt − thời điểm gửi) | [CHƯA CÓ] | Không tăng quá 20% | — | 1 tháng | Hàng chờ đề nghị | Chưa (có dữ liệu, chưa đếm) |

### B4. Business & Process Flows

**B4.1 Hiện trạng (theo ảnh chụp 27/11)**

```mermaid
flowchart LR
  T[Trang tenant<br/>6 tab] --> O[Tổng quan<br/>Sửa thông tin<br/>→ gửi ngay 1 đề nghị]
  T --> L[Đăng nhập qua OneID<br/>Thêm vào đề nghị]
  T --> I[Liên kết & IDRS<br/>Kiểu danh tính, khoá IDRS<br/>Thêm vào đề nghị]
  T --> K[Kết nối kỹ thuật<br/>Thêm vào đề nghị]
  T --> F[Thu thập thông tin]
  L & I & K --> B[Thanh đầu trang<br/>gửi lô của trang]
  O --> Q[Hàng chờ đề nghị]
  B --> Q
```

**B4.2 Mục tiêu (TO-BE)**

```mermaid
flowchart LR
  S[Sửa ở bất kỳ thẻ nào<br/>Tổng quan / Khởi chạy & kết nối /<br/>Trải nghiệm khách] --> G[Giỏ thay đổi<br/>của người dùng cho tenant]
  G -->|Xem lại, bỏ dòng| G
  G -->|Gửi đề nghị + lý do| P[1 đề nghị cấu hình<br/>Chờ duyệt]
  P -->|Phê duyệt| A[Có hiệu lực<br/>checklist, chip cập nhật]
  P -->|Trả lại| R[Mở lại để sửa<br/>nội dung về giỏ]
  R --> G
  P -->|Từ chối / Rút| X[Không áp dụng]
  E[Kích hoạt,<br/>Ngưng sử dụng] -->|đề nghị riêng| Q[Hàng chờ đề nghị]
```

**B4.3 Trạng thái giỏ**

```mermaid
stateDiagram-v2
  [*] --> Trong
  Trong --> CoThayDoi: Sửa ở một thẻ
  CoThayDoi --> CoThayDoi: Sửa thêm / bỏ một dòng
  CoThayDoi --> Trong: Gửi đề nghị thành công
  CoThayDoi --> Trong: Huỷ mọi thay đổi
  CoThayDoi --> Trong: Bỏ dòng cuối cùng
  Trong --> CoThayDoi: Mở lại đề nghị Bị trả lại
  CoThayDoi --> CoThayDoi: Mở lại đề nghị Bị trả lại (gộp vào giỏ, Quy tắc 15)
  CoThayDoi --> CoThayDoi: Gửi không thành (kiểm ngoài từ chối, không phản hồi, không ghi được)
```
(Trong = Trống; CoThayDoi = Có thay đổi.)

- Nhánh chính: sửa ở 2–3 thẻ trên nhiều tab → Xem lại → Gửi đề nghị → duyệt.
- Nhánh lỗi: thêm vào giỏ một giá trị sai định dạng → ô báo lỗi, không vào giỏ. Lúc gửi, ECMP báo mã không có hoặc deeplink trùng → hộp gửi chỉ ra dòng lỗi, không tạo đề nghị, giỏ giữ nguyên.
- Trường hợp biên: một đề nghị khác được duyệt sau khi thêm vào giỏ, làm giá trị đang hiệu lực đổi → hộp gửi đánh dấu dòng đó (Quy tắc 6).

### B5. Product Scope

| # | Tính năng | MoSCoW | Persona | Kịch bản |
|---|---|---|---|---|
| 1 | Trang tenant 4 tab theo bảng B6.3 Quy tắc 1; tab Khởi chạy & kết nối gom nhóm cùng tên với trang Tạo tenant; tab Khởi chạy & kết nối và Trải nghiệm khách có mục lục dính bên trái | Must | Mọi vai trò | B10.1 |
| 2 | Đầu trang: breadcrumb, tiêu đề là tên app, dòng phụ mã · trạng thái · Kiểu danh tính, chip điều kiện, nút Ngưng sử dụng (không tắt khi đã có đề nghị Ngưng sử dụng chờ duyệt; bấm thì hiện thông báo nổi — quyết định 26) | Must | Mọi vai trò | B10.1, B10.4, B10.4.10 |
| 3 | Giỏ thay đổi chung: Sửa ở mọi thẻ thêm vào giỏ; thẻ hiện giá trị mới kèm nhãn "Chưa gửi"; thanh giỏ ở đầu nội dung mọi tab | Must | Cấu hình hệ thống | B10.2 |
| 4 | Hộp gửi giỏ: nhóm theo thẻ, bảng cột Trường · Hiện tại · Mới · Bỏ (quyết định 19), lý do; gửi ra 1 đề nghị cấu hình | Must | Cấu hình hệ thống | B10.3 |
| 5 | Giỏ lưu theo người dùng và tenant, còn nguyên khi rời trang hoặc đăng nhập lại | Must | Cấu hình hệ thống | B10.2.5 |
| 6 | Đề nghị Bị trả lại: "Mở lại để sửa" nạp nội dung vào giỏ của người gửi; gửi lại cập nhật chính đề nghị đó | Must | Cấu hình hệ thống | B10.3.5 |
| 7 | Tổng quan theo trạng thái tenant (B6.3 Quy tắc 8) | Must | Mọi vai trò | B10.4 |
| 8 | Chip điều kiện ở đầu trang thay băng điều kiện; bấm về checklist ở Tổng quan | Must | Mọi vai trò | B10.4 |
| 9 | Khối "Đề nghị đang mở" ở Tổng quan; dòng gọn "Có đề nghị đang chờ duyệt · Xem" ở các tab khác | Must | Mọi vai trò | B10.4.4 |
| 10 | Kiểu danh tính: xem ở Tổng quan, sửa ở Khởi chạy & kết nối (qua giỏ); đổi kiểu thì nhóm Hộp IDRS ẩn/hiện và danh sách điều kiện đổi | Must | Cấu hình hệ thống | B10.2.6 |
| 11 | URL tab cũ chuyển hướng tới tab và mục mới | Must | Mọi vai trò | B10.1.3–B10.1.3e |
| 12 | Cảnh báo khi rời trang mà giỏ còn thay đổi (nhắc là giỏ vẫn được giữ) | Should | Cấu hình hệ thống | B10.2.5b |
| 13 | Nhật ký thay đổi: loại sự kiện thành cột riêng; đếm đúng số trường đổi (P-11) | Should | Mọi vai trò | B10.5 |
| 14 | Liên kết sâu tới từng mục: `?tab=…&muc=…`, dùng cho checklist và chip | Should | Mọi vai trò | B10.4.2 |
| 16 | Trạng thái nhóm (Còn thiếu N · Đang chờ duyệt · Đủ) ở mục lục và tiêu đề nhóm tab Khởi chạy & kết nối khi tenant Mới tạo (Quy tắc 13) | Should | Cấu hình hệ thống | B10.4.7, B10.4.8 |
| 17 | Tooltip mô tả ở tiêu đề nhóm (Quy tắc 13) | Should | Mọi vai trò | B10.1.5 |
| 18 | Nút "Sửa" ở dòng lỗi của hộp gửi giỏ (Quy tắc 4) | Should | Cấu hình hệ thống | B10.3.10 |
| 15 | Người khác mở trang thấy "Anh Nam có N thay đổi chưa gửi" | Could | Cấu hình hệ thống | — (B15) |
| 19 | Hộp chi tiết / duyệt đề nghị theo khung chung PRD-C Quy tắc 5; thao tác theo bảng thẻ loại PRD-C Quy tắc 1; Phê duyệt Ngưng sử dụng qua hộp xác nhận Rủi ro cao (Quy tắc 14) | Must | Người duyệt | B10.3.8, B10.3.12 |
| 20 | Chấm điểm IDRS trong đề nghị cấu hình: kiểm X1 khi sửa, khối Chấm điểm IDRS trong hộp gửi và hộp chi tiết, phiên bản tạo khi Phê duyệt, bảng Các phiên bản (Quy tắc 16) | Must | Cấu hình hệ thống, người duyệt | B10.6 |
| 21 | Thẻ "Tham số đặt riêng" ở Tổng quan: thông số app đặt riêng, giá trị chung để so, đường dẫn tới nơi sửa và trang thông số chung (Quy tắc 18) | Should | Mọi vai trò xem | B10.4.19–B10.4.23 |
| 22 | Nút "Kiểm tra mã" ở hộp sửa thẻ ECMP: tra ECMP, tự điền 4 trường, điền xong chỉ đọc; thay đổi vào giỏ như các thẻ khác (Quy tắc 19) | Should | Cấu hình hệ thống | B10.7 |

**Ngoài phạm vi**

| Hạng mục | Nhãn | Lý do |
|---|---|---|
| Chỉ số vận hành trên Tổng quan (số liên kết, lượt đăng nhập, lỗi SSO) | `[rejected]` cho milestone này | Chưa có nguồn số liệu; đưa vào Backlog |
| Làm lại trình soạn form thu thập và tham số chấm điểm IDRS | `[rejected]` | Chỉ đổi vị trí, giữ nguyên chức năng |
| Nhóm "Màn đăng nhập" (Hỏi thêm thông tin, Banner mời OneID, Nút VNeID, Đăng nhập bằng SĐT) | `[rejected]` cho milestone này | Tạm ẩn; tab Trải nghiệm khách chừa một mục trống, không hiện cho người dùng |
| Nội dung Mini App nằm trong trang tenant | `[scheduled luồng c]` | Thuộc luồng Quản lý tenant & nội dung Mini App |
| Trang Tạo tenant, checklist, đề nghị gộp Cấu hình khởi chạy | `[scheduled PRD-A]` | Đã có ở gói PRD-A |

Đề xuất đưa vào Product Backlog:
- Khối chỉ số vận hành trên Tổng quan, khi đã có nguồn số liệu.
- So sánh cấu hình hai tenant.

### B6. Assumptions & Constraints

**B6.1 Giả định**

> Assumption: Một đề nghị cấu hình chứa được trường của mọi khu vực (thông tin app, khởi chạy, kết nối, IDRS, đăng nhập, Nhận liên kết). / Validate: tech lead ở công ty. / Change trigger: không được thì chia giỏ theo tab (phương án E3) và nới luật 1 đề nghị mở.

> Assumption: Người vận hành thường sửa nhiều thẻ trong một lần (lúc onboard, lúc đối tác đổi hạ tầng). / Validate: đếm trên Nhật ký thay đổi số dòng cùng người, cùng ngày, khác tab. / Change trigger: nếu đa số chỉ sửa một thẻ, cân nhắc thêm nút "Gửi ngay" cho giỏ chỉ có 1 dòng.

> Assumption: Liên kết tới URL tab cũ (`?tab=login`, `?tab=idrs`, `?tab=tech`, `?tab=form`) đang có trong tài liệu và ticket. / Validate: tìm trong Confluence, Jira ở công ty. / Change trigger: không có thì bỏ Must 11.

**B6.2 Ràng buộc**

| Loại | Nội dung | Nguồn |
|---|---|---|
| Nguyên tắc | Mọi thay đổi cấu hình tenant qua duyệt hai người; người gửi không tự duyệt | BR-014 [ĐỐI CHIẾU] |
| Nguyên tắc | Mỗi tenant tối đa 1 đề nghị cấu hình hoặc Kích hoạt đang mở (Chờ duyệt hoặc Bị trả lại); Ngưng sử dụng là ngoại lệ | Gói PRD-A, Quy tắc 9 (27/11/2026) |
| Nguyên tắc | Lý do cho Trả lại, Từ chối, Rút: 10–1000 ký tự, có bộ đếm | Gói PRD-A (27/11/2026), giải P-17 |
| Nền tảng | Khoá HMAC, chứng chỉ mTLS do DevOps đặt; portal chỉ hiện trạng thái | Tài liệu onboarding 26/11 |
| Thứ tự làm | Sau PRD-A; dùng lại component checklist và khối "Đề nghị đang mở" | Quyết định 27/11 |

**B6.3 Quy tắc nghiệp vụ**

**Quy tắc 1 — Bốn tab và nội dung**

| Tab | Mục (theo thứ tự) | Sửa thế nào | Hiện nay ở đâu (UD) |
|---|---|---|---|
| Tổng quan | Thông tin ứng dụng (avatar, mã, tên, mô tả) · Kiểu danh tính (chỉ xem) · Checklist hoặc Tình trạng (Quy tắc 8) · Tham số đặt riêng (chỉ xem, Quy tắc 18) · Đề nghị đang mở · 5 thay đổi gần nhất (khi Hoạt động) | Thông tin ứng dụng qua giỏ | UD-06, UD-07, UD-08 |
| Khởi chạy & kết nối | Theo nhóm, đúng tên và thứ tự section của trang Tạo tenant (quyết định 13): **Kiểu danh tính** · **Khởi chạy Mini App** (địa chỉ, mô tả ngắn) · **Kết nối kỹ thuật**: Deeplink (iOS, Android), Host Backend (mã host, JWKS, Kiểm tra JWKS), ECMP (5 mã) · **Liên kết & IDRS**: Hộp IDRS (địa chỉ, khoá công khai; HMAC, mTLS chỉ xem; **cả nhóm ẩn khi Dùng danh tính OneID**) · **Tích hợp khác**: Client OIDC, Application trên AuthOM (liên kết), Thông tin tích hợp OneID (chỉ xem) | Qua giỏ; Đăng ký client OIDC giữ hành vi hiện có [ĐỐI CHIẾU] | UD-06, UD-10, UD-12, UD-13, UD-15 |
| Trải nghiệm khách | Đăng nhập qua OneID (công tắc, địa chỉ nhận đăng xuất, token và phiên) · Nhận liên kết · Xác minh khi thiết lập OneID · Tham số chấm điểm IDRS · Thu thập thông tin · (mục trống chừa cho nhóm "Màn đăng nhập", không hiện) | Qua giỏ (Quy tắc 7) | UD-09, UD-11, UD-13, UD-14, UD-16 |
| Nhật ký thay đổi | Như hiện nay; Should: Quy tắc 11 | — | UD-17 |

- Nguồn gốc: phương án T1, anh Hải chốt 27/11/2026.
- Kịch bản: B10.1.

**Quy tắc 2 — Giỏ thay đổi**
- Phát biểu:
  - Mỗi người dùng có **một giỏ cho mỗi tenant**. Bấm Sửa ở một thẻ mở hộp sửa của thẻ đó. Bấm "Thêm vào thay đổi" thì giá trị mới vào giỏ, chưa gửi gì.
  - Thẻ có thay đổi trong giỏ hiện **giá trị mới** kèm nhãn "Chưa gửi", và giá trị đang hiệu lực ở dòng phụ.
  - Khi giỏ có ít nhất một dòng, **thanh giỏ** hiện ở đầu nội dung mọi tab: "N thay đổi chưa gửi" · Xem lại · Gửi đề nghị · Huỷ mọi thay đổi.
  - Kiểm định dạng chạy ngay lúc thêm vào giỏ. Giá trị sai thì không vào giỏ, ô báo lỗi.
- Nguồn gốc: phương án E1, anh Hải chốt 27/11/2026.
- Kịch bản: B10.2.1–B10.2.4.

**Quy tắc 3 — Giỏ và đề nghị đang mở**
- Phát biểu: tenant đang có đề nghị cấu hình hoặc Kích hoạt mở thì:
  - Người dùng **vẫn sửa và thêm vào giỏ được**. Thanh giỏ ghi thêm câu B11.10 cùng liên kết tới đề nghị đang mở.
  - **Chỉ nút Gửi đề nghị bị chặn** cho tới khi đề nghị đang mở được xử lý (duyệt, từ chối, rút, huỷ, hết hạn).
  - Đề nghị đang mở được duyệt và làm đổi giá trị đang hiệu lực của một dòng trong giỏ thì áp Quy tắc 6.
- Hai người cùng có giỏ cho một tenant: người gửi trước tạo đề nghị. Người sau giữ giỏ, nút Gửi bị chặn tới khi đề nghị kia được xử lý.
- **Ngoại lệ gửi lại:** giỏ đang **gắn với đề nghị Bị trả lại** của chính người dùng thì nút Gửi không bị chặn; bấm Gửi là gửi lại chính đề nghị đó (PRD-A Quy tắc 9: gửi lại không phải đề nghị mới).
  - Giỏ được gắn khi người gửi bấm "Mở lại để sửa" (kể cả gộp vào giỏ đang có dòng, Quy tắc 15). Thanh giỏ ghi thêm "Đang sửa đề nghị bị trả lại · Xem" (B11.36).
  - Giỏ được gỡ khi: gửi lại thành công; người dùng bấm "Huỷ mọi thay đổi"; đề nghị Bị trả lại được Rút, huỷ hoặc hết hạn. Gỡ rồi thì nút Gửi theo luật chung (bị chặn nếu tenant còn đề nghị mở).
  - Không bấm "Mở lại để sửa" mà tự sửa các thẻ: giỏ không gắn; nút Gửi bị chặn vì đề nghị Bị trả lại vẫn mở; câu B11.10.
- Nguồn gốc: gói PRD-A Quy tắc 9; anh Hải chốt cho thêm vào giỏ ngày 27/11/2026.
- Kịch bản: B10.3.6, B10.3.7, B10.3.5b, B10.3.21, B10.3.22.

**Quy tắc 4 — Gửi giỏ**
- Phát biểu:
  - Hộp gửi liệt kê thay đổi theo nhóm thẻ, dạng bảng cột Trường · Hiện tại · Mới · (Bỏ) (quyết định 19). Dòng lỗi: câu lỗi và nút "Sửa" nằm dưới giá trị ở cột Mới. Dòng theo Quy tắc 6: cột Hiện tại ghi giá trị đang hiệu lực, dòng phụ "Lúc thêm vào thay đổi: <giá trị>". Có ô Lý do: bắt buộc, tối đa 300 ký tự, có bộ đếm (anh Hải chốt 27/11/2026, giữ như hiện nay).
  - Bấm Gửi đề nghị thì:
    - Hệ thống kiểm ngoài: mã ECMP có trên ECMP; deeplink không trùng giá trị đang hiệu lực của tenant khác; địa chỉ JWKS đọc được (Host Backend).
    - Hợp lệ thì tạo **một** đề nghị cấu hình, người gửi là người dùng, rồi làm trống giỏ.
  - Kiểm ngoài báo "không hợp lệ" thì không tạo đề nghị. Hộp chỉ ra dòng lỗi, giỏ giữ nguyên. Dòng lỗi có nút "Sửa": đóng hộp gửi, mở tab và thẻ chứa trường đó, hộp sửa hiện giá trị trong giỏ, ô lỗi được đánh dấu kèm câu lỗi (quyết định 16).
- Ngoại lệ:
  - ECMP không phản hồi: không tạo đề nghị, giỏ giữ nguyên, hiện câu B11.6. Host Backend (JWKS) không phản hồi: như vậy, câu B11.6b. Hành vi này khác lúc tạo tenant ở PRD-A, vì ở đây không có gì phải tạo trước.
  - JWKS trả lời không hợp lệ: hành vi tạm như kiểm ngoài báo "không hợp lệ" (không tạo đề nghị, dòng JWKS báo câu B11.33, giỏ giữ nguyên), giống PRD-A Quy tắc 3 `[ĐỐI CHIẾU]`.
- **Kiểm lại lúc Phê duyệt (luật không trùng deeplink):** người duyệt bấm Phê duyệt đề nghị cấu hình có deeplink mà deeplink đó đã thuộc tenant khác (đề nghị của tenant kia được duyệt trước): không áp; đề nghị chuyển **Bị từ chối**, người thực hiện "Hệ thống", lý do hệ thống ghi "Deeplink <giá trị> đã thuộc tenant khác."; người duyệt thấy câu B11.34 trong hộp; người gửi thấy câu B11.35 ở khối Đề nghị đang mở; giỏ của người gửi không đổi. Jarvis quyết theo uỷ quyền POC 03/12 (cùng mẫu PRD-A Quy tắc 8), `[ĐỐI CHIẾU]` hành vi hiện có (C1).
- Nguồn gốc: em đề xuất, theo cách kiểm của PRD-A.
- Kịch bản: B10.3.1–B10.3.3, B10.3.17–B10.3.20.

**Quy tắc 5 — Giỏ được lưu**
- Phát biểu:
  - Giỏ lưu phía server theo người dùng và tenant. Giỏ còn nguyên khi rời trang, đóng trình duyệt hoặc đăng nhập lại.
  - Giỏ chỉ trống khi gửi thành công, khi người dùng bấm "Huỷ mọi thay đổi", hoặc khi bỏ dòng cuối cùng.
  - Lưu giỏ lỗi: dòng vừa sửa không vào giỏ, hộp sửa báo câu B11.7, giá trị người dùng vừa nhập còn trong hộp.
  - Thời hạn giữ giỏ: [CHƯA CÓ] (B15.3 câu 4).
- Nguồn gốc: em đề xuất.
- Kịch bản: B10.2.5, B10.2.8.

**Quy tắc 6 — Giá trị hiện tại đổi sau khi thêm vào giỏ**
- Phát biểu: nếu một đề nghị khác được duyệt sau khi người dùng thêm trường X vào giỏ, làm giá trị đang hiệu lực của X đổi, thì:
  - Hộp gửi đánh dấu dòng X bằng câu B11.8 và hiện cả ba giá trị: lúc thêm vào giỏ, đang hiệu lực, mới.
  - Người dùng phải bấm "Giữ giá trị mới" hoặc "Bỏ" cho dòng đó trước khi gửi.
- Nguồn gốc: em đề xuất.
- Kịch bản: B10.3.4.

**Quy tắc 7 — Mục đi qua giỏ**
- Phát biểu (theo lựa chọn của anh Hải 27/11/2026):
  - **Mọi thay đổi cấu hình trên trang tenant đi qua giỏ**, kể cả tham số chấm điểm IDRS và form thu thập thông tin.
  - Kích hoạt và Ngưng sử dụng vẫn là đề nghị riêng, theo PRD-A. Nội dung Mini App ngoài phạm vi trang này.
- Hệ quả (đã chấp nhận):
  - Đảo quyết định 13 của PRD-A: chấm điểm IDRS trở thành đề nghị cấu hình, tính vào luật 1 đề nghị mở.
  - Một đề nghị có dòng chấm điểm IDRS mang huy hiệu "Rủi ro cao" cho cả đề nghị (VC-05).
- Nguồn gốc: anh Hải chốt 27/11/2026 sau khi xem nguyên mẫu màn B8; PRD-A quyết định 20.
- Kịch bản: B10.2.7.

**Quy tắc 8 — Tổng quan theo trạng thái tenant**

| Trạng thái · Kiểu | Khối "Việc tiếp theo / Tình trạng" | Khối khác |
|---|---|---|
| Mới tạo | Checklist chặng 1 (của PRD-A) + nút Kích hoạt (cần lý do) | Thông tin ứng dụng, Kiểu danh tính, Đề nghị đang mở |
| Hoạt động · Liên kết tài khoản | Checklist chặng 2 "Đủ để nhận liên kết" + dòng tóm tắt Mức sẵn sàng đăng nhập | Như trên + 5 thay đổi gần nhất (liên kết "Xem tất cả" tới Nhật ký) |
| Hoạt động · Dùng danh tính OneID | Câu "Tenant đã sẵn sàng." + dòng tóm tắt Mức sẵn sàng đăng nhập | Như trên |
| Ngưng sử dụng | Băng "Ngưng sử dụng từ <ngày giờ>", lý do, người duyệt; nút "Kích hoạt lại" ở đầu trang (quyết định 28) | Thông tin ứng dụng, 5 thay đổi gần nhất; các nút Sửa hiện như tenant Hoạt động (quyết định 29) |


- Dòng tóm tắt Mức sẵn sàng đăng nhập: "Đăng nhập qua OneID: Sẵn sàng" hoặc "Đăng nhập qua OneID: còn N việc · Xem" (mở tab Trải nghiệm khách, mục Đăng nhập qua OneID, nơi giữ danh sách chi tiết). Chỉ hiện khi tenant Hoạt động (anh Hải chốt 27/11/2026).

- Tenant Ngưng sử dụng: sửa và gửi đề nghị cấu hình như tenant Hoạt động (luật 1 đề nghị mở vẫn áp); thay đổi có hiệu lực khi được duyệt, tenant vẫn Ngưng sử dụng tới khi Kích hoạt lại. Giỏ chưa gửi từ trước khi ngưng vẫn gửi được (quyết định 29; thay hành vi tạm chặn gửi và câu B11.37).
- Nguồn gốc: anh Hải chốt hướng "gọn, không chỉ số" ngày 27/11/2026; nội dung từng ô là em đề xuất.
- Kịch bản: B10.4, B10.4.11, B10.4.12.

**Quy tắc 9 — Chip điều kiện ở đầu trang**

| Tình huống | Chip |
|---|---|
| Mới tạo, còn thiếu, không có điều kiện chờ duyệt | "Còn thiếu N điều kiện để kích hoạt · Xem" |
| Mới tạo, còn thiếu và có điều kiện chờ duyệt | "Còn thiếu N · Đang chờ duyệt M · Xem" |
| Mới tạo, không còn thiếu, có điều kiện chờ duyệt | "Đang chờ duyệt M điều kiện · Xem" |
| Mới tạo, đủ | "Đủ điều kiện kích hoạt · Kích hoạt" (mở hộp Kích hoạt) |
| Hoạt động · Liên kết tài khoản, chặng 2 chưa đủ | "Chưa nhận liên kết được: còn thiếu N điều kiện · Xem"; có điều kiện chờ duyệt thì thêm " · đang chờ duyệt M" trước "Xem" |
| Hoạt động · Liên kết tài khoản, chặng 2 không còn thiếu, có điều kiện chờ duyệt | "Chưa nhận liên kết được: đang chờ duyệt M điều kiện · Xem" (chip vàng; câu nguyên mẫu đặt, chờ rà câu chữ) |
| Hoạt động, đủ hết | Không có chip |
| Ngưng sử dụng | Không có chip (trạng thái đã hiện ở dòng phụ) |

- Chip hiện ở mọi tab. "Xem" mở tab Tổng quan và cuộn tới checklist.
- N là số điều kiện Thiếu hoặc Sai định dạng; M là số điều kiện Đang chờ duyệt (quyết định 17). N bằng tổng "Còn thiếu" các nhóm ở tab Khởi chạy & kết nối (Quy tắc 13).
- "Đang chờ duyệt" không tính là Đạt (theo PRD-A).
- Nguồn gốc: anh Hải chốt 27/11/2026.
- Kịch bản: B10.4.1, B10.4.2, B10.4.9, B10.4.12–B10.4.14.

**Quy tắc 10 — URL tab**
- Phát biểu:
  - Tab mới dùng `?tab=overview | launch | experience | history`.
  - URL cũ chuyển hướng như sau:

    | URL cũ | Tới |
    |---|---|
    | `?tab=login` | `experience`, mục Đăng nhập qua OneID |
    | `?tab=idrs` | `launch`, mục Hộp IDRS |
    | `?tab=tech` | `launch`, mục Host Backend |
    | `?tab=form` | `experience`, mục Thu thập thông tin |
- Ngoại lệ: kiểu "Dùng danh tính OneID" không có mục Hộp IDRS. `?tab=idrs` mở `launch` ở đầu tab.
- Nguồn gốc: em đề xuất.
- Kịch bản: B10.1.3–B10.1.3e.

**Quy tắc 11 — Nhật ký thay đổi (Should)**
- Phát biểu:
  - Mỗi dòng có cột "Sự kiện" riêng: Tạo tenant, Gửi đề nghị, Rút, Trả lại, Phê duyệt, Từ chối, Huỷ (quyết định 27), Hết hạn (thêm 03/12, khớp PRD-A B10.3.14 và PRD-C B11.29; người thực hiện "Hệ thống"). "Gửi lại" còn là câu hỏi mở (A5).
  - "N tham số" đếm đúng số trường đổi trong dòng.
- Nguồn gốc: giải P-11.
- Kịch bản: B10.5.

**Quy tắc 12 — Giỏ có đổi Kiểu danh tính sang "Dùng danh tính OneID"**
- Phát biểu: giỏ có dòng đổi Kiểu danh tính sang "Dùng danh tính OneID" mà còn dòng thuộc mục Hộp IDRS hoặc Nhận liên kết, thì hộp gửi đánh dấu các dòng đó bằng câu B11.13 và **tự bỏ chúng khỏi đề nghị** khi gửi. Người dùng thấy rõ dòng nào bị bỏ trước khi bấm Gửi.
- Nguồn gốc: em đề xuất (ca biên phát hiện khi rà soát 27/11/2026).
- Kịch bản: B10.3.9.

**Quy tắc 13 — Nhóm, trạng thái nhóm và tooltip ở tab Khởi chạy & kết nối**
- Phát biểu:
  - Mục lục bên trái liệt kê 5 nhóm theo Quy tắc 1. Bấm nhóm thì cuộn tới nhóm đó. Nhóm Liên kết & IDRS không có khi tenant kiểu "Dùng danh tính OneID".
  - **Trạng thái nhóm** chỉ hiện khi tenant **Mới tạo**, ở mục lục và ở tiêu đề nhóm trong nội dung, có biểu tượng kèm chữ:
    - "Còn thiếu N": nhóm có điều kiện kích hoạt ở trạng thái Thiếu hoặc Sai định dạng (N là số điều kiện đó).
    - "Đang chờ duyệt": không còn điều kiện Thiếu, nhưng có điều kiện đang nằm trong đề nghị chờ duyệt.
    - "Đủ": mọi điều kiện của nhóm đã Đạt.
    - Còn thiếu đứng trên Đang chờ duyệt. Giá trị mới chỉ nằm trong giỏ không tính là Đạt; mục đó vẫn có chấm "Chưa gửi" như hiện nay.
    - Nhóm Kiểu danh tính và Tích hợp khác không có trạng thái (không chứa điều kiện kích hoạt).
  - Điều kiện thuộc nhóm: Khởi chạy Mini App (địa chỉ Mini App) · Kết nối kỹ thuật (deeplink, JWKS Host Backend, chính sách tích hợp, mã touchpoint ECMP, mã điều khoản ECMP khi Liên kết tài khoản) · Liên kết & IDRS (khoá công khai hộp IDRS). Tổng các nhóm bằng số điều kiện của checklist chặng 1 (PRD-A Quy tắc 4).
  - **Tooltip:** rê chuột hoặc Tab tới tiêu đề nhóm (ở mục lục và trong nội dung) thì hiện câu B11.16 của nhóm. Gắn bằng `aria-describedby`.
- Nguồn gốc: anh Hải chốt 30/11/2026 (quyết định 13–15).
- Kịch bản: B10.1.2, B10.1.5, B10.4.7, B10.4.8.

**Quy tắc 14 — Hộp đề nghị và thao tác duyệt (theo PRD-C)**
- Phát biểu:
  - Nút Xem ở khối "Đề nghị đang mở", ở dòng gọn "Có đề nghị đang chờ duyệt · Xem" và ở hàng chờ đều mở hộp khung chung PRD-C Quy tắc 5. Phần "Thay đổi" là bảng Trường · Hiện tại · Mới (quyết định 19, 21). Đề nghị có dòng chấm điểm IDRS mang huy hiệu "Rủi ro cao" (Quy tắc 7).
  - Thao tác người duyệt theo bảng thẻ loại PRD-C Quy tắc 1: Đề nghị cấu hình có Phê duyệt · Trả lại · Từ chối; Kích hoạt, Ngưng sử dụng có Phê duyệt · Từ chối (quyết định 23).
  - Đề nghị Rủi ro cao (Ngưng sử dụng; đề nghị cấu hình có dòng chấm điểm IDRS): bấm Phê duyệt mở hộp xác nhận PRD-C Quy tắc 7. Nút Phê duyệt Ngưng sử dụng đỏ đặc ở cả hai hộp (quyết định 24).
  - Câu sau quyết định: Phê duyệt dùng PRD-C B11.9; Từ chối, Trả lại, Rút dùng PRD-C B11.19 (quyết định 25).
  - Nút Ngưng sử dụng, nút Kích hoạt bị chặn theo PRD-A Quy tắc 9 (quyết định 26).
- Nguồn gốc: gom luật X8, X9; PRD-C quyết định 8, 15; PRD-E1 quyết định 10, 11.
- Kịch bản: B10.3.8, B10.3.12, B10.4.10.

**Quy tắc 15 — Gửi giỏ không ghi được, bấm trùng, mở lại khi giỏ đã có dòng**
- Phát biểu:
  - Bấm Gửi đề nghị mà không ghi được (mất kết nối, backend lỗi): không tạo đề nghị, giỏ giữ nguyên, hộp gửi giữ lý do đã nhập; câu B11.30. Hết phiên đăng nhập: câu B11.31; giỏ đã lưu phía server nên còn nguyên sau khi đăng nhập lại (Quy tắc 5).
  - Sau khi bấm Gửi đề nghị, nút tắt tới khi có kết quả. Bấm nhiều lần chỉ tạo một đề nghị.
  - "Mở lại để sửa" khi giỏ của người gửi đã có dòng cho tenant đó: hiện hộp hỏi B11.32. Bấm "Gộp vào danh sách" thì nội dung đề nghị vào giỏ; trường có ở cả hai thì giữ giá trị đang có trong giỏ và đánh dấu dòng đó để người gửi soát. Bấm "Quay lại" thì không đổi gì.
  - Quyết định của người duyệt không ghi được: theo PRD-C Quy tắc 9b.
- Nguồn gốc: Vision đề xuất sau chấm Happy Hogan PRD-C 03/12 (loại lỗi "thiếu ca lỗi và câu chữ", "thiếu cơ chế chặn"); không đổi quyết định của anh.
- Kịch bản: B10.3.13–B10.3.16.

**Quy tắc 16 — Chấm điểm IDRS trong đề nghị cấu hình (đóng X1)**
- Phát biểu:
  - **Hộp sửa** mục Tham số chấm điểm IDRS (tab Trải nghiệm khách) giữ trình sửa hiện có: 4 nhóm (Email, Họ tên, Ngày sinh, Ngưỡng), 11 tham số, "Điền bộ mặc định", khôi phục.
  - **Kiểm X1** chạy ngay khi sửa và khi bấm "Thêm vào thay đổi": Ngưỡng X phải lớn hơn 100 × p lớn nhất trong bộ tham số mới. Đạt: dòng xanh B11.38. Không đạt: dòng đỏ B11.39, bộ tham số **không vào giỏ** (cùng luật "giá trị sai thì không vào giỏ", Quy tắc 2). Công thức X1 theo câu đang thấy trên QC 27/11 (VC-05) `[ĐỐI CHIẾU]` US-080.
  - **Trong giỏ và bảng Thay đổi:** chấm điểm là một nhóm "Tham số chấm điểm IDRS"; chỉ tham số đổi có dòng Trường · Hiện tại · Mới (S9).
  - **Khối đặc thù "Chấm điểm IDRS"** (khai ở thẻ Đề nghị cấu hình, PRD-C Quy tắc 1) hiện trong hộp gửi và hộp chi tiết khi đề nghị có ít nhất một dòng chấm điểm, ngay dưới bảng Thay đổi:
    1. Dòng kiểm X1 trên bộ tham số đề nghị (B11.38).
    2. Bảng đủ 11 tham số, cột: Tham số (mã và tên) · "Phiên bản N (lúc gửi)" · "Giá trị đề nghị". Dòng đổi đưa lên đầu, tô nền.
    3. Câu tác động PRD-C B11.8 (chấm điểm IDRS).
  - **Phiên bản:** Phê duyệt đề nghị có dòng chấm điểm tạo **Phiên bản N+1**, trạng thái "Đang hiệu lực"; phiên bản trước chuyển "Đã thay". Đề nghị Bị từ chối, Đã rút, Đã huỷ, Đã hết hạn không tạo phiên bản.
  - **Bảng "Các phiên bản"** (cuối mục Tham số chấm điểm IDRS). Hiện có trên QC: Phiên bản · Thay đổi · Người duyệt · Trạng thái ("Đang hiệu lực"); Phiên bản 1 "Bộ mặc định", người duyệt "Hệ thống". **Vision đề xuất thêm, chưa có trên QC, chờ anh xác nhận:** cột Người gửi, cột "Có hiệu lực lúc", nút "Xem đề nghị" (mở hộp đề nghị đã duyệt), trạng thái "Đã thay" cho phiên bản cũ; cột Thay đổi ghi "N tham số: <tên> cũ → mới". Lý do: tra ngược phiên bản về đề nghị khi đối soát IDRS.
  - Đối soát IDRS (ngoài hai section) giữ cột "Phiên bản tham số"; số phiên bản trùng bảng trên.
  - Không kiểm X1 lại lúc Phê duyệt: luật 1 đề nghị mở (PRD-A Quy tắc 9) không cho phiên bản đổi khi đề nghị đang chờ.
- Nguồn gốc: hiện trạng VC-05, UD-14 (QC 27/11); PRD-A quyết định 20; ảnh hưởng chéo X1 (TRANG-THAI mục 7). Vision viết theo phiếu Jarvis 03 (việc 2). Giữ hành vi hiện có, chỉ đổi nơi chứa; riêng các cột thêm của bảng Các phiên bản là đề xuất của Vision, chờ anh xác nhận.
- Kịch bản: B10.6.1–B10.6.7.

**Quy tắc 17 — Client OIDC và Application trên AuthOM (UD-10)**
- Phát biểu:
  - Tab Khởi chạy & kết nối, nhóm Tích hợp khác có hai thẻ. Thẻ **Client OIDC**: Client ID, Sector identifier; chưa có thì ghi "Chưa đăng ký" và nút "Đăng ký". Thẻ **Application trên AuthOM**: trạng thái, liên kết "Quản lý ở Đăng nhập AuthOM"; chỉ xem.
  - **Đăng ký client** (hành vi tạm, `[ĐỐI CHIẾU]` C1 dòng 4): bấm "Đăng ký" thì thêm dòng "Client OIDC · Chưa đăng ký · Đăng ký mới" vào danh sách thay đổi chưa gửi; gửi theo luật giỏ (Quy tắc 2–4, 15); Phê duyệt thì hệ thống cấp Client ID và hiện trên thẻ. Từ chối, Rút: thẻ giữ "Chưa đăng ký".
  - **Cấp Client ID không thành** lúc Phê duyệt (hành vi tạm, `[ĐỐI CHIẾU]` C1 dòng 4): không áp đề nghị, kể cả các dòng khác; đề nghị giữ Chờ duyệt; người duyệt thấy câu B11.43 trong hộp và Phê duyệt lại được; người gửi không bị đổi gì.
  - Dòng Đăng ký đã có trong danh sách thay đổi chưa gửi hoặc trong đề nghị đang mở: nút "Đăng ký" tắt.
  - Căn cứ tạm: QC 27/11 có nút "Đăng ký" trên thẻ và inventory ghi "Duyệt 2 người: Có" (UD-10). Chưa biết hiện nay bấm Đăng ký có tạo đề nghị không.
  - Vai trò: mọi vai trò xem; Cấu hình hệ thống bấm Đăng ký.
- Nguồn gốc: hiện trạng UD-10 (QC 27/11); Vision viết theo phiếu Jarvis 13 (lời anh 03/12 17:48: "ok rồi. tiếp tục đi. anh muốn em hoàn thành hết các tính năng để anh check thực tế"); Đăng ký qua đề nghị và nhánh cấp không thành là hành vi tạm, chờ đối chiếu.
- Kịch bản: B10.6.8–B10.6.11.

**Quy tắc 18 — Thẻ "Tham số đặt riêng" ở Tổng quan**
- Phát biểu:
  - Tab Tổng quan, cột trái, ngay dưới thẻ Kiểu danh tính có thẻ **"Tham số đặt riêng"**. Thẻ hiện với mọi vai trò và mọi trạng thái tenant. Thẻ chỉ để xem, không có nút Sửa và không thêm vào giỏ.
  - **Đặt riêng** nghĩa là giá trị của app khác giá trị chung đang hiệu lực. Thẻ gom từ hai trang thông số chung:
    - Đăng nhập & phiên: "Hạn access token khi OneID tự cấp" và "Hạn lượt đăng nhập chờ "Bổ sung thông tin"". Giá trị của app chính là ô "Hạn access token" và "Hạn lượt chờ "Bổ sung thông tin"" ở tab Trải nghiệm khách, mục Đăng nhập qua OneID (UD-09).
    - Thông số hệ thống: thông số có app đặt riêng, ví dụ Mã bảo mật OTP · Hiệu lực mã. Nơi sửa giá trị riêng của các thông số này `[CHƯA CÓ]` (PRD-G lát 2 quyết định 2), nên thẻ chỉ có đường dẫn tới trang thông số chung.
  - Đầu thẻ: tiêu đề "Tham số đặt riêng" và số "N giá trị riêng" (B11.45). Bảng gồm cột **Thông số** (tên thông số đúng như ở trang thông số chung, dòng phụ là trang và nhóm, ví dụ "Thông số hệ thống · Mã bảo mật OTP"), **Giá trị đặt riêng** và **Giá trị chung**. Mỗi dòng có đường dẫn tới trang thông số chung, mở đúng nhóm hoặc tab và đánh dấu dòng thông số đó. Hai dòng thuộc Trải nghiệm khách có thêm "Sửa ở Trải nghiệm khách"; đường dẫn này chỉ hiện với Cấu hình hệ thống và mở tab Trải nghiệm khách, mục Đăng nhập qua OneID.
  - App không đặt riêng thông số nào: thẻ ghi B11.46, không có bảng.
  - **Một nguồn dữ liệu:** thẻ, ô token ở Trải nghiệm khách và cột "Ứng dụng đặt riêng" ở hai trang thông số chung đọc cùng một giá trị riêng của app.
    - Đề nghị cấu hình đổi ô token được Phê duyệt: cả ba chỗ đổi theo.
    - Nhập đúng bằng giá trị chung: app về "Theo cấu hình chung".
    - Giá trị chung đổi qua đề nghị được Phê duyệt: app không đặt riêng theo giá trị mới; app đặt riêng giữ giá trị riêng (PRD-F lát 2 B11.5).
  - Ở Trải nghiệm khách, hai ô token có dòng phụ "Giá trị chung: <giá trị>". Ô có giá trị khác giá trị chung thì có nhãn "Đặt riêng" (B11.47).
  - Ô "Số lần làm mới token" ở Trải nghiệm khách không vào thẻ: đơn vị không khớp thông số nào ở Đăng nhập & phiên (`[ĐỐI CHIẾU]` C1 dòng 14).
  - Ở hộp "Ứng dụng đặt riêng" của Thông số hệ thống và Đăng nhập & phiên, nút "Mở trang tenant" mở đúng app, tab Tổng quan, và cuộn tới thẻ này.
  - Phase 1 chỉ đổi UI/UX. Dữ liệu khi tích hợp lấy theo hiện trạng API (feedback DS ứng dụng v13 Bảng 2 câu 2).
- Nguồn gốc: quyết định 33. Bản gốc có cột "Tham số đặt riêng" ("N giá trị riêng" / "Theo cấu hình chung"); bấm vào thì mở tab Tham số (feedback DS ứng dụng v13 dòng 2). Định nghĩa "khác giá trị chung" là em suy luận, `[ĐỐI CHIẾU]` C1 dòng 14.
- Kịch bản: B10.4.19–B10.4.23.

**Quy tắc 19 — Kiểm tra mã touchpoint ECMP ở hộp sửa thẻ ECMP (quyết định 34–41)**
- Phát biểu:
  - Hộp "Sửa ECMP" (tab Khởi chạy & kết nối, thẻ ECMP) có nút "Kiểm tra mã" cạnh ô Mã touchpoint ECMP và nhóm "Thông tin từ ECMP" (4 trường), cùng bố cục trang Tạo tenant. Mỗi trường giữ dòng phụ "Đang hiệu lực: …".
  - **Giá trị lúc mở hộp:** 4 trường hiện giá trị trong giỏ (nếu có) hoặc giá trị đang hiệu lực, nhập được.
  - Kết quả của nút, luật chỉ đọc, Enter trong ô, mất kết nối: như PRD-A Quy tắc 13 (bảng kết quả), câu chữ B11.48; hết phiên dùng câu B11.31. Khác trang tạo:
    - Hộp không có trạng thái section; lỗi hiện dưới ô mã.
    - Trường ECMP **không trả giá trị**: giữ giá trị lúc mở hộp, nhập được, có dòng phụ (quyết định 40). Kết quả ECMP không tự tạo dòng gỡ giá trị trong giỏ.
    - **Sửa ô mã khi 4 trường đang từ ECMP**, hoặc **ECMP báo không còn mã** khi 4 trường đang từ ECMP: 4 trường về giá trị lúc mở hộp, nhập được (quyết định 37).
  - Mã không có trên ECMP vẫn thêm vào thay đổi được; lúc gửi giỏ, ECMP kiểm lại theo Quy tắc 4.
  - "Thêm vào thay đổi": chỉ trường khác giá trị đang hiệu lực vào giỏ. Bấm khi đang kiểm: lần kiểm bị bỏ, giỏ nhận giá trị đang có trong hộp.
  - Huỷ hoặc đóng hộp: bỏ kết quả kiểm, giỏ không đổi. Kiểm tra mã không vào giỏ, không tạo đề nghị, không ghi Nhật ký; vẫn kiểm được khi tenant có đề nghị mở.
  - Tenant "Dùng danh tính OneID": hộp không có ô Mã điều khoản (như hiện có); kết quả ECMP cho trường này bị bỏ.
  - Hộp không nhớ nguồn "Từ ECMP" giữa các lần mở; rủi ro mã lệch như PRD-A B15 rủi ro 5 (anh chấp nhận ở phase 1, bước so vào Product Backlog).
  - Nhãn trường "Mã touchpoint ECMP", "Mã điều khoản ECMP" và tiêu đề hộp "Sửa ECMP" dùng thống nhất ở thẻ, hộp sửa, giỏ, hộp gửi, hộp chi tiết đề nghị và Nhật ký (quyết định 41).
- Nguồn gốc: anh chốt 12/12/2026 19:19 (quyết định 34) và 19:52 (quyết định 35–41).
- Phụ thuộc: API ECMP tra theo touchpoint (C1 dòng 15) `[ĐỐI CHIẾU]`.
- Kịch bản: B10.7.1–B10.7.20.

**Quy tắc hiện có bị ảnh hưởng:** xem B16.

**B6.4 Quyền theo vai trò × hành động** (vai trò theo ảnh chụp 27/11)

| Vai trò | Hành động | Cần ai duyệt | Nguồn |
|---|---|---|---|
| Mọi vai trò | Xem 4 tab, chip, checklist, Nhật ký | Không | UD-05 |
| Cấu hình hệ thống | Thêm vào giỏ, bỏ dòng, huỷ giỏ của mình | Không | — |
| Cấu hình hệ thống | Gửi giỏ thành đề nghị cấu hình | Người duyệt khác người gửi | BR-014 |
| Cấu hình hệ thống | Mở lại đề nghị Bị trả lại của mình để sửa | Không | Gói PRD-A |
| Người duyệt (Cấu hình hệ thống, không phải người gửi) | Phê duyệt, Trả lại, Từ chối đề nghị cấu hình (theo bảng thẻ loại PRD-C Quy tắc 1) | — | VC-07 |
| Chỉ đọc, Quản trị nội dung, Xử lý ca, Duyệt ca | Không thấy nút Sửa, thanh giỏ | — | [ĐỐI CHIẾU] |

**B6.5 Vòng đời thực thể**

**Giỏ thay đổi** (theo người dùng × tenant)

| Từ → Đến | Trigger / actor |
|---|---|
| Trống → Có thay đổi | Người dùng thêm một trường vào giỏ; hoặc mở lại đề nghị Bị trả lại (giỏ gắn với đề nghị đó) |
| Có thay đổi → Có thay đổi | Thêm, sửa, bỏ một dòng (còn ≥ 1 dòng) |
| Có thay đổi → Trống | Gửi thành công; Huỷ mọi thay đổi; bỏ dòng cuối |
| Có thay đổi → Có thay đổi | Mở lại đề nghị Bị trả lại khi giỏ đã có dòng (Quy tắc 15); gửi không thành (giỏ giữ nguyên) |

- Chuyển bị cấm:
  - Gửi khi tenant có đề nghị mở, trừ khi giỏ đang gắn với đề nghị Bị trả lại của chính người dùng (gửi lại, Quy tắc 3).
  - Gửi khi còn dòng bị đánh dấu theo Quy tắc 6 mà chưa xử lý.
  - Người khác xem hoặc gửi giỏ của mình.

**Đề nghị cấu hình tenant:** vòng đời như gói PRD-A, mục B6.5 "Đề nghị gộp Cấu hình khởi chạy". Các trạng thái: Chờ duyệt · Đã duyệt · Bị từ chối · Đã rút · Bị trả lại · Đã huỷ (không còn phát sinh từ 10/12/2026, quyết định 32) · Đã hết hạn. Khác biệt duy nhất: nguồn tạo là gửi giỏ, không phải bấm Tạo tenant.

### B7. Phụ thuộc giữa Epic

| Phần | Phụ thuộc | Lý do |
|---|---|---|
| PRD-A Tạo mới tenant | Component checklist, khối "Đề nghị đang mở", luật 1 đề nghị mở, hộp duyệt chia nhóm theo khối | Một component, nhiều nơi dùng |
| PRD-C Yêu cầu phê duyệt | Hộp theo khung chung (Quy tắc 5), thao tác theo bảng thẻ loại (Quy tắc 1), xác nhận Rủi ro cao (Quy tắc 7), câu B11.9, B11.19 | P-03; quyết định 22–25 |
| Luồng c — Quản lý tenant & nội dung Mini App | Có thể thêm tab hoặc mục cho nội dung Mini App | Chưa quyết |
| Kiểu danh tính (US-116) | Vị trí sửa đổi từ tab Liên kết & IDRS sang Khởi chạy & kết nối | [ĐỐI CHIẾU] |

### B8. Dependencies & Integrations

| Hệ thống | Vai trò | Hướng | Realtime | Khi lỗi người vận hành thấy gì | Rủi ro nếu thiếu |
|---|---|---|---|---|---|
| OneID Core | Lưu giỏ, tạo đề nghị cấu hình, áp giá trị khi duyệt | Portal ↔ Core | Realtime | Câu B11.7 khi lưu giỏ lỗi | Mất thay đổi người dùng đã nhập |
| ECMP | Kiểm mã lúc gửi giỏ | Portal → ECMP | Realtime | Câu B11.6, giỏ giữ nguyên | Mã sai lọt vào đề nghị |
| ECMP (tra theo touchpoint) | Trả điều khoản liên kết và 3 consent khi bấm Kiểm tra mã ở hộp sửa thẻ ECMP (Quy tắc 19; ngoại lệ phase 1 anh xác nhận) | Portal → ECMP | Realtime | Như PRD-A Quy tắc 13, câu B11.48 (không có mã; không kết nối được); trường không trả giá trị giữ giá trị lúc mở hộp | Nhập tay như trước |
| Host Backend (JWKS) | Kiểm tra JWKS (nút trên thẻ) và kiểm lúc gửi | Portal → Host Backend | Realtime | Không phản hồi: câu B11.6b, giỏ giữ nguyên. Không hợp lệ: câu B11.33, giỏ giữ nguyên (tạm, `[ĐỐI CHIẾU]`) | — |
| AuthOM | Chỉ liên kết sang trang quản lý application | — | — | Không đổi | — |
| Nhật ký thay đổi | Ghi sự kiện gửi, duyệt; nguồn cho 5 thay đổi gần nhất | Core → Nhật ký | Gần realtime | Khối "Thay đổi gần nhất" báo không tải được, phần còn lại vẫn hiện | — |

**Di chuyển dữ liệu cũ:**
- Đề nghị đang mở theo mẫu cũ (gửi thẳng hoặc lô theo trang) lúc phát hành: vẫn xử lý như bình thường và hiện ở khối "Đề nghị đang mở".
- Lô "Thêm vào đề nghị" chưa gửi của mẫu cũ: [CHƯA CÓ], hỏi tech lead xem lô này có lưu không (B15.3 câu 5).

### B9. Non-Functional Requirements

NFR đã duyệt áp dụng: [ĐỐI CHIẾU] trong `docs/architecture/nfr.md`.

| NFR | Giá trị | Nguồn / lý do |
|---|---|---|
| Thêm một dòng vào giỏ | ≤ 1 giây từ lúc bấm tới lúc thẻ hiện "Chưa gửi" | Em đề xuất |
| Mở trang tenant, chuyển tab | ≤ 2 giây p95 | Em đề xuất; [ĐỐI CHIẾU] NFR portal |
| Kiểm ECMP, JWKS lúc gửi | Timeout [CHƯA CÓ] | Hỏi kỹ thuật (chung với PRD-A) |
| Kiểm tra mã ở hộp sửa thẻ ECMP | Trạng thái Đang kiểm hiện ngay; timeout [CHƯA CÓ], chung với PRD-A B9; hết hạn thì xử như không phản hồi | Em đề xuất; số timeout hỏi kỹ thuật |
| Truy cập | Chip, nhãn "Chưa gửi", trạng thái checklist có chữ, không chỉ màu; mục lục và thanh giỏ dùng được bằng bàn phím | Hướng thiết kế đã chốt 27/11 |
| Dữ liệu cá nhân | Không có | Chỉ cấu hình kỹ thuật |

### B10. Kịch bản nghiệm thu nghiệp vụ

Dữ liệu mẫu (giả):
- Người vận hành: anh Nam gửi, chị Lan duyệt (cùng vai trò Cấu hình hệ thống).
- Tenant mẫu: mã `cafe-demo`, tên "Cafe Demo", kiểu "Liên kết tài khoản".
- Tenant khác đã có: mã `shop_demo`, deeplink iOS `cafedemo://open`.

**B10.1 Bố cục và điều hướng**

| # | Nhãn | Bối cảnh | Hành động | Kết quả nhìn thấy được |
|---|---|---|---|---|
| 10.1.1 | Happy | Tenant Cafe Demo Hoạt động | Mở trang tenant | Breadcrumb "Ứng dụng › Danh sách ứng dụng › Cafe Demo"; tiêu đề "Cafe Demo"; 4 tab, đang ở Tổng quan |
| 10.1.2 | Happy | Như trên | Mở tab Khởi chạy & kết nối | Mục lục bên trái 5 nhóm: Kiểu danh tính · Khởi chạy Mini App · Kết nối kỹ thuật · Liên kết & IDRS · Tích hợp khác. Nhóm Kết nối kỹ thuật có thẻ Deeplink, Host Backend, ECMP theo thứ tự đó; tenant Hoạt động nên không có trạng thái nhóm |
| 10.1.3 | Edge | Có liên kết cũ tới `?tab=tech` | Mở liên kết | Vào tab Khởi chạy & kết nối, cuộn tới thẻ Host Backend trong nhóm Kết nối kỹ thuật |
| 10.1.3b | Edge | Có liên kết cũ tới `?tab=login` | Mở liên kết | Tab Trải nghiệm khách, mục Đăng nhập qua OneID |
| 10.1.3c | Edge | Có liên kết cũ tới `?tab=form` | Mở liên kết | Tab Trải nghiệm khách, mục Thu thập thông tin |
| 10.1.3d | Edge | Có liên kết cũ tới `?tab=idrs`, tenant Liên kết tài khoản | Mở liên kết | Tab Khởi chạy & kết nối, mục Hộp IDRS |
| 10.1.3e | Edge | Có liên kết cũ tới `?tab=idrs`, tenant Dùng danh tính OneID | Mở liên kết | Tab Khởi chạy & kết nối, ở đầu tab |
| 10.1.4 | Alt | Tenant kiểu "Dùng danh tính OneID" | Mở tab Khởi chạy & kết nối | Không có nhóm Liên kết & IDRS trong nội dung và mục lục |
| 10.1.5 | Alt | Như 10.1.1 | Rê chuột vào tiêu đề nhóm Kết nối kỹ thuật | Tooltip hiện câu B11.16 của nhóm Kết nối kỹ thuật, giống trang Tạo tenant |
| 10.1.5b | Alt | Như trên | Dùng phím Tab tới tiêu đề nhóm | Như 10.1.5 |

**B10.2 Giỏ thay đổi**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.2.1 | Happy | Giỏ trống | Anh Nam sửa Deeplink Android ở Khởi chạy & kết nối, bấm "Thêm vào thay đổi" | Thẻ Deeplink hiện giá trị mới, nhãn "Chưa gửi", giá trị cũ ở dòng phụ; thanh giỏ "1 thay đổi chưa gửi" |
| 10.2.2 | Happy | Như trên | Anh Nam sang tab Trải nghiệm khách, bật Nhận liên kết, thêm vào thay đổi | Thanh giỏ "2 thay đổi chưa gửi" ở cả hai tab |
| 10.2.3 | Error | Giỏ trống | Nhập địa chỉ Mini App `http://mini.cafedemo.example` | Ô báo câu B11.5; không vào giỏ |
| 10.2.4 | Alt | Giỏ có 2 dòng | Bấm "Huỷ mọi thay đổi", xác nhận | Giỏ trống; thẻ về giá trị đang hiệu lực; thanh giỏ biến mất |
| 10.2.5 | Edge | Giỏ có 2 dòng | Anh Nam đóng trình duyệt, hôm sau mở lại trang | Giỏ còn 2 dòng, thanh giỏ hiện |
| 10.2.5b | Alt | Giỏ có 2 dòng | Anh Nam bấm sang mục Danh sách ứng dụng ở menu trái | Câu B11.9 "Anh còn 2 thay đổi chưa gửi…"; giỏ giữ nguyên |
| 10.2.5c | Error | Giỏ trống | Anh Nam bấm Gửi đề nghị (nút hiện khi đã mở hộp gửi từ một giỏ vừa bỏ dòng cuối) | Không gửi; câu B11.21 |
| 10.2.6 | Alt | Giỏ trống | Đổi Kiểu danh tính sang "Dùng danh tính OneID", thêm vào thay đổi | Thẻ Kiểu danh tính "Chưa gửi"; mục Hộp IDRS vẫn hiện (vì chưa có hiệu lực) kèm ghi chú "Sẽ ẩn khi thay đổi được duyệt" |
| 10.2.7 | Alt | Giỏ có 1 dòng | Sửa ngưỡng chấm điểm IDRS, thêm vào thay đổi | Giỏ 2 dòng |
| 10.2.7b | Alt | Sau 10.2.7 | Thêm một trường vào form thu thập, thêm vào thay đổi | Giỏ 3 dòng; mở hộp gửi thấy huy hiệu "Rủi ro cao" do có dòng chấm điểm IDRS |
| 10.2.8 | Error | Anh Nam sửa Deeplink Android; lưu giỏ phía server lỗi | Bấm "Thêm vào thay đổi" | Dòng không vào giỏ; hộp sửa báo câu B11.7; giá trị vừa nhập còn trong hộp |

**B10.3 Gửi giỏ và đề nghị**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.3.1 | Happy | Giỏ có Deeplink Android, Nhận liên kết; hộp gửi đang mở, đã nhập lý do 30 ký tự | Anh Nam bấm Gửi đề nghị trong hộp | Một đề nghị cấu hình Chờ duyệt, nhóm theo thẻ; giỏ trống; khối "Đề nghị đang mở" ở Tổng quan |
| 10.3.2 | Error | Giỏ có deeplink iOS `cafedemo://open` | Bấm Gửi đề nghị | Không tạo đề nghị; hộp chỉ dòng Deeplink iOS với câu "Deeplink này đang thuộc tenant khác."; giỏ giữ nguyên |
| 10.3.3 | Error | Giỏ có mã touchpoint ECMP; ECMP không phản hồi | Bấm Gửi đề nghị | Không tạo đề nghị; câu B11.6; giỏ giữ nguyên |
| 10.3.4 | Edge | Anh Nam thêm Deeplink Android vào giỏ; sau đó đề nghị của chị Lan đổi Deeplink Android được duyệt | Anh Nam mở hộp gửi | Dòng Deeplink Android có câu B11.8, hiện 3 giá trị; nút Gửi chỉ bật khi anh Nam chọn "Giữ giá trị mới" hoặc "Bỏ" |
| 10.3.5 | Alt | Đề nghị của anh Nam Bị trả lại; giỏ trống | Anh Nam bấm "Mở lại để sửa" | Nội dung đề nghị vào giỏ; thanh giỏ hiện; câu B11.23 |
| 10.3.5b | Alt | Sau 10.3.5, anh Nam đã sửa trong giỏ | Anh Nam gửi đề nghị | Cùng đề nghị chuyển Chờ duyệt; lịch sử thêm "Gửi lại" |
| 10.3.6 | Alt | Tenant có đề nghị Chờ duyệt | Anh Nam sửa thẻ ECMP, thêm vào thay đổi | Vào giỏ bình thường; thanh giỏ hiện câu B11.10 kèm liên kết Xem đề nghị; nút Gửi đề nghị bị chặn |
| 10.3.7 | Edge | Chị Lan có giỏ 1 dòng; anh Nam gửi đề nghị trước | Chị Lan bấm Gửi đề nghị | Không gửi được; câu B11.10; giỏ của chị Lan giữ nguyên |
| 10.3.8 | Happy | Đề nghị 10.3.1 Chờ duyệt | Chị Lan mở hộp, Phê duyệt | Giá trị có hiệu lực; câu B11.9 (PRD-C); chip và checklist cập nhật; Nhật ký có dòng Phê duyệt |
| 10.3.9 | Edge | Giỏ có: đổi Kiểu danh tính sang "Dùng danh tính OneID" và sửa khoá công khai hộp IDRS | Anh Nam mở hộp gửi | Dòng khoá IDRS có câu B11.13, gạch ngang; gửi đi đề nghị chỉ gồm dòng Kiểu danh tính |
| 10.3.10 | Error | Như 10.3.2 (deeplink iOS trùng) | Bấm "Sửa" ở dòng lỗi | Hộp gửi đóng; tab Khởi chạy & kết nối cuộn tới thẻ Deeplink, hộp sửa mở với `cafedemo://open`, ô Deeplink iOS viền đỏ kèm câu "Deeplink này đang thuộc tenant khác."; giỏ giữ nguyên |
| 10.3.11 | Happy | Giỏ có 2 thay đổi: Mô tả ngắn Mini App, Deeplink iOS | Mở hộp gửi | Bảng cột Trường · Hiện tại · Mới · Bỏ, nhóm theo khối |
| 10.3.11b | Happy | Sau khi gửi đề nghị của 10.3.11 | Chị Lan mở hộp duyệt đề nghị đó | Bảng cột Trường · Hiện tại · Mới (không có cột Bỏ), cùng nhóm |
| 10.3.12 | Alt | Hộp lý do Trả lại của đề nghị 10.3.1 đang mở, chị Lan đã nhập 12 ký tự | Chị Lan bấm xác nhận Trả lại | Đề nghị Bị trả lại; câu B11.19 (PRD-C); khối "Đề nghị đang mở" của anh Nam hiện Bị trả lại |
| 10.3.13 | Error | Hộp gửi đang mở, có lý do; mất kết nối | Anh Nam bấm Gửi đề nghị | Không tạo đề nghị; giỏ giữ nguyên; lý do còn trong hộp; câu B11.30 |
| 10.3.14 | Error | Như trên, phiên đăng nhập đã hết | Anh Nam bấm Gửi đề nghị | Không tạo đề nghị; câu B11.31; đăng nhập lại thấy giỏ còn nguyên |
| 10.3.15 | Edge | Đề nghị Bị trả lại có Deeplink Android; giỏ của anh Nam đang có Deeplink Android khác và mã touchpoint ECMP | Anh Nam bấm "Mở lại để sửa" | Hộp hỏi B11.32 mở |
| 10.3.15b | Edge | Hộp hỏi của 10.3.15 đang mở | Bấm "Gộp vào danh sách" | Giỏ có các dòng của đề nghị cộng mã touchpoint; dòng Deeplink Android giữ giá trị đang có trong giỏ, được đánh dấu để soát; thanh giỏ có dòng B11.36 |
| 10.3.16 | Edge | Hộp hỏi của 10.3.15 đang mở | Bấm "Quay lại" | Giỏ không đổi; đề nghị vẫn Bị trả lại |
| 10.3.17 | Error | Giỏ có địa chỉ JWKS mới; Host Backend không phản hồi | Anh Nam bấm Gửi đề nghị trong hộp | Không tạo đề nghị; câu B11.6b; giỏ giữ nguyên |
| 10.3.18 | Error | Giỏ có địa chỉ JWKS trả lời không hợp lệ | Anh Nam bấm Gửi đề nghị trong hộp | Không tạo đề nghị; dòng JWKS báo câu B11.33; giỏ giữ nguyên |
| 10.3.19 | Edge | Đề nghị cấu hình Cafe Demo (deeplink iOS `cafedemo://new`) và đề nghị của Shop Demo (cùng deeplink) cùng Chờ duyệt; đề nghị Shop Demo vừa được Phê duyệt | Chị Lan bấm Phê duyệt đề nghị Cafe Demo | Không áp; đề nghị Bị từ chối, người thực hiện "Hệ thống", lý do "Deeplink cafedemo://new đã thuộc tenant khác."; câu B11.34 trong hộp |
| 10.3.20 | Edge | Sau 10.3.19 | Anh Nam (người gửi Cafe Demo) mở trang tenant | Khối Đề nghị đang mở không còn; câu B11.35; deeplink iOS của Cafe Demo giữ giá trị cũ |
| 10.3.21 | Edge | Đề nghị của anh Nam Bị trả lại; anh Nam đã bấm "Mở lại để sửa" (giỏ gắn), rồi bấm "Huỷ mọi thay đổi" | Anh Nam sửa thẻ ECMP, thêm vào thay đổi, bấm Gửi đề nghị | Nút Gửi bị chặn; câu B11.10 (giỏ đã gỡ, đề nghị Bị trả lại vẫn mở) |
| 10.3.22 | Edge | Đề nghị của anh Nam Bị trả lại; anh Nam không bấm "Mở lại để sửa" | Anh Nam sửa thẻ Deeplink trực tiếp, thêm vào thay đổi | Vào giỏ; thanh giỏ không có dòng "Đang sửa đề nghị bị trả lại"; nút Gửi bị chặn, câu B11.10 |

**B10.4 Tổng quan và chip**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.4.1 | Happy | Tenant Mới tạo, thiếu 3 điều kiện | Mở tab Trải nghiệm khách | Đầu trang có chip "Còn thiếu 3 điều kiện để kích hoạt · Xem" |
| 10.4.2 | Happy | Như trên | Bấm "Xem" trên chip | Mở Tổng quan, cuộn tới checklist chặng 1 |
| 10.4.3 | Happy | Tenant Hoạt động, Liên kết tài khoản, chặng 2 đủ | Mở Tổng quan | Không có chip; checklist chặng 2 Đạt; 5 thay đổi gần nhất; không có chỉ số vận hành |
| 10.4.4 | Alt | Tenant có đề nghị Chờ duyệt | Mở tab Khởi chạy & kết nối | Dòng "Có đề nghị đang chờ duyệt · Xem" ở đầu nội dung; bấm Xem mở hộp chi tiết đề nghị |
| 10.4.5 | Alt | Tenant Ngưng sử dụng | Mở Tổng quan | Băng "Ngưng sử dụng từ <ngày giờ>" kèm lý do, người duyệt; không có chip; đầu trang có nút "Kích hoạt lại", không có Kích hoạt, Ngưng sử dụng; các nút Sửa hiện |
| 10.4.6 | Alt | Tenant Hoạt động, Dùng danh tính OneID | Mở Tổng quan | Câu "Tenant đã sẵn sàng."; không có chặng 2, không có chip |
| 10.4.7 | Happy | Tenant Mới tạo, Liên kết tài khoản; đã có hiệu lực: địa chỉ Mini App, deeplink Android; chưa có JWKS, ECMP, khoá IDRS; không có đề nghị mở | Mở tab Khởi chạy & kết nối | Mục lục: Khởi chạy Mini App "Đủ" · Kết nối kỹ thuật "Còn thiếu 4" · Liên kết & IDRS "Còn thiếu 1"; Kiểu danh tính và Tích hợp khác không có trạng thái; tổng 5 khớp chip "Còn thiếu 5 điều kiện để kích hoạt" |
| 10.4.8 | Alt | Như 10.4.7, có đề nghị Chờ duyệt chứa khoá IDRS; anh Nam vừa thêm mã touchpoint vào giỏ | Mở tab Khởi chạy & kết nối | Liên kết & IDRS "Đang chờ duyệt"; Kết nối kỹ thuật vẫn "Còn thiếu 4" và có chấm "Chưa gửi"; chip "Còn thiếu 4 · Đang chờ duyệt 1 · Xem" |
| 10.4.9 | Happy | Vừa tạo tenant kèm đề nghị gộp Chờ duyệt (như PRD-A 10.1.2) | Mở tab Khởi chạy & kết nối | Chip "Còn thiếu N · Đang chờ duyệt M · Xem"; N bằng tổng "Còn thiếu" các nhóm; nhóm Kiểu danh tính và Khởi chạy Mini App chỉ có một tiêu đề, nút Sửa ở dòng tiêu đề nhóm |
| 10.4.10 | Error | Tenant Hoạt động đã có đề nghị Ngưng sử dụng Chờ duyệt | Bấm nút Ngưng sử dụng ở đầu trang | Nút không bị tắt; hộp Ngưng sử dụng mở với câu B11.19 và nút "Xem đề nghị"; nút Gửi tắt; không tạo đề nghị mới |
| 10.4.11 | Edge | Anh Nam có giỏ 2 dòng cho Bánh Demo; Ngưng sử dụng của Bánh Demo vừa được duyệt | Anh Nam mở trang Bánh Demo, bấm Gửi đề nghị, nhập lý do, bấm Gửi | Thanh giỏ còn "2 thay đổi chưa gửi"; gửi được; tạo đề nghị cấu hình Chờ duyệt; Bánh Demo vẫn Ngưng sử dụng (quyết định 29) |
| 10.4.17 | Happy | Phở Demo Ngưng sử dụng, đủ điều kiện kích hoạt | Bấm "Kích hoạt lại" ở đầu trang | Hộp tiêu đề "Kích hoạt lại tenant Phở Demo" với checklist chặng 1 và ô lý do (như PRD-A 10.4.6) |
| 10.4.18 | Happy | Phở Demo Ngưng sử dụng | Mở tab Khởi chạy & kết nối, bấm Sửa ở nhóm Deeplink | Hộp sửa mở như tenant Hoạt động; thêm vào giỏ được |
| 10.4.12 | Happy | Tenant Mới tạo, đủ điều kiện kích hoạt | Xem đầu trang | Chip "Đủ điều kiện kích hoạt · Kích hoạt"; bấm "Kích hoạt" mở hộp Kích hoạt |
| 10.4.13 | Happy | Tenant Hoạt động, Liên kết tài khoản, chặng 2 thiếu 1 (Nhận liên kết tắt) | Xem đầu trang | Chip "Chưa nhận liên kết được: còn thiếu 1 điều kiện · Xem" |
| 10.4.14 | Alt | Tenant Hoạt động, Liên kết tài khoản, chặng 2 không thiếu, có 1 điều kiện chờ duyệt | Xem đầu trang | Chip vàng "Chưa nhận liên kết được: đang chờ duyệt 1 điều kiện · Xem" |
| 10.4.15 | Happy | Tenant Hoạt động, Đăng nhập qua OneID còn 2 việc | Mở Tổng quan | Dòng "Đăng nhập qua OneID: còn 2 việc · Xem"; bấm Xem mở tab Trải nghiệm khách, mục Đăng nhập qua OneID |
| 10.4.16 | Error | Chị Hoa (Quản trị nội dung) mở trang Cafe Demo | Xem tab Khởi chạy & kết nối | Không có nút Sửa, không có thanh giỏ |
| 10.4.19 | Happy | Cafe Demo đặt riêng Hạn access token 15 phút (chung 10) và OTP Hiệu lực mã 180 giây (chung 120) | Anh Tú (Chỉ đọc) mở Tổng quan | Thẻ "Tham số đặt riêng · 2 giá trị riêng"; hai dòng có giá trị đặt riêng, giá trị chung và đường dẫn tới trang thông số chung; không có "Sửa ở Trải nghiệm khách" |
| 10.4.20 | Happy | Bánh Demo không đặt riêng | Mở Tổng quan | Thẻ ghi "Theo cấu hình chung. Ứng dụng này không đặt riêng thông số nào."; tab Trải nghiệm khách ghi Hạn access token 10 phút, dòng phụ "Giá trị chung: 10 phút", không có nhãn "Đặt riêng" |
| 10.4.21 | Happy | Như 10.4.19 | Anh Nam bấm đường dẫn Đăng nhập & phiên ở dòng Hạn access token | Mở Đăng nhập & phiên, tab Token & phiên, dòng Hạn access token được đánh dấu; cột Ứng dụng đặt riêng ghi "1 ứng dụng đặt riêng" |
| 10.4.22 | Happy | Bánh Demo theo cấu hình chung | Anh Nam sửa Hạn access token thành 20 ở Trải nghiệm khách, gửi; chị Lan Phê duyệt | Thẻ của Bánh Demo "1 giá trị riêng" (20 phút, chung 10); cột Ứng dụng đặt riêng ở Đăng nhập & phiên thành "2 ứng dụng đặt riêng" có Bánh Demo |
| 10.4.23 | Alt | Thông số hệ thống, dòng OTP Hiệu lực mã | Anh Nam bấm "1 ứng dụng đặt riêng" rồi "Mở trang tenant" | Mở trang Cafe Demo, tab Tổng quan, cuộn tới thẻ Tham số đặt riêng |

**B10.5 Nhật ký (Should)**

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.5.1 | Happy | Đề nghị 10.3.1 đã duyệt | Mở Nhật ký thay đổi | Dòng có cột Sự kiện "Phê duyệt", "2 tham số"; mở ra thấy bảng Trường · Trước · Sau hai hàng |
| 10.5.2 | Edge | Đề nghị cấu hình Cafe Demo quá hạn chờ duyệt | Mở Nhật ký thay đổi | Dòng Sự kiện "Hết hạn", người thực hiện "Hệ thống" |

**B10.6 Chấm điểm IDRS trong đề nghị cấu hình (X1)**

Dữ liệu: Cafe Demo, phiên bản tham số 3 đang hiệu lực, Ngưỡng X 55, p lớn nhất 0,35 (Trùng đủ ngày).

| # | Nhãn | Bối cảnh | Hành động | Kết quả |
|---|---|---|---|---|
| 10.6.1 | Happy | Hộp sửa Tham số chấm điểm IDRS đang mở | Đổi Ngưỡng X thành 60 | Dòng xanh "X1 đạt: X = 60 > 35 vì Trùng đủ ngày (p = 0,35) là p lớn nhất." |
| 10.6.2 | Error | Như trên | Đổi Ngưỡng X thành 30 | Dòng đỏ B11.39; nút "Thêm vào thay đổi" tắt |
| 10.6.3 | Happy | Sau 10.6.1 | Bấm "Thêm vào thay đổi", mở hộp gửi giỏ | Nhóm "Tham số chấm điểm IDRS" một dòng "Ngưỡng X · 55 · 60"; dưới bảng có khối Chấm điểm IDRS: dòng X1 đạt, bảng 11 tham số với "Phiên bản 3 (lúc gửi)" và "Giá trị đề nghị", dòng Ngưỡng X ở đầu, tô nền; huy hiệu Rủi ro cao |
| 10.6.4 | Happy | Đề nghị 10.6.3 Chờ duyệt | Chị Lan mở hộp chi tiết | Cùng khối Chấm điểm IDRS như hộp gửi; câu tác động PRD-C B11.8 |
| 10.6.5 | Happy | Như trên, hộp xác nhận Rủi ro cao đang mở | Chị Lan bấm Phê duyệt | Phiên bản 4 "Đang hiệu lực", Thay đổi "1 tham số: Ngưỡng X 55 → 60", người gửi anh Nam, người duyệt chị Lan; Phiên bản 3 "Đã thay" |
| 10.6.6 | Alt | Đề nghị 10.6.3 Chờ duyệt | Chị Lan Từ chối với lý do | Không có phiên bản mới; Phiên bản 3 vẫn "Đang hiệu lực" |
| 10.6.7 | Happy | Sau 10.6.5 | Bấm "Xem đề nghị" ở dòng Phiên bản 4 | Mở hộp đề nghị đã duyệt, có khối Chấm điểm IDRS |
| 10.6.8 | Happy | Cafe Demo chưa có client OIDC; anh Nam ở nhóm Tích hợp khác | Bấm "Đăng ký" ở thẻ Client OIDC | Danh sách thay đổi chưa gửi thêm dòng "Client OIDC · Chưa đăng ký · Đăng ký mới"; thẻ có nhãn "Chưa gửi" |
| 10.6.9 | Happy | Đề nghị có dòng Đăng ký client Chờ duyệt | Chị Lan Phê duyệt | Thẻ Client OIDC hiện Client ID và Sector identifier |
| 10.6.10 | Alt | Như 10.6.9 | Chị Lan Từ chối với lý do | Thẻ giữ "Chưa đăng ký"; nút "Đăng ký" bấm lại được |
| 10.6.11 | Error | Đề nghị có dòng Đăng ký client Chờ duyệt; hệ thống cấp Client ID không thành | Chị Lan Phê duyệt | Không áp; đề nghị vẫn Chờ duyệt; câu B11.43; Phê duyệt lại được |

**B10.7 Kiểm tra mã ECMP ở hộp sửa thẻ ECMP (Quy tắc 19)**

Dữ liệu: Cafe Demo (Hoạt động, Liên kết tài khoản) đang hiệu lực Mã touchpoint `TP-CAFE-DEMO`, Mã điều khoản `TERM-CAFE-DEMO`, 3 consent trống. ECMP giả như PRD-A B10:
- `TP-CAFE-DEMO` trả `TERM-CAFE-DEMO`, `CS-SSO-CAFE-DEMO`, `CG-APP-CAFE-DEMO`, `CG-ONEID-CAFE-DEMO`.
- `TP-SHOP-DEMO` trả `TERM-SHOP-DEMO`, Consent SSO trống, `CG-APP-SHOP-DEMO`, `CG-ONEID-SHOP-DEMO`.
- `TP-TRA-DEMO` trả Mã điều khoản trống, `CS-SSO-TRA-DEMO`, `CG-APP-TRA-DEMO`, `CG-ONEID-TRA-DEMO`.
- Mã không bắt đầu `TP-` không có trên ECMP.

| # | Nhãn | Bối cảnh | Hành động | Kết quả nhìn thấy được |
|---|---|---|---|---|
| 10.7.1 | Happy | Anh Nam, Cafe Demo, tab Khởi chạy & kết nối | Bấm Sửa ở thẻ ECMP | Hộp "Sửa ECMP": ô Mã touchpoint `TP-CAFE-DEMO` cạnh nút "Kiểm tra mã"; nhóm "Thông tin từ ECMP" 4 trường nhập được, Mã điều khoản `TERM-CAFE-DEMO`, 3 consent trống; mỗi trường có dòng "Đang hiệu lực: …" |
| 10.7.2 | Happy | Sau 10.7.1 | Bấm "Kiểm tra mã" | "Đang kiểm…" rồi dòng xanh "Đã lấy thông tin từ ECMP. Các trường bên dưới được điền tự động."; 4 trường chỉ đọc, nhãn "Từ ECMP": `TERM-CAFE-DEMO`, `CS-SSO-CAFE-DEMO`, `CG-APP-CAFE-DEMO`, `CG-ONEID-CAFE-DEMO` |
| 10.7.3 | Happy | Sau 10.7.2 | Bấm "Thêm vào thay đổi" | Hộp đóng; thanh giỏ "3 thay đổi chưa gửi"; thẻ ECMP hiện 3 consent mới kèm "Chưa gửi"; Mã điều khoản không vào giỏ vì không đổi |
| 10.7.4 | Happy | Sau 10.7.3 | Bấm Gửi đề nghị, nhập lý do, gửi | Một đề nghị cấu hình có 3 dòng consent (Hiện tại "Chưa có" · Mới `CS-SSO-CAFE-DEMO`, `CG-APP-CAFE-DEMO`, `CG-ONEID-CAFE-DEMO`); giỏ trống |
| 10.7.5 | Error | Hộp Sửa ECMP; sửa ô mã thành `CAFE-DEMO` | Bấm "Kiểm tra mã" | Ô mã báo "Không tìm thấy mã này trên ECMP. Kiểm tra lại mã."; 4 trường giữ nguyên, nhập được |
| 10.7.6 | Alt | Sau 10.7.5 | Bấm "Thêm vào thay đổi" | Hộp đóng; giỏ có dòng Mã touchpoint `TP-CAFE-DEMO` → `CAFE-DEMO` kèm "Chưa gửi" |
| 10.7.6b | Error | Sau 10.7.6 | Bấm Gửi đề nghị, nhập lý do, gửi | Không tạo đề nghị; hộp gửi chỉ dòng Mã touchpoint với câu lỗi "Không tìm thấy mã này trên ECMP. Kiểm tra lại mã." và nút Sửa (Quy tắc 4); giỏ giữ nguyên |
| 10.7.7 | Edge | Sau 10.7.2 | Sửa ô mã thành `TP-SHOP-DEMO` | 4 trường về giá trị lúc mở hộp: `TERM-CAFE-DEMO`, 3 consent trống; nhập được; câu "Mã đã đổi. Bấm Kiểm tra mã để lấy lại thông tin." |
| 10.7.7b | Edge | Sau 10.7.7 | Bấm "Thêm vào thay đổi" | Giỏ có đúng một dòng: Mã touchpoint `TP-CAFE-DEMO` → `TP-SHOP-DEMO`; không có dòng Mã điều khoản đổi sang trống |
| 10.7.8 | Error | Hộp Sửa ECMP; ECMP không phản hồi | Bấm "Kiểm tra mã" | Dòng vàng "Chưa kết nối được ECMP. Thử lại, hoặc nhập tay các trường bên dưới."; 4 trường nhập được |
| 10.7.9 | Edge | Sau 10.7.2 | Bấm Huỷ | Hộp đóng; giỏ không đổi |
| 10.7.9b | Edge | Sau 10.7.9 | Bấm Sửa ở thẻ ECMP | Hộp mở với giá trị đang hiệu lực, 4 trường nhập được, không có dòng xanh |
| 10.7.10 | Edge | Sau 10.7.3 | Bấm Sửa ở thẻ ECMP | Hộp hiện giá trị trong giỏ (`CS-SSO-CAFE-DEMO`…), 4 trường nhập được (không nhớ nguồn "Từ ECMP") |
| 10.7.11 | Alt | Tenant có đề nghị Chờ duyệt; hộp Sửa ECMP | Bấm "Kiểm tra mã" | Kiểm và điền như 10.7.2 |
| 10.7.11b | Alt | Sau 10.7.11 | Bấm "Thêm vào thay đổi" | Vào giỏ; thanh giỏ có câu B11.10, nút Gửi đề nghị bị chặn |
| 10.7.12 | Edge | Hộp Sửa ECMP mở từ 10.7.1; nút đang "Đang kiểm…" | Bấm "Thêm vào thay đổi" | Lần kiểm bị bỏ; hộp đóng; giỏ không đổi vì giá trị trong hộp bằng giá trị đang hiệu lực; thông báo "Chưa có thay đổi nào để gửi."; không có dòng kết quả nào hiện sau đó |
| 10.7.13 | Edge | Hộp Sửa ECMP; sửa ô mã thành `TP-TRA-DEMO` | Bấm "Kiểm tra mã" | Mã điều khoản giữ `TERM-CAFE-DEMO`, nhập được, không nhãn "Từ ECMP", dòng phụ "ECMP chưa có điều khoản liên kết cho mã này. Bổ sung trên ECMP rồi kiểm tra lại."; 3 consent `CS-SSO-TRA-DEMO`, `CG-APP-TRA-DEMO`, `CG-ONEID-TRA-DEMO` chỉ đọc |
| 10.7.13b | Edge | Sau 10.7.13 | Bấm "Thêm vào thay đổi" | Giỏ có 4 dòng: Mã touchpoint và 3 consent; không có dòng Mã điều khoản |
| 10.7.14 | Alt | Giỏ đang có Consent SSO `CS-SSO-TAY`; hộp Sửa ECMP; sửa ô mã thành `TP-SHOP-DEMO` | Bấm "Kiểm tra mã" | Consent SSO giữ `CS-SSO-TAY` (giá trị lúc mở hộp), nhập được, dòng phụ "ECMP chưa có giá trị này cho mã touchpoint."; 3 trường kia chỉ đọc theo ECMP |
| 10.7.15 | Alt | Tenant Dùng danh tính OneID, đang hiệu lực Mã touchpoint `TP-CAFE-DEMO`, 3 consent trống | Bấm Sửa ở thẻ ECMP | Hộp không có ô Mã điều khoản; ô Mã touchpoint `TP-CAFE-DEMO`, 3 consent trống, nhập được |
| 10.7.15b | Alt | Sau 10.7.15 | Bấm "Kiểm tra mã" | 3 consent chỉ đọc: `CS-SSO-CAFE-DEMO`, `CG-APP-CAFE-DEMO`, `CG-ONEID-CAFE-DEMO`; không có Mã điều khoản |
| 10.7.15c | Alt | Sau 10.7.15b | Bấm "Thêm vào thay đổi" | Giỏ có 3 dòng consent, không có dòng Mã điều khoản |
| 10.7.16 | Error | Hộp Sửa ECMP; phiên đăng nhập đã hết | Bấm "Kiểm tra mã" | Câu B11.31; hộp giữ nguyên giá trị |
| 10.7.17 | Error | Hộp Sửa ECMP; mất kết nối tới portal | Bấm "Kiểm tra mã" | Câu "Chưa kiểm tra được. Kiểm tra kết nối rồi thử lại."; hộp giữ nguyên |
| 10.7.18 | Error | Sau 10.7.2; ECMP báo không còn mã `TP-CAFE-DEMO` | Bấm "Kiểm tra mã" | Ô mã báo câu không tìm thấy; 4 trường về giá trị lúc mở hộp, nhập được |
| 10.7.19 | Error | Sau 10.7.2; ECMP không phản hồi | Bấm "Kiểm tra mã" | Dòng vàng "Chưa kết nối được ECMP. Đang giữ thông tin của lần kiểm trước."; 4 trường giữ giá trị 10.7.2, chỉ đọc |
| 10.7.20 | Happy | Hộp Sửa ECMP, con trỏ trong ô mã | Nhấn Enter | Như 10.7.2; hộp không đóng, giỏ không đổi |

### B11. Câu chữ hiển thị (đã duyệt 02/12/2026)

| # | Màn / tình huống | Câu nguyên văn | Kịch bản |
|---|---|---|---|
| 11.1 | Gửi giỏ thành công | "Đã gửi đề nghị gồm N thay đổi. Thay đổi có hiệu lực sau khi được duyệt." | 10.3.1 |
| 11.2 | Thanh giỏ | "N thay đổi chưa gửi" · nút "Xem lại", "Gửi đề nghị", "Huỷ mọi thay đổi" | 10.2.1 |
| 11.3 | Nhãn thẻ có thay đổi | "Chưa gửi" · dòng phụ "Đang hiệu lực: <giá trị>" | 10.2.1 |
| 11.4 | Xác nhận huỷ giỏ | "Huỷ N thay đổi chưa gửi? Thao tác này không hoàn tác được." · nút "Huỷ thay đổi" (đỏ), "Quay lại" | 10.2.4 |
| 11.5 | Địa chỉ sai | "Địa chỉ phải bắt đầu bằng https:// và có tên miền." | 10.2.3 |
| 11.6 | Kiểm ngoài không phản hồi lúc gửi | "Chưa gửi được vì không kết nối được ECMP. Thay đổi vẫn được giữ lại. Thử gửi lại sau." | 10.3.3 |
| 11.6b | Host Backend không phản hồi lúc gửi | "Chưa gửi được vì không kết nối được địa chỉ JWKS. Thay đổi vẫn được giữ lại. Thử gửi lại sau." | 10.3.17 |
| 11.7 | Lưu giỏ lỗi | "Chưa lưu được thay đổi này. Thử lại." | 10.2.8 |
| 11.8 | Giá trị hiện tại đã đổi | "Giá trị đang hiệu lực đã đổi sau khi anh sửa trường này. Kiểm tra lại trước khi gửi." | 10.3.4 |
| 11.9 | Rời trang khi giỏ còn thay đổi | "Anh còn N thay đổi chưa gửi. Thay đổi được giữ lại để gửi sau." | 10.2.5b |
| 11.10 | Có đề nghị đang mở (dùng lại từ PRD-A) | "Tenant đang có một đề nghị chờ xử lý. Xử lý đề nghị đó trước khi gửi thay đổi mới." | 10.3.6 |
| 11.11 | Chip | "Còn thiếu N điều kiện để kích hoạt" · "Còn thiếu N · Đang chờ duyệt M" · "Đang chờ duyệt M điều kiện" · "Đủ điều kiện kích hoạt" · "Chưa nhận liên kết được: còn thiếu N điều kiện" (thêm " · đang chờ duyệt M" khi có) · "Chưa nhận liên kết được: đang chờ duyệt M điều kiện" (nguyên mẫu đặt) | 10.4.1, 10.4.9 |
| 11.12 | Kiểu danh tính chờ hiệu lực | "Sẽ ẩn khi thay đổi được duyệt." | 10.2.6 |
| 11.13 | Dòng bị bỏ do đổi kiểu | "Không cần với kiểu Dùng danh tính OneID. Dòng này sẽ không được gửi." | 10.3.9 |
| 11.14 | Lý do khi gửi | Nhãn "Lý do" · bộ đếm "N/300" | 10.3.1 |
| 11.15 | Trạng thái nhóm (tenant Mới tạo) | "Còn thiếu N" · "Đang chờ duyệt" · "Đủ" | 10.4.7, 10.4.8 |
| 11.16 | Tooltip tiêu đề nhóm | Khởi chạy Mini App, Kết nối kỹ thuật, Liên kết & IDRS: nguyên văn PRD-A B11.16 · Kiểu danh tính: "Chọn app liên kết tài khoản với OneID hay dùng thẳng danh tính OneID. Kiểu danh tính quyết định điều kiện kích hoạt." · Tích hợp khác: "Client OIDC, ứng dụng trên AuthOM và thông tin OneID cung cấp cho app. Không cần để kích hoạt." | 10.1.5 |
| 11.17 | Nút ở dòng lỗi hộp gửi giỏ | "Sửa" | 10.3.10 |
| 11.18 | Tiêu đề cột bảng thay đổi | Hộp gửi, hộp đề nghị: "Trường" · "Hiện tại" · "Mới". Nhật ký: "Trường" · "Trước" · "Sau". Ô trống "Chưa có" | 10.3.11, 10.5.1 |
| 11.19 | Ngưng sử dụng bị chặn — hộp Ngưng sử dụng, dùng chung PRD-E1 B11.7 | "Tenant đã có một đề nghị ngưng sử dụng chờ duyệt. Xem đề nghị đó trước khi gửi đề nghị mới." · nút "Xem đề nghị" · nút Gửi tắt (quyết định 30) | 10.4.10 |
| 11.20 | Câu dùng chung từ PRD-C | Hộp xác nhận Rủi ro cao: PRD-C B11.7, B11.8 · sau Phê duyệt: PRD-C B11.9 · sau Từ chối, Trả lại, Rút: PRD-C B11.19 | 10.3.8, 10.3.12 |
| 11.21 | Gửi khi chưa có thay đổi (mọi chỗ) | "Chưa có thay đổi nào để gửi." | 10.2.5c |
| 11.22 | Đã huỷ giỏ | "Đã huỷ mọi thay đổi chưa gửi." | 10.2.4 |
| 11.30 | Gửi giỏ không ghi được | "Chưa gửi được. Thay đổi vẫn được giữ lại. Kiểm tra kết nối rồi thử lại." | 10.3.13 |
| 11.31 | Hết phiên đăng nhập | "Phiên đăng nhập đã hết. Anh đăng nhập lại rồi làm lại thao tác." (như PRD-C B11.31) | 10.3.14 |
| 11.32 | Mở lại để sửa khi giỏ đã có dòng | "Danh sách thay đổi chưa gửi của anh đang có N dòng. Gộp nội dung đề nghị vào danh sách? Trường có ở cả hai giữ giá trị đang có trong danh sách." · nút "Gộp vào danh sách" · "Quay lại" | 10.3.15, 10.3.16 |
| 11.33 | JWKS không hợp lệ lúc gửi | "Không đọc được JWKS ở địa chỉ này. Kiểm tra lại địa chỉ." (như PRD-A B11.40) | 10.3.18 |
| 11.34 | Hộp duyệt, deeplink đã thuộc tenant khác | "Không áp dụng được: deeplink <giá trị> đã thuộc tenant khác. Đề nghị đã chuyển sang Bị từ chối." | 10.3.19 |
| 11.35 | Người gửi, đề nghị bị hệ thống từ chối do trùng deeplink | "Đề nghị bị từ chối vì deeplink <giá trị> đã thuộc tenant khác. Sửa rồi gửi đề nghị mới." | 10.3.20 |
| 11.36 | Thanh giỏ đang gắn đề nghị Bị trả lại | "Đang sửa đề nghị bị trả lại · Xem" | 10.3.15b |
| 11.37 | Tenant Ngưng sử dụng còn giỏ | **Bỏ từ 10/12/2026 (quyết định 29):** tenant Ngưng sử dụng gửi được đề nghị cấu hình. Câu cũ: "Tenant đã ngưng sử dụng nên chưa gửi được thay đổi. Anh có thể huỷ các thay đổi này." | — |
| 11.44 | Nút đầu trang tenant Ngưng sử dụng | "Kích hoạt lại"; hộp dùng PRD-A B11.43 | 10.4.17 |
| 11.38 | Kiểm X1 đạt | "X1 đạt: X = <X> > <100 × p lớn nhất> vì <tên tham số> (p = <p>) là p lớn nhất." | 10.6.1 |
| 11.39 | Kiểm X1 không đạt | "X1 chưa đạt: X = <X> phải lớn hơn <100 × p lớn nhất> vì <tên tham số> (p = <p>) là p lớn nhất. Tăng ngưỡng X hoặc giảm p." | 10.6.2 |
| 11.40 | Khối chấm điểm, bảng phiên bản | Tiêu đề "Chấm điểm IDRS" · cột "Tham số" · "Phiên bản N (lúc gửi)" · "Giá trị đề nghị" · bảng "Các phiên bản": "Phiên bản" · "Thay đổi" · "Người gửi" · "Người duyệt" · "Có hiệu lực lúc" · "Trạng thái" · "Đang hiệu lực" · "Đã thay" · "Xem đề nghị" | 10.6.3, 10.6.5 |
| 11.41 | Lỗi nhập tham số chấm điểm (nguyên mẫu v8) | "Nhập số." · "Nhập số từ 1 đến 100." · "Nhập số từ 0 đến 1." · nút "Điền bộ mặc định" · "Khôi phục" | 10.6.1 |
| 11.42 | Thẻ Client OIDC, Application trên AuthOM | "Client ID" · "Sector identifier" · "Chưa đăng ký" · nút "Đăng ký" · dòng thay đổi "Đăng ký mới" · "Quản lý ở Đăng nhập AuthOM" | 10.6.8 |
| 11.43 | Cấp Client ID không thành | "Chưa cấp được client OIDC. Đề nghị chưa được áp dụng. Thử phê duyệt lại sau." | 10.6.11 |
| 11.23 | Sau "Mở lại để sửa" | "Nội dung đề nghị đã vào danh sách thay đổi chưa gửi. Sửa xong bấm Gửi đề nghị để gửi lại." | 10.3.5 |
| 11.24 | Chấm ở mục lục (đọc màn hình) | ", có thay đổi chưa gửi" | 10.2.1 |
| 11.25 | Tổng quan, tenant Dùng danh tính OneID đã Hoạt động | "Tenant đã sẵn sàng." | 10.4.6 |
| 11.26 | Băng Ngưng sử dụng ở Tổng quan | "Ngưng sử dụng từ <ngày giờ>" · "Lý do: <lý do>" · "Người gửi <tên>" · "Người duyệt <tên>" | 10.4.5 |
| 11.27 | Dòng gọn ở các tab khác | "Có đề nghị đang chờ duyệt · <Loại> · Xem" · "Có đề nghị bị trả lại · <Loại> · Xem" | 10.4.4 |
| 11.28 | Nhật ký: nhóm cho trường không thuộc nhóm nào | "Khác" | 10.5.1 |
| 11.29 | Nhật ký: cột Sự kiện | "Tạo tenant" · "Gửi đề nghị" · "Rút" · "Trả lại" · "Phê duyệt" · "Từ chối" · "Huỷ" · "Hết hạn" | 10.5.1, 10.5.2 |
| 11.45 | Thẻ Tham số đặt riêng (anh duyệt 10/12/2026 23:40) | Tiêu đề "Tham số đặt riêng" · số "N giá trị riêng" (theo bản gốc) · cột "Thông số" · "Giá trị đặt riêng" · "Giá trị chung" · đường dẫn "Sửa ở Trải nghiệm khách" | 10.4.19, 10.4.21 |
| 11.46 | Thẻ trống (anh duyệt 10/12/2026 23:40) | "Theo cấu hình chung. Ứng dụng này không đặt riêng thông số nào." | 10.4.20 |
| 11.47 | Ô token ở Trải nghiệm khách (anh duyệt 10/12/2026 23:40) | Dòng phụ "Giá trị chung: <giá trị>" · nhãn "Đặt riêng" | 10.4.20, 10.4.22 |
| 11.48 | Hộp Sửa ECMP, nút Kiểm tra mã (dùng chung PRD-A B11.44–11.52, Quy tắc 19) | Ô trống: "Nhập mã touchpoint trước khi kiểm tra." · Không có mã: "Không tìm thấy mã này trên ECMP. Kiểm tra lại mã." · Thành công: "Đã lấy thông tin từ ECMP. Các trường bên dưới được điền tự động." · ECMP không phản hồi (4 trường nhập tay / trống): "Chưa kết nối được ECMP. Thử lại, hoặc nhập tay các trường bên dưới." · (4 trường từ ECMP): "Chưa kết nối được ECMP. Đang giữ thông tin của lần kiểm trước." · Mất kết nối: "Chưa kiểm tra được. Kiểm tra kết nối rồi thử lại." · Hết phiên: câu B11.31 · Trường không có giá trị: "ECMP chưa có giá trị này cho mã touchpoint." · Không có điều khoản: "ECMP chưa có điều khoản liên kết cho mã này. Bổ sung trên ECMP rồi kiểm tra lại." · Sửa mã: "Mã đã đổi. Bấm Kiểm tra mã để lấy lại thông tin." · Tiêu đề hộp "Sửa ECMP" · nhãn trường "Mã touchpoint ECMP", "Mã điều khoản ECMP" ở mọi nơi (quyết định 41) · Nút "Kiểm tra mã" / "Đang kiểm…" · nhóm "Thông tin từ ECMP" · nhãn "Từ ECMP" · ghi chú ô mã: "Bấm Kiểm tra mã để lấy điều khoản và consent từ ECMP. Mã được kiểm lại khi gửi đề nghị." · ghi chú nhóm: "Tự điền khi kiểm tra mã. Chưa kiểm tra được thì nhập tay." | 10.7.1–10.7.20 |

Câu chữ đã duyệt 02/12/2026 (rà câu chữ chung A, B, C, E1; `04-ui-ux/2026-12-02_ra-cau-chu_ket-qua.md`). Xưng hô "anh" theo quy ước portal [ĐỐI CHIẾU]. B11.6b, B11.30–B11.41 thêm 03/12: rà câu chữ đợt 2 (`04-ui-ux/2026-12-03_ra-cau-chu_ket-qua.md`, Vision theo uỷ quyền POC; chờ anh duyệt ở review cuối).

### B12. Từ dùng trong tài liệu

| Từ chuẩn | Nghĩa | Không dùng | GLOSS hiện có |
|---|---|---|---|
| Giỏ thay đổi | Tập thay đổi chưa gửi của một người dùng cho một tenant. Trên UI gọi là "thay đổi chưa gửi" | lô, draft, giỏ (trên UI) | Chưa có — thuật ngữ mới |
| Đề nghị cấu hình | Đề nghị đổi cấu hình tenant, tạo từ giỏ hoặc từ trang Tạo tenant | yêu cầu, request | [ĐỐI CHIẾU] |
| Chip điều kiện | Dòng tóm tắt điều kiện còn thiếu ở đầu trang tenant | băng điều kiện | Chưa có |
| Tenant, Mức sẵn sàng, Kiểu danh tính | Như gói PRD-A mục B12 | — | [ĐỐI CHIẾU] |

### B13. Persona và dữ liệu mẫu

- **Persona:** người vận hành vai trò Cấu hình hệ thống; người duyệt; vai trò chỉ xem. Tất cả là người dùng nội bộ. PERSONA hiện có: [ĐỐI CHIẾU].
- **Dữ liệu mẫu:** như đầu mục B10.

### B14. Industry Lens

- Detected vertical: identity platform — tenant configuration console
- Detection confidence: medium
- Items surfaced: 1 [industry-standard] / 2 [common] / 0 [niche]
- Region-specific items global-only: none
- Cross-domain tension: yes — gom thay đổi vào một đề nghị giúp người gửi nhanh hơn nhưng làm đề nghị lớn hơn cho người duyệt.

| Hạng mục | Nhãn | Nguồn / đã xác minh chưa |
|---|---|---|
| Maker-checker cho thay đổi cấu hình | [industry-standard] | BR-014 [ĐỐI CHIẾU] |
| Giỏ / tập thay đổi chờ duyệt cho cấu hình | [common] | `unverified-current-source` |
| Phân trang cấu hình theo việc của người dùng thay vì theo hệ thống phía sau | [common] | `unverified-current-source` |

### B15. Rủi ro, Open Risks, Câu hỏi mở

**B15.1 Rủi ro**

| # | Rủi ro | Tác động | Mức | Biện pháp | Trạng thái |
|---|---|---|---|---|---|
| 1 | Đề nghị không chứa được trường của nhiều khu vực | Must 3, 4 không làm được | Cao | Hỏi tech lead trước khi viết brief; phương án dự phòng E3 | Mở |
| 2 | Người dùng quên giỏ, tưởng đã gửi | Cấu hình không được áp dụng | TB | Thanh giỏ ở mọi tab; nhãn "Chưa gửi" trên thẻ; câu B11.9 khi rời trang | Mở |
| 3 | Đề nghị lớn làm người duyệt soát lâu | Guardrail thời gian duyệt | TB | Hộp duyệt nhóm theo thẻ; đo guardrail ở B3 | Mở |
| 4 | Liên kết cũ gãy | Người vận hành lạc | Thấp | Quy tắc 10 | Mở |

**B15.2 Open Risks (chưa có số)**

| # | Cái gì còn thiếu | Vì sao quan trọng | Ai xác nhận | Trạng thái |
|---|---|---|---|---|
| 1 | Baseline 4 KPI ở B3 | Đánh giá | PO OneID lấy số nền từ hàng chờ và Nhật ký (3 tháng trước revamp) trước khi chốt brief ở công ty; không có dữ liệu thì đo 1 tháng sau phát hành | Mở |
| 2 | Sự kiện phân tích trên portal | KPI thời gian thao tác | Tech lead | Mở |
| 3 | NFR hiệu năng portal | B9 | Tech lead | Mở |

**B15.3 Câu hỏi mở**

| # | Câu hỏi | Owner | Tác động | Đích |
|---|---|---|---|---|
| 1 | Mục nào đi qua giỏ? | Anh Hải | — | **Đã đóng 27/11:** mọi thứ, kể cả chấm điểm IDRS và form thu thập |
| 2 | Lý do khi gửi đề nghị theo luật nào? | Anh Hải | — | **Đã đóng 27/11:** bắt buộc, tối đa 300 như hiện nay |
| 3 | Mức sẵn sàng đăng nhập đặt ở đâu? | Anh Hải | — | **Đã đóng 27/11:** dòng tóm tắt ở Tổng quan, chi tiết trong mục Đăng nhập qua OneID |
| 4 | Giỏ được giữ bao lâu khi không gửi? | Tech lead | Quy tắc 5 | Hoãn tới khi viết brief |
| 5 | Lô "Thêm vào đề nghị" của mẫu cũ có lưu phía server không; lúc phát hành xử lý thế nào? | Tech lead | B8 | Hoãn tới khi viết brief |
| 6 | Tenant Ngưng sử dụng có được sửa cấu hình không? | Anh Hải / effective truth | Quy tắc 8 | **Đã đóng 10/12/2026:** được (quyết định 29) |
| 7 | Có hiện cho người khác thấy giỏ của người đang sửa không (Could 15)? | Anh Hải | Thấp | Hoãn |

### B16. Mã hiện có bị chạm (theo ảnh chụp 27/11 — kiểm lại toàn bộ ở công ty)

| Mã | Thao tác dự kiến | Sửa gì |
|---|---|---|
| SCREEN-063 | Sửa | Khung trang tenant: 4 tab, đầu trang, chip, thanh giỏ |
| AC-970 | Sửa | Băng điều kiện kích hoạt được thay bằng chip + checklist ở Tổng quan (PRD-A cũng chạm) |
| SCREEN-064, SCREEN-069 | Sửa | Nội dung chuyển sang tab Khởi chạy & kết nối và Trải nghiệm khách |
| SCREEN-066 | Sửa | Nội dung chuyển sang tab Khởi chạy & kết nối |
| SCREEN-065, US-059 | Sửa | Form thu thập chuyển vào tab Trải nghiệm khách, đi qua giỏ |
| US-112, FR-058 | Sửa | Sửa thông tin ứng dụng không còn gửi thẳng; đi qua giỏ |
| US-113, BR-096 | Dẫn chiếu | Avatar sửa qua giỏ |
| US-116, BR-101 | Sửa | Vị trí sửa Kiểu danh tính đổi sang Khởi chạy & kết nối |
| US-018, US-033 | Có thể sửa | Mẫu "Thêm vào đề nghị" theo trang được thay bằng giỏ chung |
| US-090, US-091, FR-051 | Có thể sửa | Nhận liên kết đi qua giỏ thay vì đề nghị riêng |
| US-080 | Sửa | Chấm điểm IDRS đi qua giỏ, tính vào luật 1 đề nghị mở |
| US-049 | Dẫn chiếu | Rút đề nghị, như PRD-A |
| DS-COMP-029 | Có thể sửa | Nhật ký: cột Sự kiện, đếm tham số (Should) |
| BR-014 | Chỉ dẫn chiếu | Duyệt hai người giữ nguyên |

Phạm vi đã đối chiếu pack DRAFT: chưa (Lab không truy cập repo).

## C. Việc phải làm ở công ty

### C1. Cần đối chiếu effective truth

| # | Điều gói đang giả định | Theo ảnh chụp ngày | Kiểm ở đâu | Nếu khác thì ảnh hưởng |
|---|---|---|---|---|
| 1 | Trang tenant có 6 tab như B4.1; hai mẫu sửa song song | 27/11 (UI QC) | QC; repo SCREEN-063…069 | B4.1, B16 |
| 2 | Đề nghị hiện nay gom lô theo trang; Nhận liên kết là đề nghị riêng | 27/11 (UI QC) | Repo US-018, FR-051; QC hàng chờ | Quy tắc 2, 7 |
| 3 | Toàn bộ mã PRD ở B1 và B16 | 27/11 | `docs/product` + proposal APPROVED sprint chưa seal | B16 |
| 4 | Đăng ký client OIDC có qua duyệt không | 27/11 (inventory ghi "Duyệt 2 người: Có") | Repo SCREEN-069 | Quy tắc 1, 17 (hành vi tạm: qua đề nghị cấu hình) |
| 5 | Luật độ dài lý do hiện tại cho từng loại hộp | 27/11 (P-17) | AC hiện có | B15.3 câu 2 |
| 6 | PERSONA, GLOSS cho "đề nghị", "Mức sẵn sàng" | — | `docs/product` | B12, B13 |
| 7 | Change pack DRAFT đang mở chạm SCREEN-063, US-112, US-116, FR-051 | — | `docs/sprint-v*/changes/` | B16 |
| 8 | Quy ước xưng hô trong câu chữ portal | — | AC câu chữ hiện có | B11 |
| 9 | **Ảnh hưởng chéo từ PRD-E2 v1.0** (C1 dòng 8 của PRD-E2), chưa áp vào gói này: tab Trải nghiệm khách thêm mục chỉ xem "Nội dung Mini App" (thay một phần Quy tắc 1); mục ngoài phạm vi `[scheduled luồng c]` nay đã có gói | Lab 03/12 | Gói PRD-E2 v1.0 | Quy tắc 1, B5 Ngoài phạm vi |
| 10 | Kiểm lại luật không trùng deeplink lúc Phê duyệt; trùng thì hệ thống chuyển Bị từ chối (Jarvis quyết theo uỷ quyền POC 03/12) | — | Repo, QC | Quy tắc 4, B11.34, B11.35 |
| 11 | Nhật ký có sự kiện "Hết hạn" | — | Repo DS-COMP-029 | Quy tắc 11, B11.29 |
| 12 | **Ảnh hưởng chéo lên PRD-C v1.2 (J4):** đề nghị cấu hình (gồm Cấu hình khởi chạy) có thêm chuyển Chờ duyệt → Bị từ chối do "Hệ thống" khi lúc Phê duyệt deeplink đã thuộc tenant khác; PRD-C Quy tắc 2 (vòng đời), Quy tắc 1 (thẻ) và Quy tắc 7, 9 cần ghi nhận người thực hiện "Hệ thống" cho Bị từ chối | Lab 03/12 | Gói PRD-C v1.2 | PRD-C Quy tắc 1, 2 |
| 13 | Công thức X1 (X > 100 × p lớn nhất) và việc chặn thêm vào giỏ khi không đạt; phiên bản tạo khi Phê duyệt đề nghị có dòng chấm điểm | 27/11 (QC: câu X1 trên hộp duyệt, bảng Các phiên bản) | Repo US-080, SCREEN-064 | Quy tắc 16 |
| 14 | Giá trị riêng của app lưu thế nào: cờ "đặt riêng" hay so với giá trị chung; ô "Số lần làm mới token" ứng với thông số nào ở Đăng nhập & phiên; app đặt riêng được những thông số nào của Thông số hệ thống và sửa ở đâu | 10/12/2026 (nguyên mẫu v22, feedback DS ứng dụng v13 dòng 2) | Repo UD-09; API cấu hình app | Quy tắc 18 |
| 15 | ECMP có API tra theo mã touchpoint trả điều khoản liên kết và 3 consent (dùng chung PRD-A C1 dòng 17) | — (anh chốt 12/12/2026) | Tài liệu tích hợp ECMP, tech lead | Quy tắc 19; không có API thì bỏ nút |

### C2. Ký hiệu cần thay bằng định danh thật

Không dùng ký hiệu thay định danh. Dữ liệu mẫu ở B10 (`cafe-demo`, `shop_demo`, anh Nam, chị Lan) là dữ liệu giả.

### C3. Câu hỏi chỉ trả lời được ở công ty

| # | Câu hỏi | Hỏi ai | Chặn gì |
|---|---|---|---|
| 1 | Một đề nghị cấu hình chứa được trường của mọi khu vực không? Công sức đổi từ lô theo trang sang giỏ chung? | Tech lead | Must 3, 4 |
| 2 | Giỏ lưu phía server theo người dùng × tenant: có sẵn chỗ lưu không, giữ bao lâu? | Tech lead | Must 5 |
| 3 | Portal có sự kiện phân tích để đo thời gian thao tác không? | Tech lead | KPI B3 |
| 4 | URL tab cũ đang được dẫn ở tài liệu, ticket nào? | Anh Hải tìm trên Confluence, Jira | Must 11 |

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
- [x] A5 mô tả đủ những gì nguyên mẫu chứng minh (MVP v2, v3, v4, v5; câu chữ đã duyệt, nghiệm thu 02/12/2026)
- [x] Không còn "chờ SA / chờ ECMP" trong kịch bản; chỗ đó nằm ở B15 hoặc C3
- [x] File tự đứng được: không "như đã bàn", sơ đồ mermaid, không nhúng ảnh
- [x] Câu hỏi chặn chốt gói đã đóng (còn câu 4–7 hoãn tới khi viết brief)

## Nguồn

- Feature inventory v1 — Việc cần xử lý & Ứng dụng (UI QC 27/11/2026), mục 4.2 Trang tenant và mục 5: `admin-portal-revamp/01-feature-inventory/admin-portal_feature-inventory_v1_viec-can-xu-ly_ung-dung.md`
- Enhancement — Tạo mới tenant & gom tab trang tenant v1 (27/11/2026), mục 4: `admin-portal-revamp/02-enhancement/tao-moi-tenant/enhancement_tao-moi-tenant_v1.md`
- Gói đề xuất PRD-A Tạo mới tenant v1.2 (99_ban-giao, 03/12/2026); nháp gốc `admin-portal-revamp/03-prd/2026-11-27_tao-moi-tenant_goi-de-xuat_NHAP.md`

## Nhật ký

| Ngày | Phiên bản | Thay đổi |
|---|---|---|
| 12/12/2026 | v0.29 | Anh final check MVP v27 "Đạt, chốt gói" (12/12/2026 19:52, phiếu Jarvis 23): bỏ nhãn Tạm thời ở quyết định 35–40 (40 theo phương án a); quyết định 41 mới (nhãn "Mã touchpoint ECMP", "Mã điều khoản ECMP" ở mọi nơi, tiêu đề "Sửa ECMP"); Quy tắc 19, B11.48, B10.7 đổi "Sửa ecmp" thành "Sửa ECMP"; A5 |
| 12/12/2026 | v0.28 | A5 MVP v27 (nghiệm thu Đạt vòng 1, 58/58); front matter nguyen_mau. Bản chốt v1.9 tạo từ nháp này, chờ anh final check |
| 12/12/2026 | v0.27 | Happy Hogan vòng 2 ĐẠT CÓ ĐIỀU KIỆN 96,25/100 (phiếu 20); sửa Q1: tách 10.7.15 thành 10.7.15, 10.7.15b, 10.7.15c. Điều kiện D2 (quyết định 40) vào lô final check v27 |
| 12/12/2026 | v0.26 | Sửa theo chấm Happy Hogan vòng 1 (73,75/100, phiếu 14): quyết định 40 mới (ECMP trả trống giữ giá trị lúc mở hộp, phương án (a), anh xác nhận riêng ở final check), quyết định 37 (sửa mã về giá trị lúc mở hộp), 38 bỏ phần dòng đổi sang trống; Quy tắc 19 viết lại; A3 hai dòng; tóm tắt; B8; B9 dòng mới; B10.7 tách và thêm (10.7.6b, 7b, 9b, 11b, 13–20); B11.48 dẫn B11.31; quyết định 35 dẫn uỷ quyền phiếu Jarvis 01 |
| 12/12/2026 | v0.25 | Anh chốt 12/12/2026 19:19 (phiếu Jarvis 11, PRD-A quyết định 60): nút Kiểm tra mã ở hộp sửa thẻ ECMP. Quyết định 34; 35–39 Tạm thời (Vision tự quyết theo uỷ quyền); Quy tắc 19; B5 dòng 22; B8; B10.7.1–10.7.12; B11.48; C1 dòng 15 |
| 10/12/2026 | v0.24 | Anh final check MVP v23 lúc 23:40 ("Đạt, đóng việc", phiếu Jarvis 43): duyệt B11.45–11.47, quyết định 33 và loại B |
| 10/12/2026 | v0.23 | MVP v23 nghiệm thu Đạt vòng 2: A5 ghi điều v23 chứng minh cho quyết định 33, Quy tắc 18 |
| 10/12/2026 | v0.22 | Phiếu Jarvis 32 (lời anh 10/12: "Thêm vào trang chi tiết app"), phiếu Vision 35 (Jarvis quyết phương án a 22:25): quyết định 33, Quy tắc 18 thẻ Tham số đặt riêng, Must/Should 21, B10.4.19–10.4.23, B11.45–11.47 (nháp), C1 dòng 14 |
| 10/12/2026 | v0.21 | Lời anh 10/12 12:18 (phiếu Jarvis 12): quyết định 32 (giữ đề nghị cấu hình khi Ngưng, theo PRD-A quyết định 51); vòng đời đề nghị cấu hình; A5 MVP v20 (nghiệm thu Đạt vòng 2) |
| 10/12/2026 | v0.20 | Feedback DS ứng dụng v13, Bảng 1 điểm 1, 2 (lời anh 10/12 11:00, phiếu Jarvis 01): quyết định 28 (nút Kích hoạt lại), 29 (tenant Ngưng sửa và gửi được, bỏ B11.37, đóng câu hỏi mở 6), 30 (hộp chặn Ngưng sử dụng có "Xem đề nghị", thay phần thông báo nổi của 26), 31 (Mã host không là điều kiện, theo PRD-A quyết định 47); Quy tắc 8; B10.4.5, 10.4.10, 10.4.11 sửa, 10.4.17, 10.4.18 thêm; B11.19 sửa, 11.37 bỏ, 11.44 thêm; A5 MVP v19 (nghiệm thu Đạt vòng 3) |
| 03/12/2026 | v0.19 | Chấm phần đổi UD-10 ĐẠT 90/100; sửa P1: cấp Client ID không thành (B11.43, 10.6.11), nút Đăng ký tắt khi đã có dòng; nguồn gốc ghi hành vi tạm |
| 03/12/2026 | v0.18 | UD-10: Quy tắc 17 Client OIDC và Application trên AuthOM; Đăng ký client qua đề nghị cấu hình là hành vi tạm `[ĐỐI CHIẾU]`; B10.6.8–10.6.10; B11.42 (theo phiếu Jarvis 13) |
| 03/12/2026 | v0.17 | Câu chữ rà câu chữ đợt 2 (`04-ui-ux/2026-12-03_ra-cau-chu_ket-qua.md`, Vision theo uỷ quyền POC; chờ anh duyệt ở review cuối): sửa B11.34; thêm B11.41 |
| 03/12/2026 | v0.16 | A5 ghi điều MVP v8 chứng minh cho Quy tắc 16 (biên bản chờ anh duyệt khi review cuối; Jarvis cho đi tiếp theo POC). Không đổi quy tắc, không chấm lại (gói đã hết 3 vòng; Jarvis đồng ý) |
| 03/12/2026 | v0.15 | Chấm phần đổi X1 ĐẠT 90/100. Sửa G1: nhãn cột "Phiên bản N (lúc gửi)" như QC; G2: các cột thêm của bảng Các phiên bản ghi là đề xuất của Vision, chờ anh xác nhận |
| 03/12/2026 | v0.14 | Đóng X1 (việc 2, phiếu Jarvis 03): Quy tắc 16 chấm điểm IDRS trong đề nghị cấu hình (kiểm X1, khối Chấm điểm IDRS, phiên bản, bảng Các phiên bản); Must mới; B10.6 (7 kịch bản); B11.38–11.40; C1 đối chiếu. Giữ hành vi hiện có, không thêm quyết định |
| 03/12/2026 | v0.13 | Chấm vòng 2 ĐẠT 100/100. Ghi chú: nguồn dẫn PRD-A v1.2; C1 dòng ảnh hưởng chéo J4 lên PRD-C |
| 03/12/2026 | v0.12 | Sửa theo chấm Happy Hogan vòng 1 (50/100): kiểm lại deeplink lúc Phê duyệt (Jarvis quyết theo uỷ quyền POC); JWKS lúc gửi (B11.6b, 11.33); ngoại lệ gửi lại và giỏ gắn đề nghị Bị trả lại (Quy tắc 3, B11.36); giỏ khi tenant Ngưng sử dụng (B11.37); Nhật ký thêm "Hết hạn"; 20 kịch bản mới hoặc tách; A5, thứ tự quy tắc và A4, nguồn; C1 hai dòng |
| 03/12/2026 | v0.11 | Vision rà trước theo 5 loại lỗi lặp của Happy Hogan, không đổi quyết định của anh: sơ đồ và bảng vòng đời giỏ thêm chuyển trạng thái (mở lại khi giỏ đã có dòng, gửi không thành); Quy tắc 15 (gửi không ghi được, hết phiên, bấm trùng, gộp khi mở lại; B11.30–B11.32); 6 kịch bản mới; tách 10.3.1, 10.3.5, 10.3.12; B15.2 ai lấy số nền; nguồn dẫn bản chốt |
