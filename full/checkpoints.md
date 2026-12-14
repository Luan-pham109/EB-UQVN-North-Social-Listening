# Full checkpoints v1.1
- Carryover migrate: 66 dòng (pilot 47 + leftover 20 - P3 cap Logistics Hạ Long; loại P11/P16/P24 theo review). Bắc 21 (xác nhận 19, suy đoán 2), Nam 7, Không rõ 38, UNIQLO 35, Logistics 9/40.
- Cần mới: +334 tổng, +128 Bắc, +53 Nam, +115 UNIQLO. Quota: 400 / Bắc 150 / Nam 60 / UNIQLO 150.
- Batch 1 đang chạy 4 lane: FB Uniqlo/Careers comment, Threads viral (cap 60/thread, 150 tổng), Review location, Nam+search/groups/Voz/TikTok-1-lần.
- Checkpoint bắt buộc sau batch 2 (~200 mới): Bắc tổng <80 thì dừng báo interim.

## Checkpoint sau ~200 mention mới (batch 1 gộp 4 lane = 206 mới sau dedupe) - DỪNG THEO RULE
- Thu thô: FB Uniqlo/Careers 62, Threads viral 56, Review location 39, Nam/search/groups/Voz 53. Dedupe chéo loại 4 (NAM1-03/25/52/53 trùng FBU). Mới hợp lệ: 206.
- Tổng gồm carryover 66: 272/400. Bắc 64/150 (xác nhận 50 gồm 21 dòng review ghi "Bắc" sẽ chuẩn hoá Bắc (xác nhận) theo location, suy đoán 14), Nam 60/60 ĐẠT, Không rõ 148, UNIQLO 155/150 ĐẠT, Logistics 26/40.
- Bắc 64 < 80 tại mốc ~200 mới -> DỪNG, báo interim cho Claude, không chạy tiếp.
- Bắc theo lane mới: FB Uniqlo 2/62, Threads viral 2/56, Review location 21/39, Nam/search 18/53 (trước dedupe chéo).

## Lane bù Bắc + gộp cuối (2026-12-14)
- Review location mở rộng +12 Bắc, FB groups scope Bắc +41, Voz +19, Threads search gắn vùng +6 (9/9 query, không 429). Tổng bù +78 Bắc.
- Dataset cuối 350: Bắc 142/150 (xác nhận 111, suy đoán 31), Nam 60/60, Không rõ 148, UNIQLO 161/150, Logistics 28/40. Bắc >= sàn 100, xuất full; tổng <400 do không độn Không rõ.
- Output files/full/: full-raw.csv, full-source-log.md, full-field-notes.md, uniqlo-recruitment-posts-index.csv (48 post).
