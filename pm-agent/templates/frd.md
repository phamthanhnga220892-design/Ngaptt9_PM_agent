# Functional Requirements Document (FRD)
## [EPIC-NNN]: [Tên Epic / Module]

**Dự án:** [Tên dự án]
**Version:** 1.0
**Ngày tạo:** [NGÀY]
**Tạo bởi:** PM Agent
**Epic Ref:** EPIC-[NNN]
**Status:** Draft / In Review / Approved

---

## 1. Giới thiệu

### 1.1 Mục đích
[Mục đích của tài liệu FRD này và đối tượng đọc: Dev Team, QA, Tech Lead, OPS...]

### 1.2 Phạm vi
[Phạm vi module được mô tả — liệt kê các chức năng chính dạng bullet list]

### 1.3 Glossary

| Thuật ngữ | Định nghĩa |
|---|---|
| [Thuật ngữ] | [Định nghĩa — lấy từ context glossary, bổ sung thêm nếu cần] |

### 1.4 Tài liệu tham chiếu

| Tài liệu | Đường dẫn |
|---|---|
| Epic | `epics/EPIC-[NNN]-xxx.md` |
| User Stories | `user-stories/US-[NNN] → US-[NNN]` |
| API Spec | `api-specs/API-xxx.md` |
| Wireframes | `wireframes/WF-US-[NNN]-xxx.md` |
| Business Rules | `business-rules.md` |
| Sơ đồ | `diagrams/DIAGRAM-xxx.md` |

---

## 2. Tổng quan hệ thống

### 2.1 Mô tả hệ thống
[Mô tả tổng quan module — kiến trúc, vai trò trong hệ thống lớn, người dùng chính]

### 2.2 Sơ đồ ngữ cảnh

```
[Hệ thống ngoài A] ──→ [Module đang mô tả] ──→ [Module liên quan B]
                              ↑                          ↓
                    [Loại người dùng]            [Module liên quan C]
```

### 2.3 Giả định
- [Giả định 1 — ghi rõ mã nếu có: A-001]
- [Giả định 2]

---

## 3. Functional Requirements

> Mỗi FR tương ứng 1 chức năng cụ thể. Viết từ góc độ hệ thống phải làm gì.
> Đánh số liên tục: FR-001, FR-002, ...

### 3.1 FR-001: [Tên yêu cầu chức năng]

| Thuộc tính | Nội dung |
|---|---|
| **US Ref** | US-[NNN] |
| **Mô tả** | [Hệ thống phải làm gì — góc độ hệ thống, không phải người dùng] |
| **Input** | [Dữ liệu đầu vào — ghi rõ field nào bắt buộc (*)] |
| **Output** | [Kết quả trả về — liệt kê các field chính] |
| **API** | `[METHOD] /api/v1/[endpoint]` |
| **Business Rule** | [BR-NNN: Mô tả ngắn. Liệt kê tất cả BR liên quan] |
| **Validation** | [Các rule validate — client-side và server-side] |
| **Error** | [HTTP code: mô tả điều kiện lỗi] |
| **Trigger** | [Nếu FR được trigger tự động từ module khác — ghi rõ nguồn trigger] |
| **Priority** | Must / Should / Nice-to-have |

> **Ghi chú:** Các trường Validation, Error, Trigger là tùy chọn — chỉ ghi khi FR có logic phức tạp.
> Trường API và Business Rule nên có cho mọi FR.

#### [Tùy chọn] Sub-section cho FR phức tạp

Khi FR có luồng xử lý phức tạp (nhiều bước, nhiều nhánh rẽ, nhiều validation), bổ sung:

##### Sơ đồ Activity — [Tên luồng]

```mermaid
flowchart TD
    Start([Start]) --> A[Bước 1]
    A --> B{Điều kiện?}
    B -->|Có| C[Xử lý A]
    B -->|Không| D[Xử lý B]
    C --> End([End])
    D --> End
```

##### Bảng mô tả chi tiết bước xử lý

| STT | Bước xử lý | Mô tả chi tiết | Business Rule |
|---|---|---|---|
| 1 | [Tên bước] | [Mô tả chi tiết hành động, input/output, điều kiện] | [BR-NNN hoặc —] |
| 2 | [Tên bước] | [...] | [...] |

---

### 3.2 FR-002: [Tên yêu cầu chức năng]
*(cấu trúc tương tự FR-001)*

---

## 4. Interface Requirements

### 4.1 Giao diện người dùng
Tham chiếu wireframe:

| Màn hình | Wireframe | US Ref |
|---|---|---|
| [Tên màn hình] | `wireframes/WF-US-[NNN]-xxx.md` | US-[NNN] |

### 4.2 Tích hợp hệ thống ngoài

| Hệ thống | Loại | Giao thức | Mô tả |
|---|---|---|---|
| [Tên hệ thống] | Internal API / External / Event | REST/HTTPS / Event | [Mô tả mục đích tích hợp] |

---

## 5. Ràng buộc kỹ thuật
- Platform: [Tên platform]
- Auth: [Phương thức xác thực]
- API: [RESTful / GraphQL / gRPC], base URL `[base-url]`
- Database: [TBD: Confirm với Tech Lead]
- [Các ràng buộc khác: concurrency, caching, ...]

---

## 6. Traceability Matrix

| FR ID | BR Ref | Epic | US Ref | API Endpoint |
|---|---|---|---|---|
| FR-001 | BR-[NNN] | EPIC-[NNN] | US-[NNN] | [METHOD] /[endpoint] |
| FR-002 | — | EPIC-[NNN] | US-[NNN] | [METHOD] /[endpoint] |

---

## 7. Open Issues

| ID | Vấn đề | Người phụ trách | Hạn xử lý |
|---|---|---|---|
| TBD-001 | [Câu hỏi cần xác nhận] | [PO / BA / Tech Lead] | [Trước Sprint N] |
