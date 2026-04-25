# Skill: Persona & Journey Map

## Mục đích
Xây dựng chân dung người dùng (Persona) và bản đồ hành trình (Journey Map) — làm nền tảng cho toàn bộ artifact sau: User Story dùng đúng actor, AC kiểm chứng đúng behavior, Wireframe thiết kế đúng ngữ cảnh.

---

## Thông tin tối thiểu để sinh được artifact
- Ít nhất 1 nhóm người dùng hoặc stakeholder
- Không cần artifact nào trước đó — có thể sinh từ mô tả tự do

Nếu đã có Discovery → lấy pain points, JTBD, quotes từ phỏng vấn
Nếu chưa có gì → suy luận từ domain, đánh dấu `[ASSUMPTION: cần validate]`

---

## Nguồn lấy thông tin (theo thứ tự ưu tiên)
1. File Discovery → pain points, quotes, JTBD đã thu thập
2. `context.yaml → stakeholders` → danh sách role
3. File BRD (nếu có) → stakeholder và kỳ vọng
4. Input trực tiếp / mô tả domain

---

## Bước 0: Xác nhận danh sách Persona trước khi sinh — BẮT BUỘC

Trước khi sinh bất kỳ Persona nào, agent PHẢI:

1. **Phân tích** stakeholder/user từ Discovery, BRF, context → liệt kê các nhóm người dùng tiềm năng
2. **Đề xuất** danh sách Persona dự kiến — mỗi Persona gồm: tên nhóm + lý do cần tạo
3. **Hỏi xác nhận** người dùng 1 lần duy nhất:

**Format hỏi:**
```
Với dự án này, tôi thấy cần tạo Persona cho:
1. [Nhóm A] — [lý do ngắn gọn]
2. [Nhóm B] — [lý do ngắn gọn]
3. [Nhóm C] — [lý do ngắn gọn]

Bạn muốn thêm/bớt nhóm nào không?
```

4. **Sau khi người dùng phản hồi** → chỉ sinh Persona cho các nhóm được xác nhận. Không tự ý thêm nhóm ngoài danh sách đã duyệt.

**Quy tắc:**
- Tối đa 3 Persona đề xuất (giữ nguyên rule hiện tại)
- Nếu người dùng bỏ bớt → không sinh nhóm đó
- Nếu người dùng thêm → bổ sung vào danh sách, vẫn giữ giới hạn tối đa 3
- Chỉ hỏi 1 lần — sau khi có phản hồi → sinh ngay, không hỏi lại

---

## Phần 1: Persona

Mỗi nhóm người dùng chính = 1 Persona riêng. Không tạo quá 3 Persona — tập trung vào nhóm quan trọng nhất.

### Cấu trúc 1 Persona

**Thông tin cơ bản:**
- Tên gọi đại diện (fictional): VD "Chị Mai — Quản lý phòng khám"
- Độ tuổi, vị trí, môi trường làm việc
- Mức độ thành thạo công nghệ: Thấp / Trung bình / Cao

**Goals — Mục tiêu:**
- Mục tiêu công việc: họ cần hoàn thành điều gì hàng ngày?
- Mục tiêu cá nhân: họ muốn được đánh giá như thế nào?

**Pain Points — Nỗi đau:**
- Khó khăn lớn nhất với quy trình hiện tại
- Điều gây lãng phí thời gian / tạo stress nhất

**Behaviors — Hành vi:**
- Thiết bị / công cụ đang dùng
- Thói quen làm việc liên quan đến sản phẩm

**Quote đại diện:**
> "[Câu nói thể hiện pain point hoặc kỳ vọng — lấy từ phỏng vấn hoặc suy luận]"

**Jobs-to-be-Done:**
> "Khi [tình huống], tôi muốn [hành động], để [kết quả]"

---

## Phần 2: Journey Map

Mỗi Persona chính có 1 Journey Map cho luồng quan trọng nhất.

### Cấu trúc Journey Map

**Scenario:** [Tên luồng — VD: "Đặt lịch khám lần đầu"]
**Persona:** [Tên Persona]
**Goal:** [Điều Persona muốn đạt được ở cuối luồng]

**Các giai đoạn (stages):**

| Giai đoạn | Hành động | Suy nghĩ | Cảm xúc | Pain Points | Cơ hội cải thiện |
|---|---|---|---|---|---|
| [VD: Nhận biết] | [Họ làm gì] | [Họ nghĩ gì] | 😊/😐/😤 | [Điểm khó khăn] | [Có thể làm tốt hơn] |
| [VD: Tìm kiếm] | [...] | [...] | [...] | [...] | [...] |
| [VD: Thực hiện] | [...] | [...] | [...] | [...] | [...] |
| [VD: Sau khi xong] | [...] | [...] | [...] | [...] | [...] |

**Emotional curve:** Mô tả cảm xúc của Persona tăng/giảm theo từng giai đoạn

**Insight cốt lõi:** [Phát hiện quan trọng nhất từ Journey Map — 1–2 câu]

---

## Quy tắc sinh output
- Mỗi Persona = 1 file, đặt tên: `PERSONA-[ten-dai-dien].md`
- Journey Map đi kèm trong cùng file hoặc file riêng: `JOURNEY-[ten-luong].md`
- Đánh dấu rõ thông tin nào là `[ASSUMPTION]` vs. đã được validate từ phỏng vấn
- Path output: theo quy tắc trong steering (Lightweight hoặc Full PRD tùy trạng thái dự án)
- Dùng template: `templates/persona.md`

---

## Liên kết với artifact khác

Sau khi có Persona + Journey Map, các skill khác dùng như sau:
- **User Story** → "As a [tên Persona]..." — không còn dùng role chung chung
- **Acceptance Criteria** → Given dựa trên behavior trong Journey Map
- **Wireframe** → thiết kế theo ngữ cảnh sử dụng của Persona
- **BRD** → Pain points làm cơ sở cho Business Requirements

---

## Sau khi sinh
→ Cập nhật `context.yaml`: `artifacts.personas[]`
→ Gợi ý: "Persona xong. Bạn muốn tôi bắt đầu Brainstorming hay tiếp tục tạo thêm Persona cho nhóm người dùng khác?"
