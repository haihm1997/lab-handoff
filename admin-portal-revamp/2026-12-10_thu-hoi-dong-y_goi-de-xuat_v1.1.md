---
doc_type: goi-de-xuat-lab
template_version: v0.1 (27/11/2026)
chu_de: "PRD-H Thu hồi đồng ý thay khách — OneID Admin Portal revamp (Epic JIRA-01)"
phien_ban: v1.1
ngay: 2026-12-10
nguoi_chot: Hoàng Hải
trang_thai: "Đã chốt ở Lab (nháp v0.5): anh duyệt v1.0 lúc 10/12/2026 22:15 và đồng ý câu B11.41; A5 MVP v23, chờ anh final check MVP v23"
anh_chup_nguon: "PRD tổng hợp Thu hồi đồng ý v0.1 (anh duyệt 10/12/2026 16:57), đọc repo PRISM sprint/6 commit d713713f ngày 10/12/2026: FR-057, US-102…US-111, BR-088…BR-092, sổ hoãn OI-TH, RISK-006, OI-RC-27; giao diện mô phỏng EP-005 v0.1 (20/11/2026); gói đã chốt ở Lab PRD-C v1.11 (quyết định 30, 35, 40, 41, 47, 52, 53; Quy tắc 6)"
dich_o_cong_ty: "OneID-phase0/<thư mục Admin portal revamp>/ → Discovery summary (phần A) + solution brief v0.2 (phần B)"
nguyen_mau: "04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v23.html (câu B11.41 và 3 sửa bảng giả lập; Đạt vòng 2, biên bản 04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v23_nghiem-thu.md; chờ anh final check); 04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v22.html (Đạt vòng 1, biên bản 04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v22_nghiem-thu.md; anh duyệt 10/12/2026 22:15)"
---

# Gói đề xuất — Thu hồi đồng ý thay khách (PRD-H)

## 0. Tóm tắt (đọc trong 1 phút)

> **Khác repo một điểm (anh chốt 10/12/2026 17:35):** người duyệt dùng nút "Phê duyệt" · "Từ chối", trạng thái cuối "Bị từ chối", cho đồng nhất với Yêu cầu phê duyệt. Repo đang ghi "Duyệt", "Trả lại", "Bị trả lại". Ở công ty sửa FR-057 và AC liên quan qua feedback product (C1 dòng 8).

- **Vấn đề:** khách yêu cầu thu hồi đồng ý qua CSKH. Khi ECMP tắt chức năng thu hồi trên portal ECMP, nhân sự không còn chỗ nào để thu hồi thay khách, và OneID không có dấu vết ai thu hồi, lúc nào, vì sao (FR-057, theo ảnh chụp 10/12/2026).
- **Giải pháp:** thêm mục **Thu hồi đồng ý** vào nhóm Việc cần xử lý của portal, với hai tab Thu hồi và Danh sách lệnh thu hồi. Nghiệp vụ giữ nguyên theo PRD tổng hợp v0.1: tìm đúng một khách, tick theo mục đích, mỗi ứng dụng một lệnh, gõ lại mã OneID, người gửi và người duyệt khác nhau, lệnh có 6 trạng thái, gửi ECMP chỉ sau khi duyệt.
- **Revamp quyết thêm:** người duyệt duyệt ngay trong mục này (không qua hàng chờ Yêu cầu phê duyệt); hộp chi tiết lệnh theo khung hộp chung; danh sách theo khung lọc cố định, 10 dòng mỗi trang; hộp lý do theo mẫu chung của PRD-C.
- **KPI chính:** tỉ lệ lệnh được ECMP ghi trong 60 giây từ lúc duyệt. Guardrail: 0 lượt chia sẻ dữ liệu sau khi đã thu hồi; 0 lệnh Đang thu hồi quá 2 ngày làm việc. Chưa đo được.
- **Đối chiếu lớn nhất ở công ty:** ai là Checker (OI-RC-27); hợp đồng API ECMP; Legal trả lời OI-TH-05, 06, 17.

### Bảng ảnh hưởng lên các gói đã có

| Gói | Ảnh hưởng | Ghi chú |
|---|---|---|
| PRD-C Yêu cầu phê duyệt | Ngoại lệ, không sửa gói PRD-C | Lệnh thu hồi không vào hàng chờ chung (quyết định 3): ngoại lệ của luật "một hàng chờ cho mọi loại", chờ anh xác nhận ở final check. Nhãn "Consent" ở cột Loại vẫn chỉ là đề nghị Purpose và đồng ý |
| PRD-C Quy tắc 5, 9, 9b | Kế thừa | Khung hộp chung; lệnh đã đổi trạng thái khi đang xem; quyết định không ghi được (quyết định 5, 13) |
| PRD-C Quy tắc 6 (mẫu hộp lý do) | Kế thừa | Hộp lý do Từ chối và Rút đề nghị (quyết định 7) |
| PRD-C quyết định 30, 52, 53 | Kế thừa | Khung lọc cố định, 10 dòng mỗi trang, nút ⋯ chỉ khi có từ 2 mục |
| PRD-C quyết định 35 | Kế thừa | Tên mục trên menu dùng nguyên văn ở đường dẫn, tiêu đề |
| PRD-C quyết định 40 | Tiền lệ | Đề nghị của ca duyệt ở trang ca trong phase 1 (lời anh) |
| PRD-D Ca xung đột | Không đổi | Dùng chung vai trò Xử lý ca, Duyệt ca (quyết định 9) |
| PRD-F Purpose và đồng ý | Không đổi | Cấu hình mục đích không đổi; thu hồi chỉ đổi đồng ý của một khách |
| PRD-G Nhật ký hệ thống | Không đổi ở Lab | Nhật ký của mục này là nhật ký riêng theo BR-092; có hiện ở Nhật ký hệ thống không thì đối chiếu (C1 dòng 6) |
| Phân quyền portal | Thêm mục | Ma trận vai trò ở B6.4 |

## A. Khám phá (ở công ty chuyển thành Discovery summary)

### A1. Vấn đề

- **Ai gặp:** nhân sự vận hành nhận yêu cầu thu hồi đồng ý mà khách gửi qua CSKH.
- **Khi nào:** khi ECMP tắt chức năng thu hồi trên portal ECMP, thay bằng API để OneID gửi lệnh.
- **Mất gì:** không còn kênh thu hồi thay khách. Hiện nay OneID không biết lượt thu hồi làm trên portal ECMP, không có nhật ký ai làm, không theo dõi được lượt lỗi.
- **Bằng chứng:** FR-057 mục vấn đề (theo ảnh chụp 10/12/2026). Số yêu cầu mỗi tháng `[CHƯA CÓ]` (RISK-006-12).
- **Vấn đề gốc:** OneID Portal chưa có chỗ để gửi, duyệt và theo dõi lệnh thu hồi có dấu vết.

### A2. Phương án (đặt tính năng vào portal)

| # | Phương án | Ưu | Nhược | Chọn / Loại |
|---|---|---|---|---|
| 1 | Mục riêng trong Việc cần xử lý; người duyệt duyệt trong mục, từ danh sách lệnh | Đúng nghiệp vụ đã duyệt; dữ liệu khách chỉ hiện với vai trò được phép | Người duyệt có hai nơi duyệt | **Chọn** |
| 2 | Lệnh thu hồi vào hàng chờ Yêu cầu phê duyệt như một loại đề nghị | Một nơi duyệt | Đưa mã OneID, lý do lên màn dùng chung; vòng đời lệnh khác vòng đời đề nghị chung | Loại: lộ dữ liệu, trái nghiệp vụ |
| 3 | Gửi ở trang riêng, duyệt ở hàng chờ chung | Tách hai việc | Gộp nhược điểm của cả hai | Loại |

### A3. Checklist và phản biện

| Mục | Kết quả | Ghi chú |
|---|---|---|
| Dữ liệu cá nhân | Có điều kiện | Mã OneID, họ tên che, số điện thoại che, lý do (số điện thoại che trước khi lưu). Chỉ ba vai trò vào được mục |
| Consent ở đâu, theo mục đích nào | Đạt | Đọc ECMP mỗi lần mở màn khách; thu hồi theo mục đích; mỗi ứng dụng một lệnh |
| Khách rút lại thế nào | Đạt | Không hoàn tác; khách tự đồng ý lại trên app |
| Chuyển giữa các pháp nhân | Không đổi | Lệnh chỉ đi OneID → ECMP, như luồng khách tự thu hồi; không thêm bên nhận dữ liệu (PRD tổng hợp mục 8) |
| Phụ thuộc hệ thống, khi lỗi | Có điều kiện | ECMP lỗi: lệnh ở Đang thu hồi, tự gửi lại tối đa 72 giờ, sau đó dấu Cần gửi tay. Hợp đồng API chưa có |
| Lộ việc khách có tài khoản ở app khác | Có điều kiện | Màn khách liệt kê mọi ứng dụng khách đã đồng ý, chỉ với vai trò được phép; hỏi Legal/DPO (OI-TH-05) |
| KPI | Đạt | B3; chưa đo được |

| Góc | Rủi ro | Cách kiểm chứng rẻ nhất |
|---|---|---|
| Người vận hành | Người duyệt quên mục Thu hồi đồng ý vì có hai nơi duyệt | Số trên menu đếm lệnh Chờ duyệt mình duyệt được |
| Kỹ thuật | Hợp đồng API ECMP chưa có | OI-TH-01, 02, 13 |
| Pháp lý | Lệnh có thể chờ duyệt 7 ngày trong khi dữ liệu vẫn chia sẻ | Hỏi Legal (OI-TH-06) |
| Vận hành | Checker chưa chốt ở công ty | OI-RC-27; Lab dùng Duyệt ca (quyết định 9) |
| Chi phí và thời gian | 10 US, 6 trạng thái | Dựng đủ một lần trên MVP gộp |

**Kết luận khả thi:** Có điều kiện (ECMP gửi hợp đồng API; Checker chốt; Legal trả lời OI-TH-05, 06, 17).

### A4. Quyết định đã chốt ở Lab

Nghiệp vụ (phần A của PRD tổng hợp v0.1) anh duyệt 10/12/2026 16:57. Các quyết định dưới đây là cách đặt vào portal. Cột Loại: A có nguồn, B Vision tự quyết theo tiền lệ của gói đã chốt (anh xác nhận cả nhóm ở final check 10/12/2026 22:15: "Đạt, đóng việc"), D chờ anh trả lời, Anh là lời anh.

| # | Ngày | Quyết định | Loại | Lý do |
|---|---|---|---|---|
| 1 | 10/12/2026 | Mục **Thu hồi đồng ý** nằm trong nhóm Việc cần xử lý, ngay dưới Ca xung đột | A | Giao diện mô phỏng EP-005 v0.1; PRD tổng hợp mục 10 |
| 2 | 10/12/2026 | Hai tab **Thu hồi** và **Danh sách lệnh thu hồi**. Tab mặc định: Xử lý ca vào Thu hồi; vai trò khác vào Danh sách lệnh thu hồi (vai trò khác không có tab Thu hồi) | A, B | BR-090 bảng quyền; tab mặc định là B |
| 3 | 10/12/2026 | Lệnh thu hồi **không vào hàng chờ Yêu cầu phê duyệt**. Người duyệt mở lệnh Chờ duyệt từ Danh sách lệnh thu hồi và duyệt trong hộp chi tiết lệnh. Đây là ngoại lệ của luật "một hàng chờ cho mọi loại" của PRD-C | B | PRD tổng hợp 4.8 (bảng duyệt mở từ danh sách lệnh, viết khi chưa có hàng chờ chung); bảng quyền mục 3 (Cấu hình hệ thống, Quản trị nội dung không mở được mục). Tiền lệ gần: PRD-C quyết định 40 (đề nghị của ca duyệt ở trang ca, theo lời anh). Anh xác nhận ở final check 10/12/2026 22:15 |
| 4 | 10/12/2026 | Số trên menu Thu hồi đồng ý đếm lệnh Chờ duyệt mà người đăng nhập duyệt được (người khác gửi). Số trên tab Danh sách lệnh thu hồi đếm lệnh Đang thu hồi (kể cả Cần gửi tay), chỉ hiện khi > 0 | A, B | Tab: PRD tổng hợp 4.8. Menu: theo PRD-C quyết định 41 |
| 5 | 10/12/2026 | **Hộp chi tiết lệnh** gộp chi tiết lệnh và bảng duyệt, theo khung hộp chung: đầu hộp → lý do gửi duyệt → nội dung lệnh → lịch sử đổi trạng thái → chân hộp theo vai trò và người xem | B | PRD tổng hợp mục 10 để tự do kiểu mở; PRD-C Quy tắc 5 (khung hộp chung) |
| 6 | 10/12/2026 | Nút của người duyệt: **"Phê duyệt" · "Từ chối"**, trạng thái cuối **"Bị từ chối"**; không có Trả lại (lệnh không gửi về để sửa). Thay nhãn "Duyệt", "Trả lại", "Bị trả lại" của repo. Câu B11.10, 11.15, 11.16, 11.21, 11.26, 11.38 đổi theo | Anh | Lời anh 10/12/2026 17:35 (qua Jarvis): "Đổi thành Phê duyệt / Từ chối (Bị từ chối) cho đồng nhất portal". Ở công ty sửa FR-057 và AC liên quan (C1 dòng 8) |
| 7 | 10/12/2026 | Hộp lý do Từ chối và Rút đề nghị theo mẫu hộp lý do chung PRD-C Quy tắc 6 (tiêu đề, "Lý do", 10–1000 ký tự, bộ đếm, nút xác nhận tắt dưới 10 ký tự, "Quay lại"). Lý do gửi duyệt giữ 5–500 ký tự. Mọi ô lý do che số điện thoại trước khi lưu (Quy tắc 11) | A, B | Gửi duyệt và che số: BR-090. Từ chối, Rút: PRD-C Quy tắc 6 (repo chưa có độ dài); che số mở rộng cho ô mới theo B6.2 |
| 8 | 10/12/2026 | Rút đề nghị hỏi lý do (trường mới so với mục 6 của PRD tổng hợp, C1 dòng 9) và có câu nháp (B11.27, B11.28) | B | Repo còn thiếu câu và việc hỏi lý do (PRD tổng hợp mục 9); theo mẫu chung PRD-C |
| 9 | 10/12/2026 | **Người duyệt (Checker) là vai trò Duyệt ca, gắn nhãn giả định** tới khi công ty chốt OI-RC-27. Nguyên mẫu có thêm một người giữ cả Xử lý ca và Duyệt ca để thử luật chặn tự duyệt | Anh | Lời anh 10/12/2026 18:04 (qua Jarvis): "Duyệt ca (ít người thấy dữ liệu khách nhất, gắn nhãn giả định)". Owner chốt 08/12/2026 Checker là ops_* khác người gửi, không có vai trò riêng "Duyệt ca" `[ĐỐI CHIẾU]` C1 dòng 1 |
| 10 | 10/12/2026 | Cấu hình hệ thống, Quản trị nội dung không thấy mục trên menu; mở thẳng đường dẫn thì hiện "Bạn không có quyền xem mục này." | A, B | AC-1258; ẩn menu theo cách của Ca xung đột |
| 11 | 10/12/2026 | Danh sách lệnh: khung lọc cố định, chỉ danh sách cuộn, phân trang dính đáy, 10 dòng mỗi trang, mặc định Mới nhất trước. "Gửi lại" là nút trên dòng, không dùng ⋯ | B | PRD-C quyết định 30, 52, 53 |
| 12 | 10/12/2026 | Màn khách dạng thẻ, mỗi ứng dụng một thẻ; lý do và nút Gửi duyệt ở thanh dính đáy màn; lịch sử lệnh của khách ở cuối màn | B | PRD tổng hợp mục 10 để tự do bố cục |
| 13 | 10/12/2026 | Kế thừa PRD-C Quy tắc 9 (lệnh đã đổi trạng thái khi đang xem) và 9b (quyết định không ghi được) cho Phê duyệt, Từ chối, Rút, Gửi lại, Gửi duyệt | B | PRD-C quyết định 49 giữ ba logic chặn lỗi cho mọi đề nghị |
| 14 | 10/12/2026 | Lý do từ chối, lý do rút hiện dưới đầu hộp chi tiết kèm nhãn theo sự kiện và tên người; cột Ghi chú của lịch sử chứa lý do hoặc kết quả ECMP | B | PRD-C Quy tắc 5 (lịch sử ghi nhãn lý do theo đúng sự kiện), Quy tắc 8 |

### A5. Nguyên mẫu đã chứng minh gì

MVP v22 (`04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v22.html`) Đạt vòng 1 ngày 10/12/2026, anh duyệt 22:15 ("Đạt, đóng việc", qua Jarvis). Vision tự đi bằng thao tác thật đủ 9 luồng của B10.1–B10.7 và 4 luồng cũ bị ảnh hưởng; không có lỗi JS, không gọi mạng. Nguyên mẫu chứng minh:

- **Menu và quyền:** mục Thu hồi đồng ý nằm ngay dưới Ca xung đột. Số trên menu đếm lệnh Chờ duyệt do người khác gửi (người giữ cả hai vai trò không thấy lệnh của mình trong số này). Xử lý ca có hai tab Thu hồi và Danh sách lệnh thu hồi, vào Thu hồi trước. Duyệt ca và Chỉ đọc chỉ có Danh sách lệnh thu hồi. Cấu hình hệ thống, Quản trị nội dung không thấy mục; mở thẳng thì chỉ có câu B11.30. Yêu cầu phê duyệt không có lệnh thu hồi nào.
- **Tìm khách:** một ô "Mã OneID hoặc số điện thoại", nút Tìm, gợi ý "Nhập chính xác mã OneID hoặc số điện thoại của một khách hàng."; không có ô chọn loại; kết quả hiện ngay dưới ô tìm, không bao giờ là danh sách; địa chỉ trang không đổi.
- **Màn khách:** khối Mã OneID, Họ tên che, Số điện thoại che. Mỗi ứng dụng một thẻ có avatar. Mỗi mục đích một dòng: ô tick, tên mục đích, nhãn "Bắt buộc cho đăng nhập" khi có, văn bản điều khoản, "Đồng ý ngày dd/mm/yyyy", nhãn "Đang hiệu lực". Dải báo lệnh B11.33 nền vàng nhạt nằm đầu thẻ, kèm "Rút đề nghị" (người gửi, Chờ duyệt) hoặc "Gửi lại" (Xử lý ca, Đang thu hồi). Mục đích thuộc lệnh còn hiệu lực không có ô tick, có ghi chú B11.32. Thanh dính đáy: "Chưa chọn mục đích nào" / "Đã chọn N mục đích", ô "Lý do gửi duyệt" N/500, nút Gửi duyệt (tắt khi chưa chọn). Cuối màn: "Lịch sử thu hồi của khách hàng này", cùng cột với danh sách lệnh.
- **Hộp xác nhận gửi duyệt "Gửi duyệt thu hồi":** câu B11.10, mục đích theo ứng dụng, B11.11 khi có mục đích đăng nhập, ô "Nhập lại mã OneID của khách hàng để xác nhận"; nút Huỷ, Gửi duyệt. B11.20 hiện ở đầu hộp kèm nút Tải lại.
- **Danh sách lệnh:** khung lọc một hàng đứng yên (ô "Mã lệnh hoặc mã OneID" và nút Tìm, Người thực hiện, Tình trạng, Ứng dụng, Sắp xếp, nút "Cần gửi tay (n)", "Đặt lại" khi đang lọc); 7 cột theo Quy tắc 9 và nút Gửi lại trên dòng cho Xử lý ca; dấu "Cần gửi tay" cạnh huy hiệu Đang thu hồi; phân trang dính đáy 10 · 15 · 20 dòng.
- **Hộp "Chi tiết lệnh thu hồi":** cùng khung với hộp đề nghị của Yêu cầu phê duyệt. Thứ tự: mã lệnh và huy hiệu → Người gửi kèm vai trò, Gửi duyệt lúc, Hạn chờ duyệt (còn N ngày) → "Lý do từ chối · tên người" hoặc "Lý do rút · tên người" khi có → Lý do gửi duyệt → Nội dung (Mã OneID, Ứng dụng, Mục đích) → câu tình trạng (B11.15, 11.34, 11.35, 11.36) → "Lịch sử đổi trạng thái" (Thời gian, Trạng thái, Tác nhân, Ghi chú; mỗi lần gọi ECMP một dòng, tác nhân Hệ thống cho lượt tự gửi lại và hết hạn). Chân hộp: "Từ chối" bên trái, "Phê duyệt" nút chính bên phải; người gửi có "Rút đề nghị"; lệnh ở trạng thái cuối chỉ có "Đóng".
- **Hộp lý do Từ chối và Rút đề nghị:** mẫu chung của portal (tiêu đề, "Lý do", "Tối thiểu 10 ký tự", N/1000, nút tắt dưới 10 ký tự, "Quay lại" xoá lý do).
- **Trạng thái đã đi được:** đủ 6 trạng thái và dấu Cần gửi tay; "Đang gửi…" khi chờ ECMP; bấm lặp Gửi lại chỉ một lượt gọi; số điện thoại trong mọi lý do hiện dạng che; B11.17 kèm lý do trong ô chỉ đọc; B11.18, 11.19, 11.29, 11.31.
- Ba đề nghị nhỏ ở bảng giả lập của nguyên mẫu (không thuộc giao diện portal) dời sang lần dựng kế tiếp.

MVP v23 (`04-ui-ux/2026-12-10_admin-portal-gop-day-du_mvp_v23.html`) Đạt vòng 2 ngày 10/12/2026 (biên bản v23, chờ anh final check) chứng minh thêm:
- **Lịch sử lệnh của khách trống:** cuối màn khách ghi B11.41 "Khách hàng này chưa có lệnh thu hồi nào."; danh sách lệnh tìm không ra vẫn ghi B11.37.
- **Bảng giả lập:** giả lập người khác vừa gửi duyệt lấy mục đích đang tick, nên kịch bản B11.20 chạy được; giả lập hết 72 giờ vẽ lại hộp đang mở ngay, có B11.35 và B11.36; giả lập quá 7 ngày chọn lệnh Chờ duyệt cũ nhất và nêu mã lệnh.

## B. Nháp gần solution brief (khung v0.2)

### B1. Executive Summary

Thêm vào OneID Portal mục Thu hồi đồng ý để nhân sự vận hành thu hồi đồng ý thay khách khi khách yêu cầu qua CSKH. Mỗi lệnh có người gửi và người duyệt khác nhau, chỉ gửi ECMP sau khi duyệt, và có dấu vết đầy đủ. Mục này thay cho chức năng thu hồi mà ECMP sẽ tắt trên portal ECMP.

### B2. Problem Statement

Khách vẫn gửi yêu cầu thu hồi đồng ý qua CSKH. Hiện nhân sự thu hồi trên portal ECMP, ECMP không báo lại nên OneID không biết lượt thu hồi đó, không có nhật ký ai làm và không theo dõi được lượt lỗi. ECMP dự kiến tắt chức năng này và chỉ để API cho OneID gọi; khi đó không còn kênh nào để thu hồi thay khách (FR-057, theo ảnh chụp 10/12/2026).

### B3. Goals & Success Metrics

Mục tiêu: khách đã yêu cầu qua CSKH thì thu hồi được, và có dấu vết ai làm, lúc nào, vì sao.

| Chỉ số | Loại | Cách tính | Mục tiêu | Nguồn | Người sở hữu | Mốc so sánh | Đã đo được chưa |
|---|---|---|---|---|---|---|---|
| Lệnh được ECMP ghi đúng hạn | Chính | Lệnh ECMP ghi thành công trong 60 giây từ lúc duyệt ÷ tổng lệnh được duyệt | Đặt sau baseline | Bảng lệnh thu hồi | PO | Baseline 4 tuần sau go-live (RISK-006-11) | Chưa |
| Chia sẻ sau khi đã thu hồi | Guardrail | Số lượt trả dữ liệu của mục đích đã thu hồi sau 1 giây kể từ lúc ECMP ghi | 0 | Nhật ký chia sẻ | PO | — | Chưa |
| Lệnh Đang thu hồi tồn | Guardrail | Số lệnh Đang thu hồi (kể cả Cần gửi tay) quá 2 ngày làm việc từ lúc duyệt | 0 | Bảng lệnh thu hồi | PO | — | Chưa |
| Khiếu nại thu hồi nhầm | Theo dõi | Đếm theo tháng | 0 | CSKH | PO | — | Chưa |

### B4. Business & Process Flows

AS-IS: nhân sự thu hồi trên portal ECMP; OneID không có bản ghi.

TO-BE:

```mermaid
flowchart TD
  A[CSKH nhận yêu cầu, xác minh chính chủ] --> B[Xử lý ca: tab Thu hồi, tìm bằng mã OneID hoặc số điện thoại]
  B -->|Một khách| C[Màn khách: dữ liệu che, đồng ý đang hiệu lực từ ECMP, mỗi ứng dụng một thẻ]
  B -->|Không ra, nhiều hồ sơ, lỗi| B
  C --> D[Tick mục đích, nhập lý do]
  D --> E[Hộp xác nhận: gõ lại mã OneID]
  E -->|Mỗi ứng dụng một lệnh| F[Lệnh Chờ duyệt]
  F -->|Người gửi Rút đề nghị| R1[Đã rút]
  F -->|Quá 7 ngày| R2[Hết hạn]
  F -->|Người duyệt Từ chối| R3[Bị từ chối]
  F -->|Người duyệt khác người gửi bấm Phê duyệt trong hộp chi tiết lệnh| G[Đang thu hồi: gửi ECMP trong 60 giây]
  G -->|ECMP ghi được| H[Đã thu hồi: ngừng chia sẻ trong 1 giây, xoá dữ liệu hồ sơ chưa xác minh trong 10 giây]
  G -->|ECMP lỗi| I[Tự gửi lại tối đa 72 giờ]
  I -->|ECMP ghi được| H
  I -->|Hết 72 giờ| J[Đang thu hồi + Cần gửi tay]
  J -->|Xử lý ca bấm Gửi lại| G
```

### B5. Product Scope

| # | Tính năng | MoSCoW | Nguồn |
|---|---|---|---|
| 1 | Mục Thu hồi đồng ý trên menu, hai tab, số trên menu và tab | Must | Quyết định 1, 2, 4 |
| 2 | Tìm một khách bằng mã OneID hoặc số điện thoại, khớp chính xác | Must | US-102 |
| 3 | Tắt tìm theo số điện thoại bằng cấu hình | Should | US-103 |
| 4 | Màn khách: dữ liệu che, đồng ý đang hiệu lực, dải báo lệnh, lịch sử lệnh của khách | Must | US-104 |
| 5 | Gửi duyệt một hoặc nhiều mục đích, mỗi ứng dụng một lệnh | Must | US-105 |
| 6 | Gõ lại mã OneID khi gửi duyệt | Must | US-106 |
| 7 | Phê duyệt, Từ chối trong hộp chi tiết lệnh; Rút đề nghị; Gửi lại | Must | US-107; quyết định 3, 5 |
| 8 | Danh sách lệnh: tìm mã lệnh hoặc mã OneID, lọc người thực hiện | Must | US-110 |
| 9 | Lọc tình trạng, ứng dụng, sắp xếp, lọc nhanh Cần gửi tay | Should | US-108 |
| 10 | Quyền vào mục, nhật ký mọi thao tác | Must | US-109 |
| 11 | Chi tiết lệnh, lịch sử đổi trạng thái | Should | US-111 |

Ngoài phạm vi: giữ nguyên bảng "Ngoài phạm vi" của PRD tổng hợp mục 2: thu hồi nhiều khách một lần `[rejected]`; tìm gần đúng, tìm theo họ tên hoặc căn cước `[rejected]`; hạn mức lượt tra `[rejected]`; tìm theo số điện thoại ở danh sách lệnh `[rejected]`; cột Lý do, cột Đã chờ `[rejected]`; ô chọn tất cả mục đích `[rejected]`; OneID tự chặn chia sẻ trước khi ECMP ghi `[rejected]`; cấp lại đồng ý, huỷ lệnh đã duyệt `[rejected]`; hiện họ tên, số điện thoại đầy đủ, huỷ liên kết thay khách `[scheduled sau]`; ECMP chủ động báo khi đồng ý đổi `[scheduled sau]`; xoá dữ liệu phía app `[scheduled sau]` (chờ Legal); báo khách sau khi thu hồi `[scheduled sau]`; lệnh thu hồi trong hàng chờ Yêu cầu phê duyệt `[rejected]` (quyết định 3).

### B6. Assumptions & Constraints

**B6.1 Giả định**
- CSKH xác minh chính chủ trước khi chuyển; Portal không xác minh người yêu cầu (PO đồng ý 20/11/2026, theo ảnh chụp).
- ECMP có API trả danh sách đồng ý và ghi lệnh thu hồi theo ứng dụng; "được cả hoặc không được gì" là giả định (OI-TH-13).
- **Checker:** owner chốt 08/12/2026 Checker là người có vai trò ops_* khác người gửi (ops_viewer, ops_content, ops_config, ops_support), không có vai trò riêng "Duyệt ca". Vai trò ops_* nào làm Checker và mỗi vai trò xem được màn nào thì chờ SA và Security (OI-RC-27). Repo vẫn giữ chữ "Duyệt ca" kèm nhãn giả định (theo ảnh chụp 10/12/2026). Gói và nguyên mẫu dùng vai trò Duyệt ca, gắn nhãn giả định (anh chốt 10/12/2026 18:04, quyết định 9).

**B6.2 Ràng buộc**
- Vai trò khai và gán trong AuthOM; không thêm vai trò mới (Q-105, theo ảnh chụp).
- Không có dạng đầy đủ của họ tên, số điện thoại ở bất kỳ màn nào của mục.

**B6.3 Quy tắc nghiệp vụ** (nghiệp vụ theo PRD tổng hợp mục 3–4; Quy tắc 11, 12 kế thừa luật chung PRD-C)

1. **Tìm khách**
   - Một ô nhận mã OneID hoặc số điện thoại, khớp chính xác; hệ thống tự nhận dạng, không có ô chọn loại.
   - Kết quả là đúng một khách hoặc một câu báo, không bao giờ là danh sách.
   - Số chỉ xét số đang gắn và đang hoạt động; khớp nhiều hồ sơ thì không mở hồ sơ nào, yêu cầu nhập mã OneID.
   - Số của hồ sơ Khoá do đổi chủ số, hoặc số đang có ca xung đột mở: vẫn mở màn khách, kèm cảnh báo kiểm kỹ người yêu cầu (B11.5, B11.39).
   - Số đã gõ không lên đường dẫn, không lưu; nhật ký lượt tra không chứa số đã gõ.
   - Tìm theo số bật hoặc tắt bằng cấu hình, hiệu lực ≤ 60 giây; khi chưa giao tính năng tắt thì luôn bật.
2. **Màn khách**
   - Mã OneID, họ tên che (giữ từ đầu và từ cuối; B11.8 khi không có), mọi số đang hoạt động dạng che. Không có nút xem đầy đủ.
   - Đồng ý đang hiệu lực đọc từ ECMP mỗi lần mở màn, OneID không lưu. Mục đích khách chưa từng đồng ý không hiện.
   - Mỗi ứng dụng một thẻ; mỗi mục đích một dòng có văn bản điều khoản, mục đích, ngày đồng ý. Không tick sẵn, không ô chọn tất cả.
   - Mục đích thuộc lệnh Chờ duyệt hoặc Đang thu hồi: vẫn hiện "Đang hiệu lực", không có ô tick, có ghi chú B11.32. Mỗi lệnh còn hiệu lực có một dải báo lệnh B11.33 trong thẻ, lệnh mới ở trên. Lệnh Bị từ chối, Đã rút, Hết hạn không có dải; mục đích tick lại được.
   - Ứng dụng không còn mục đích đang hiệu lực thì không hiện thẻ. Khách không còn đồng ý nào thì hiện B11.9, không có nút gửi.
   - ECMP không trả được danh sách: không ô tick, không nút gửi, B11.7 kèm Thử lại.
   - Cuối màn có lịch sử lệnh của riêng khách đó.
3. **Gửi duyệt**
   - Chỉ Xử lý ca. Tick từng mục đích; một lần gửi được nhiều mục đích của một hoặc nhiều ứng dụng của cùng một khách.
   - Mỗi ứng dụng có mục đích được tick thành một lệnh, có mã lệnh riêng, duyệt riêng.
   - Lý do gửi duyệt 5–500 ký tự (B11.12).
   - Hộp xác nhận B11.10 liệt kê mục đích theo ứng dụng, số mục đích, số ứng dụng; gõ lại đúng mã OneID mới gửi được (B11.13). Có mục đích bắt buộc cho đăng nhập thì thêm B11.11; khách đang có phiên mở không bị đăng xuất ngay, lần gia hạn phiên kế tiếp không được cấp mã mới.
   - Không tạo được lệnh chứa mục đích đang thuộc lệnh Chờ duyệt hoặc Đang thu hồi của cùng khách và ứng dụng. Mục đích vừa thuộc lệnh của người khác sau lúc mở màn: không gửi được, B11.20, không lệnh nào được tạo.
   - Thu hồi không huỷ liên kết, không đăng xuất khách; mục đích khác, app khác, khách khác không đổi.
4. **Phê duyệt, từ chối, rút, hết hạn**
   - Gửi duyệt xong: lệnh Chờ duyệt, chưa gọi ECMP, dữ liệu vẫn chia sẻ, OneID chưa xoá gì.
   - Người duyệt khác người gửi bấm Phê duyệt: lệnh Đang thu hồi và chỉ từ đó mới gửi ECMP.
   - Từ chối bắt buộc lý do: lệnh Bị từ chối, không gọi ECMP.
   - Người gửi Rút đề nghị khi lệnh còn Chờ duyệt, kèm lý do (quyết định 8): lệnh Đã rút.
   - Quá 7 ngày chờ duyệt: lệnh Hết hạn, tác nhân "Hệ thống".
   - Ba trạng thái cuối Bị từ chối, Đã rút, Hết hạn không gọi ECMP, đồng ý không đổi; muốn thu hồi tiếp thì gửi lệnh mới.
   - Không hoàn tác sau khi duyệt: không ai huỷ được lệnh đã duyệt, không cấp lại được đồng ý; khách tự đồng ý lại trên màn "Cần bạn đồng ý lại".
5. **Chặn tự duyệt theo người:** luật chặn theo người, không theo vai trò. Người giữ cả hai vai trò mở được cả hai tab nhưng không phê duyệt, không từ chối được lệnh mình gửi; hộp hiện B11.21 thay cho hai nút.
6. **Trạng thái theo ECMP, gửi lại**
   - Một mục đích chỉ là đã thu hồi khi ECMP ghi thành công lệnh chứa nó. OneID không tự chặn chia sẻ trước đó.
   - Sau khi duyệt, lệnh chỉ có Đang thu hồi hoặc Đã thu hồi, một trạng thái cho mọi mục đích của lệnh.
   - ECMP lỗi, không trả lời hoặc báo lỗi: lệnh vẫn Đang thu hồi (B11.23); OneID tự gửi lại theo khoảng cách tăng dần, tối đa 72 giờ từ lúc duyệt; đủ 72 giờ thì dừng và gắn dấu phụ Cần gửi tay (B11.24), không phải trạng thái thứ ba.
   - "Gửi lại" có trên mọi lệnh Đang thu hồi ngay từ đầu (danh sách lệnh, dải báo lệnh, hộp chi tiết), chỉ Xử lý ca. Mỗi lần bấm là một lượt gọi ECMP ngay; không lùi mốc 72 giờ, không giới hạn số lần; ECMP vẫn lỗi thì lệnh giữ Đang thu hồi, câu B11.23 hoặc B11.24. Không có nút huỷ lệnh.
   - Bấm Phê duyệt hoặc Gửi lại: nút thành "Đang gửi…", không bấm lại được tới khi ECMP trả lời hoặc hết thời gian chờ; bấm thêm không tạo lệnh thứ hai, không gọi ECMP thêm.
   - Mục đích khách vừa tự thu hồi trên app sau lúc nhân sự mở màn: lệnh được duyệt sau đó vẫn kết thúc Đã thu hồi; ECMP không có bản ghi thứ hai.
7. **Xoá dữ liệu hồ sơ**
   - Khi lệnh đạt Đã thu hồi, trong 10 giây: với mỗi mục đích chia sẻ hồ sơ của lệnh, xoá dòng hồ sơ chưa xác minh và họ tên đã ghi theo mục đích đó của ứng dụng của lệnh; dòng đã xác minh giữ.
   - Lệnh Chờ duyệt hoặc Đang thu hồi thì chưa xoá gì. Áp như nhau cho lượt gửi đầu, lượt tự gửi lại, lượt Gửi lại.
   - Nhật ký giữ bằng chứng đã xoá: thời điểm, mã lệnh, mã OneID, ứng dụng, mục đích, tên các loại dữ liệu đã xoá; không ghi giá trị.
   - Xoá và ghi bằng chứng trong cùng một giao dịch; lỗi thì đánh dấu và thử lại, không xoá khi chưa ghi được bằng chứng. Việc này chạy ngầm, không hiện trên màn.
8. **Nhật ký**
   - Mỗi lượt tra (kể cả không ra), mở màn khách, gửi duyệt, phê duyệt, từ chối, rút, gửi lại ghi một dòng: nhân sự, thời điểm, mã OneID, mã lệnh, ứng dụng và mục đích, lý do, kết quả. Hết hạn ghi tác nhân "Hệ thống". Mở thẳng mục khi không có quyền ghi một dòng từ chối.
   - Nhật ký không chứa số điện thoại đầy đủ.
   - Không ghi được nhật ký thì thao tác dừng, hiện B11.29 kèm Thử lại: tìm và mở màn khách không trả dữ liệu; gửi duyệt không tạo lệnh; phê duyệt, từ chối, rút giữ Chờ duyệt; Gửi lại không gọi ECMP. Luật này không áp cho lượt tự gửi lại của hệ thống.
9. **Danh sách lệnh**
   - Mọi lệnh đã gửi duyệt từ Portal, ở mọi tình trạng, mỗi dòng một lệnh. Không gồm lượt khách tự thu hồi trên app, lượt làm trên portal ECMP, lượt rút đồng ý của huỷ liên kết.
   - Cột: Mã lệnh · Thời điểm (lúc gửi duyệt) · Mã OneID · Ứng dụng · Mục đích · Người thực hiện (người gửi duyệt) · Tình trạng · nút Gửi lại. Không có cột lý do, họ tên, số điện thoại, Đã chờ. Dòng không sửa, không xoá. Mặc định Mới nhất trước.
   - Ô tìm nhận mã lệnh hoặc mã OneID, khớp chính xác, bấm "Tìm" mới tìm. Lọc Người thực hiện (Must). Lọc Tình trạng, Ứng dụng, đổi Sắp xếp (Should). Không ra dòng nào: B11.37.
   - Nút lọc nhanh "Cần gửi tay (n)" (Should): bấm thì lọc Cần gửi tay và xếp Cũ nhất trước; bấm lần nữa thì bỏ lọc, về Mới nhất trước.
   - Tên tab kèm số lệnh Đang thu hồi (kể cả Cần gửi tay) khi số đó > 0. Số đổi ngay khi chính mình thao tác; thao tác của hệ thống hoặc người khác thì đúng sau khi tải lại.
   - Bấm dòng mở hộp chi tiết lệnh. Bấm "Gửi lại" trên dòng, hoặc nút trên dải báo lệnh, không mở hộp.
10. **Hộp chi tiết lệnh**
   - Đầu hộp: mã lệnh, huy hiệu tình trạng, người gửi kèm vai trò, thời điểm gửi duyệt, hạn chờ duyệt (khi Chờ duyệt).
   - Lệnh Bị từ chối hoặc Đã rút: lý do từ chối hoặc lý do rút hiện ngay dưới đầu hộp, kèm nhãn theo sự kiện ("Lý do từ chối", "Lý do rút") và tên người.
   - Thân hộp: lý do gửi duyệt, mã OneID, ứng dụng, các mục đích. Không có nút sửa, xoá, huỷ.
   - Lệnh Đang thu hồi: câu B11.34 hoặc B11.35, câu B11.36, nút Gửi lại (chỉ Xử lý ca). Lệnh Chờ duyệt, người duyệt xem: câu B11.15.
   - "Lịch sử đổi trạng thái": mỗi lần gửi duyệt, phê duyệt, từ chối, rút, hết hạn, mỗi lần gọi ECMP một dòng; cột Thời gian · Trạng thái · Tác nhân · Ghi chú. Ghi chú chứa lý do (với gửi duyệt, từ chối, rút) hoặc kết quả ECMP (với lần gọi ECMP). Dấu Cần gửi tay không thành dòng. Bản ghi lần gọi ECMP là Must dù hộp chi tiết là Should.
   - Chân hộp theo người xem: người duyệt, lệnh Chờ duyệt người khác gửi: Từ chối · Phê duyệt. Người gửi, lệnh Chờ duyệt: Rút đề nghị (kèm B11.21 nếu người đó giữ cả vai trò duyệt). Xử lý ca, lệnh Đang thu hồi: Gửi lại. Còn lại: Đóng.
11. **Mọi ô lý do che số điện thoại:** lý do gửi duyệt, lý do từ chối, lý do rút đều được che số điện thoại trước khi lưu; số đã che là thứ duy nhất hiện ở hộp, lịch sử, nhật ký.
12. **Hộp lý do Từ chối và Rút** (PRD-C Quy tắc 6): tiêu đề B11.16 hoặc B11.27, nhãn "Lý do", bộ đếm "N/1000", gợi ý "Tối thiểu 10 ký tự", nút xác nhận tắt dưới 10 ký tự, nút "Quay lại" đóng hộp và xoá lý do đã gõ.
13. **Lệnh đã đổi trạng thái trong lúc đang xem** (PRD-C Quy tắc 9): bấm Phê duyệt, Từ chối, Rút trên lệnh đã được người khác xử lý, đã rút hoặc đã hết hạn; bấm Gửi lại trên lệnh vừa Đã thu hồi: thao tác không được ghi, không gọi ECMP. Hộp lý do đóng; hộp chi tiết mở lại với trạng thái mới và câu B11.17 ở đầu hộp; lý do đã gõ hiện trong ô chỉ đọc ngay dưới câu đó.
14. **Quyết định không ghi được** (PRD-C Quy tắc 9b): Phê duyệt, Từ chối, Rút, Gửi lại, Gửi duyệt mà không ghi được do mất kết nối hoặc lỗi máy chủ thì trạng thái lệnh không đổi, hộp đang mở giữ nguyên cùng lý do đã gõ, hiện B11.18; hết phiên đăng nhập thì B11.19, đăng nhập lại rồi làm lại. Không có câu thành công khi chưa ghi. Không ghi được nhật ký thì theo Quy tắc 8 (B11.29).

**B6.4 Quyền vai trò × hành động**

| Vai trò | Thấy mục trên menu | Tab Thu hồi | Tab Danh sách lệnh | Gửi duyệt | Rút đề nghị | Phê duyệt, Từ chối | Gửi lại |
|---|---|---|---|---|---|---|---|
| Xử lý ca | Có | Có | Có | Có | Chỉ lệnh mình gửi, khi Chờ duyệt | Không | Có |
| Duyệt ca (người duyệt; giả định, quyết định 9) `[ĐỐI CHIẾU]` OI-RC-27 | Có | Không | Có | Không | Không | Chỉ lệnh người khác gửi | Không |
| Người giữ cả Xử lý ca và Duyệt ca | Có | Có | Có | Có | Lệnh mình gửi | Chỉ lệnh người khác gửi | Có |
| Chỉ đọc | Có | Không | Có, chỉ xem | Không | Không | Không | Không |
| Quản trị nội dung, Cấu hình hệ thống | Không | Không | Không | Không | Không | Không | Không |

Nếu công ty chốt Checker là một vai trò ops_* khác (Chỉ đọc, Quản trị nội dung hoặc Cấu hình hệ thống), dòng của vai trò đó trong bảng trên đổi thành dòng Checker: thấy mục, tab Danh sách lệnh, Phê duyệt và Từ chối lệnh người khác gửi. Dòng Quản trị nội dung, Cấu hình hệ thống "Không" chỉ đúng khi vai trò đó không được chọn làm Checker.

Kiểm vai trò ở server mỗi thao tác; gỡ vai trò có hiệu lực ≤ 60 giây; bị gỡ vai trò rồi thao tác thì B11.31. Mở thẳng đường dẫn khi không có quyền: B11.30 thay cho nội dung, không lộ dữ liệu khách, nhật ký có dòng từ chối.

**B6.5 Vòng đời lệnh thu hồi**

```mermaid
stateDiagram-v2
  [*] --> ChoDuyet: Xử lý ca gửi duyệt (không gọi ECMP)
  ChoDuyet: Chờ duyệt
  DangThuHoi: Đang thu hồi
  DaThuHoi: Đã thu hồi
  BiTuChoi: Bị từ chối
  DaRut: Đã rút
  HetHan: Hết hạn
  ChoDuyet --> DangThuHoi: Người duyệt khác người gửi bấm Phê duyệt
  ChoDuyet --> BiTuChoi: Từ chối kèm lý do
  ChoDuyet --> DaRut: Người gửi Rút đề nghị
  ChoDuyet --> HetHan: Quá 7 ngày
  DangThuHoi --> DangThuHoi: ECMP lỗi, tự gửi lại tối đa 72 giờ, rồi dấu Cần gửi tay
  DangThuHoi --> DaThuHoi: ECMP ghi thành công
  DaThuHoi --> [*]
  BiTuChoi --> [*]
  DaRut --> [*]
  HetHan --> [*]
```

Chuyển bị cấm: từ trạng thái cuối sang bất kỳ đâu; gọi ECMP khi chưa duyệt; người gửi tự duyệt hoặc tự từ chối; sửa nội dung lệnh Chờ duyệt; huỷ lệnh sau khi duyệt; Gửi lại lùi mốc 72 giờ; trạng thái khác nhau cho từng mục đích của một lệnh; xoá dữ liệu khi lệnh chưa Đã thu hồi. Timeout: 7 ngày chờ duyệt; 72 giờ tự gửi lại.

### B7. Phụ thuộc giữa Epic `[ĐỐI CHIẾU]`

- Luồng "Cần bạn đồng ý lại" (FR-059) cho khách đồng ý lại sau khi bị thu hồi.
- Ca xung đột (BR-030) và Khoá do đổi chủ số (BR-086) cho cảnh báo ở màn khách.

### B8. Dependencies & Integrations

| Hệ thống | Vai trò | Trạng thái |
|---|---|---|
| ECMP | Trả danh sách đồng ý; ghi lệnh thu hồi theo ứng dụng | Có API theo PO (20/11/2026); chưa có tài liệu hợp đồng (OI-TH-01, 02); mã lỗi cố định chưa có (OI-TH-14) |
| AuthOM | Gán vai trò Xử lý ca và Checker | Checker cụ thể chờ OI-RC-27 |
| OneID Core | Tra hồ sơ; cấp mã lệnh; gửi và thử lại lệnh | Một worker chung cho ba nguồn lệnh thu hồi |
| CSKH | Nhận yêu cầu, xác minh chính chủ | Ngoài Epic |

### B9. Non-Functional Requirements `[ĐỐI CHIẾU]`

| Yêu cầu | Giá trị |
|---|---|
| Gửi lệnh sang ECMP | ≤ 60 giây từ lúc duyệt |
| Ngừng chia sẻ dữ liệu của mục đích | ≤ 1 giây từ lúc ECMP ghi (ADR-129 điểm 18, theo ảnh chụp) |
| Xoá dữ liệu hồ sơ | ≤ 10 giây từ lúc ECMP ghi |
| Tự gửi lại | Tối đa 72 giờ từ lúc duyệt |
| Hạn chờ duyệt | 7 ngày |
| Thời gian chờ ECMP mỗi lượt | Lượt đồng bộ 500 ms + 1 lần thử lại; worker 3000 ms |
| Kiểm vai trò | Ở server mỗi thao tác; gỡ vai trò ≤ 60 giây |
| Công tắc tìm theo số | Hiệu lực ≤ 60 giây |
| Thời gian lưu nhật ký và danh sách lệnh | `[CHƯA CÓ]` chờ Legal (RISK-006-16) |

### B10. Kịch bản nghiệm thu nghiệp vụ

Dữ liệu giả ở B13. Mỗi kịch bản một hành động, một kết quả. "Người duyệt" là người có vai trò Duyệt ca (quyết định 9).

**B10.1 Tìm khách (Quy tắc 1)**
1. Happy: anh Tuấn (Xử lý ca) nhập `uid_7Kq2mX9pLd`, bấm Tìm → mở màn khách chị Lan; đường dẫn không chứa chuỗi đã nhập.
2. Happy: anh Tuấn nhập `0912345678`, bấm Tìm → mở màn khách chị Lan; số không lên đường dẫn.
3. Alt: nhập `0909000111` (khớp hai hồ sơ) → B11.4, không mở hồ sơ nào.
4. Alt: nhập `0933222111` (hồ sơ Khoá do đổi chủ số) → mở màn khách kèm B11.5.
5. Alt: nhập `0944555666` (số đang có ca xung đột mở) → mở màn khách kèm B11.39.
6. Error: nhập `abc` → B11.1.
7. Error: nhập `0900000000` → B11.2.
8. Error: tìm theo số đang tắt, nhập `0912345678` → B11.6.
9. Error: lỗi tạm khi tìm → B11.3 kèm Thử lại.
10. Edge: nhập `0987654321` → màn khách hiện B11.8 ở ô họ tên và hai số che.

**B10.2 Màn khách và gửi duyệt (Quy tắc 2, 3, 11)**
1. Happy: anh Tuấn mở màn chị Lan → mã OneID, "Nguyễn ** Lan", số che; thẻ Cafe Demo và Book Demo; không ô nào tick sẵn; không có ô chọn tất cả.
2. Happy: tick 2 mục đích của Cafe Demo và 1 của Book Demo, nhập lý do 20 ký tự, bấm Gửi duyệt → hộp xác nhận B11.10 với N = 3, M = 2.
3. Happy: gõ đúng mã trong hộp xác nhận, bấm Gửi duyệt → B11.14; hai lệnh Chờ duyệt, mỗi lệnh một mã; hai thẻ có dải B11.33; mục đích đã gửi không còn ô tick, có B11.32; lịch sử của khách có hai dòng.
4. Alt: tick mục đích bắt buộc cho đăng nhập rồi bấm Gửi duyệt → hộp xác nhận có thêm B11.11.
5. Alt: lý do "Gọi 0912345678 xác nhận" → lưu và hiện ở hộp chi tiết, lịch sử dạng số che.
6. Error: lý do 3 ký tự, bấm Gửi duyệt → B11.12, không mở hộp xác nhận.
7. Error: gõ lại sai mã → B11.13, nút Gửi duyệt tắt.
8. Edge: tìm `uid_Zr81nQw5Tt` → B11.9, không có thanh gửi.
9. Error: ECMP không trả danh sách → B11.7 kèm Thử lại; không ô tick, không nút gửi.
10. Error: nhật ký không ghi được, bấm Gửi duyệt trong hộp xác nhận → B11.29, không lệnh nào được tạo.
11. Error: mục đích vừa thuộc lệnh do chị Vy gửi sau lúc anh Tuấn mở màn, anh Tuấn bấm Gửi duyệt → B11.20, không lệnh nào được tạo.

**B10.3 Phê duyệt, từ chối, rút, hết hạn (Quy tắc 4, 5, 10, 12)**
1. Happy: chị Mai (người duyệt) mở menu → số trên mục Thu hồi đồng ý bằng số lệnh Chờ duyệt người khác gửi.
2. Happy: chị Mai bấm dòng lệnh Chờ duyệt Cafe Demo (2 mục đích) của anh Tuấn → hộp chi tiết có B11.15, nút Từ chối, Phê duyệt.
3. Happy: chị Mai bấm Phê duyệt (ECMP ghi được) → nút "Đang gửi…", rồi B11.22, lệnh Đã thu hồi; số trên menu giảm 1.
4. Happy: anh Tuấn mở lại màn chị Lan sau bước 3 → thẻ Cafe Demo còn 1 mục đích (mục đích bắt buộc cho đăng nhập), không còn dải báo lệnh của lệnh vừa thu hồi; thẻ Book Demo giữ 2 mục đích và dải báo lệnh Chờ duyệt.
5. Alt: chị Mai bấm Từ chối → hộp lý do B11.16; lý do 9 ký tự thì nút Từ chối tắt.
6. Alt: chị Mai nhập lý do 15 ký tự, bấm Từ chối → B11.38, lệnh Bị từ chối; hộp chi tiết hiện "Lý do từ chối" kèm tên chị Mai ở đầu hộp.
6b. Alt: chị Mai nhập lý do từ chối "Khách gọi lại từ 0912345678" rồi bấm Từ chối → hộp chi tiết, lịch sử hiện số đã che.
7. Alt: sau bước 6, anh Tuấn mở màn chị Lan → mục đích của lệnh đó tick lại được, không còn dải báo lệnh.
8. Alt: anh Tuấn mở lệnh Chờ duyệt của mình, bấm Rút đề nghị, nhập lý do 12 ký tự, xác nhận → B11.28, lệnh Đã rút; lịch sử có dòng Rút kèm lý do.
9. Alt: anh Tuấn bấm Rút đề nghị trên dải báo lệnh ở màn khách → mở hộp B11.27, không mở hộp chi tiết.
10. Error: anh Khoa (giữ cả Xử lý ca và Duyệt ca) mở lệnh mình gửi → B11.21, không có nút Phê duyệt, Từ chối.
11. Alt: anh Khoa mở lệnh Chờ duyệt của anh Tuấn → có Từ chối, Phê duyệt.
12. Edge: lệnh Chờ duyệt quá 7 ngày → Hết hạn; lịch sử có dòng Hết hạn, tác nhân "Hệ thống".
13. Edge: chị Mai bấm Quay lại trong hộp lý do → hộp đóng, lý do đã gõ bị xoá, lệnh vẫn Chờ duyệt.

**B10.4 ECMP lỗi và gửi lại (Quy tắc 6)**
1. Alt: ECMP không trả lời, chị Mai bấm Phê duyệt → lệnh Đang thu hồi, B11.23; tab Danh sách lệnh thu hồi có số 1.
2. Alt: giả lập hết 72 giờ → dấu Cần gửi tay, hộp chi tiết có B11.35; nút lọc nhanh "Cần gửi tay (1)".
3. Alt: anh Tuấn bấm "Cần gửi tay (1)" → chỉ còn lệnh Cần gửi tay, xếp Cũ nhất trước.
4. Alt: anh Tuấn bấm "Cần gửi tay (1)" lần nữa → bỏ lọc, về Mới nhất trước.
5. Happy: anh Tuấn bấm Gửi lại trên dòng (ECMP ghi được) → "Đang gửi…", hộp chi tiết không mở; lệnh Đã thu hồi; số trên tab giảm.
6. Error: lệnh đã hết 72 giờ (Cần gửi tay), anh Tuấn bấm Gửi lại khi ECMP vẫn lỗi → lệnh giữ Đang thu hồi với dấu Cần gửi tay, B11.24; lịch sử thêm một dòng gọi ECMP.
6b. Error: lệnh Đang thu hồi còn trong 72 giờ, anh Tuấn bấm Gửi lại khi ECMP vẫn lỗi → lệnh giữ Đang thu hồi, không có dấu Cần gửi tay, B11.23; lịch sử thêm một dòng gọi ECMP.
7. Edge: anh Tuấn bấm Gửi lại hai lần liên tiếp → lần thứ hai không có tác dụng; lịch sử chỉ thêm một dòng gọi ECMP.
8. Edge: hệ thống tự gửi lại thành công một lệnh → sau khi tải lại, lệnh Đã thu hồi và số trên tab đúng.
9. Edge: hộp chi tiết lệnh Đang thu hồi có B11.34 và B11.36 với số lần, thời điểm lần gần nhất.
10. Edge: khách vừa tự thu hồi trên app một mục đích của lệnh Chờ duyệt, chị Mai bấm Phê duyệt → lệnh Đã thu hồi.

**B10.5 Quyền (B6.4)**
1. Anh Tú (Chỉ đọc) mở mục → chỉ tab Danh sách lệnh, không có nút nào ngoài Đóng.
2. Anh Nam (Cấu hình hệ thống) không thấy mục trên menu.
3. Anh Nam mở thẳng mục → B11.30, không có dữ liệu khách.
4. Chị Mai (người duyệt) mở mục → không có tab Thu hồi, không có nút Gửi lại.
5. Anh Tuấn bị gỡ vai trò Xử lý ca rồi bấm Gửi lại → B11.31, lệnh không đổi.

**B10.6 Danh sách lệnh (Quy tắc 9)**
1. Happy: anh Tú nhập mã lệnh có sẵn, bấm Tìm → đúng một dòng.
2. Happy: anh Tú nhập `uid_7Kq2mX9pLd`, bấm Tìm → mọi lệnh của chị Lan.
3. Alt: anh Tú gõ mã lệnh nhưng chưa bấm Tìm → danh sách không đổi.
4. Happy: anh Tú lọc Người thực hiện = chị Vy → chỉ lệnh chị Vy gửi.
5. Alt: anh Tú lọc Tình trạng = Bị từ chối → chỉ lệnh Bị từ chối.
6. Alt: anh Tú lọc Ứng dụng = Book Demo → chỉ lệnh của Book Demo.
7. Alt: anh Tú đổi Sắp xếp sang Cũ nhất trước → thứ tự đảo.
8. Error: anh Tú tìm `ZZZZZZZZ` → B11.37.
9. Edge: 25 lệnh → trang 1 có 10 dòng, khung lọc đứng yên khi cuộn.
10. Edge: bảng không có cột lý do, họ tên, số điện thoại.

**B10.7 Lệnh đổi trạng thái khi đang xem, quyết định không ghi được (Quy tắc 13, 14)**
1. Error: chị Mai đang mở lệnh Chờ duyệt thì anh Đức phê duyệt lệnh đó; chị Mai bấm Phê duyệt → B11.17 với tên anh Đức; không gọi ECMP lần hai.
2. Error: chị Mai đang gõ lý do từ chối thì anh Tuấn rút lệnh; chị Mai bấm Từ chối → B11.17; lý do đã gõ hiện trong ô chỉ đọc.
3. Error: anh Tuấn bấm Rút đề nghị trên lệnh vừa được phê duyệt → B11.17, lệnh giữ Đang thu hồi.
4. Error: mất kết nối, chị Mai bấm Phê duyệt → B11.18, lệnh giữ Chờ duyệt.
5. Error: mất kết nối, chị Mai bấm Từ chối trong hộp lý do → B11.18, hộp và lý do giữ nguyên.
6. Error: hết phiên đăng nhập, anh Tuấn bấm Rút đề nghị → B11.19, lệnh giữ Chờ duyệt.
7. Error: nhật ký không ghi được, chị Mai bấm Phê duyệt → B11.29, lệnh giữ Chờ duyệt, không gọi ECMP.
8. Error: nhật ký không ghi được, anh Tuấn bấm Gửi lại → B11.29, không gọi ECMP.

**B10.8 Xoá dữ liệu và nhật ký (Quy tắc 7, 8)** — kiểm ở công ty, nguyên mẫu không hiện
1. Lệnh có mục đích chia sẻ hồ sơ đạt Đã thu hồi → trong 10 giây dòng hồ sơ chưa xác minh của mục đích đó bị xoá; dòng đã xác minh giữ; nhật ký có bằng chứng xoá không chứa giá trị.
2. Ghi bằng chứng lỗi → không xoá; dữ liệu được đánh dấu và thử lại.
3. Lệnh Bị từ chối → không xoá gì.
4. Mỗi thao tác ở B10.1–B10.7 → một dòng nhật ký; tìm theo số không ghi số đã gõ.

### B11. Câu chữ hiển thị

Giữ nguyên câu chữ của FR-057 (theo ảnh chụp 10/12/2026). Câu nháp do Lab đặt có nhãn "nháp".

| # | Tình huống | Câu | Nút |
|---|---|---|---|
| 11.1 | Ô tìm sai dạng | "Nhập mã OneID hoặc số điện thoại." | — |
| 11.2 | Không tìm thấy | "Không tìm thấy khách hàng khớp với thông tin đã nhập." | — |
| 11.3 | Lỗi tạm khi tìm | "Chưa tìm được. Vui lòng thử lại." | "Thử lại" |
| 11.4 | Số khớp hơn một hồ sơ | "Số điện thoại này cần kiểm tra thêm. Vui lòng nhập mã OneID." | — |
| 11.5 | Hồ sơ Khoá do đổi chủ số | "Số điện thoại này thuộc hồ sơ đang khoá do đổi chủ số. Kiểm tra kỹ người yêu cầu trước khi thu hồi." | — |
| 11.6 | Tìm theo số đang tắt | "Chỉ tìm được theo mã OneID." | — |
| 11.7 | ECMP không trả danh sách | "Chưa tải được danh sách đồng ý. Vui lòng thử lại." | "Thử lại" |
| 11.8 | Hồ sơ không có họ tên | "Chưa có họ tên" | — |
| 11.9 | Không còn đồng ý | "Khách hàng không có đồng ý nào đang hiệu lực." | — |
| 11.10 | Hộp xác nhận gửi duyệt | "Gửi duyệt thu hồi {N} mục đích của {M} ứng dụng cho khách hàng {mã OneID}? Lệnh chỉ gửi sang ECMP sau khi người duyệt phê duyệt. Sau khi thu hồi, chỉ khách hàng mới đồng ý lại được. Dữ liệu hồ sơ chưa xác minh đã ghi theo mục đích bị thu hồi sẽ bị xoá." | "Gửi duyệt", "Huỷ" |
| 11.11 | Mục đích bắt buộc cho đăng nhập | "Mục đích này bắt buộc để đăng nhập [Tên app]. Khách hàng sẽ phải đồng ý lại để tiếp tục đăng nhập." | — |
| 11.12 | Lý do sai độ dài | "Vui lòng nhập lý do thu hồi, từ 5 đến 500 ký tự." | — |
| 11.13 | Gõ lại mã không khớp | "Mã OneID không khớp với khách hàng đang xem." | — |
| 11.14 | Gửi duyệt xong | "Đã gửi duyệt." | — |
| 11.15 | Hộp chi tiết lệnh Chờ duyệt (người duyệt) | "Lệnh chờ duyệt. Lệnh chỉ gửi sang ECMP sau khi được phê duyệt. Đồng ý của khách với các mục đích trên vẫn còn hiệu lực." | "Phê duyệt", "Từ chối" |
| 11.16 | Hộp lý do Từ chối (mẫu PRD-C Quy tắc 6) | Tiêu đề "Từ chối lệnh thu hồi"; nhãn "Lý do"; bộ đếm "N/1000"; gợi ý "Tối thiểu 10 ký tự" | "Từ chối", "Quay lại" |
| 11.17 | Lệnh đã đổi trạng thái khi đang xem (nháp, theo PRD-C B11.13) | "Lệnh này đã chuyển sang {trạng thái} lúc {HH:mm}{, bởi tên người}. Thao tác của anh không được ghi nhận." | — |
| 11.18 | Quyết định không ghi được (PRD-C B11.30) | "Chưa ghi được quyết định. Kiểm tra kết nối rồi thử lại." | — |
| 11.19 | Hết phiên đăng nhập (PRD-C B11.31) | "Phiên đăng nhập đã hết. Anh đăng nhập lại rồi làm lại thao tác." | — |
| 11.20 | Mục đích vừa thuộc lệnh khác khi gửi duyệt (nháp) | "Mục đích {tên mục đích} vừa thuộc lệnh {mã lệnh}. Tải lại màn khách rồi chọn lại." | "Tải lại" |
| 11.21 | Tự duyệt lệnh của mình | "Bạn không phê duyệt hoặc từ chối được lệnh do chính mình gửi." | — |
| 11.22 | ECMP ghi thành công | "Đã thu hồi." | — |
| 11.23 | ECMP lỗi, còn trong 72 giờ | "Chưa thu hồi được. Hệ thống đang gửi lại lệnh thu hồi." | — |
| 11.24 | Hết 72 giờ, ECMP vẫn lỗi | "Chưa thu hồi được. Lệnh cần gửi lại bằng tay." | — |
| 11.25 | Nút đang chờ ECMP | "Đang gửi…" (không bấm được) | — |
| 11.26 | Tên trạng thái | "Chờ duyệt", "Đang thu hồi", "Đã thu hồi", "Bị từ chối", "Đã rút", "Hết hạn"; dấu "Cần gửi tay" | — |
| 11.27 | Hộp Rút đề nghị (nháp, mẫu PRD-C Quy tắc 6) | Tiêu đề "Rút đề nghị"; câu "Rút đề nghị thu hồi {mã lệnh}? Lệnh sẽ không được gửi sang ECMP. Đồng ý của khách không thay đổi."; nhãn "Lý do"; bộ đếm "N/1000"; gợi ý "Tối thiểu 10 ký tự" | "Rút đề nghị", "Quay lại" |
| 11.28 | Rút xong (nháp) | "Đã rút đề nghị." | — |
| 11.29 | Không ghi được nhật ký | "Chưa thực hiện được. Vui lòng thử lại." | "Thử lại" |
| 11.30 | Không có quyền mở mục | "Bạn không có quyền xem mục này." | — |
| 11.31 | Bị gỡ vai trò rồi thao tác | "Bạn không có quyền thực hiện thao tác này." | — |
| 11.32 | Ghi chú dòng mục đích | "Thuộc lệnh {mã lệnh} đang chờ duyệt" / "Thuộc lệnh {mã lệnh} đang thu hồi" | — |
| 11.33 | Dải báo lệnh | "Lệnh {mã lệnh} · {N} mục đích · {thời điểm gửi duyệt} · Chờ duyệt" (hoặc "· Đang thu hồi", kèm "Cần gửi tay") | "Rút đề nghị" (chỉ người gửi) / "Gửi lại" |
| 11.34 | Chi tiết lệnh đang thu hồi | "Lệnh đang thu hồi. Đồng ý của khách với các mục đích trên vẫn còn hiệu lực." | "Gửi lại" |
| 11.35 | Chi tiết lệnh cần gửi tay | "Đã hết 72 giờ tự gửi lại. Lệnh cần gửi lại bằng tay. Đồng ý của khách với các mục đích trên vẫn còn hiệu lực." | "Gửi lại" |
| 11.36 | Số lần tự gửi lại | "Hệ thống đã tự gửi lại {N} lần, lần gần nhất {dd/MM/yyyy HH:mm}." | — |
| 11.37 | Danh sách trống, tìm hoặc lọc không ra | "Không có lệnh nào khớp." | — |
| 11.38 | Từ chối xong (nháp) | "Đã từ chối lệnh." | — |
| 11.39 | Số đang có ca xung đột mở (nháp, chờ OI-TH-12) | "Số điện thoại này đang có ca xung đột mở. Kiểm tra kỹ người yêu cầu trước khi thu hồi." | — |
| 11.40 | Nhãn lý do trong hộp chi tiết (nháp) | "Lý do gửi duyệt" · "Lý do từ chối" · "Lý do rút" | — |
| 11.41 | Lịch sử lệnh của khách trống (anh đồng ý 10/12/2026 22:15) | "Khách hàng này chưa có lệnh thu hồi nào." | — |

Câu 11.39 là nháp tới khi OI-TH-12 có câu chính thức.

### B12. Từ dùng trong tài liệu `[ĐỐI CHIẾU]`

- **Lệnh thu hồi:** một khách × một ứng dụng × các mục đích được tick trong một lần gửi. Mã lệnh 8 ký tự Crockford base32 in hoa.
- **Dải báo lệnh:** chỉ báo trong thẻ ứng dụng ở màn khách cho mỗi lệnh Chờ duyệt hoặc Đang thu hồi.
- **Cần gửi tay:** dấu phụ của lệnh Đang thu hồi khi hết 72 giờ tự gửi lại; không phải trạng thái.

### B13. Persona và dữ liệu mẫu `[ĐỐI CHIẾU]`

| Người hoặc đối tượng | Giá trị giả |
|---|---|
| Anh Tuấn, chị Vy | Xử lý ca (người gửi) |
| Chị Mai, anh Đức | Duyệt ca (người duyệt, quyết định 9) |
| Anh Khoa | Giữ cả Xử lý ca và Duyệt ca |
| Anh Tú | Chỉ đọc |
| Anh Nam | Cấu hình hệ thống (không vào được mục) |
| Chị Lan (khách hàng; khác chị Lan nhân sự Cấu hình hệ thống trong nguyên mẫu) | `uid_7Kq2mX9pLd`, `0912345678`; Cafe Demo 3 mục đích (1 bắt buộc cho đăng nhập), Book Demo 2 mục đích |
| Hồ sơ không họ tên | `0987654321`, hai số |
| Hồ sơ Khoá do đổi chủ số | `0933222111` |
| Số khớp hai hồ sơ | `0909000111` |
| Số đang có ca xung đột mở | `0944555666` |
| Khách không còn đồng ý | `uid_Zr81nQw5Tt` |

### B14. Industry Lens

| Trường | Nội dung |
|---|---|
| Ngành và quy định | Dữ liệu cá nhân; Luật 91/2025/QH15, NĐ 356/2025/NĐ-CP `unverified-current-source` |
| Quyền của chủ thể dữ liệu | Rút lại đồng ý; nhân sự thu hồi thay theo yêu cầu đã xác minh |
| Nguyên tắc kiểm soát | Maker–checker; nhật ký không sửa xoá; tối thiểu dữ liệu hiển thị |
| Rủi ro ngành | Thu hồi nhầm không đảo ngược; chậm thu hồi khi chờ duyệt |
| Câu cho Legal/DPO | OI-TH-05, 06, 17 |

### B15. Rủi ro, Open Risks, Câu hỏi mở

**Câu loại D đã trả lời**

1. Nhãn nút và trạng thái của người duyệt: anh chốt 10/12/2026 17:35 "Đổi thành Phê duyệt / Từ chối (Bị từ chối) cho đồng nhất portal" (quyết định 6). Lý do: ở Yêu cầu phê duyệt, "Trả lại" nghĩa là gửi về để sửa, còn lệnh thu hồi bị trả về thì kết thúc luôn; giữ chữ của repo sẽ làm một chữ mang hai nghĩa trên cùng portal.

2. Vai trò làm người duyệt: anh chốt 10/12/2026 18:04 "Duyệt ca (ít người thấy dữ liệu khách nhất, gắn nhãn giả định)" (quyết định 9). Phương án đã cân nhắc: Cấu hình hệ thống; mọi vai trò ops_* khác Xử lý ca.

**Open Risks** (giữ theo PRD tổng hợp mục 13): RISK-006-12 (số yêu cầu mỗi tháng), RISK-006-16 (thời gian lưu nhật ký), RISK-006-17 (nhiều lần gọi cho một ứng dụng), RISK-006-18 (lệnh tồn khi ECMP lỗi cố định), RISK-006-19 (xoá không đảo ngược). Lệnh có thể chờ duyệt 7 ngày trong khi dữ liệu vẫn chia sẻ (OI-TH-06).

**Câu hỏi mở**

| Mã | Câu hỏi | Ai | Đích |
|---|---|---|---|
| OI-RC-27 | Vai trò nào làm Checker; mỗi vai trò xem được màn nào | SA, Security | Chặn Plan v6 |
| OI-TH-05 | Tra và xem hồ sơ dạng che có cần căn cứ riêng | Legal/DPO | Trước go-live |
| OI-TH-06 | Hạn phản hồi khi khách yêu cầu qua CSKH | Legal | Trước go-live |
| OI-TH-17 | Phạm vi dữ liệu hồ sơ phải xoá | Legal/DPO | Trước go-live |
| OI-TH-04 | Khi nào một số ra nhiều hồ sơ | SA | Trước approve architecture |
| OI-TH-09 | Dòng "Điều khoản OneID" của consent gộp có hiện, có thu hồi được | PO, ECMP | Trước approve design |
| OI-TH-12 | Câu cảnh báo khi số đang có ca xung đột mở | Design, PO | Trước approve design |
| OI-TH-14 | Mã lỗi ECMP nào là lỗi cố định | ECMP, PO | Trước approve architecture |
| OI-TH-01, 02, 13 | Hợp đồng API ECMP | ECMP, SA | Trước Plan v6 |

### B16. Mã hiện có bị chạm (theo ảnh chụp 10/12/2026)

FR-057, FR-059; US-102…US-111; BR-088…BR-092; BR-010, BR-014, BR-015, BR-030, BR-065, BR-082, BR-086 (dẫn chiếu); NFR-001; AC-303, AC-304, AC-1216, AC-1237, AC-1258, AC-1259, AC-1261, AC-1268, AC-1274, AC-1290, AC-1292, AC-1376 (dẫn theo BR và story, chưa đọc từng AC). Ở công ty kiểm lại file đang hiệu lực, US cha, pack DRAFT.

## C. Việc phải làm ở công ty

### C1. Cần đối chiếu effective truth

| # | Điều gói đang giả định | Theo ảnh chụp ngày | Kiểm ở đâu | Nếu khác thì ảnh hưởng |
|---|---|---|---|---|
| 1 | Checker là người có vai trò ops_* khác người gửi, không có vai trò riêng "Duyệt ca" (owner chốt 08/12/2026); vai trò cụ thể chưa có. Lab dùng Duyệt ca, gắn nhãn giả định (anh chốt 18:04, quyết định 9) | 10/12/2026 | OI-RC-27, repo | B6.4, B13, nguyên mẫu |
| 2 | Nghiệp vụ theo repo sprint/6 d713713f (proposal DRAFT) | 10/12/2026 | Repo, sau approve product v6 | Toàn bộ B6.3 |
| 3 | Story Jira (JIRA-02…JIRA-07) còn mô tả bản một người, 2 trạng thái | 10/12/2026 | Jira | Cập nhật story sau approve product (anh quyết 10/12/2026 16:57) |
| 4 | Mã AC dẫn theo BR và story, chưa đọc từng AC | 10/12/2026 | Repo | B10, B11, B16 |
| 5 | Hộp lý do Từ chối, Rút theo mẫu chung PRD-C (10–1000, "Quay lại"); repo không có độ dài, câu repo "Vui lòng nhập lý do trả lại." kèm nút "Huỷ" không còn dùng vì nút tắt dưới 10 ký tự | 10/12/2026 | Repo FR-057 câu chữ | Quyết định 7, B11.16 |
| 6 | Nhật ký của mục chỉ xem trong mục (lịch sử lệnh), không hiện ở Nhật ký hệ thống | 10/12/2026 | Architecture v6, BR-092 | PRD-G |
| 7 | Giao diện mô phỏng EP-005 v0.1 còn bản một người tự thu hồi | 20/11/2026 | Repo prototype | Không ảnh hưởng gói; nguyên mẫu Lab thay |
| 8 | Repo ghi nút "Duyệt", "Trả lại", trạng thái "Bị trả lại"; gói đổi thành "Phê duyệt", "Từ chối", "Bị từ chối" (quyết định 6) | 10/12/2026 | Repo FR-057 câu chữ, BR-091, AC của US-107 | Gửi feedback product sửa câu chữ FR-057 và AC liên quan; story Jira cập nhật cùng đợt sau approve product |
| 9 | Lý do rút là trường mới so với dữ liệu lệnh ở mục 6 của PRD tổng hợp (lệnh có người rút, không có lý do rút) | 10/12/2026 | Repo BR-091, BR-092 | Quyết định 8, Quy tắc 4, 10 |
| 10 | Quy tắc 13, 14 (kế thừa PRD-C Quy tắc 9, 9b) chưa có trong FR-057 | 10/12/2026 | Repo FR-057 | Feedback product thêm luật |
| 11 | Lệnh thu hồi không vào hàng chờ chung là ngoại lệ của PA1 PRD-C | 10/12/2026 | PRD-C ở công ty | Quyết định 3 |

### C2. Ký hiệu cần thay bằng định danh thật

| Ký hiệu | Nghĩa | Tài liệu gốc để tra |
|---|---|---|
| JIRA-01 | Epic Thu hồi đồng ý thay khách | PRD tổng hợp v0.1 |
| JIRA-02…JIRA-07 | Sáu story con của Epic | PRD tổng hợp v0.1 mục 11 |

### C3. Câu hỏi chỉ trả lời được ở công ty

| # | Câu hỏi | Hỏi ai | Chặn gì |
|---|---|---|---|
| 1 | OI-RC-27: Checker cụ thể | SA, Security | Ma trận quyền B6.4 |
| 2 | Hợp đồng API ECMP | ECMP, SA | Màn khách, lịch sử gọi ECMP |
| 3 | OI-TH-05, 06, 17 | Legal/DPO | Tìm khách, hạn chờ duyệt, câu báo xoá |

### C4. Bước tiếp theo ở công ty

1. Đối chiếu C1, thay ký hiệu C2.
2. Phần A → Discovery summary; quyết định A4 → sổ Quyết định (sau khi anh duyệt).
3. Phần B → solution brief v0.2; gửi feedback product sửa câu chữ FR-057 và AC liên quan theo quyết định 6 (C1 dòng 8).
4. Cập nhật mô tả Epic và 6 story Jira sau approve product v6.

## Tự kiểm trước khi chốt ở Lab

- [x] Không có URL nội bộ, tên tenant hay app thật, số Jira, email, dữ liệu khách thật
- [x] Không có mã mới hay mã tạm; mã cũ ghi "theo ảnh chụp" và có dòng ở C1
- [x] Phần A có vấn đề gốc, ≥ 2 phương án, checklist, phản biện 5 góc, kết luận khả thi
- [x] KPI có công thức, nguồn đo, và ghi rõ đã đo được chưa
- [x] Mỗi tính năng Must có ≥ 1 kịch bản Happy và kịch bản Error
- [x] A5 mô tả đủ những gì nguyên mẫu chứng minh
- [x] Không còn "chờ SA / chờ ECMP" trong kịch bản
- [x] File tự đứng được

## Nguồn

- PRD tổng hợp Thu hồi đồng ý thay khách v0.1 (Vision, anh duyệt 10/12/2026 16:57), đọc repo PRISM sprint/6 commit d713713f ngày 10/12/2026.
- Giao diện mô phỏng EP-005 Thu hồi đồng ý v0.1 (20/11/2026).
- Gói đã chốt ở Lab: PRD-C Yêu cầu phê duyệt v1.11; PRD-D Ca xung đột v1.4; PRD-G lát 1 v1.1.

## Nhật ký phiên bản

| Ngày | Phiên bản | Thay đổi |
|---|---|---|
| 10/12/2026 | v0.1 | Tạo gói từ PRD tổng hợp v0.1 và luật chung của portal |
| 10/12/2026 | v0.2 | Áp lời anh 17:35 (Phê duyệt, Từ chối, Bị từ chối; quyết định 6). Sửa theo chấm Happy Hogan vòng 1 (55/100): che số ở mọi ô lý do; chống gọi lặp đủ câu nguồn; Checker theo lời owner 08/12 thành câu D (B15 câu 2); quyết định 3 loại B, ghi ngoại lệ PRD-C; hộp lý do theo mẫu chung; B16 đủ mã; Quy tắc 13, 14 kế thừa PRD-C 9, 9b; bốn ca biên của nguồn; B10 tách một hành động mỗi kịch bản, thêm B10.6–B10.8; lý do từ chối, rút hiện ở đầu hộp và lịch sử. Sửa M1, M2 của chấm vòng 2 (91,25, Đạt có điều kiện): sơ đồ B6.5, B10.3.4, B10.3.6b, B10.4.6b, B13. Áp lời anh 18:04: người duyệt là Duyệt ca (quyết định 9, B15 câu 2) |
| 10/12/2026 | v0.3 | MVP v22 nghiệm thu Đạt vòng 1 (biên bản v22): điền A5; B13 ghi chị Lan khách khác chị Lan nhân sự |
| 10/12/2026 | v0.5 | MVP v23 Đạt vòng 2: A5 ghi B11.41 và 3 sửa bảng giả lập; bỏ chữ "nháp" ở B11.41 |
| 10/12/2026 | v0.4 | Anh final check MVP v22 lúc 22:15 ("Đạt, đóng việc"), xác nhận quyết định loại B; thêm câu nháp 11.41 cho lịch sử lệnh của khách trống (anh đồng ý 22:15, đưa vào v23) |
