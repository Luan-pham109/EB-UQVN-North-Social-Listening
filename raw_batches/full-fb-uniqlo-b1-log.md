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
