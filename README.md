# Không Gian Số Nội Bộ · TTG Inside

Bộ tiện ích nội bộ dành cho cán bộ **VietinBank Chi nhánh Tây Tiền Giang**, thiết kế cho điện thoại.
Phiên bản 2.8.1 – 05/12/2026: Tra cứu hóa đơn nhận file ZIP, mở trang Thuế bằng Chrome, lưu tạm lô trên máy 24 giờ. Bản 2.8.0 – 04/12/2026: thêm nhóm Thanh toán – Kế toán với I018 – Tra cứu hóa đơn. Bản 2.7.0 – 18/11/2026: thêm nhóm Xe công tác – I015 Đặt xe công tác, I016 Điều phối và theo dõi xe, I017 Chuyến xe của tôi. Bản 2.6.0 – 17/11/2026: thêm I014 – QR thu học phí (nhúng ứng dụng ở link GitHub riêng, nút chia sẻ link và mã QR của link cho nhà trường). Bản 2.5.1 – 16/11/2026: thiệp Tết thêm kiểu "Theo mệnh khách hàng" (nhập ngày sinh → âm lịch, can chi, mệnh nạp âm, màu hợp mệnh, huy hiệu mệnh). Bản 2.5.0 – 16/11/2026: I013 thêm 3 dịp – Giáng sinh (12 mẫu), Năm mới (10 mẫu), Tết Nguyên đán (15 mẫu, con giáp tự đổi theo năm) – cùng 19 bản nhạc và 26 lời chúc; dịp tự sắp theo ngày gần nhất; menu "Mở dịp thiệp mới + gửi thông báo". Bản 2.4.0 – 13/11/2026: I013 thêm 15 mẫu Ngày Nhà giáo Việt Nam 20/11 (lời chúc, nhạc "Lời tri ân" tự sáng tác: piano, đàn tranh, hộp nhạc), xưng hô Thầy, thanh căn ảnh đặt ngay trên phần xem trước (phóng to, lên/xuống, trái/phải, kéo trực tiếp trên thiệp); menu mở Thiệp chúc mừng cho tất cả cán bộ kèm thông báo; Dải Hoa nở dựng lại theo Quy chuẩn NDTH v1.0. Bản 2.3.0 – 12/11/2026: thêm I013 Thiệp chúc mừng (10 mẫu sinh nhật, xuất video MP4 hoặc ảnh PNG, nhạc tự phối, gợi ý lời chúc bằng AI, tạo theo lô từ Excel); thêm sheet DungThu để cấp quyền dùng thử theo từng cán bộ. Bản 2.2.0: I012 dùng lại webapp Tìm ATM VietinBank v1.1. Bản 2.1.x: thông báo popup, chuông cho mọi cán bộ, I011.

| Nhóm | Tiện ích | Mô tả |
|---|---|---|
| Thông tin | Bản tin sáng (I005) | Bản tin 06:30 mỗi sáng: điểm nhấn, lưu ý và gợi ý điều hành, chỉ số thị trường, văn bản sắp hiệu lực, tin địa bàn, chính sách, cạnh tranh; xem lại 30 ngày |
| Thẻ ATM | Quản lý thẻ ATM bị máy thu (I006) | Chụp thẻ để đọc tự động số thẻ, họ tên, ngân hàng (đọc ngay trên điện thoại); nhập theo lô và email phòng nhận; sổ thẻ nhóm theo ngân hàng; trả thẻ, in phiếu BM09-GNT hoặc gửi qua email file PDF / Word (Word dùng đúng mẫu BM09 gốc, sửa được) |
| Thẻ ATM | Báo cáo thẻ ATM máy thu (I007) | Thẻ tồn theo thời gian giữ, theo ngân hàng, theo phòng; thẻ đã trả trong kỳ; thẻ quá hạn cần hủy: xuất danh sách rà soát, tải CSV, thực hiện hủy; tra cứu thẻ đã hủy |
| Mã QR | Tạo QR kết nối WiFi | 4 bước: chọn điểm giao dịch → chọn mạng WiFi → quét thử → in thẻ niêm yết A6 |
| Chi phí | Quản lý chi phí (I003) | Hạn mức phê duyệt còn lại theo thời gian thực; trưởng/phó phòng nhập khoản đã duyệt; PGĐ, Giám đốc, kế toán xem theo quyền |
| Chi phí | Báo cáo chi phí (I004) | Tổng quan, dự báo hạn mức, theo phòng/nhóm, ma trận, xu hướng 12 tháng, kế hoạch năm, khoản lớn/lặp lại, nhận xét AI |
| Phục vụ khách hàng | Tính lãi tiết kiệm (I011) | Tiền lãi theo 5 phương thức lĩnh lãi, lịch lĩnh lãi; so sánh cầm cố sổ với rút trước hạn. Tham số ở sheet TL_CauHinh |
| Phục vụ khách hàng | ATM và điểm giao dịch (I012) | Danh sách ATM/CDM và điểm giao dịch đọc từ file quản lý ATM; tìm kiếm, lọc, tìm điểm gần nhất, bản đồ, chỉ đường Google Maps |
| Phục vụ khách hàng | Thiệp chúc mừng (I013) | Tạo thiệp video (MP4 9:16, ~13 giây, có nhạc) hoặc ảnh (PNG) chúc mừng khách hàng; 10 mẫu sinh nhật × 3 tông màu; gắn ảnh khách; tạo theo danh sách Excel |
| Xe công tác | Đặt xe công tác (I015) | Tình trạng xe, lịch xe trong ngày; đặt xe; báo ngay còn xe hay hết xe kèm giờ rảnh sớm nhất; lịch sử yêu cầu |
| Xe công tác | Điều phối và theo dõi xe (I016) | Lãnh đạo Phòng TCTH giao xe, tài xế hoặc không duyệt; ưu tiên Phó Giám đốc; bản đồ, tiến trình chuyến; hoàn thành thay; báo cáo km (Excel, PDF). Ban Giám đốc chỉ xem |
| Xe công tác | Chuyến xe của tôi (I017) | Tài xế nhận chuyến, bắt đầu hành trình (ghi vị trí, giữ màn hình sáng), giữ 2 giây để kết thúc |
| Thanh toán – Kế toán | Tra cứu hóa đơn (I018) | Chọn nhiều hóa đơn PDF/XML, tự đọc MST, ký hiệu, số, tổng tiền; chạm để chép khi tra cứu trên trang Thuế; gắn và cắt gọn ảnh kết quả; xuất zip mỗi hóa đơn 1 thư mục |
| Công tác Đảng | Bản tin Chi bộ (I025) | Văn bản sinh hoạt chi bộ, chuyên đề, báo cáo → slide 2 mẫu, lời đọc, giọng đọc Vbee, video MP4 có nhãn AI |
| Mã QR | Tạo QR theo yêu cầu | Biểu mẫu tạo mã: đường link, gọi điện, tin nhắn, email, danh thiếp, văn bản; ô nhập tự nhận dạng |







## v2.21.1 · 30/12/2026 – Bản tin Chi bộ: Vbee tự chọn chế độ hợp với gói
- Sửa lỗi "400 BAD_REQUEST: This feature is not supported in user package": gói Vbee không có Realtime API thì chương trình tự chuyển sang **Batch API** (mode async, cả slide 1 lần, dùng được mọi giọng kể cả Huỳnh VOV, Thu Huyền Tin Tức), rồi tới **API cũ** (Create speech). Chế độ chạy được được ghi nhớ (thuộc tính CBT_VBEE_OK); muốn cố định thì đặt VBEE_CHE_DO ở BT_CauHinh.
- Vbee gửi kết quả Batch về chính web app (`doPost?cbt=vbee&k=<khóa ngẫu nhiên>`); máy chủ tải ngay file mp3 (link Vbee hết hạn sau 3 phút) rồi trả cho máy. Vbee xử lý lâu: bấm tạo lại, không gửi trùng yêu cầu.
- Âm thanh cũ chỉ bị thay khi đã tạo xong âm thanh mới. Lỗi Vbee ghi vào BT_NhatKy. Gặp lỗi gói/khóa/hết ký tự thì dừng ngay, không thử tiếp các slide còn lại.
- Menu mới **Bản tin Chi bộ: kiểm tra kết nối Vbee**: thử cả 3 chế độ với 1 câu ngắn, báo chế độ nào dùng được (không hiện token).
- Sửa: 2 bản tin tạo cùng 1 giây bị trùng mã.

## v2.21.0 · 29/12/2026 – Bản tin Chi bộ (I025), nhóm Công tác Đảng
- Màn hình mới **Bản tin Chi bộ** cho 3 chi bộ, dùng tốt trên điện thoại và máy tính, 4 bước:
  1. Tải văn bản (.docx, .pdf có chữ, .txt hoặc dán nội dung), chọn loại: *Sinh hoạt chuyên đề* (lời đọc giữ nguyên văn, AI chỉ đặt tiêu đề, ý chính), *Bản tin sinh hoạt chi bộ*, *Báo cáo* (tổng kết, sơ kết, CX…); chọn mẫu *VietinBank* (NDTH: nền xanh, logo góc phải, Dải Hoa nở) hoặc *Đỏ – vàng*. Máy bỏ phần quốc hiệu, số, ngày, nơi nhận, chữ ký.
  2. Slide và lời đọc: xem trước từng slide, sửa tiêu đề, ý, lời đọc, đổi thứ tự, thêm/xóa slide, chọn giọng riêng từng slide; AI viết lại lời đọc 1 slide. Bấm **Xác nhận** → chuyển lời đọc sang Vbee.
  3. Giọng đọc Vbee: chọn giọng (danh sách ở sheet BT_Giong, mặc định Huỳnh VOV và Thu Huyền Tin Tức), tốc độ, nghe thử. Mỗi slide cắt đoạn ≤ 290 ký tự gửi Vbee (Realtime API, tối đa 300 ký tự/lần), lưu mp3 ở Drive. Máy tự kiểm tra từng file (giải mã được, có tiếng, thời lượng hợp với độ dài lời đọc), file bất thường tạo lại 1 lần. Sửa lời đọc slide nào chỉ tạo lại slide đó.
  4. Video MP4 ghép ngay trên máy (H.264/AAC qua WebCodecs, dự phòng ghi hình trực tiếp): HD 720p hoặc Full HD, chuyển cảnh mờ dần, phụ đề theo đoạn âm thanh, ảnh MC ở mở đầu/kết thúc (bắt buộc xác nhận người trong ảnh đồng ý), nhãn **“Giọng đọc được tạo bằng AI”** cố định ở chân slide. Tải thêm slide PDF, lời đọc .txt. MC ảo HeyGen: giai đoạn 2.
- Apps Script PHẦN 29 (cbt_*): file cấu hình `KhongGianSoNoiBo_BanTinChiBo` (BT_CauHinh, BT_ChiBo, BT_ThanhVien, BT_Giong, BT_DuAn, BT_NhatKy), thư mục theo chi bộ/bản tin; quyền Soạn/Xem theo chi bộ; lưu có kiểm tra phiên bản. Menu: *Cài đặt / cập nhật Bản tin Chi bộ (I025)*, *Bản tin Chi bộ: tìm mã giọng Vbee*.
- Thuộc tính tập lệnh mới: `VBEE_APP_ID`, `VBEE_TOKEN` (không ghi vào sheet, GitHub hay tin nhắn).

## v2.20.7 · 25/12/2026 – Thiệp video có âm thanh trên iPhone · Thẻ ATM máy thu chỉ còn giao thẻ
- Thiệp video (I013): mở khóa âm thanh ngay khi bấm tạo (iPhone chỉ cho phát/ghi âm khi AudioContext được mở trong thao tác bấm); bộ dựng WebCodecs thêm cấu hình AAC (AudioSpecificConfig) khi Safari không trả, ghi AAC dạng thô; nếu bộ mã hóa âm thanh không ra dữ liệu thì tự chuyển sang ghi hình trực tiếp; cách ghi hình trực tiếp dùng AudioContext đã mở khóa.
- Thẻ ATM máy thu: phần quản lý đã chuyển sang Không Gian Số máy tính nội bộ. I006 đổi tên "Giao thẻ ATM máy thu": chỉ còn Điện toán giao thẻ từ chi nhánh đến các phòng (có email) và Nhật ký giao thẻ (chỉ xem). Ẩn sổ thẻ, trả thẻ, tra cứu đã hủy; I007 Báo cáo đóng.
- Email bàn giao thẻ: bảng thêm 2 cột Cán bộ giao (User AD), Mã giao; hướng dẫn bôi đen các dòng, Ctrl+C rồi Ctrl+V một lần vào ô dán ở Không Gian Số máy tính nội bộ → Thẻ ATM máy thu → Nhập thẻ vào sổ. Cảnh báo trùng chỉ so với thẻ giao trong 30 ngày; tắt email nhắc hủy.
- Apps Script v2.20.7: ta_return, ta_undo, ta_phieu_email, ta_cancel, ta_lap_lo, ta_rut_lo trả "đã chuyển sang KGS nội bộ"; ta_add chỉ nhận bàn giao từ chi nhánh; ta_load view 'giao'.

## v2.20.6 · 23/12/2026 – Ghép mã SPM: chọn ngày dữ liệu, cột chênh lệch; đổi tên hiển thị SMP → SPM
- Tab Kiểm thử dữ liệu, bước 2: ô "Ngày dữ liệu SPM" chọn đúng ngày đã nạp (VD 30/09/2026 – ngày chốt của bảng KPI Excel) để tự ghép mã theo số liệu chính xác; mặc định ngày mới nhất.
- Cột giá trị thêm "TH ngày − năm trước" và "TH ngày − tháng trước" cho các chỉ tiêu tăng trưởng (delta).
- Đổi chữ hiển thị "SMP" thành "SPM" (tên đúng của chương trình quản lý số liệu). Tham số SMP_LOAI_TG / SMP_LOAI_TV giữ nguyên tên.
- Apps Script v2.20.6: kpi_th nhận tham số ngày và trả danh sách ngày đã nạp.

## v2.20.5 · 22/12/2026 – Nạp dữ liệu: nhận đúng số phần khi file bị trình duyệt đổi tên
- File tải trùng tên bị trình duyệt thêm hậu tố " (6)" ("ChiTietTG_1 (6).xlsx") trước đây bị đọc thành phần 6, báo nhầm "thiếu phần / trùng phần". Nay bỏ hậu tố này trước khi đọc số phần; nhận thêm dạng "phần 2", "part2".

## v2.20.4 · 21/12/2026 – Kiểm kê: danh sách "Chưa thấy bì" hiện mã nhóm TSBĐ và ID core
- Mỗi bì chưa thấy hiện dòng đậm "Nhóm <mã TSBĐ trong core> · ID core <ID TSBĐ core>" (bì nhiều TSBĐ liệt kê đủ ID), dòng dưới giữ loại, số TSBĐ, chủ sở hữu, QHKH. Ô tìm kiếm tìm được theo mã nhóm và ID core.
- Apps Script v2.20.4: gói danh sách bì thêm trường "mã nhóm/ID core"; menu "Kiểm kê: cập nhật danh sách bì (thêm mã nhóm, ID core)" viết lại gói của đợt đang chạy từ sheet KK_DL_<tủ>, không đụng kết quả quét và trạng thái chốt.

## Apps Script v2.20.3 · 17/12/2026 – Sửa KPI_DonVi, bản đọc được kế hoạch cán bộ
- KPI_DonVi: không còn ghi trùng khi nạp tiền gửi và tiền vay cùng lúc (mã phòng lưu dạng chữ, bỏ số 0 đầu; tự gộp dòng trùng cũ); ghép phòng SMP với PhongBan theo tên đầy đủ hoặc viết tắt ("Phòng Dịch vụ khách hàng" = "Phòng DVKH", "Phòng Tổ chức - Tổng hợp" = "Phòng TCTH", "Phòng Hỗ trợ tín dụng" = "Phòng HTTD").
- KPI_Nam: thẻ điểm theo vị trí ghi "Theo vị trí" ở cột Tổng trọng số. Thêm sheet KPI_<năm>_KeHoachCB: kế hoạch và vị trí từng cán bộ.

## v2.20.2 · 17/12/2026 – Ghép cán bộ khi nạp kế hoạch KPI cán bộ · Sửa phân quyền I023/I024 (Apps Script v2.20.1)
- Tab "Kiểm thử dữ liệu" bước 1: sau khi ghép đúng họ tên, hệ thống ghép thêm theo tên bỏ chữ lót "Thị/Văn" (chỉ khi có đúng 1 người phù hợp, đánh dấu "Gần đúng – kiểm tra lại"); bảng **Ghép tay** cho cán bộ trong file chưa ghép được: chọn tài khoản trong sheet CanBo hoặc "bỏ qua" (chưa có tài khoản).
- Apps Script v2.20.1: phòng soạn KPI khớp theo tên đầy đủ, tên viết tắt hoặc mã phòng ("Phòng Tổ chức Tổng hợp" = "Phòng TCTH" = "76202"); PHONG_SOAN mặc định "Phòng TCTH"; tham số KPI_CauHinh có hiệu lực sau tối đa 5 phút, "Làm mới bộ nhớ đệm" xóa luôn phần này.

## v2.20.0 · 16/12/2026 – Thẻ điểm KPI cán bộ 2026 theo vị trí · Kiểm thử dữ liệu KPI
- Thẻ điểm "theo vị trí": tạo năm mới từ file KPI cán bộ theo vị trí (dòng "Trọng số" và "% HT tối đa" của từng vị trí) – 32 chỉ tiêu, 36 vị trí; mỗi vị trí có trọng số và %HT tối đa riêng; kiểm tra từng vị trí đủ 100 điểm. Tab Vị trí xem/sửa Trọng số hoặc %HT tối đa.
- Bộ máy chấm điểm cán bộ (KPI.tinhCanBo) theo đúng cách tính bảng KPI 2026: min(max(TH/KH,0), %HT tối đa vị trí) × trọng số; cộng/trừ; điểm chốt ≤ max(100, điểm chi nhánh × 1,1). Đối chiếu bảng KPI 2026 (104 cán bộ): khớp 104/104 tổng điểm và điểm chốt.
- Tab "Kiểm thử dữ liệu": (1) nạp bảng KPI Excel đã chấm (Chỉ tiêu, Thực hiện, Điểm) – hệ thống chấm lại và so từng cán bộ, từng chỉ tiêu; lưu kế hoạch + vị trí cán bộ (ghép theo họ tên với sheet CanBo) vào thẻ điểm; (2) ghép chỉ tiêu với mã SMP – tự ghép theo số liệu (tỷ lệ khớp, tương quan, hệ số đơn vị) và tên; (3) so thực hiện SMP với Excel, chấm thử điểm từ SMP, kiểm tra chéo tổng cán bộ với số theo phòng, User AD thiếu / lạ; xuất Excel kết quả. Dữ liệu cán bộ chỉ xử lý trên máy.
- Máy chủ: kpi_th (số liệu tổng hợp chỉ tiêu theo cán bộ / phòng mới nhất, chỉ cán bộ tổng hợp / quản trị).

## v2.19.1 · 15/12/2026 – Chuẩn hóa tài khoản mới dùng được trên mọi máy
- Lớp 1: tài khoản mới = Ngày mở TK sau ngày số liệu đã xử lý gần nhất (máy chủ lấy từ DL_NhatKy: đã nạp tiền gửi/tiền vay hoặc đã chuẩn hóa). Tự xử lý nghỉ cuối tuần, lễ, bỏ sót ngày; không phụ thuộc máy.
- Lớp 2: khóa nhóm – mã hóa đầu cuối AES-256-GCM, khóa suy bằng PBKDF2-SHA256 310.000 vòng. Ảnh chụp số tài khoản (mã băm có muối suy từ khóa) và lịch sử CIF mã hóa trên máy rồi lưu ở KhoMaHoa (giữ 10 ngày). Máy chủ chỉ giữ muối + mẫu kiểm tra, từ chối gói chưa mã hóa. Máy mới nhập khóa nhóm 1 lần; Quản trị đặt lại khóa thì xóa kho mã hóa.
- Đối chiếu ảnh chụp ngày trước bắt thêm tài khoản có Ngày mở TK lùi về trước (ghi "mới xuất hiện so với …").
- Gửi 6 loại báo cáo song song 3 luồng, tự thử lại khi máy chủ bận; ngày số liệu tự theo file mới nạp.

## v2.19.0 · 15/12/2026 – Điều hành 360°: Thiết lập KPI (I023) · Nạp dữ liệu hằng ngày (I024)
- Thiết lập KPI: thẻ điểm theo năm, tham số động – thêm/bớt chỉ tiêu, nhóm, trọng số, %HT tối đa, 6 kiểu tính (TH/KH, delta BQ, dải TLNX, tổ hợp, điều kiện tối thiểu, điểm trừ), nguồn số liệu (mã chỉ tiêu hệ thống, file chi tiết, nhập tay, công thức); trọng số động theo nhóm; 5 loại cơ chế ghi nhận/hoán đổi; kế hoạch năm/quý; phân bổ xuống 10 đơn vị và cán bộ; trọng số theo vị trí (nạp từ thẻ điểm cán bộ năm trước); mô phỏng điểm; kiểm thử 27 ví dụ văn bản 968. Mẫu sẵn thẻ điểm 2027 theo 968/HĐQT-NHCT-TC3.
- Trợ lý AI: đọc văn bản giao KPI (PDF, kể cả bản scan – gửi ảnh trang) dựng bản nháp; rà soát nhất quán thẻ điểm. Gửi duyệt → Giám đốc duyệt / trả lại; lưu kiểm phiên bản tránh ghi đè.
- Nạp dữ liệu hằng ngày: kéo thả nhiều file, tự nhận 6 loại báo cáo theo dòng tiêu đề, kiểm tra đủ phần (30.000 dòng/phần), cùng ngày, trùng tài khoản. File đọc trong Web Worker trên máy; máy chủ chỉ nhận số tổng hợp (không CIF, số TK, tên KH) và từ chối dữ liệu có cột thông tin khách hàng.
- Chuẩn hóa tài khoản mới: so với ảnh chụp ngày trước lưu trên máy (IndexedDB, mã hóa một chiều có muối riêng), tra CIF trên toàn bộ TK cũ tiền gửi + tiền vay và lịch sử CIF để đề xuất phòng + User AD; nhiều cán bộ → chọn số dư lớn nhất, tô vàng, liệt kê ở Lý do; KH mới → giữ người mở TK. Xuất file đúng mẫu SMP (lib/mau_smp_dcdln.xlsx, đổi mẫu được).
- Máy chủ: PHẦN 27, menu "Cài đặt / cập nhật Điều hành 360° (I023, I024)" tạo thư mục KhongGianSoNoiBo_DieuHanh360 (KhongGianSoNoiBo_KPI, KhongGianSoNoiBo_DuLieuNgay, KPI_The, DuLieuNgay).

## v2.18.0 · 14/12/2026 – Thẻ ATM, Ủy quyền, Chi phí, Bản tin đọc từ Firestore (đợt cuối)
- sn/cb_<ID>_<ta|uq|cp|bt> = {ngay, v}: sổ thẻ / thẻ đã hủy / báo cáo thẻ; giấy ủy quyền đang theo dõi / đã thay thế; nhật ký + báo cáo chi phí tháng này; bản tin sáng (danh sách + mới nhất). Đúng như kết quả API, mỗi cán bộ chỉ đọc phần của mình.
- Chặn chung trong api(): màn hình đọc lấy Firestore (đúng ngày), tháng khác/PDF/AI/tải file → Apps Script. Ghi (nhập, trả, hủy thẻ, lập/rút lô; nhập, thay, từ chối giấy ủy quyền; nhập, hủy chi phí) → Apps Script rồi gọi ngầm sn_sync.
- Hâm nóng 10 phút (sổ thẻ còn nhập qua Google Form), chỉ ghi bản đổi (sheet ẩn FS_SnHash ở file phân quyền).
- Công tắc FS_THE_ATM, FS_UY_QUYEN, FS_CHI_PHI, FS_BAN_TIN; menu "Đưa thẻ ATM, ủy quyền, chi phí, bản tin lên Firestore". firestore.rules v2.18.0 (sn). tocdo.html đo thêm 4 ứng dụng.

## v2.17.0 · 14/12/2026 – Đặt xe, Điều phối, Chuyến xe đọc từ Firestore
- dxc/chung (mọi cán bộ): trạng thái xe, lịch xe 32 ngày (không tên/ID người đặt – mã ẩn danh để tô "lịch của anh"), chuyến hiệu lực rút gọn. dxu/cb_<ID>: dx_load (chuyến của tôi), dx_dp_load + lịch 7 ngày có tên (điều phối/theo dõi), dx_tx_load (tài xế).
- Kiểm tra còn xe khi đặt (dx_kiemtra) tính ngay trên máy theo đúng quy tắc máy chủ (400 trường hợp thử khớp 100%); gửi đặt xe máy chủ vẫn kiểm tra lại.
- Ghi vẫn qua Apps Script; ghi xong gọi ngầm dx_fs_sync. Xe gửi vị trí → bản đồ điều phối cập nhật tối đa 1 lần/phút. Hâm nóng 10 phút. Sheet ẩn DX_FsHash.
- Công tắc FS_DAT_XE; menu "Đưa đặt xe lên Firestore (bật FS_DAT_XE)". firestore.rules v2.17.0 (dxc, dxu). tocdo.html đo thêm Đặt xe.

## v2.16.0 · 11/12/2026 – Giao việc, Điều hành giao việc đọc từ Firestore
- Apps Script lập sẵn ảnh chụp đúng như kết quả API cho từng cán bộ: gvu/cb_<ID> (danh sách gv_load, việc hôm nay gv_homnay, dashboard mặc định gv_dash) và gvd/cb_<ID>_<MÃ> (chi tiết gv_get; trừ việc mật). Máy mở màn hình đọc thẳng Firestore.
- Ghi (giao, nhận, tiến độ, báo cáo, duyệt, trao đổi, đính kèm…) vẫn qua Apps Script như cũ; ghi xong máy gọi ngầm gv_fs_sync lập lại ảnh chụp của người liên quan (người khác thấy cập nhật tức thì). Trong lúc chờ đồng bộ máy đọc Apps Script.
- Hâm nóng 10 phút: việc vừa đổi; đầu giờ: mọi danh sách; đầu ngày hoặc khi sửa phân quyền: toàn bộ. Sheet ẩn GV_FsHash (file giao việc) ghi dấu để chỉ ghi bản đổi.
- Công tắc HeThong FS_GIAO_VIEC; menu "Đưa giao việc lên Firestore (bật FS_GIAO_VIEC)". firestore.rules v2.16.0 (gvu, gvd). tocdo.html đo thêm Giao việc.

## v2.15.2 · 11/12/2026 – Quét mã vạch Android dự phòng
- Android: chỉ dùng bộ đọc của máy (BarcodeDetector) khi máy báo đọc được Code 39; máy không có → dùng zxing-cpp như iPhone.
- Máy có bộ đọc nhưng 2 giây không đọc được tem → zxing-cpp đọc kèm (nhịp 150 ms). Nút "Chụp tem" có trên mọi máy.
- Chỉ đổi giao diện (GitHub); Apps Script giữ v2.15.1.

## v2.15.1 · 11/12/2026 – Sửa quét mã vạch trên iPhone · sửa số tổng biên bản kiểm kê
- Tem bì hồ sơ là mã Code 39 (không phải Code 128). iPhone/iPad (Safari chưa có BarcodeDetector) chuyển sang zxing-cpp WebAssembly (lib/zxing-wasm): cắt dải khung quét ở độ phân giải gốc 1920×1080, phóng 2.000–2.800 px, luân phiên 2 cách nhị phân hoá; phóng camera 2× nếu máy hỗ trợ (iPhone Pro không lấy nét gần). Nút "Chụp tem": chụp bằng camera gốc rồi đọc ảnh. Android giữ nguyên.
- Biên bản kiểm kê: dòng Total / Grand Total ghi số tính sẵn (trước dùng SUBTOTAL(9,…) – Google Sheet tiếng Việt dùng dấu ; nên báo #ERROR!/#N/A).

## v2.15.0 · 11/12/2026 – Đăng nhập nhanh · PDF sổ công tác lập trên máy
- Đăng nhập nhanh: Apps Script lập sẵn phiên trong ngày ss/cb_<ID> trên Firestore (đầu ngày, hoặc khi sửa CanBo/VaiTro/UngDung/PhongBan/phân công kiểm kê). Máy đã đăng nhập Firebase mở app là vào thẳng trang chủ, không chờ Apps Script. Cán bộ bị khóa: phiên bị xóa ngay ở lần hâm nóng kế tiếp.
- Công tắc HeThong FS_DANG_NHAP (1 = bật, 0 = quay lại nhập ID mỗi ngày như cũ). Lượt truy cập vẫn đếm (gọi nền 'dem').
- Màn hình lãnh đạo phòng: "Báo cáo sổ công tác" và "Bảng chấm công công tác phí" lập PDF ngay trên điện thoại (pdfmake, lib/pdfmake*.js), lỗi thì tự chuyển về máy chủ.
- firestore.rules v2.15.0 (thêm ss).

## v2.14.0 · 10/12/2026 – Kiểm kê bì hồ sơ TSBĐ (I022)
- Code.gs PHẦN 22: file KhongGianSoNoiBo_KiemKe (KK_CauHinh, KK_Tu, KK_PhanCong, KK_LoaiTSBD, KK_DL_<tủ>); API kk_moi/kk_nap_tu/kk_xong (nạp), kk_chot, kk_tt, kk_info, kk_bc (biên bản xlsx + pdf từng tủ / tổng hợp). Menu *Cài đặt / cập nhật Kiểm kê bì hồ sơ (I022)*, *Lập / cập nhật danh sách phân công kiểm kê*. Vé Firebase kèm quyền kk.
- index.html: màn hình Kiểm kê (nhóm Tài sản bảo đảm): nạp BUS045 (xóa CIF trên máy), tiến độ trực tiếp, quét camera (BarcodeDetector / ZXing), nhập tay có gợi ý, chốt tủ, xuất biên bản.
- lib/xlsx.full.min.js (SheetJS CE, Apache-2.0), lib/zxing.min.js (ZXing, Apache-2.0).
- firestore.rules v2.14.0 (kk, kkds, kkq).

## v2.13.0 · 10/12/2026 – Sổ công tác trên Firestore (đợt 1 phương án B)
- Code.gs PHẦN 21: sct/<ID>_<tháng>, cong/sct_cfg; vé Firebase kèm quyền sổ công tác; đối soát Firestore → Sheet (sct_fs_sync, quét 10 phút, trước PDF/báo cáo/gửi ca); đường cũ ghi song song; menu *Đưa sổ công tác lên Firestore*, *Đồng bộ sổ công tác ngay*. Công tắc FS_SCT.
- index.html: Sổ công tác / Quản lý sổ công tác đọc-ghi thẳng Firestore, cập nhật tức thì; lỗi → đường Apps Script.
- firestore.rules v2.13.0 (thêm sct). tocdo.html đo thêm sổ công tác.

## v2.12.0 · 10/12/2026 – Firestore giai đoạn 1
- Code.gs PHẦN 20: công tắc FS_BAT / FS_THONG_BAO / FS_NGHI_PHEP (sheet HeThong); lịch nghỉ → `cong/np`; tín hiệu thông báo → `tbv/cb_<ID>` (ghi lô); phiên đăng nhập trả `fs`. Menu *Cài đặt Firestore (giai đoạn 1)*.
- index.html: đăng nhập Firebase chạy ngầm (1 lần/máy, tự gia hạn), lưu đệm trên máy; thông báo và lịch nghỉ nhận tức thì; bỏ hỏi máy chủ mỗi 60 giây khi Firestore chạy (giữ 10 phút/lần để an toàn); lỗi thì tự quay về cách cũ.
- `firestore.rules`: quy tắc bảo mật giai đoạn 1 (máy chỉ đọc). `tocdo.html`: trang đo tốc độ Apps Script và Firestore.

## v2.11.0 · 10/12/2026 – Kết nối Firestore (bước thử)
- Code.gs: PHẦN 19 (vé Firebase `fb_token`, Firestore REST, menu *Kiểm tra kết nối Firestore*). Cần Script Property `FIREBASE_SA`.
- `fbtest.html`: trang kiểm tra kết nối trên điện thoại (tạm thời, xóa sau khi chuyển đổi xong).

## v2.10.1 · 10/12/2026
- Kết nối và tự thử lại máy chủ chạy ngầm, bỏ thông báo "Đang kết nối máy chủ…" trên màn hình.

## v2.10.0 · 09/12/2026 – Tăng tốc, Lịch nghỉ điện toán (I021), khối Việc hôm nay
**Máy chủ (Code.gs):** dán đè, chạy menu *Cài đặt tăng tốc* rồi *Cài đặt / cập nhật Lịch nghỉ điện toán (I021)*, Triển khai → Phiên bản mới.
- Bộ nhớ đệm 6 giờ + trình kích hoạt `hamNong` làm mới mỗi 10 phút (6h–20h, chỉnh ở sheet HeThong) → đăng nhập và mở màn hình không phải mở lại các file cấu hình.
- Đăng nhập: ghi "Đăng nhập gần nhất" theo lô, bộ đếm không khóa; NhatKy giữ 5.000 dòng, dòng cũ chuyển sang file KhongGianSoNoiBo_NhatKy_LuuTru lúc 21 giờ.
- Chống ghi trùng khi máy gửi lại (`_rid`); menu *Xem tốc độ phản hồi (6 giờ gần nhất)*.
- Nền tảng dữ liệu lớn cho Kiểm kê: `dsSnapshot_` (ảnh chụp có phiên bản, đệm chia mảnh), `dsAppendBatch_` (ghi lô chống trùng).
**Trang (index.html):** tự thử lại khi mạng chập chờn/máy chủ quá tải, báo "đang kết nối" khi chờ lâu; đánh thức máy chủ ngay ở màn hình đăng nhập; cấu hình ít đổi dùng ngay bản trên máy; `TTGStore`/`TTGData`/`TTGOutbox` (IndexedDB + hàng đợi gửi lô) cho Kiểm kê.
- Thông báo đỏ dưới nút Đăng xuất khi cán bộ điện toán nghỉ (chớp 10 lần rồi giữ nguyên; tự cập nhật ≤ 1 phút).
- Màn hình *Lịch nghỉ điện toán* (nhóm Hệ thống).
- Khối *Việc hôm nay* chuyển lên trang chủ, ngay dưới thẻ Bản tin sáng, nền riêng.

## Cấu trúc thư mục

```
index.html              Trang chính (toàn bộ giao diện và chương trình; font, logo nhúng sẵn)
manifest.webmanifest    Khai báo để cài lên màn hình chính điện thoại
sw.js                   Service worker: mở nhanh, dùng được khi mạng yếu; nhận thông báo đẩy
lib/qrcode.js           Thư viện tạo mã QR (qrcode-generator 1.4.4, MIT)
lib/jsQR.js             Thư viện đọc mã QR từ ảnh (jsQR 1.4.0, Apache-2.0)
lib/leaflet/            Thư viện bản đồ (Leaflet 1.9.4, BSD-2) – chỉ tải khi mở màn hình ATM; nền bản đồ OpenStreetMap. Giao diện và chương trình của màn hình ATM nằm trong index.html (3 khối amTplBody, amTplCss, amTplJs)
lib/mp4-muxer.js        Thư viện đóng gói video MP4 (mp4-muxer 5.2.2, MIT) – chỉ tải khi tạo thiệp video
lib/tesseract/          Thư viện đọc chữ trên ảnh thẻ (Tesseract.js 5.1.1, Apache-2.0) – chỉ tải khi bấm chụp thẻ
icons/                  Biểu tượng ứng dụng
apps-script/Code.gs     Máy chủ phân quyền (gắn với Google Sheet) + trợ lý AI giai đoạn 2
apps-script/appsscript.json  Manifest khai báo quyền tối thiểu (Drive chỉ đọc)
```

Không cần cài đặt hay build. Chỉ cần đưa nguyên thư mục lên GitHub.

## Đưa lên GitHub Pages

1. Tạo repository mới (ví dụ `ttg-inside`), tải toàn bộ nội dung thư mục này lên nhánh `main`.
2. Vào **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main` / `(root)` → Save.
3. Sau 1–2 phút, trang chạy tại `https://<tài-khoản>.github.io/ttg-inside/`.
4. Gửi link cho cán bộ; hướng dẫn **Thêm vào màn hình chính** để mở như ứng dụng.

Trang đặt `noindex` để Google không đưa vào kết quả tìm kiếm. Link vẫn công khai với ai có link.

## Cấu hình (sửa trong `index.html`, phần đầu thẻ `<script>` cuối file)

| Hằng số | Ý nghĩa |
|---|---|
| `SUITE` | Tên bộ công cụ (tiếng Việt / tiếng Anh) |
| `TOOLKIT` | Danh mục nhóm và tiện ích; mỗi tiện ích có `app` = mã ứng dụng trong Sheet (I001, I002…) |
| `WIFI_LIST` | Mạng WiFi khách của từng điểm giao dịch: `ssid`, `sec`, `hidden`. **Không ghi mật khẩu.** |
| `WIFI_LIST_IS_SAMPLE` | `true` khi còn dữ liệu mẫu (trang hiện cảnh báo vàng). Đặt `false` sau khi nhập tên mạng thật. |
| `API_URL` | **Bắt buộc.** URL Web App Apps Script của file Sheet phân quyền. Để trống thì không ai đăng nhập được. |
| `APP_VERSION` | Số phiên bản hiển thị ở tiện ích Tạo QR theo yêu cầu |

Giá trị `sec`: `WPA2`, `WPA2/WPA3`, `WPA3`, `WPA` (không rõ phiên bản), `WEP`, `nopass` (mạng mở).

Ví dụ:

```js
const WIFI_LIST_IS_SAMPLE=false;
const WIFI_LIST={
  'Trụ sở Chi nhánh':[{ssid:'Ten_Mang_That',sec:'WPA2'}],
  'PGD Cái Bè':[{ssid:'Ten_Mang_That',sec:'WPA2/WPA3'}],
  ...
};
```

## Phân quyền (Google Sheet + Apps Script)

1. Tải file `KhongGianSoNoiBo_PhanQuyen.xlsx` lên thư mục `KhongGianSoNoiBo` trên Drive, mở bằng Google Trang tính
   (Tệp → Lưu dưới dạng Google Trang tính nếu Drive chưa tự chuyển).
2. Trong file Sheet: Tiện ích mở rộng → Apps Script → dán `apps-script/Code.gs` → Lưu → chạy hàm `caiDatBanDau`, cấp quyền.
3. Triển khai → Triển khai mới → Ứng dụng web; Thực thi với tư cách: **Tôi**; Người có quyền truy cập: **Bất kỳ ai**.
4. Copy URL `.../exec`, dán vào `API_URL` trong `index.html`, tăng `VERSION` trong `sw.js`, commit lên GitHub.
5. Cấp ID cho cán bộ theo sheet `HuongDan` trong file.
6. (v1.2.0) Menu **Không Gian Số → Cài đặt Phòng/Ban**: tạo sheet `PhongBan` (Mã phòng/ban, Tên, Loại, Đang dùng) và danh sách chọn cho cột Phòng/Ban ở `CanBo`. Máy chủ trả thêm `maPhongBan`, `loaiPhongBan` cho ứng dụng phân quyền theo phòng.

Cách hoạt động:
- Cán bộ nhập ID 5 số (che như mật khẩu, bấm biểu tượng con mắt để hiện). Đăng nhập có hiệu lực đến hết ngày.
- Trang chủ chỉ hiện tiện ích được cấp quyền; mở thẳng đường dẫn tiện ích chưa được cấp sẽ bị chặn.
- Khóa cán bộ hoặc bỏ quyền trong Sheet có hiệu lực ở lần mở kế tiếp (tối đa khoảng 2 phút).
- Sai 5 lần trên một máy → khóa máy 15 phút; toàn hệ thống sai quá 30 lần/10 phút → tạm ngưng đăng nhập 15 phút và email báo quản trị.
- Lượt truy cập (hôm nay / tổng) hiện nhỏ ở cuối trang; quản trị xem thêm qua menu **Không Gian Số → Thống kê truy cập**.
- Lưu ý: tiện ích chạy hoàn toàn trên máy (như tạo QR) chỉ được ẩn với người không có quyền. Tiện ích có dữ liệu nội bộ phải lấy dữ liệu qua Apps Script, kiểm tra phiên đăng nhập ở mỗi lần gọi.

## Quản lý chi phí (I003) và Báo cáo chi phí (I004) – từ v1.3.0 / v1.4.0

1. Dán `apps-script/Code.gs` v1.3.0 vào Apps Script của file phân quyền → Lưu.
2. Trong file phân quyền: menu **Không Gian Số → Cài đặt / cập nhật Quản lý chi phí (I003, I004)** (chạy lại an toàn, tự nâng cấp file cũ). Script tạo file `KhongGianSoNoiBo_ChiPhi`
   (ở thư mục gốc Drive – kéo vào thư mục KhongGianSoNoiBo), đăng ký I003 (tick: Giám đốc, Phó Giám đốc, Quản trị hệ thống, Trưởng phòng, Phó phòng, Kế toán chi tiêu) và I004 (tick: Giám đốc, Phó Giám đốc, Quản trị hệ thống, Trưởng phòng, Kế toán chi tiêu).
3. Triển khai → Quản lý triển khai → Phiên bản mới (URL giữ nguyên). Tải `index.html` + `sw.js` mới lên GitHub.
4. Cấu hình trong file chi phí (không cần sửa code): `CP_NguoiDuyet` (người duyệt, hạn mức; để trống = không giới hạn), `CP_PhuTrach` (phòng → người duyệt),
   `CP_NhomChiPhi`, `CP_KeHoach` (kế hoạch năm theo phòng/nhóm, để trống nếu chưa có), `CP_CauHinh` (vai trò nhập / xem toàn bộ / được hủy / xem báo cáo phòng mình, phòng kế toán = Phòng DVKH, số ngày đầu tháng nhập cho tháng trước, ngưỡng cảnh báo).
6. Nhận xét AI (I004): thêm thuộc tính tập lệnh `ANTHROPIC_API_KEY`; tùy chọn `MODEL_BAO_CAO` (mặc định claude-sonnet-5-5). Chỉ gửi số liệu tổng hợp, không gửi ID/tên cán bộ; kết quả cùng số liệu được dùng lại trong 30 phút.
5. Đổi tên cán bộ hoặc phòng ở file phân quyền xong: menu **Đồng bộ danh mục sang file chi phí**.

Quy tắc: vượt hạn mức không cho lưu; người nhập tự hủy trong ngày (ghi lý do), sau đó Giám đốc/Quản trị hủy; không sửa số tiền (hủy và nhập lại);
khoản đã nhập luôn tính cho người duyệt tại thời điểm nhập (phân công lại không làm lệch hạn mức).

## Bản tin sáng (I005) – từ v1.5.0

Luồng dữ liệu: tác vụ định kỳ của Claude (06:19 hằng ngày) nghiên cứu, soạn bản tin, lưu file `BanTin_YYYY-MM-DD.json`
vào thư mục Drive `KhongGianSoNoiBo/BanTin`, tự xóa file quá 30 ngày → Apps Script đọc thư mục (chỉ đọc) → trang hiển thị.

1. Apps Script: dán `apps-script/Code.gs` v1.5.0 → Lưu.
2. Cài đặt dự án (bánh răng) → tick **Hiển thị tệp kê khai "appsscript.json"** → mở `appsscript.json`, dán nội dung `apps-script/appsscript.json` → Lưu.
3. Trong file phân quyền: menu **Không Gian Số → Cài đặt Bản tin sáng (I005)** → cấp quyền (Google hỏi thêm quyền *xem tệp trên Drive*).
   Script đăng ký I005, tick quyền cho Giám đốc, Phó Giám đốc, Quản trị hệ thống, Trưởng phòng, Phó phòng; đặt `BT_FOLDER_ID`.
4. Triển khai → Quản lý triển khai → Phiên bản mới. Tải `index.html` + `sw.js` mới lên GitHub.

Người xem: theo cột I005 ở sheet CanBo (bỏ tick để thu hồi). Trang chủ hiện thẻ 3 điểm nhấn; bấm vào xem toàn bộ, chọn ngày trong 30 ngày.
Bản tin mới được đọc lại sau tối đa 10 phút (bộ nhớ đệm). Lưu ý điều hành là gợi ý từ tin công khai, cần đối chiếu văn bản gốc.

## Thẻ ATM bị máy thu (I006) và Báo cáo (I007) – từ v1.6.0

Dữ liệu dùng tiếp 3 sổ trong thư mục SoBanGiaoThe (Phòng DVKH, PGD An Hữu, PGD Ấp Bắc); cột A–I giữ như sổ cũ, cột J–S do ứng dụng ghi.

1. Apps Script: dán `apps-script/Code.gs` v1.6.0 và `apps-script/appsscript.json` (thêm quyền `script.scriptapp` để cài lịch email nhắc hủy) → Lưu.
2. Trong file phân quyền: menu **Không Gian Số → Cài đặt / cập nhật Thẻ ATM máy thu (I006, I007)** → cấp quyền.
   Script tạo file cấu hình `KhongGianSoNoiBo_TheATM` (kéo vào thư mục KhongGianSoNoiBo), chuẩn bị 3 sổ, đăng ký I006/I007, cài lịch email nhắc hủy.
3. Mở file cấu hình, điền **Email nhận** (và CC) cho từng phòng ở sheet `TA_NoiNhan` (chỉ @vietinbank.vn); điền danh sách ATM ở `TA_ATM` nếu muốn in địa điểm ATM trên phiếu.
4. Tắt nhận câu trả lời ở các Google Form sổ thẻ cũ (Form → Câu trả lời → Chấp nhận câu trả lời: tắt).
5. Triển khai → Quản lý triển khai → Phiên bản mới. Tải toàn bộ thư mục (gồm `lib/tesseract/`) lên GitHub.

Tham số đổi trên sheet `TA_CauHinh`, không sửa code: số ngày hủy (mặc định 90), thứ và giờ gửi email nhắc hủy, mốc nhóm tuổi tồn, số chữ số đầu thẻ (6 theo BM09 / 4), tên miền email, vai trò nhập/trả/hủy/xem tất cả, hoàn tác trong ngày, địa danh và mã biểu mẫu in trên phiếu.
Danh mục ngân hàng và đầu số BIN ở `TA_NganHang` (BIN nội địa 9704xx theo danh sách mã BIN của NHNN).

Quy tắc: Quản trị hệ thống, Điện toán nhập thẻ (không trả); Trưởng/Phó phòng, GDV, Cán bộ DVKH của phòng nhận thẻ trả thẻ sổ phòng mình; người trả hoàn tác trong ngày;
thẻ giữ từ 90 ngày vào danh sách cần hủy và email nhắc; Trưởng/Phó phòng nhận thẻ thực hiện hủy sau khi rà soát (ghi số biên bản); thẻ đã hủy ẩn khỏi sổ, tra cứu lại được.

### Từ v1.7.0 – 6 sổ, phân quyền theo sổ

Sổ: Phòng DVKH, PGD An Hữu, PGD Ấp Bắc, PGD Cái Bè, PGD Long Định, PGD Hưng Long. Sổ mới có thêm cột T "Nguồn thẻ".
Phân quyền từng sổ ở `TA_NoiNhan` cột I–L: **Nhận bàn giao từ chi nhánh** (ô tích), **Vai trò nhập tại phòng**, **Vai trò trả thẻ**, **ID PGĐ phụ trách**.

| Việc | Ai làm |
|---|---|
| Nhập bàn giao (có email) | `VAI_TRO_NHAP` (QT, Điện toán) vào các sổ có tích "Nhận bàn giao" |
| Nhập tại phòng (không email) | Vai trò ở cột J, chỉ sổ của phòng mình |
| Trả thẻ | Vai trò ở cột K (trống thì dùng `VAI_TRO_TRA`), chỉ sổ phòng mình |
| Hủy thẻ | `VAI_TRO_HUY` (Phó phòng), chỉ sổ phòng mình |
| Báo cáo | `VAI_TRO_XEM_TAT_CA`: tất cả sổ; `VAI_TRO_BAO_CAO`: sổ phòng mình; `VAI_TRO_PGD`: các sổ có ID mình ở cột L |

### Từ v1.8.0 – Lô chờ hủy

Quy trình hủy 2 bước tại Báo cáo thẻ ATM máy thu (I007):
1. **Lập lô chờ hủy** (`VAI_TRO_CHO_HUY`, mặc định Trưởng phòng, Phó phòng): chọn thẻ quá hạn → "Chuyển sang chờ hủy". Mỗi lần chuyển là một lô riêng, mã `LH-<tiền tố>-yyMMdd-NN` (VD: LH-CB-261104-01), không gộp.
2. **Hủy theo lô** (`VAI_TRO_HUY`, Phó phòng): mở lô → ghi số biên bản → hủy toàn bộ thẻ còn "Chờ hủy" trong lô.

Trong thời gian chờ: thẻ vẫn hiện trong sổ I006 (nhãn Chờ hủy), khách đến nhận vẫn trả được và thẻ tự rời lô; có thể "Rút khỏi lô" để thẻ về Đang giữ. Mỗi lô in được danh sách kiểm kê và tải CSV.
Sổ thêm cột U–W (Lô chờ hủy, Cán bộ lập lô, Thời gian lập lô) – ứng dụng tự thêm khi đọc sổ, chạy lại menu cài đặt để định dạng.

Cập nhật từ v1.6.x: dán Code.gs → chạy lại menu **Cài đặt / cập nhật Thẻ ATM máy thu** (tự thêm 3 sổ, cột I–L, tham số vai trò) → Triển khai phiên bản mới → tải `index.html`, `sw.js` lên GitHub.
Đọc ảnh thẻ (v1.6.1): mặc định gửi ảnh qua Apps Script tới Claude (tham số `DOC_THE_BANG` = AI, mô hình `MODEL_DOC_THE`, cần `ANTHROPIC_API_KEY`); đặt `DOC_THE_BANG` = Máy để đọc trên điện thoại.
Ảnh không được lưu ở đâu; ứng dụng chỉ lưu số đầu và 4 số cuối, không lưu số thẻ đầy đủ. Lượt AI tính chung giới hạn `DAILY_LIMIT`/`PER_MINUTE_LIMIT`.

## Cập nhật phiên bản

Mỗi lần sửa `index.html` hoặc thư viện:
1. Mở `sw.js`, tăng `VERSION` (ví dụ `1.0.0` → `1.0.1`).
2. Cập nhật `APP_VERSION` trong `index.html`.
3. Commit lên GitHub. Máy cán bộ nhận bản mới ở lần mở kế tiếp (có mạng).

## Thêm tiện ích mới

1. Trong Sheet: menu **Không Gian Số → Thêm ứng dụng mới** (cấp mã I003, I004…).
1. Thêm một mục vào `TOOLKIT` (id, app = mã vừa cấp, tên, mô tả, biểu tượng).
2. Thêm khối `<section class="view" id="v-<id>" hidden>…</section>` trong `<main>`.
3. Trang chủ, thanh điều hướng và tab cùng nhóm tự cập nhật.

## Giai đoạn 2 – trợ lý AI (tùy chọn)

Thêm thuộc tính tập lệnh `ANTHROPIC_API_KEY` trong Apps Script (cùng script phân quyền). Cán bộ có quyền I002 sẽ dùng được trợ lý AI, không cần sửa `index.html`. Nội dung hướng dẫn trợ lý có ở 2 nơi phải giữ đồng bộ:
`RULES` (index.html) và `SYSTEM_PROMPT` (Code.gs).

## Bảo mật dữ liệu

- Không lưu mật khẩu WiFi trong mã nguồn. Mật khẩu do cán bộ nhập, chỉ dùng trên máy để vẽ mã.
- Ảnh chụp mã chia sẻ WiFi được đọc ngay trên điện thoại, không gửi đi đâu.
- Trang chỉ nhớ phiên đăng nhập trong ngày và điểm giao dịch chọn gần nhất trên từng máy (bộ nhớ trình duyệt).
- File Sheet phân quyền không chia sẻ cho ai; trang chỉ nhận về tên gọi, phòng/ban, vai trò và danh sách ứng dụng của người đang đăng nhập.
- Không nhập thông tin khách hàng, số tài khoản, CCCD vào các mã QR.

## Theo dõi giấy ủy quyền (I008) – từ v1.9.0

- **Phòng áp dụng:** Phòng DVKH và 5 PGD (sheet `UQ_Phong`). Mỗi phòng chỉ thấy giấy của phòng mình.
- **Nhập (Trưởng/Phó phòng):** tích xác nhận đã che thông tin nhạy cảm → chọn file PDF → AI (Claude) kiểm tra theo 15 tiêu chí ở `UQ_TieuChi` (BLDS 2015, Luật Doanh nghiệp 2020 sửa đổi 2025, TT 17/2024) → cán bộ sửa thông tin nếu cần → **Tiếp tục nhập** hoặc **Từ chối nhập**. Kết quả "Cần xem lại/Chưa phù hợp" phải ghi lý do vẫn nhập.
- **Bảng theo dõi:** giấy gần hết hạn nhất ở trên; lọc Sắp hết hạn/Đã hết hạn; "Bảng đầy đủ" xem đủ cột và tải CSV; GDV được xem bảng và file PDF.
- **Đã thay ủy quyền khác:** chỉ Trưởng/Phó phòng; giấy chuyển sang Đã thay thế, tra cứu ở tab Đã thay thế. Khi nhập giấy mới cùng doanh nghiệp, ứng dụng gợi ý chuyển giấy cũ.
- **Email nhắc:** hằng ngày từ 10 ngày trước hạn đến 30 ngày sau hạn, gửi email Trưởng/Phó phòng ở `UQ_Phong`.
- **Lưu trữ:** sổ ở file `KhongGianSoNoiBo_UyQuyen`, file PDF ở thư mục `KhongGianSoNoiBo_UyQuyen_File` theo phòng (không chia sẻ). Không lưu số CCCD; dãy số dài (số tài khoản…) chỉ giữ 4 số cuối.
- **Quyền Drive:** `appsscript.json` đổi `drive.readonly` → `drive` để lưu file PDF; lần chạy đầu Google hỏi cấp lại quyền.

## Sổ công tác (I009) và Quản lý sổ công tác (I010) – từ v2.0.0

- **I009 – mọi cán bộ 10 phòng (trừ Ban Giám đốc):** đăng ký công tác (ngày kết thúc không chọn được ngày trước ngày bắt đầu, hỏi lại khi khác ngày; giờ/phút chọn bằng combo, bước 15 phút; nút Sáng/Chiều/Cả ngày; "Lặp lại" chuyến cũ), báo ngay cho Trưởng/Phó phòng qua email, sổ của tôi theo tháng (từ 10/2026), lịch tháng, số ngày lũy kế công tác phí.
- **I010 – Trưởng/Phó phòng (phòng mình), PGĐ (phòng phụ trách theo `CP_PhuTrach`), Quản trị hệ thống (toàn quyền):** sổ thời gian thực (mới nhất ở trên, tự cập nhật 60 giây), **Từ chối phê duyệt** / khôi phục, lọc theo cán bộ/trạng thái, bảng chấm công tác phí, xuất 2 PDF (Báo cáo sổ công tác và chấm công tác phí; Bảng chấm công công tác phí khổ ngang).
- **Quy tắc (như skill chấm công tác phí):** tính theo ngày bắt đầu, nhiều lượt cùng ngày tính 1; không tính: mục đích tại chi nhánh, nội dung có "chi nhánh"/"trình ký hồ sơ", xe cơ quan, lượt bị từ chối; đủ điều kiện khi **> 10 ngày** → 1.200.000 đ. Chỉ áp dụng vai trò ở `VAI_TRO_CTP` và cán bộ `PHONG_CTP`.
- **Hạn khai báo:** đăng ký trước tối đa 7 ngày, khai bù tối đa 3 ngày; sổ tháng khóa sau hết ngày 1 tháng sau.
- **Email:** gửi ngay; khi hạn mức email trong ngày còn ít hơn `EMAIL_DU_PHONG` (hoặc đặt `CHE_DO_EMAIL` = Theo ca) thì gom gửi 2 ca 11:30 và 17:00. Ngày 1 hằng tháng 18 giờ tự gửi 2 PDF tháng trước cho Trưởng phòng.
- **Dữ liệu cũ:** menu "Nhập dữ liệu sổ công tác từ Google Form (từ 10/2026)" – ghép tên với CanBo, tên không ghép được hiện ở `SCT_BiDanh` để điền ID rồi chạy lại (không nhập trùng).

## Thông báo popup – từ v2.1.0

- **Khi nào có thông báo:** cán bộ đăng ký công tác → người thuộc `VAI_TRO_POPUP` (sheet SCT_CauHinh) và có phòng đó trong phạm vi xem sổ nhận thông báo. Lãnh đạo phòng nhận của phòng mình; vai trò xem tất cả/toàn quyền (Quản trị hệ thống) nhận của mọi phòng. Muốn ngừng nhận: xóa tên vai trò khỏi `VAI_TRO_POPUP`.
- **Chuông (từ v2.1.1):** mọi cán bộ đều có chuông và bật được thông báo trên máy; ai nhận thông báo nào do từng ứng dụng quyết định.
- **Hai dạng:** (1) popup trong ứng dụng khi đang mở – trang hỏi máy chủ mỗi `POPUP_CHU_KY_GIAY` giây; (2) thông báo đẩy ra màn hình điện thoại khi đã đóng ứng dụng – cán bộ bấm chuông → **Bật thông báo trên máy này** (iPhone phải cài TTG Inside ra màn hình chính, iOS 16.4 trở lên).
- **Tham số:** `THONG_BAO_POPUP` (Bật/Tắt), `VAI_TRO_POPUP`, `POPUP_CHU_KY_GIAY`, `GUI_EMAIL_DANG_KY` (Tắt = không gửi email mỗi lượt đăng ký nữa; báo cáo PDF ngày 1 vẫn gửi).
- **Dữ liệu:** sheet `ThongBao` (sổ thông báo, giữ 7 ngày gần nhất trên màn hình) và `ThongBaoMay` (các máy đã bật thông báo) trong file phân quyền. Không sửa tay cột Khóa máy.
- **Bảo mật:** tin đẩy không mang nội dung; điện thoại tự hỏi lại máy chủ để lấy nội dung, nên dịch vụ đẩy của Google/Apple không đọc được. Màn hình khóa chỉ hiện tên cán bộ, phòng, thời gian, mục đích – không hiện nội dung chi tiết. Khóa ký tự sinh, lưu ở Thuộc tính tập lệnh `TB_VAPID_PRIV`, `TB_VAPID_PUB` (không xóa: xóa thì mọi máy phải bật lại thông báo).
- **Thử:** menu **Không Gian Số → Gửi thử thông báo popup cho tôi…**

## Tính lãi tiết kiệm (I011) và ATM, điểm giao dịch (I012) – từ v2.1.0

- Cài đặt: menu **Không Gian Số → Cài đặt / cập nhật Tính lãi, ATM và điểm giao dịch (I011, I012)**. Tạo sheet `TL_CauHinh`, `ATM_CauHinh` trong file phân quyền, đăng ký 2 mã và tick sẵn cho mọi vai trò.
- `TL_CauHinh`: kỳ hạn, lãi suất không kỳ hạn, biên độ và lãi suất vay cầm cố tối thiểu, tỷ lệ vay tối đa, cơ sở ngày. Công thức quy đổi lãi suất theo CV 4277/CV-NHCT3 nằm trong `index.html`.
- **I012 từ v2.2.0** là webapp "Tìm ATM VietinBank" v1.1 chạy trong khung nhúng: bản đồ toàn màn hình, thanh tìm kiếm, tab ATM / Điểm giao dịch, lọc CDM, 24/7, Đang hoạt động, bảng trượt danh sách, thẻ "gần bạn nhất", trang chi tiết có ảnh, chỉ đường, chia sẻ, mã QR, ghim gộp nhiều máy cùng vị trí. Khác bản công khai: dữ liệu lấy qua máy chủ (đăng nhập mới xem được), có nhãn "Nội bộ" cho điểm chưa công khai. Khi mở màn hình này phần đầu trang Không Gian Số tạm ẩn, còn nút Trang chủ.
- `ATM_CauHinh`: `FILE_ID` của file quản lý ATM (sheet `DS_ATM`, `DS_PGD`), `HIEN_KHONG_CONG_KHAI`, `HIEN_MA_MAY`, `CHE_DO_DI_CHUYEN` (two-wheeler/driving/walking), `LINK_CONG_KHAI` (địa chỉ webapp ATM công khai – có thì Chia sẻ và Mã QR dẫn tới trang đó, trống thì dẫn tới Google Maps), `HOTLINE`, `WEBSITE`, `TU_LAM_MOI_PHUT`. Ứng dụng tìm cột theo tên tiêu đề; không hiển thị cột "Ghi chú nội bộ". Dữ liệu đệm 10 phút.
- Ảnh trên Drive phải chia sẻ "Bất kỳ ai có đường liên kết". Vị trí "gần tôi" chỉ tính trên điện thoại, không gửi về máy chủ.

## Thiệp chúc mừng (I013) – từ v2.3.0

- **Cài đặt:** menu **Không Gian Số → Cài đặt / cập nhật Thiệp chúc mừng (I013)**. Tạo sheet `THIEP_CauHinh`, `THIEP_LoiChuc`, `DungThu`; đăng ký I013 và chỉ tick cho vai trò Quản trị hệ thống.
- **Dùng thử theo cán bộ:** sheet `DungThu` (Mã ứng dụng | mã ID hoặc đúng họ tên cán bộ | Ghi chú) cấp quyền riêng cho từng người, ngoài bảng vai trò – dùng cho giai đoạn phát triển của bất kỳ ứng dụng nào. Xóa dòng là thu quyền. Khi triển khai: tick I013 cho các vai trò ở sheet VaiTro.
- **Dữ liệu khách hàng:** thiệp được dựng ngay trên máy cán bộ. Họ tên và ảnh khách KHÔNG gửi về máy chủ, không lưu ở đâu. Nhật ký chỉ ghi số thiệp đã tạo. Gợi ý AI chỉ nhận dịp, xưng hô, tông và ghi chú ngắn của cán bộ.
- **`THIEP_CauHinh`:** `TEN_DON_VI`, `DIP_DANG_MO` (các dịp đã có mẫu), `GOI_Y_AI`, `HAN_MUC_AI_NGAY`, `MODEL_LOI_CHUC`, `DO_DAI_LOI_CHUC`, `SO_THIEP_TOI_DA_LO`, `DO_DAI_VIDEO_GIAY`.
- **`THIEP_LoiChuc`:** kho lời chúc soạn sẵn theo dịp và tông (Chung/Nam/Nữ); viết `{xungHo}` ở chỗ cần gọi Anh/Chị. Bỏ tick "Đang dùng" để ẩn.
- **Mẫu thiệp:** nằm trong `index.html`, mảng `TC_MAU` (mỗi mẫu có bảng màu 3 tông và các hàm vẽ). Nhạc: hàm `tcMusic` tự phối giai điệu Happy Birthday (phạm vi công cộng) thành 3 bản: hộp nhạc, piano, vui tươi – không dùng file nhạc ngoài.
- **Video:** MP4 720×1280, 30 hình/giây, H.264 + AAC (dựng bằng WebCodecs của Chrome/Edge/Safari mới). Máy không có bộ mã hóa chuẩn sẽ có cảnh báo ngay dưới file. Ảnh: PNG 1080×1920.
- **Tạo theo lô:** tải file Excel mẫu trên màn hình, điền Xưng hô / Tên trên thiệp / Tông màu / Lời chúc riêng; kết quả là 1 file zip, mỗi thiệp mang tên người nhận.

### Cập nhật v2.8.1 – Tra cứu hóa đơn (I018)
- Chỉ cập nhật GitHub (`index.html`, `sw.js` VERSION 2.8.1); **không phải** sửa Apps Script.
- **Nhận file ZIP** người bán gửi: tự giải nén trên máy, lấy mọi PDF và XML bên trong (cả thư mục con, zip lồng nhau), tự ghép XML vào đúng hóa đơn. Zip có mật khẩu hoặc máy quá cũ không giải nén được thì báo để cán bộ giải nén trước.
- **Mở trang Thuế bằng trình duyệt riêng:** Android mở Chrome (không có Chrome thì trình duyệt mặc định); iPhone thử Chrome, máy chưa có Chrome thì hiện nút mở bằng Safari (lần sau mở thẳng Safari). Áp dụng cả khi mở TTG Inside trong Zalo.
- **Lưu tạm lô trên điện thoại** (bộ nhớ riêng của trình duyệt, không gửi máy chủ): chuyển sang Chrome tra cứu rồi quay lại, kể cả khi điện thoại đã đóng ứng dụng chạy nền, vẫn mở lại đúng hóa đơn đang làm. Lô tự xóa sau 24 giờ kể từ khi tạo, hoặc khi bấm “Làm lô mới”.

### Cập nhật v2.8.0 – Tra cứu hóa đơn (I018)
- **Cài đặt:** dán Code.gs mới → chạy menu **Cài đặt Tra cứu hóa đơn (I018) + gửi thông báo** (tạo sheet `HD_CauHinh`, đăng ký I018 mở cho tất cả cán bộ, hỏi gửi popup ứng dụng mới) → Triển khai → Phiên bản mới. Trên GitHub tải lên cả thư mục mới **`lib/pdfjs`** (bộ đọc PDF, Apache 2.0) và `sw.js` (VERSION 2.8.0).
- **Tham số `HD_CauHinh`:** `MST_CHI_NHANH` (MST người mua hợp lệ, mặc định 0100111948-101), `LINK_TRA_CUU_HOA_DON`, `LINK_TRA_CUU_MST`, `SO_HOA_DON_TOI_DA` (50).
- **Cách dùng:** chọn nhiều file PDF (và XML nếu có) → ứng dụng tự đọc loại (số đầu ký hiệu), ký hiệu, số, ngày, tổng tiền, MST người bán/người mua, mã tra cứu của nhà cung cấp → mỗi ô chạm là chép, dán vào trang Thuế, gõ captcha, chụp màn hình → chọn ảnh, cắt gọn → xuất zip. Máy tính: chụp màn hình rồi Ctrl+V khi đang xem hóa đơn.
- **Kiểm tra tự động:** MST người mua khác Chi nhánh, tổng tiền hoặc MST người bán trên PDF khác XML, hóa đơn trùng trong lô, PDF không có lớp chữ (cho sửa tay).
- **Zip:** mỗi hóa đơn 1 thư mục `<ký hiệu>_<số>_<MST người bán>/` gồm `HoaDon_….pdf`, `HoaDon_….xml` (nếu có), `KQ_TraCuu_HoaDon.jpg`, `KQ_TraCuu_MST.jpg`. Không có phiếu tổng hợp.
- **Dữ liệu:** file hóa đơn và ảnh chỉ xử lý trên điện thoại, không gửi máy chủ; máy chủ chỉ ghi nhật ký số hóa đơn đã xuất.
- Không tự tra cứu được trên trang Thuế (có captcha, không có API công khai).

### Cập nhật v2.7.0 – Đặt xe công tác (I015, I016, I017)
- **Cài đặt:** chạy menu **Cài đặt / cập nhật Đặt xe công tác (I015, I016, I017)**: tạo file `KhongGianSoNoiBo_DatXe` (kéo vào thư mục KhongGianSoNoiBo, không chia sẻ), đăng ký 3 ứng dụng, cài lịch nhắc 10 phút/lần và lịch xóa vị trí 2 giờ sáng. Điền `DX_Xe` (biển số), `DX_NhanSu` (ID + nhóm Điều phối/Tài xế + email @vietinbank.vn + điện thoại), kiểm tra tọa độ `DX_DiemDon`; chạy lại menu để gửi popup ứng dụng mới.
- **Tham số `DX_CauHinh`:** vai trò ưu tiên/theo dõi, hạn đặt trước, khoảng nghỉ giữa 2 chuyến, nhắc nhận chuyến 15 phút, nhắc quá giờ 60 phút, bán kính 300 m + đứng yên 10 phút để nhắc kết thúc, hệ số km 1,3, giữ vị trí 90 ngày.
- **Định vị:** chỉ ghi từ Bắt đầu đến Kết thúc; giữ màn hình sáng (chế độ lái xe nền tối). Không tự hoàn thành chuyến: chỉ nhắc, TCTH có nút Hoàn thành thay. Bản đồ dùng `lib/leaflet`.

### Cập nhật v2.6.0 – QR thu học phí (I014)
- Ứng dụng tạo mã QR thu học phí nằm ở **repo GitHub riêng** (`qr-hoc-phi`, xem README trong gói qr-hoc-phi-github) để nhà trường mở trực tiếp, không cần đăng nhập.
- TTG Inside thêm màn hình **I014 – QR thu học phí** (nhóm Phục vụ khách hàng, mở cho tất cả cán bộ): nhúng ứng dụng, nút **Chia sẻ cho nhà trường**, **Mã QR của link** (tải ảnh để in), **Mở ở tab mới**.
- Link lấy từ sheet `QRHP_CauHinh` → `LINK_UNG_DUNG` (API `qrhp_cfg`). Menu **Cài đặt QR thu học phí (I014) + gửi thông báo**: tạo sheet, đăng ký I014 mở cho tất cả, khi đã có link thì hỏi gửi popup "Ứng dụng mới" đến toàn bộ cán bộ.

### Cập nhật v2.5.1 – Thiệp Tết theo mệnh
- Dịp Tết Nguyên đán có thêm **Kiểu thiệp Tết: Theo mẫu / Theo mệnh khách hàng**. Theo mệnh: nhập ngày sinh dương lịch (dd/mm/yyyy) → trang đổi sang âm lịch Việt Nam (thuật toán Hồ Ngọc Đức, múi giờ +7; sinh trước Tết tính năm âm trước), ra can chi, mệnh nạp âm (60 năm Giáp Tý), màu hợp (bản mệnh + tương sinh) và màu nên tránh (tương khắc).
- 6 mẫu theo mệnh: Hoa xuân hợp mệnh, Trống đồng hợp mệnh, Mây cát tường hợp mệnh, Lồng đèn hợp mệnh, Lì xì hợp mệnh, Vòng ngũ hành. Màu thiệp chỉ lấy trong bảng màu hợp mệnh (`TC_MENH_PAL`, mỗi mệnh 2–3 bảng), có huy hiệu mệnh (biểu tượng hành + "MỆNH …" + tên nạp âm) và huy hiệu con giáp của năm. Logo và Dải Hoa nở giữ nguyên theo quy chuẩn thương hiệu.
- Ngày sinh chỉ dùng để tính trên máy cán bộ: không gửi máy chủ, không lưu, không in lên thiệp. Tên file có thêm "(mệnh Kim)"…
- Tạo theo lô: file Excel mẫu có thêm cột "Ngày sinh"; ở kiểu theo mệnh, dòng có ngày sinh lấy màu và huy hiệu theo mệnh, dòng trống dùng màu mặc định. Nhận cả ngày dạng số của Excel.
- Code.gs không đổi so với v2.5.0.

### Cập nhật v2.5.0 – Giáng sinh, Năm mới, Tết Nguyên đán
- **Mẫu:** Giáng sinh 12, Năm mới (Tết dương lịch) 10, Tết Nguyên đán 15. Tết dùng 12 con giáp kiểu cắt giấy (vẽ bằng mã, không dùng ảnh ngoài).
- **Tự đổi năm:** bảng mùng 1 Tết âm lịch Việt Nam 2026–2041 nằm trong `TC_TET` (index.html). Thiệp Tết hiện năm của Tết sắp tới, đến 30 ngày sau mùng 1 (`TC_TET_DOI_SAU`) thì chuyển sang năm kế tiếp, đổi luôn can chi và con giáp. Thiệp năm mới: từ 01/02 hiện năm kế tiếp. Tên file theo năm, ví dụ "Thiệp Tết Đinh Mùi 2027".
- **Nhạc:** Giáng sinh – Jingle Bells, We Wish You a Merry Christmas, Deck the Halls, O Christmas Tree, Joy to the World (đã hết bản quyền) và "Đêm tuyết vui" (tự sáng tác); Năm mới – Auld Lang Syne (đã hết bản quyền), "Rộn ràng năm mới", "Bình minh năm mới"; Tết – "Xuân về", "Mai vàng", "Lộc xuân" (tự sáng tác, ngũ cung). Kiểu phối mới: chuông ngân, sáo trúc, trống lân. Không dùng các bài còn bản quyền.
- **Thứ tự dịp:** Sinh nhật luôn đầu tiên; các dịp khác xếp theo ngày diễn ra gần nhất, qua dịp thì tự xuống cuối (Tết giữ đến mùng 7).
- **Phát hành dịp:** menu **Mở dịp thiệp mới + gửi thông báo** – bổ sung lời chúc mẫu còn thiếu, thêm dịp vào `DIP_DANG_MO`, bảo đảm I013 mở cho tất cả cán bộ và gửi popup "Thiệp chúc mừng có mẫu mới" đến mọi cán bộ đang hoạt động. Hằng số `THIEP_DIP_CO_MAU` trong Code.gs liệt kê các dịp đã có mẫu.

### Cập nhật v2.4.0 – Ngày Nhà giáo 20/11 và mở cho tất cả cán bộ
- **15 mẫu 20/11:** Hoa xanh tri ân, Trang sách tri thức, Bảng phấn, Hạc giấy, Đóa hồng tri ân, Lá thu tháng 11, Mái trường thân yêu, Sen hồng, Lá thư tri ân, Thủy mặc – trúc xanh, Xanh vàng sang trọng, Bút chì sắc màu, Cúc họa mi, Con đò tri thức, VietinBank tri ân. Một số mẫu dùng khung vòm/khung chữ nhật lớn và tên người nhận viết tay (font Great Vibes, giấy phép SIL OFL – nhúng sẵn trong trang).
- **Nhạc 20/11:** giai điệu "Lời tri ân" tự sáng tác, phối 3 kiểu: piano, đàn tranh (gảy và luyến bằng bộ tổng hợp âm thanh), hộp nhạc.
- **Lời chúc:** chạy lại menu Cài đặt / cập nhật Thiệp chúc mừng – tự thêm 8 lời chúc 20/11 vào `THIEP_LoiChuc` (không nhân đôi) và thêm `20-11` vào `DIP_DANG_MO`.
- **Mở cho tất cả cán bộ:** menu **Mở Thiệp chúc mừng cho tất cả cán bộ + gửi thông báo** – tick cột "Mở cho tất cả" của I013 ở sheet `UngDung`, làm mới bộ nhớ đệm và gửi popup "Ứng dụng mới: Thiệp chúc mừng" đến mọi cán bộ đang hoạt động. Bấm "Xem" trên popup: trang tự nạp lại quyền rồi mở thẳng màn hình thiệp. Thu hẹp lại: bỏ tick cột đó.

## v2.9.0 · 09/12/2026 – Giao việc (I019) · Điều hành giao việc (I020)
Cập nhật: thay Code.gs (Apps Script) + index.html, sw.js (GitHub).

Cài đặt:
1. Apps Script: dán Code.gs mới → Lưu.
2. Menu Không Gian Số → "Cài đặt / cập nhật Giao việc (I019, I020)": tạo file KhongGianSoNoiBo_GiaoViec, thêm cột "User AD" ở sheet CanBo, đăng ký I019 (mở cho tất cả), I020 (Giám đốc, Phó Giám đốc, Trưởng phòng, Phó phòng, Quản trị hệ thống), lịch 07:30 hằng ngày.
3. Điền ID 2 Phó Giám đốc ở GV_PhanCong (kiểm tra đơn vị phụ trách), điền User AD cho cán bộ ở sheet CanBo.
4. Chạy lại menu ở bước 2 để gửi thông báo "Ứng dụng mới". Triển khai → Quản lý triển khai → Phiên bản mới. Cập nhật GitHub.

Tính năng:
- Giao theo cấp: GĐ → PGĐ, lãnh đạo mọi đơn vị (PGĐ phụ trách tự động theo dõi); PGĐ → lãnh đạo đơn vị phụ trách; Trưởng phòng → Phó phòng, cán bộ; Phó phòng → cán bộ mảng (GV_MangPhoPhong). Cán bộ đề xuất việc / nhờ phối hợp qua lãnh đạo.
- Vòng đời: giao → nhận → tiến độ, trao đổi → báo cáo kết quả (kèm file) → duyệt (sao bắt buộc với Quan trọng, Khẩn) / làm lại. Xin gia hạn, trả lại; sửa, tạm dừng, hủy, giao lại, nhắc. Chuyển tiếp / chia nhỏ = việc con, tiến độ cộng dồn. Nhiều chủ trì = việc tổng hợp + việc con. Việc định kỳ (ngày, tuần, tháng). Việc mật.
- Thông báo: email (User AD@vietinbank.vn, thiết kế nhận diện VietinBank) + popup; nhắc trước hạn 3, 1, 0 ngày; email tổng hợp sáng 07:30 ngày làm việc.
- Dashboard theo chi nhánh / khối / đơn vị / cán bộ, xu hướng 8 tuần; báo cáo giao ban PDF, Excel; khối "Việc hôm nay" trong Bản tin sáng.
- AI (Claude, AI_BAT = Bật mặc định): tách việc từ kết luận họp (dán hoặc file Word/PDF/TXT), tóm tắt tiến độ, Trợ lý AI điều hành (trả lời kèm biểu đồ, đưa vào báo cáo PDF). Việc mật không gửi AI.

## v2.8.3 · 08/12/2026 – Tra cứu hóa đơn (I018)
- Về Trang chủ (hoặc sang màn hình khác) rồi vào lại Tra cứu hóa đơn: lô cũ được xóa, bắt đầu lô mới.
- Nút “Làm mới” góc trên khung Tra cứu hóa đơn (hiện khi đã có hóa đơn): hỏi xác nhận rồi xóa lô đang làm.
- Vẫn giữ lô khi điện thoại đóng ứng dụng chạy nền hoặc tải lại trang giữa chừng (tự xóa sau 24 giờ).
- Sửa tên người bán bị dính “Mã số thuế…” (hóa đơn Petrolimex).
- Không đổi Code.gs. sw.js VERSION 2.8.3.

## v2.8.2 · 08/12/2026 – Tra cứu hóa đơn (I018)
- Đọc được link và mã tra cứu của nhà cung cấp hóa đơn ghi theo nhiều kiểu: Viettel (“Tra cứu hóa đơn điện tử tại Website… Mã số bí mật”), Petrolimex/VNPT (“Website tra cứu… Mã tra cứu”), MISA, BKAV, FPT…; nút “Mở trang tra cứu <nhà cung cấp>” kèm hướng dẫn nhập mã, tải XML.
- Nút “Chọn file XML/ZIP đã tải”: nhận cả file .zip tải từ trang người bán, tự lấy XML khớp hóa đơn.
- Đọc tổng tiền dạng “Tổng số tiền thanh toán”.
- Android cài TTG Inside trên màn hình chính: Chrome không cho ứng dụng tự chuyển sang Chrome, nên khi nhấn nút sẽ hiện hướng dẫn “giữ ngón tay → Mở bằng Chrome” và lựa chọn “Mở nhanh trong ứng dụng”. Mở TTG Inside trong tab Chrome: trang tra cứu mở ở tab mới.
- Không đổi Code.gs (vẫn dùng Code_v2.8.0.gs). sw.js VERSION 2.8.2.

