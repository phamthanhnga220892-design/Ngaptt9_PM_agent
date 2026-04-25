# Wireframe: [Tên màn hình]

**US Ref:** US-[NNN]
**AC Ref:** AC-US-[NNN]
**Tên màn hình:** [Tên màn hình trong luồng]
**Kích thước:** 1440×900 (Desktop) / 390×844 (Mobile)
**Ngày tạo:** [NGÀY]
**Status:** Draft / Reviewed

---

## Mô tả màn hình

[Màn hình này làm gì, ai dùng, xuất hiện ở bước nào trong luồng]

---

## Figma Frame JSON

> Import vào Figma bằng plugin **Figma Tokens** hoặc **JSON to Figma**.
> Tọa độ x/y tính từ góc trên-trái frame, đơn vị px.

```json
{
  "name": "WF-US-[NNN]-[TenManHinh]",
  "type": "FRAME",
  "width": 1440,
  "height": 900,
  "backgroundColor": "#F5F5F5",
  "children": [

    {
      "name": "Thanh điều hướng",
      "type": "RECTANGLE",
      "x": 0, "y": 0,
      "width": 1440, "height": 64,
      "fills": [{ "type": "SOLID", "color": "#FFFFFF" }],
      "strokes": [{ "type": "SOLID", "color": "#E0E0E0" }],
      "strokeWeight": 1,
      "annotation": "Thanh điều hướng cố định — hiển thị khi cuộn trang"
    },

    {
      "name": "Khu vực nội dung chính",
      "type": "FRAME",
      "x": 0, "y": 64,
      "width": 1440, "height": 836,
      "children": [

        {
          "name": "[Component chính]",
          "type": "RECTANGLE",
          "x": 32, "y": 32,
          "width": 800, "height": 400,
          "cornerRadius": 8,
          "fills": [{ "type": "SOLID", "color": "#FFFFFF" }],
          "strokes": [{ "type": "SOLID", "color": "#E0E0E0" }],
          "annotation": "[Mô tả component — xem chi tiết ở Mục Annotation bên dưới]"
        },

        {
          "name": "Nút hành động chính",
          "type": "RECTANGLE",
          "x": 32, "y": 452,
          "width": 160, "height": 44,
          "cornerRadius": 6,
          "fills": [{ "type": "SOLID", "color": "#1976D2" }],
          "annotation": "Primary Button — nhãn: [Tên hành động] — onClick: [Hành động]"
        }

      ]
    }

  ]
}
```

---

## Annotation chi tiết

### [Tên component 1]

| Thuộc tính | Giá trị |
|---|---|
| Loại | [Button / Input / Table / Modal / Card / ...] |
| Nội dung hiển thị | [...] |
| Behavior | [onClick / onChange / onHover → làm gì] |
| Trạng thái | [Enabled / Disabled / Loading / Error] |
| Component Design System | [Tên component trong thư viện] |

### [Tên component 2]

| Thuộc tính | Giá trị |
|---|---|
| Loại | [...] |
| Các trường (nếu là Form) | Xem bảng Fields bên dưới |
| Validation | [...] |
| Hành động submit | [...] |

**Bảng Fields:**

| Tên trường | Kiểu input | Bắt buộc | Validation | Placeholder |
|---|---|---|---|---|
| [Tên] | text / select / date / ... | Có / Không | [Quy tắc] | [Gợi ý nhập] |

---

## Luồng điều hướng

```
[Màn hình này]
    ↓ [Hành động]
[Màn hình tiếp theo]
    ↓ [Thành công]
[Màn hình kết quả / Thông báo]
```

---

## Bảng States

| State | Mô tả | Component bị ảnh hưởng |
|---|---|---|
| Mặc định | Giao diện bình thường | Toàn trang |
| Đang tải | Skeleton loader | [Component cụ thể] |
| Rỗng | Không có dữ liệu | [Component cụ thể] |
| Lỗi | API lỗi / Validation fail | [Component cụ thể] |
| Thành công | Sau khi hoàn tất hành động | Toast / Redirect |

---

## Responsive

| Thiết bị | Kích thước | Thay đổi layout |
|---|---|---|
| Desktop | ≥ 1024px | Layout như JSON trên |
| Tablet | 768–1023px | [Mô tả thay đổi] |
| Mobile | < 768px | [Mô tả thay đổi] |

---

## Ghi chú cho Designer

- **Design System:** Dùng component từ thư viện `[Tên]`
- **Màu sắc:** Theo design token đã định nghĩa — không dùng màu ngoài hệ thống
- **Typography:** H1=28px/SemiBold · H2=22px/Medium · Body=14px/Regular
- **Spacing:** Đơn vị 8px · Padding nội dung 32px · Gap giữa component 16px/24px
- **Hoạt ảnh:** Modal transition 200ms ease-out · Skeleton pulse 1.5s
- **Accessibility:** Tương phản màu ≥ 4.5:1 · Tất cả form phải có label rõ ràng
