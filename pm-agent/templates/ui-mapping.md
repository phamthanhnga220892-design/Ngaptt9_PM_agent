# UI Mapping: [Tên màn hình]

## 1. Thông tin tài liệu

| Thông tin | Giá trị |
|-----------|---------|
| **Scrum team** | [Tên team] |
| **Document status** | Draft / Reviewed / Approved |
| **Document owner** | [Tên người tạo] |
| **Force update** | Yes / No |
| **Ngày tạo** | [NGÀY] |
| **Version** | 1.0 |

---

## 2. Lịch sử thay đổi

| Ngày | User | Mô tả |
|------|------|-------|
| [Ngày tạo] | [Document owner] | Tạo tài liệu đặc tả màn hình ban đầu |

---

## 3. Vị trí chức năng

**Đường dẫn:** [Menu cha > Menu con > Tên màn hình]

---

## 4. Phân quyền

| Role | [Quyền 1] | [Quyền 2] | [Quyền 3] | [Quyền 4] |
|------|-----------|-----------|-----------|-----------|
| [Role 1] | ✓ | ✓ | ✓ | ✓ |
| [Role 2] | ✓ | ✗ | ✗ | ✓ |

**Ghi chú:**
- [Mô tả chi tiết quyền của từng role]

---

## 5. Design

Mô tả layout tổng quan:
- **Header:** [Mô tả các thành phần header]
- **Body:** [Mô tả các thành phần body]

---

## 6. Mô tả yêu cầu

### 6.1. Business Rules

#### 6.1.1. Quy tắc chung

- [Quy tắc nghiệp vụ 1]
- [Quy tắc nghiệp vụ 2]

#### 6.1.2. Format dữ liệu

- Trạng thái: [Format]
- Màu sắc trạng thái:
  - [Màu 1] (#hex_code): [Ý nghĩa]
  - [Màu 2] (#hex_code): [Ý nghĩa]

#### 6.1.3. Quy tắc hiển thị

- [Điều kiện hiển thị các nút/trường]
- [Logic hiển thị theo trạng thái]

---

### 6.2. Mapping API

**Mô tả giao diện:**

[Mô tả tổng quan layout màn hình]

**Header:**
- Tiêu đề: [Title]
- Các nút: [Buttons]

**Body:**
| [Cột 1] | [Cột 2] | [Cột 3] |
|---------|---------|---------|
| [Dữ liệu mẫu] | [Dữ liệu mẫu] | [Dữ liệu mẫu] |

---

> **Quy tắc nhóm:** Gộp tất cả field cùng 1 view/màn hình vào 1 bảng duy nhất. Phân biệt API bằng cột "Tên API". Chỉ tách section khi khác view (form chính vs popup vs màn kết quả).

#### 6.2.1. [Tên view chính — VD: Form đặt lệnh]

| # | Tên trường | Control | Required | Format | Mô tả | Field API | Tên API |
|---|-----------|---------|----------|--------|-------|-----------|---------|
| 1 | **[Tên trường]*** | [Control type] | Y/N | [Format] | [Mô tả ngắn gọn: placeholder, trigger, validation, error message] | [field_name] | [API endpoint] |
| 2 | [Tên trường readonly] | Label (readonly) | — | [Format] | [Điều kiện hiển thị, nguồn dữ liệu] | [field_name] (resp) | [API endpoint] |
| ... | ... | ... | ... | ... | ... | ... | ... |

---

#### 6.2.2. [Popup / Modal — VD: Popup xác nhận]

> Chỉ tạo section này nếu màn hình có popup/modal. Liệt kê các field hiển thị trên popup.

| # | Tên trường | Control | Mô tả | Field API | Tên API |
|---|-----------|---------|-------|-----------|---------|
| 1 | [Tên trường] | Label (readonly) | [Format + nguồn dữ liệu] | N/A | N/A |
| ... | ... | ... | ... | ... | ... |
| N | Nút "[Hành động]" | Button (primary) | [On click: gọi API nào, xử lý success/error] | [request body] | [API endpoint] |

---

#### 6.2.3. [Màn kết quả — VD: Thông báo thành công]

> Chỉ tạo section này nếu có màn kết quả riêng sau khi submit. Liệt kê các field hiển thị từ API response.

| # | Tên trường | Control | Mô tả | Field API | Tên API |
|---|-----------|---------|-------|-----------|---------|
| 1 | [Tên trường] | Label | [Mô tả + format] | [field_name] (resp) | [API endpoint] |
| ... | ... | ... | ... | ... | ... |

---

#### 6.2.N. Xử lý response lỗi — Mapping mã lỗi → hành động UI

> Luôn có section này. Mapping từ mã lỗi API → hành vi UI cụ thể.

| HTTP Code | Mã lỗi nội bộ | Hành động UI | Loại hiển thị |
|-----------|---------------|-------------|---------------|
| [400] | [ERROR_CODE] | [Message hiển thị + hành động FE] | [Inline error / Toast / Modal / Redirect] |
