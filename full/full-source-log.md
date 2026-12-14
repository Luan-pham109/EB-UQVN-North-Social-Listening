# Full source log - Social listening UNIQLO Store Staff miền Bắc (codebook v1.1)
Ngày gộp: 2026-12-14. Chỉ raw + tag sơ bộ, không kết luận/insight.

## Tổng kết gộp
- Dataset cuối full-raw.csv: 350 mention (carryover 66 + batch1 mới 206 + lane bù Bắc 78). Tổng dưới 400 theo quyết định không độn Không rõ; Nam và UNIQLO-không-rõ-vùng dừng thu sau checkpoint.
- Vùng: Bắc 142/150 (xác nhận 111, suy đoán 31), Nam 60/60, Không rõ 148. Bắc đạt sàn 100, không đạt quota 150, không nới rule vùng.
- UNIQLO trực tiếp 161/150. Logistics-hỏi tuyển 28/40.
- Loại khi gộp: pilot id 11/16/24 (review), P3 cap Logistics Hạ Long, NAM1-03/25/52/53 trùng FB Uniqlo. 21 dòng review b1 region "Bắc" chuẩn hoá "Bắc (xác nhận)" theo location; lưu ý cảnh báo độ tin bộ lọc tỉnh Note8 ở log REV2.
- Lane bù Bắc: review location mở rộng +12, FB groups scope Bắc +41, Voz +19, Threads search gắn vùng +6 (9/9 query chạy 1 lượt, không 429). Thread gốc pilot id 33 không tìm thấy, đã bỏ. TikTok thử 1 lần ở batch1, không đọc comment, đã bỏ. Bỏ hẳn Reddit/reviewcongty/Tinhte/YouTube/Google Maps/confession.
- QA gộp (script): 19 cột, id 1-350, 0 trùng url+verbatim, 0 thiếu url/verbatim, 0 SĐT/email trong verbatim. QA mẫu verbatim coordinator: VOZ2-01 mở url khớp nguyên văn; REV2-01 Note8 fetch timeout khi QA lại (verbatim lấy lúc quét, ghi trong log lane). FB/Threads verbatim lấy từ connector theo log lane.
- Index post: uniqlo-recruitment-posts-index.csv 48 post (Uniqlo Vietnam 11, Careers 37); region_store_mentioned: không nêu 32, toàn quốc 12, Bắc 3, Nam 1.

---


# === full-fb-uniqlo-b1-log.md ===
# FB-UNIQLO Batch 1 - Source log
Ngày quét: 2026-12-14. Lane FB-UNIQLO: comment dưới post tuyển dụng Uniqlo Vietnam + Uniqlo Vietnam Careers, 12/2024-12/2026. Read-only, công khai, không join/post/comment/like. Không tên/SĐT/profile; tag tên trong verbatim thay bằng [ẩn]. Chỉ raw + tag, không insight.

## Kết quả
- Post in-scope đã liệt kê + đọc comment: 48 post (Uniqlo Vietnam 11, Uniqlo Vietnam Careers 37). Gồm post tuyển nhân viên cửa hàng/part-time/PwD, UMC/GMP, employer branding/Q&A ứng tuyển trên Careers, và 3 post công bố store mới có kèm link thông tin tuyển dụng nhân viên cửa hàng trong caption (Đà Nẵng 2026-04-02, Thanh Hóa 2026-07-20, Hạ Long 2026-07-26).
- Comment top-level đã đọc ở post in-scope: 783 (số khai báo trên post: 861; chênh lệch do comment ẩn/xóa/reply không trả về). Thu 62 mention mới, loại 721.
- Phân bổ: Bắc (xác nhận) 1, Bắc (suy đoán) 1, Nam 12, Không rõ 48. UNIQLO 62/62. Logistics-hỏi tuyển 10/62 (mỗi quận/store tối đa 2, thực tế tối đa 1-2).
- Bắc không đạt target >=30: trong toàn bộ comment đã đọc, comment nhắc địa danh/store miền Bắc rất ít (HN 1 thu + 1 đã có trong carryover là Aeon Hạ Long, Hà Nội còn tuyển 1 đã có trong carryover, bg 1). Không suy vùng từ giọng; Đà Nẵng/Huế/Thanh Hóa ghi Không rõ + region_evidence + low_confidence=vùng (miền Trung/Bắc Trung Bộ, ngoài Bắc/Nam của codebook).
- Dedupe với full-carryover.csv (66 dòng): loại comment trùng verbatim/comment_id đã có, gồm Aeon Hạ Long 2026-06-09, Hà Nội còn tuyển 2026-11-12, Aeon Mall Bình Tân 2026-11-12, lương part-time thử việc 2026-10-29, chưa nhận email 2026-09-28, điền form bao lâu có kết quả 2026-11-16, lịch phỏng vấn 2026-11-16.

## Query / cách liệt kê post
### social.search (platform=facebook)
- authors=@uniqlovnam: "UNIQLO tuyển nhân viên cửa hàng / part-time", "UNIQLO khai trương tuyển dụng nhân viên", "UNIQLO Aeon tuyển nhân viên", "gia nhập đội ngũ nhân viên UNIQLO", "ứng tuyển nhân viên cửa hàng UNIQLO", "UNIQLO Management Candidate 2025/2026", "UNIQLO thực tập sinh", "UNIQLO tuyển nhân viên khuyết tật", "UNIQLO Hanoi Centre/Thanh Hóa/Hạ Long tuyển nhân viên", "UNIQLO xin chào cửa hàng mới", "Hà Nội/Thanh Hóa ơi UNIQLO xin chào"; lát thời gian 12/2024-06/2025, 07-12/2025, 01-06/2026, 07-12/2026 và 12/2024-03/2025.
- authors=@uniqlovietnamcareers: "UNIQLO tuyển nhân viên cửa hàng", "UNIQLO ứng tuyển store staff", "nhân viên cửa hàng UNIQLO toàn quốc", "UNIQLO Hà Nội nhân viên cửa hàng", "UNIQLO part-time full-time tuyển", 10/2026-12/2026 (page Careers chỉ xuất hiện từ 10/2026 trong kết quả).
- Không authors: "UNIQLO tuyển nhân viên Aeon Hà Đông/Long Biên/Hải Phòng", "UNIQLO khai trương tuyển nhân viên cửa hàng", "UNIQLO Hanoi Centre/Aeon Mall Hạ Long/Thanh Hóa nhân viên ứng tuyển" - kết quả chủ yếu post group/Pasona, ngoài phạm vi 2 page.
### browser.search (site:facebook.com)
- site:facebook.com uniqlovnam tuyển nhân viên cửa hàng; "Uniqlo Vietnam Careers" tuyển nhân viên; site:facebook.com/uniqlovnam "TUYỂN DỤNG" nhân viên cửa hàng; khai trương Aeon Hà Nội/Hải Phòng; site:facebook.com/uniqlovietnamcareers nhân viên cửa hàng; UNIQLO "Hanoi Centre"/"Aeon Mall Hạ Long" tuyển nhân viên; "thông tin tuyển dụng nhân viên cửa hàng". Browser search trả nhiều kết quả ngoài 2 page (Aeon, Pasona, group việc làm) - chỉ dùng để đối chiếu, không lấy comment ngoài 2 page.
### facebook-cli (read-only)
- post read --url cho từng post liệt kê; post comments read --post-id --limit 20, paging theo paging.cursors.after tới hết cursor (post lớn Thanh Hóa 18 trang). pages list không dùng vì chỉ trả page user quản lý, không phải Uniqlo Vietnam/Careers.

## Post in-scope đã đọc (ngày | page | caption rút gọn | comment khai báo/đọc/thu/loại | url)
| Ngày | Page | Caption | Khai báo/Đọc/Thu/Loại | URL |
|---|---|---|---|---|
| 2025-01-02 | Uniqlo Vietnam | CƠ HỘI HỌC HỎI VÀ KẾT NỐI VỚI NHỮNG SINH VIÊN TÀI NĂNG THÔNG QUA GLOBAL … | 1/1/0/1 | https://facebook.com/100064696175719/posts/pfbid032e8jaAHLQ9zhAbo5Sq3RDPpW2pxFUdxavCK7Lc4kzz7koiNW9DH6fftfDb9CrGool/ |
| 2025-04-17 | Uniqlo Vietnam | UNIQLO TUYỂN DỤNG NHÂN VIÊN KHUYẾT TẬT (PwD) TẠI TP.HCM *Ứng tuyển tại đ… | 22/19/11/8 | https://facebook.com/100064696175719/posts/pfbid02rYLAD3tEdNZHNygrhbtnhJsLtCubnAZVC691RS8mvjaE5KxRi6oagmHvC2XJ6pcvl/ |
| 2025-10-16 | Uniqlo Vietnam | 💥 CHƯƠNG TRÌNH UNIQLO MANAGEMENT CANDIDATE 2026 (UMC) CHÍNH THỨC MỞ ĐƠN … | 9/9/0/9 | https://facebook.com/100064696175719/posts/pfbid0R6MfdyuDJXbXo3P72MaoXbph6K2f8di8WZZNnC4vZP2x2d5mVhsjnoDZjfgSoSDJl/ |
| 2026-01-19 | Uniqlo Vietnam | CƠ HỘI HỌC HỎI VÀ KẾT NỐI VỚI NHỮNG SINH VIÊN TÀI NĂNG THÔNG QUA GLOBAL … | 0/0/0/0 | https://facebook.com/100064696175719/posts/pfbid06kDMbBmFGk9fiPXBsGhmxSLoXBdVVchrdhx1KZfJSmE2CuVcxLLBmHnc2t1CarBbl/ |
| 2026-04-02 | Uniqlo Vietnam | ĐÀ NẴNG ƠI, UNIQLO XIN CHÀO! 🥰 Mùa hè này, hẹn gặp bạn tại cửa hàng đầu … | 89/80/0/80 | https://facebook.com/100064696175719/posts/pfbid02J9v8XvoYqD5kv8bgdgT2sVhcHbT1kKZaTpCccTMzbgDczoengxuJMuZdMXxKgScLl/ |
| 2026-06-07 | Uniqlo Vietnam | UNIQLO XIN CHÀO! THÔNG BÁO TUYỂN DỤNG TẠI CÁC CỬA HÀNG TRÊN TOÀN QUỐC Bạ… | 25/17/7/10 | https://facebook.com/100064696175719/posts/pfbid0avDUYjkKNirvvoT2nje6zQymHAoX3xmjnp6cMFVpMD44yAx2ieUxJfv2fx79uyZEl/ |
| 2026-06-09 | Uniqlo Vietnam | ĐĂNG KÝ THAM GIA CHƯƠNG TRÌNH THỰC TẬP SINH NHÍ TRẢI NGHIỆM LÀM NHÂN VIÊ… | 19/19/0/19 | https://facebook.com/100064696175719/posts/pfbid034MjVFkxhEd3VVSzRstDDykZVejGv5wubv5QLfhvWwCY7eJdJoshvMbxh32sbC3mil/ |
| 2026-07-20 | Uniqlo Vietnam | THANH HÓA ƠI, UNIQLO XIN CHÀO! 🥰 Cửa hàng UNIQLO đầu tiên tại Thanh Hóa … | 372/352/1/351 | https://facebook.com/100064696175719/posts/pfbid0Nq5zwcMDEz2F8JC7x99w1xTtGiiwy3Z697KBXTmGJ9FJKdecQGzoPspkaS8TX9Psl/ |
| 2026-07-26 | Uniqlo Vietnam | HẠ LONG ƠI, UNIQLO XIN CHÀO! 💖 Đánh dấu cột mốc mới trong hành trình phá… | 177/158/0/158 | https://facebook.com/100064696175719/posts/pfbid02CSnuJg5yrSLLKfRtAWt1LmUNvWx2rjLZzoRJWTdyXLQypTuK82AvZcFJxM3BTtK4l/ |
| 2026-09-13 | Uniqlo Vietnam | UNIQLO CHÍNH THỨC TUYỂN DỤNG NHÂN VIÊN CỬA HÀNG BÁN THỜI GIAN (PART-TIME… | 99/89/24/65 | https://facebook.com/100064696175719/posts/pfbid02aeVGX6XWRLqe2bJEp8yoERA9fu8nWdBusRe4XXt6dVxQvH886m6pKNrHQeH9PHGQl/ |
| 2026-10-06 | Uniqlo Vietnam Careers | 💥 Chào mừng bạn đến với UNIQLO Vietnam Careers - Fanpage tuyển dụng chín… | 2/2/0/2 | https://facebook.com/61594851897030/posts/pfbid02qSDy4rDRqML6nercL3LRhg6hc4TTYh9ZMqsvJMuM5LGuGX6C8vKRuuzkeNEmrwjgl/ |
| 2026-10-08 | Uniqlo Vietnam Careers | Bạn sẽ tìm thấy gì trên fanpage tuyển dụng chính thức của UNIQLO tại Việ… | 5/4/1/3 | https://facebook.com/61594851897030/posts/pfbid05DkfX2RoHxyG1VfwHQLEpyncCULhsZqrajuy6fYaAoM1mm7dmqJZNUXfdJfTUuvbl/ |
| 2026-10-14 | Uniqlo Vietnam Careers | UNIQLO MANAGEMENT CANDIDATE 2027 CHÍNH THỨC MỞ ĐƠN ỨNG TUYỂN💥💥 Lead from… | 16/12/5/7 | https://facebook.com/61594851897030/posts/pfbid02meAaiURZAoTZhrcHq86yrHn4Nje5gsz1nEMcLQ8ivDWsjkF85MU49xYRhpQFUF1zl/ |
| 2026-10-15 | Uniqlo Vietnam Careers | ĐIỀU GÌ KHIẾN UNIQLO MANAGEMENT CANDIDATE TRỞ THÀNH CƠ HỘI NGHỀ NGHIỆP Đ… | 2/1/0/1 | https://facebook.com/61594851897030/posts/pfbid0VWnMu5f8xSR4Za2F1x973CkVDxEWW8exbCkkeudZrxye6pgbUztzseFKHq7zQp4Ll/ |
| 2026-10-16 | Uniqlo Vietnam Careers | BẠN CÓ PHẢI LÀ NHÀ LÃNH ĐẠO TIỀM NĂNG UNIQLO ĐANG TÌM KIẾM? UNIQLO Manag… | 0/0/0/0 | https://facebook.com/61594851897030/posts/pfbid0qLsgDNmjcfGRKuiobKfyxz4kunQNZyxtsuB2WcUxphZF3ZrT31bWrxpp6cytH4gYl/ |
| 2026-10-19 | Uniqlo Vietnam Careers | LỘ TRÌNH PHÁT TRIỂN SỰ NGHIỆP TỪ UMC ĐẾN NHÀ LÃNH ĐẠO TOÀN CẦU TẠI UNIQL… | 1/1/1/0 | https://facebook.com/61594851897030/posts/pfbid0DiQCnVgF1HFnVReiCvxTGT5tAJjqveM6kv3NHqqMMF8h5x9vYJGaMfCD4KZQWxw5l/ |
| 2026-10-20 | Uniqlo Vietnam Careers | 🔥 HÀNH TRÌNH CHINH PHỤC VỊ TRÍ UNIQLO MANAGEMENT CANDIDATE 2027​ Với vị … | 3/2/0/2 | https://facebook.com/61594851897030/posts/pfbid02vF39NG43xgTYb1CNUZiQDTzFCrk853KVQfYm7SinDkr2Wq28HXEGKEp46qQhn4eJl/ |
| 2026-10-22 | Uniqlo Vietnam Careers | UNIQLO ĐÀO TẠO VÀ PHÁT TRIỂN CÁC UNIQLO MANAGEMENT CANDIDATE NHƯ THẾ NÀO… | 1/0/0/0 | https://facebook.com/61594851897030/posts/pfbid0xF27NiUsKdfLtU8X6DKcJczYVEmxFZxneQgtbsieCsLSMQV6Hbm5G3j43bkqKJcyl/ |
| 2026-10-23 | Uniqlo Vietnam Careers | TỪ TRIẾT LÝ LIFEWEAR ĐẾN TƯ DUY CỦA MỘT NHÀ LÃNH ĐẠO Với UNIQLO, tinh th… | 1/1/0/1 | https://facebook.com/61594851897030/posts/pfbid0iKr94oEbjwDVqAxJog784Te4So9Jq1nwXon6xBEqteGux6EuvQnZsEXfVAQp6K9tl/ |
| 2026-10-26 | Uniqlo Vietnam Careers | 🔥 CÙNG UNIQLO TIẾP NỐI HÀNH TRÌNH VƯƠN XA​ Hơn 40 năm qua, UNIQLO không … | 1/1/1/0 | https://facebook.com/61594851897030/posts/pfbid02b78ovYgWwcontU8cyCfUbkk25fgQHuNaMUFMf34iNXjwQshXP3rJvbmYocMecZkQl/ |
| 2026-10-27 | Uniqlo Vietnam Careers | #WhatUMCsays - DÙ CHƯA CÓ NHIỀU KINH NGHIỆM, NHƯNG TẠI UNIQLO ĐÓ KHÔNG P… | 2/1/1/0 | https://facebook.com/61594851897030/posts/pfbid02HuPgcyRXMiNbE5HZ2iN55Wvvb8KGX7euYhKX8u2h7WnKkF5m5vHvpmzVxUA7GuKJl/ |
| 2026-10-28 | Uniqlo Vietnam Careers | #WhatUMCsays - NĂNG LỰC LÃNH ĐẠO ĐƯỢC RÈN GIŨA QUA CÔNG VIỆC THỰC TẾ TẠI… | 0/0/0/0 | https://facebook.com/61594851897030/posts/pfbid027WzK54JgUEnfwqm5bUdpbXoRu1MW1HTQyv4oHuep3ZvsZyHmQNf88ZrJFh1QawQLl/ |
| 2026-11-01 | Uniqlo Vietnam Careers | UNIQLO XIN CHÀO! CÙNG CƠ HỘI TRỞ THÀNH NHÂN VIÊN CỬA HÀNG TRÊN TOÀN QUỐC… | 8/8/5/3 | https://facebook.com/61594851897030/posts/pfbid0b8SszCdyWqkNSUmNknKMxKe3x4kcnZsGQzJBgc3ZghpPHX79UT4HosGYG8f485brl/ |
| 2026-11-02 | Uniqlo Vietnam Careers | 📢LỊCH TRÌNH HỘI THẢO UNIQLO INFORMATION SESSION 2027 - LEAD FROM DAY ONE… | 0/0/0/0 | https://facebook.com/61594851897030/posts/pfbid0KPn7KjxWy6Hy472G8cGvxcopeBU72TT9m2Y4b9BFcr56gMsfgH9L7k3pJtoFRKuFl/ |
| 2026-11-03 | Uniqlo Vietnam Careers | 📢 TẠI SAO THAM DỰ BUỔI HỘI THẢO LÀ BƯỚC BẮT BUỘC KHI ỨNG TUYỂN UNIQLO MA… | 0/0/0/0 | https://facebook.com/61594851897030/posts/pfbid02DXv38agccPXPMKfK6hfZaYsXEjmZWMZLBXy5tc7kPGLaBxJHvSCCYXxntuqQS4Qol/ |
| 2026-11-04 | Uniqlo Vietnam Careers | 📣 GÓC HỎI & ĐÁP CÙNG UMC - UNIQLO MANAGEMENT CANDIDATE​ GIẢI ĐÁP NHỮNG T… | 1/0/0/0 | https://facebook.com/61594851897030/posts/pfbid09mH4E4bySrSHAJLQsuP7n8mbzgcZkCG6HSHJqefE2d8BwN81QdahCkkSjnToPy5tl/ |
| 2026-11-05 | Uniqlo Vietnam Careers | 💡 4 BÍ QUYẾT GIÚP BẠN HOÀN THIỆN ĐƠN ỨNG TUYỂN UNIQLO MANAGEMENT CANDIDA… | 0/0/0/0 | https://facebook.com/61594851897030/posts/pfbid02pEskz9xYKZEQDwyTTr6ZjevsHA13ANmHumCGEp6cguprM4XfyVYiS2Jmez83yFWjl/ |
| 2026-11-06 | Uniqlo Vietnam Careers | HÀNH TRÌNH PHÁT TRIỂN VÀ LAN TỎA GIÁ TRỊ CÙNG UNIQLO TRÊN KHẮP VIỆT NAM … | 0/1/1/0 | https://facebook.com/61594851897030/posts/pfbid02qbHhqfritRTGUPbsTP5FwNk4pMJRiHNkVxFZBGAudpZKuLYSoXkiniV4jijvaD1Sl/ |
| 2026-11-10 | Uniqlo Vietnam Careers | 🌟 LEAD FROM DAY ONE - TINH THẦN UNIQLO ĐANG TÌM KIẾM Ở THẾ HỆ LÃNH ĐẠO T… | 0/0/0/0 | https://facebook.com/61594851897030/posts/pfbid02cwiyYMJZ2e7fMcuYZhTuro2jejPpwexRhh4C8Npoz6ByjYZMEjGNs6GC374NFVozl/ |
| 2026-11-11 | Uniqlo Vietnam Careers | 🌟 HÀNH TRÌNH 8 NĂM ĐỒNG HÀNH VÀ PHÁT TRIỂN CÙNG UNIQLO​ Hơn 8 năm đồng h… | 0/0/0/0 | https://facebook.com/61594851897030/posts/pfbid08fPZHW5pMPAkb2zYXFWEuJnQXUcPvWEeGxNuZXLtxix4QvDzuSkNooJ9MQUstrLKl/ |
| 2026-11-12 | Uniqlo Vietnam Careers | 🌟 VÌ SAO UNIQLO LÀ MÔI TRƯỜNG LÝ TƯỞNG ĐỂ PHÁT TRIỂN SỰ NGHIỆP TRONG NGÀ… | 0/0/0/0 | https://facebook.com/61594851897030/posts/pfbid02agLx2YMgCbRA5dPPFeSMfLUQeXMxTpVBCN1bZwvemEpvpqdL2mQuAaD4AfgyWorwl/ |
| 2026-11-16 | Uniqlo Vietnam Careers | 📣 [CÒN 7 NGÀY] ĐỂ ỨNG TUYỂN UNIQLO MANAGEMENT CANDIDATE 2027!​ Sau gần m… | 0/0/0/0 | https://facebook.com/61594851897030/posts/pfbid02JLQEicu1nzrAsMoPBAUvKbKZGrwqp5acRBXYbHdpZ5KsS9jhmf36FzpyVTxv8gSkl/ |
| 2026-11-17 | Uniqlo Vietnam Careers | 🎯 NẮM NGAY 5 BÍ QUYẾT GHI ĐIỂM TẠI VÒNG PHỎNG VẤN UNIQLO MANAGEMENT CAND… | 0/0/0/0 | https://facebook.com/61594851897030/posts/pfbid0rfRwZSqkQPJeLAYVnxs2H3s6e9pRjKvnWgM7oxk1jy5SorSUWARxarvgo43jZfR5l/ |
| 2026-11-17 | Uniqlo Vietnam Careers | UNIQLO MANAGEMENT CANDIDATE 2027 CÓ GÌ NỔI BẬT?​ UNIQLO Management Candi… | 0/0/0/0 | https://facebook.com/reel/1181814491191308/ |
| 2026-11-17 | Uniqlo Vietnam Careers | UNIQLO VỚI UNIQLO MANAGEMENT CANDIDATE QUA GÓC NHÌN CỦA CÁC UMC MÙA TRƯỚ… | 0/0/0/0 | https://facebook.com/reel/1654076706362989/ |
| 2026-11-18 | Uniqlo Vietnam Careers | 🌟 [CÒN 5 NGÀY] ĐỪNG BỎ LỠ CƠ HỘI TRỞ THÀNH NHÀ LÃNH ĐẠO TƯƠNG LAI CÙNG U… | 1/1/1/0 | https://facebook.com/61594851897030/posts/pfbid0FHvE96WH92xY3A23kBg4h65L4ri1LfagpNUh7DYVuQWkpmaGyUo4DZFfmgAf9Vufl/ |
| 2026-11-20 | Uniqlo Vietnam Careers | 📣 [CÒN 3 NGÀY] UNIQLO MANAGEMENT CANDIDATE 2027 SẮP ĐÓNG ĐƠN!​ Chỉ còn 7… | 1/1/0/1 | https://facebook.com/61594851897030/posts/pfbid0ywXa6ktgYuKXkN27JC431CXuLktGsywxPZLqkd6jHcvuSDYWZrYTqNXNoWjx69AYl/ |
| 2026-11-20 | Uniqlo Vietnam Careers | CÒN 3 NGÀY ĐỂ TRỞ THÀNH NHÀ LÃNH ĐẠO TOÀN CẦU TẠI UNIQLO​ Hãy nắm bắt ng… | 0/0/0/0 | https://facebook.com/reel/1530592152229196/ |
| 2026-11-22 | Uniqlo Vietnam | 🚨 [CÒN 1 NGÀY] CƠ HỘI BẮT ĐẦU SỰ NGHIỆP VỚI UNIQLO MANAGEMENT CANDIDATE … | 0/0/0/0 | https://facebook.com/100064696175719/posts/pfbid0D78EhoFwJdGmjtRNDz3kdb3SgW4Bobxm1gHGydxophPihdi63gqYZgSyCdV4PYAdl/ |
| 2026-11-22 | Uniqlo Vietnam Careers | 🚨 [CÒN 1 NGÀY] CƠ HỘI BẮT ĐẦU SỰ NGHIỆP VỚI UNIQLO MANAGEMENT CANDIDATE … | 0/0/0/0 | https://facebook.com/61594851897030/posts/pfbid02GGbdnHxFNVSKNqqw1knw7hGPWPi9unx7tphSzzgP8xNxBhprsLisyVDq7ZNtnbDZl/ |
| 2026-11-24 | Uniqlo Vietnam Careers | 📢 GIA HẠN THỜI GIAN ỨNG TUYỂN UNIQLO MANAGEMENT CANDIDATE 2027 ĐẾN 26/11… | 0/0/0/0 | https://facebook.com/61594851897030/posts/pfbid0ZzGN1PGYvNAsZyFsA2QrwYeb1mcZpjav3MJvEQWeYaruivyBPgtYLE7o9MHz8FVfl/ |
| 2026-11-25 | Uniqlo Vietnam Careers | THÔNG BÁO VỀ CÁC KÊNH TUYỂN DỤNG CHÍNH THỨC CỦA UNIQLO Thân gửi các bạn … | 0/0/0/0 | https://facebook.com/61594851897030/posts/pfbid02C7MPjN6zmKgaaUn3SaMeFftD7cRAT9EmcRE7sHUenRYbC5K7qoDJC37dy4YvcRZal/ |
| 2026-11-25 | Uniqlo Vietnam Careers | UNIQLO xin cảm ơn tất cả các bạn sinh viên Đại học Ngoại Thương (FTU) Hà… | 0/0/0/0 | https://facebook.com/61594851897030/posts/pfbid0Gd2AQBMAZwdyy9mDgVeg9KtXQdbhLL7tZT3iyWNhAQdtuNru9VJ65811Vjq8ySg5l/ |
| 2026-11-26 | Uniqlo Vietnam Careers | 🚨 LAST CALL! CƠ HỘI CUỐI CÙNG ỨNG TUYỂN UNIQLO MANAGEMENT CANDIDATE 2027… | 0/0/0/0 | https://facebook.com/61594851897030/posts/pfbid0a1uNkRbAr4nWtU9YqrGwxR6JGy6nMC5XW2uku3aGTM2XHBrXw3pZrrUnFdineoXrl/ |
| 2026-12-02 | Uniqlo Vietnam Careers | TUYỂN DỤNG KHỐI VĂN PHÒNG TẠI UNIQLO VIỆT NAM ​ Kỹ sư Thi công Cửa hàng … | 0/0/0/0 | https://facebook.com/61594851897030/posts/pfbid0NWjqCKuySGCXcVfJiufymmz3qsr5fsGMNwf7VgZ62b46MYVymX1QxWccBWizgJKxl/ |
| 2026-12-05 | Uniqlo Vietnam Careers | 🌏 CHÍNH THỨC KHỞI ĐỘNG GLOBAL MANAGEMENT PROGRAM 2027​ Bước đầu giúp bạn… | 0/0/0/0 | https://facebook.com/61594851897030/posts/pfbid02iq1JogrGBehBHPGm4u8iPUL3RTRFdwB3HCbGHe89HLvJr9BSin1QeV6HnfC4vE2il/ |
| 2026-12-09 | Uniqlo Vietnam Careers | 💬 “Làm sao để ứng tuyển Nhân viên cửa hàng tại UNIQLO Việt Nam?”​ Đây là… | 3/3/3/0 | https://facebook.com/61594851897030/posts/pfbid02ZA6xA2AsvMhsfLjFUbthP8MLAZXxDNPkFtRMx7tkysUQttFVnNpwMQeDnAmbwU5wl/ |
| 2026-12-12 | Uniqlo Vietnam Careers | UNIQLO Việt Nam chia sẻ về môi trường làm việc và triển vọng nghề nghiệp… | 0/0/0/0 | https://facebook.com/61594851897030/posts/pfbid022PW1kE3hS4jCtgcwtMRsw7av8mRf6CRbFH79S1pjzhYNUozr9kMLvi2j1n4LJMDnl/ |

## Post đã liệt kê nhưng ngoài phạm vi tuyển dụng (chỉ khai trương/khuyến mãi, caption không có thông tin tuyển dụng) - đã đọc để kiểm tra, thu 0
Tổng 19 post, 442 comment đã đọc, thu 0, loại toàn bộ (khách mua hàng/tag tên/emoji/hỏi khai trương; comment việc làm gần như không có, 1 comment hỏi đủ nhân viên chưa dưới post ưu đãi khai trương Hạ Long 2026-11-01 không lấy vì post không phải post tuyển dụng).
| Ngày | Page | Caption | Khai báo/Đọc | URL |
|---|---|---|---|---|
| 2024-12-16 | Uniqlo Vietnam | KHAI TRƯƠNG UNIQLO VINCOM BIÊN HÒA - THÊM LOẠT ƯU ĐÃI TỪ CÁC THƯƠNG HIỆU… | 21/21 | https://facebook.com/100064696175719/posts/pfbid02bELsBvVeDVdLammkRARPgsnbZqEzM96ks8M35TatHhXQLLNsWakqjDCMsWy4s8G5l/ |
| 2025-02-12 | Uniqlo Vietnam | ✨CÙNG CHÀO ĐÓN CỬA HÀNG MỚI: UNIQLO VINCOM THẢO ĐIỀN - KHAI TRƯƠNG VÀO 1… | 39/22 | https://facebook.com/100064696175719/posts/pfbid02ooeZZLcbs795qp4BE1f9gUyX4ifgbp3W57vxkyxNyJSdCDi65S5MTcBEdQScCoRzl/ |
| 2025-03-28 | Uniqlo Vietnam | CỬA HÀNG UNIQLO ĐẦU TIÊN TẠI MIỀN TRUNG CHÍNH THỨC KHAI TRƯƠNG TẠI AEON … | 15/11 | https://facebook.com/100064696175719/posts/pfbid022r9Z9gChxDtQ5efU8BAah7NgjJCQzu2iz68HeP6GHuFNddgbrNfjt7DYiBNuLbbzl/ |
| 2025-09-25 | Uniqlo Vietnam | ✨UNIQLO VINCOM LÊ VĂN VIỆT SẼ CHÍNH THỨC MỞ CỬA VÀO NGÀY 10.10.2025✨ *Th… | 64/50 | https://facebook.com/100064696175719/posts/pfbid0dPia7oq5Qxq3RjHAHSYMCAg4xPWG6WuCfwHAGjJCkJsN7Lwc2n7Anbz6qBrJXZxml/ |
| 2025-09-29 | Uniqlo Vietnam | ✨ ƯU ĐÃI ĐẶC BIỆT MỪNG KHAI TRƯƠNG UNIQLO VINCOM LÊ VĂN VIỆT ✨ Các hoạt … | 32/30 | https://facebook.com/100064696175719/posts/pfbid02fgJDNdBK2HBGA6hwMnEgGxWuvcXjKWYH2Q31F7Q2mGPKn1bF7HVMtjPcCzQoyBAnl/ |
| 2026-03-13 | Uniqlo Vietnam | ✨UNIQLO HANOI CENTRE SẼ CHÍNH THỨC KHAI TRƯƠNG VÀO NGÀY 27.03.2026 ✨ Với… | 37/37 | https://facebook.com/100064696175719/posts/pfbid0Jey5q4TmDA5wprSLWcfrMfr9Vo2XqSs37fYmfG6MjKsRChYUxJxMXu3LNH1eN5kMl/ |
| 2026-03-18 | Uniqlo Vietnam | HÀ NỘI ƠI! NHẬN NGAY ƯU ĐÃI ĐẶC BIỆT CHÀO ĐÓN UNIQLO HANOI CENTRE ✨ Cùng… | 78/75 | https://facebook.com/100064696175719/posts/pfbid027UFxVzSKG98dJgTGbYGYtHBQtp2TGtfxbUYDFfdTY6h1zPhnefe2aKcYHervDxtAl/ |
| 2026-03-24 | Uniqlo Vietnam | CHÀO ĐÓN UNIQLO HANOI CENTRE – KHÔNG GIAN MUA SẮM MỚI GIỮA LÒNG THỦ ĐÔ T… | 50/48 | https://facebook.com/100064696175719/posts/pfbid0qxhGLcgiHKcRwbpw5JFidBRn3qBfoyaCC4uwtKdAAfeeTNEJk8aD1aCkG2ZyDNBxl/ |
| 2026-03-27 | Uniqlo Vietnam | UNIQLO HANOI CENTRE CHÍNH THỨC KHAI TRƯƠNG – GHÉ NGAY HÔM NAY 🎉 Cửa hàng… | 32/26 | https://facebook.com/100064696175719/posts/pfbid0wHegHxq8dyKastgybZwysDmm7hj9CrpyU2BYnjobmRYHknWn1Ntda3N4YHpf6y6Xl/ |
| 2026-06-12 | Uniqlo Vietnam | CHÀO ĐÓN CỬA HÀNG UNIQLO ĐẦU TIÊN TẠI ĐÀ NẴNG VÀO 03.07.2026 🌊Mùa hè này… | 18/14 | https://facebook.com/reel/1062742559746268/ |
| 2026-09-23 | Uniqlo Vietnam | ️🎉CHÀO ĐÓN CỬA HÀNG UNIQLO ĐẦU TIÊN TẠI THÀNH PHỐ THANH HÓA VÀO NGÀY 15.… | 14/11 | https://facebook.com/reel/1455293536505724/ |
| 2026-10-08 | Uniqlo Vietnam | 🔥THANH HOÁ ƠI! ĐỪNG BỎ LỠ CÁC ƯU ĐÃI KHAI TRƯƠNG VÀO 15.10 TỚI Cùng cập … | 27/22 | https://facebook.com/100064696175719/posts/pfbid02xGSPt8PmxgX38rqPeasw7f62h8SKjiMtau9QVkGv7cEtzbBG9bMKNs6gsZti2xrCl/ |
| 2026-10-15 | Uniqlo Vietnam | CÙNG NHÌN LẠI NHỮNG KHOẢNH KHẮC BUỔI SÁNG KHAI TRƯƠNG CỬA HÀNG UNIQLO ĐẦ… | 6/5 | https://facebook.com/100064696175719/posts/pfbid02GR7he6pfnPqTYCvuRNmkVN1eMwAMspvmxWQD8hWWKLpRpz5mJ6JRq9FA2LqFNvudl/ |
| 2026-10-19 | Uniqlo Vietnam | 🔥 CHÀO ĐÓN CỬA HÀNG UNIQLO AEON MALL HẠ LONG VÀO 11.11 📍Cập nhật thông t… | 19/15 | https://facebook.com/100064696175719/posts/pfbid0oET2ex5H5Aqe26EeknUmFDbBiE96TyASQCrCgcn2Z14UWmUVH7vqHSVmQ6GJxeA9l/ |
| 2026-10-23 | Uniqlo Vietnam | 🎉HẠ LONG ƠI, UNIQLO SẮP CẬP BẾN RỒI ĐÂY! UNIQLO sẽ chính thức khai trươn… | 8/8 | https://facebook.com/reel/3539903969514400/ |
| 2026-10-28 | Uniqlo Vietnam | HẠ LONG ƠI, CÙNG ĐẾM NGƯỢC NGÀY UNIQLO CHÍNH THỨC CẬP BẾN! 🎊 📍Cập nhật t… | 9/8 | https://facebook.com/reel/3354614648059088/ |
| 2026-11-01 | Uniqlo Vietnam | 📣HẠ LONG ƠI, ĐỪNG BỎ LỠ CÁC ƯU ĐÃI KHAI TRƯƠNG VÀO NGÀY 11.11 SẮP TỚI! 📌… | 24/21 | https://facebook.com/100064696175719/posts/pfbid02ANSc26jExAtNhG151r2abCAaEii2juyNKTLoiFXBpa9bXgzCfSsTfhd7LNDeGPY3l/ |
| 2026-11-10 | Uniqlo Vietnam | ⏰CHƯA ĐẦY 24 GIỜ NỮA, CÙNG ĐÓN CHỜ CỬA HÀNG UNIQLO AEON MALL HẠ LONG MỚI… | 15/12 | https://facebook.com/100064696175719/posts/pfbid02DkuoghVo65B47hczPGEE9GKd1eKgByg1JWE7j4MRfhTyqAGPe3R2LkYrxdkf5CCMl/ |
| 2026-11-11 | Uniqlo Vietnam | 📸 NHỮNG KHOẢNH KHẮC ĐÁNG NHỚ TRONG NGÀY KHAI TRƯƠNG CÙNG UNIQLO AEON MAL… | 10/6 | https://facebook.com/100064696175719/posts/pfbid0riVGqtLLZLCTL1Lma2DsWSMUaqrEiohou8svDLJx2zTnSq3gDUYsvTkJjWSteAjol/ |

## Lý do loại (gộp, post in-scope)
- Tag tên thuần / emoji / "." / "ứng tuyển ạ" thuần: phần lớn comment UMC và post part-time.
- Khách mua hàng/khai trương/khuyến mãi, đặc biệt 3 post công bố store (Đà Nẵng/Hạ Long/Thanh Hóa: 590 comment đọc, thu 1).
- Trùng ý y hệt chưa nhận email/kết quả: giữ các wording khác nhau theo post/ngày, loại bản lặp cùng ý trong cùng post.
- Spam copy JD dưới post Hạ Long 2026-07-26; comment truyền thông đại học kèm email cá nhân dưới post UMC 2026-10-14 (không đưa PII vào CSV); hỏi vị trí marketing ngoài store staff; comment chương trình thực tập sinh nhí 2026-06-09 (phụ huynh/khách, không phải ứng viên store staff).
- Đã có trong carryover: 7 comment nêu ở phần Kết quả.

## Nguồn không truy cập được / giới hạn
- Reply dưới comment (reply_count>0, gồm reply của page) không đọc được qua facebook-cli post comments read (chỉ top-level, không có option replies); verbatim chỉ lấy top-level.
- Số comment đọc được thấp hơn số khai báo ở nhiều post (vd part-time 99 khai báo/89 đọc, Thanh Hóa 372/352, Hạ Long 177/158): comment ẩn/xóa hoặc không trả về qua connector, không suy đoán nội dung phần thiếu.
- Không có post tuyển store cụ thể miền Bắc (Aeon Long Biên/Hà Đông/Hải Phòng) trên 2 page trong kết quả liệt kê 12/2024-12/2026; tuyển store cụ thể xuất hiện trên TopCV/Pasona/group, ngoài phạm vi lane này.
- social.search authors="Uniqlo Vietnam Careers" (không @handle) trả 0; phải dùng @uniqlovietnamcareers. browser.search site:facebook.com trả nhiều kết quả không thuộc 2 page.

## QA
- CSV 19 cột đúng thứ tự schema v1.1, id để trống, batch_id FBU1-FBU62, url permalink comment_id, date là ngày comment, verbatim nguyên văn teencode (chỉ thay tag tên bằng [ẩn]).
- Region chỉ Bắc (xác nhận)/Bắc (suy đoán)/Nam/Không rõ; region_evidence ghi riêng; không suy vùng từ giọng.


# === full-threads-viral-b1-log.md ===
# Full Threads viral - batch 1 log (2026-12-14)
Worker lane THREADS VIRAL. Read-only, không post/reply/like, không mở profile. Raw+tag, không insight. 429: KHÔNG gặp.

## id40
- URL: https://www.threads.com/@minh881561/post/DdS8njlCceC
- Tổng replies thấy được: direct_reply_count 290 (search verify 2026-12-14); fetch-post-comments total_count 278. Chênh 12 chưa rõ nguyên nhân (có thể reply lồng/ẩn), ghi cả hai số, không suy.
- Đã đọc: 150 replies đầu theo sort asc (3 trang x 50, 2026-09-14 22:23 đến 2026-09-15 09:21 ICT).
- Thu: 52 mention mới. Loại trong 150 đã đọc: 98 (đồng ý/tag/emoji/hỏi link thuần/spam/trùng carryover/chủ đề mua hàng thuần/câu hỏi logistics thuần không kèm ý kiến).
- Chưa đọc cho batch 2: 128 replies theo total_count 278 (278-150), hoặc 140 theo direct_reply_count 290. Cursor trang 3 đã dùng hết ở reply cuối 2026-09-15 09:21; batch 2 cần fetch lại 3 trang asc rồi đi tiếp, hoặc fetch desc từ mới nhất - lưu ý dedupe theo url với file này + full-carryover.csv.
- Cap: 52/60 mention cho thread này; batch 2 tối đa thêm 8 mention từ id40 nếu giữ cap cứng 60/thread.

## id44
- URL: https://www.threads.com/@eriiju2222/post/DXV7SHsk_vK
- Tổng replies thấy được: 15 (fetch-post-comments total_count 15, khớp pilot).
- Đã đọc: 15/15 (1 trang asc).
- Thu: 4 mention mới. Loại: 11, gồm 2 đã có trong full-carryover.csv (DXV9EPsAaJI đau chân 10-12h; DXXK00AkzWr combo đau người/mệt đầu), còn lại tag/cảm ơn/hỏi kể/spam tuyển editor (có SĐT, đã loại, không ghi vào CSV).
- Chưa đọc cho batch 2: 0.

## id33-gốc
- Pilot id33 là ảnh chụp bài Threads "GÓC KHUẤT NHÂN VIÊN UNIQLO" đăng lại trên Facebook (2026-10-21), không có url Threads gốc trong pilot.
- Đã tìm thread gốc, KHÔNG tìm thấy: threads-cli search 5 query ("góc khuất nhân viên UNIQLO 16-17k steps", "7749 cmt Uniqlo store staff", "GÓC KHUẤT NHÂN VIÊN UNIQLO", "offer store staff Uniqlo kinh nghiệm 1 năm retail", "16-17k steps Uniqlo"), social.search platform threads 3 query, browser.search 1 query exact phrase. Kết quả trả về đều không khớp verbatim pilot.
- Tổng replies thật: KHÔNG verify được vì chưa xác định được thread gốc. Thu: 0. Chưa đọc: toàn bộ, chờ batch 2/parent cấp url gốc hoặc thử route khác.
- Lưu ý: không lấy thread gần giống thay thế (vd thread 10k bước, thread lộ trình thăng tiến) để tránh gán nhầm id33.

## Tổng batch 1
- Thu mới: 56 mention (id40: 52, id44: 4, id33-gốc: 0). Trong cap: mỗi thread <=60, tổng 56 <=150, đạt target 55-70.
- Batch 2 còn dư cap tổng tối đa 94 mention, nhưng id40 chỉ còn tối đa 8 theo cap/thread; phần còn lại phụ thuộc tìm được id33-gốc (tối đa 60) - nếu không tìm được, tổng lane tối đa thêm 8.
- Dedupe: đối chiếu url+verbatim với full-carryover.csv (66 dòng) - 0 trùng trong 56 dòng thu.
- Region: chỉ ghi khi có bằng chứng trong thread; không mở profile, không suy từ giọng/username.
- PII: không ghi tên/handle/profile link vào CSV; verbatim giữ nguyên văn, không có SĐT/email trong các dòng thu.


# === full-review-b1-log.md ===
# Source log - REV1 (Review location batch 1) - 2026-12-14

Thu 39 mention mới: Bắc 21, Nam 16, Không rõ 2 (5%). Brand: Circle K 12, Aeon 11, Starbucks 9, Highlands 3, Winmart 2, Decathlon 2. UNIQLO/MUJI/Zara/H&M: 0 mới đạt chuẩn location+date (xem dưới).
Cách lấy location: trường location nguyên văn trên review; với Note8 dùng thêm trang lọc tỉnh (provinceId=3 Hà Nội, provinceId=4 Hồ Chí Minh) - review nằm trong bộ lọc thì region_evidence ghi rõ dạng này, context_note ghi tiêu đề review để định vị trên trang (Note8 không có permalink từng review trong bản fetch).

## Theo brand x site

### UNIQLO
- Indeed vn.indeed.com/cmp/Uniqlo/reviews + query "site:vn.indeed.com/cmp/Uniqlo/reviews Uniqlo Hà Nội": thấy 5 review VN. Trong cửa sổ date: 06/12/2026 (không location), 30/03/2026 manager Ho Chi Minh City, 16/01/2026 (không location) - cả 3 đã có trong carryover (C1/C2/C3). Thu mới 0, loại 3 trùng + 2 ngoài date (2023, 2020).
- Glassdoor query "Uniqlo Ho Chi Minh City OR Hanoi 2025 2026": 1 review HCM (Uniqlo Vietnam 3 years) đã có carryover C6. Thu mới 0.
- Note8: không tìm thấy trang review UNIQLO/Fast Retailing retail (chỉ job production management - loại production).

### MUJI
- Note8 Muji Retail (Việt Nam) 6 review: HN 30/03/2026 + HCM 19/01/2025 đã có carryover C10/C11; còn lại 2023 trở về trước. Thu mới 0.
- Glassdoor MUJI Hanoi "Good benefit" đã có carryover C9. Thu mới 0.

### Aeon
- Note8 AEON MALL: trang tổng 86 review; lọc Hà Nội (provinceId=3) 20 review, đọc hết: thu 10 Bắc (25/05/2026-31/12/2024), loại: 1 trùng carryover C12 (01/06/2026), office/intern/không T7-CN 5, ngoài date 3 (2023), generic/khó xác định vai trò bán hàng 1 (25/02/2025 lương cứng thấp).
- Note8 lọc Hồ Chí Minh (provinceId=4): trang không mở được (fetch lỗi 1 lần, không retry theo quy tắc tool). Nam Aeon bù bằng Glassdoor.
- Glassdoor AEON Sales: thu 1 Nam (Sales, Former employee, Ho Chi Minh City, 28/08/2026); các review còn lại ngoài VN (Petaling Jaya, Hong Kong) loại.
- Indeed Aeon Việt Nam: review có location đều 2018-2020, ngoài date. Thu 0.

### Decathlon
- Glassdoor Decathlon Ho Chi Minh City (69 review, bản fetch mất date/vị trí): thu 1 Nam, low_confidence=date; ngữ cảnh.
- Glassdoor Q&A Decathlon: thu 1 Bắc (Former employee, Hanoi, "best human company"), date không hiện, low_confidence=date; ngữ cảnh.
- Indeed Decathlon VN: review HCM đều production/quality/operation office hoặc ngoài date. Thu 0. Note8: không có trang review Decathlon VN.

### Zara / H&M
- Glassdoor/Indeed/Note8 query Zara, H&M Vietnam Hanoi/Ho Chi Minh sales: không thấy review nhân viên tại VN trong cửa sổ date (toàn ngoài VN hoặc tin tuyển dụng). Thu 0 cả hai brand.

### Starbucks (bù vùng)
- Note8 Starbucks Việt Nam 49 review; lọc Hà Nội 10 review: thu 5 Bắc trong date, loại 5 ngoài date (2024-05 trở về trước, gồm bản GL dịch máy). Lọc Hồ Chí Minh 37 review: thu 4 Nam, loại: IT/office 3 (01/04/2026 System Admin, 23/03/2026 IT Supervisor, 02/03/2026 khối văn phòng), trùng verbatim với bản HN 10/04/2025 1 (01/03/2025), ngoài date còn lại.
- Indeed Starbucks VN: HN 07/04/2026 + HCM 31/03/2026 đã có carryover C15/C16. Thu mới 0.

### Circle K (bù vùng)
- Note8 Vòng Tròn Đỏ 43 review; lọc Hà Nội 7: thu 3 Bắc, loại 4 ngoài date. Lọc Hồ Chí Minh 35: thu 9 Nam, loại: trùng carryover 2 (03/03/2026 C?/D8, 21/01/2026 D9), office/thiết kế-thi công/phối hợp nhà phân phối 4, review quá mỏng "Tạm Tạm tạm" 1, ngoài date còn lại.
- Indeed Circle K VN: review có location HN/HCM đều 2024-10 trở về trước (ngoài cửa sổ) hoặc không location. Thu 0.

### Highlands (bù vùng)
- Note8 Highlands Coffee 19 review; lọc Hà Nội 2 review đều 2023 (không render nội dung). Thu: 1 Nam (nội dung nhắc chi nhánh CM q7), 2 Không rõ (không trường location, nội dung F&B phục vụ rõ), loại office/intern/thực tập và ngoài date còn lại. Indeed Highlands HN đều 2019 trở về trước.

### Winmart (bù vùng)
- Note8 VINMART+ JSC 5 review; lọc Hà Nội 3: thu 2 Bắc trong date, loại 1 ngoài date (2023).

## Trang không mở được / giới hạn
- Note8 Aeon lọc Hồ Chí Minh (?provinceId=4): fetch lỗi, không retry; Aeon Nam chỉ có 1 từ Glassdoor.
- Glassdoor bản fetch thường mất date/vị trí từng review (Decathlon HCM, Q&A) - 2 dòng này low_confidence=date; ngữ cảnh.
- Note8 không có permalink từng review trong bản fetch: url = trang lọc tỉnh + tiêu đề review trong context_note.
- Hải Phòng: không thấy review nào có location Hải Phòng ở các brand/site trên trong cửa sổ date.


# === full-nam-search-b1-log.md ===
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


# === full-review-b2-log.md ===
# Full review b2 (REV2) - lane review location Bắc mở rộng

Ngày thu: 2026-12-14. Chỉ raw + tag, không insight.
Tiêu chí: chỉ mention Bắc mới, góc ứng viên/nhân viên retail/F&B/convenience (store staff/phục vụ/bán hàng), date 12/2024-12/2026, location tỉnh Bắc hiện rõ trên review (Hà Nội/Hải Phòng/Bắc Ninh/Hải Dương/Quảng Ninh/Thái Nguyên/Hạ Long/Bắc Giang). Loại office/production/kho, loại vai trò không xác định được là store staff. Cấm suy vùng từ giọng/từ địa phương. PII ẩn bằng [ẩn] (batch này không có PII cần ẩn).
Logistics: 0 dòng.

## Kết quả

- Thu: **12 dòng**, tất cả `Bắc (xác nhận)`, tất cả **Hà Nội**. Không thu được dòng nào location Hải Phòng/Bắc Ninh/Hải Dương/Quảng Ninh/Thái Nguyên/Hạ Long/Bắc Giang đạt chuẩn date + store staff.
- Dưới ước tính 30-50: nguồn cạn thật, không độn (xem mục loại/không truy cập bên dưới).
- Brand (9): FPT Long Châu 3, Golden Gate Group 2, MediaMart 1, WinMart (WinCommerce) 1, CellphoneS 1, PNJ 1, ACFC 1, Thế Giới Di Động 1, Cộng Cà Phê 1.
- Sentiment: Tiêu cực 7, Tích cực 5.
- Nguồn: 100% Note8. Indeed/Glassdoor không ra review Bắc dùng được (xem dưới).
- Dedupe: so url + verbatim chuẩn hoá với 295 dòng hiện có trong các `full-*.csv` (carryover, fb-uniqlo-b1, threads-viral-b1, review-b1, nam-search-b1, voz-b2): 0 trùng.

## Phương pháp / query

- Đường đi chuẩn: search `"<brand>" "Trang nhà tuyển dụng" reviews note8.vn` ra trang `tong-quan/<slug>-<id>`, mở trang, theo outlink chữ "đánh giá" tới `danh-gia-dn/<slug>-<id>`. Một số trang `viec-lam-dn` có outlink "Xem thêm" dẫn tới danh-gia.
- Trang `muc-luong-dn/<slug>-<id>?career=...` liệt kê review theo vị trí, hiện vai trò + location (dùng cho PNJ).
- Snippet trang `viec-lam-dn` hiện dạng "★ <vai trò> tại <tỉnh>" + tiêu đề review (dùng xác nhận role/location cho ACFC vì trang danh-gia fetch cụt; dòng REV2-08 ghi `low_confidence = ngữ cảnh`).
- Query ngược location: `site:note8.vn/danh-gia-dn <brand> "Hải Phòng"` và các biến thể "tại Hải Phòng/Bắc Ninh/Quảng Ninh/Thái Nguyên" - không ra review store Bắc dùng được.
- Indeed: `site:vn.indeed.com Aeon Vietnam reviews Hanoi` 0 kết quả; review Indeed Lotteria Hà Nội đều 2019-2020, ngoài cửa sổ.
- Glassdoor: Decathlon kết quả toàn nước khác, không ra review Hà Nội dùng được; Yody 7 review không date/location trong snippet.

## Quy tắc lọc đã áp

- Vai trò không xác định được là store staff (nội dung generic, có thể office) thì loại, không lấy kèm low_confidence để độn số. Áp nhất quán cho CellphoneS/Long Châu/Golden Gate/Canifa.
- **Bộ lọc tỉnh Note8 chưa xác minh độ tin**: bản lọc Golden Gate `?provinceId=3` (42 review) chứa cả review không hiện trường location. Chưa chứng minh được filter loại review không-location hay cho qua tất cả. Quyết định bảo thủ: chỉ lấy review hiện rõ "Nhân viên hiện tại/cũ Hà Nội" hoặc snippet vai trò + location. 4 review phục vụ Golden Gate không-location trong bản lọc bị loại vì lý do này (07/04/2026 "Nhân viên phục vụ GG" 5.0; 23/03/2026 khối nhà hàng 2.0; 21/04/2025 đứng nhiều 25k/h 3.0; 19/03/2025 vận hành nhà hàng 1.0).
- Lưu ý cho batch sau: 21 dòng review b1 ghi region "Bắc" dựa trên bộ lọc provinceId - cần chuẩn hoá "Bắc (xác nhận)" và cân nhắc lại độ tin của bộ lọc theo điểm trên.

## Đã quét, thu 0 / loại

- GO!/Big C (42 review, trang 1 phủ hết cửa sổ tới 2023): không review nào location tỉnh Bắc trong cửa sổ. Review 08/02/2026 thời vụ nhắc "chi nhánh Trường Chinh" - không đủ xác nhận vùng, loại. 2 review Hà Nội 10/2024 là IT + ngoài cửa sổ.
- Pizza Hut (6 review phục vụ): chỉ 1 review trong cửa sổ (26/01/2026), không location.
- Jollibee (2 review): không location (22/04/2026, 03/04/2026 cửa hàng).
- KFC (27 review): trang danh-gia không được search index, trang viec-lam không có outlink "Xem thêm"; snippet review mới nhất HCM, Hà Nội duy nhất là Java Developer 13/04/2026 (office). Không truy cập được danh-gia đầy đủ.
- Lotteria (21 review, mở đầy đủ): trong cửa sổ 5 review - 25/05/2026 Bình Dương, 03/04/2026 HCM, 21/03/2026 HCM phụ bếp, 21/04/2025 + 25/03/2025 không location.
- FamilyMart (29 review): review trong cửa sổ không có location nào.
- Lotte Mart (27 review): 2 review Hà Nội 13/01/2025 + 04/01/2025 đều khối văn phòng/head office - loại office.
- FPT Retail (53 review): fetch cụt, không quét được. Không truy cập đầy đủ.
- Pharmacity: trang tong-quan fetch cụt. Không truy cập.
- Central Retail (23 review): danh-gia fetch cụt (chỉ đuôi 1 review dài về HR/phỏng vấn, không date/location); 2 review mới nhất 05/06/2026 là văn phòng HCM.
- Saigon Co.op / Co.opmart (15 review, mở đầy đủ): trong cửa sổ 3 review (02/04/2026, 08/02/2026, 24/04/2025) không location.
- Miniso (5 review, mở đầy đủ): trong cửa sổ chỉ 24/04/2025 review cửa hàng không location.
- GS25: trang muc-luong chỉ 2 review NV Tư Vấn Bán Hàng, đều HCM.
- Phúc Long Heritage (14 review): review Hà Nội duy nhất 09/10/2024, ngoài cửa sổ.
- Highlands Coffee (19 review): Hà Nội chỉ 2 review 16/11/2023 ngoài cửa sổ; review 2025-2026 không location. Bắc mới 0.
- Circle K (43 review): trang 1 không hiện location; review Hà Nội đã lấy ở b1; search "Circle K Hạ Long" không ra review nhân viên location Hạ Long. Bắc mới 0.
- Aeon (86 review): b1 đã lấy Hà Nội lọc tỉnh 10; review mới 08/06/2026 + 07/06/2026 trên tong-quan không location; search Aeon Hải Phòng không ra review location Hải Phòng. Bắc mới 0.
- Starbucks/Winmart/Decathlon (đào sâu b1): WinMart lấy thêm 1 (REV2-02, entity WinCommerce khác entity Vinmart ở b1); Starbucks/Decathlon không ra review Bắc mới đạt chuẩn.
- CellphoneS loại thêm: Hà Nội 20/03/2026, 13/03/2026, 06/01/2026 vai trò generic/mỏng; 18/01/2026 "Ok tốt vui vẻ đáng làm" mỏng; review store rõ 06/01/2026 "Công ty gia đình..." không location.
- FPT Long Châu loại thêm: 15/01/2026 Hà Nội nhắc khối văn phòng; 22/10/2024 Hà Nội ngoài cửa sổ; review store rõ không location (08/02/2026, 26/07/2025, 26/02/2025).
- Golden Gate loại thêm: Hà Nội generic/office 15/05/2026 x2, 06/05/2026, 11/04/2026, 15/11/2025, 04/08/2025, 03/07/2025, 02/02/2025 x2, 08/01/2025, 02/12/2024; 4 review phục vụ không-location trong bản lọc tỉnh (xem quy tắc lọc).
- PNJ: trang danh-gia (30 review) không review nào hiện location; 08/05/2026 cửa hàng KPI mua trang sức không location - loại. Chỉ lấy 1 qua trang muc-luong.
- Canifa: review Hà Nội 07/03/2026 vai trò không xác định - loại; trang danh-gia fetch cụt.
- Yody (HQ Hải Dương): snippet review 23/01/2025 "Nhân viên tại Hải Dương" áp chỉ tiêu mua hàng - vai trò generic, có thể office HQ; search không ra trang Note8 Yody. Không truy cập được trang review, không lấy.
- Search không ra trang review Note8: Ministop, Katinat, Guardian, Watsons, The Coffee House, Mixue/Snow King Global, Maison RMI, Hasaki, Popeyes, Tocotoco, Nguyễn Kim, Bách Hóa Xanh (không entity riêng, thuộc MWG). Christian Dior Couture có 2 review Hà Nội nhưng 26-27/11/2024, ngoài cửa sổ.

## Giới hạn truy cập (ảnh hưởng số thu)

- Pagination: trang danh-gia chỉ hiện khoảng 20 review đầu, bản fetch không có outlink phân trang. Brand nhiều review chưa lấy được page 2+: CellphoneS 86, Thế Giới Di Động 76, Golden Gate 54, FPT Retail 53, ACFC 46, GO! 42. Review Hà Nội cũ hơn trong cửa sổ có thể nằm ở page 2+ chưa truy cập.
- Fetch cụt (chỉ hiện đuôi 1 review dài, không date/location): ACFC, FPT Retail, Canifa, Pharmacity tong-quan, Central Retail danh-gia. Retry ACFC vẫn cụt (cache).
- Note8 không có permalink từng review trong bản fetch: url ghi trang danh-gia/tong-quan/muc-luong chứa review, tiêu đề review ghi trong `context_note` (theo lệ b1).


# === full-fbgroups-b2-log.md ===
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


# === full-voz-b2-log.md ===
# Source log - full-voz-b2 (lane VOZ Bắc đào sâu, batch 2)
Ngày quét: 2026-12-14. Chỉ raw + tag, không insight. Công khai, ẩn PII (không lấy tên/SĐT/profile; verbatim không chứa PII nên không cần [ẩn]). Không suy vùng từ giọng. Logistics-hỏi tuyển: 0 dòng.

## Kết quả
- Thu 19 mention Bắc mới: Bắc (xác nhận) 17, Bắc (suy đoán) 2. Nam/Không rõ: 0 (chỉ lấy Bắc theo brief lane).
- Góc: KCN Bắc Ninh-Bắc Giang-Hải Phòng-Hải Dương-Thái Bình, bán hàng Circle K/WinMart+/7-Eleven/GS25, shipper Grab/XanhBike, văn phòng Hà Nội, về quê vs ở lại HN.
- Dedupe với toàn bộ full-*.csv trong raw_batches/ (276 dòng cũ, gồm full-carryover + 4 file batch 1) theo url + verbatim: 0 trùng.
- Tránh thread đã lấy ở batch trước: 1291265 (lương công nhân TikTok), 1301757 (đóng hàng online Hà Tây), 1097428 (lương công nhân ngoài Bắc), 1066294 (bằng cao đẳng/UNIQLO), 1303310 (Cháo Sao Mai), 1216339 (việc làm thêm sinh viên), 1302197 (My Kingdom) - không lấy thêm post nào từ các thread này.
- Date: Voz render không hiện ngày riêng từng post, lấy ngày mở thread (Published), ghi low_confidence=date (trừ VOZ2-17 OP). URL permalink /post-xxx khi render hiện; VOZ2-17/18/19 render không hiện permalink cấp post nên dùng URL thread/page, ghi low_confidence=ngữ cảnh.

## Query đã chạy (browser.search, site:voz.vn)
1. lương công nhân Bắc Ninh Bắc Giang khu công nghiệp 2025 -> thu thread 1188216 (Bắc Giang), loại 1291265/1097428 (đã lấy), 1303067 (tin lương/thưởng Tết Bắc Ninh, OP báo), profile viec24hbacninh (spam tuyển dụng).
2. part time Hà Nội sinh viên lương bán hàng -> loại tuyển dụng thuần (1219139, 1169806, 1150764), 1002484 (08/2024, ngoài khung 12/2024-12/2026), 1163219/1181274 (OP bài báo, không lấy OP; comment không hiện trong render).
3. Hải Phòng việc làm lương nhân viên bán hàng -> thu 1291191 (thiếu lao động HP, trang 4 + trang sâu), 1304623 (lương nhà máy HP); loại 1191980 (OP báo phía Bắc), 562413 (2022), 995581/1172061 (tuyển dụng/công chức).
4. có nên làm nhân viên bán hàng lương thấp nghỉ việc -> không thu (1255320 sale nhãn hàng không căn cứ vùng Bắc; thread cũ 2021/2024).
5. "Hà Nội" shipper Grab lương tháng chạy -> thu 1279621 (Grab Hải Phòng/HN); loại 1226791/1120709/1117332/1099811/1143571 (không lấy: OP báo, GrabCar thu nhập cao ngoài góc ứng viên, hoặc không căn cứ Bắc rõ cho từng post).
6. Circle K Winmart part-time lương Hà Nội -> thu 1271400 (job lương thấp HN, Circle K/WinMart+); loại thread cũ 814841/245088/217705/209963 (trước 12/2024), 1002484 ngoài khung.
7. lương văn phòng Hà Nội 8 triệu nghỉ việc -> thu 1259595 (lương HN vs SG, XanhBike/7-Eleven/GS25); loại tuyển dụng thuần, thread cũ 810489/721799, 1238453 (bàn văn phòng chung, không căn cứ Bắc cho post chọn).
8. Hải Dương khu công nghiệp lương công nhân -> thu 1094460 (Thái Bình/Hải Dương/Bắc Giang, OP); loại 1097428 đã lấy, tin báo 1053520/990884/1081254, 985288 (2024, tranh luận ngoài góc việc).
9. "Bắc Ninh" Samsung lương công nhân tăng ca nghỉ -> không thu thêm (1303069/1300023 OP báo công đoàn/thưởng Tết, 730889 cũ, 1097428 đã lấy).

## Thread đã mở đọc (thu/loại)
- 1188216 phường Bắc Giang (trang 1 + trang 3/page-37): thu 4, loại comment đùa/điểm danh đồng hương/giá nhà không gắn lựa chọn việc, comment Bình Dương (Nam).
- 1291191 thiếu lao động Hải Phòng (page-4 + page-51): thu 8, loại chửi nhau/bốc phét không có dữ kiện việc, comment Bình Dương.
- 1271400 job lương thấp: thu 2, loại comment SG 17-18k/h (Nam), đùa avatar, shop quần áo không căn cứ vùng.
- 1279621 Grab 15 triệu (page-33): thu 1, loại xkld Hàn Quốc/văn phòng kỹ thuật ngoài góc.
- 1304623 GDP đầu người (page-2): thu 1, loại bàn GDP/layoff IT-marketing, comment SG.
- 1094460 địa điểm và mức lương: thu 1 (OP), loại "show payslip"/câu ngắn không thêm dữ kiện.
- 1259595 lương HN vs SG (page-73): thu 2, loại comment troll lương 40-90tr HN, xây dựng miền Bắc/Nam ngoài góc.
- 1191980, 1163219: chỉ mở kiểm tra, OP là bài báo nên không lấy verbatim OP; render không hiện comment ứng viên.

## Loại / giới hạn
- Loại: tuyển dụng thuần, spam, OP bài báo (không phải giọng ứng viên/nhân viên), post ngoài 12/2024-12/2026, comment không căn cứ vùng Bắc, comment Nam, đùa/chửi không có dữ kiện lựa chọn việc.
- Region suy đoán chỉ 2 dòng (VOZ2-14 thread scope job HN; VOZ2-18 thread scope Hà Nội + quote lương HN), đều ghi region_evidence + low_confidence=vùng.
- Không truy cập được permalink cấp post ở 1094460 và 1259595 trong render hiện tại; đã ghi low_confidence=ngữ cảnh thay vì bịa post-id.

## Ghi chú thực địa (quan sát, không kết luận)
- Thread Bắc trên Voz trong khung ngày chủ yếu là KCN/tăng ca và so sánh lương, ít thread bán hàng/part-time gắn địa danh Bắc rõ.
- Nhiều kết quả search là OP bài báo về lương/thiếu lao động phía Bắc; comment dưới các OP đó mới là phần thu được.


# === full-threads-search-b2-log.md ===
# Source log - full-threads-search-b2 (lane THREADS SEARCH GẮN VÙNG BẮC, thử lại lần cuối)
Ngày quét: 2026-12-14. Chỉ raw + tag, không insight. Read-only, ẩn PII, không mở profile, không suy vùng từ giọng.
Kết quả: thu 6 mention Bắc mới (Bắc xác nhận 1, Bắc suy đoán 5; UNIQLO 6/6; Logistics-hỏi tuyển 0/4 trần lane). 429: KHÔNG gặp trong toàn lượt này.

## Query đã chạy (9/9, đúng 1 lượt, threads-cli search --first 20)
1. "làm uni hà nội" - 1 kết quả (học Hanu/Ulis, uni = đại học) - loại, thu 0.
2. "part time hà nội bán hàng" - 2 kết quả (chủ shop hỏi tuyển, post tuyển ca tối; không bằng chứng Bắc trong post) - loại, thu 0.
3. "aeon long biên tuyển" - 1 kết quả (hỏi phỏng vấn thu ngân Aeon, post không nêu địa danh) - check replies: OP trả lời chi nhánh BD, các reply nhắc Tân Phú/Q8 - Nam/không Bắc, loại toàn thread, thu 0.
4. "vincom bà triệu uniqlo" - 2 kết quả (khách tìm người xài chung mã, khách hỏi Vincom Bà Triệu có gì hot) - khách mua hàng, loại, thu 0.
5. "làm uni" - 2 kết quả (sale trung tâm tiếng Anh UNI, post xả kinh nghiệm học) - không retail/Bắc, loại, thu 0.
6. "part time uniqlo" - 2 kết quả (tiếng Tagalog, WFH part-time) - nước ngoài/không rõ vùng, loại, thu 0.
7. "store staff uniqlo" - 1 kết quả (tiếng Malay) - nước ngoài, loại, thu 0.
8. "phỏng vấn uniqlo" - 2 kết quả: post pv part-time 2026-12-07 (đã có trong full-nam-search-b1.csv dạng Không rõ, NAM1-46) và post tân sinh viên nộp CV pv part-time 2026-12-08 (mới, không bằng chứng Bắc). Check replies cả 2: thread 2026-12-08 có 2 reply, không Bắc - thu 0; thread 2026-12-07 đọc 50 reply mới nhất, thu 6 mention Bắc (THR2-01..06: nhân viên UNIQLO tại HN tự giới thiệu + 4 reply cùng tác giả trong thread; 1 ứng viên cho biết store Hoàn Kiếm/Bà Triệu trong reply cùng thread). Reply nhắc Celadon Tân Phú (Nam) và các reply không rõ vùng - loại.
9. "nghỉ uniqlo" - 2 kết quả: post cựu NV mở review 2026-05-13 (đã có NAM1-47, Không rõ) và post điều tuyệt vời khi làm UNIQLO 2026-09-15 (đã có full-carryover.csv, Không rõ; replies đã thu ở lane Threads viral). Check 50 reply mới nhất của post cựu NV: không thấy bằng chứng địa danh/store/trường/quận Bắc - thu 0, không lật trang tiếp.

## Dedupe / lọc
- Dedupe với toàn bộ full-*.csv trong raw_batches theo url + verbatim: 6/6 dòng mới, 0 trùng url.
- Chỉ lấy Bắc có bằng chứng địa danh/store/quận Bắc trong post/reply (HN; Hoàn Kiếm/Bà Triệu), góc ứng viên/nhân viên retail, date 12/2024-12/2026 (6 dòng đều 12/2026). Không lấy Nam/Không rõ/UNIQLO-không-rõ-vùng.
- Loại: khách mua hàng/săn mã, tuyển dụng thuần, chủ shop hỏi tuyển, nước ngoài, uni = đại học/trung tâm tiếng Anh, reply cảm ơn/hỏi ib/emoji.
- Giới hạn đọc: mỗi thread ứng viên chỉ đọc tối đa 50 reply mới nhất, không lật trang; search mỗi query chỉ trang đầu (--first 20, thực tế trả 1-2 kết quả/query).

## Ghi chú thực địa (quan sát, không kết luận)
- 9 query gắn vùng/chung chỉ trả 1-2 kết quả mỗi query; bằng chứng Bắc nằm ở replies chứ không ở post gốc.
- Thread phỏng vấn UNIQLO 2026-12-07 có cả nhân viên HN và ứng viên Hoàn Kiếm/Bà Triệu cùng ứng viên Celadon Tân Phú.


# === uniqlo-recruitment-posts-index-log.md ===
# UNIQLO recruitment posts index - log
Ngày tạo: 2026-12-14. Read-only, chỉ metadata post, không diễn giải nội dung comment.

## Nguồn
- Danh sách post: bảng "Post in-scope đã đọc" trong `full-fb-uniqlo-b1-log.md` - 48 post (Uniqlo Vietnam 11, Uniqlo Vietnam Careers 37). 19 post khai trương/khuyến mãi ngoài phạm vi trong cùng log không đưa vào index.
- `date`, `url`, `page`: lấy nguyên từ log, giữ thứ tự log.
- `comment_count`: số comment khai báo trên post trong log (số đầu của cột Khai báo/Đọc/Thu/Loại). Đối chiếu khi đọc lại post: 48/48 khớp số khai báo trong log, tổng 861, khớp tổng khai báo log ghi. Post 2026-11-06 khai báo 0 nhưng log ghi đọc được 1 comment - index giữ 0 theo số khai báo.
- `region_store_mentioned`, `ft_pt`: caption trong log bị cắt ngắn nên đã đọc lại caption đầy đủ của cả 48 post bằng `facebook-cli post read --url` ngày 2026-12-14. 48/48 đọc được, không post nào thiếu field phải để trống.

## Quy tắc ghi region_store_mentioned
- Chỉ theo phạm vi/địa điểm caption nêu rõ cho việc tuyển dụng, làm việc, luân chuyển, store hoặc sự kiện chính của post. Tên thương hiệu "UNIQLO Việt Nam", chuẩn toàn cầu, số cửa hàng tại Việt Nam không tính là toàn quốc.
- `toàn quốc` khi caption nêu toàn quốc / khắp Việt Nam / cả nước / tuyển ở nhiều khu vực và tỉnh thành khác nhau. Kèm địa điểm cụ thể nếu caption nêu, vd "toàn quốc - TP.HCM/Hà Nội".
- `Bắc - ...` / `Nam - ...` khi địa điểm chính thuộc miền Bắc/miền Nam, kèm store/tỉnh/thành caption nêu.
- `không nêu` khi caption không nêu phạm vi Bắc/Nam/toàn quốc. Nếu caption vẫn nêu địa điểm ngoài 2 vùng này hoặc nhiều thành phố mà không nêu phạm vi, giữ địa điểm sau dấu gạch để không mất metadata:
  - Miền Trung/Bắc Trung Bộ: Đà Nẵng 2026-04-02, Thanh Hóa 2026-07-20 - không xếp Bắc/Nam, đúng cách log batch1 ghi Không rõ cho miền Trung.
  - Tokyo, Nhật Bản: 3 post Global Management Program (2025-01-02, 2026-01-19, 2026-12-05).
  - Hội thảo UMC tại Hà Nội/Đà Nẵng/TP.HCM: 2026-11-02 và 2026-11-03 - caption liệt kê địa điểm, không nêu phạm vi toàn quốc.
  - Post hành trình 2026-11-11 liệt kê store lịch sử Đồng Khởi/AEON Mall Bình Tân/Hoàn Kiếm, không nêu phạm vi tuyển dụng.
- Post PwD 2025-04-17 ghi "Nam - TP.HCM" theo tiêu đề tuyển dụng tại TP.HCM; Hà Nội chỉ xuất hiện trong phần lịch sử chương trình.
- Post UMC 2025-10-16 ghi "toàn quốc" vì caption nêu phạm vi toàn quốc; post kỹ sư thi công 2026-12-02 ghi "toàn quốc" vì dự án cửa hàng trên toàn quốc.

## Quy tắc ghi ft_pt
- Chỉ theo chữ trong caption: full-time/toàn thời gian = FT, part-time/bán thời gian = PT, cả hai = FT+PT. Không suy UMC/GMP/văn phòng là FT khi caption không nêu.
- Kết quả: PT 1 post (2026-09-13), FT+PT 2 post (2026-10-08, 2026-12-09), FT riêng 0 post, không nêu 45 post. Chữ trong ảnh/OCR không tính, chỉ caption.

## Kết quả
- 48 dòng dữ liệu + 1 dòng header, cột: date,url,page,region_store_mentioned,ft_pt,comment_count.
- Phân bổ region (theo nhóm trước dấu gạch): không nêu 32 (trong đó 24 không kèm địa điểm, 8 kèm địa điểm ngoài Bắc/Nam/toàn quốc), toàn quốc 12, Bắc 3, Nam 1.
- Bắc gồm: AEON MALL Hạ Long, Quảng Ninh (2026-07-26) và Hà Nội (2026-11-25, 2026-12-12). Nam gồm TP.HCM (2025-04-17).
- Field trống: 0. `comment_count` = 0 là số khai báo thật trên post, không phải thiếu dữ liệu.
- Post không bổ sung được: không có.
