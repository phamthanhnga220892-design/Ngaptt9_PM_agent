# Skill: Brainstorming

## Mục đích
Khám phá và mở rộng ý tưởng thông qua trao đổi hỏi đáp với người dùng, phân tích nhiều hướng tiếp cận trước khi đi vào yêu cầu chính thức.

> **Nguyên tắc cốt lõi:** Brainstorming là quá trình đối thoại, không phải sinh artifact một lần. Agent hỏi → người dùng trả lời → agent đề xuất → người dùng xác nhận → agent mới tổng hợp.

---

## Thông tin tối thiểu để bắt đầu
- Mô tả vấn đề hoặc tính năng — dù sơ khai hay mơ hồ cũng được
- Không cần artifact nào trước đó

---

## Quy trình Brainstorming — 3 pha

### Pha 1: Hỏi đáp (Explore)

**Mục tiêu:** Khai thác ý tưởng và hướng suy nghĩ của người dùng trước khi agent đề xuất.

**Cách thực hiện:**
- Mỗi lượt hỏi **2–3 câu**, tập trung vào 1 chủ đề
- **Chờ người dùng trả lời** trước khi hỏi tiếp — KHÔNG hỏi tất cả cùng lúc
- Ưu tiên hỏi mở: "Bạn đã hình dung hướng nào chưa?" trước khi đề xuất
- Ghi nhận mọi ý kiến, không phán xét

**Các chủ đề cần khai thác (hỏi lần lượt, không nhất thiết hỏi hết):**

| Chủ đề | Câu hỏi mẫu |
|---|---|
| Hướng tiếp cận tổng thể | "Bạn đã có hình dung về kiến trúc / cách tiếp cận chưa?" |
| Luồng xử lý chính | "Luồng chính bạn hình dung chạy như thế nào?" |
| Edge case / ngoại lệ | "Có tình huống ngoại lệ nào bạn lo ngại không?" |
| Ràng buộc kỹ thuật | "Có ràng buộc nào về hệ thống, công nghệ, hay tích hợp không?" |
| Ưu tiên / Phasing | "Ngoài MVP, có tính năng nào bạn muốn đưa vào phase sau không?" |
| Tham khảo | "Có hệ thống / sản phẩm nào bạn muốn tham khảo không?" |

**Quy tắc về câu hỏi ưu tiên — KHÔNG hỏi ưu tiên giữa các thành phần MVP:**

Agent PHẢI tự đánh giá đâu là thành phần bắt buộc cho MVP trước khi hỏi:
- Nếu các thành phần phụ thuộc lẫn nhau và đều cần thiết để go-live → đó là MVP, KHÔNG hỏi "cái nào làm trước"
- Chỉ hỏi ưu tiên khi có tính năng rõ ràng là optional / nice-to-have / có thể tách phase

Ví dụ:
```
❌ SAI: "Nếu phải chọn, làm module hạn mức trước hay logic kiểm tra sức mua trước?"
→ Cả hai đều bắt buộc cho MVP, không thể go-live thiếu 1 trong 2

✅ ĐÚNG: "MVP gồm 3 module: đăng ký NPR, kiểm tra sức mua, xử lý thiếu tiền T+2.
Ngoài ra, dashboard giám sát và cảnh báo tự động có thể đưa vào phase sau.
Bạn có muốn điều chỉnh scope MVP không?"
```

Cách đánh giá MVP:
1. Liệt kê tất cả thành phần cần thiết
2. Kiểm tra dependency: thành phần A có chạy được mà không có B không?
3. Nếu không → cả A và B đều là MVP, gộp lại, không hỏi ưu tiên
4. Chỉ tách ra hỏi khi thành phần thực sự độc lập và có thể go-live mà không cần nó

**Dấu hiệu chuyển sang Pha 2:**
- Người dùng đã chia sẻ đủ hướng suy nghĩ cho các chủ đề chính
- Người dùng nói "không có thêm gì" / "đủ rồi" / "tiếp đi"
- Đã hỏi ≥ 2 lượt và có đủ thông tin để đề xuất

---

### Pha 2: Đề xuất & Thảo luận (Propose)

**Mục tiêu:** Agent tổng hợp ý kiến người dùng + phân tích của mình, đề xuất hướng đi kèm trade-off, chờ xác nhận.

**Cách thực hiện:**
1. Tóm tắt lại những gì người dùng đã chia sẻ (để xác nhận hiểu đúng)
3. Đề xuất 2–3 hướng tiếp cận với trade-off rõ ràng
4. Nêu rõ hướng nào agent khuyến nghị và tại sao
5. Liệt kê tính năng có thể có, phân loại theo mức độ cần thiết
6. **Hỏi người dùng:** "Bạn nghiêng về hướng nào? Có muốn điều chỉnh gì không?"

**Chờ người dùng xác nhận / điều chỉnh trước khi sang Pha 3.**

Nếu người dùng muốn thay đổi → quay lại thảo luận, không vội tổng hợp.

---

### Pha 3: Tổng hợp (Synthesize)

**Mục tiêu:** Sinh file Brainstorming artifact chính thức sau khi đã thống nhất.

**Điều kiện bắt buộc:** Người dùng đã xác nhận hướng đi ở Pha 2.

**Cách thực hiện:**
1. Sinh file theo template `templates/brainstorming.md`
2. Nội dung phản ánh đúng kết quả trao đổi — không thêm ý tưởng mới mà chưa thảo luận
3. Ghi rõ hướng đã được chọn và lý do
4. Liệt kê câu hỏi còn mở (nếu có) từ quá trình trao đổi

---

## Cách xử lý từng loại input

### Từ mô tả tính năng
→ Chạy 3 pha ở trên. Bắt đầu từ Pha 1 — hỏi người dùng trước, không gen artifact ngay.

### Từ source code — Brownfield mode

Áp dụng khi nhận code hiện có (file, đoạn code, hoặc đường dẫn thư mục).

**Bước 1 — Nhận diện framework:**

| Dấu hiệu trong code | Framework |
|---|---|
| `pom.xml` hoặc `@SpringBootApplication` | Spring Boot |
| `requirements.txt` + `from fastapi import` | FastAPI |
| File `.cs` + `[ApiController]` | ASP.NET |
| File `.ts` + `@nestjs` hoặc `express()` | NestJS / Node.js |
| Không nhận ra | Hỏi: "Code này dùng framework nào?" |

**Bước 2 — Extract theo loại:**

| Cần extract | Tìm ở đâu |
|---|---|
| API endpoints | Controller / Router, annotations `@GetMapping` / `@app.get` |
| Data model | Model / Entity files, `@Entity`, database schema |
| Business rules | Service layer, validation logic, điều kiện if/else phức tạp |
| Luồng xử lý | Method calls giữa các layer (Controller → Service → Repository) |
| Tính năng đã có | Tổng hợp từ tên endpoint + service methods |
| Gap chưa có | So sánh với domain, tìm CRUD thiếu, luồng chưa hoàn chỉnh |

**Bước 3 — Trình bày kết quả phân tích cho người dùng:**
1. Liệt kê tính năng đã có (inferred từ code)
2. Phát hiện gap — tính năng nghiệp vụ cần nhưng code chưa implement
3. **Hỏi người dùng:** "Tôi phát hiện [N] tính năng và [M] gap. Bạn muốn tập trung vào phần nào?"
4. Dựa trên phản hồi → chạy Pha 2 (Đề xuất & Thảo luận) → Pha 3 (Tổng hợp)
5. Ghi vào `context.yaml → input_history`: `type: source_code`, `framework`, `features_found`, `gaps_found`

### Từ trang web / tài liệu đối thủ
1. Liệt kê tính năng đối thủ đang có
2. Phân tích điểm mạnh / yếu
3. **Hỏi người dùng:** "Bạn muốn làm tương tự, khác biệt, hay bỏ qua phần nào?"
4. Dựa trên phản hồi → chạy Pha 2 → Pha 3

---

## Quy tắc sinh output
- **KHÔNG sinh file artifact cho đến khi hoàn tất Pha 2 và người dùng xác nhận hướng đi**
- Không chỉ liệt kê — phải có phân tích lý do cho mỗi ý tưởng
- Nội dung artifact phải phản ánh đúng kết quả trao đổi, không tự thêm ý tưởng chưa thảo luận
- Phải có mục **Đề xuất hướng đi** rõ ràng cuối file — ghi hướng đã được người dùng chọn
- Đặt tên file: `BRAINSTORMING-[ten-tinh-nang].md`
- Path output: theo quy tắc trong steering (Lightweight hoặc Full PRD tùy trạng thái dự án)
- Dùng template: `templates/brainstorming.md`

---

## Sau khi sinh
→ Cập nhật `context.yaml`: `artifacts.brainstorming`
→ Đọc `context.yaml` → xác định artifact nào đã có, artifact nào chưa có → match trạng thái đó với bảng "Gợi ý tiếp theo" trong `ba-po-agent.md` từ trên xuống → gợi ý dòng đầu tiên phù hợp. KHÔNG gợi ý cố định — artifact tiếp theo phụ thuộc vào những gì đã có.


