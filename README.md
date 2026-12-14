# EB UQVN North - Social Listening

Social listening: vì sao ứng viên Store Staff miền Bắc ngại ứng tuyển UNIQLO / retail.
Muse thu raw data công khai + gắn tag sơ bộ theo codebook. Không kết luận, không insight, không đề xuất ở bước thu thập.

## Cấu trúc
- `brief-and-codebook.md` - brief + codebook + quota + QA
- `pilot/pilot-50-raw.csv` - pilot 50 mention, 16 cột theo codebook (Bắc 25, Nam 7, Không rõ 18, UNIQLO trực tiếp 26)
- `pilot/pilot-source-log.md` - nguồn đã quét, query, số thu/loại, nguồn không truy cập được
- `pilot/pilot-field-notes.md` - ghi chú thực địa, chỉ hiện tượng quan sát được
- `review/pilot-review-v1.md` - review pilot + quyết định chạy full
- `raw_batches/` - batch gốc 4 lane (Facebook, TikTok/Threads, review/forum, bổ sung) + source log từng lane, để đối chiếu mapping id và 20 mention Không rõ chưa vào pilot

## Trạng thái
- Pilot 50 xong 2026-12-14.
- Pilot review v1 xong 2026-12-14 (`review/pilot-review-v1.md`): đã chốt 3 điểm chờ, codebook lên v1.1. **Muse chạy full theo v1.1**: tối thiểu 400 mention, >=150 Bắc, >=60 Nam, >=150 UNIQLO trực tiếp.
- Output full đặt ở `full/` (raw CSV, source log, field notes), cùng tên file như pilot.
