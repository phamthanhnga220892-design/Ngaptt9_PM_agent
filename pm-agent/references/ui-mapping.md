# Skill: UI Mapping (Mapping Giao diện)

## Mục đích
Tài liệu mapping từng màn hình với API — mỗi màn hình gọi API nào, khi nào gọi, field nào của UI tương ứng với field nào của API. Giúp Dev và PM thống nhất trước khi implement.

---

## Thông tin tối thiểu để sinh được artifact
- Wireframe (ASCII hoặc Figma) của màn hình cần mapping
- Ít nhất 1 API endpoint liên quan (từ API Spec hoặc mô tả)

Nếu chưa có API Spec → liệt kê API cần có, đánh dấu `[TBD: cần tạo API Spec]`
Nếu chưa có Wireframe → suy luận component từ US/AC, đánh dấu `[ASSUMPTION]`

---

## Nguồn lấy thông tin (theo thứ tự ưu tiên)
1. File Wireframe → danh sách component, layout, states
2. File API Spec → endpoint, request/response fields
3. File AC → behavior khi thành công / lỗi
4. File US → luồng chính, hành động người dùng
5. `context.yaml` → platform, tech stack

---

## Cấu trúc UI Mapping

> **Quy tắc nhóm quan trọng:** Nhóm theo VIEW / MÀN HÌNH, KHÔNG nhóm theo API call.
> Một form có thể gọi nhiều API khác nhau → vẫn gộp chung 1 bảng, phân biệt bằng cột "Tên API".
> Chỉ tách section khi khác view: form chính vs popup/modal vs màn kết quả/thành công.

### Phần 1: Tổng hợp API theo màn hình

Liệt kê toàn bộ API call của màn hình theo thứ tự xảy ra:

```
| # | Thời điểm gọi | Method | Endpoint | Status |
|---|---------------|--------|----------|--------|
| 1 | Khi vào màn hình | GET | /doctors | ✅ Đã có API Spec |
| 2 | Khi gõ tìm kiếm | GET | /doctors?q={keyword} | [TBD] |
| 3 | Khi nhấn "Xác nhận" | POST | /appointments | ✅ Đã có API Spec |
```

### Phần 2: Mapping theo view — 1 bảng per view

Mỗi view (form, popup, màn kết quả) = 1 section với 1 bảng duy nhất chứa TẤT CẢ field của view đó.

**Cách tách section:**

| Section | Khi nào tạo | Ví dụ |
|---------|------------|-------|
| 6.2.1. [Tên view chính] | Luôn có | Form đặt lệnh, Danh sách, Chi tiết |
| 6.2.2. [Popup/Modal] | Khi có popup/modal | Popup xác nhận, Modal cảnh báo |
| 6.2.3. [Màn kết quả] | Khi có màn riêng sau submit | Thông báo thành công |
| 6.2.N. Xử lý response lỗi | Luôn có (section cuối) | Mapping mã lỗi → hành động UI |

**KHÔNG tách section theo:**
- Từng API call (❌ "6.2.1. Tìm kiếm KH", "6.2.2. Chọn tiểu khoản")
- Từng nhóm field (❌ "6.2.1. Thông tin tài khoản", "6.2.2. Thông tin giao dịch")

**Bảng field mapping dùng format:**

```
| # | Tên trường | Control | Required | Format | Mô tả | Field API | Tên API |
|---|-----------|---------|----------|--------|-------|-----------|---------|
| 1 | Tên trường* | Text input | Y | Text | Mô tả ngắn: placeholder, trigger, validation, error | field_name | GET /api/... |
```

- Cột `#`: số thứ tự theo luồng UI từ trên xuống dưới
- Cột `Control`: loại control (Text input, Dropdown, Radio, Checkbox, Label readonly, Button...)
- Cột `Tên API`: cho biết field này thuộc API nào — đây là cách phân biệt thay vì tách section

### Phần 3: Xử lý response lỗi

Luôn có section cuối mapping mã lỗi nội bộ → hành vi UI cụ thể:

```
| HTTP Code | Mã lỗi nội bộ | Hành động UI | Loại hiển thị |
|-----------|---------------|-------------|---------------|
| 400 | INVALID_FIELD | Lỗi inline dưới trường: "Message" | Inline error |
| 401 | UNAUTHORIZED | Redirect login | Redirect |
| 500 | INTERNAL_ERROR | Toast đỏ: "Hệ thống gặp sự cố" | Toast + retry |
```

---

## Quy tắc sinh output
- 1 file per màn hình, đặt tên: `UIMAP-US-[NNN]-[ten-man-hinh].md`
- Phải cover đủ: API calls, field mapping request, field mapping response, xử lý lỗi
- Error message phải bằng tiếng Việt, thân thiện với người dùng
- Path output: theo quy tắc trong steering (Lightweight hoặc Full PRD tùy trạng thái dự án)
- Dùng template: `templates/ui-mapping.md`

---

## Sau khi sinh
→ Cập nhật `context.yaml`: `artifacts.ui_mappings[]`
→ Gợi ý: "UI Mapping xong. Bạn muốn tôi tổng hợp vào FRD phần Interface Requirements không?"
