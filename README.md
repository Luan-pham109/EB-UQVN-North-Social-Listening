# EB UQVN North - Social Listening

Social listening: vì sao ứng viên Store Staff miền Bắc ngại ứng tuyển UNIQLO / retail.
Muse thu raw data công khai + gắn tag sơ bộ theo codebook. Không kết luận, không insight, không đề xuất ở bước thu thập.

## Cấu trúc
- `brief-and-codebook.md` - brief + codebook + quota + QA
- `pilot/pilot-50-raw.csv` - pilot 50 mention, 16 cột theo codebook (Bắc 25, Nam 7, Không rõ 18, UNIQLO trực tiếp 26)
- `pilot/pilot-source-log.md` - nguồn đã quét, query, số thu/loại, nguồn không truy cập được
- `pilot/pilot-field-notes.md` - ghi chú thực địa, chỉ hiện tượng quan sát được
- `raw_batches/` - batch gốc 4 lane (Facebook, TikTok/Threads, review/forum, bổ sung) + source log từng lane, để đối chiếu mapping id và 20 mention Không rõ chưa vào pilot

## Trạng thái
- Pilot xong 2026-12-14, chờ Luan/Claude check codebook trước khi chạy full tối thiểu 400 mention (>=250 Bắc, >=100 HCM, >=120 UNIQLO).
- Điểm chờ chốt: bằng chứng vùng hiếm nên quota vùng full khó đạt nếu giữ rule chặt; comment hỏi còn tuyển/cơ sở có tính là mention không; nguồn cho 0 mention (TikTok comment, Reddit, reviewcongty.com, Tinhte, YouTube comment, group confession/review công ty) bỏ hay mở quyền truy cập.
