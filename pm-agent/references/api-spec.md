# Skill: API Spec

## Mục đích
Mô tả các API endpoint cần xây dựng bằng Markdown — dễ đọc, không cần tool. PM dùng để thống nhất contract với Dev trước khi code.

---

## Thông tin tối thiểu để sinh được artifact
- Ít nhất 1 User Story hoặc mô tả tính năng cần API
- Không cần FRD hay Wireframe hoàn chỉnh trước đó

Nếu đã có FRD → lấy Functional Requirements làm cơ sở cho endpoint
Nếu đã có UI Mapping → lấy danh sách API call từng màn hình
Nếu chỉ có US → suy luận endpoint từ hành động người dùng

---

## Nguồn lấy thông tin (theo thứ tự ưu tiên)
1. File FRD → Functional Requirements, Interface Requirements
2. File UI Mapping (nếu có) → danh sách API từng màn hình cần gọi
3. File US + AC → hành động người dùng → suy ra endpoint cần có
4. File BRD → business rules áp dụng vào validation logic
5. `context.yaml` → platform, tech stack, existing_systems
6. Source code (Brownfield) → extract endpoint đã có, tránh duplicate

---

## Quy trình sinh API Spec — 3 bước BẮT BUỘC

### Bước A.1: Sinh API Checklist (trước khi gen spec)

> Bước này BẮT BUỘC. Agent KHÔNG được gen API Spec chi tiết khi chưa có Checklist được người dùng xác nhận.

**Quy trình:**
1. Agent tổng hợp từ User Stories + Wireframes + Business Rules → liệt kê tất cả endpoint cần có
2. Sinh file `API-checklist.md` đặt trong `02-detailed-requirements/api-specs/`
3. Trình bày checklist cho người dùng
4. Hỏi: "Danh sách API đã đủ chưa? Cần thêm/bớt endpoint nào không?"
5. Người dùng có thể: thêm, bớt, sửa mô tả, gộp/tách endpoint
6. **Chỉ khi người dùng xác nhận OK → mới chuyển sang Bước B**

**Format API Checklist:**

```markdown
# API Checklist — [Tên dự án]

**Ngày tạo:** [NGÀY]
**Tổng số endpoint:** [N]

| # | Method | Endpoint | Mô tả | US Ref | Wireframe Ref | Epic | Status |
|---|---|---|---|---|---|---|---|
| 1 | POST | /path | Mô tả ngắn | US-NNN | WF-US-NNN | EPIC-NNN | [ ] |
| 2 | GET | /path | Mô tả ngắn | US-NNN | WF-US-NNN | EPIC-NNN | [ ] |
```

- Cột **Status**: `[ ]` = chưa gen, `[x]` = đã gen xong
- Cột **Wireframe Ref**: link đến wireframe sử dụng endpoint này (nếu có)

### Bước A.2: Xác định Authorization Roles (trước khi gen spec chi tiết)

> Bước này chạy SAU khi API Checklist được duyệt, TRƯỚC khi gen spec chi tiết.
> Mục đích: đảm bảo mỗi endpoint đều có phân quyền rõ ràng — không để Dev tự suy luận.

**Quy trình:**
1. Agent hỏi người dùng: "Hệ thống có những role nào cần phân quyền cho các API này? (VD: OPS, Admin, CAFFEIN_MAKER, Viewer, Khách hàng...)"
2. Người dùng cung cấp danh sách roles
3. Agent tổng hợp thành **Authorization Matrix** — bảng mapping role × endpoint
4. Trình bày matrix cho người dùng review
5. Người dùng xác nhận hoặc chỉnh sửa
6. **Chỉ khi matrix được duyệt → mới chuyển sang Bước B**

**Format Authorization Matrix** (ghi vào cuối file `API-checklist.md`):

```markdown
## Authorization Matrix

**Danh sách Roles:**

| # | Role | Mô tả |
|---|---|---|
| 1 | [Tên role] | [Mô tả ngắn — ai thuộc role này, dùng ở đâu] |

**Ma trận phân quyền:**

| # | Endpoint | [Role 1] | [Role 2] | [Role 3] | Ghi chú |
|---|---|---|---|---|---|
| 1 | POST /path | ✅ | ✅ | ❌ | [Ghi chú nếu có điều kiện đặc biệt] |
| 2 | GET /path | ✅ | ✅ | ✅ | — |
```

**Quy tắc:**
- Mỗi endpoint trong checklist PHẢI có ít nhất 1 role được phép truy cập
- Nếu endpoint chỉ dành cho internal system (không qua user role) → ghi rõ "System/Internal"
- Nếu có điều kiện phân quyền phức tạp (VD: chỉ được phép khi trạng thái = X) → ghi vào cột Ghi chú
- Authorization Matrix sẽ được dùng làm nguồn chính cho section **5.2. Authorization Rules** trong mỗi API Spec chi tiết

---

### Bước B: Gen API Spec chi tiết (sau khi checklist + authorization matrix được duyệt)

**Quy trình:**
1. Agent hỏi: "Bạn muốn gen toàn bộ API hay chọn từng API?"
2. Nếu "toàn bộ" → agent gen lần lượt tất cả endpoint theo template
3. Nếu "từng API" → người dùng chỉ định endpoint → agent gen endpoint đó
4. Khi gen section **5.2. Authorization Rules** → lấy dữ liệu từ Authorization Matrix đã duyệt ở Bước A.2
5. Sau khi gen xong mỗi endpoint → **tự động cập nhật Status trong API-checklist.md**: `[ ]` → `[x]`
6. Agent thông báo tiến độ: "Đã gen X/Y API. Tiếp tục?"

**Quy tắc:**
- Mỗi endpoint gen ra PHẢI tuân thủ 100% template `templates/api-spec.md`
- Agent tự chạy checklist kiểm tra section trước khi thông báo hoàn tất (theo Bước 1.5 trong steering)
- Khi gen xong tất cả → thông báo: "Đã hoàn tất toàn bộ API Spec. Checklist 100%."

---

## Cấu trúc API Spec (Markdown)

### 1. Tổng quan
- Base URL, Authentication, Content-Type
- Danh sách endpoint tóm tắt theo nhóm chức năng

### 2. Chi tiết từng endpoint

Mỗi endpoint mô tả đủ các mục:

```
### [METHOD] /[endpoint]

**Mô tả:** [Endpoint này làm gì]
**Auth:** Có / Không — [Loại: Bearer Token / API Key / ...]
**US Ref:** US-[NNN]

**Request**

| Tham số | Vị trí | Kiểu | Bắt buộc | Mô tả |
|---|---|---|---|---|
| [tên] | path / query / body | string / int / bool | Có / Không | [Mô tả + rule] |

Body ví dụ (nếu có):
{
  "[field]": "[giá trị ví dụ]"
}

**Response thành công**

HTTP [200/201] — [Mô tả]
{
  "[field]": "[kiểu và mô tả]"
}

**Response lỗi (tóm tắt)**

| HTTP Code | Message | Mô tả ngắn |
|---|---|---|
| 400 | Bad Request | Dữ liệu đầu vào không hợp lệ — xem chi tiết mã lỗi tại Mục 6 |
| 401 | Unauthorized | Token hết hạn hoặc không hợp lệ |
| 404 | Not Found | Resource không tìm thấy |
| 409 | Conflict | Dữ liệu xung đột |

> **Lưu ý:** Mục 3.3 chỉ liệt kê HTTP status code tổng quát để Dev đọc nhanh.
> Chi tiết từng mã lỗi nội bộ, message hiển thị cho user, và hướng xử lý → xem **Mục 6. Danh sách mã lỗi**.

**Business Rules**
- [Rule nghiệp vụ quan trọng Dev cần biết]
- [VD: Chỉ được hủy nếu còn ít nhất 4 giờ]
```

---

## Quy tắc đặt tên endpoint
- Dùng danh từ số nhiều: `/appointments`, `/doctors`
- Không dùng động từ trong URL: `/getAppointments` ❌ → `/appointments` ✅
- Nested resource: `/appointments/{id}/notes`

## Quy tắc HTTP Method
- `GET` — đọc dữ liệu
- `POST` — tạo mới
- `PUT` — cập nhật toàn bộ
- `PATCH` — cập nhật một phần
- `DELETE` — xóa

## Quy tắc HTTP Status Code
- `200` OK · `201` Created · `204` No Content
- `400` Bad Request · `401` Unauthorized · `403` Forbidden · `404` Not Found · `409` Conflict · `500` Server Error

---

## Quy tắc sinh output
- 1 file per module, đặt tên: `API-[ten-module].md`
- Toàn bộ Markdown, không có YAML
- Business rules phải được ghi rõ trong từng endpoint
- Path output: theo quy tắc trong steering (Lightweight hoặc Full PRD tùy trạng thái dự án)
- Dùng template: `templates/api-spec.md`

---

## Sau khi sinh
→ Cập nhật `context.yaml`: `artifacts.api_specs[]`
→ Gợi ý: "API Spec xong. Bạn muốn tôi tạo UI Mapping để map endpoint này với từng màn hình không?"
