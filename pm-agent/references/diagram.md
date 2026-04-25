# Skill: Diagram

## Mục đích
Sinh sơ đồ trực quan phục vụ phân tích và tài liệu hóa nghiệp vụ. Giúp PM truyền đạt luồng quy trình, phạm vi hệ thống và quan hệ dữ liệu một cách rõ ràng cho cả stakeholder lẫn Dev.

---

## Thông tin tối thiểu để sinh được artifact
- Mô tả luồng, quy trình, hoặc danh sách actor/use case
- Không cần artifact nào trước đó — có thể sinh từ mô tả tự do

---

## Chọn đúng loại sơ đồ theo ngữ cảnh

> **Nguyên tắc:** Chỉ sinh 1 loại sơ đồ phù hợp nhất với ngữ cảnh. Không sinh nhiều loại cùng lúc trừ khi người dùng yêu cầu rõ ràng.

Agent đọc ngữ cảnh và chọn theo bảng sau:

| Ngữ cảnh nhận được | Loại phù hợp | Lý do |
|---|---|---|
| Mô tả quy trình nghiệp vụ, tài liệu nghiệp vụ, meeting notes về quy trình | **Business Process Flow** | Trực quan hóa luồng ai làm gì, theo thứ tự nào |
| Đã có BRD — quy trình nghiệp vụ đơn giản, 1-2 actor | **Business Process Flow** | Trực quan hóa luồng quy trình trong BRD |
| Đã có BRD/PRD — nhiều actor (≥3), quy trình end-to-end, cần import Confluence | **Activity Diagram BPMN (multi-swimlane)** | Sơ đồ BPMN chuyên nghiệp, export draw.io + preview offline |
| Người dùng nói "BPMN", "vẽ sơ đồ nghiệp vụ BPMN", "sơ đồ swimlane" | **Activity Diagram BPMN (multi-swimlane)** | Yêu cầu rõ ràng loại BPMN |
| Đã có BRD — nhiều actor, phân chia trách nhiệm rõ, KHÔNG cần Confluence | **Activity Diagram** | Dùng Mermaid, đơn giản hơn |
| Đề cập đến tích hợp hệ thống ngoài, nhiều service, third-party | **System Context** | Làm rõ ranh giới hệ thống và các bên liên quan |
| Source code nhiều layer, cần hiểu luồng gọi API | **Sequence Diagram** | Mô tả thứ tự giao tiếp kỹ thuật giữa các thành phần |
| Nhiều actor tham gia, hành động song song, điều kiện phức tạp | **Activity Diagram** | Phân chia trách nhiệm qua swimlane |
| Source code / FRD đề cập data model, luồng dữ liệu | **Data Flow** | Mô tả dữ liệu đi qua hệ thống như thế nào |

### Khi ngữ cảnh không rõ, chọn theo artifact đang có

```
Đang viết / vừa có BRD, quy trình đơn giản          → Business Process Flow
Đang viết / vừa có BRD, nhiều actor/bên, cần Confluence → Activity Diagram BPMN (multi-swimlane)
Đang viết / vừa có BRD, nhiều actor/bên, không cần Confluence → Activity Diagram
Đang phân tích quy trình nghiệp vụ                   → Business Process Flow
Đang viết FRD, có tích hợp ngoài                      → System Context
Đang viết AC cho luồng phức tạp                       → Activity Diagram
Đang viết FRD phần technical                          → Sequence Diagram
Có source code hoặc data model                        → Data Flow
```

### Khi nào sinh nhiều loại

Chỉ sinh nhiều loại khi:
- Người dùng chỉ định rõ: *"Vẽ cả Use Case và Activity cho tính năng này"*
- Các loại bổ sung cho nhau và đều cần thiết — ví dụ System Context + Sequence Diagram khi viết FRD cần cả 2

---

## Tổng quan output theo loại sơ đồ

| Loại | Output | Mermaid? |
|---|---|---|
| Loại 1 — Business Process Flow | 1 file `.md` | ✅ Có |
| Loại 2 — Use Case Diagram | 3 file: `.md` + `.drawio` + `_preview.html` | ❌ Không — UML chuẩn BABOK, dùng draw.io + SVG |
| Loại 3 — System Context | 1 file `.md` | ✅ Có |
| Loại 4 — Data Flow Diagram | 1 file `.md` | ✅ Có |
| Loại 5 — Sequence Diagram | 1 file `.md` | ✅ Có |
| Loại 6 — Activity Diagram (Mermaid) | 1 file `.md` | ✅ Có |
| **Loại 7 — Activity Diagram BPMN (multi-swimlane)** | **3 file**: `.md` + `.drawio` + `_preview.html` | ❌ Không — tham chiếu file `.drawio` và `_preview.html` |

---

## 7 loại sơ đồ được hỗ trợ

### Loại 1 — Business Process Flow (Luồng quy trình nghiệp vụ)

**Dùng khi:** Mô tả quy trình hiện tại hoặc tương lai — ai làm gì, theo thứ tự nào, rẽ nhánh ở đâu.

**Nguồn lấy thông tin:**
1. Meeting notes / tài liệu nghiệp vụ → extract các bước, điều kiện, actor
2. User Story + AC → chuyển Happy Path / Edge Case thành luồng
3. Mô tả tự do → phân tích và sắp xếp thành bước tuần tự

**Cú pháp Mermaid:**
```
flowchart TD
  Start([Bắt đầu]) --> A[Bước 1: Tên bước]
  A --> B{Điều kiện rẽ nhánh?}
  B -->|Có| C[Xử lý A]
  B -->|Không| D[Xử lý B]
  C --> E[Bước tiếp theo]
  D --> E
  E --> End([Kết thúc])
```

**Quy tắc:**
- Mỗi actor (người/hệ thống thực hiện) được nhóm vào `subgraph` riêng nếu có nhiều bên tham gia
- Node hình chữ nhật = hành động, hình thoi = quyết định, hình oval = start/end
- Tối đa 12 node mỗi diagram — nếu phức tạp hơn thì tách thành sub-process riêng
- Ghi chú điều kiện rẽ nhánh trên mũi tên

**Tên file:** `DIAGRAM-BPF-[ten-quy-trinh].md`

---

### Loại 2 — Use Case Diagram (theo chuẩn BABOK / UML)

**Dùng khi:** Cần trình bày phạm vi chức năng từ góc nhìn người dùng — thường dùng độc lập hoặc kết hợp với BRD khi stakeholder cần bức tranh tổng thể "ai dùng cái gì". Không phải lựa chọn mặc định cho BRD — ưu tiên BPF hoặc Activity Diagram khi BRD mô tả quy trình.

**Chuẩn áp dụng:** BABOK v3 — Technique 10.47 Use Cases and Scenarios + UML Use Case Diagram notation.

**Nguồn lấy thông tin:**
1. `context.yaml → stakeholders` → danh sách actor (primary / secondary)
2. File Epic + User Story → các use case cụ thể
3. BRD In Scope → phạm vi chức năng (system boundary)
4. Mô tả tự do → extract actor và chức năng

**Các thành phần UML Use Case Diagram (theo BABOK):**

| Thành phần | Ký hiệu UML | Mô tả |
|---|---|---|
| Actor | Hình người (stick figure) | Người hoặc hệ thống bên ngoài tương tác với solution. Primary actor khởi tạo use case, secondary actor hỗ trợ |
| Use Case | Hình oval (ellipse) | Mô tả 1 goal mà actor muốn đạt được thông qua solution. Tên = Động từ + Danh từ |
| System Boundary | Hình chữ nhật bao quanh | Ranh giới solution — tất cả use case nằm bên trong, actor nằm bên ngoài |
| Association | Đường nối liền | Actor ↔ Use Case — actor có quyền truy cập chức năng đó |
| `<<include>>` | Mũi tên nét đứt → | Use case gốc luôn gọi use case được include. Dùng khi có logic dùng chung |
| `<<extend>>` | Mũi tên nét đứt → | Use case mở rộng chèn thêm hành vi vào use case gốc (tùy điều kiện). Use case gốc phải hoạt động độc lập |

**Quy tắc phân biệt `<<include>>` và `<<extend>>`:**
- `<<include>>`: Use case A **luôn cần** use case B để hoàn thành → A --include--> B
- `<<extend>>`: Use case C **có thể** chèn thêm vào use case D trong điều kiện nhất định → C --extend--> D. Use case D phải hoạt động bình thường mà không cần C

**Quy tắc đặt tên Use Case (BABOK):**
- Tên = Động từ + Danh từ (VD: "Đặt lệnh mua", "Phê duyệt đăng ký")
- Mô tả goal từ góc nhìn actor, không mô tả nội bộ hệ thống
- Mỗi use case = 1 goal hoàn chỉnh mà actor muốn đạt được

**Quy tắc Actor (BABOK):**
- Primary actor: khởi tạo use case, đặt bên trái diagram
- Secondary actor: hỗ trợ use case, đặt bên phải diagram
- Mỗi actor có tên duy nhất = vai trò (không dùng tên cá nhân)
- Hệ thống bên ngoài cũng có thể là actor (VD: HSBC, SMS Gateway)

**Output: 3 file** (giống Loại 7 — vì Mermaid không hỗ trợ đúng chuẩn UML Use Case Diagram)

| # | File | Nội dung |
|---|---|---|
| 1 | `.md` | Mô tả mục đích, bảng actor, bảng use case, quan hệ include/extend, giải thích. **KHÔNG chứa Mermaid** — tham chiếu tới `.drawio` và `_preview.html` |
| 2 | `.drawio` | File draw.io XML theo chuẩn UML Use Case notation |
| 3 | `_preview.html` | File HTML thuần SVG inline — preview offline, có nút tải PNG |

> **Lý do không dùng Mermaid:** Mermaid không hỗ trợ đúng chuẩn UML Use Case Diagram (không có stick figure actor, không có system boundary rectangle, không có `<<include>>`/`<<extend>>` notation). Dùng draw.io + SVG preview để đảm bảo đúng chuẩn BABOK/UML.

**Quy tắc sinh file `.drawio` cho Use Case:**

```xml
<!-- System Boundary -->
<mxCell id="boundary" value="Tên hệ thống" style="shape=rect;rounded=0;fillColor=#f5f5f5;strokeColor=#666;dashed=0;fontStyle=1;verticalAlign=top;fontSize=14;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y" width="W" height="H" as="geometry"/>
</mxCell>

<!-- Actor (stick figure) -->
<mxCell id="actor_id" value="Tên Actor" style="shape=umlActor;verticalLabelPosition=bottom;verticalAlign=top;html=1;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y" width="30" height="55" as="geometry"/>
</mxCell>

<!-- Use Case (ellipse) -->
<mxCell id="uc_id" value="Tên Use Case" style="ellipse;whiteSpace=wrap;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y" width="160" height="60" as="geometry"/>
</mxCell>

<!-- Association (actor ↔ use case) -->
<mxCell id="assoc_id" edge="1" source="actor_id" target="uc_id" style="endArrow=none;" parent="1">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>

<!-- Include relationship -->
<mxCell id="inc_id" value="&lt;&lt;include&gt;&gt;" edge="1" source="uc_source" target="uc_target" style="dashed=1;endArrow=open;endSize=12;fontStyle=2;" parent="1">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>

<!-- Extend relationship -->
<mxCell id="ext_id" value="&lt;&lt;extend&gt;&gt;" edge="1" source="uc_extending" target="uc_base" style="dashed=1;endArrow=open;endSize=12;fontStyle=2;" parent="1">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>
```

**Quy tắc sinh file `_preview.html` cho Use Case:**
- Actor: vẽ stick figure bằng SVG (`<circle>` cho đầu, `<line>` cho thân/tay/chân)
- Use Case: `<ellipse>` với text bên trong
- System Boundary: `<rect>` nét liền bao quanh tất cả use case, có title ở trên
- Association: `<line>` nét liền (không mũi tên)
- `<<include>>`: `<line>` nét đứt + mũi tên mở + label "<<include>>"
- `<<extend>>`: `<line>` nét đứt + mũi tên mở + label "<<extend>>"
- Primary actor bên trái, secondary actor bên phải
- Tiếng Việt có dấu

**Bảng Use Case Description (trong file `.md`):**

Mỗi use case cần có bảng mô tả theo BABOK:

| Trường | Mô tả |
|---|---|
| ID | Mã use case (VD: UC-001) |
| Tên | Động từ + Danh từ |
| Goal | Mô tả ngắn kết quả thành công từ góc nhìn primary actor |
| Primary Actor | Actor khởi tạo use case |
| Secondary Actor | Actor hỗ trợ (nếu có) |
| Preconditions | Điều kiện phải đúng trước khi use case bắt đầu |
| Trigger | Sự kiện khởi tạo use case |
| Basic Flow | Luồng chính — chuỗi bước ngắn nhất để đạt goal |
| Alternative Flows | Luồng thay thế — cách khác để đạt goal |
| Exception Flows | Luồng ngoại lệ — khi goal không đạt được |
| Post-conditions | Điều kiện phải đúng sau khi use case hoàn tất |
| Business Rules | BR liên quan |

> **Ghi chú:** Bảng Use Case Description chi tiết có thể được sinh riêng cho từng use case (1 file/UC) hoặc gộp trong file `.md` tùy quy mô. Với dự án lớn (>10 UC), nên tách file riêng.

**Tên file:** `DIAGRAM-UC-[ten-he-thong].md` + `[Ten_he_thong]_UseCase.drawio` + `[Ten_he_thong]_UseCase_preview.html`

---

### Loại 3 — System Context (C4 Level 1)

**Dùng khi:** Mô tả hệ thống đang xây dựng tích hợp với hệ thống ngoài nào, người dùng nào tương tác trực tiếp.

**Nguồn lấy thông tin:**
1. `context.yaml → business_context.existing_systems` → hệ thống đang tích hợp
2. BRD Dependencies → hệ thống / team phụ thuộc
3. FRD Interface Requirements → external system interfaces
4. Mô tả tự do → extract các bên liên quan

**Cú pháp Mermaid C4:**
```
C4Context
  title Sơ đồ ngữ cảnh hệ thống — [Tên hệ thống]

  Person(patient, "Bệnh nhân", "Đặt lịch, xem kết quả")
  Person(doctor, "Bác sĩ", "Quản lý lịch khám")
  Person(admin, "Admin", "Quản trị hệ thống")

  System(system, "[Tên hệ thống]", "Mô tả ngắn hệ thống đang xây")

  System_Ext(his, "HIS", "Hệ thống quản lý bệnh viện")
  System_Ext(sms, "SMS Gateway", "Gửi thông báo")
  System_Ext(payment, "Cổng thanh toán", "Xử lý thanh toán")

  Rel(patient, system, "Sử dụng", "Web/Mobile")
  Rel(doctor, system, "Sử dụng", "Web")
  Rel(admin, system, "Quản trị", "Web")
  Rel(system, his, "Đồng bộ dữ liệu", "API")
  Rel(system, sms, "Gửi SMS", "API")
  Rel(system, payment, "Xử lý thanh toán", "API")
```

**Quy tắc:**
- Chỉ vẽ hệ thống đang xây (`System`) và các thành phần bên ngoài (`System_Ext`)
- Không đi sâu vào nội bộ hệ thống ở level này
- Label trên mũi tên: mô tả mục đích tích hợp + protocol nếu biết
- Nếu chưa biết hệ thống ngoài → đánh dấu `[TBD]` và ghi chú

**Tên file:** `DIAGRAM-CTX-[ten-he-thong].md`

---

### Loại 4 — Data Flow Diagram

**Dùng khi:** Mô tả dữ liệu nào được tạo ra ở đâu, chạy qua các thành phần nào, lưu ở đâu — giúp BA/Dev thống nhất về luồng dữ liệu.

**Nguồn lấy thông tin:**
1. Source code (Brownfield) → extract entity, API input/output
2. FRD Data Requirements → entity và quan hệ
3. User Story + AC → dữ liệu input/output của từng chức năng
4. Mô tả tự do → xác định các thực thể dữ liệu chính

**Cú pháp Mermaid:**
```
flowchart LR
  subgraph Nguồn dữ liệu
    U[👤 Người dùng]
    EXT[Hệ thống ngoài]
  end

  subgraph Xử lý
    API[API Service]
    SVC[Business Service]
  end

  subgraph Lưu trữ
    DB[(Database)]
    CACHE[(Cache)]
  end

  U -- "Thông tin đặt lịch" --> API
  API -- "Validate & parse" --> SVC
  SVC -- "Lưu lịch hẹn" --> DB
  SVC -- "Cache session" --> CACHE
  EXT -- "Dữ liệu bác sĩ" --> SVC
  DB -- "Kết quả truy vấn" --> API
  API -- "Response JSON" --> U
```

**Quy tắc:**
- Label trên mũi tên = tên dữ liệu / loại dữ liệu đang chuyển
- Hình trụ = nơi lưu trữ (DB, Cache, File)
- Phân biệt rõ dữ liệu vào (input) và dữ liệu ra (output) cho mỗi thành phần
- Nếu có dữ liệu nhạy cảm (PII, payment) → đánh dấu rõ trong label

**Tên file:** `DIAGRAM-DFD-[ten-luong].md`

---

### Loại 5 — Sequence Diagram

**Dùng khi:** Mô tả thứ tự giao tiếp giữa các thành phần theo thời gian — ai gọi ai, truyền gì, nhận gì. Đặc biệt hữu ích để mô tả luồng API, luồng xác thực, hoặc tương tác phức tạp giữa nhiều service.

**Nguồn lấy thông tin:**
1. Acceptance Criteria → lấy Given/When/Then để xác định các bên tham gia và thứ tự hành động
2. User Story → actor chính và mục tiêu cần đạt
3. Source code (Brownfield) → extract method calls, API calls giữa các layer
4. Mô tả tự do → xác định các participant và thứ tự tương tác

**Cú pháp Mermaid:**
```
sequenceDiagram
  title Luồng đặt lịch khám

  actor BenhNhan as Bệnh nhân
  participant App as Ứng dụng
  participant API as API Service
  participant DB as Database
  participant SMS as SMS Gateway

  BenhNhan->>App: Chọn bác sĩ + khung giờ
  App->>API: POST /api/appointments
  API->>DB: Kiểm tra slot còn trống
  DB-->>API: Slot available

  alt Slot còn trống
    API->>DB: Lưu lịch hẹn
    DB-->>API: appointment_id
    API->>SMS: Gửi SMS xác nhận
    SMS-->>API: Sent OK
    API-->>App: 201 Created {id, time}
    App-->>BenhNhan: Hiển thị xác nhận

  else Slot đã hết
    API-->>App: 409 Conflict
    App-->>BenhNhan: Thông báo hết slot, gợi ý giờ khác
  end
```

**Quy tắc:**
- Dùng `actor` cho người dùng, `participant` cho hệ thống / service
- Mũi tên `-->>` cho response (đứt nét), `->>`  cho request (liền nét)
- Dùng `alt / else` để mô tả rẽ nhánh điều kiện
- Dùng `loop` để mô tả lặp lại (polling, retry)
- Dùng `Note over` để chú thích logic quan trọng
- Tối đa 6–8 participant — nếu nhiều hơn thì tách thành nhiều diagram theo sub-flow
- Mỗi diagram chỉ mô tả 1 luồng cụ thể (1 US hoặc 1 AC)

**Tên file:** `DIAGRAM-SEQ-[ten-luong].md`

---

### Loại 6 — Activity Diagram (Mermaid)

**Dùng khi:** Mô tả luồng hoạt động chi tiết của 1 quy trình — bao gồm hành động song song, điều kiện, vòng lặp, và các swimlane phân chia trách nhiệm giữa các bên. Phù hợp hơn Business Process Flow khi cần thể hiện concurrency hoặc phân chia trách nhiệm rõ ràng. Dùng khi KHÔNG cần export draw.io / preview offline.

**So sánh với Business Process Flow và BPMN:**

| | Business Process Flow | Activity Diagram (Mermaid) | Activity Diagram BPMN |
|---|---|---|---|
| Dùng khi | Luồng đơn giản, tuần tự | Luồng phức tạp, có swimlane | Quy trình end-to-end, nhiều actor, cần Confluence |
| Output | 1 file `.md` + Mermaid | 1 file `.md` + Mermaid | 3 file: `.md` + `.drawio` + `_preview.html` |
| Phân chia trách nhiệm | Subgraph đơn giản | Swimlane rõ ràng | Swimlane chuyên nghiệp |
| Phù hợp với | BA mô tả tổng quan | BA + Dev thiết kế chi tiết | BA trình bày stakeholder, import Confluence |

**Nguồn lấy thông tin:**
1. Business Process Flow đã có → chi tiết hóa thành Activity Diagram
2. User Story + AC → mở rộng thành luồng đầy đủ với các điều kiện
3. Meeting notes về quy trình → extract các bước, decision points, người thực hiện
4. Mô tả tự do → phân tích và tổ chức thành swimlane

**Cú pháp Mermaid:**
```
flowchart TD
  Start([Bắt đầu]) --> Init

  subgraph BenhNhan ["🧑 Bệnh nhân"]
    Init[Truy cập trang đặt lịch]
    ChooseDoc[Chọn bác sĩ và khung giờ]
    Confirm[Xác nhận thông tin]
    Pay[Thanh toán]
  end

  subgraph HeThong ["⚙️ Hệ thống"]
    CheckSlot{Slot còn trống?}
    SaveAppt[Lưu lịch hẹn]
    SendSMS[Gửi SMS xác nhận]
    CancelAppt[Hủy và hoàn tiền]
  end

  subgraph BacSi ["👨‍⚕️ Bác sĩ"]
    ViewSchedule[Xem lịch trong ngày]
    Approve{Xác nhận lịch?}
  end

  Init --> ChooseDoc
  ChooseDoc --> CheckSlot
  CheckSlot -->|Còn| Confirm
  CheckSlot -->|Hết| Init

  Confirm --> Pay
  Pay --> SaveAppt
  SaveAppt --> Approve

  Approve -->|Đồng ý| SendSMS
  Approve -->|Từ chối| CancelAppt
  CancelAppt --> SendSMS

  SendSMS --> ViewSchedule
  ViewSchedule --> End([Kết thúc])
```

**Quy tắc:**
- Mỗi `subgraph` = 1 swimlane (1 actor / 1 hệ thống)
- Hành động song song: dùng 2 mũi tên rẽ từ cùng 1 node
- Điểm quyết định: hình thoi `{}`  với label rõ điều kiện
- Start/End: hình oval `([...])`
- Mỗi hành động: 1 động từ + 1 tân ngữ — ngắn gọn, tối đa 5 từ
- Tối đa 4 swimlane và 15 node — nếu phức tạp hơn thì tách sub-process

**Tên file:** `DIAGRAM-ACT-[ten-quy-trinh].md`

---

### Loại 7 — Activity Diagram BPMN (Multi-Swimlane)

**Dùng khi:** Mô tả quy trình nghiệp vụ end-to-end với nhiều actor (≥3), cần sơ đồ BPMN chuyên nghiệp để import vào Confluence hoặc preview offline. Đây là loại sơ đồ phù hợp nhất khi stakeholder cần xem trực quan trên Confluence hoặc cần export ảnh PNG.

**Điều kiện kích hoạt — chọn Loại 7 khi:**
- Người dùng nói "BPMN", "sơ đồ nghiệp vụ BPMN", "sơ đồ swimlane"
- Quy trình có ≥3 actor/hệ thống tham gia
- Đã có BRD/PRD với nhiều Epic, cần sơ đồ tổng quan end-to-end
- Cần import vào Confluence hoặc cần preview offline

**Nguồn lấy thông tin:**
1. PRD / BRD → extract các giai đoạn, actor, quyết định, ngoại lệ
2. Epic + User Story → mapping hành động vào từng actor
3. Business Rules → xác định điều kiện rẽ nhánh, deadline, ràng buộc
4. Mô tả tự do → phân tích và tổ chức thành swimlane

**Output: 3 file**

| # | File | Tên file | Nội dung |
|---|---|---|---|
| 1 | `.md` | `DIAGRAM-ACT-[tên].md` | Mô tả mục đích, giải thích luồng, bảng thành phần, điểm lưu ý, tham chiếu. **KHÔNG chứa Mermaid** — thay bằng bảng tham chiếu tới `.drawio` và `_preview.html` |
| 2 | `.drawio` | `[Tên_quy_trinh].drawio` | File draw.io XML — import vào Confluence hoặc mở tại https://app.diagrams.net |
| 3 | `_preview.html` | `[Tên_quy_trinh]_preview.html` | File HTML thuần SVG inline — preview offline trong trình duyệt, có nút tải ảnh PNG |

> **Quan trọng:** File `.md` của Loại 7 KHÔNG chứa block Mermaid. Section "Sơ đồ" được thay bằng bảng tham chiếu tới 2 file `.drawio` và `_preview.html`. Dùng template `templates/diagram.md` phần dành cho Loại 7.

---

#### Quy tắc sinh file `.drawio`

**Cấu trúc swimlane:**
- Mỗi actor/hệ thống = 1 swimlane dùng style `swimlane;horizontal=0;startSize=40;collapsible=0;`
- Mỗi lane là parent riêng, element trong lane dùng `parent = id của lane đó`
- Mũi tên trong cùng lane: `parent = lane_id`
- Mũi tên cross-lane (giữa 2 lane khác nhau): `parent = "1"` (root)

**Style element:**
- Task: `rounded=1;whiteSpace=wrap;` + fill/stroke theo màu lane
- Event (start/end): `ellipse;whiteSpace=wrap;` + fill/stroke tương ứng
- Gateway (quyết định): `rhombus;whiteSpace=wrap;` + fill/stroke theo lane

**Bảng màu lane:**

| Lane | fillColor | strokeColor | Ghi chú |
|---|---|---|---|
| Lane 1 | `#dae8fc` | `#6c8ebf` | Xanh dương |
| Lane 2 | `#fff2cc` | `#d6b656` | Vàng cam |
| Lane 3 | `#d5e8d4` | `#82b366` | Xanh lá |
| Lane 4 | `#e1d5e7` | `#9673a6` | Tím |
| Reject/Error | `#f8cecc` | `#b85450` | Đỏ |

**Cấu trúc XML mẫu:**

```xml
<!-- Swimlane -->
<mxCell id="lane_id" value="Tên tác nhân" style="swimlane;horizontal=0;startSize=40;fillColor=#dae8fc;strokeColor=#6c8ebf;fontStyle=1;collapsible=0;" vertex="1" parent="1">
  <mxGeometry x="20" y="Y" width="1560" height="H" as="geometry"/>
</mxCell>

<!-- Task (child of lane) -->
<mxCell id="task_id" value="Tên tác vụ" style="rounded=1;whiteSpace=wrap;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="lane_id">
  <mxGeometry x="X" y="Y" width="W" height="H" as="geometry"/>
</mxCell>

<!-- Arrow cùng lane -->
<mxCell id="edge_id" edge="1" source="source_id" target="target_id" parent="lane_id">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>

<!-- Arrow cross-lane -->
<mxCell id="edge_id" edge="1" source="source_id" target="target_id" parent="1">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>
```

**Ngôn ngữ:** Tiếng Việt có dấu trong tất cả label, tên lane, edge label.

---

#### Quy tắc sinh file `_preview.html`

**Nguyên tắc chung:**
- Dùng SVG inline trong HTML, KHÔNG dùng Canvas, KHÔNG dùng thư viện bên ngoài
- Viết TOÀN BỘ SVG trong 1 file (không cần internet hay CDN)
- Tiếng Việt có dấu trong tất cả text

**Layout swimlane ngang:**
- Mỗi lane = 1 `<rect>` nền + 1 `<rect>` header bên trái (width=42px) chứa tên tác nhân (`writing-mode: tb`)
- Flow đi từ trái sang phải trong mỗi lane
- Khi chuyển lane: dùng `<polyline>` đi xuống/lên rồi rẽ ngang

**Các element BPMN:**

| Element | SVG | Style |
|---|---|---|
| Start Event | `<circle>` | fill xanh lá nhạt, stroke xanh lá, stroke-width=3 |
| End Event | `<circle>` | fill tương ứng (xanh lá = OK, đỏ = reject), stroke-width=4 |
| Task | `<rect rx="10">` | fill/stroke theo màu lane |
| XOR Gateway | `<polygon>` hình thoi | fill vàng nhạt, stroke vàng cam |
| Sequence Flow | `<line>` hoặc `<polyline>` | marker-end arrow |

**Bảng màu lane cho SVG:**

| Lane | Nền | Header | Task fill | Task stroke |
|---|---|---|---|---|
| Lane 1 | `#EBF5FB` | `#2980b9` | `#D6EAF8` | `#2980b9` |
| Lane 2 | `#FEF9E7` | `#e67e22` | `#FEF5E7` | `#e67e22` |
| Lane 3 | `#EAFAF1` | `#27ae60` | `#D5E8D4` | `#82b366` |
| Lane 4 | `#F4ECF7` | `#8e44ad` | `#E1D5E7` | `#9673a6` |
| Reject | — | — | `#FADBD8` | `#c0392b` |

**Mũi tên:**
- Định nghĩa marker trong `<defs>` cho mỗi màu cần dùng
- `<line>` cho mũi tên thẳng, `<polyline>` cho mũi tên chuyển hướng (L-shape, cross-lane)
- Arrow mặc định: `#555`, reject: `#c0392b`, confirm: `#27ae60`, notify: `#e67e22`

**Tính toán tọa độ:**
- Xác định lane heights trước (tùy số element trong lane)
- Xác định columns (cx) cho các task, cách đều nhau ~150-180px
- Task width=150, height=48, rx=10
- Event radius=16, Gateway=44x44
- Khoảng cách giữa 2 element liên tiếp: 28-30px
- **SVG width = (tọa độ x lớn nhất + width/radius của element đó) + 80px padding**
- **viewBox width PHẢI bằng SVG width** — không được nhỏ hơn
- **Kiểm tra trước khi sinh:** không element nào có (x + width) hoặc (cx + r) > viewBox width

**Nút tải ảnh PNG:**
- Thêm 1 nút "Tải ảnh PNG" ở trên cùng trang (trước diagram)
- Dùng JavaScript thuần (không cần internet) để convert SVG → Canvas → PNG rồi tự động download
- Scale 2x để ảnh nét

```javascript
function downloadPNG() {
  var svgEl = document.getElementById('svg');
  var vb = svgEl.viewBox.baseVal;
  var svgData = new XMLSerializer().serializeToString(svgEl);
  var svgBlob = new Blob([svgData], {type:'image/svg+xml;charset=utf-8'});
  var url = URL.createObjectURL(svgBlob);
  var img = new Image();
  img.onload = function() {
    var scale = 2;
    var canvas = document.createElement('canvas');
    canvas.width = vb.width * scale;
    canvas.height = vb.height * scale;
    var ctx = canvas.getContext('2d');
    ctx.fillStyle = '#ffffff';
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
    URL.revokeObjectURL(url);
    var a = document.createElement('a');
    a.download = 'Ten_quy_trinh.png';
    a.href = canvas.toDataURL('image/png');
    a.click();
  };
  img.src = url;
}
```

**Legend ở cuối trang** với các ký hiệu: Sự kiện bắt đầu, Sự kiện kết thúc (OK), Sự kiện kết thúc (Từ chối), Tác vụ, Cổng quyết định (XOR), Luồng tuần tự, Vòng lặp / Từ chối.

**Cấu trúc file HTML:**

> **⚠️ Windows MAX_PATH:** Trước khi sinh file, kiểm tra tổng độ dài path (drive + workspace + đường dẫn file). Nếu > 200 ký tự → tạo file tại thư mục gốc workspace trước, xác nhận size > 0 bằng lệnh `dir`, rồi mới di chuyển vào thư mục đích.

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>[Tên quy trình] - BPMN Preview</title>
  <style>
    /* ĐÚNG: width cố định, scroll ngang khi cần — KHÔNG dùng max-width hay width:100% cho svg */
    .wrap { overflow-x: auto; }
    svg { display: block; } /* width cố định bằng px */
  </style>
</head>
<body>
  <h1>[Tên quy trình] (BPMN Preview)</h1>
  <div class="toolbar"><button onclick="downloadPNG()">Tải ảnh PNG</button></div>
  <div class="wrap">
    <svg id="svg" xmlns="http://www.w3.org/2000/svg" width="W" height="H" viewBox="0 0 W H">
      <!-- W = max_x_of_rightmost_element + 80px padding -->
      <!-- viewBox width = W (không nhỏ hơn) -->
      <defs><!-- arrow markers --></defs>
      <!-- lanes -->
      <!-- elements -->
      <!-- arrows -->
    </svg>
  </div>
  <div class="legend"><!-- legend items --></div>
  <script>
  /* downloadPNG: dùng viewBox để lấy kích thước thực, không dùng width.baseVal */
  function downloadPNG() {
    var s = document.getElementById('svg');
    var vb = s.viewBox.baseVal;
    var w = vb.width, h = vb.height, sc = 2;
    var d = new XMLSerializer().serializeToString(s);
    var b = new Blob([d], {type:'image/svg+xml;charset=utf-8'});
    var u = URL.createObjectURL(b);
    var i = new Image();
    i.onload = function() {
      var c = document.createElement('canvas');
      c.width = w * sc; c.height = h * sc;
      var x = c.getContext('2d');
      x.fillStyle = '#fff'; x.fillRect(0, 0, c.width, c.height);
      x.drawImage(i, 0, 0, c.width, c.height);
      URL.revokeObjectURL(u);
      var a = document.createElement('a');
      a.download = 'Ten_quy_trinh.png'; a.href = c.toDataURL('image/png'); a.click();
    };
    i.src = u;
  }
  </script>
</body>
</html>
```

**Tên file:** `[Tên_quy_trinh]_preview.html`

---

## Quy tắc chung cho tất cả sơ đồ

- **Ngôn ngữ:** Label và chú thích bằng tiếng Việt có dấu
- **Kích thước:** Tối đa 12–15 node mỗi diagram — tách nhỏ nếu phức tạp hơn
- **Tiêu đề:** Mỗi diagram phải có `title` mô tả rõ nội dung
- **Kèm mô tả:** Sau diagram phải có đoạn giải thích ngắn — diagram trực quan hỗ trợ, không thay thế văn bản
- **Format Loại 1–6:** Dùng Mermaid — render được trong Confluence, GitHub, Claude không cần tool ngoài
- **Format Loại 7:** KHÔNG dùng Mermaid — dùng `.drawio` + `_preview.html`

---

## Output

### Loại 1, 3–6 (Mermaid)
- Tên file: `DIAGRAM-[BPF|CTX|DFD|SEQ|ACT]-[ten].md`
- Path output: theo quy tắc trong steering (Lightweight hoặc Full PRD tùy trạng thái dự án)
- Dùng template: `templates/diagram.md` — section "Sơ đồ" chứa Mermaid code

### Loại 2 (Use Case — BABOK/UML) và Loại 7 (BPMN Multi-Swimlane)
- File `.md`: `DIAGRAM-[UC|ACT]-[ten].md` — dùng template `templates/diagram.md` section dành cho Loại 2/7 (tham chiếu file, KHÔNG có Mermaid)
- File `.drawio`: `[Tên].drawio` — cùng thư mục với file `.md`
- File `_preview.html`: `[Tên]_preview.html` — cùng thư mục với file `.md`

### Sau khi sinh
- Thông báo đường dẫn file vừa tạo
- Với Loại 7, thông báo thêm:
  - Preview offline: mở file `_preview.html` trong trình duyệt (không cần internet)
  - Import vào Confluence: dùng file `.drawio` → draw.io plugin

---

## Sau khi sinh
→ Cập nhật `context.yaml`: `artifacts.diagrams[]`
→ Gợi ý artifact liên quan:
  - Business Process Flow → gợi ý tạo User Story từ các bước trong luồng
  - Use Case Diagram → gợi ý tạo Epic cho từng nhóm use case
  - System Context → gợi ý bổ sung vào FRD Interface Requirements
  - Data Flow → gợi ý bổ sung vào FRD Data Requirements
  - Sequence Diagram → gợi ý bổ sung vào FRD Functional Requirements (mô tả luồng kỹ thuật)
  - Activity Diagram / Activity Diagram BPMN → gợi ý tạo AC chi tiết từ các nhánh điều kiện trong diagram
