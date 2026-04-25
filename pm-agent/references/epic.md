# Skill: Epic

## Mục đích
Nhóm các User Story liên quan thành một đơn vị chức năng lớn, có thể track trên backlog.

---

## Thông tin tối thiểu để sinh được artifact
- Tên hoặc mô tả nhóm tính năng
- Không cần BRD trước đó

Nếu thiếu BRD → tự tạo BRD stub hoặc lấy business value từ mô tả input
Nếu thiếu business value → suy luận từ tên Epic, đánh dấu `[TBD: Cần xác nhận]`

---

## Nguồn lấy thông tin (theo thứ tự ưu tiên)
1. `context.yaml` → business goals, BRD đã có
2. File BRD (nếu có) → Business Requirements để nhóm Epic cho đúng scope
3. Input trực tiếp → tên tính năng, mô tả chức năng
4. Suy luận từ domain và ngữ cảnh đã biết

---

## Cách nhóm Epic
- Mỗi Epic độc lập về mặt chức năng
- Không quá lớn (> 10 User Story) hoặc quá nhỏ (< 2 User Story)
- Đặt tên theo chức năng người dùng, không theo module kỹ thuật
  - ✅ "Quản lý đặt lịch khám"
  - ❌ "CRUD API bác sĩ"
- Liệt kê sơ bộ User Story dự kiến thuộc Epic

---

## Quy tắc sinh output
- Mỗi Epic = 1 file, đặt tên: `EPIC-[NNN]-[ten-epic].md`
- Phải có BRD Ref — nếu chưa có BRD thì ghi `[TBD: chưa có BRD]`
- Path output: theo quy tắc trong steering (Lightweight hoặc Full PRD tùy trạng thái dự án)
- Dùng template: `templates/epic.md`

---

## Quy tắc viết nội dung — tối ưu cho Jira

> Epic sẽ được tạo trên Jira, nên nội dung phải ngắn gọn, đủ ý, dễ scan nhanh.

**Nguyên tắc chung:**
- Mỗi section viết tối đa 2–3 câu. Không viết đoạn văn dài.
- Ưu tiên bullet points ngắn thay vì câu diễn giải.
- Không lặp lại thông tin đã có ở section khác trong cùng Epic.
- Không liệt kê chi tiết kỹ thuật — chỉ nêu ý chính, chi tiết nằm ở artifact tham chiếu (Wireframe, API Spec, UI Mapping).

**Hướng dẫn từng section:**

| Section | Độ dài tối đa | Cách viết |
|---|---|---|
| Main Customer (Who) | 1 câu | Nêu tên persona / nhóm người dùng chính, không giải thích thêm |
| Overview (What) | 2–3 câu | Tóm tắt chức năng cốt lõi, không mô tả luồng chi tiết |
| Business Value (Why) | 2–4 bullet points | Mỗi bullet = 1 giá trị cụ thể, bắt đầu bằng động từ |
| Acceptance Criteria | 5–8 items | Mỗi item = 1 điều kiện kiểm chứng được, viết ngắn dạng checklist |
| Success Metric | 2–4 items | Mỗi item = 1 chỉ số đo lường cụ thể có con số |
| Detail Requirement | 1 dòng | Link Confluence hoặc ghi TBD |
| User Stories | Bảng | Chỉ liệt kê ID + tên ngắn, không mô tả |
| Ngoài phạm vi | 3–5 bullet points | Mỗi bullet = 1 tính năng loại trừ, viết ngắn |
| Dependencies | Bảng | Chỉ liệt kê dependency chính, không giải thích dài |
| Ghi chú | 2–3 dòng | Chỉ ghi thông tin cần lưu ý, tham chiếu artifact đã có |

**Ví dụ viết tốt vs viết dài:**

❌ Dài:
> Số hóa quy trình đặt lệnh thỏa thuận trái phiếu riêng lẻ — thay thế quy trình thủ công qua điện thoại/fax, giảm thời gian xử lý và rủi ro sai sót

✅ Ngắn:
> Thay thế quy trình đặt lệnh thủ công (điện thoại/fax), giảm sai sót

---

## Sau khi sinh
→ Cập nhật `context.yaml`: `artifacts.epics[]`
→ Gợi ý: "Tôi đã tạo [N] Epic. Bạn muốn tôi viết User Story cho Epic nào trước?"

---

## RICE Scoring — Sắp xếp thứ tự ưu tiên Epic

> Chi tiết công thức và thang điểm xem tại `skills/prioritization.md`. Phần dưới hướng dẫn cách áp dụng riêng ở cấp Epic.

Khi có từ 3 Epic trở lên, dùng RICE scoring để xác định Epic nào triển khai trước.

### Áp dụng RICE ở cấp Epic

Cách tính tương tự BRD nhưng **Reach và Effort ước tính ở mức Epic**:

- **Reach**: Tổng user hưởng lợi từ toàn bộ US trong Epic
- **Impact**: Mức độ Epic này đóng góp vào business goal trong BRD
- **Confidence**: Mức độ chắc chắn của scope (Epic đã có US chi tiết = 80–100%, mới có tên = 50%)
- **Effort**: Tổng effort ước tính cho tất cả US trong Epic (người × sprint)

### Bảng so sánh Epic theo RICE

Sau khi tính xong, sinh bảng tóm tắt trong file Epic overview:

```
| Epic | Reach | Impact | Confidence | Effort | RICE Score | Thứ tự |
|---|---|---|---|---|---|---|
| EPIC-001: Đặt lịch khám | 500 | 3 | 80% | 4 | 300 | 1 |
| EPIC-002: Quản lý hồ sơ | 300 | 2 | 80% | 3 | 160 | 2 |
| EPIC-003: Báo cáo thống kê | 50 | 1 | 100% | 2 | 25 | 3 |
```

### Roadmap Now/Next/Later từ RICE

Sau khi có RICE score, phân loại Epic theo roadmap:

- **Now** (triển khai ngay): RICE score cao nhất, Confidence ≥ 80%
- **Next** (quý tiếp theo): RICE score trung bình hoặc Confidence đang thấp cần validate thêm
- **Later** (tương lai): RICE score thấp hoặc Effort quá lớn so với Impact

Ghi rõ lý do phân loại để PO có thể thảo luận với stakeholder.
