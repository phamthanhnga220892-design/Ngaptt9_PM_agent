# Skill: Audit

## Mục đích
Đánh giá chất lượng và tính nhất quán của các artifact đã tạo. Phát hiện thiếu sót, mâu thuẫn, và đề xuất cải thiện — trước khi bàn giao cho Dev hoặc QA.

---

## Thông tin tối thiểu để chạy được
- Ít nhất 1 artifact đã tồn tại trong `docs/` hoặc được paste trực tiếp
- Không cần toàn bộ bộ artifact

---

## Khi nào gọi skill này

| Người dùng nói | Hành động |
|---|---|
| "Review lại...", "Kiểm tra..." | Audit artifact được chỉ định |
| "Artifact có đầy đủ không?" | Audit toàn bộ bộ artifact trong context |
| "PRD và US có nhất quán không?" | Audit cross-artifact consistency |
| "Chuẩn bị bàn giao Dev" | Audit readiness check toàn bộ |

---

## Các loại Audit

### 1. Single Artifact Audit
Kiểm tra chất lượng 1 artifact cụ thể.

**Với PRD:**
- Business Requirements có đo lường được không (có KPI)?
- Out of Scope có rõ ràng không?
- Stakeholders có đầy đủ không?
- Glossary có cover hết thuật ngữ trong document không?

**Với Epic:**
- Business Value có liên kết rõ với PRD không?
- Danh sách User Story có hợp lý về số lượng (2–10)?
- Tên Epic có đặt theo chức năng người dùng không (không phải module kỹ thuật)?

**Với User Story:**
- Format "As a / I want / So that" có đúng không?
- Actor có cụ thể không (không phải "người dùng chung chung")?
- INVEST checklist có pass không?
- Có link đến Epic không?

**Với Acceptance Criteria:**
- Có đủ Happy Path / Edge Cases / Negative Cases không?
- Mỗi "Then" có kiểm chứng được không (không mơ hồ)?
- Given/When/Then có viết đúng cấu trúc không?

**Với FRD:**
- Traceability Matrix có đầy đủ không (FR ↔ US ↔ AC)?
- Non-functional Requirements có cover đủ 5 nhóm không?
- Open Issues có được liệt kê không?

### 2. Cross-Artifact Consistency Audit
Kiểm tra tính nhất quán giữa các artifact với nhau.

**Kiểm tra theo chuỗi:**

```
PRD → Epic: Mỗi Epic có trỏ về ít nhất 1 Business Requirement không?
Epic → US:  Mỗi Epic có ít nhất 2 User Story không?
US → AC:    Mỗi US có AC tương ứng không? (has_ac = true)
AC → FRD:   Mỗi AC có được phản ánh trong FR của FRD không?
```

**Kiểm tra thuật ngữ:**
- Thuật ngữ trong Glossary (BRD) có được dùng nhất quán trong US và AC không?
- Actor trong US có khớp với Stakeholders trong BRD không?

### 3. Readiness Check
Kiểm tra bộ artifact đã đủ điều kiện bàn giao chưa.

| Điều kiện | Kiểm tra |
|---|---|
| BRD đã Approved | `artifacts.brd.status = approved` |
| Tất cả US có AC | `user_stories[].has_ac = true` với tất cả US |
| Không còn TBD quan trọng | Scan toàn bộ file, đếm `[TBD]` còn lại |
| FRD đã có Traceability Matrix | Section 8 trong FRD có đủ row không |
| Open Issues đã resolved | `open_questions[].resolved = true` với tất cả |

---

## Output của Audit

Sinh file `AUDIT-[NGAY]-[pham-vi].md` với cấu trúc sau (path output theo quy tắc trong steering — Lightweight hoặc Full PRD tùy trạng thái dự án):

```
# Audit Report: [Phạm vi]

**Ngày:** [NGÀY]
**Phạm vi:** [Single / Cross-artifact / Readiness]
**Kết quả tổng quan:** Đạt / Cần cải thiện / Chưa đủ điều kiện

## Vấn đề phát hiện

### Nghiêm trọng (cần sửa trước khi bàn giao)
- [Mô tả vấn đề] → [Artifact] → [Gợi ý sửa]

### Cần cải thiện (nên sửa)
- [Mô tả vấn đề] → [Artifact] → [Gợi ý sửa]

### Ghi chú (tùy chọn)
- [Quan sát nhỏ]

## TBD còn lại
| File | Dòng | Nội dung TBD |
|---|---|---|

## Đề xuất bước tiếp theo
[Danh sách ưu tiên việc cần làm]
```

---

## Sau khi Audit
→ Nếu phát hiện vấn đề nghiêm trọng → hỏi: "Bạn muốn tôi sửa ngay artifact nào trước?"
→ Nếu Readiness Check đạt → thông báo: "Bộ artifact đã sẵn sàng bàn giao."
→ Cập nhật `context.yaml → open_questions` nếu phát hiện câu hỏi mới cần xác nhận
