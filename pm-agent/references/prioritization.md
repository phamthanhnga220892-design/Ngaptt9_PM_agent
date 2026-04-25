# Skill: Prioritization

## Mục đích
Giúp PM/PO/BA chọn đúng framework ưu tiên cho từng ngữ cảnh — tính năng, requirement, Epic, hay backlog item. Không có 1 framework phù hợp mọi tình huống.

---

## Thông tin tối thiểu để sinh được artifact
- Danh sách ít nhất 3 item cần ưu tiên (tính năng, requirement, Epic, story...)
- Không cần artifact nào trước đó

---

## Chọn đúng framework theo ngữ cảnh

| Ngữ cảnh | Framework phù hợp | Lý do |
|---|---|---|
| Có data, cần scoring có căn cứ | **RICE** | Tính toán dựa trên số, giảm bias |
| Sprint planning, cần phân loại nhanh | **MoSCoW** | Đơn giản, align nhanh với team |
| Muốn hiểu loại giá trị tính năng mang lại | **Kano** | Phân biệt must-have vs. delight vs. indifferent |
| Cần ra quyết định nhanh, ít data | **ICE** | Nhẹ hơn RICE, tính trong 5 phút |
| Nhiều stakeholder, cần consensus | **Dot Voting** | Tránh HiPPO effect, ra quyết định nhóm |

---

## Framework 1: RICE

*(Đã có trong BRD và Epic — xem chi tiết tại skills/brd.md)*

```
RICE = (Reach × Impact × Confidence) / Effort
```

Dùng khi: Có đủ data để ước tính Reach và Effort.

---

## Framework 2: MoSCoW

Phân loại item vào 4 nhóm:

| Nhóm | Ý nghĩa | Tiêu chí |
|---|---|---|
| **Must have** | Bắt buộc — không có thì sản phẩm không chạy được | Nếu thiếu → release thất bại |
| **Should have** | Quan trọng — nên có trong version này | Có thể delay nhưng ảnh hưởng trải nghiệm |
| **Could have** | Tốt nếu có — thêm vào nếu còn capacity | Không có cũng không sao |
| **Won't have** | Không làm lần này — ghi rõ để tránh hỏi lại | Scope cut có lý do |

**Quy tắc dùng MoSCoW:**
- Must have không nên chiếm quá 60% capacity sprint
- Won't have phải ghi rõ lý do — không phải "bỏ vĩnh viễn" mà là "không làm lần này"
- Mỗi item phải được team đồng thuận trước khi gắn nhãn

---

## Framework 3: Kano Model

Phân loại tính năng theo loại giá trị mang lại cho người dùng:

| Loại | Ý nghĩa | Ví dụ | Khi nào dùng |
|---|---|---|---|
| **Basic / Must-be** | Người dùng mặc định phải có — thiếu thì bực | Đăng nhập, lưu dữ liệu | Làm trước, đừng bỏ |
| **Performance** | Càng tốt càng hài lòng | Tốc độ tải trang, độ chính xác | Đầu tư tương xứng với kỳ vọng |
| **Excitement / Delighter** | Bất ngờ dễ chịu — không có cũng không sao | Gợi ý thông minh, animation | Làm sau khi Basic đã ổn |
| **Indifferent** | Người dùng không quan tâm | Tính năng ít ai dùng | Cân nhắc bỏ hoặc để sau |
| **Reverse** | Có còn gây khó chịu hơn không có | Notification quá nhiều | Loại bỏ |

**Cách dùng Kano:**
1. List tính năng đang cân nhắc
2. Phân loại theo 5 nhóm trên dựa trên user research / intuition
3. Ưu tiên: Basic trước → Performance → Excitement
4. Không làm Indifferent và Reverse

---

## Framework 4: ICE Score

Phiên bản nhẹ hơn RICE — dùng khi cần ra quyết định nhanh:

```
ICE = Impact × Confidence × Ease
```

| Yếu tố | Thang điểm | Ý nghĩa |
|---|---|---|
| **Impact** | 1–10 | Mức độ tác động đến mục tiêu quan trọng nhất |
| **Confidence** | 1–10 | Mức độ chắc chắn của ước tính (10 = có data, 1 = đoán) |
| **Ease** | 1–10 | Độ dễ implement (10 = rất dễ, 1 = cực khó) |

**Ví dụ:**
```
Tính năng: Thêm bộ lọc tìm kiếm
- Impact:     8  (nhiều user cần, ảnh hưởng retention)
- Confidence: 7  (có feedback từ 5 user)
- Ease:       6  (UI đơn giản, backend phức tạp hơn)
ICE = 8 × 7 × 6 = 336
```

---

## Framework 5: Dot Voting

Dùng khi có nhiều stakeholder cần đồng thuận:

**Quy trình:**
1. List tất cả item cần ưu tiên (post-it hoặc bảng)
2. Mỗi người được [N] dot để bỏ vào item quan trọng nhất (thường N = 3–5)
3. Có thể bỏ nhiều dot vào 1 item nếu thấy rất quan trọng
4. Tổng dot = thứ tự ưu tiên
5. Thảo luận kết quả — đặc biệt các item có ý kiến trái chiều

**Lưu ý:** Dot Voting không dùng một mình — dùng sau khi đã có danh sách sơ bộ từ RICE/ICE/MoSCoW.

---

## Output của Prioritization

Sinh file `PRIO-[ten-scope].md` với nội dung sau (path output theo quy tắc trong steering — Lightweight hoặc Full PRD tùy trạng thái dự án):
- Framework đã dùng và lý do chọn
- Bảng tính điểm
- Kết quả xếp hạng
- Quyết định cuối cùng và lý do (nếu có điều chỉnh so với điểm tính)
- Dùng template: `templates/prioritization.md`

---

## Sau khi sinh
→ Cập nhật `context.yaml`: `artifacts.prioritization[]`
→ Nếu input là Epic list → gợi ý cập nhật Roadmap
→ Nếu input là requirement list → gợi ý cập nhật BRD Priority column
