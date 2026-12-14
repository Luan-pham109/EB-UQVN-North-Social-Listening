# Source log - full-fbgroups-b2 (lane FB GROUPS SCOPE BẮC, batch 2)
Ngày quét: 2026-12-14. Chỉ raw + tag, không insight. Read-only, group công khai đọc được khi chưa là thành viên, không join group, không post/comment/like, ẩn PII bằng [ẩn], không mở profile, không suy vùng từ giọng.
Kết quả: 41 mention Bắc mới (Bắc (xác nhận) 31, Bắc (suy đoán) 10), date 2026-01-01 đến 2026-12-13. Logistics-hỏi tuyển: 2/7 trần lane (mỗi quận/store tối đa 2), tổng dataset 26 + 2 = 28/40 theo số parent cấp.
Dedupe với toàn bộ full-*.csv trong raw_batches/ tại thời điểm dựng file (gồm full-carryover, full-fb-uniqlo-b1, full-nam-search-b1, full-review-b1, full-threads-viral-b1, full-voz-b2) theo url + verbatim: 0 trùng.
Tránh trùng nguồn đã quét ở full-nam-search-b1: không quét lại Việc làm quận Cầu Giấy Hà Nội, Sinh viên TP Hà Nội, Việc làm part time Hải Phòng, Việc làm thời vụ tại Hải Phòng, Chợ sinh viên ĐH Tài chính Ngân hàng, Circle K Hà Nội 2026-07/08, Highlands Hoàng Minh Giám/Bắc Ninh/Bắc Giang post cũ.

## (a) FB groups việc làm/part-time scope Bắc
Tìm group bằng social.search facebook (query theo quận/thành phố: Hà Đông, Long Biên, Thanh Xuân, Đống Đa, Hai Bà Trưng, Tây Hồ, Hải Phòng, Hạ Long, Bắc Ninh) rồi xác nhận tên/quyền đọc bằng facebook-cli groups details (OPEN, non-member). facebook-cli groups search --keywords 'việc làm Hà Nội part time' trả group nước ngoài, không dùng.
Quét facebook-cli groups posts, mỗi group 6 query: 'em tìm việc', 'có nên làm', 'nghỉ việc', 'sinh viên tìm việc', 'bán hàng', 'phục vụ', limit 20/query. Tổng 1.112 post trả về, 895 url duy nhất.
- Việc Làm Hà Đông (193k): thu 4. Loại: tuyển dụng thuần, spam đóng gói, post tìm việc generic trùng lặp.
- Tìm Việc Làm Tại Hà Đông (73k): quét cùng 6 query, thu 0 (post ứng viên generic/trùng nội dung với group Hà Đông trên).
- Tìm việc làm + Tuyển dụng tại Hà Đông - Hà Nội (29k): xác nhận group, không quét sâu vì trùng scope Hà Đông đã có 2 group.
- TUYỂN DỤNG KHU VỰC LONG BIÊN - GIA LÂM (38k): thu 3.
- Việc Làm Long Biên (198k): thu 2. Post tìm việc BIG C/EON Long Biên đăng trùng ở 2 group Long Biên, chỉ thu 1 bản có thêm mipec.
- Tìm Việc Làm Part-Time Hà Nội (33k): thu 3 (Hoàng Mai/Hai Bà Trưng/Đống Đa/Thanh Xuân/Mỹ Đình). Loại: post đăng trùng 3 lần cùng nội dung tìm việc bếp và post 2 nam Hoàng Mai.
- Việc làm cho sinh viên Hải Phòng. (34k): thu 2.
- Việc Làm tại HẢI PHÒNG ( full-time & part-time ) (136k): thu 4.
- Tìm Kiếm Việc Làm Hải Phòng (54k): thu 1.
- Việc Làm Hạ Long - Quảng Ninh (21k): quét 6 query trên + rà lại 'sinh viên', 'part time', 'có nên', thu 0. Toàn post tuyển dụng/KCN, không có post ứng viên tìm việc retail/F&B đọc được.
- Việc Làm Fulltime/Partime Bắc Ninh (62k): thu 7.
- VIỆC LÀM FULL-TIME/PART-TIME BẮC NINH (42k): thu 1.
- Tuyển dụng việc làm Bắc Ninh (13k, thiên KCN): xác nhận group, không quét sâu.
Lọc: chỉ giữ post ứng viên/nhân viên có chi tiết quận/store/ca/ràng buộc lịch học/Tết/lựa chọn nghề; loại tuyển dụng thuần, spam, post generic chỉ 'em tìm việc' không chi tiết, tác giả ngoài độ tuổi mục tiêu rõ rệt, post trùng nội dung.

## (b) Comment post tuyển store/brand cụ thể tại mall/khu vực Bắc
Tìm post bằng social.search facebook (Aeon Long Biên/Hà Đông/Hải Phòng, Vincom Bà Triệu/Royal City/Times City, Lotte Mall Tây Hồ, Highlands/Circle K/WinMart/Miniso Hà Nội - Hải Phòng, MUJI/UNIQLO/Zara/H&M/Starbucks/Decathlon), đọc post + comment bằng facebook-cli post read / post comments read (permalink comment_id).
- Grow with AEON: post AEON Long Biên 2026-07-18 (9 comment, đọc 7, thu 2 ý kiến không nêu lương), post thời vụ Tết miền Bắc 2025-12-23 (44 comment, đọc 39, thu 4 đăng ký Aeon Hà Đông/Long Biên/Xuân Thuỷ chưa phản hồi), post AEON Long Biên 2026-08-29 (17 comment, đọc 13, thu 1 comment lương, ghi low_confidence ngữ cảnh), post AEON miền Bắc 2026-09-29 (1 comment tag tên, loại). Loại: tag tên, spam CV/KCN, 'inb/em ạ'.
- BOO (bosuabyboo): post tuyển tư vấn bán hàng 110 Cầu Giấy, Aeon Mall Long Biên, Vincom Hạ Long, Lotte Liễu Giai, 308 Bà Triệu (1 comment, thu 1 chờ BOO về Hải Phòng).
- FPT Retail tuyển dụng: post FPT Shop Bắc Ninh (Từ Sơn, TP Bắc Ninh, Yên Phong, Quế Võ; 8 comment, đọc 6, thu 2: hỏi lương TP Bắc Ninh + hỏi cơ sở Gia Bình - Logistics).
- Tuyển Dụng Highlands Coffee (group 131k): query 'Hà Nội', đọc comment 8 post store HN (Phạm Tuấn Tài Cầu Giấy 22, Kim Mã 10, Hoàng Minh Giám 10, Metro Thượng Đình/Thái Hà 12, Ngoại Giao Đoàn Xuân Đỉnh 13, Vincom Phạm Ngọc Thạch 8, Imperia Garden Thanh Xuân 1, Làng Việt Kiều Hà Đông 3), thu 4. Loại: spam tuyển dụng chéo trong comment, 'em ạ/ứng tuyển ạ', tag tên.
- MAP Vietnam tuyển dụng: post Zara/Massimo Dutti/Pull&Bear/Bershka Vincom Bà Triệu + Lotte Mall Tây Hồ 2026-06-04 (2 comment, 1 comment rác ký tự, thu 0).
- Boost Juice Vietnam: post tuyển pha chế/phục vụ Hà Nội 2025-12-19 (3 comment, toàn 'mình muốn ứng tuyển' thuần, thu 0).
- Circle K Vietnam Careers: post Hải Phòng 2026-12-08 (11 comment, đọc 9, toàn emoji/tag/trả lời page, thu 0), post Hà Nội 2026-04-21 (2 comment, thu 0).
- WinMart+ Hải Phòng 2026-04-10 (3 comment, hỏi thuê mặt bằng/nhượng quyền, thu 0). Guardian Hải Phòng 2025-09-19 (1 comment tag tên, thu 0). The Pizza Company Hải Phòng 2026-06-05 (18 comment, đọc 3, spam/hỏi Vĩnh Yên, thu 0). Cà Phê Muối Chú Long Hoàn Kiếm/Phạm Đình Hổ HN (10 comment, đọc 3, hỏi còn tuyển thuần, thu 0 để giữ trần Logistics).
- KATINAT Hải Phòng (3 comment nhưng đọc được 0), ToCoToCo Hà Nội (4 comment, đọc được 0), Timezone AEON Mall Long Biên (0 comment), CellphoneS Bắc Ninh (0 comment): không thu.

## Loại / không truy cập
- Loại: tuyển dụng thuần, spam đóng gói/đa cấp/KCN trong comment, khách mua hàng, tag tên người, comment emoji/1 ký tự, post ngoài khung 12/2024-12/2026, post ứng viên generic không chi tiết quận/ca/nghề.
- Không truy cập/không có kết quả: social.search facebook cho Starbucks/MUJI/Zara/H&M Hà Nội - Hải Phòng trả 0 post; comment KATINAT Hải Phòng và ToCoToCo Hà Nội không đọc được qua connector (fetched 0 dù post báo có comment); group Hạ Long không có post ứng viên.
- Region: Bắc (xác nhận) khi verbatim/post nêu địa danh/store Bắc; Bắc (suy đoán) khi chỉ group gắn vùng Bắc, căn cứ ghi ở region_evidence. 2 dòng low_confidence ngữ cảnh: FBG2-34 (không rõ lương của vị trí nào), FBG2-41 (không thấy ảnh post).
- Engagement: số comment của post (group post) hoặc số replies của comment khi có; không thấy thì để trống.

## Ghi chú thực địa (quan sát, không kết luận)
- Group việc làm quận/thành phố Bắc ngập post tuyển dụng lặp; post ứng viên thường ngắn, nêu quận + ca + ràng buộc lịch học/Tết.
- Comment dưới post tuyển AEON Long Biên/Hà Đông/Xuân Thuỷ có nhiều ý kiến về lương không nêu cụ thể và đăng ký chưa được gọi/phản hồi.
- Highlands group comment phần lớn là 'em ạ/ứng tuyển ạ' và spam tuyển dụng chéo; ý kiến thật về điều kiện bằng cấp/lương 2X ít.
- Hạ Long trong lane này không lấy được mention ứng viên nào từ group việc làm Hạ Long.
