# Skill: User Story

## Mục đích
Mô tả tính năng từ góc nhìn người dùng, đủ để Dev hiểu cần làm gì và QA biết cần test gì.

---

## Thông tin tối thiểu để sinh được artifact
- Actor (vai trò người dùng) + hành động + lợi ích
- Không cần Epic hay BRD trước đó

Nếu thiếu Epic → tự tạo Epic stub từ tên tính năng
Nếu thiếu actor → lấy từ `context.yaml → stakeholders`, hoặc suy luận từ mô tả
Nếu thiếu lợi ích → suy luận từ hành động, đánh dấu `[TBD: Confirm với PO]`

---

## Nguồn lấy thông tin (theo thứ tự ưu tiên)
1. `context.yaml` → stakeholders, glossary, business rules
2. File Epic liên quan (nếu có) → scope, business value
3. File BRD (nếu có) → Business Requirements để story không ra ngoài phạm vi
4. Input trực tiếp → extract actor, hành động, lợi ích, business rules ẩn
5. Suy luận hợp lý từ domain

---

## Quy tắc viết "Mô tả"
- **Là một**: role cụ thể — không dùng "người dùng" chung chung
- **Tôi muốn**: hành động cụ thể, đo được
- **Để**: lợi ích thực sự, không lặp lại hành động
- Ngôn ngữ đơn giản — không dùng jargon kỹ thuật trong Mô tả

---

## Quy tắc viết nội dung — tối ưu cho Jira

> User Story sẽ được tạo trên Jira, nên nội dung phải ngắn gọn, đủ ý, dễ scan nhanh.

**Nguyên tắc chung:**
- Artifact chỉ gồm: Tiêu đề, Mô tả (As a/I want/So that), Design link, Technical Notes, Acceptance Criteria
- Không viết đoạn văn dài, không mô tả luồng chi tiết — luồng nằm ở Wireframe/UI Mapping
- Acceptance Criteria: 4–8 items, mỗi item = 1 câu ngắn, kiểm thử được
- Không liệt kê Dependencies, Definition of Done trong artifact — những phần này quản lý trên Jira

**INVEST Checklist — check ngầm:**
Agent tự kiểm tra INVEST (Independent, Negotiable, Valuable, Estimable, Small, Testable) trước khi sinh output. Nếu không đạt → tách nhỏ hoặc điều chỉnh. KHÔNG ghi INVEST Checklist vào artifact.

---

## Quy tắc sinh output
- Mỗi User Story = 1 file, đặt tên: `US-[NNN]-[ten-story].md`
- Phải có Epic Ref — nếu chưa có Epic thì ghi `[TBD]` hoặc ref về stub
- Có link Design nếu đã có Wireframe trong context
- Path output: theo quy tắc trong steering (Lightweight hoặc Full PRD tùy trạng thái dự án)
- Dùng template: `templates/user-story.md`

---

## Sau khi sinh
→ Cập nhật `context.yaml`: `artifacts.user_stories[]`
→ Gợi ý: "Bạn muốn tôi viết Acceptance Criteria ngay không?"
