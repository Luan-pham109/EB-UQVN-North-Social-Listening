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
