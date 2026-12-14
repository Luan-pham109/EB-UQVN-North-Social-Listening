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
