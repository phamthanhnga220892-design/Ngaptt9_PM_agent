# API Specification - [TÊN API]

## 1. Thông tin chung

| Trường | Nội dung |
|---|---|
| Tên API | [Tên API] |
| Version | 1.0.0 |
| Ngày tạo | [NGÀY] |
| Người tạo | [NGƯỜI TẠO] |

---

## 2. Mô tả tổng quan

| Trường | Nội dung |
|---|---|
| Mô tả chức năng | [Mô tả chức năng API làm gì] |
| Mục đích | [Mục đích nghiệp vụ] |
| Câu lệnh SQL/Logic tương ứng | [SQL hoặc N/A] |

---

## 3. Đặc tả API

### 3.1. Thông tin API

| Trường | Nội dung |
|---|---|
| URL | `[METHOD] /[endpoint]` |
| Phương thức | GET / POST / PUT / PATCH / DELETE |
| Cơ chế | Bearer Token (JWT) |
| Mục đích | [Mục đích của endpoint này] |

### 3.2. Request Body

| Field | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---|---|---|---|
| [field] | string / int / bool | Có / Không | [Mô tả + rule] |

### 3.3. Response - Error

> Mục này liệt kê HTTP status code tổng quát — dành cho Dev đọc nhanh.
> Chi tiết từng mã lỗi nội bộ, message hiển thị cho user, và hướng xử lý → xem **Mục 6. Danh sách mã lỗi**.

| Code | Message | Mô tả ngắn |
|---|---|---|
| 400 | Bad Request | Dữ liệu đầu vào không hợp lệ — xem chi tiết mã lỗi tại Mục 6 |
| 401 | Unauthorized | Token hết hạn hoặc không hợp lệ |
| 403 | Forbidden | Không có quyền thực hiện |
| 404 | Not Found | Resource không tìm thấy |
| 500 | Internal Server Error | Lỗi hệ thống |

### 3.4. Response - Success

| Code | Message | Data |
|---|---|---|
| 200 / 201 | Success | Xem chi tiết bên dưới |

**Data fields:**

| Field | Kiểu dữ liệu | Mô tả |
|---|---|---|
| [field] | string / int / bool | [Mô tả] |

---

## 4. cURL API

### 4.1. [Tên action 1]

| Mục | Nội dung |
|---|---|
| Endpoint | `[METHOD] /[endpoint]` |
| Request sample | Xem bên dưới |
| Response sample | Xem bên dưới |
| cURL command | Xem bên dưới |

**Request:**
```json
{
  "[field]": "[value]"
}
```

**Response:**
```json
{
  "[field]": "[value]"
}
```

**cURL:**
```bash
curl -X [METHOD] '[BASE_URL]/[endpoint]' \
  -H 'Authorization: Bearer {token}' \
  -H 'Content-Type: application/json' \
  -d '{
    "[field]": "[value]"
  }'
```

---

## 5. Business Rules

### 5.1. Validation Rules

| STT | Rule |
|---|---|
| 1 | [Mô tả rule validation] |

### 5.2. Authorization Rules

| STT | Role | Quyền thực hiện |
|---|---|---|
| 1 | [Tên role] | [Được phép / Không được phép] |

### 5.3. Processing Rules

| Action | Mô tả chi tiết |
|---|---|
| [Tên action] | [Mô tả logic xử lý] |

---

## 6. Danh sách mã lỗi

> Bảng chi tiết dành cho QA/BA/FE tra cứu — bao gồm mã lỗi nội bộ, message hiển thị cho user, và hướng xử lý cụ thể.

| HTTP Code | Mã lỗi nội bộ | Mô tả nội dung lỗi | Hướng xử lý | Ghi chú |
|---|---|---|---|---|
| [400] | [ERROR_CODE] | [Mô tả lỗi] | [Message hiển thị cho user + hành động FE cần làm] | [Ghi chú thêm] |

---

## 7. Thông tin Kafka

N/A
