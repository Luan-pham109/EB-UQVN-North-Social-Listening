# Source log - REV1 (Review location batch 1) - 2026-12-14

Thu 39 mention mới: Bắc 21, Nam 16, Không rõ 2 (5%). Brand: Circle K 12, Aeon 11, Starbucks 9, Highlands 3, Winmart 2, Decathlon 2. UNIQLO/MUJI/Zara/H&M: 0 mới đạt chuẩn location+date (xem dưới).
Cách lấy location: trường location nguyên văn trên review; với Note8 dùng thêm trang lọc tỉnh (provinceId=3 Hà Nội, provinceId=4 Hồ Chí Minh) - review nằm trong bộ lọc thì region_evidence ghi rõ dạng này, context_note ghi tiêu đề review để định vị trên trang (Note8 không có permalink từng review trong bản fetch).

## Theo brand x site

### UNIQLO
- Indeed vn.indeed.com/cmp/Uniqlo/reviews + query "site:vn.indeed.com/cmp/Uniqlo/reviews Uniqlo Hà Nội": thấy 5 review VN. Trong cửa sổ date: 06/12/2026 (không location), 30/03/2026 manager Ho Chi Minh City, 16/01/2026 (không location) - cả 3 đã có trong carryover (C1/C2/C3). Thu mới 0, loại 3 trùng + 2 ngoài date (2023, 2020).
- Glassdoor query "Uniqlo Ho Chi Minh City OR Hanoi 2025 2026": 1 review HCM (Uniqlo Vietnam 3 years) đã có carryover C6. Thu mới 0.
- Note8: không tìm thấy trang review UNIQLO/Fast Retailing retail (chỉ job production management - loại production).

### MUJI
- Note8 Muji Retail (Việt Nam) 6 review: HN 30/03/2026 + HCM 19/01/2025 đã có carryover C10/C11; còn lại 2023 trở về trước. Thu mới 0.
- Glassdoor MUJI Hanoi "Good benefit" đã có carryover C9. Thu mới 0.

### Aeon
- Note8 AEON MALL: trang tổng 86 review; lọc Hà Nội (provinceId=3) 20 review, đọc hết: thu 10 Bắc (25/05/2026-31/12/2024), loại: 1 trùng carryover C12 (01/06/2026), office/intern/không T7-CN 5, ngoài date 3 (2023), generic/khó xác định vai trò bán hàng 1 (25/02/2025 lương cứng thấp).
- Note8 lọc Hồ Chí Minh (provinceId=4): trang không mở được (fetch lỗi 1 lần, không retry theo quy tắc tool). Nam Aeon bù bằng Glassdoor.
- Glassdoor AEON Sales: thu 1 Nam (Sales, Former employee, Ho Chi Minh City, 28/08/2026); các review còn lại ngoài VN (Petaling Jaya, Hong Kong) loại.
- Indeed Aeon Việt Nam: review có location đều 2018-2020, ngoài date. Thu 0.

### Decathlon
- Glassdoor Decathlon Ho Chi Minh City (69 review, bản fetch mất date/vị trí): thu 1 Nam, low_confidence=date; ngữ cảnh.
- Glassdoor Q&A Decathlon: thu 1 Bắc (Former employee, Hanoi, "best human company"), date không hiện, low_confidence=date; ngữ cảnh.
- Indeed Decathlon VN: review HCM đều production/quality/operation office hoặc ngoài date. Thu 0. Note8: không có trang review Decathlon VN.

### Zara / H&M
- Glassdoor/Indeed/Note8 query Zara, H&M Vietnam Hanoi/Ho Chi Minh sales: không thấy review nhân viên tại VN trong cửa sổ date (toàn ngoài VN hoặc tin tuyển dụng). Thu 0 cả hai brand.

### Starbucks (bù vùng)
- Note8 Starbucks Việt Nam 49 review; lọc Hà Nội 10 review: thu 5 Bắc trong date, loại 5 ngoài date (2024-05 trở về trước, gồm bản GL dịch máy). Lọc Hồ Chí Minh 37 review: thu 4 Nam, loại: IT/office 3 (01/04/2026 System Admin, 23/03/2026 IT Supervisor, 02/03/2026 khối văn phòng), trùng verbatim với bản HN 10/04/2025 1 (01/03/2025), ngoài date còn lại.
- Indeed Starbucks VN: HN 07/04/2026 + HCM 31/03/2026 đã có carryover C15/C16. Thu mới 0.

### Circle K (bù vùng)
- Note8 Vòng Tròn Đỏ 43 review; lọc Hà Nội 7: thu 3 Bắc, loại 4 ngoài date. Lọc Hồ Chí Minh 35: thu 9 Nam, loại: trùng carryover 2 (03/03/2026 C?/D8, 21/01/2026 D9), office/thiết kế-thi công/phối hợp nhà phân phối 4, review quá mỏng "Tạm Tạm tạm" 1, ngoài date còn lại.
- Indeed Circle K VN: review có location HN/HCM đều 2024-10 trở về trước (ngoài cửa sổ) hoặc không location. Thu 0.

### Highlands (bù vùng)
- Note8 Highlands Coffee 19 review; lọc Hà Nội 2 review đều 2023 (không render nội dung). Thu: 1 Nam (nội dung nhắc chi nhánh CM q7), 2 Không rõ (không trường location, nội dung F&B phục vụ rõ), loại office/intern/thực tập và ngoài date còn lại. Indeed Highlands HN đều 2019 trở về trước.

### Winmart (bù vùng)
- Note8 VINMART+ JSC 5 review; lọc Hà Nội 3: thu 2 Bắc trong date, loại 1 ngoài date (2023).

## Trang không mở được / giới hạn
- Note8 Aeon lọc Hồ Chí Minh (?provinceId=4): fetch lỗi, không retry; Aeon Nam chỉ có 1 từ Glassdoor.
- Glassdoor bản fetch thường mất date/vị trí từng review (Decathlon HCM, Q&A) - 2 dòng này low_confidence=date; ngữ cảnh.
- Note8 không có permalink từng review trong bản fetch: url = trang lọc tỉnh + tiêu đề review trong context_note.
- Hải Phòng: không thấy review nào có location Hải Phòng ở các brand/site trên trong cửa sổ date.
