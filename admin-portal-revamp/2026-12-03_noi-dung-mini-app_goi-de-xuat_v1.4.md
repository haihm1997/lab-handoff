---
doc_type: goi-de-xuat-lab
template_version: v0.1 (27/11/2026)
chu_de: "PRD-E2 Nội dung Mini App — OneID Admin Portal revamp (SCREEN-041, SCREEN-042 theo ảnh chụp 27/11)"
phien_ban: v1.4
ngay: 2026-12-10
nguoi_chot: Hoàng Hải
trang_thai: "Đã chốt ở Lab theo lời anh 10/12/2026 11:00 và 12:18 (phiếu Jarvis 01, 12; nháp v0.10), chờ anh final check MVP v20"
anh_chup_nguon: "feature-inventory v1 (UI QC 27/11/2026: UD-18…UD-22, P-03, P-13, P-14, P-15); quét QC 28/11/2026; gói đã chốt ở Lab: PRD-A v1.0, PRD-B v1.0, PRD-C v1.1, PRD-E1 v1.0 (99_ban-giao); feedback DS ứng dụng v13 (08/12/2026); lời anh 10/12/2026"
dich_o_cong_ty: "OneID-phase0/<thư mục Admin portal revamp>/ → Discovery summary (phần A) + solution brief v0.2 (phần B)"
nguyen_mau: "admin-portal-revamp/04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v20.html (Ngưng sử dụng không huỷ đề nghị cấu hình, chỉ huỷ Kích hoạt; nghiệm thu Đạt 10/12/2026 vòng 2, chờ anh final check); admin-portal-revamp/04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v19.html (feedback DS ứng dụng v13: Kích hoạt lại, hộp chặn Ngưng sử dụng, lọc Chưa phát hành / Đã phát hành, đang tải, chưa có tenant, Mã host; nghiệm thu Đạt 10/12/2026 vòng 3, chờ anh final check); admin-portal-revamp/04-ui-ux/2026-12-03_tenant-phe-duyet-noi-dung-va-idrs_mvp_v8.html (biên bản chờ anh duyệt); trước đó admin-portal-revamp/04-ui-ux/2026-12-03_tenant-phe-duyet-va-noi-dung_mvp_v7.html (dựng tiếp trên MVP v6; nghiệm thu Đạt vòng 2, anh duyệt 03/12/2026)"
---

# Gói đề xuất — Nội dung Mini App (PRD-E2)

## 0. Tóm tắt (đọc trong 1 phút)

- **Vấn đề:** nội dung Mini App là chữ khách đọc ở 3 màn liên kết OneID, gồm màn khách đồng ý chia sẻ dữ liệu. Hộp duyệt phát hành hiện chỉ có một câu và không có Từ chối. Đề nghị phát hành không theo vòng đời tenant. Nội dung tách khỏi trang tenant và đánh số bằng hai hệ.
- **Cho ai:** Quản trị nội dung (soạn, gửi, duyệt), Cấu hình hệ thống (xem nội dung khi xem tenant).
- **Anh chốt ở Lab (03/12/2026):**
  - PA3: giữ menu riêng, thêm mục chỉ xem trong tab Trải nghiệm khách của trang tenant.
  - Hộp duyệt có bảng thay đổi theo màn và khối, kèm "Xem trước hai bản"; người duyệt có Phê duyệt · Trả lại · Từ chối.
  - Tenant Ngưng sử dụng: đề nghị phát hành không tự huỷ, vẫn Gửi duyệt được, theo bản gốc (quyết định 9; thay quyết định 3).
  - Bản đổi màn đồng ý mang huy hiệu Rủi ro cao.
  - Người vận hành chỉ thấy "Bản #N".
- **KPI chính:** tỷ lệ phát hành phải sửa lại trong 72 giờ. Guardrail: click link rate sau phát hành. Baseline `[CHƯA CÓ]`.
- **Đối chiếu lớn nhất ở công ty:**
  - app có đọc số `vX.Y.Z` không;
  - DPO về việc sửa chữ màn xác nhận chia sẻ;
  - kênh đẩy nội dung có báo lại "đã áp dụng" không;
  - ảnh hưởng chéo lên PRD-A và PRD-C đã chốt (C1).

## A. Khám phá (ở công ty chuyển thành Discovery summary)

### A1. Vấn đề

Nguồn: feature-inventory v1, UI QC ngày 27/11/2026 (UD-18…UD-21), quét QC 28/11/2026.

| Ai | Khi nào | Mất gì | Bằng chứng |
|---|---|---|---|
| Người duyệt (Quản trị nội dung, khác người gửi) | Mở đề nghị phát hành | Không thấy khối nào đổi, duyệt mù. Sai chữ ở màn đồng ý lên app trong 10 phút | Hộp duyệt chỉ có câu "Bản nháp #N sẽ thành bản đang phát hành vX.Y.Z; app thấy bản mới trong vòng 10 phút sau khi duyệt" (P-03) |
| Người duyệt | Không muốn phát hành bản này | Chỉ có Trả lại, không đóng được đề nghị | Hộp QC chỉ có Trả lại, Duyệt |
| Quản trị nội dung, Cấu hình hệ thống | Tenant bị Ngưng sử dụng khi có đề nghị phát hành đang chờ | Không có luật: đề nghị vẫn duyệt được cho app đã dừng | Luật tự huỷ khi ngưng chỉ phủ đề nghị cấu hình và Kích hoạt |
| Quản trị nội dung, hỗ trợ | Khách báo lỗi, cần biết bản nào đang chạy | Hai hệ số "Bản #N" và "vX.Y.Z"; "bởi" là người duyệt nhưng bảng ghi người tạo khác; người hiện bằng mã | P-14, P-05 |
| Cấu hình hệ thống | Xem tenant trước khi Kích hoạt hay khi xử lý sự cố | Phải sang menu khác mới biết nội dung của tenant | Trang tenant không có mục nội dung |
| Quản trị nội dung | Soạn bản | Khối "không nên dùng ở màn này" vẫn gửi được; câu "4 màn" sai (trình soạn có 3); hai nhóm chip lẫn nhau | P-13, P-15 |

- **Vấn đề gốc:** phát hành nội dung chưa nằm trong hợp đồng đề nghị chung (thẻ loại, thân hộp, thao tác, tự huỷ) và chưa gắn với tenant (chỗ đặt, trạng thái tenant, cách đánh số bản).

### A2. Phương án

| # | Phương án | Ưu | Nhược | Tham khảo sản phẩm tương tự | Chọn / Loại |
|---|---|---|---|---|---|
| 1 | Giữ menu riêng, chỉ sửa trong menu | Rẻ, không sửa gói khác | Không giải việc nội dung tách khỏi tenant | Quy trình publish riêng của các headless CMS | Loại: chỉ giải một nửa vấn đề gốc |
| 2 | Tab thứ 5 "Nội dung Mini App" trong trang tenant, bỏ menu riêng | Một chỗ cho mỗi tenant | Sửa nhiều gói đã chốt; một trang có hai cơ chế (giỏ và bản nháp); Quản trị nội dung phải vào trang đầy cấu hình | Trang app gom mọi thứ trong các console phát hành ứng dụng | Loại: chi phí cao, dễ nhầm giỏ, lấn phân quyền |
| 3 | Giữ menu riêng + mục chỉ xem "Nội dung Mini App" trong tab Trải nghiệm khách của trang tenant | Giải việc tách khỏi tenant; phân quyền gọn; không lẫn giỏ | Vẫn hai nơi; sửa nhỏ PRD-B | Trang đối tượng có thẻ tóm tắt dẫn sang công cụ chuyên dụng | **Chọn** (quyết định 2) |

Tham khảo là kiến thức chung, chưa tra link.

### A3. Checklist và phản biện

**Checklist:**

| Mục | Kết quả | Ghi chú |
|---|---|---|
| Dữ liệu cá nhân | Pass | Nội dung là chữ, ảnh tĩnh; không có dữ liệu khách. Danh sách app ở màn chọn ứng dụng liên kết do hệ thống sinh, không do trình soạn (suy luận, C1) |
| Consent | Có điều kiện | Màn xác nhận chia sẻ và sheet điều khoản là chỗ khách đồng ý. Câu cho DPO ở C3. Trong lúc chờ: Rủi ro cao (quyết định 5) |
| Khách rút lại | Pass | Không đổi cơ chế rút |
| Chuyển giữa pháp nhân | Có điều kiện | Chữ màn xác nhận chia sẻ phải khớp pháp nhân nhận; người duyệt thấy đoạn này trong bảng thay đổi |
| Phụ thuộc hệ thống | Có điều kiện | Kênh đẩy nội dung tới app (10 phút). Lỗi thì trang ghi "Đang chạy" mà app chưa nhận. C1, C3 |
| Lộ tài khoản ở app khác (nguyên tắc số 5 của BRD) | Có điều kiện | Trình soạn không có khối liệt kê app theo dữ liệu khách. Đối chiếu ở công ty |
| KPI chính, guardrail, cách đo | Pass (chưa đo được) | B3 |

**Phản biện 5 góc (PA3):**

| Góc | Rủi ro | Cách kiểm chứng rẻ nhất |
|---|---|---|
| Người vận hành | Bảng theo khối chưa cho thấy cảm giác đọc trên điện thoại | Nguyên mẫu có cả bảng lẫn "Xem trước hai bản"; anh thử duyệt một bản đổi màn xác nhận chia sẻ |
| Kỹ thuật | So theo khối cần mã khối ổn định giữa hai bản (nhân bản, kéo thả có giữ mã không) | Hỏi tech lead; không ổn định thì so theo vị trí, chấp nhận "xoá + thêm" thay cho "sửa" |
| Pháp lý | Sửa màn đồng ý không qua DPO; khách đã đồng ý theo câu cũ | Câu DPO ở C3; tạm dùng Rủi ro cao |
| Vận hành | Tự huỷ làm mất công nếu tenant chỉ ngưng tạm; khoá bản khi Chờ duyệt buộc phải Rút để sửa | Tự huỷ chỉ đóng đề nghị, bản về Bản nháp; khoá bản là cái giá để duyệt đúng cái đã xem |
| Chi phí và thời gian | Sửa PRD-A, PRD-B, PRD-C đã chốt | Sửa nhỏ, ghi đối chiếu ở C1; không sửa bản chốt ở Lab |

**Kết luận khả thi:** Có điều kiện:
- app có đọc `vX.Y.Z` không;
- DPO trả lời về sửa chữ màn xác nhận chia sẻ;
- kênh đẩy nội dung có báo lại "đã áp dụng" không.

Cả ba đối chiếu ở công ty.

### A4. Quyết định đã chốt ở Lab

| # | Ngày | Quyết định | Lý do |
|---|---|---|---|
| 1 | 03/12/2026 | Chốt vấn đề và vấn đề gốc (A1) | — |
| 2 | 03/12/2026 | PA3: giữ menu "Nội dung Mini App"; tab Trải nghiệm khách của trang tenant thêm mục "Nội dung Mini App" chỉ xem. Nội dung ngoài giỏ và ngoài luật 1 đề nghị mở. **Thay một phần PRD-B Quy tắc 1** | Giải việc tách khỏi tenant mà không lấn phân quyền |
| 3 | 03/12/2026 | Ngưng sử dụng được Phê duyệt thì đề nghị phát hành đang chờ tự "Đã huỷ" (người ghi "Hệ thống"), bản về Bản nháp. Tenant Ngưng sử dụng: soạn, lưu nháp được; Gửi duyệt tắt. **Đã thay bởi quyết định 9** | Thống nhất luật tự huỷ của PRD-A quyết định 15 |
| 4 | 03/12/2026 | Thân hộp duyệt: bảng thay đổi theo màn và khối + khối đặc thù "Xem trước hai bản". Thao tác: Phê duyệt · Trả lại · Từ chối. Từ chối đưa bản vào Lưu trữ, nhãn "Bị từ chối" | Giải P-03; thống nhất bảng thẻ PRD-C |
| 5 | 03/12/2026 | Bản có thay đổi ở Màn xác nhận chia sẻ hoặc Sheet điều khoản mang huy hiệu Rủi ro cao, Phê duyệt qua hộp xác nhận | Màn khách đồng ý; chờ DPO |
| 6 | 03/12/2026 | Người vận hành chỉ thấy "Bản #N"; `vX.Y.Z` chỉ còn trong Lịch sử phát hành, nhãn "Mã phát hành" | Giải P-14 |
| 7 | 03/12/2026 | Giữ cột "Nội dung Mini App" ở Danh sách ứng dụng: "Bản #N" / "Chưa phát hành" + chấm "Có bản nháp". Nội dung không là điều kiện kích hoạt hay lên danh mục | Không sửa checklist khi chưa có bằng chứng |
| 8 | 03/12/2026 | Khối "không nên dùng ở màn này": cảnh báo khi soạn, chặn Gửi duyệt và liệt kê khối vi phạm | Giải P-15 |
| 9 | 10/12/2026 | **Thay quyết định 3 (theo bản gốc):** Ngưng sử dụng được Phê duyệt không huỷ đề nghị phát hành nội dung; tenant Ngưng sử dụng vẫn soạn, lưu nháp và Gửi duyệt được; người duyệt xử lý như tenant Hoạt động. Hộp Ngưng sử dụng không liệt kê đề nghị phát hành. Bỏ Must 7, câu B11.6, 11.12, 11.17 | Bản gốc không có luật tự huỷ (A1: đề nghị vẫn duyệt được cho app đã dừng). Ngưng sử dụng không còn là trạng thái cuối (PRD-A quyết định 46, Kích hoạt lại). Lời anh 10/12/2026 11:00 (phiếu Jarvis 01, Bảng 1 điểm 1). Chi tiết: Jarvis chốt 10/12/2026 (phiếu Vision 02, dòng 3) |

Anh Hải chốt cả 8 quyết định ngày 03/12/2026, theo đề xuất trong file khám phá.

**Vision quyết theo uỷ quyền của anh.** Lời anh ngày 03/12/2026 14:54: "đây mới chỉ là bản POC. những câu hỏi mà em có thông tin có thể tự quyết được thì anh cho phép em quyết. THực hiện đi". Các điểm dưới đây không phải quyết định của anh; anh có thể đổi khi chốt gói.

| # | Điểm | Vision quyết | Căn cứ |
|---|---|---|---|
| U1 | Lần phát hành đầu | Luôn Rủi ro cao (Quy tắc 1) | Lần đầu liệt kê mọi khối, gồm Màn xác nhận chia sẻ; cùng lý do quyết định 5 |
| U2 | Thay bản nháp đang Bị trả lại khi Dùng lại | Đề nghị bị trả lại đóng thành "Đã rút" (Quy tắc 3) | Mỗi app một bản nháp; không để đề nghị mồ côi |
| U3 | "Có bản nháp" ở bộ lọc | Gồm Bản nháp, Chờ duyệt, Bị trả lại (Quy tắc 7) | Định nghĩa bản nháp ở Quy tắc 3 |
| U4 | Luật màn của trình soạn | Không định nghĩa trong gói; đối chiếu ở công ty (C1 dòng 11) | Không có nguồn |
| U5 | Bị trả lại có hết hạn không | Theo PRD-C, đang `[CHƯA CÓ]`; ghi B15 | PRD-C v1.1 Quy tắc 2 (Timeout) |
| U6 | Tên trạng thái bản đang dùng | Một tên "Đang chạy" ở bộ lọc, cột, nhãn (Quy tắc 7) | Thẻ Đang chạy đã dùng tên này (quyết định 6, P-14) |
| U7 | Hai người cùng sửa bản nháp | Người lưu sau thấy cảnh báo, không ghi đè (Quy tắc 3) | Hệ quả của J2; giữ công soạn của người lưu trước |

**Jarvis quyết theo uỷ quyền POC của anh, chờ anh xác nhận** (phiếu điều phối 09, 03/12/2026 15:51; căn cứ cùng lời uỷ quyền ở trên). Hai điểm này Giám khảo đánh dấu "cần anh quyết".

| # | Điểm | Jarvis quyết | Căn cứ |
|---|---|---|---|
| J1 | Phê duyệt trên dòng với loại Nội dung | Bỏ. Dòng chỉ có Xem và Từ chối; Phê duyệt chỉ trong hộp, sau khi bảng thay đổi đã hiện (Quy tắc 1) | Vấn đề gốc là duyệt mù (A1); đổi một phần PRD-C Quy tắc 3 cho loại này (C1 dòng 6) |
| J2 | Bản nháp của ai | Của app: mọi Quản trị nội dung sửa, lưu, gửi, thay được; mỗi sự kiện ghi tên người làm. Rút chỉ người gửi. Người duyệt khác người gửi (BR-014 như PRD-C) | Mỗi app một bản nháp (Quy tắc 3); nhất quán PRD-C. Luật chặt hơn (khác cả người đã sửa bản) ghi B15 dòng 10 |

### A5. Nguyên mẫu đã chứng minh gì

**MVP v20** (`2026-12-10_admin-portal-gop-day-du_mvp_v20.html`; dựng tiếp v19; nghiệm thu độc lập Đạt vòng 2, 10/12/2026, biên bản `04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v20_nghiem-thu.md`; chờ anh final check) chứng minh quyết định Ngưng không huỷ đề nghị cấu hình:
- B10.5.1, 10.5.2: hộp Ngưng Trà Demo không có khối liệt kê; sau duyệt Bản #5 và đề nghị cấu hình đều giữ nguyên.

**MVP v19** (`2026-12-10_admin-portal-gop-day-du_mvp_v19.html`; dựng tiếp v18; nghiệm thu độc lập Đạt vòng 2, 10/12/2026, biên bản `04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v19_nghiem-thu.md`; chờ anh final check) chứng minh phần feedback DS ứng dụng v13:
- Quyết định 9: Phở Demo (Ngưng sử dụng) Gửi duyệt bấm được và tạo đề nghị phát hành Chờ duyệt. Hộp Ngưng sử dụng của Trà Demo không liệt kê Bản #5; Phê duyệt Ngưng sử dụng thì đề nghị cấu hình Đã huỷ, Bản #5 vẫn Chờ duyệt và duyệt được sau đó.

**MVP v7** (`2026-12-03_tenant-phe-duyet-va-noi-dung_mvp_v7.html`): dựng tiếp trên MVP v6, dữ liệu giả ở B13. Nghiệm thu độc lập Đạt ở vòng 2, 03/12/2026: 33 ca theo B10.1–B10.6 của gói v0.3, 0 lỗi JS, 0 request mạng. Các kịch bản thêm từ v0.4 (10.2.6–10.2.12, 10.3.9–10.3.16, 10.4.6–10.4.8, 10.5.4–10.5.7, 10.6.6) chưa chạy trên nguyên mẫu. Vòng 1 trả lại một lỗi về hạn còn lại; vòng 2 đã sửa. Anh Hải duyệt biên bản ngày 03/12/2026.

- **Danh sách Nội dung Mini App:**
  - Câu mô tả ghi "3 màn".
  - Thanh lọc một hàng: ô tìm, hai dropdown "Tình trạng nội dung" và "Trạng thái tenant", số đếm nằm trong lựa chọn.
  - Cột: Ứng dụng · Đang chạy · Bản nháp · Số bản · Cập nhật gần nhất.
  - Lọc không ra: "Không có ứng dụng nào.".
- **Trang nội dung:**
  - Đường dẫn "Nội dung Mini App › tên app" và liên kết "Mở trang tenant".
  - Thẻ Đang chạy ghi "Bản #3 · Phê duyệt bởi chị Thu lúc 15:00 28/11/2026". Thẻ Bản nháp đổi theo trạng thái bản.
  - Khối "Đề nghị đang mở" có Xem; chỉ người gửi thấy Rút. Hạn còn lại khớp với hàng chờ và hộp.
  - Tab Các bản có cột Người soạn và nút "Dùng lại bản này".
  - Tab Lịch sử phát hành: Mã phát hành chỉ có ở dòng Phê duyệt. Không chỗ nào khác hiện `vX.Y.Z`.
- **Trình soạn:**
  - 3 màn, Sheet điều khoản và khung xem trước điện thoại.
  - Hộp gửi có lý do bắt buộc, tối đa 300 ký tự, có bộ đếm. Lý do trống hoặc chỉ có khoảng trắng thì không gửi được.
  - Có khối vi phạm thì không mở hộp gửi: một băng liệt kê khối vi phạm, bấm vào thì nhảy tới khối.
  - Bản giống bản đang chạy: Gửi duyệt tắt, kèm câu báo. Tenant Ngưng sử dụng vẫn Gửi duyệt được (quyết định 9).
  - Bản Chờ duyệt chỉ xem được.
- **Hộp duyệt** (khung chung của PRD-C):
  - Dòng phụ "Bản #4 thay Bản #3 đang chạy".
  - Bảng Màn · Khối · Hiện tại · Mới, chỉ có các màn có thay đổi; có "Đã xoá" và "Vị trí N → M".
  - Câu hiệu lực 10 phút.
  - "Xem trước hai bản" mở hai khung "Bản đang chạy" và "Bản đề nghị", có chọn màn, khối đổi có viền tô.
  - Lần phát hành đầu: bảng 3 cột, chỉ có một khung xem trước.
  - Bản đổi Sheet điều khoản, và mọi lần phát hành đầu: huy hiệu Rủi ro cao, Phê duyệt phải qua hộp xác nhận có câu B11.9.
- **Vòng đời bản:**
  - Phê duyệt: bản cũ vào Lưu trữ.
  - Trả lại rồi Gửi lại: giữ cùng một đề nghị.
  - Từ chối: bản vào Lưu trữ với nhãn "Bị từ chối".
  - Rút, Hết hạn: bản về Bản nháp.
  - Dùng lại: tạo bản mới. Đã có bản nháp thì hỏi có thay không; đang Chờ duyệt thì nút tắt.
- **Ngưng sử dụng (X2):** từ 10/12/2026 Ngưng sử dụng không huỷ đề nghị phát hành (quyết định 9, theo bản gốc). Hộp Ngưng sử dụng chỉ nhắc đề nghị Kích hoạt sẽ bị huỷ (PRD-A B11.11, quyết định 51); đề nghị cấu hình cũng giữ nguyên như đề nghị phát hành.
- **Trang tenant và Danh sách ứng dụng:**
  - Mục "Nội dung Mini App" ở cuối tab Trải nghiệm khách, có trong mục lục, chỉ xem.
  - "Soạn nội dung" chỉ hiện khi app chưa có bản nào và người xem là Quản trị nội dung.
  - Khối "Đề nghị đang mở" ở tab Tổng quan không có đề nghị phát hành.
  - Cột Nội dung Mini App ở Danh sách ứng dụng ghi "Bản #3 · Có bản nháp" hoặc "Chưa phát hành".
- **Hồi quy so với v6:** 79/102 màn dựng sẵn và 52/75 bước "Chạy trọn luồng" giống từng ký tự. Mọi chỗ khác đều thuộc 5 nhóm thay đổi mà hợp đồng cho phép.

**MVP v8** (`2026-12-03_tenant-phe-duyet-noi-dung-va-idrs_mvp_v8.html`, dựng tiếp từ v7; nghiệm thu Đạt vòng 2, 03/12/2026; **biên bản chờ anh duyệt khi review cuối**, Jarvis cho đi tiếp theo uỷ quyền POC): chứng minh các luật thêm sau v7.
- Hàng chờ: dòng loại Nội dung chỉ có "Xem", "Từ chối"; loại khác giữ Phê duyệt (J1).
- Người gửi lần gần nhất: người Gửi lại có Rút, tab Của tôi; người gửi trước duyệt được (J2).
- Hai người cùng sửa: Lưu nháp, Gửi duyệt sau khi người khác vừa lưu không ghi đè, câu B11.24, nội dung đang gõ còn; bản vừa Chờ duyệt thì Lưu nháp bị từ chối (U7). Sửa khối ghi vào bản làm việc, chỉ Lưu nháp và Gửi duyệt mới ghi vào bản nháp.
- Mất kết nối khi lưu, gửi: câu B11.22, giữ nội dung và lý do; câu sau Phê duyệt B11.20; người gửi khi hết hạn B11.23.
- Dùng lại, nhãn "Bị thay", thay bản Bị trả lại (đề nghị cũ "Đã rút", hộp B11.10 biến thể); lọc "Đang chạy", "Đã có nội dung".
- (Bỏ 10/12/2026, quyết định 9) Ngưng sử dụng không còn huỷ đề nghị phát hành.
- Kịch bản 10.3.13 dựng bằng hai vai trò: chị Thu thấy dòng Nội dung không có Phê duyệt; chị Lan thấy dòng loại tenant vẫn có Phê duyệt.

**Chưa chứng minh:**
- Kéo thả, nhân bản khối.
- Luật màn thật của trình soạn: nguyên mẫu dùng luật ví dụ (C1 dòng 11).
- Câu chữ: đã rà đợt 2 (03/12), chờ anh duyệt; câu mới chưa áp vào nguyên mẫu tới khi Dum-E sửa v8.
- Các luật thêm sau MVP v7: đã dựng ở MVP v8 (trên).

## B. Nháp gần solution brief (khung v0.2)

### B1. Executive Summary

Revamp phần Nội dung Mini App của OneID Admin Portal để người duyệt thấy rõ mình đang phát hành gì trước khi chữ lên app. Đề nghị phát hành theo hợp đồng đề nghị chung (thẻ loại, khung hộp, thao tác, tự huỷ khi tenant ngưng). Bản nội dung dùng một cách đánh số. Trang tenant cho thấy nội dung đang chạy. Trình soạn 3 màn giữ nguyên, chỉ thêm luật chặn gửi.

### B2. Problem Statement

Người quản trị nội dung và người duyệt đang phát hành chữ khách đọc ở 3 màn liên kết OneID, gồm cả màn khách đồng ý chia sẻ dữ liệu. Thế nhưng hộp duyệt không cho thấy khối nào thay đổi, và người duyệt không có Từ chối. Đề nghị phát hành nằm ngoài vòng đời tenant, nên khi tenant bị Ngưng sử dụng nó vẫn có thể được duyệt. Nội dung tách khỏi trang tenant và đánh số bằng hai hệ, khiến người vận hành không chắc bản nào đang chạy. Hệ quả là sai chữ ở màn đồng ý có thể lên app trong 10 phút sau một lần duyệt mù.

### B3. Goals & Success Metrics

| Chỉ số | Loại | Cách tính | Nguồn | Baseline | Target | Mốc | Người sở hữu | Đã đo được chưa |
|---|---|---|---|---|---|---|---|---|
| Tỷ lệ phát hành phải sửa lại nhanh | Chính | Số lần phát hành có lần phát hành khác cho cùng app trong 72 giờ sau ÷ tổng số lần phát hành | Lịch sử phát hành | `[CHƯA CÓ]` | `[CHƯA CÓ]` (đặt sau 1 tháng đo) | 1 tháng sau phát hành | PO OneID | Chưa |
| Thời gian từ gửi tới quyết định (trung vị) | Phụ | Lúc Phê duyệt / Trả lại / Từ chối − lúc gửi, loại Phát hành nội dung | Hàng chờ | `[CHƯA CÓ]` | Không tăng so với trước revamp | 1 tháng | PO OneID | Chưa |
| Click link rate sau phát hành | Guardrail | Tỷ lệ hoàn tất liên kết 7 ngày sau so với 7 ngày trước mỗi lần phát hành, theo app | Sự kiện liên kết (cây KPI OneID, chỉ số chính ≥ 85%) | `[CHƯA CÓ]` | Không giảm quá `[CHƯA CÓ]` điểm % | Mỗi lần phát hành | PO OneID | Chưa (OneID chưa có nguồn số liệu) |
| Đề nghị phát hành còn chờ trên tenant Ngưng sử dụng: **bỏ 10/12/2026** (quyết định 9, đề nghị này hợp lệ theo bản gốc) | — | — | — | — | — | — | — | — |

### B4. Business & Process Flows

**AS-IS (theo ảnh chụp 27/11):** Quản trị nội dung mở menu Nội dung Mini App, chọn app, soạn bản nháp 3 màn, bấm Gửi duyệt (không có lý do). Đề nghị vào hàng chờ chung. Người duyệt mở hộp có một câu, chọn Trả lại hoặc Duyệt. Duyệt thì app thấy bản mới trong 10 phút. Trạng thái tenant không ảnh hưởng.

**TO-BE:**

```mermaid
flowchart TD
  S[Quản trị nội dung<br/>trang nội dung của app] --> E[Trình soạn 3 màn<br/>Bản nháp #N]
  E -->|Gửi duyệt| K{Khối vi phạm luật màn?}
  K -->|Có| X[Chặn gửi, câu báo]
  K -->|Không| L[Hộp gửi: lý do ≤ 300]
  L --> Q[Hàng chờ chung<br/>thẻ Phát hành nội dung<br/>Rủi ro cao nếu đổi màn đồng ý]
  Q --> H[Hộp chi tiết khung chung<br/>bảng Màn · Khối · Hiện tại · Mới<br/>Xem trước hai bản]
  H -->|Phê duyệt| R[Bản #N Đang chạy<br/>bản cũ Lưu trữ]
  H -->|Trả lại| B[Bị trả lại → sửa, gửi lại]
  H -->|Từ chối| T[Bản #N Lưu trữ · Bị từ chối]
  R --> P[Trang tenant, tab Trải nghiệm khách<br/>mục Nội dung Mini App chỉ xem]
```

### B5. Product Scope

| # | Tính năng | MoSCoW | Vai trò | Kịch bản |
|---|---|---|---|---|
| 1 | Thẻ loại "Phát hành nội dung Mini App" đủ cột (Quy tắc 1) | Must | Mọi vai trò | B10.3 |
| 2 | Thân hộp duyệt: bảng thay đổi theo màn và khối, lần phát hành đầu (Quy tắc 2) | Must | Quản trị nội dung | B10.3.1, 10.3.2 |
| 3 | Xem trước hai bản trong hộp (Quy tắc 2) | Should | Quản trị nội dung | B10.3.3 |
| 4 | Phê duyệt · Trả lại · Từ chối; Rủi ro cao khi đổi màn đồng ý (Quy tắc 1, 3) | Must | Quản trị nội dung | B10.3.4–10.3.8 |
| 5 | Vòng đời bản: một bản nháp mỗi app, khoá khi Chờ duyệt, Rút, Hết hạn, Dùng lại (Quy tắc 3) | Must | Quản trị nội dung | B10.4 |
| 6 | Gửi duyệt có lý do; chặn khi có khối vi phạm (tenant Ngưng sử dụng không chặn, quyết định 9) (Quy tắc 4, 6) | Must | Quản trị nội dung | B10.2 |
| 7 | Tự huỷ khi tenant Ngưng sử dụng được Phê duyệt: **bỏ 10/12/2026** (quyết định 9) `[rejected]` | — | — | B10.5 |
| 8 | Một hệ số "Bản #N"; "Phê duyệt bởi"; người hiện bằng tên (Quy tắc 5) | Must | Mọi vai trò | B10.1.2 |
| 9 | Danh sách nội dung: hai bộ lọc riêng, câu "3 màn" (Quy tắc 7) | Should | Mọi vai trò | B10.1.1 |
| 10 | Trang nội dung: khối đề nghị đang mở, liên kết về trang tenant, Lịch sử phát hành theo tên sự kiện chung (Quy tắc 8) | Must | Mọi vai trò | B10.1.3, 10.4 |
| 11 | Mục chỉ xem trong tab Trải nghiệm khách của trang tenant (Quy tắc 9) | Must | Mọi vai trò | B10.6.1–10.6.3 |
| 12 | Cột Nội dung Mini App ở Danh sách ứng dụng (Quy tắc 10) | Should | Mọi vai trò | B10.6.4 |

**Ngoài phạm vi:**

| Nội dung | Nhãn | Lý do |
|---|---|---|
| Gợi ý đoạn "Về đối tác"; cấu hình màn giới thiệu trên host app (UD-22) | `[scheduled Backlog]` | Backlog #10, #11 theo ảnh chụp 27/11 |
| Cấu hình ưu đãi (UD-23) | `[scheduled Backlog]` | PRD nguồn còn DRAFT |
| Đổi trình soạn (vùng, khối, kéo thả, sheet điều khoản) | `[rejected]` | Giữ nguyên, chỉ thêm luật chặn gửi |
| Hàng chờ, khung hộp, hộp lý do, hộp xác nhận Rủi ro cao | Thuộc PRD-C | Gói này chỉ điền dòng thẻ và thân hộp |
| Lên lịch phát hành, phát hành theo nhóm app | `[rejected]` | Không có trong inventory, không có điểm đau |
| Bước thi hành có trạng thái "Đã áp dụng" | `[scheduled sau đối chiếu]` | Tuỳ kênh đẩy nội dung có báo lại không (C1) |

### B6. Assumptions & Constraints

**Giả định:**
- Mỗi khối trong trình soạn có mã ổn định giữa hai bản (C1).
- Kênh đẩy nội dung đưa bản mới tới app trong 10 phút sau Phê duyệt, theo câu trên hộp QC 27/11 (C1).
- Hạn chờ duyệt 7 ngày như các thẻ khác (C1).

**Ràng buộc kế thừa** (gói đã chốt ở Lab, PRD-C v1.1):

| PRD-C | Áp thế nào |
|---|---|
| Quy tắc 1 Bảng thẻ loại | Gói này điền dòng Nội dung (Quy tắc 1 dưới đây) |
| Quy tắc 2 Vòng đời và bộ chữ trạng thái | Áp nguyên: Chờ duyệt · Bị trả lại · Đã duyệt · Bị từ chối · Đã rút · Đã hết hạn · Đã huỷ cho **đề nghị**. Trạng thái của **bản** (Quy tắc 3) là bộ riêng, không thay bộ chữ đề nghị |
| Quy tắc 3 Hàng chờ và ba tab | **Khác hai điểm:** (1) loại Nội dung trên dòng chỉ có "Xem" và "Từ chối", không có "Phê duyệt" (J1); (2) tab Của tôi và tab Chờ duyệt xét theo **người gửi của lần gửi gần nhất**: ai Gửi lại thì đề nghị sang tab Của tôi của người đó và rời tab Chờ duyệt của người đó; người gửi lần trước thấy lại đề nghị ở tab Chờ duyệt (J2) |
| Quy tắc 4 Sắp xếp, lọc, tìm, hạn | Áp nguyên; nhóm Nội dung có một loại |
| Quy tắc 5 Hộp khung chung | Áp khung; phần Thay đổi và khối đặc thù theo Quy tắc 2 dưới đây. **Khác:** chân hộp "người gửi" là người gửi của lần gửi gần nhất (câu B11.5, nút Rút); lịch sử ghi tên người ở mỗi lần Gửi lại. Đầu hộp "Người gửi" hiện người gửi lần gần nhất (J2) |
| Quy tắc 6 Hộp lý do | Áp cho Trả lại, Từ chối, Rút do người bấm. **Khác:** khi Quản trị nội dung thay bản nháp đang Bị trả lại (Quy tắc 3), đề nghị đóng thành "Đã rút" do người thay thực hiện, lý do hệ thống ghi "Thay bằng bản nháp mới.", không qua hộp lý do; người thay có thể không phải người gửi (U2, J2) |
| Quy tắc 7 Xác nhận Rủi ro cao | Áp nguyên; câu riêng B11.9 |
| Quy tắc 8 Góc người gửi | Áp, **khác hai điểm:** không có "Mở lại để sửa" về giỏ (Bị trả lại sửa thẳng bản nháp, nút "Gửi lại"); "người gửi" là người gửi của lần gửi gần nhất (J2) |
| Quy tắc 9 Hai người cùng xử lý | Áp nguyên |
| Quy tắc 10, 11 (ca, thi hành) | Không áp |

Ràng buộc khác: luật lý do (gửi bắt buộc ≤ 300; Trả lại, Từ chối, Rút 10–1000); luật tự huỷ khi ngưng (PRD-A quyết định 15, 51: chỉ đề nghị Kích hoạt); duyệt hai người (BR-014 theo ảnh chụp 27/11), "người khác" là khác người gửi (J2).

**Quy tắc 1 — Thẻ loại "Phát hành nội dung Mini App"** (điền dòng Nội dung của bảng thẻ PRD-C Quy tắc 1)

| Cột của thẻ | Giá trị |
|---|---|
| Nhóm · Loại | Nội dung · Phát hành nội dung Mini App |
| Đối tượng | Bản nội dung của tenant ("<tên tenant> · Bản #N") |
| Gửi · Duyệt | Quản trị nội dung · Quản trị nội dung (người khác người gửi) |
| Thao tác người duyệt | Phê duyệt · Trả lại · Từ chối. **Trên dòng hàng chờ chỉ có Xem và Từ chối**; Phê duyệt chỉ trong hộp chi tiết (J1) |
| Rủi ro | Thường; **Cao** khi bảng thay đổi có ít nhất một dòng ở Màn xác nhận chia sẻ hoặc Sheet điều khoản. Lần phát hành đầu liệt kê mọi khối nên luôn là Cao |
| Hạn | 7 ngày tính từ lúc Gửi duyệt; Gửi lại tính lại từ lúc gửi lại (PRD-C Quy tắc 8) [ĐỐI CHIẾU]. Bị trả lại có hết hạn không: theo PRD-C, `[CHƯA CÓ]` (B15) |
| Luật 1 đề nghị mở | Không |
| Tự huỷ khi tenant Ngưng sử dụng | **Không** (quyết định 9, theo bản gốc) |
| Thi hành | Không [ĐỐI CHIẾU] |
| Khối đặc thù | "Xem trước hai bản" (Quy tắc 2) |
| Quy mô (cột hàng chờ) | Trống (PRD-C quyết định 17) |
| Ai xem | Mọi vai trò mở được hàng chờ |

- Nguồn: quyết định 4, 5; U1 (lần phát hành đầu); J1; hạn theo PRD-C Quy tắc 2, 8. Kịch bản: B10.3.

**Quy tắc 2 — Thân hộp duyệt phát hành**
- Khung chung PRD-C Quy tắc 5 giữ nguyên. Gói này quy định phần "Thay đổi" và "Khối đặc thù".
- **Đầu hộp:** dòng phụ "Bản #N thay Bản #M đang chạy" (B11.7). Không ghi `vX.Y.Z`.
- **Thay đổi:** bảng 4 cột Màn · Khối · Hiện tại · Mới.
  - Hàng nhóm theo màn, thứ tự: Màn giới thiệu · Màn xác nhận chia sẻ · Màn chọn ứng dụng liên kết · Sheet điều khoản. Màn không đổi thì không có hàng nhóm.
  - Mỗi dòng một khối, tên khối theo trình soạn (ví dụ "Tiêu đề đầu màn").
  - Khối thêm: Hiện tại trống. Khối xoá: Mới ghi "Đã xoá". Đổi thứ tự: Mới ghi "Vị trí 2 → 3". Sửa: hiện nội dung chữ hai bên; ảnh ghi tên ảnh.
  - Hàng nhóm của Màn xác nhận chia sẻ và Sheet điều khoản có huy hiệu "Rủi ro cao" nhỏ ở cuối hàng.
  - Lần phát hành đầu: câu B11.7 thay dòng phụ, bảng chỉ có cột Màn · Khối · Mới, liệt kê mọi khối.
- **Khối đặc thù "Xem trước hai bản":** nút "Xem trước hai bản" mở rộng ngay trong hộp hai khung điện thoại cạnh nhau, nhãn "Bản đang chạy" và "Bản đề nghị". Có thanh chọn màn; khối đổi có viền tô. Lần phát hành đầu chỉ có khung "Bản đề nghị".
- **Câu hiệu lực:** B11.8, đặt cuối phần Thay đổi.
- Nguồn: quyết định 4, 5. Kịch bản: B10.3.1–10.3.3.

**Quy tắc 3 — Vòng đời bản nội dung**

```mermaid
stateDiagram-v2
  [*] --> BanNhap: Soạn bản nháp mới / Dùng lại bản cũ
  BanNhap --> ChoDuyet: Gửi duyệt
  ChoDuyet --> BanNhap: Rút · Hết hạn · Huỷ khi tenant ngưng
  ChoDuyet --> BiTraLai: Trả lại
  BiTraLai --> ChoDuyet: Gửi lại
  BiTraLai --> BanNhap: Rút
  ChoDuyet --> DangChay: Phê duyệt
  ChoDuyet --> LuuTru: Từ chối (nhãn Bị từ chối)
  BiTraLai --> BanNhap: Huỷ khi tenant ngưng
  BanNhap --> LuuTru: Bị thay khi Dùng lại (nhãn Bị thay)
  BiTraLai --> LuuTru: Bị thay khi Dùng lại (nhãn Bị thay)
  DangChay --> LuuTru: Bản khác được Phê duyệt
```

- Trạng thái bản hiển thị: Bản nháp · Chờ duyệt · Bị trả lại · Đang chạy · Lưu trữ. Bản Lưu trữ kèm nhãn "Bị từ chối" hoặc "Bị thay" nếu vào Lưu trữ vì lý do đó. Mọi bản Lưu trữ, kể cả hai nhãn này, Dùng lại được.
- Mỗi app **tối đa một bản nháp** (Bản nháp, Chờ duyệt hoặc Bị trả lại). Có rồi thì nút "Soạn bản nháp mới" thành "Mở bản nháp".
- **Chờ duyệt thì bản bị khoá:** trình soạn mở ở chế độ chỉ xem, có câu B11.3. Muốn sửa thì Rút. Bị trả lại thì sửa được, nút "Gửi lại".
- **Bản nháp là của app** (J2): mọi Quản trị nội dung mở, sửa, lưu, gửi được. Bảng Các bản ghi Người soạn là người tạo bản; Lịch sử ghi tên người ở mỗi sự kiện.
- **Hai người cùng sửa** (U7): Lưu nháp, Gửi duyệt và Gửi lại đều kiểm bản có được người khác lưu từ lúc mình mở không. Có thì không lưu, không gửi; hiện câu B11.24, nội dung mình đang gõ giữ trên màn. Người gửi vì vậy luôn đứng tên đúng bản mình đang xem.
- Bản đã chuyển Chờ duyệt (người khác vừa gửi) mà mình đang mở trình soạn: Lưu nháp bị từ chối, hiện câu B11.3, trình soạn chuyển chỉ xem. Nội dung đang chờ duyệt không đổi.
- Trả lại giữ cùng đề nghị. Gửi lại không phải đề nghị mới (như PRD-A Quy tắc 9). Người Gửi lại thành người gửi của lần gửi đó.
- Từ chối đóng đề nghị; bản thành Lưu trữ "Bị từ chối", không sửa tiếp được.
- Rút, hết hạn (đề nghị thành "Đã hết hạn"), Huỷ khi tenant ngưng chỉ đóng đề nghị; bản trở về Bản nháp, nội dung giữ nguyên. Huỷ áp cho đề nghị Chờ duyệt và Bị trả lại.
- Phê duyệt: bản thành Đang chạy; bản đang chạy trước đó thành Lưu trữ.
- Thay bản nháp khi Dùng lại: bản nháp cũ vào Lưu trữ nhãn "Bị thay". Nếu bản cũ đang Bị trả lại, đề nghị của nó đóng thành "Đã rút", lý do hệ thống ghi "Thay bằng bản nháp mới." (U2). Mọi Quản trị nội dung thay được, kể cả bản nháp do người khác soạn hoặc gửi; sự kiện ghi tên người thay (J2).
- **Dùng lại:** mọi bản Lưu trữ có nút "Dùng lại bản này". Bấm thì tạo bản nháp mới, số kế tiếp, nội dung chép từ bản đó. Đã có bản nháp (Bản nháp hoặc Bị trả lại) thì hỏi thay (B11.10); đang Chờ duyệt thì nút tắt, kèm câu B11.3.
- Nguồn: quyết định 3, 4; U2; PRD-C Quy tắc 2, 8. Kịch bản: B10.3.6, B10.4, B10.5.4.

**Quy tắc 4 — Theo trạng thái tenant**

| Trạng thái tenant | Soạn, lưu nháp | Gửi duyệt | Đề nghị đang chờ |
|---|---|---|---|
| Mới tạo | Được | Được | — |
| Hoạt động | Được | Được | — |
| Ngưng sử dụng | Được | Được (quyết định 9) | Giữ nguyên khi tenant ngưng |

- Đề nghị Ngưng sử dụng được Phê duyệt **không** huỷ đề nghị phát hành đang Chờ duyệt hoặc Bị trả lại; người duyệt xử lý như với tenant Hoạt động (quyết định 9, theo bản gốc: đề nghị vẫn duyệt được cho app đã dừng).
- Hộp gửi và hộp duyệt Ngưng sử dụng không liệt kê đề nghị phát hành; câu "một đề nghị" của PRD-A B11.11 và PRD-C B11.21 giữ nguyên (bỏ B11.17).
- Nguồn: quyết định 9 (thay quyết định 3). Kịch bản: B10.2.4, B10.5.

**Quy tắc 5 — Một cách gọi bản và người**
- Mọi màn của người vận hành gọi bản là "Bản #N", N tăng theo app.
- `vX.Y.Z` chỉ xuất hiện trong tab Lịch sử phát hành, cột "Mã phát hành" [ĐỐI CHIẾU].
- Thẻ Đang chạy ghi "Phê duyệt bởi <tên>". Bảng các bản ghi cột "Người soạn". Người hiện bằng tên ở mọi nơi.
- Nguồn: quyết định 6. Kịch bản: B10.1.2.

**Quy tắc 6 — Gửi duyệt từ trình soạn**
- Bấm "Gửi duyệt": nếu bản có khối vi phạm luật màn (nhãn "không nên dùng ở màn này") thì không mở hộp gửi. Trình soạn hiện băng B11.5, liệt kê từng khối vi phạm theo màn, bấm vào thì nhảy tới khối.
- Khi soạn: khối vi phạm vẫn thêm được, có nhãn đỏ như hiện nay.
- Bản đã được người khác lưu từ lúc mình mở: không mở hộp gửi, câu B11.24 (Quy tắc 3, U7).
- Không vi phạm: mở hộp gửi (B11.4) với ô "Lý do gửi" bắt buộc, tối đa 300 ký tự, có bộ đếm. Bản không có thay đổi nào so với bản đang chạy thì nút Gửi duyệt tắt (B11.18).
- **Gửi lại** (bản Bị trả lại) qua đúng hai chặn trên: khối vi phạm, không có thay đổi (tenant Ngưng sử dụng không chặn, quyết định 9). Rủi ro tính lại theo bảng thay đổi của bản gửi lại. Hộp Gửi lại có ô lý do như hộp gửi.
- Câu mô tả trình soạn và danh sách ghi "3 màn".
- Nguồn: quyết định 8; luật lý do. Kịch bản: B10.2, B10.3.11.

**Quy tắc 7 — Danh sách nội dung**
- Thanh lọc một hàng: ô tìm (tên hoặc mã app) · dropdown "Tình trạng nội dung" (Tất cả · Đang chạy · Chưa phát hành · Có bản nháp · Chờ duyệt) · dropdown "Trạng thái tenant" (Tất cả · Mới tạo · Hoạt động · Ngưng sử dụng). Số đếm nằm trong lựa chọn, như PRD-E1 quyết định 13. "Có bản nháp" gồm app có bản ở Bản nháp, Chờ duyệt hoặc Bị trả lại (bao cả "Chờ duyệt"; U3). Trạng thái bản đang dùng chỉ có một tên "Đang chạy" ở bộ lọc, cột và nhãn (U6; thay chữ "Đang phát hành" của UI hiện tại).
- Cột: Ứng dụng (avatar hoặc avatar chữ, tên, mã, trạng thái tenant) · Đang chạy (Bản #N hoặc "Chưa phát hành") · Bản nháp (Bản #N + trạng thái bản, hoặc trống) · Số bản · Cập nhật gần nhất (tên người + thời gian).
- Nguồn: P-13; U3, U6. Kịch bản: B10.1.1, B10.1.4.

**Quy tắc 8 — Trang nội dung của app**
- Đầu trang: đường dẫn "Nội dung Mini App › <tên app>", tên app, mã, trạng thái tenant, liên kết "Mở trang tenant" (mở trang tenant, tab Trải nghiệm khách).
- Thẻ Đang chạy (B11.2) và thẻ Bản nháp (B11.3).
- Khi có đề nghị phát hành Chờ duyệt hoặc Bị trả lại: khối "Đề nghị đang mở" như trang tenant (người gửi, thời gian, hạn, Xem mở hộp chi tiết, Rút nếu là mình).
- Tab "Các bản": lọc trạng thái; cột Bản · Trạng thái · Cập nhật · Người soạn · hành động (Xem · Dùng lại bản này với bản Lưu trữ).
- Tab "Lịch sử phát hành": mỗi sự kiện một dòng, tên theo lịch sử đề nghị chung (Gửi đề nghị · Trả lại · Gửi lại · Rút · Phê duyệt · Từ chối · Hết hạn · Huỷ, theo PRD-C Quy tắc 5), có Bản #N, người, thời điểm, lý do nếu có, Mã phát hành với Phê duyệt.
- Nhật ký thay đổi của trang tenant **không** ghi sự kiện phát hành.
- Nguồn: quyết định 2, 6; S8, S10. Kịch bản: B10.1.3, B10.4.

**Quy tắc 9 — Mục "Nội dung Mini App" trong tab Trải nghiệm khách** (thay một phần PRD-B Quy tắc 1)
- Vị trí: cuối tab Trải nghiệm khách, sau Thu thập thông tin. Có trong mục lục dính bên trái của tab.
- Chỉ xem, không có Sửa, không đi qua giỏ.
- Nội dung (B11.13):
  - Dòng Đang chạy: Bản #N, ngày phát hành, người phê duyệt. Chưa có: câu chưa phát hành.
  - Dòng trạng thái: có bản nháp / Bản #N đang chờ duyệt (nút Xem mở hộp chi tiết) / Bản #N bị trả lại.
  - Nút "Mở trang nội dung". Chưa phát hành, chưa có bản nháp và người xem có vai trò Quản trị nội dung: thêm nút "Soạn nội dung".
- Đề nghị phát hành **không** hiện trong khối "Đề nghị đang mở" ở tab Tổng quan và không chặn gửi giỏ.
- Nguồn: quyết định 2. Kịch bản: B10.6.1–10.6.3.

**Quy tắc 10 — Cột "Nội dung Mini App" ở Danh sách ứng dụng** (điền phần PRD-E1 để `[scheduled PRD-E2]`)
- Giá trị: "Bản #N" hoặc "Chưa phát hành"; thêm chấm và chữ "Có bản nháp" khi app có bản nháp hoặc đề nghị chờ.
- Dropdown lọc "Nội dung Mini App" của PRD-E1 giữ ba lựa chọn: Tất cả · Chưa có nội dung · Đã có nội dung. **"Đã có nội dung" = app có bản Đang chạy.** App chưa phát hành, kể cả khi có bản nháp hay đề nghị chờ, thuộc "Chưa có nội dung".
- Nội dung không là điều kiện của checklist hai chặng.
- Nguồn: quyết định 7. Kịch bản: B10.6.4, B10.6.6.

**Quyền vai trò × hành động:**

| Hành động | Quản trị nội dung | Cấu hình hệ thống | Vai trò khác mở được portal |
|---|---|---|---|
| Xem danh sách nội dung, trang nội dung, mục trong trang tenant | Có | Có | Có |
| Soạn, sửa bản nháp (kể cả của người khác), lưu nháp, Gửi duyệt, Gửi lại, Dùng lại và thay bản nháp | Có (J2) | Không | Không |
| Rút đề nghị phát hành | Chỉ người gửi của lần gửi gần nhất | Không | Không |
| Phê duyệt, Trả lại, Từ chối phát hành | Có, nếu không phải người gửi của lần gửi gần nhất (J2) | Không | Không |
| Xem hộp chi tiết đề nghị phát hành | Có | Có (không có nút quyết định) | Có |

Nguồn: PRD-C quyền vai trò; inventory UD-19 "Mọi vai trò; Quản trị nội dung soạn" [ĐỐI CHIẾU].

### B7. Phụ thuộc giữa Epic [ĐỐI CHIẾU]

| Gói | Phụ thuộc | Ghi chú |
|---|---|---|
| PRD-C Yêu cầu phê duyệt | Hàng chờ, khung hộp, hộp lý do, xác nhận Rủi ro cao, dòng thẻ Nội dung | Gói này điền dòng thẻ; PRD-C đã chốt v1.1 ở Lab, sửa khi chép sang công ty (C1) |
| PRD-A Tạo mới tenant | Luật tự huỷ khi ngưng; hộp gửi Ngưng sử dụng | Mở rộng danh sách bị huỷ; câu B11.11 đổi (C1) |
| PRD-B Trang tenant gọn | Tab Trải nghiệm khách | Thêm mục chỉ xem (Quy tắc 9) |
| PRD-E1 Danh sách ứng dụng | Cột và lọc Nội dung Mini App | Điền giá trị cột (Quy tắc 10) |

### B8. Dependencies & Integrations

| Hệ thống | Dùng để | Khi lỗi | Ghi chú |
|---|---|---|---|
| Kênh đẩy nội dung tới Mini App | Đưa bản Đang chạy tới app trong 10 phút | Hành vi tạm cho Lab `[ĐỐI CHIẾU]`: trang ghi Đang chạy từ lúc Phê duyệt; câu sau Phê duyệt không khẳng định đã có hiệu lực (B11.20). Kênh lỗi thì cảnh báo, ghi log, ai xử lý: C3 câu 3 | Có báo lại "đã áp dụng" không: C1 dòng 2, C3 câu 3 |
| Hàng chờ đề nghị (PRD-C) | Gửi, duyệt, lịch sử | — | — |

### B9. Non-Functional Requirements

- Bản mới có hiệu lực trên app ≤ 10 phút sau Phê duyệt, theo câu hộp QC 27/11 [ĐỐI CHIẾU NFR đã duyệt].
- Mở hộp chi tiết có bảng thay đổi: theo NFR của hàng chờ PRD-C [ĐỐI CHIẾU].
- Ghi nhật ký mọi sự kiện đề nghị (người, thời điểm, lý do) như PRD-C.

### B10. Kịch bản nghiệm thu nghiệp vụ

Dữ liệu mẫu ở B13. Giờ nguyên mẫu cố định 10:00 ngày 03/12/2026. Trang tenant chỉ dựng cho Cafe Demo (như MVP v4–v6).

**10.1 Danh sách và trang nội dung**

| # | Loại | Tiền điều kiện | Hành động | Kết quả mong đợi |
|---|---|---|---|---|
| 10.1.1 | Happy | Dữ liệu mẫu | Chị Lan mở Nội dung Mini App | Câu mô tả "3 màn" (B11.1); thanh lọc một hàng với hai dropdown; dòng Gạo Demo: Đang chạy "Bản #3", Bản nháp "Bản #4 · Chờ duyệt"; dòng Cafe Demo: "Chưa phát hành", "Bản #1 · Chờ duyệt" |
| 10.1.2 | Happy | Như trên | Mở Gạo Demo | Thẻ Đang chạy "Bản #3 · Phê duyệt bởi chị Thu lúc 15:00 28/11/2026"; không có `vX.Y.Z`; bảng có cột Người soạn, người bằng tên |
| 10.1.3 | Happy | Như trên | Xem đầu trang và khối đề nghị | Có "Mở trang tenant"; khối "Đề nghị đang mở" cho Bản #4 của chị Hoa, có Xem; chị Lan không thấy Rút |
| 10.1.4 | Alt | Như trên | Lọc Tình trạng nội dung = Chờ duyệt | Còn Cafe Demo, Gạo Demo, Bánh Demo, Trà Demo |

**10.2 Soạn và gửi duyệt**

| # | Loại | Tiền điều kiện | Hành động | Kết quả mong đợi |
|---|---|---|---|---|
| 10.2.1 | Happy | Chị Hoa đăng nhập; Shop Demo có Bản #1 Bản nháp, không vi phạm | Mở trình soạn, bấm Gửi duyệt | Hộp gửi B11.4 mở, ô lý do trống, nút Gửi duyệt trong hộp tắt |
| 10.2.2 | Error | Hoa Demo có Bản #1 có một khối "không nên dùng ở màn này" ở Màn xác nhận chia sẻ | Bấm Gửi duyệt | Không mở hộp; băng B11.5 liệt kê khối; bấm tên khối thì nhảy tới khối |
| 10.2.3 | Error | Hộp gửi đang mở (10.2.1) | Chỉ gõ khoảng trắng vào ô lý do | Nút Gửi duyệt vẫn tắt |
| 10.2.4 | Edge | Phở Demo (Ngưng sử dụng) có Bản #2 Bản nháp | Mở trình soạn | Sửa, lưu nháp được; Gửi duyệt bấm được (quyết định 9) |
| 10.2.5 | Edge | Book Demo có Bản #2 Bản nháp giống hệt Bản #1 đang chạy | Bấm Gửi duyệt | Nút tắt, câu B11.18 |
| 10.2.6 | Error | Hộp gửi đang mở | Dán chuỗi 320 ký tự vào ô lý do | Ô giữ 300 ký tự đầu; bộ đếm "300/300" |
| 10.2.7 | Happy | Hộp gửi đang mở | Nhập lý do 40 ký tự, bấm Gửi duyệt | Bản thành Chờ duyệt; trình soạn chỉ xem với câu B11.3; đề nghị vào hàng chờ; thông báo B11.21 |
| 10.2.8 | Error | Chị Hoa đang sửa Shop Demo Bản #1, mất kết nối | Bấm Lưu nháp | Không lưu; câu B11.22; nội dung đang gõ còn trên màn; có lại kết nối bấm lại thì lưu |
| 10.2.9 | Error | Hộp gửi đang mở, mất kết nối | Bấm Gửi duyệt | Không gửi; câu B11.22 trong hộp; lý do giữ nguyên; bản vẫn Bản nháp |
| 10.2.10 | Edge | Chị Hoa và chị Thu cùng mở bản nháp Shop Demo Bản #1; chị Hoa Lưu nháp trước | Chị Thu bấm Lưu nháp | Không ghi đè; câu B11.24 có tên chị Hoa và giờ lưu; nội dung chị Thu gõ còn trên màn |
| 10.2.11 | Edge | Chị Hoa mở Shop Demo Bản #1; sau đó chị Thu lưu bản này | Chị Hoa bấm Gửi duyệt (không lưu trước) | Không mở hộp gửi; câu B11.24 có tên chị Thu; không đề nghị nào được tạo |
| 10.2.12 | Edge | Chị Thu đang mở trình soạn Shop Demo Bản #1; chị Hoa vừa Gửi duyệt bản này | Chị Thu bấm Lưu nháp | Không lưu; câu B11.3; trình soạn chuyển chỉ xem; nội dung Chờ duyệt không đổi |

**10.3 Duyệt phát hành**

| # | Loại | Tiền điều kiện | Hành động | Kết quả mong đợi |
|---|---|---|---|---|
| 10.3.1 | Happy | Chị Thu đăng nhập | Mở đề nghị Gạo Demo Bản #4 | Khung chung; dòng phụ "Bản #4 thay Bản #3 đang chạy"; bảng chỉ có nhóm Màn giới thiệu (2 dòng sửa, 1 dòng thêm); không có huy hiệu Rủi ro cao; câu B11.8 |
| 10.3.2 | Alt | Cafe Demo Bản #1 Chờ duyệt | Chị Thu mở hộp | Câu "Lần phát hành đầu…"; bảng 3 cột Màn · Khối · Mới, liệt kê mọi khối; huy hiệu Rủi ro cao, Phê duyệt qua hộp xác nhận |
| 10.3.3 | Happy | Như 10.3.1 | Bấm "Xem trước hai bản" | Hai khung điện thoại "Bản đang chạy" · "Bản đề nghị"; chọn màn; khối đổi có viền tô |
| 10.3.4 | Happy | Như 10.3.1 | Phê duyệt | Câu B11.20; Bản #4 Đang chạy, Bản #3 Lưu trữ; Lịch sử phát hành thêm dòng Phê duyệt có Mã phát hành |
| 10.3.5 | Happy | Bánh Demo Bản #3 Chờ duyệt, đổi chữ Sheet điều khoản | Chị Thu mở hộp, bấm Phê duyệt | Dòng và hộp có "Rủi ro cao"; Phê duyệt mở hộp xác nhận (PRD-C Quy tắc 7) có câu B11.9 của gói này |
| 10.3.6 | Alt | Như 10.3.1 | Trả lại với lý do 10–1000 ký tự | Đề nghị Bị trả lại; chị Hoa mở được Bản #4 để sửa, nút "Gửi lại" |
| 10.3.7 | Alt | Như 10.3.1 | Từ chối với lý do | Đề nghị Bị từ chối; Bản #4 Lưu trữ nhãn "Bị từ chối"; thẻ Bản nháp "Chưa có bản nháp.", nút "Soạn bản nháp mới" |
| 10.3.8 | Error | Chị Hoa là người gửi Gạo Demo Bản #4 | Chị Hoa mở hộp | Không có nút quyết định; câu PRD-C B11.5 |
| 10.3.9 | Happy | Book Demo: chị Hoa thêm "Email" vào Danh sách thông tin chia sẻ ở Màn xác nhận chia sẻ của Bản #2 rồi Gửi duyệt (sau 10.2.5) | Chị Thu mở hộp | Huy hiệu Rủi ro cao trên dòng và trong hộp; hàng nhóm Màn xác nhận chia sẻ có huy hiệu nhỏ; Phê duyệt qua hộp xác nhận |
| 10.3.10 | Happy | Trà Demo Bản #5 Chờ duyệt: đổi thứ tự hai khối, xoá một khối ở Màn chọn ứng dụng liên kết | Chị Thu mở hộp | Dòng "Vị trí 1 → 2", "Vị trí 2 → 1"; dòng "Đã xoá"; không Rủi ro cao |
| 10.3.11 | Error | Gạo Demo Bản #4 Bị trả lại (sau 10.3.6); chị Hoa thêm một khối vi phạm | Bấm Gửi lại | Không mở hộp; băng B11.5 như Gửi duyệt |
| 10.3.12 | Happy | Gạo Demo Bản #4 Bị trả lại, đã sửa, không vi phạm, hộp Gửi lại đang mở có lý do | Bấm Gửi lại trong hộp | Cùng đề nghị về Chờ duyệt; Lịch sử thêm "Gửi lại"; hạn tính lại từ lúc gửi lại |
| 10.3.13 | Happy | Chị Thu ở tab Chờ duyệt | Xem dòng Gạo Demo · Bản #4 | Dòng chỉ có "Xem" và "Từ chối", không có "Phê duyệt"; dòng đề nghị cấu hình bên cạnh vẫn có "Phê duyệt" |
| 10.3.14 | Error | Chị Thu sửa Gạo Demo Bản #4 khi Bị trả lại rồi Gửi lại | Chị Hoa (người gửi lần đầu) mở hộp | Chị Hoa có nút Phê duyệt · Trả lại · Từ chối vì người gửi lần này là chị Thu; chị Thu không có nút quyết định (câu PRD-C B11.5) |
| 10.3.15 | Happy | Gạo Demo Bản #4 Bị trả lại (chỉ đổi Màn giới thiệu, Thường); chị Hoa sửa thêm Chữ điều khoản | Gửi lại | Đề nghị nay mang huy hiệu Rủi ro cao trên dòng và trong hộp; Phê duyệt qua hộp xác nhận |
| 10.3.16 | Happy | Sau 10.3.14 (chị Thu Gửi lại) | Chị Thu mở tab Của tôi; chị Hoa mở tab Chờ duyệt | Đề nghị nằm ở tab Của tôi của chị Thu, chị Thu có nút Rút; đề nghị nằm ở tab Chờ duyệt của chị Hoa, chị Hoa không có Rút |

**10.4 Rút, hết hạn, dùng lại**

| # | Loại | Tiền điều kiện | Hành động | Kết quả mong đợi |
|---|---|---|---|---|
| 10.4.1 | Happy | Gạo Demo Bản #4 Chờ duyệt | Chị Hoa Rút với lý do | Đề nghị Đã rút; Bản #4 về Bản nháp, sửa được |
| 10.4.2 | Edge | Đề nghị Gạo Demo Bản #4 Chờ duyệt quá 7 ngày kể từ lúc gửi | Hệ thống | Đề nghị "Đã hết hạn", người ghi "Hệ thống"; Bản #4 về Bản nháp; Lịch sử ghi sự kiện "Hết hạn" |
| 10.4.3 | Happy | Gạo Demo không có bản nháp (sau 10.3.4) | Tab Các bản, Bản #2 Lưu trữ, "Dùng lại bản này" | Tạo Bản #5 Bản nháp, nội dung như Bản #2; mở trình soạn |
| 10.4.4 | Alt | Gạo Demo có Bản #4 Bản nháp (sau 10.4.1) | "Dùng lại bản này" ở Bản #2 Lưu trữ, bấm "Thay bản nháp" | Bản #4 thành Lưu trữ nhãn "Bị thay"; tạo Bản #5 Bản nháp, nội dung như Bản #2 |
| 10.4.5 | Edge | Gạo Demo Bản #4 Chờ duyệt | Bấm "Dùng lại bản này" | Nút tắt, câu B11.3 |
| 10.4.6 | Alt | Như 10.4.4 | Bấm "Quay lại" trong hộp B11.10 | Không đổi gì; Bản #4 vẫn Bản nháp |
| 10.4.7 | Alt | Gạo Demo Bản #4 Bị trả lại (chị Hoa gửi, sau 10.3.6) | Chị Thu "Dùng lại bản này" ở Bản #2, đọc hộp, bấm "Thay bản nháp" | Hộp hiện biến thể Bị trả lại của B11.10; đề nghị của Bản #4 thành "Đã rút", lý do "Thay bằng bản nháp mới.", người ghi chị Thu; Bản #4 Lưu trữ "Bị thay"; tạo Bản #5 |
| 10.4.8 | Happy | Sau 10.4.2 | Chị Hoa (người gửi) mở trang Gạo Demo | Thẻ Bản nháp có câu B11.23; Lịch sử có dòng "Hết hạn" |

**10.5 Tenant Ngưng sử dụng (X2; viết lại 10/12/2026 theo quyết định 9)**

| # | Loại | Tiền điều kiện | Hành động | Kết quả mong đợi |
|---|---|---|---|---|
| 10.5.1 | Happy | Trà Demo: đề nghị Ngưng sử dụng Chờ duyệt, đề nghị cấu hình Bị trả lại, Bản #5 phát hành Chờ duyệt | Chị Lan mở hộp Ngưng sử dụng | Không có khối liệt kê đề nghị sẽ huỷ (đề nghị cấu hình và Bản #5 đều giữ nguyên, PRD-A quyết định 51) |
| 10.5.2 | Happy | Như trên | Phê duyệt qua hộp xác nhận | Đề nghị cấu hình giữ Bị trả lại; đề nghị phát hành Bản #5 giữ Chờ duyệt; Trà Demo Ngưng sử dụng |
| 10.5.3 | Happy | Sau 10.5.2 | Chị Thu Phê duyệt đề nghị phát hành Bản #5 | Bản #5 Đang chạy, như với tenant Hoạt động |
| 10.5.4 | Happy | Phở Demo (Ngưng sử dụng) có Bản #2 Bản nháp | Chị Hoa bấm Gửi duyệt, nhập lý do, bấm Gửi | Tạo đề nghị phát hành Chờ duyệt; không có câu chặn |

**10.6 Trang tenant và Danh sách ứng dụng**

| # | Loại | Tiền điều kiện | Hành động | Kết quả mong đợi |
|---|---|---|---|---|
| 10.6.1 | Happy | Chị Lan, Cafe Demo | Tab Trải nghiệm khách | Mục "Nội dung Mini App" cuối tab, có trong mục lục: "Chưa phát hành bản nào.", "Bản #1 đang chờ duyệt · Xem" (mở hộp chi tiết), nút "Mở trang nội dung"; không có Sửa, không có "Soạn nội dung" |
| 10.6.2 | Happy | Chị Thu Phê duyệt Cafe Demo Bản #1 | Mở lại tab Trải nghiệm khách | "Đang chạy: Bản #1 · phê duyệt 03/12/2026"; không còn dòng chờ duyệt |
| 10.6.3 | Edge | Cafe Demo có đề nghị cấu hình Chờ duyệt và Bản #1 Chờ duyệt | Tab Tổng quan | Khối "Đề nghị đang mở" chỉ có đề nghị cấu hình; luật 1 đề nghị mở không tính Bản #1 |
| 10.6.4 | Happy | Danh sách ứng dụng | Xem cột Nội dung Mini App | Gạo Demo "Bản #3 · Có bản nháp"; Cafe Demo "Chưa phát hành · Có bản nháp"; Xe Demo "Chưa phát hành" |
| 10.6.5 | Alt | Chị Thu Từ chối Cafe Demo Bản #1 | Chị Hoa mở tab Trải nghiệm khách của Cafe Demo | "Chưa phát hành bản nào."; nút "Soạn nội dung" (chỉ vai trò Quản trị nội dung) |
| 10.6.6 | Alt | Danh sách ứng dụng | Lọc Nội dung Mini App = Đã có nội dung | Gạo Demo có; Cafe Demo (chưa phát hành, có Bản #1 Chờ duyệt) không có |

### B11. Câu chữ hiển thị (rà câu chữ đợt 2 (`04-ui-ux/2026-12-03_ra-cau-chu_ket-qua.md`, Vision theo uỷ quyền POC; chờ anh duyệt ở review cuối))

Câu kế thừa đã duyệt dùng nguyên văn: PRD-C B11.5 (người gửi xem đề nghị của mình), B11.9 (sau Phê duyệt), B11.19 (sau Từ chối, Trả lại, Rút), hộp lý do PRD-C Quy tắc 6. Câu mới dưới đây đã qua rà câu chữ đợt 2 (`04-ui-ux/2026-12-03_ra-cau-chu_ket-qua.md`, Vision theo uỷ quyền POC; chờ anh duyệt ở review cuối).

| # | Chỗ | Câu chữ | Kịch bản |
|---|---|---|---|
| 11.1 | Tiêu đề, câu mô tả danh sách | "Nội dung Mini App" · "Chữ và nút khách thấy ở 3 màn liên kết OneID trong Mini App. Mỗi bản phải được phê duyệt trước khi lên app." | 10.1.1 |
| 11.2 | Thẻ Đang chạy | "Đang chạy trên app" · "Bản #N · Phê duyệt bởi <tên> lúc <thời điểm>" · chưa có: "Chưa phát hành bản nào." | 10.1.2 |
| 11.3 | Thẻ Bản nháp; bản bị khoá | "Bản #N · Bản nháp · Chưa lên app cho tới khi được phê duyệt." · khoá: "Bản #N đang chờ duyệt nên không sửa được. Muốn sửa thì rút đề nghị." · không có: "Chưa có bản nháp." | 10.2.1, 10.4.5 |
| 11.4 | Hộp gửi duyệt | Tiêu đề "Gửi duyệt phát hành Bản #N" · nhãn "Lý do gửi" · nút "Gửi duyệt" · "Quay lại" | 10.2.1 |
| 11.5 | Băng chặn khối vi phạm | "Còn N khối không dùng được ở màn này. Sửa hoặc xoá các khối dưới đây rồi gửi duyệt." | 10.2.2 |
| 11.6 | Gửi duyệt tắt khi tenant ngưng | **Bỏ 10/12/2026** (quyết định 9). Câu cũ: "Tenant đang ngưng sử dụng nên chưa gửi duyệt được. Anh vẫn soạn và lưu nháp được." | — |
| 11.7 | Dòng phụ đầu hộp | "Bản #N thay Bản #M đang chạy" · lần đầu: "Lần phát hành đầu tiên, chưa có bản đang chạy." | 10.3.1, 10.3.2 |
| 11.8 | Câu hiệu lực | "App thấy bản mới trong vòng 10 phút sau khi phê duyệt." [ĐỐI CHIẾU] | 10.3.1 |
| 11.9 | Hộp xác nhận Rủi ro cao | "Bản này đổi chữ ở màn khách đồng ý chia sẻ dữ liệu. Anh kiểm kỹ trước khi phê duyệt." | 10.3.5 |
| 11.10 | Hộp thay bản nháp khi Dùng lại | Bản nháp: "App đang có Bản #N chưa gửi. Dùng lại Bản #M sẽ đưa Bản #N vào lưu trữ." · Bị trả lại: "Bản #N đang bị trả lại. Dùng lại Bản #M sẽ rút đề nghị của Bản #N và đưa Bản #N vào lưu trữ." · nút "Thay bản nháp" · "Quay lại" | 10.4.4, 10.4.7 |
| 11.11 | Nhãn bản | "Bản nháp" · "Chờ duyệt" · "Bị trả lại" · "Đang chạy" · "Lưu trữ" · "Bị từ chối" · "Bị thay" | 10.3.7, 10.4.4 |
| 11.12 | Người gửi, đề nghị bị huỷ do tenant ngưng (**bỏ 10/12/2026**, quyết định 9) | "Đề nghị đã bị huỷ vì tenant đã ngưng sử dụng." (như PRD-A B11.11) · "Bản #N đã trở về bản nháp." | 10.5.2 |
| 11.13 | Mục trong tab Trải nghiệm khách | Tiêu đề "Nội dung Mini App" · "Đang chạy: Bản #N · phê duyệt <ngày>" · "Có bản nháp" · "Bản #N đang chờ duyệt · Xem" · "Bản #N bị trả lại" · "Chưa phát hành bản nào." · "Mở trang nội dung" · "Soạn nội dung" | 10.6.1, 10.6.2 |
| 11.14 | Cột Danh sách ứng dụng | "Bản #N" · "Chưa phát hành" · "Có bản nháp" | 10.6.4 |
| 11.15 | Bộ lọc danh sách nội dung | "Tình trạng nội dung": Tất cả · Đang chạy · Chưa phát hành · Có bản nháp · Chờ duyệt · "Trạng thái tenant": Tất cả · Mới tạo · Hoạt động · Ngưng sử dụng | 10.1.4 |
| 11.16 | Bảng thay đổi, xem trước | Cột "Màn" · "Khối" · "Hiện tại" · "Mới" · "Đã xoá" · "Vị trí N → M" · nút "Xem trước hai bản" · "Bản đang chạy" · "Bản đề nghị" | 10.3.1, 10.3.3 |
| 11.17 | Hộp gửi và khối đặc thù Ngưng sử dụng (**bỏ 10/12/2026**, quyết định 9; PRD-A B11.11, PRD-C B11.21 giữ nguyên) | "Tenant đang có đề nghị chờ xử lý. Các đề nghị đó sẽ bị huỷ khi đề nghị ngưng sử dụng được duyệt." | 10.5.1 |
| 11.18 | Gửi duyệt tắt vì không có thay đổi | "Bản này giống bản đang chạy. Chưa có thay đổi nào để gửi duyệt." | 10.2.5 |
| 11.19 | Dùng lại, đường dẫn | "Dùng lại bản này" · "Nội dung Mini App › <tên app>" · "Mở trang tenant" | 10.1.3, 10.4.3 |
| 11.20 | Sau Phê duyệt phát hành (thay PRD-C B11.9 cho loại Nội dung) | "Đã phê duyệt. App thấy bản mới trong vòng 10 phút." | 10.3.4 |
| 11.21 | Sau Gửi duyệt, Gửi lại | "Đã gửi đề nghị phát hành Bản #N. Bản #N lên app sau khi được duyệt." · "Đã gửi lại đề nghị phát hành Bản #N. Bản #N lên app sau khi được duyệt." | 10.2.7, 10.3.12 |
| 11.22 | Lưu hoặc gửi không thành | "Chưa lưu được. Kiểm tra kết nối rồi thử lại." · "Chưa gửi được. Kiểm tra kết nối rồi thử lại." | 10.2.8, 10.2.9 |
| 11.24 | Hai người cùng sửa bản nháp | "Bản nháp vừa được <tên> lưu lúc <giờ>. Bấm Tải lại để xem bản mới nhất. Phần anh đang gõ vẫn còn trên màn." · nút "Tải lại" | 10.2.10 |
| 11.25 | Thông báo trong trình soạn (nguyên mẫu v7, v8) | "Đã lưu nháp." · "Đã xoá khối." · nút "Xong" · nhãn "Có thay đổi chưa lưu" | 10.2.1 |
| 11.26 | Danh sách, bảng rỗng (nguyên mẫu v7) | "Không có ứng dụng nào." · "Không có bản nào." · "Chưa có sự kiện nào." · "Không có thay đổi nào so với bản đang chạy." | 10.1.1 |
| 11.27 | Tiêu đề hộp Dùng lại (nguyên mẫu v7) | "Dùng lại Bản #M" | 10.4.4 |
| 11.23 | Người gửi, đề nghị hết hạn | "Đề nghị phát hành Bản #N đã hết hạn. Bản đã trở về bản nháp. Anh có thể gửi duyệt lại." | 10.4.8 |

### B12. Từ dùng trong tài liệu

| Từ | Nghĩa |
|---|---|
| Bản nội dung | Một bộ nội dung đủ 3 màn và sheet điều khoản của một app, đánh số "Bản #N" |
| Bản đang chạy | Bản đã Phê duyệt gần nhất; app hiển thị bản này |
| Mã phát hành | Số `vX.Y.Z` hệ thống gắn khi phát hành [ĐỐI CHIẾU] |
| Khối | Một thành phần trong màn của trình soạn (tiêu đề, đoạn chữ, ảnh, nút…) |
| Luật màn | Quy định khối nào dùng được ở màn nào; vi phạm thì có nhãn "không nên dùng ở màn này" |

GLOSS hiện có: [ĐỐI CHIẾU].

### B13. Persona và dữ liệu mẫu

- Người dùng nội bộ theo vai trò: Quản trị nội dung, Cấu hình hệ thống. PERSONA tương ứng: [ĐỐI CHIẾU].
- Người (giả): chị Hoa (Quản trị nội dung, người soạn); **chị Thu** (Quản trị nội dung, người duyệt, mới ở gói này); anh Nam, chị Lan, anh Bình (Cấu hình hệ thống). Giữ nguyên người và tenant của MVP v6.

| Tenant (dữ liệu v6) | Trạng thái | Đang chạy | Bản nháp hoặc đề nghị | Dùng cho |
|---|---|---|---|---|
| Cafe Demo | Theo luồng MVP | Chưa phát hành | Bản #1 Chờ duyệt, chị Hoa gửi 29/11 16:00, hạn 06/12 16:00 (đề nghị q4 của v6, nay có thân hộp) | Lần phát hành đầu; trang tenant |
| Gạo Demo | Hoạt động | Bản #3 (chị Thu phê duyệt 28/11 15:00); Bản #1, #2 Lưu trữ | Bản #4 Chờ duyệt, chị Hoa gửi 02/12 09:00; đổi Màn giới thiệu | So sánh bản, Trả lại, Từ chối, Rút, Dùng lại |
| Bánh Demo | Hoạt động | Bản #2 | Bản #3 Chờ duyệt, sửa "Chữ điều khoản" ở Sheet điều khoản | Rủi ro cao |
| Trà Demo | Hoạt động | Bản #4 | Bản #5 Chờ duyệt: ở Màn chọn ứng dụng liên kết đổi thứ tự hai khối, xoá một khối | X2; Vị trí và Đã xoá; đã có Ngưng sử dụng Chờ duyệt và đề nghị cấu hình Bị trả lại (v6) |
| Book Demo | Hoạt động | Bản #1 | Bản #2 Bản nháp giống hệt Bản #1 | Không có thay đổi |
| Shop Demo | Mới tạo | Chưa phát hành | Bản #1 Bản nháp | Gửi duyệt |
| Hoa Demo | Mới tạo | Chưa phát hành | Bản #1 Bản nháp, có một khối vi phạm ở Màn xác nhận chia sẻ | Luật màn |
| Phở Demo | Ngưng sử dụng | Bản #1 | Bản #2 Bản nháp | Gửi duyệt tắt |
| Xe Demo, các tenant còn lại | Như v6 | Theo cột Nội dung của v6: "Chưa có" → Chưa phát hành; "Đã có" → Bản #1 | — | Danh sách |

Nội dung giả của Gạo Demo, Bản #3 → Bản #4:

| Màn | Khối | Bản #3 | Bản #4 |
|---|---|---|---|
| Màn giới thiệu | Tiêu đề đầu màn | "Liên kết Gạo Demo với OneID" | "Dùng OneID để tích điểm Gạo Demo" |
| Màn giới thiệu | Đoạn giới thiệu | "Đăng nhập nhanh, không cần nhớ mật khẩu." | "Đăng nhập nhanh và tích điểm ở mọi cửa hàng." |
| Màn giới thiệu | Nút tìm hiểu thêm | — | "Tìm hiểu thêm" |
| Màn xác nhận chia sẻ | Danh sách thông tin chia sẻ | "Họ tên · Số điện thoại" | Không đổi |
| Màn chọn ứng dụng liên kết | Tiêu đề đầu màn | "Chọn ứng dụng muốn liên kết" | Không đổi |
| Sheet điều khoản | Chữ điều khoản | "Bằng việc tiếp tục, anh/chị đồng ý với Điều khoản sử dụng của Gạo Demo." | Không đổi |

Bánh Demo Bản #3 đổi Chữ điều khoản thành "Bằng việc tiếp tục, anh/chị đồng ý với Điều khoản sử dụng và Chính sách quyền riêng tư của Bánh Demo."

### B14. Industry Lens

| Trường | Nội dung |
|---|---|
| Lĩnh vực | Nền tảng định danh dùng chung trong hệ sinh thái nhiều app |
| Quy định liên quan | Luật 91/2025/QH15 Bảo vệ dữ liệu cá nhân; NĐ 356/2025/NĐ-CP: nội dung thông báo khi xin đồng ý `unverified-current-source` |
| Thực hành tốt | Duyệt bốn mắt cho nội dung hiển thị lúc xin đồng ý; so sánh phiên bản trước khi phát hành; giữ lịch sử phiên bản để quay lại |
| Rủi ro ngành | Đổi chữ màn đồng ý làm lệch mục đích đã thông báo |
| Câu hỏi cho Legal/DPO | C3 câu 1, 2 |

### B15. Rủi ro, Open Risks, Câu hỏi mở

| # | Rủi ro hoặc câu hỏi | Mức | Đích | Trạng thái |
|---|---|---|---|---|
| 1 | App đọc `vX.Y.Z`: không ẩn được hoàn toàn | TB | Đối chiếu ở công ty (C1) | Mở |
| 2 | Kênh đẩy nội dung lỗi sau Phê duyệt mà trang ghi Đang chạy: ai biết, hiện gì | Cao | C3 câu 3; hoãn tới khi viết brief. Hành vi tạm ở B8 | Mở |
| 3 | Mã khối không ổn định giữa hai bản | TB | Hỏi tech lead (C3) | Mở |
| 4 | Sửa màn xác nhận chia sẻ cần DPO duyệt hay xin lại đồng ý | Cao | DPO (C3); không chặn sprint ở Lab | Mở |
| 5 | Click link rate chưa đo được nên guardrail chưa dùng được | TB | Open Risk tới khi có nguồn số liệu | Mở |
| 6 | Câu chữ B11.1–11.27 đã rà đợt 2 (Vision theo uỷ quyền POC), chờ anh duyệt ở review cuối | Thấp | Anh duyệt bảng `04-ui-ux/2026-12-03_ra-cau-chu_ket-qua.md` | Mở |
| 7 | KPI chính và phụ chưa có số nền nên chưa đặt được mục tiêu | TB | PO OneID lấy số nền từ Lịch sử phát hành và hàng chờ (3 tháng trước revamp) trước khi chốt brief ở công ty; không có dữ liệu thì đo 1 tháng sau phát hành rồi đặt mục tiêu | Mở |
| 8 | Bản Bị trả lại có hết hạn không (PRD-C B15.3 câu 4, `[CHƯA CÓ]`) | TB | Theo câu trả lời cho PRD-C; hoãn tới khi viết brief | Mở |
| 9 | (Gộp vào dòng 2) | — | — | Đóng |
| 10 | Bản nháp của app (J2) cho phép người đã sửa nhiều nội dung vẫn là người duyệt, nếu người khác bấm gửi. Có cần luật "người duyệt khác mọi người đã sửa bản" không | TB | Đối chiếu BR-014 ở công ty; anh xác nhận J2 | Mở |
| 11 | J1, J2 là quyết định của Jarvis theo uỷ quyền POC | TB | Anh xác nhận khi chốt gói | Mở |

### B16. Mã hiện có bị chạm (theo ảnh chụp 27/11)

| Mã | Nội dung theo ảnh chụp | Gói này chạm thế nào |
|---|---|---|
| SCREEN-041 · FR-013 · US-016 | Danh sách nội dung, trang nội dung | Lọc, cột, một hệ số, liên kết về tenant, khối đề nghị đang mở |
| SCREEN-042 · US-016 | Trình soạn | Chặn gửi khi khối vi phạm; lý do gửi; khoá khi Chờ duyệt |
| AC-079 | Gửi duyệt phát hành | Thao tác người duyệt, thân hộp, tự huỷ, Rủi ro cao |
| SCREEN-044 · US-049 | Hàng chờ, hộp chi tiết | Dòng thẻ Nội dung, khối đặc thù |
| SCREEN-063 | Trang tenant | Mục chỉ xem ở tab Trải nghiệm khách (cùng AC-970) |
| SCREEN-062 · FR-043 · US-070 | Danh sách ứng dụng | Giá trị cột Nội dung Mini App, định nghĩa lọc "Đã có nội dung" |
| FR-032 | Hàng chờ chung | Dòng thẻ Nội dung; loại Nội dung không có Phê duyệt trên dòng (J1) |
| BR-014 | Duyệt hai người | Người duyệt phát hành khác người gửi của lần gửi gần nhất (J2); B15 dòng 10 |
| AC-970 | Trang tenant, các tab | Tab Trải nghiệm khách thêm mục chỉ xem |

Ở công ty kiểm lại file đang hiệu lực, US cha và pack DRAFT của từng mã.

## C. Việc phải làm ở công ty

### C1. Cần đối chiếu effective truth

| # | Điều gói đang giả định | Theo ảnh chụp ngày | Kiểm ở đâu | Nếu khác thì ảnh hưởng mục nào |
|---|---|---|---|---|
| 1 | App không cần người vận hành thấy `vX.Y.Z`; có thể chỉ để trong Lịch sử | 27/11 | Repo (US-016, AC-079), kỹ thuật | Quy tắc 5, B11.2 |
| 2 | Phát hành không có bước thi hành; bản có hiệu lực ≤ 10 phút | 27/11 | Repo (AC-079), NFR | Quy tắc 1 cột Thi hành, B8, B9 |
| 3 | Hạn chờ duyệt 7 ngày | 27/11 | Repo, cấu hình | Quy tắc 1, 10.4.2 |
| 4 | Mỗi khối có mã ổn định giữa hai bản | 27/11 (mã khối thấy trên trình soạn) | Repo SCREEN-042, tech lead | Quy tắc 2 |
| 5 | Quản trị nội dung soạn và duyệt; vai trò khác chỉ xem | 27/11 | Repo, BR-014 | Quyền B6 |
| 6 | **Ảnh hưởng chéo lên PRD-C đã chốt (v1.1):** dòng thẻ Nội dung nay có thao tác Phê duyệt · Trả lại · Từ chối, Rủi ro theo nội dung, Tự huỷ "Có", khối đặc thù "Xem trước hai bản"; câu sau Phê duyệt riêng (B11.20 thay B11.9 cho loại Nội dung); loại Nội dung bỏ Phê duyệt trên dòng, thay một phần PRD-C Quy tắc 3 và quyết định 14 (J1); người gửi là người gửi của lần gửi gần nhất, áp cho tab Của tôi, tab Chờ duyệt, chân hộp, Rút (PRD-C Quy tắc 3, 5, 8; J2); thay bản nháp đang Bị trả lại đóng đề nghị "Đã rút" do người thay, lý do hệ thống, không qua hộp lý do (PRD-C Quy tắc 5, 6; U2) | Lab 03/12 | Gói PRD-C khi chép sang | PRD-C Quy tắc 1, mục ngoài phạm vi `[scheduled PRD-E2]` |
| 7 | **Không còn áp 10/12/2026 (quyết định 9).** **Ảnh hưởng chéo lên PRD-A đã chốt (v1.0):** luật tự huỷ (quyết định 15) phủ cả đề nghị phát hành; hộp Ngưng sử dụng có thể liệt kê hai đề nghị; câu B11.11 đổi theo B11.17 gói này; quyết định 45 (câu tác động không đếm số đề nghị) vẫn đúng | Lab 03/12 | Gói PRD-A khi chép sang | PRD-A Quy tắc 9, B11.11; PRD-C B11.21 |
| 8 | **Ảnh hưởng chéo lên PRD-B đã chốt (v1.0):** tab Trải nghiệm khách thêm mục chỉ xem "Nội dung Mini App" | Lab 03/12 | Gói PRD-B khi chép sang | PRD-B Quy tắc 1, mục ngoài phạm vi `[scheduled luồng c]` |
| 9 | **Ảnh hưởng chéo lên PRD-E1 đã chốt (v1.0):** giá trị cột Nội dung Mini App; lọc "Đã có nội dung" = có bản Đang chạy; kịch bản B10.4.5 và câu B11.3, B11.11 của PRD-E1 dùng giá trị cột cũ | Lab 03/12 | Gói PRD-E1 khi chép sang | PRD-E1 Quy tắc lọc, B10.4.5, B11.3, B11.11 |
| 10 | Màn chọn ứng dụng liên kết không cho trình soạn chèn danh sách app theo dữ liệu khách | Suy luận | Repo SCREEN-042, nguyên tắc số 5 của BRD | A3 |
| 11 | Luật màn của trình soạn (khối nào dùng được ở màn nào). Gói không định nghĩa; nguyên mẫu dùng luật ví dụ: nút và ảnh chỉ ở Màn giới thiệu, Màn xác nhận chia sẻ chỉ tiêu đề, đoạn chữ, danh sách | 27/11 (nhãn "không nên dùng ở màn này" thấy trên QC) | Repo SCREEN-042 | Quy tắc 6, B10.2.2 |

### C2. Ký hiệu cần thay bằng định danh thật

Gói không dùng ký hiệu tenant hay Jira. Tên tenant trong B10, B13 là dữ liệu giả của nguyên mẫu.

### C3. Câu hỏi chỉ trả lời được ở công ty

| # | Câu hỏi | Hỏi ai | Chặn gì |
|---|---|---|---|
| 1 | Sửa chữ ở Màn xác nhận chia sẻ hoặc Sheet điều khoản có cần DPO duyệt không? | DPO | Quyết định 5 giữ hay bỏ |
| 2 | Khách đã đồng ý theo câu cũ có phải xin lại đồng ý khi câu đổi không? | DPO, Legal | Có thể thêm luật ngoài gói |
| 3 | Kênh đẩy nội dung có báo lại "đã áp dụng" không; lỗi thì ai biết? | Kỹ thuật | Bước thi hành (B5 ngoài phạm vi) |
| 4 | Mã khối có giữ khi nhân bản, kéo thả không? | Tech lead | Cách so bảng thay đổi (Quy tắc 2) |

### C4. Bước tiếp theo ở công ty

1. Đối chiếu C1, nhất là dòng 6–9 (ảnh hưởng chéo lên gói đã chốt).
2. Phần A → Discovery summary trên Notion công ty; quyết định A4 → sổ Quyết định (sau khi anh duyệt).
3. Phần B → solution brief v0.2 trong thư mục Epic ở OneID-phase0, chạy danh sách tự kiểm của mẫu brief.
4. Tiếp bước 4–6 của quy trình công ty.

## Tự kiểm trước khi chốt ở Lab

- [x] Không có URL nội bộ, tên tenant hay app thật, số Jira, email, dữ liệu khách thật
- [x] Không có mã mới hay mã tạm; mã cũ đều ghi "theo ảnh chụp" và có dòng ở C1
- [x] Phần A có vấn đề gốc, ≥ 2 phương án, checklist, phản biện 5 góc, kết luận khả thi
- [x] KPI có công thức, nguồn đo, và ghi rõ đã đo được chưa
- [x] Mỗi tính năng Must có ≥ 1 kịch bản Happy và kịch bản Error cho đầu vào sai
- [x] A5 mô tả đủ những gì nguyên mẫu chứng minh
- [x] Không còn "chờ SA / chờ ECMP" trong kịch bản; chỗ đó nằm ở B15 hoặc C3
- [x] File tự đứng được: không "như đã bàn", sơ đồ mermaid, không nhúng ảnh

## Nguồn

- feature-inventory v1, UI QC 27/11/2026 (UD-18…UD-22; P-03, P-13, P-14, P-15), bản đã làm sạch trong Lab
- Quét QC toàn portal 28/11/2026, mục 2.1 (hàng chờ, loại đề nghị)
- File khám phá `02-enhancement/noi-dung-mini-app/enhancement_noi-dung-mini-app_NHAP.md` (03/12/2026)
- Gói đã chốt ở Lab (`99_ban-giao/admin-portal-revamp/`): PRD-A v1.0 (quyết định 13, 15, 20, 45; B11.11), PRD-B v1.0 (Quy tắc 1), PRD-C v1.1 (Quy tắc 1–9; B11.5, 11.9, 11.13, 11.19, 11.21; B15.3 câu 4), PRD-E1 v1.0 (quyết định 3, 13; B10.4.5, B11.3, B11.11)

## Nhật ký

| Ngày | Phiên bản | Thay đổi |
|---|---|---|
| 10/12/2026 | v0.10 | Lời anh 10/12 12:18 (phiếu Jarvis 12), PRD-A quyết định 51: X2, B10.5.1, 10.5.2 sửa cho khớp (đề nghị cấu hình cũng giữ nguyên khi Ngưng); A5 MVP v20 (nghiệm thu Đạt vòng 2) |
| 10/12/2026 | v0.9 | Feedback DS ứng dụng v13, Bảng 1 điểm 1 (lời anh 10/12 11:00; phiếu Jarvis 01, phiếu Vision 02 dòng 3): quyết định 9 thay quyết định 3: không tự huỷ đề nghị phát hành khi Ngưng sử dụng được duyệt, tenant Ngưng vẫn Gửi duyệt được (theo bản gốc). Sửa tóm tắt, X2, Quy tắc 4, 6, B3 guardrail, B4, B5 Must 6, 7, B10.2.4, B10.5, B11.6, 11.12, 11.17, C1 dòng 7; A5 MVP v19 (nghiệm thu Đạt vòng 3) |
| 03/12/2026 | v0.8 | Câu chữ rà câu chữ đợt 2 (`04-ui-ux/2026-12-03_ra-cau-chu_ket-qua.md`, Vision theo uỷ quyền POC; chờ anh duyệt ở review cuối): sửa B11.18, 11.21, 11.23, 11.24; thêm B11.25–11.27 |
| 03/12/2026 | v0.7 | A5 ghi điều MVP v8 chứng minh (biên bản chờ anh duyệt khi review cuối; Jarvis cho đi tiếp theo POC). Không đổi quy tắc, không chấm lại (gói đã hết 3 vòng; Jarvis đồng ý) |
| 03/12/2026 | v0.6 | Sửa theo chấm vòng 2 (80/100): bảng kế thừa ghi khác ở PRD-C Quy tắc 3, 5, 6, 8 (người gửi lần gần nhất; thay bản nháp Bị trả lại); C1 dòng 6 thêm hai điểm; Gửi duyệt, Gửi lại kiểm bản bị người khác lưu; Lưu nháp trên bản Chờ duyệt bị từ chối; biến thể B11.10 cho bản Bị trả lại; kịch bản 10.2.11, 10.2.12, 10.3.15, 10.3.16; tách 10.3.12; gộp B15 dòng 2 và 9; A5 ghi số kịch bản chưa chạy |
| 03/12/2026 | v0.5 | Điền J1, J2 (Jarvis quyết theo uỷ quyền POC, phiếu 09, chờ anh xác nhận) và U7: bỏ Phê duyệt trên dòng cho loại Nội dung; bản nháp của app, người duyệt khác người gửi; hai người cùng sửa không ghi đè (B11.24). Thêm kịch bản 10.3.13, 10.3.14; B15 dòng 10, 11 |
| 03/12/2026 | v0.4 | Sửa theo chấm Happy Hogan vòng 1 (50/100): A4 thêm bảng U1–U6 Vision quyết theo uỷ quyền; ràng buộc kế thừa PRD-C Quy tắc 1–9; sơ đồ vòng đời thêm 3 cạnh, nhãn "Bị thay"; hạn và "Đã hết hạn"; Gửi lại qua cùng chặn; một tên "Đang chạy"; định nghĩa "Đã có nội dung"; B8 hành vi tạm khi kênh lỗi, B11.20–11.23; 17 kịch bản mới hoặc tách; B15 dòng 7–9; B16 thêm FR-032, FR-043, BR-014, AC-970; nguồn dẫn bản chốt. L1, L2 chờ anh (`[CHỜ ANH]`) |
| 03/12/2026 | v0.3 | Anh duyệt biên bản MVP v7 ("thực hiện việc tiếp theo trong plan đi", 15:42). Ghi A5; nguyên mẫu chép sang 04-ui-ux |
| 03/12/2026 | v0.2 | Vision quyết theo uỷ quyền của anh (03/12 14:54), sau câu hỏi dựng MVP v7: lần phát hành đầu là Rủi ro cao (Quy tắc 1, B10.3.2); thay bản nháp Bị trả lại thì đề nghị "Đã rút" (Quy tắc 3); "Có bản nháp" bao Chờ duyệt, Bị trả lại (Quy tắc 7); B10.4.4 dùng Gạo Demo; C1 dòng 11 luật màn |
| 03/12/2026 | v0.1 | Vision (Claude Code) viết gói nháp sau khi anh chốt quyết định 1–8: 10 quy tắc, kịch bản B10.1–B10.6, câu chữ nháp B11.1–11.19, 4 ảnh hưởng chéo lên gói đã chốt (C1 dòng 6–9) |
