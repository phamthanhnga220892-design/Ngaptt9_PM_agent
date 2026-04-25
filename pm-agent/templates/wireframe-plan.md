# Kế hoạch Wireframe — [Tên dự án]

**Ngày tạo:** [NGÀY]
**Tổng số màn hình:** [N]
**Platform:** [NewBackEnd / TCInvest / Mobile / ...]

---

## Tổng quan

| ID | Màn hình | US Ref | Platform | Nhóm | Trạng thái |
|---|---|---|---|---|---|
| WF-01 | [Tên màn hình] | US-NNN | [Platform] | [Tên nhóm] | ⬜ Chưa gen |
| WF-02 | [Tên màn hình] | US-NNN, US-NNN | [Platform] | [Tên nhóm] | ⬜ Chưa gen |

> Trạng thái: ⬜ Chưa gen → ✅ ASCII done → ✅ Figma done

---

## US không cần wireframe riêng

| US | Lý do | Thể hiện qua |
|---|---|---|
| US-NNN | [Logic hệ thống / Background job / ...] | [WF-NN — tên màn hình liên quan] |

---

## Nhóm 1: [Tên nhóm — thường trùng tên Epic] (EPIC-NNN)

### WF-01: [Tên màn hình]

- **US Ref:** US-NNN
- **Platform:** [NewBackEnd / TCInvest / Mobile]
- **Components chính:**
  - [Component 1]: [mô tả ngắn]
  - [Component 2]: [mô tả ngắn]
- **States:** Default, Loading, Empty, Error, Success (chọn states phù hợp)
- **Lưu ý:** [Điểm đặc biệt cần chú ý]

### WF-02: [Tên màn hình]

- **US Ref:** US-NNN, US-NNN
- **Platform:** [Platform]
- **Chế độ:** [Nếu có nhiều chế độ: Tạo mới / Xem chi tiết / ...]
- **Components chính (Chế độ A):**
  - [Component]: [mô tả]
- **Components chính (Chế độ B):**
  - [Component]: [mô tả]
- **States:** Default, Loading, Error, Success
- **Lưu ý:** [Điểm đặc biệt]

---

## Nhóm 2: [Tên nhóm] (EPIC-NNN)

### WF-03: [Tên màn hình]

- **US Ref:** US-NNN
- **Components chính:**
  - [...]
- **States:** [...]
- **Lưu ý:** [...]

---

## Điều hướng giữa các màn hình

```
WF-01 (Tên) → [hành động] → WF-02 (Tên)
WF-02 → [hành động] → WF-03
WF-03 → [hành động] → WF-04
```

---

## Ghi chú chung

- **Thứ tự gen:** Theo nhóm, từ nhóm 1 đến nhóm cuối, trong mỗi nhóm theo thứ tự luồng nghiệp vụ
- **Sau mỗi wireframe:** Agent cập nhật trạng thái trong bảng Tổng quan
- **Convention tên file:** `WF-US-[NNN]-[ten-man-hinh]-ascii.md` (ASCII) → `WF-US-[NNN]-[ten-man-hinh].md` (Figma)
