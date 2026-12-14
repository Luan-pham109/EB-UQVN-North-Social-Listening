# Pilot review v1 - Claude (thay Luan) - 2026-12-14
Pilot 50 đạt yêu cầu về format và QA verbatim (6/6 khớp). Codebook dùng được, cần sửa nhỏ. Chạy full theo các quyết định dưới đây. Codebook v1.1 đã cập nhật trong `brief-and-codebook.md`.

## 1. Quyết định 3 điểm đang chờ

### 1.1 Vùng hiếm -> nới quota, KHÔNG nới rule bằng chứng
- Quota full mới (tối thiểu 400 mention): **>=150 Bắc** (xác nhận + suy đoán có căn cứ), **>=60 Nam**, **>=150 UNIQLO trực tiếp**. Không rõ vùng vẫn thu nếu có nội dung, không giới hạn.
- "Bắc (suy đoán)" chỉ hợp lệ khi có 1 trong các căn cứ: (a) nguồn là group/page/thread gắn vùng Bắc; (b) cùng tác giả nhắc địa danh/trường/store Bắc ở chỗ khác trong cùng thread; (c) trường location trên review site. **Không suy vùng từ giọng/từ địa phương.**
- Tách bằng chứng vùng ra cột riêng `region_evidence` (xem codebook v1.1).

### 1.2 Comment hỏi "còn tuyển không / cơ sở nào" -> CÓ tính, nhưng tag riêng + giới hạn
- `signal_type` mới: `Logistics-hỏi tuyển`. Chỉ dùng khi comment chỉ hỏi còn tuyển/cơ sở/ca, không kèm ý kiến.
- Tối đa **40 dòng** loại này trong full, mỗi quận/store tối đa 2 dòng. Ưu tiên dòng nhắc quận/store cụ thể hoặc ca/giờ.
- Nếu comment có thêm ý kiến (vd "nộp form lâu chưa thấy email") -> tag Barrier/Câu hỏi như cũ, không tính vào giới hạn 40.

### 1.3 Nguồn 0 mention
- **Bỏ:** Reddit, reviewcongty.com, Tinhte, YouTube comment, Google Maps (chỉ ra góc nhìn khách).
- **Không join group** confession/review công ty. Bỏ.
- **TikTok:** thử lại 1 lần trên trang video cụ thể (video UNIQLO VN tuyển dụng, video "một ngày làm ở UNIQLO" tiếng Việt). Không đọc được comment thì bỏ, ghi vào source log.

## 2. Dồn lực vào nguồn đã cho kết quả
1. **Thread mining Threads:** đọc toàn bộ replies các thread viral về UNIQLO: pilot id 40 (16.7K likes, 290 replies), id 44, thread gốc của id 33 ("góc khuất nhân viên UNIQLO", 7749 cmt). Đây là nguồn giàu nhất, ưu tiên số 1.
2. **Comment toàn bộ post tuyển dụng** Uniqlo Vietnam + Uniqlo Vietnam Careers 12/2024-12/2026 (không chỉ 2-3 post).
3. **Indeed / Glassdoor / Note8:** lọc review theo location Hà Nội/Hải Phòng cho UNIQLO, MUJI, Aeon, Decathlon, Zara, H&M.
4. **Threads search** thêm: "uniqlo hà nội", "làm uni", "part time uniqlo", "store staff uniqlo", "phỏng vấn uniqlo", "nghỉ uniqlo".
5. **Voz:** thread về làm bán hàng/part-time/so lương ở Hà Nội.

## 3. Loại khỏi dataset (khi chạy full, giữ nguyên trong batch gốc)
| Pilot id | Lý do |
|---|---|
| 11 | "dạ 2 days ạa" - mảnh trả lời, không có nghĩa nếu tách khỏi ngữ cảnh. Nếu giữ thì context_note phải ghi câu hỏi gốc |
| 16 | Review Aeon về OT văn phòng, không phải store staff |
| 24 | Góc nhìn khách mua hàng, không phải ứng viên/nhân viên |

## 4. Lỗi format cần sửa ở full
- URL trùng ở nhiều dòng (Circle K, Note8, Indeed, Voz page-4): dùng **permalink cấp comment/review** khi có (`comment_id`, `#post-xxx` trên Voz). Không có thì giữ URL trang + ghi vị trí trong context_note.
- Date trống: giữ dòng nhưng ghi `low_confidence` ở cột riêng (xem codebook v1.1), không chỉ nhét vào context_note.
- `author_type` Không rõ 30/50: nếu thread cho biết (vd "mình đang làm U", "e svien") thì phải tag, đừng để Không rõ.

## 5. Bổ sung giả thuyết hướng quét (vẫn thu cả phản bác)
- H7: Điều kiện tuyển được hiểu là khắt khe (bằng đại học/cao đẳng, bắt buộc làm Tết/lễ, PT chỉ ở vài store) làm ứng viên tự loại.
