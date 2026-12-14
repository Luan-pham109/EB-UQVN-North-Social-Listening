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
