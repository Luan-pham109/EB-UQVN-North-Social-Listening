# Source log - Lane B TikTok + Threads
Ngày quét: 2026-12-14. Chỉ raw + tag sơ bộ, không kết luận.

## TikTok (browser.search + browser.open trang công khai)
Query đã chạy:
- "TikTok một ngày làm ở UNIQLO nhân viên"
- "TikTok review làm nhân viên UNIQLO part time lương"
- "TikTok nghỉ việc retail nhân viên bán hàng quần áo"
- "site:tiktok.com uniqlo nhân viên làm việc"
- "\"làm ở uniqlo\" tiktok"
- "\"nhân viên uniqlo\" \"tiktok\" mệt OR lương OR nghỉ"
- "\"part time uniqlo\" hà nội sinh viên"
- "\"làm nhân viên bán hàng\" \"uniqlo\" trải nghiệm"
- "#lamnhanvienuniqlo OR #uniqlo tiktok nhân viên bán hàng việt nam"
- "tiktok \"một ngày đi làm\" \"uniqlo\" việt nam"
- browser.open https://www.tiktok.com/tag/uniqlo

Kết quả: thu 0 mention TikTok hợp lệ. Kết quả trả về chủ yếu là tin tuyển dụng UNIQLO (TopCV/Indeed/form ứng tuyển), trang brand/shop TikTok, bài báo ngoài phạm vi, khách mua hàng/phối đồ, hoặc UNIQLO nước ngoài.
Không truy cập được: trang hashtag TikTok mở qua browser.open chỉ trả tiêu đề "#uniqlo", không có danh sách video/caption/comment để lấy verbatim; comment TikTok không mở được qua route công khai này. Không có caption video VN hợp lệ nào được trả về trong các query trên để lấy thay comment.

## Threads - social.search (platform=threads, since 2024-12-01)
Query đợt 1: "làm nhân viên UNIQLO mệt lương", "review làm UNIQLO part time", "nghỉ việc bán hàng quần áo áp lực", "một ngày làm ở UNIQLO" (top 25).
Query đợt 2: "nhân viên bán hàng Hà Nội mệt đứng shop", "sinh viên ca xoay cuối tuần bán hàng", "nghỉ việc bán lẻ lương thấp", "bố mẹ không cho đi bán hàng" (top 25).
Kết quả: đợt 1 có 2 post UNIQLO VN liên quan được đào sâu bằng threads-cli; phần còn lại chủ yếu UNIQLO nước ngoài/tuyển dụng. Đợt 2 chủ yếu post tuyển dụng bán hàng Hà Nội thuần, loại toàn bộ theo lọc.

## Threads - threads-cli (read-only)
Lệnh search đã chạy (--first 20): "làm Uniqlo", "Uniqlo part time Hà Nội", "uniqlo nhân viên", "nghỉ việc bán hàng", "đứng shop quần áo mệt", "ca xoay sinh viên bán hàng".
Đào sâu comment: 3 post (post trải nghiệm làm UNIQLO 50 comment đầu, post trúng tuyển part-time UNIQLO 50 comment đầu, post xin review UNIQLO 15 comment).
Không gặp 429; không post/reply/like.

## Thu / loại
- Thu: 18 mention, tất cả Threads, tất cả nhắc UNIQLO trực tiếp (B9 kèm F&B để so sánh).
- Loại gộp (ước theo kết quả đã xem): tuyển dụng thuần/spam/quảng cáo là nhóm loại lớn nhất (toàn bộ đợt social.search 2 + đa số kết quả TikTok/web), tiếp theo là UNIQLO nước ngoài, khách mua hàng/phối đồ không nhắc nhân viên, bài báo/review site ngoài lane, trùng lặp giữa các query, comment chỉ hỏi link/apply ngắn không có tín hiệu Barrier/Motivation/So sánh/Câu hỏi đủ rõ.
- Dedupe trong lane theo url+verbatim: không còn trùng trong 18 dòng đã ghi.

## Nguồn không truy cập được
- TikTok comment + danh sách video hashtag: browser.open trang hashtag chỉ trả tiêu đề, không trả nội dung video/comment (xem trên).
- Threads: không có nguồn nào bị chặn trong lần quét này; không gặp 429.
