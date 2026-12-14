# Brief + codebook - Social listening UNIQLO Store Staff miền Bắc
Nhận: 2026-12-14 (Luan). Muse chỉ thu raw + gắn tag sơ bộ. KHÔNG kết luận/insight/đề xuất.

## Câu hỏi
1 Barrier ngại/từ chối/bỏ việc bán lẻ, đặc biệt UNIQLO (miền Bắc)
2 Motivation chọn việc FT/PT
3 Alternatives: F&B, KCN Bắc Ninh/Bắc Giang, shipper, livestream/sale online, văn phòng... vì sao
4 Perception UNIQLO as employer: lương, áp lực, văn hóa Nhật, quy trình tuyển, quản lý, đồng nghiệp
5 Khác biệt Bắc vs Nam

## Phạm vi
- Thời gian: 12/2024-12/2026, ưu tiên 12 tháng gần nhất (12/2025-12/2026)
- Địa lý: Hà Nội, Hải Phòng, miền Bắc chính. HCM đối chứng ~25%.
- Đối tượng: 18-28, sinh viên, mới tốt nghiệp, đang làm bán lẻ/F&B/dịch vụ, cựu NV UNIQLO/retail
- Brand: UNIQLO chính; đối chiếu MUJI, Zara, H&M, Decathlon, Aeon, Lotte, Miniso, Routine, Yody, Canifa, Highlands, Starbucks, Circle K, Winmart
- Chỉ dữ liệu công khai. Không tên/SĐT/link profile cá nhân. Ẩn PII trong verbatim bằng [ẩn].

## Nguồn ưu tiên
1. FB groups việc làm HN/HP, part-time sinh viên HN, review công ty, confession ĐH Hà Nội; comment dưới post tuyển dụng UNIQLO VN + retail brands; TikTok "một ngày làm ở UNIQLO"/"làm nhân viên bán hàng"/"nghỉ việc retail" + comment
2. Threads, Voz, Tinhte, Reddit r/VietNam; reviewcongty.com, Glassdoor, Indeed, 1900.com.vn
3. YouTube comment vlog retail, Google Maps review store (phần nhắc nhân viên)

## Keyword
[Brand/Nghề]+[Chủ đề]+[Vùng], gồm teencode/không dấu/viết tắt.
Brand/Nghề: uniqlo, uni, nhân viên bán hàng, nv bán hàng, sale, tư vấn bán hàng, đứng shop, đi làm shop, phục vụ, part time, pt, ca xoay, store staff, retail
Barrier: áp lực, khắt khe, đứng cả ngày, gấp đồ, mệt, lương thấp, lương bèo, ca gãy, cuối tuần, lễ tết, quản lý, bị mắng, phỏng vấn trượt, nhiều vòng, không trả lời, thử việc, nghỉ việc, có nên làm, review, bóc phốt
Định kiến/motivation: học đại học đi bán hàng, bố mẹ không cho, mất mặt, việc tạm, trải nghiệm, kỹ năng, tiếng Anh, văn hóa Nhật, môi trường chuyên nghiệp, thăng tiến, store manager, giảm giá nhân viên, bảo hiểm
So sánh: khu công nghiệp, Samsung, công nhân, shipper, grab, livestream, KOC, F&B, quán cafe, văn phòng, lương miền Nam vs Bắc
Vùng: Hà Nội, HN, Hải Phòng, HP, Cầu Giấy, Long Biên, Hà Đông, Thanh Xuân, miền Bắc

## Lọc
Lấy: ý kiến/trải nghiệm thật về ứng tuyển/làm/bỏ việc retail/UNIQLO; so sánh lựa chọn việc.
Bỏ: post tuyển dụng thuần, spam, quảng cáo, UNIQLO as khách mua hàng (trừ khi nhắc nhân viên), trùng lặp.
Full tối thiểu 400: >=250 Bắc, >=100 HCM, >=120 UNIQLO trực tiếp. Nguồn cạn thì báo số thật, không độn.
Pilot 50 (quota vận hành, tỉ lệ theo full + đa dạng tag): Bắc 30-35, HCM 10-13, còn lại Không rõ nếu có; UNIQLO >=15 (aim 20); có cả Barrier + Motivation + So sánh + Câu hỏi, gồm tín hiệu phản bác giả thuyết.

## Codebook (nhiều tag/mention, ngăn bằng ;)
A journey_stage: Awareness / Cân nhắc / Ứng tuyển / Phỏng vấn-tuyển chọn / Thử việc-onboarding / Đang làm / Nghỉ việc
B evp_pillar: Rewards (lương/thưởng/phúc lợi/bảo hiểm/giảm giá NV) / Opportunity (đào tạo/thăng tiến/kỹ năng/CV) / Work (tính chất việc/ca/thể lực/áp lực KPI/lịch) / People (quản lý/đồng nghiệp/khách) / Organization (brand/văn hóa Nhật/uy tín/ổn định)
C signal_type: Barrier / Motivation / So sánh lựa chọn khác / Câu hỏi-băn khoăn
D other_tag: Định kiến xã hội-gia đình / Đi lại-vị trí store / Quy trình tuyển / Thông tin tuyển dụng thiếu-khó tìm / (để trống nếu không có)
E sentiment: Tích cực / Tiêu cực / Trung tính-hỏi
F region: Bắc (xác nhận) / Bắc (suy đoán) / Nam / Không rõ - PHẢI kèm bằng chứng vùng trong cùng ô, vd "Bắc (xác nhận) - nhắc Aeon Long Biên". Không bằng chứng = Không rõ.
author_type: Sinh viên / Đang làm retail / Cựu NV UNIQLO / Cựu NV retail khác / Phụ huynh / Không rõ

## Output
File1 CSV 1 dòng=1 mention, cột: id,platform,source_name,url,date,region,brand_mentioned,author_type,verbatim,journey_stage,evp_pillar,signal_type,other_tag,sentiment,engagement,context_note
- context_note <=1 câu bối cảnh, không diễn giải. engagement nếu thấy, không thấy để trống.
- low_confidence: thêm vào cuối context_note dạng "[low_confidence: vùng/ngữ cảnh]" nếu mơ hồ.
File2 Source log: nguồn đã quét, query, số thu/loại mỗi nguồn, nguồn không truy cập được.
File3 Ghi chú thực địa <=10 dòng: hiện tượng quan sát được, không kết luận nguyên nhân.

## QA
- Mỗi dòng: url mở được + verbatim nguyên văn (giữ teencode, không sửa/dịch/tóm tắt). Ẩn PII bằng [ẩn].
- Không bịa. Không suy vùng không bằng chứng. Dedupe theo url+verbatim.
- Giả thuyết H1-H6 chỉ để biết hướng quét: thu cả phản bác, không ưu tiên xác nhận.
  H1 định kiến "học xong đi bán hàng"+gia đình Bắc mạnh hơn; H2 lương FT 8-11tr thua KCN/shipper/livestream Bắc; H3 UNIQLO khắt khe/đứng nhiều/gấp đồ/áp lực; H4 ca xoay+cuối tuần/lễ xung lịch học SV HN; H5 quy trình tuyển dài/không phản hồi; H6 store mall xa (Long Biên/Hà Đông/Tây Hồ) đi lại bất tiện.
- Offer bối cảnh: FT 8-11tr/tháng+thưởng, PT 45k/giờ, không cần kinh nghiệm, ca xoay+cuối tuần+lễ, thăng tiến 3-6 tháng.
