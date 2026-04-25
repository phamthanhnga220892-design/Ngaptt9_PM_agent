# Skill: Wireframe

## Mục đích
Mô tả cấu trúc giao diện qua quy trình có kế hoạch: phân tích US → lập kế hoạch (nếu cần) → sinh ASCII lo-fi → chuyển Figma-ready JSON khi được xác nhận.

> Nếu yêu cầu liên quan đến sơ đồ luồng, Use Case, System Context, hoặc Data Flow
> → gọi `skills/diagram.md` thay vì skill này

---

## Thông tin tối thiểu để sinh được artifact
- Mô tả hành vi màn hình (từ US, AC, hoặc mô tả tự do)
- Không cần AC hay US hoàn chỉnh trước đó

Nếu chỉ có mô tả tính năng → suy luận layout hợp lý từ hành vi được mô tả
Nếu thiếu platform → mặc định Web Desktop, hỏi sau
Nếu thiếu Design System → dùng placeholder màu chuẩn, ghi chú để Designer điền

---

## Nguồn lấy thông tin (theo thứ tự ưu tiên)
1. File AC liên quan (nếu có) → đọc Given/When/Then để xác định đủ states
2. File User Story liên quan (nếu có) → actor, hành động, luồng chính
3. Input trực tiếp → mô tả màn hình, layout, behavior
4. `context.yaml` → platform, design system đã biết

---

## Bước 0 — Phân loại độ phức tạp

Trước khi gen bất kỳ wireframe nào, agent phân loại độ phức tạp để quyết định flow:

| Tiêu chí | Lightweight | Full Planning |
|---|---|---|
| Số màn hình dự kiến | ≤ 2 | ≥ 3 |
| Số Epic liên quan | 1 | ≥ 2 |
| Hành động | Bỏ qua Bước 0.5, gen ASCII luôn (Bước 1) | Bắt buộc chạy Bước 0.5 trước |

**Cách xác định số màn hình:**
1. Đọc tất cả US/Epic trong feature context
2. Phân tích từng US → xác định US nào cần wireframe riêng, US nào gộp chung, US nào là logic hệ thống (không cần UI)
3. Đếm số màn hình thực tế cần vẽ

---

## Bước 0.5 — Wireframe Planning (bắt buộc khi Full Planning)

> Bước này chỉ chạy khi ≥ 3 màn hình. Mục đích: lập kế hoạch trước khi gen, tránh miss màn hình, dễ track tiến độ.

### Quy trình:

**A. Phân tích màn hình từ US/Epic:**
- Đọc tất cả US trong feature context
- Xác định từng US cần wireframe riêng hay gộp chung
- Loại US không cần wireframe (logic hệ thống, background job, batch processing)
- Ghi rõ lý do gộp hoặc loại

**B. Nhóm wireframe theo Epic/chức năng:**
- Mỗi nhóm tương ứng với 1 Epic hoặc 1 nhóm chức năng liên quan
- Trong mỗi nhóm, liệt kê các màn hình theo thứ tự luồng nghiệp vụ
- Đặt ID wireframe theo format: `WF-[NN]` (đánh số liên tục xuyên suốt các nhóm)

**C. Lập chi tiết cho từng wireframe:**
Mỗi wireframe cần có:
- US Ref (1 hoặc nhiều US)
- Platform (Web / Mobile / Back-office)
- Components chính (liệt kê ngắn gọn)
- States cần cover (Default, Loading, Empty, Error, Success — chọn states phù hợp)
- Lưu ý đặc biệt (nếu có)

**D. Vẽ sơ đồ điều hướng:**
- Mô tả flow giữa các màn hình: màn nào link sang màn nào, qua hành động gì
- Dùng format text đơn giản:
  ```
  WF-01 → click row → WF-02
  WF-02 → nút "Cấp hạn mức" → WF-04
  ```

**E. Sinh file `WIREFRAME-PLAN.md`:**
- Lưu tại: `docs/[project]/02-detailed-requirements/wireframes/WIREFRAME-PLAN.md`
- Dùng template: `templates/wireframe-plan.md`
- Trình bày plan cho người dùng → **chờ xác nhận** → rồi mới bắt đầu gen

### Quy tắc nhóm:

| Tín hiệu | Cách nhóm |
|---|---|
| Dự án có Epic rõ ràng | Nhóm theo Epic — mỗi Epic = 1 nhóm |
| Dự án không có Epic, chỉ có US | Nhóm theo chức năng/actor — VD: nhóm OPS, nhóm NĐTTCNN |
| Dự án có nhiều platform | Nhóm theo platform trước, rồi theo Epic/chức năng bên trong |

### Quy tắc gộp/loại US:

| Tín hiệu | Hành động |
|---|---|
| 2+ US cùng thao tác trên 1 entity, cùng actor, cùng màn hình | Gộp → 1 wireframe, liệt kê tất cả US Ref |
| US mô tả logic hệ thống (validate, tính toán, batch job) | Loại — ghi chú: "Logic hệ thống, thể hiện qua [màn hình liên quan]" |
| US mô tả notification/cảnh báo | Gộp vào màn hình chính nơi notification hiển thị |
| US mô tả widget/component nhỏ (không phải màn hình riêng) | Ghi rõ dạng "Widget" trong plan, vẫn tạo wireframe riêng |

---

## Bước 1 — Sinh ASCII Wireframe (lo-fi)

Sinh bản ASCII trước để người dùng confirm layout. Nhanh, dễ sửa, không mất công.

**Thứ tự gen:**
- Nếu có plan (Full Planning) → gen theo thứ tự trong plan, từ nhóm 1 đến nhóm cuối
- Nếu không có plan (Lightweight) → gen theo thứ tự người dùng yêu cầu

**Quy tắc ASCII:**
- Dùng ký tự `+`, `-`, `|` để vẽ khung
- Dùng `[ ]` cho button, `( )` cho radio/checkbox, `[______]` cho input field
- Dùng `[v]` cho dropdown, `[x]` cho close/delete
- Ghi tên component trong khung, không cần chi tiết pixel
- Chú thích behavior ngay dưới mỗi khu vực bằng `→`

**Ví dụ ASCII:**
```
+--------------------------------------------------+
| LOGO                          [🔔] [Avatar ▼]   |
+--------------------------------------------------+
| [← Quay lại]  Đặt lịch khám                     |
+--------------------------------------------------+
|                                                  |
|  Chọn bác sĩ                                     |
|  +--------------------------------------------+  |
|  | [🔍 Tìm theo tên hoặc chuyên khoa______]   |  |
|  +--------------------------------------------+  |
|  → Lọc real-time khi gõ                          |
|                                                  |
|  +------------------+  +------------------+      |
|  | 👨‍⚕️ BS. Nguyễn A  |  | 👩‍⚕️ BS. Trần B    |      |
|  | Tim mạch         |  | Nhi khoa         |      |
|  | ⭐ 4.8 · 120 ca   |  | ⭐ 4.6 · 89 ca    |      |
|  | [Chọn]           |  | [Chọn]           |      |
|  +------------------+  +------------------+      |
|  → Click "Chọn" → mở lịch trống của bác sĩ      |
|                                                  |
|  [Empty state: "Không tìm thấy bác sĩ phù hợp"] |
|  [Loading: Skeleton 2 card]                      |
|                                                  |
+--------------------------------------------------+
```

**Sau khi sinh ASCII:**
→ Hỏi người dùng: *"Đây là layout sơ bộ. Bạn muốn điều chỉnh gì không, hay có thể chuyển sang Figma JSON?"*
→ **Chờ xác nhận** trước khi sang Bước 2 — không tự động chuyển

**Sau mỗi wireframe ASCII được gen:**
→ Cập nhật trạng thái trong `WIREFRAME-PLAN.md`: `⬜ Chưa gen` → `✅ ASCII done`
→ Thông báo tiến độ: "Đã gen X/Y wireframe"

---

## Bước 2 — Push lên Figma qua The Loom (sau khi xác nhận ASCII)

Chỉ thực hiện khi người dùng xác nhận ASCII đã ổn (nói "ok", "được", "chuyển đi", v.v.)

Agent kích hoạt `loom-figma-skill` và thực hiện theo đúng thứ tự sau:

### Bước 2.0 — Chuẩn bị

1. Xác định **thread** theo quy tắc sau:
   - Nếu yêu cầu liên quan đến **BE** (backend, API, service, data model, server-side logic) → dùng thread `tcbs-backend`
   - Nếu yêu cầu liên quan đến **FE** (giao diện, UI component, màn hình, layout) → dùng thread tương ứng với platform (hỏi người dùng nếu chưa rõ)
   - Nếu yêu cầu liên quan đến **cả FE lẫn BE** → ưu tiên thread của platform FE, ghi chú sẽ tham chiếu `tcbs-backend` cho phần component BE
   - Nếu không xác định được → hỏi người dùng: *"Yêu cầu này liên quan đến FE hay BE? Tôi sẽ dùng thread phù hợp."*
2. Gọi MCP `health` → kiểm tra `{"mcp":"ok","renderer":"ok","relay":"ok"}`. Nếu có component offline → báo người dùng kiểm tra VPN và Figma Desktop + plugin The Loom Bridge
3. Gọi MCP upfront (bắt buộc, theo thứ tự):
   - `get-manifest(thread)` → component index
   - `get-tokens(thread)` → valid token values
   - `get-rules(thread)` → design system rules
   - `get-examples(thread)` → chọn example file phù hợp với màn hình cần gen

### Bước 2.1 — Tạo Checklist

Từ ASCII wireframe đã được duyệt, tạo checklist kỳ vọng:
- `feature-slug`: kebab-case từ tên feature/dự án
- Nhóm theo: Layout & Structure, Content & Data, Design System, DS Rules, Quality
- Lưu tại: `.ai/_figma/{feature-slug}/checklist.md`

### Bước 2.2 — Annotate DS Components lên ASCII

Trước khi gen JSON, cập nhật ASCII wireframe với annotation DS component:
- Mỗi element map sang đúng DS component từ manifest (ưu tiên: DS component → Angular Material → Custom)
- Xác định `Frame/Page` variant phù hợp:

| Màn hình | Frame/Page Type |
|---|---|
| Dashboard, detail, form tự do | `Default/Content/Vertical` |
| Split panel, 2 cột song song | `Default/Content/Horizontal` |
| Có tab switching | `Tabs+Content` |
| Có tab + filter | `Tabs+Filter+Content` |
| CRUD list: tab + filter + table + pagination | `Tabs+Filter+TableSlot+Pagination` |

- Lazy-load component detail khi cần: `get-component-detail(thread, component)` hoặc `get-frame-detail(thread, frame)`
- Trình bày ASCII đã annotate → **hỏi confirm** trước khi gen JSON

### Bước 2.3 — Gen loom-ui-tree/v3 JSON

Sau khi người dùng confirm annotated ASCII:
- Gen `loom-ui-tree/v3` JSON cho từng screen theo đúng schema
- Required fields:
  - `meta.frame.figmaKey` — lấy từ `frames/page.json → variantKeys[type].figmaKey`
  - `meta.frame.title` — tên màn hình
  - Mỗi slot entry cần `slotPath`
  - Mỗi component cần `figmaKey` — lấy từ `get-component-detail`
  - Text nodes cần `fontFamily`: `"Inter"` hoặc `"Roboto"`
- Lưu tại: `.ai/_figma/{feature-slug}/{screen-name}.json`
- Multi-screen: mỗi screen/sheet/dialog là file JSON riêng

### Bước 2.4 — Render lên Figma

Gọi MCP `render-to-figma`:
- Single screen: `render-to-figma({ treesJson: JSON.stringify([<screen JSON>]) })`
- Multi-screen: `render-to-figma({ treesJson: JSON.stringify([<screen1>, <screen2>, ...]) })`

Nếu render fail → dừng, báo lỗi cụ thể, chờ confirm trước khi tiếp tục.

### Bước 2.5 — Audit

So sánh output Figma với checklist, lưu kết quả tại `.ai/_figma/{feature-slug}/audit.md`:
- ✅ PASS: output khớp hoàn toàn
- ❌ FAIL: ghi rõ kỳ vọng vs thực tế
- ⚠️ WARN: không đủ data để auto-verify

**Sau khi hoàn tất:**
→ Cập nhật trạng thái trong `WIREFRAME-PLAN.md`: `✅ ASCII done` → `✅ Figma done`
→ Lưu file wireframe tại: `docs/[project]/02-detailed-requirements/wireframes/WF-[NNN]-[ten-man-hinh].md` (ghi link tới file JSON + audit)

---

## Xử lý khi người dùng muốn bỏ qua Bước 1

Nếu người dùng nói rõ "gen Figma luôn", "bỏ qua ASCII", "chuyển thẳng Figma" → bỏ qua ASCII, chuyển thẳng sang Bước 2 (The Loom flow), bắt đầu từ Bước 2.0.

---

## Quy tắc sinh output

- Plan: `WIREFRAME-PLAN.md` (dùng template `templates/wireframe-plan.md`)
- Bước 1: ASCII, đặt tên: `WF-US-[NNN]-[ten-man-hinh]-ascii.md`
- Bước 2: lưu link tới `.ai/_figma/{feature-slug}/{screen}.json` + audit trong file `WF-US-[NNN]-[ten-man-hinh].md`
- Nếu wireframe gộp nhiều US → dùng US chính (US đầu tiên) trong tên file
- Nếu chưa có US Ref → ghi `[TBD]` hoặc tạo US stub
- Path output: theo quy tắc trong steering (Lightweight hoặc Full PRD tùy trạng thái dự án)
- Dùng template tương ứng: `templates/wireframe-ascii.md` và `templates/wireframe.md`

---

## Sau khi sinh (mỗi wireframe)

1. Cập nhật trạng thái trong `WIREFRAME-PLAN.md` (nếu có plan)
2. Cập nhật feature context (`docs/context.md`):
   - Thêm vào `artifacts.wireframes[]`
   - Set `user_stories[].has_wireframe = true` cho các US liên quan
3. Thông báo tiến độ: "Đã gen X/Y wireframe"

## Sau khi sinh xong tất cả wireframe

→ Gợi ý: "Tất cả wireframe đã hoàn thành. Bạn muốn tiếp tục với API Spec, Diagram, hay FRD?"
