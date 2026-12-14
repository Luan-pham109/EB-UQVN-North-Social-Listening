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
