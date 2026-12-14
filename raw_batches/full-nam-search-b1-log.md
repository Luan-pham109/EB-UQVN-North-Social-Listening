# Source log - full-nam-search-b1 (lane NAM + SEARCH/GROUPS/VOZ/TIKTOK, batch 1)
Ngày quét: 2026-12-14. Chỉ raw + tag, không insight. Read-only, công khai, không join group, ẩn PII bằng [ẩn].
Kết quả: 53 mention mới (Nam 27, Bắc 18 [xác nhận 7 + suy đoán 11], Không rõ 8). Logistics-hỏi tuyển: 8/8 trần lane, mỗi quận/store tối đa 2.
Dedupe với full-carryover.csv (66 dòng) theo url + verbatim: 0 trùng trong file cuối; các dòng trùng đã loại khi chọn (vd UNIQLO Aeon Mall Bình Tân, Circle K cầu giấy/bắc từ liêm, Voz "Uniqlo chỉ tuyển nhân viên có bằng đại học", "Em nộp form lâu rùi...", "Lương partime thử việc nhiêu ak").

## (a) Lane Nam
- Threads (threads-cli search): "uniqlo sài gòn" (2 kết quả, khách mua hàng - loại), "uniqlo hcm" (2, khách/pick hàng - loại), "làm uni sài gòn" (1, thu 1), "part time uniqlo hồ chí minh" (2, tuyển dụng thuần - loại). Sau đó 429 ở query Bắc, dừng Threads (xem mục b).
- FB page comment đối chiếu store HCM: MUJI Vietnam post tuyển part-time 2026-10-06 (23 comment đọc, thu 3 logistics Grand Park/Thiso Phan Huy Ích/Emart Phan Huy Ích); Uniqlo Vietnam post tuyển part-time 2026-09-13 (89 comment, thu Phan Văn Trị + 1 dòng Không rõ); Uniqlo Vietnam Careers post Q&A ứng tuyển 2026-12-09 (3 comment, thu Biên Hoà + link lỗi); Circle K Vietnam Careers post Hà Nội 2026-07-15 (4 comment, thu HCM + Cần Thơ); Grow with AEON post part-time Tết HCM 2026-11-29 và 2026-12-07 (7 comment, thu 4); post tuyển tạp vụ UNIQLO Vincom Lê Thánh Tôn (2 comment, thu 1); group Tuyển Dụng Highlands Coffee post Bình Thạnh (thu 1, điều kiện tuổi). Zara/H&M/Starbucks/Decathlon: không tìm thấy post tuyển dụng FB có comment ứng viên đọc được (Decathlon Careers 2026-07 chỉ 1 comment "Ib nhé" - loại; Zara/H&M tuyển qua SmartRecruiters, không có comment công khai).
- FB groups HCM đọc được, không join: Tìm việc làm tại TP.HCM (720k), Việc Làm TP.HCM (252k), Tuyển dụng - Tìm việc làm Hồ Chí Minh (107k), HR - Việc Làm 24h TP.HCM (76k), Tìm Việc Làm Gò Vấp (147k), Cộng đồng việc làm ngành Bán lẻ và F&B (915). Query: uniqlo, nhân viên bán hàng, part time, nghỉ việc, lương thấp, có nên làm, review công ty, mệt quá, áp lực, sinh viên tìm việc, em tìm việc. Mỗi query 9-21 post, đa số tuyển dụng thuần/spam đóng gói - loại; thu 11 post tìm việc/câu hỏi có chi tiết quận/ca/lựa chọn. Query uniqlo trong group HCM chỉ ra post cũ 2015-2022 (bán áo, bảo vệ, tạp vụ) - loại ngoài khung thời gian/tuyển dụng thuần.

## (b) Threads gắn vùng Bắc + chung
- social.search threads "uniqlo sài gòn / uniqlo hcm / làm uni sài gòn / part time uniqlo hồ chí minh": 12 kết quả, toàn tuyển dụng thuần/khách mua hàng, chỉ có summary không có verbatim - không thu, chuyển threads-cli.
- threads-cli search: "uniqlo hà nội" (2, khách mua hàng - loại), query tiếp theo "uniqlo hn" dính 429/rate limit - DỪNG toàn bộ phần Threads theo chỉ đạo, không thử lại. Các query chưa chạy được: "làm uni hà nội", "part time hà nội bán hàng", "aeon long biên tuyển", "vincom bà triệu uniqlo", "làm uni", "part time uniqlo", "store staff uniqlo", "phỏng vấn uniqlo", "nghỉ uniqlo". Trước khi 429 có 1 query thăm dò "làm uniqlo" thu 2 post (phỏng vấn part-time, cựu NV mở review), vùng Không rõ. Replies của thread tìm được: không đọc được do 429, chỉ ghi engagement likes/replies từ search result.

## (c) FB groups HN/HP + Voz
- FB groups đọc được, không join: Việc làm quận Cầu Giấy Hà Nội, Sinh viên TP Hà Nội, Việc làm part time Hải Phòng, Việc làm thời vụ tại Hải Phòng, Chợ sinh viên ĐH Tài chính Ngân hàng (chủ yếu spam nail/tuyển dụng - loại). Query: uniqlo, nhân viên bán hàng, part time, có nên làm, em tìm việc, sinh viên tìm việc, nghỉ việc, lương thấp. Thu 10 post tìm việc/câu hỏi (Cầu Giấy 2, Sinh viên TP HN 1, Hải Phòng 6, Xuân Phương 1). Group việc làm HN/HP tìm bằng facebook-cli groups search cho kết quả yếu (chủ yếu HCM/Bình Dương), vanity group HN/HP lấy từ social.search facebook.
- FB page Bắc: Circle K Vietnam Careers post Hà Nội 2026-08-10 (10 comment, thu Đống Đa logistics + điều kiện tuổi + đăng ký kiểu gì; các comment "quận X còn tuyển" khác bị loại do trần logistics 8), Highlands Careers Hoàng Minh Giám HN (2 comment, không thu), Highlands Bắc Ninh/Bắc Giang (0 comment).
- Voz (permalink #post-xxx): "Việc làm thêm cho sinh viên" thu 3, "Có nên làm việc tại cửa hàng bán đồ chơi My kingdom" thu 3, "Lương công nhân ngoài Bắc cao vậy hả" thu 2 (Sam/LG, Tinh Lợi Hải Dương; các post khác trong thread đã có trong carryover), "Review công việc sau 3 ngày làm nhân viên tại Cháo Sao Mai – Hiệp Bình" thu 3 (browser.open không hiện permalink cấp post, dùng URL thread, ghi low_confidence ngữ cảnh). "Bị sa thải vì chỉ có bằng cao đẳng" post UNIQLO bằng đại học đã có trong carryover - loại trùng.

## (d) TikTok - thử đúng 1 lần
- Search web không tìm thấy URL video "một ngày làm ở UNIQLO" hay video tuyển dụng UNIQLO VN; video UNIQLO VN gần nhất tìm được là khai trương Vincom Lê Văn Việt.
- Lần thử duy nhất: browser.open https://www.tiktok.com/@uniqlovn/video/7559155322082888980 - đọc được metadata (mô tả, 119 likes, 13 comments, 16.000 plays) nhưng KHÔNG đọc được nội dung comment. Ghi log bỏ, không thử lần 2. Thu 0 mention TikTok.

## Loại / không truy cập
- Loại: tuyển dụng thuần, spam đóng gói/đa cấp, khách mua hàng/săn sale, tag tên người, comment 1 ký tự/emoji, post ngoài khung 12/2024-12/2026.
- Không truy cập được: Threads sau 429 (toàn bộ query Bắc còn lại + replies), comment TikTok, comment Zara/H&M/Starbucks (không có post FB công khai có comment ứng viên trong kết quả search).
- Region: chỉ ghi Bắc/Nam khi có region_evidence (địa danh/store/quận trong verbatim, hoặc post/group gắn vùng); không suy vùng từ giọng. Date Voz lấy ngày mở thread khi post không hiện ngày riêng, ghi low_confidence date.

## Ghi chú thực địa (quan sát, không kết luận)
- Comment dưới post tuyển UNIQLO/MUJI/Circle K/Aeon chủ yếu hỏi còn tuyển ở cơ sở nào và nộp form bao lâu có phản hồi.
- Group việc làm HCM/HN/HP ngập post tuyển dụng lặp và spam đóng gói; post ứng viên tự tìm việc thường chỉ nêu quận + ca mong muốn.
- Threads search trả rất ít kết quả mỗi query (1-2) và dính 429 sau 6 query.
- TikTok qua browser.open chỉ thấy metadata, không thấy comment.
