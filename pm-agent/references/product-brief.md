# Skill: Product Brief

## Mục đích
Tóm tắt bài toán, giải pháp, người dùng và tiêu chí thành công thành 1 tài liệu ngắn gọn — dùng để align stakeholder cấp cao trước khi đi vào BRD chi tiết. PM dùng để bàn giao, PO dùng để kick-off sprint đầu tiên.

> Nằm sau Brainstorming, trước BRD. Nếu đã có Brainstorming output → đọc hướng đi đã chọn và tổng hợp vào Product Brief.

---

## Thông tin tối thiểu để sinh được artifact
- Vấn đề đã được xác định (từ Discovery hoặc mô tả trực tiếp)
- Ít nhất 1 nhóm người dùng mục tiêu
- Hướng giải pháp sơ bộ

---

## Nguồn lấy thông tin (theo thứ tự ưu tiên)
1. File Brainstorming (nếu có) → hướng đi đã chọn, tính năng đề xuất, trade-off
2. File Discovery (nếu có) → vấn đề, root cause, JTBD, tiêu chí thành công
3. File Persona (nếu có) → người dùng mục tiêu, pain points
4. `context.yaml` → project info, stakeholders, business goals
5. Input trực tiếp từ người dùng

---

## Cấu trúc Product Brief

### 1. One-sentence value proposition
Viết theo cấu trúc:
> "Cho [đối tượng], [tên sản phẩm/tính năng] là [loại giải pháp] giúp [lợi ích chính], khác với [giải pháp hiện tại] ở chỗ [điểm khác biệt]."

Ví dụ:
> "Cho bệnh nhân bận rộn, tính năng đặt lịch online là công cụ tự phục vụ giúp đặt lịch khám trong dưới 3 phút, khác với gọi điện thoại ở chỗ không bị chờ máy và có thể đặt 24/7."

### 2. Problem statement
- Vấn đề cụ thể là gì?
- Ai bị ảnh hưởng, tần suất như thế nào?
- Chi phí hiện tại của vấn đề (thời gian / tiền / rủi ro)?

### 3. Target users
- Người dùng chính: [role, đặc điểm, nhu cầu cốt lõi]
- Người dùng phụ (nếu có)
- Negative ICP: ai KHÔNG phải đối tượng của sản phẩm này

### 4. Proposed solution
- Giải pháp đề xuất là gì — mô tả ở mức tính năng lớn, không đi vào chi tiết kỹ thuật
- Tại sao đây là hướng đi đúng?
- MVP là gì — điều tối thiểu cần có để deliver value?

### 5. Success metrics (SMART)
Tối thiểu 2–3 chỉ số đo được:
- Leading indicator (kết quả sớm thấy được): VD tỷ lệ chuyển đổi, số lượt dùng
- Lagging indicator (kết quả kinh doanh): VD doanh thu, retention, NPS

### 6. Scope
- In scope: tính năng / luồng được bao gồm trong version này
- Out of scope: rõ ràng những gì không làm — tránh scope creep
- Assumptions: giả định đang dựa vào

### 7. Risks & open questions
- Rủi ro kỹ thuật / nghiệp vụ lớn nhất
- Câu hỏi cần xác nhận trước khi bắt đầu build

### 8. Timeline sơ bộ
- Discovery done: [ngày]
- Design / BRD done: [ngày]
- Dev start: [ngày]
- Target launch: [ngày]

---

## Quy tắc sinh output
- Toàn bộ Product Brief không dài hơn 1–2 trang A4
- Dùng ngôn ngữ business, không dùng jargon kỹ thuật
- Mỗi section tối đa 5–7 dòng — nếu cần chi tiết hơn thì đẩy xuống BRD
- Đặt tên file: `PRODUCT-BRIEF-[ten-du-an].md`
- Path output: theo quy tắc trong steering (Lightweight hoặc Full PRD tùy trạng thái dự án)
- Dùng template: `templates/product-brief.md`

---

## Sau khi sinh
→ Cập nhật `context.yaml`: `artifacts.product_brief`
→ Đọc bảng "Gợi ý tiếp theo" trong `ba-po-agent.md` để xác định artifact kế tiếp dựa trên trạng thái artifact hiện có trong `context.yaml`. KHÔNG gợi ý cố định — artifact tiếp theo phụ thuộc vào những gì đã có.

