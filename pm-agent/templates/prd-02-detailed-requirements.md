# Detailed Requirements (The WHAT)

## Product Journey

[Hành trình KH từ bước tiếp cận đến việc sử dụng sản phẩm. Các step sử dụng của KH được map với từng tính năng chính và các step xử lý trên các entity]

```mermaid
[Mermaid diagram ở đây — hoặc link đến file diagram riêng]
```

---

## Functional Requirements (Epics/Features)

[Những nhóm chức năng chính và giá trị mang lại cho người dùng]

> Chi tiết từng Epic: xem `epics/EPIC-NNN-xxx.md`
> Chi tiết từng User Story: xem `user-stories/US-NNN-xxx.md`

**Danh sách Epic:**

| Epic | Description | Components | Priority |
|---|---|---|---|
| EPIC-001: [Tên] | [Mô tả] | [Component 1, 2, 3] | Must / Should / Nice |

---

## User Stories

[Mỗi user story mô tả hành vi người dùng và outcome mong muốn]

| Story | Acceptance Criteria | Priority | Jira link |
|---|---|---|---|
| As a [role], I want [capability] so that [benefit] | [AC tóm tắt] | P1/P2/P3 | [Link] |

> Chi tiết: xem `user-stories/US-NNN-xxx.md`

---

## Business Rules

[Các quy tắc nghiệp vụ và logic hệ thống, sản phẩm cần tuân thủ]

| ID | Rule | Áp dụng cho | Ghi chú |
|---|---|---|---|
| BR-001 | [Mô tả quy tắc] | [Module / Epic] | [...] |

---

## UX/UI Design & Mockups

[Đính kèm link Figma và các màn hình chính]

| Màn hình | Figma link | US Ref | Ghi chú |
|---|---|---|---|
| [Tên màn hình] | [Link] | US-NNN | [...] |

> Chi tiết wireframe: xem `wireframes/` hoặc file wireframe riêng

---

## Non-Functional Requirements

| Loại | Scope | Tiêu chí |
|---|---|---|
| **Hiệu năng** | [Function/system cụ thể] | CCU: [N] / TPS: [N] / Response time: [N]ms |
| **Bảo mật** | Toàn hệ thống | Tuân thủ quy chuẩn bảo mật ANTT TCBS |
| **Hỗ trợ** | Toàn hệ thống | [Mô tả mong muốn về dịch vụ hỗ trợ] |
| **Yêu cầu khác** | Toàn hệ thống | [VD: Thời gian lưu trữ dữ liệu GD ít nhất 5 năm] |

> Chi tiết kỹ thuật đầy đủ: xem `frd.md` nếu có
