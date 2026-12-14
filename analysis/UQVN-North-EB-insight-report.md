# UNIQLO VN - Vì sao tuyển Store Staff miền Bắc không đạt: Social listening insight + đề xuất EB

Ngày: 2026-12-14. Data: `full/full-raw.csv` (350 bình luận, commit 8d86324), `full/uniqlo-recruitment-posts-index.csv` (48 post tuyển dụng). Thu thập bởi Muse, phân tích bởi Claude. `#id` = id dòng trong full-raw.csv.

## TL;DR
1. **Vấn đề chính ở miền Bắc là UNIQLO không có mặt trong lựa chọn của ứng viên, chưa phải ứng viên chê UNIQLO.** 100 bình luận miền Bắc từ group việc làm, Voz và review site (nguồn không do UNIQLO sở hữu) có **0** lần nhắc UNIQLO. Ứng viên Bắc nhắc Circle K, AEON, Big C, Highlands, KCN, Grab.
2. **Nội dung tuyển dụng của UNIQLO gần như không nói chuyện với miền Bắc.** 48 post tuyển dụng: 24 không nêu địa điểm nào, 10 chỉ ghi "toàn quốc". Chỉ 1 post nêu tên một store cụ thể ở Hà Nội (Hoàn Kiếm, chung với store HCM), và các post nhắc Hà Nội đều có 0-8 comment, trừ 1 post toàn quốc 25 comment. Ngược lại, post gắn store cụ thể ở tỉnh mới mở (Thanh Hóa 372 comment, Hạ Long 177, Đà Nẵng 89) chiếm 74% tổng comment của 48 post. Lưu ý: hiệu ứng store mới khai trương có thể làm số comment của các post này cao hơn.
3. **Offer của UNIQLO mạnh hơn mặt bằng việc làm miền Bắc nhưng không được nói ra.** PT 45k/giờ, gần gấp đôi Circle K 23k/giờ và WinMart+ 20k/giờ theo dân Voz Hà Nội. Lương KCN 10-20tr chỉ đạt khi làm 10-12h/ngày, và người trẻ Hải Phòng được mô tả là từ chối tăng ca.
4. **Phễu tuyển đang rò rỉ ở khâu phản hồi** (toàn quốc, không riêng Bắc): 24 comment hỏi "nộp form chưa nhận email / bao lâu có kết quả", 3 comment báo link lỗi, 1 hỏi vì sao link toàn tiếng Anh.
5. **Điều kiện tuyển bị hiểu sai hoặc mơ hồ** (bằng cấp, tóc/hình xăm/ngoại hình, ngoại ngữ, số giờ part-time tối thiểu, làm Tết): 32 bình luận về UNIQLO.

## 1. Data và giới hạn - đọc trước khi dùng số
| | Bắc | Nam | Không rõ vùng | Tổng |
|---|---:|---:|---:|---:|
| Bình luận | 142 | 60 | 148 | 350 |
| Nhắc trực tiếp UNIQLO | 15 | 17 | 129 | 161 |

- **Social listening đo cái người ta nói công khai, không đo tỷ lệ trong toàn bộ ứng viên.** Số đếm bên dưới là cường độ tín hiệu, không phải % dân số.
- **Nguồn mỗi vùng khác nhau nên không so % Bắc với Nam trực tiếp được.** Bắc chủ yếu từ FB group (26%), review site (26%) và Voz (18%). Nam chủ yếu từ FB page tuyển dụng (40%). Câu hỏi nghiên cứu số 5 (Bắc khác Nam ra sao) **chưa trả lời chắc được**.
- **Nhận thức về UNIQLO với vai trò nhà tuyển dụng phần lớn là toàn quốc**: 129/161 bình luận về UNIQLO không xác định được vùng.
- Bắc 142, chưa đạt chỉ tiêu 150. Nguồn TikTok, Reddit, reviewcongty và group confession cho 0 bình luận hợp lệ.

## 2. Kiểm định giả thuyết
| # | Giả thuyết | Kết luận | Bằng chứng |
|---|---|---|---|
| H1 | Định kiến "học xong đi bán hàng" + gia đình | **Không đủ bằng chứng** | Chỉ 6/350 bình luận, có cả ý kiến phản bác (#34 vs #35). Định kiến thường ít được nói công khai, cần survey để kiểm tra |
| H2 | Lương thua KCN/shipper/livestream | **Phần lớn bị bác** | KCN 10-12tr với 10-12h/ngày (#15), 18-23tr phải làm 12h x 26-28 ngày (#20); người trẻ Hải Phòng không chịu tăng ca (#332, #333, #336). Part-time bán lẻ miền Bắc chỉ 20-23k/giờ (#339), job 8h tốt nhất khoảng 7-8tr (#343). UNIQLO: 45k/giờ (#161), FT 9tr cứng + 2tr nếu store đạt sale + OT + lễ x4 (#171) |
| H3 | UNIQLO khắt khe, đứng nhiều, áp lực | **Đúng, nhưng có cả mặt tích cực** | Đứng 10-12h, đau chân (#41, #149, #181, #182). Đi kèm là OT tính từng phút, không bắt đền hàng thất thoát, nghỉ là nghỉ (#30); lương 100% suốt 6 tháng Covid (#54); 4 lần xét lương/năm (#133) |
| H4 | Ca xoay/cuối tuần đụng lịch học | **Đúng** | Ứng viên Bắc trong group tìm việc theo khung giờ cố định quanh lịch học (#254, #287, #292, #298, #307). Part-time UNIQLO yêu cầu tối thiểu 4-5 ngày, 22-25h/tuần (#348); có hỏi "sáng tui đi học" (#39), "sợ không được ca cố định" (#140) |
| H5 | Quy trình tuyển dài, không phản hồi | **Đúng, tín hiệu mạnh nhất** | 24 comment chưa nhận phản hồi / hỏi bao lâu có kết quả (#86-#100, #160); apply tháng 9, giữa tháng 11 mới có thư mời (#38); link lỗi (#113, #115, #127); link tiếng Anh (#111) |
| H6 | Store xa, đi lại bất tiện | **Đúng, dưới dạng "không biết store ở đâu"** | "Ko có ở Hà Đông" (#10), dù AEON Hà Đông có store UNIQLO; "bao h có ở bg" (#116); form chỉ có 2 cơ sở, toàn xa (#58). Ứng viên Bắc lọc việc theo quận/phường (#285, #289, #294) |
| H7 | Điều kiện tuyển bị hiểu là khắt khe | **Đúng** | 32 bình luận UNIQLO: đồn chỉ tuyển người có bằng đại học (#45), FT cao đẳng trở lên (#165), tóc sáng màu bị loại/phải nhuộm lại (#144, #145, #150), hình xăm (#178), ngoại hình (#167), ngoại ngữ (#142), tuổi 30 (#131), không đi làm Tết có bị loại không (#42) |
| Mới | UNIQLO vắng mặt trong lựa chọn của ứng viên Bắc | **Tín hiệu rõ nhất của nghiên cứu** | 0/100 bình luận Bắc ở nguồn không do UNIQLO sở hữu nhắc UNIQLO; không có review UNIQLO kèm location Hà Nội/Hải Phòng trên Note8/Indeed/Glassdoor trong cửa sổ quét; 15/142 bình luận Bắc nhắc UNIQLO, 11 trong đó là reply trên Threads, chủ yếu của nhân viên hoặc người mới trúng tuyển UNIQLO Hà Nội |

## 3. Insight chính

**I1. Ở miền Bắc UNIQLO thua vì vắng mặt, không phải vì bị chê.**
Ứng viên Bắc kể tên Circle K, AEON, Big C, Highlands, Starbucks, KCN, Grab, đóng hàng online, nhưng không nhắc UNIQLO. Phía UNIQLO cũng ít nói với họ: 24/48 post không nêu địa điểm nào, chỉ 1 post nêu tên một store Hà Nội cụ thể. Phần lớn rào cản về lương hay áp lực còn chưa có dịp xuất hiện, vì ứng viên chưa đi tới bước cân nhắc UNIQLO.

**I2. Ứng viên miền Bắc tìm việc theo 3 tiêu chí: gần nhà (theo quận), khớp lịch học, có tiền nhanh.**
Họ đăng tìm việc kiểu "ca chiều quanh Long Biên", "13h-19h quanh La Khê, Văn Quán", "lương trả theo ngày". Tin tuyển chung chung toàn quốc không trả lời được cả 3 câu hỏi đó.

**I3. Offer đã đủ sức cạnh tranh, cái thiếu là cách đóng gói.**
Mức 45k/giờ và "OT tính từng phút, không bắt đền, nghỉ là nghỉ" là bằng chứng mạnh hơn bất kỳ câu khẩu hiệu nào. Nhưng thông tin này hiện chỉ lan qua reply của nhân viên trên Threads, không có trong tin tuyển dụng.

**I4. Mỗi ứng viên rò rỉ ở miền Bắc đắt hơn ở miền Nam.**
Kênh vào đã hẹp, nên một form không phản hồi 2 tuần (#160) hay link lỗi là mất trắng ứng viên. Vấn đề này là toàn quốc, nhưng thị trường có ít người biết đến UNIQLO thì chịu thiệt nặng hơn.

**I5. Điều kiện tuyển mơ hồ khiến ứng viên tự loại mình trước khi nộp.**
Tin đồn chỉ tuyển người có bằng đại học, quy định về tóc, hình xăm, ngoại hình và số giờ part-time tối thiểu đều chưa được giải đáp ở điểm tiếp xúc đầu tiên.

## 4. Đề xuất EB cho miền Bắc
Xếp theo tác động / độ dễ. Mỗi đề xuất có cách test để không triển khai đại trà dựa trên social listening.

| # | Đề xuất | Dựa trên | Cách test / KPI |
|---|---|---|---|
| 1 | **Bản địa hóa tin tuyển theo store + quận** cho 11 store Hà Nội và Hải Phòng: "UNIQLO AEON Hà Đông tuyển part-time - cách bạn X phút", kèm danh sách store đang tuyển | I1, I2, H6; post gắn store tỉnh mới 89-372 comment so với post nhắc Hà Nội 0-8 | A/B trong ad set Hà Nội: creative chung chung vs creative nêu tên store. KPI: CTR, CV/store |
| 2 | **Đưa con số lương lên tiêu đề**: "45.000đ/giờ", "OT tính từng phút", "không bắt đền hàng". Dùng nguyên văn từ nhân viên làm bằng chứng | I3, H2 | A/B thông điệp lương vs thông điệp brand. KPI: CTR, tỷ lệ submit form |
| 3 | **Chặn rò rỉ phản hồi**: xác nhận tự động ngay sau khi nộp, kèm mốc "HR liên hệ trong X ngày"; mẫu trả lời comment hỏi kết quả; form tiếng Việt, kiểm tra link định kỳ | H5, I4 | Khớp với đề xuất Instant Form đã gửi. KPI: thời gian từ nộp đến liên hệ, tỷ lệ CV được gọi |
| 4 | **Thẻ FAQ điều kiện tuyển** gắn vào ad và post: bằng cấp FT/PT, quy định tóc/hình xăm, ngoại ngữ, độ tuổi, số giờ PT tối thiểu, Tết, xếp ca theo lịch học | H7, H4, I5 | **Cần UNIQLO xác nhận chính sách thật trước khi đăng.** KPI: số comment hỏi điều kiện giảm |
| 5 | **Kênh**: đăng và seed trong group việc làm theo quận (Hà Đông, Long Biên, Cầu Giấy, Hải Phòng, Bắc Ninh) và group sinh viên; tận dụng nhân viên store Hà Nội chia sẻ trên Threads | I1, I2; reply tích cực tự phát của nhân viên Hà Nội (#139, #345-#349) | Pilot 2-3 group/quận gắn store tương ứng. KPI: CV có nguồn từ group |
| 6 | **Nói thật về áp lực thể chất** (đứng nhiều, ca 8h + 1,5h nghỉ) đi kèm phúc lợi | H3 | Mục tiêu là giảm nghỉ việc sớm, không phải tăng CV. Theo dõi tỷ lệ nghỉ trong thử việc |

## 5. Cần UNIQLO cung cấp để chốt insight
1. Funnel theo store Bắc vs Nam: lượt xem tin → nộp form → được liên hệ → phỏng vấn → nhận việc, và thời gian phản hồi trung bình. Dùng để kiểm chứng H5/I4 bằng số liệu thật.
2. Chính sách thật về bằng cấp, ngoại hình, số giờ PT tối thiểu, làm Tết. Dùng cho đề xuất 4.
3. Nếu có ngân sách: mini survey 100-200 người 18-25 tuổi ở Hà Nội/Hải Phòng để đo mức độ biết đến UNIQLO như nơi làm việc và kiểm tra H1 (social listening không đo được định kiến).

## Phụ lục - Định nghĩa đếm
- "Nguồn không do UNIQLO sở hữu" = loại các bình luận từ page Uniqlo Vietnam / Uniqlo Vietnam Careers. Bắc: FB group 37 + Voz 26 + Review site 37 = 100 bình luận, 0 nhắc UNIQLO.
- Mức lương đối thủ lấy từ nguyên văn bình luận, không phải số liệu khảo sát lương chính thức.
