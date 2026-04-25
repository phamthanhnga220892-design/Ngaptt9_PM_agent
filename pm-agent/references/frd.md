# Skill: FRD (Functional Requirements Document)

## Mục đích
Tổng hợp yêu cầu chức năng và phi chức năng thành tài liệu kỹ thuật đầy đủ cho Dev và QA.

---

## Thông tin tối thiểu để sinh được artifact
- Ít nhất một số User Story hoặc yêu cầu chức năng
- Không cần đủ toàn bộ BRD + Epic + US + AC + Wireframe

Nếu thiếu BRD → lấy business goals từ context hoặc suy luận từ các US đã có
Nếu thiếu AC → ghi Functional Requirements ở mức mô tả, đánh dấu `[TBD: Cần AC chi tiết]`
Nếu thiếu Non-functional requirements → ghi `[TBD: Cần xác nhận với Tech Lead]`

---

## Nguồn lấy thông tin (theo thứ tự ưu tiên)

### Nguồn chính — Knowledge Base, PRD và các artifact chi tiết

0. **Knowledge Base** (`` — luôn được load tự động):
   - Thuật ngữ nội bộ công ty → dùng cho section 1.3 Glossary (kết hợp với glossary dự án)
   - Hệ thống & Platform → dùng cho section 2.1 Mô tả hệ thống, section 4.2 Tích hợp
   - Hệ thống bên ngoài / Đối tác → dùng cho section 4.2 Tích hợp hệ thống ngoài
   - Quy ước chung → tuân thủ convention khi viết (API naming, ngôn ngữ...)

1. **PRD (nếu đã tồn tại)** — Đây là nguồn ưu tiên cao nhất cho context tổng thể:
   - `00-prd.md` → bức tranh toàn cảnh dự án, changelog
   - `01-problem-statement/overview.md` → business objectives, KPIs, success metrics
   - `01-problem-statement/personas.md` → actor chính, pain points, JTBD
   - `02-detailed-requirements/product-journey.md` → hành trình KH map với tính năng hệ thống
   - `02-detailed-requirements/business-rules.md` → toàn bộ BR chi phối logic FR
   - `03-scope-and-plan/assumptions.md` → giả định kỹ thuật/nghiệp vụ → ghi vào section 2.3
   - `03-scope-and-plan/dependencies.md` → hệ thống phụ thuộc → ghi vào section 4.2
   - `03-scope-and-plan/risks-mitigations.md` → rủi ro ảnh hưởng đến thiết kế FR

   > **Quy tắc đọc PRD:** Agent scan thư mục dự án theo cấu trúc Full PRD (`01-*/`, `02-*/`, `03-*/`, `04-*/`).
   > Nếu tìm thấy → đọc các file liên quan trước khi sinh FR.
   > Nếu không tìm thấy (dự án Lightweight hoặc chưa có PRD) → bỏ qua, dùng các nguồn bên dưới.

2. `context.yaml` → project info, stakeholders, constraints, danh sách artifact đã có
3. Tất cả file Epic trong thư mục dự án → business value, phạm vi module
4. Tất cả file US trong thư mục dự án → yêu cầu chức năng chi tiết
5. Tất cả file AC trong thư mục dự án → Given/When/Then → validation rules, edge cases
6. File API Spec (nếu có) → endpoint, request/response schema → ghi vào trường API của FR
7. File Wireframe (nếu có) → interface requirements, form fields, user flow
8. File Diagram (nếu có) → luồng nghiệp vụ đã được trực quan hóa → tham chiếu hoặc bổ sung
9. Input trực tiếp → thông tin bổ sung từ người dùng

### Cách kết hợp PRD với artifact chi tiết

| Thông tin cần cho FRD | Lấy từ Knowledge Base | Lấy từ PRD | Lấy từ artifact chi tiết |
|---|---|---|---|
| Business objectives, KPIs | — | `01-problem-statement/overview.md` | — |
| Actor, persona | — | `01-problem-statement/personas.md` | US (actor trong "As a...") |
| Business Rules | — | `02-detailed-requirements/business-rules.md` | Ghi trực tiếp trong từng FR |
| Giả định | — | `03-scope-and-plan/assumptions.md` | — |
| Luồng nghiệp vụ tổng quan | — | `02-detailed-requirements/product-journey.md` | Diagram (luồng chi tiết) |
| FR chi tiết (input/output/validation) | — | — | US + AC + API Spec + Wireframe |
| Glossary dự án | — | `04-supplementary/appendix.md` | context.yaml glossary |

> **Nguyên tắc:** PRD cung cấp WHY và WHAT ở mức tổng quan. Artifact chi tiết (US, AC, API Spec, Wireframe) cung cấp HOW ở mức kỹ thuật. FRD kết hợp cả hai: context từ PRD + chi tiết từ artifact.

---

## Functional Requirements
- Mỗi FR tương ứng 1 User Story — viết từ góc độ hệ thống phải làm gì
  - ✅ "Hệ thống hiển thị danh sách bác sĩ lọc theo chuyên khoa"
  - ❌ "Người dùng có thể xem danh sách bác sĩ"
- Phải có Input / Output / Business Rule cho mỗi FR

## Sơ đồ cho FR phức tạp — BẮT BUỘC đánh giá

Khi sinh mỗi FR, agent PHẢI tự đánh giá độ phức tạp logic/nghiệp vụ. Nếu FR có đặc điểm sau thì BẮT BUỘC kèm sơ đồ Mermaid:

**Tiêu chí cần vẽ sơ đồ:**
- Có ≥ 3 bước xử lý tuần tự
- Có ≥ 2 nhánh rẽ điều kiện (if/else, validation pass/fail)
- Có nhiều Business Rule chi phối luồng xử lý
- Có tương tác giữa nhiều actor hoặc hệ thống
- Có xử lý bất đồng bộ, trigger từ module khác
- Có logic rollback, retry, hoặc xử lý lỗi phức tạp

**Quy trình:**

1. **Kiểm tra diagram đã có chưa** — Trước khi vẽ, agent PHẢI scan thư mục `diagrams/` trong dự án:
   - Tìm file `DIAGRAM-*` có tham chiếu đến cùng US Ref hoặc Epic Ref của FR đang viết
   - Nếu đã có diagram phù hợp → **tham chiếu** (link đến file), KHÔNG vẽ lại
   - Nếu chưa có hoặc diagram hiện có không cover đủ luồng chi tiết của FR → vẽ mới inline trong FRD

2. **Tự chọn loại sơ đồ phù hợp** — Agent tự quyết định dựa trên đặc điểm FR:

   | Đặc điểm FR | Loại sơ đồ | Lý do |
   |---|---|---|
   | Luồng xử lý tuần tự, có rẽ nhánh điều kiện, validation | **Activity Diagram** (`flowchart TD`) | Trực quan hóa từng bước + điều kiện |
   | Nhiều actor/hệ thống gọi qua lại theo thứ tự | **Sequence Diagram** (`sequenceDiagram`) | Thể hiện thứ tự tương tác giữa các bên |
   | Dữ liệu chạy qua nhiều thành phần, cần hiểu input/output | **Data Flow** (`flowchart LR`) | Mô tả luồng dữ liệu |
   | Trạng thái entity thay đổi qua nhiều giai đoạn | **State Diagram** (`stateDiagram-v2`) | Mô tả vòng đời trạng thái |

3. **Vẽ inline bằng Mermaid** — Sơ đồ nằm ngay trong FR (sub-section), KHÔNG tạo file diagram riêng
4. **Kèm bảng bước xử lý** — Sau sơ đồ, bổ sung bảng mô tả chi tiết từng bước:

   | STT | Bước xử lý | Mô tả chi tiết | Business Rule |
   |---|---|---|---|
   | 1 | [Tên bước] | [Mô tả] | [BR-NNN hoặc —] |

**Quy tắc:**
- Sơ đồ dùng Mermaid syntax — render được trong Confluence, GitHub
- Tối đa 15 node mỗi sơ đồ — nếu phức tạp hơn thì tách sub-flow
- Label tiếng Việt có dấu
- Nếu FR đơn giản (CRUD cơ bản, chỉ 1-2 bước, không rẽ nhánh) → KHÔNG cần sơ đồ

## Traceability Matrix
Bắt buộc — liên kết FR ↔ BRD ↔ Epic ↔ US ↔ AC

---

## Quy tắc sinh output
- 1 file FRD, đặt tên: `FRD-[ten-du-an].md`
- Phải có mục Open Issues cho các TBD chưa giải quyết
- Path output: theo quy tắc trong steering (Lightweight hoặc Full PRD tùy trạng thái dự án)
- Dùng template: `templates/frd.md`

---

## Sau khi sinh
→ Cập nhật `context.yaml`: `artifacts.frd`
→ Thông báo: "FRD hoàn thành. Toàn bộ artifact đã sẵn sàng để bàn giao."
