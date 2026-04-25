# Skill: BRD (Business Requirements Document)

## Mục đích
Xác định tại sao làm, ai liên quan, phạm vi và tiêu chí thành công ở cấp độ nghiệp vụ.

---

## Thông tin tối thiểu để sinh được artifact
- Business goal — dù chỉ là 1 câu mô tả mục tiêu
- Ít nhất 1 stakeholder hoặc đối tượng người dùng
- Không cần Brainstorming trước đó

Nếu thiếu scope → tự suy luận từ business goal, đánh dấu `[TBD: Cần xác nhận phạm vi]`
Nếu thiếu KPI → đánh dấu `[TBD: Cần xác nhận chỉ số đo lường với PO]`

---

## Nguồn lấy thông tin (theo thứ tự ưu tiên)
1. `context.yaml` → project info, stakeholders, business goals đã có
2. File Brainstorming (nếu có) → vấn đề, hướng tiếp cận đã chọn
3. Input trực tiếp từ người dùng → extract business goal, scope, constraint
4. Suy luận hợp lý từ domain → điền giá trị tạm, đánh dấu TBD

---

## Quy tắc sinh output
- Business Requirements viết từ góc độ nghiệp vụ, không phải kỹ thuật
- Mỗi requirement phải có Priority: Must / Should / Nice-to-have
- Out of Scope phải có — nếu không rõ, tự suy luận và đánh dấu TBD
- Đặt tên file: `BRD-[ten-du-an].md`
- Path output: theo quy tắc trong steering (Lightweight hoặc Full PRD tùy trạng thái dự án)
- Dùng template: `templates/brd.md`

---

## Sau khi sinh
→ Cập nhật `context.yaml`: `artifacts.brd`
→ Gợi ý: "Bạn muốn tôi tạo Epic từ BRD này không?"

---

## RICE Scoring — Ưu tiên Business Requirements

> Chi tiết công thức và thang điểm xem tại `skills/prioritization.md`. Phần dưới hướng dẫn cách áp dụng riêng cho BRD.

Khi BRD có từ 3 Business Requirements trở lên, áp dụng RICE scoring để xếp thứ tự ưu tiên thay vì chỉ dùng Must/Should/Nice-to-have đơn thuần.

### Công thức RICE

```
RICE Score = (Reach × Impact × Confidence) / Effort
```

**Reach — Số người bị ảnh hưởng**
Ước tính số user / stakeholder hưởng lợi từ requirement này trong 1 quý.

| Mức | Giá trị | Ví dụ |
|---|---|---|
| Rất nhiều | 1000+ | Toàn bộ user cuối |
| Nhiều | 200–1000 | Một nhóm user lớn |
| Trung bình | 50–200 | Một bộ phận |
| Ít | < 50 | Admin / internal |

**Impact — Mức độ tác động khi hoàn thành**

| Mức | Giá trị | Ý nghĩa |
|---|---|---|
| Rất cao | 3 | Ảnh hưởng trực tiếp đến business goal cốt lõi |
| Cao | 2 | Cải thiện đáng kể trải nghiệm hoặc quy trình |
| Trung bình | 1 | Cải thiện nhỏ nhưng rõ ràng |
| Thấp | 0.5 | Cải thiện không đáng kể |

**Confidence — Mức độ chắc chắn của ước tính**

| Mức | Giá trị | Khi nào dùng |
|---|---|---|
| Cao | 100% | Có data, đã interview stakeholder |
| Trung bình | 80% | Có một phần bằng chứng |
| Thấp | 50% | Giả định, chưa validate |

**Effort — Thời gian thực hiện (người × tuần)**

| Mức | Giá trị | Ý nghĩa |
|---|---|---|
| Rất nhỏ | 0.5 | < 1 tuần / 1 người |
| Nhỏ | 1 | 1–2 tuần / 1 người |
| Trung bình | 2 | 1 tháng / 1 người |
| Lớn | 4 | 1 tháng / nhiều người |
| Rất lớn | 8+ | Nhiều tháng |

### Cách áp dụng trong BRD

1. Sau khi liệt kê xong Business Requirements, tính RICE score cho từng requirement
2. Sắp xếp theo score từ cao đến thấp
3. Requirement có score cao → ưu tiên đưa vào Sprint sớm
4. Dùng kết quả để điền cột Priority trong bảng Business Requirements

### Ví dụ tính RICE

```
Requirement: Đặt lịch khám qua ứng dụng mobile
- Reach:      500 (bệnh nhân mỗi quý)
- Impact:     3   (ảnh hưởng trực tiếp doanh thu)
- Confidence: 80% (đã có interview 10 stakeholder)
- Effort:     4   (ước tính 1 tháng / 2 dev)

RICE = (500 × 3 × 0.8) / 4 = 300
```

```
Requirement: Xuất báo cáo dạng PDF
- Reach:      50  (admin nội bộ)
- Impact:     1
- Confidence: 100%
- Effort:     1

RICE = (50 × 1 × 1.0) / 1 = 50
```

→ Đặt lịch khám (300) ưu tiên cao hơn xuất PDF (50)

### Lưu ý khi dùng RICE trong BRD
- Nếu thiếu data để ước tính → dùng Confidence thấp (50%) thay vì bịa số
- RICE là công cụ hỗ trợ quyết định, không thay thế judgment của PO/BA
- Ghi rõ assumption khi ước tính Reach và Effort
