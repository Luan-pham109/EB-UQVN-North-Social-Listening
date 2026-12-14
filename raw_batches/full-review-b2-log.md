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
