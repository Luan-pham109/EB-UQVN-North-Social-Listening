# Pilot source log - Social listening UNIQLO Store Staff miền Bắc
Ngày quét: 2026-12-14. Chỉ raw + tag sơ bộ, không kết luận/insight/đề xuất. Read-only, chỉ dữ liệu công khai.

## Tổng hợp coordinator
- 4 lane thu tổng 80 mention: Lane A Facebook 24 (A1-A24), Lane B TikTok+Threads 18 (B1-B18, TikTok 0), Lane C Review+forum 22 (C1-C22), Lane D bổ sung 16 (D1-D16). Batch gốc ở hidden_files/raw_batches/.
- Dedupe chéo lane: loại 5 dòng trùng/gần trùng verbatim với Lane C, giữ bản Lane C: D1 trùng C1, D2 trùng C2, D3 trùng C3, D4 gần trùng C9 (cùng review MUJI Hanoi trên Glassdoor, khác domain/trích đoạn), D5 trùng C15.
- Loại ngoài khung thời gian 12/2024-12/2026 (date thật trước 12/2024): 5 dòng C4 (2023-06-22), C5 (2020-07-28), C8 (2018-09), C18 (2024-10-21), C19 (2024-08-05).
- Sau dedupe + lọc date còn 70 mention: Bắc 25, Nam 7, Không rõ 38. Không đủ mention có bằng chứng vùng để đạt quota vận hành Bắc 30-35 / Nam 10-13; không suy vùng, không độn.
- Chọn pilot 50: lấy toàn bộ 25 Bắc + toàn bộ 7 Nam + 18 Không rõ ưu tiên UNIQLO trực tiếp, đa dạng signal/platform, gồm tín hiệu phản bác H1-H6. 20 mention Không rõ còn lại không đưa vào pilot (vẫn ở batch gốc): A3, A4, A7, A8, A11, A13, A22, B3, B8, B9, B13, B15, C1, C14, C17, D6, D8, D9, D10, D11.
- Mapping id batch -> id pilot: A10->1, A12->2, A14->3, A15->4, A16->5, A17->6, A18->7, A19->8, B4->9, B5->10, B6->11, B14->12, C9->13, C10->14, C12->15, C13->16, C15->17, C20->18, C21->19, C22->20, D12->21, D13->22, D14->23, D15->24, D16->25, A9->26, A20->27, B17->28, C2->29, C6->30, C11->31, C16->32, A1->33, A2->34, A5->35, A6->36, A21->37, A23->38, A24->39, B1->40, B2->41, B7->42, B10->43, B11->44, B12->45, B16->46, B18->47, C3->48, C7->49, D7->50.
- Pilot 50 phân bổ: vùng Bắc 25 (xác nhận 23, suy đoán 2), Nam 7, Không rõ 18; UNIQLO trực tiếp 26/50; platform FB page 16, Threads 14, Review site 10, Voz 4, Web forum 3, FB group 1, FB post 1, Google Maps 1; signal (nhiều tag/dòng) Barrier 23, Câu hỏi-băn khoăn 20, Motivation 18, So sánh lựa chọn khác 13; date 2026: 41, 2025: 5, trống+low_confidence: 4.
- Số loại bỏ ở tầng lane (ước theo kết quả đã rà, có trùng giữa query): Lane A ~200+ kết quả group/search + comment tag tên/emoji/trùng ý; Lane B nhóm lớn nhất tuyển dụng thuần/spam (toàn bộ social.search đợt 2 + đa số TikTok/web); Lane C ~60+; Lane D ~60+ tuyển dụng thuần + ngoài khung thời gian. Chi tiết từng nguồn/query ở log từng lane bên dưới.
- Nguồn không truy cập được / 0 thu: TikTok comment + danh sách video hashtag (browser.open chỉ trả tiêu đề); Reddit r/VietNam (search không trả thread retail/UNIQLO, không vượt chặn); reviewcongty.com (0 kết quả review nhân viên truy cập được); Tinhte (chỉ khách mua hàng/SEO); FB group review công ty + confession ĐH Hà Nội (không tìm thấy nguồn công khai đọc được, không xin join); comment MUJI AEON Mall Hạ Long (connector trả rỗng); YouTube comment vlog retail VN (chỉ thấy video UNIQLO Thailand); Google Maps trực tiếp (dùng bizmap mirror cho D15->pilot 24); UNIQLO Hải Phòng (không tìm thấy mention trải nghiệm nhân viên). Threads không gặp 429.
- QA verbatim (coordinator, 2026-12-14): mở mẫu 8 mention qua browser.open. 6/6 mention mà trang trả text gốc khớp verbatim (C20 Voz, C12+C13 Note8 Aeon, C2+C3 Indeed UNIQLO, D15 bizmap; khác biệt duy nhất khoảng trắng "ProsStructured" trên Indeed). 2/8 (A1 Facebook, B1 Threads) trang mở được nhưng browser.open chỉ trả bản tóm tắt, khớp chủ đề/date, không đối chiếu được verbatim nguyên văn qua route này; verbatim 2 dòng này lấy từ facebook-cli/threads-cli theo log lane. Tỉ lệ khớp trên phần đối chiếu được: 6/6.
- PII: quét tự động pilot không thấy SĐT/email trong verbatim/source_name; source_name không ghi tên cá nhân. URL là link post/comment/thread/review theo yêu cầu QA.

---

# Lane A (Facebook) - Source log
Ngày quét: 2026-12-14. Read-only, chỉ dữ liệu công khai. Không join group, không post/comment/react.
Kết quả: 24 mention hợp lệ (A1-A24) trong lane-a-facebook.csv. Số loại dưới đây là số kết quả đã rà trong từng lượt quét (có trùng giữa các query), gộp theo lý do.

## Query đã dùng
### social.search (platform facebook, since 2024-12-01)
- "uniqlo áp lực review nhân viên" / "uniqlo có nên làm hà nội" / "nghỉ việc uniqlo nhân viên" / "phỏng vấn uniqlo trượt" -> 0 post block trả về.
- "nhân viên bán hàng hà nội lương áp lực" / "part time sinh viên hà nội ca xoay cuối tuần" / "làm shop quần áo hà nội mệt gấp đồ" / "học đại học đi bán hàng bố mẹ" -> 60 kết quả, chủ yếu post tuyển dụng thuần.
- "uniqlo hải phòng tuyển nhân viên review" / "MUJI Zara H&M nhân viên bán hàng review" / "Highlands Starbucks Circle K nhân viên part time áp lực" / "Winmart Aeon Lotte nhân viên lương ca" -> 0 post block trả về.
- "làm ở uniqlo có mệt không" / "review làm việc uniqlo vietnam" / "nhân viên uniqlo lương bao nhiêu" -> 3 kết quả (1 reel Người Chọn Nghề dùng được, 1 post offer UNIQLO, 1 post khách/nhân viên không có ý kiến việc làm).
- "bố mẹ không cho đi làm thêm bán hàng" / "sinh viên đi làm part time bị bố mẹ cấm" / "học đại học xong đi bán hàng" -> 57 kết quả, phần lớn ngoài phạm vi retail.
- "gấp đồ đứng cả ngày nhân viên shop quần áo mệt" / "đi làm shop quần áo lương thấp nghỉ việc" / "nhân viên cửa hàng thời trang áp lực KPI" -> 60 kết quả, chủ yếu tuyển dụng.
- "nghỉ việc bán hàng lương thấp hà nội" / "làm part time cuối tuần lễ tết sinh viên mệt" -> 60 kết quả, chủ yếu tuyển dụng.

### browser.search (site:facebook.com)
- uniqlo nhân viên review làm việc áp lực lương; "làm ở uniqlo" nhân viên review; "uniqlo" "có nên làm" nhân viên bán hàng facebook.
- site:facebook.com/groups uniqlo hà nội nhân viên áp lực/review/nghỉ việc; nhân viên bán hàng hà nội áp lực nghỉ việc review.
- MUJI / Highlands Coffee / Circle K / Zara H&M / Winmart Decathlon nhân viên review lương ca áp lực.
- sinh viên part time hà nội cuối tuần ca làm mệt nghỉ; confession đại học hà nội đi làm thêm bán hàng bố mẹ; NEU Confessions đi làm thêm part time lương hà nội; review công ty nhân viên bán hàng hà nội.
- uniqlo hải phòng nhân viên tuyển dụng comment lương; uniqlo phỏng vấn nhân viên cửa hàng trượt kết quả.

### facebook-cli (read-only)
- groups search: "việc làm hà nội part time sinh viên", "review công ty", "confession đại học hà nội", "Hà Nội việc làm" + danh sách group user đã là thành viên (25 group gần nhất).
- groups posts --query trong group TUYỂN DỤNG VIỆC LÀM - HÀ NỘI (uniqlo/MUJI/Highlands/Circle K), vieclamthemohanoi24h (review), TUYỂN DỤNG NHÂN VIÊN BÁN HÀNG - HÀ NỘI (áp lực), Tìm việc làm Hà Nội (nghỉ việc).
- post read + post comments read cho các post: Uniqlo Vietnam (tuyển part-time 2026-09-13; tuyển toàn quốc 2026-06-07), Uniqlo Vietnam Careers (2026-11-01), Người Chọn Nghề reel, Smile Japan, MUJI Vietnam, Circle K Vietnam Careers, Coffee Threads reel, Winmart+ reel + bài cân nhắc Winmart, YAN News reel, post offer store staff UNIQLO, group AEON MALL HẠ LONG, group Việc Làm Part-Fulltime Hoàng Mai (Zara).

## Số thu / loại theo nguồn
| Nguồn | Thu | Loại (gộp) | Lý do loại chính |
|---|---|---|---|
| Comment/post Uniqlo Vietnam + Uniqlo Vietnam Careers | 8 | ~55 comment đã đọc | Tag tên, "."/emoji, "ứng tuyển ạ" thuần, trùng lặp ý chưa nhận phản hồi (chỉ giữ 2 wording khác nhau), hỏi ngoài phạm vi (marketing, Đà Nẵng/Cần Thơ không kèm tín hiệu khác) |
| Smile Japan (comment UNIQLO Nhật) | 3 | ~17 | Tag tên, đùa lương Nhật không kèm trải nghiệm, trùng ý |
| Người Chọn Nghề reel + post offer UNIQLO | 2 | 2 | Comment spam quảng cáo việc làm, tag tên |
| Group AEON MALL HẠ LONG (UNIQLO part-time kho) | 1 | 2 | "." và reply của người đăng tuyển |
| MUJI Vietnam comment | 2 | ~18 | Tag tên, hỏi chi nhánh ngoài Bắc/Nam không kèm tín hiệu, "." |
| Circle K Vietnam Careers comment | 4 | ~16 | Hỏi địa điểm trùng lặp (giữ 3 Bắc khác khu + 1 Nam), emoji, "." |
| Highlands (Coffee Threads reel) | 1 | 1 | Reel Viec60s chỉ có transcript ASR khó đối chiếu nguyên văn nên không lấy |
| Winmart (bài cân nhắc + reel) | 1 | ~10 | Comment đùa/tag, transcript reel ASR không lấy làm verbatim |
| YAN News (học đại học bán nước) | 2 | ~18 comment đã đọc | Đùa chữ "bán nước", ngoài chủ đề việc làm |
| Group việc làm HN/HP qua groups posts + social.search/browser.search | 0 | ~200+ kết quả rà | Post tuyển dụng thuần/spam/quảng cáo, khách mua hàng không nhắc nhân viên, ngoài vùng/ngành, trùng lặp |

## Nguồn không truy cập được / không tìm thấy
- facebook-cli groups search theo keyword tiếng Việt ("việc làm hà nội part time sinh viên", "Hà Nội việc làm") trả group không liên quan (Houston, Havre); "review công ty" và "confession đại học hà nội" trả 0 group. Không xin join group mới theo phạm vi lane.
- Group review công ty và confession ĐH Hà Nội: không tìm thấy nguồn công khai đọc được qua social.search/browser.search trong lượt quét này.
- Comment của post MUJI AEON Mall Hạ Long trong group AEON MALL Hạ Long - Tuyển dụng & Tìm việc làm: facebook-cli trả danh sách rỗng dù search index ghi 5 comment, nên không lấy verbatim từ nguồn này.
- Zara/H&M/Decathlon/Aeon/Lotte/Miniso/Routine/Yody/Canifa/Starbucks: kết quả Facebook tìm được chủ yếu là post tuyển dụng thuần, comment hỏi ca/JD trùng lặp hoặc spam chèn quảng cáo; không có mention trải nghiệm đủ rõ để lấy trong pilot này.
- UNIQLO Hải Phòng: không tìm thấy post/comment trải nghiệm nhân viên UNIQLO tại Hải Phòng; kết quả trả về là kho/KCN và shop quần áo khác.

## Ghi chú QA
- Verbatim lấy từ post_caption/media_ocr/comment text do facebook-cli trả về; không tóm tắt thay verbatim.
- Không đưa tên cá nhân/SĐT/link profile vào CSV; source_name dùng tên page/group hoặc "FB post cá nhân (ẩn danh)".
- Region chỉ ghi Bắc/Nam khi verbatim hoặc group/post nhắc địa điểm; còn lại "Không rõ".
- Dedupe trong lane theo url+verbatim: 0 trùng.

---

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

---

# Lane C source log - Review sites + forum (2026-12-14)
Chỉ raw + tag sơ bộ. Thu 22 mention hợp lệ (C1-C22).

## Nguồn đã quét / query / kết quả
- Indeed VN (vn.indeed.com, jobs.vn.indeed.com): query "review công ty uniqlo việt nam nhân viên", "indeed uniqlo việt nam đánh giá nhân viên", "site:vn.indeed.com/cmp MUJI/Decathlon/Aeon/Highlands/Starbucks/Circle K đánh giá", mở trang reviews UNIQLO/Starbucks/Circle K/Highlands Coffee. Thu 10 (UNIQLO 5, Starbucks 2, Highlands 1, Circle K 2). Loại: review Decathlon VN chủ yếu production/QA/office HCM, không phải store staff; review cũ/trùng/ngoài VN; MUJI không có trang review Indeed VN hiện trong kết quả (chỉ tin tuyển dụng).
- Glassdoor (glassdoor.ie/.co.in/.co.uk/.sg/.co.nz qua search + mở trang): query "uniqlo glassdoor vietnam store staff review", "glassdoor uniqlo Ho Chi Minh City former employee", "glassdoor uniqlo hanoi vietnam employee review", "glassdoor MUJI Vietnam Hanoi employee review sales", mở MUJI Q&A salary + UNIQLO interview Hanoi. Thu 3 (UNIQLO HCM former 1, UNIQLO interview Hanoi 2018 1, MUJI Hanoi 1). Loại: phần lớn review UNIQLO/MUJI/Zara/Aeon/Lotte trên Glassdoor là ngoài VN (Anh, Mỹ, Manila, Singapore, Hong Kong...) - không lấy vì ngoài phạm vi địa lý; cùng 1 review UNIQLO HCM lặp ở nhiều trang Glassdoor quốc gia - chỉ lấy 1, dedupe.
- 1900.com.vn: site hiện vận hành dưới tên Note8.vn (trang AEON ghi rõ website cũ 1900.com.vn trong kết quả search). Query "site:1900.com.vn uniqlo review nhân viên" (0 kết quả), "1900.com.vn review công ty nhân viên bán hàng aeon highlands", "site:note8.vn uniqlo/muji/highlands/winmart đánh giá nhân viên hà nội", mở trang review AEON (86 review) + MUJI (6 review). Thu 5 (MUJI 2, Aeon 3). Loại: không tìm thấy trang review UNIQLO trên 1900/Note8 (chỉ tin tuyển dụng Fast Retailing production + nhà máy gia công); review Aeon/MUJI ngắn/trùng/không rõ vai trò cửa hàng bị loại bớt, chỉ lấy dòng có nội dung + vùng/date rõ.
- reviewcongty.com: query "site:reviewcongty.com uniqlo" (0 kết quả), "reviewcongty muji zara hm nhân viên bán hàng review", "reviewcongty.com aeon lotte winmart nhân viên review công ty", "\"reviewcongty\" aeon việt nam nhân viên bán hàng lương". Thu 0 - không có kết quả review nhân viên UNIQLO/brand đối chiếu truy cập được qua search; kết quả trả về là trang khác (Glassdoor, Jobstore, blog khách mua hàng).
- Voz (voz.vn): query "voz làm nhân viên bán hàng lương áp lực", "site:voz.vn uniqlo nhân viên bán hàng", "site:voz.vn nghỉ việc bán hàng part time sinh viên lương", "site:voz.vn so sánh làm khu công nghiệp với bán hàng shipper", "site:voz.vn làm công nhân lương bắc ninh bắc giang", "site:voz.vn học đại học đi bán hàng bố mẹ không cho", "site:voz.vn có nên làm shipper hay bán hàng", mở 3 thread (bằng cao đẳng/UNIQLO, lương công nhân, đóng hàng online Hà Tây cũ). Thu 4. Loại: bài báo repost trên Voz (sales, part-time HN, đa cấp), thread khách mua hàng UNIQLO không nhắc trải nghiệm nhân viên, thread shipper/văn phòng cũ 2023 và ngoài trọng tâm retail.
- Tinhte (tinhte.vn): query "site:tinhte.vn uniqlo nhân viên làm việc", "site:tinhte.vn làm thêm sinh viên part time lương bán hàng". Thu 0 - kết quả là bài khách mua hàng/trải nghiệm thanh toán UNIQLO, bài SEO tuyển dụng, bài quảng cáo; không có thảo luận trải nghiệm nhân viên retail hợp lệ.
- Reddit r/VietNam: query "reddit vietnam uniqlo part time sinh viên bán hàng", "site:reddit.com/r/VietNam part time job retail student salary" (0 kết quả), "reddit r/VietNam working retail job hanoi student part-time", "\"r/VietNam\" job salary retail work experience". Thu 0 - search không trả về thread Reddit nào về việc retail/UNIQLO/part-time; không có URL Reddit để mở, không cố vượt chặn/proxy theo brief.

## Số loại (gộp, ước theo kết quả đã xem)
- Loại ~60+ kết quả: tuyển dụng thuần/quảng cáo/SEO việc làm; khách mua hàng không nhắc nhân viên; review ngoài Việt Nam; review office/production không phải store staff; bài báo repost; trùng lặp cùng review trên nhiều trang Glassdoor/Indeed; review quá ngắn không có nội dung (vd 1-2 chữ) ngoài các dòng đã lấy.

## Nguồn không truy cập được / giới hạn
- Reddit: không tìm thấy thread qua search (không phải lỗi mở trang); reddit.com có thể bị chặn browser.open theo brief nên không thử vượt.
- Glassdoor: đọc được qua trang Q&A/review công khai trong kết quả search; date của review UNIQLO HCM + MUJI Hanoi không hiện trên trang mở được - để trống + [low_confidence: date].
- Indeed: trang reviews chỉ hiện đoạn trích, một số review bị cắt giữa câu (đã ghi trích đoạn trong context_note); location của một số review chỉ hiện ở trang công ty/search, không hiện ở trang reviews.
- reviewcongty.com + Tinhte: quét được qua search nhưng không có nội dung hợp lệ, không phải chặn truy cập.
- Vùng Bắc: review UNIQLO trực tiếp có bằng chứng Bắc chỉ 1/8 (phỏng vấn Hanoi 2018); còn lại HCM hoặc không rõ vùng - ghi đúng bằng chứng, không suy đoán.

---

# Lane D source log - 2026-12-14

Thu: 16 mention (D1-D16). Không kết luận/insight.

## Nguồn đã quét / query
- browser.search: "làm ở Decathlon review nhân viên lương áp lực"; "nhân viên Circle K ca đêm lương Hà Nội review"; "làm Highlands part time sinh viên Hà Nội review"; "chọn làm khu công nghiệp hay bán hàng lương"; "vlog một ngày làm nhân viên bán hàng UNIQLO youtube"; "làm ở Zara/H&M gấp đồ áp lực"; "shipper thu nhập so với nhân viên bán hàng Hà Nội"; "UNIQLO nhân viên Hà Nội review lương đứng cả ngày gấp đồ"; "review công ty MUJI Aeon Lotte nhân viên bán hàng"; "site:voz.vn nhân viên bán hàng lương khu công nghiệp Samsung Bắc Ninh"; "làm ở Starbucks/Winmart/Yody nhân viên review"; "livestream bán hàng thu nhập sinh viên Hà Nội"; "UNIQLO Aeon Long Biên/Vincom google maps review nhân viên"; "youtube một ngày làm việc nhân viên bán quần áo sinh viên"; "học đại học đi bán hàng bố mẹ không cho"; "reviewcongty Canifa Routine Miniso Aeon"; "có nên làm nhân viên bán hàng part time sinh viên Hà Nội"; "làm ở Aeon/nhân viên Aeon Mall review Hà Nội Hải Phòng"; "nghỉ việc nhân viên bán hàng lương thấp đứng cả ngày"; "Indeed H&M Starbucks nhân viên Việt Nam review"; "Circle K review nhân viên ca đêm mệt nghỉ việc"; "google.com/maps UNIQLO Hà Nội đánh giá nhân viên".
- social.search (FB/IG/Threads): "làm UNIQLO nhân viên Hà Nội review", "làm part time sinh viên Hà Nội Circle K Highlands", "nghỉ việc bán hàng lương thấp áp lực" (since 2024-12-01) - 0 post trả về.
- browser.open: Indeed UNIQLO, Voz KCN Bắc, Glassdoor MUJI, vietnam.vn Highlands/TEELAB, note8 Decathlon, note8 Circle K, bizmap UNIQLO Lotte Mall Hanoi, Indeed Starbucks, YouTube UNIQLO Thailand.

## Thu theo nguồn
- Indeed UNIQLO: 3 (D1-D3). Glassdoor MUJI: 1 (D4, Hanoi). Indeed Starbucks: 1 (D5, HN). Threads Starbucks lương: 2 (D6-D7). note8 Circle K: 2 (D8-D9). FB group Chuyện Circle K: 2 (D10-D11). Voz KCN Bắc Ninh/văn phòng: 3 (D12-D14). Google Maps review qua bizmap mirror: 1 (D15). FB Circle K Careers comment HN: 1 (D16).

## Loại (gộp, ước lượng từ kết quả hiện)
- Tuyển dụng thuần/quảng cáo lương-ca không có ý kiến ứng viên: phần lớn kết quả Circle K/Highlands/Winmart/Canifa/Aeon/MUJI/Zara/H&M/Starbucks/livestream (~60+ kết quả) - loại.
- Ngoài khung 12/2024-12/2026: note8 Decathlon (review 16/11/2023), Zara Kenh14 2015/2020, shipper Dân trí/VnExpress cũ, livestream VTC ~2024 và bài cũ hơn, Indeed Circle K/Starbucks review 2019-2024 - loại.
- Khách mua hàng không nhắc nhân viên / SEO store: UNIQLO Aeon Long Biên/Vincom, tripi/hanoidep/thelandmark - loại, trừ D15 có nhắc nhân viên chào hàng.
- Bài báo tổng hợp lương theo tin đăng (vieclamtot/joboko/careerviet) không phải trải nghiệm cá nhân - loại.
- Highlands vietnam.vn + YAN định kiến học đại học bán nước: có mention hợp lệ nhưng không đưa vào để giữ trần 16 và ưu tiên brand đối chiếu/KCN/Maps; ghi nhận tại đây.
- Trùng lặp cùng verbatim giữa search snippet và trang mở - dedupe url+verbatim.

## Không truy cập được / hạn chế
- YouTube: search chỉ ra video UNIQLO Thailand (mô tả mở được, không có comment VN, ngoài vùng) và tuyển dụng nước ngoài; comment vlog retail VN không mở/thấy được qua browser.open - 0 thu, không lấy mô tả Thailand làm mention VN.
- Google Maps trực tiếp: không có trang Maps mở được qua search; dùng bizmap mirror ghi "Reviews and photos from Google" cho UNIQLO Lotte Mall Hanoi (D15), date review không hiện.
- Glassdoor Zara/MUJI phần lớn review nước ngoài không rõ vùng VN - chỉ lấy MUJI Hanoi.
- social.search: 0 kết quả cho 3 query.
- FB comment: chỉ lấy verbatim hiện trong search snippet của post công khai, date comment không hiện riêng nên gắn low_confidence.

---
