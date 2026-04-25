# Skill: Discovery

## Mục đích
Làm rõ bài toán khi input còn mơ hồ, chưa đủ để viết yêu cầu. Dùng framework phỏng vấn thích ứng để khai thác vấn đề thực sự — dừng lại khi đã đủ thông tin theo ngưỡng BACCM, không hỏi theo giai đoạn cứng nhắc.

> Đây là bước đứng **trước** Brainstorming. Nếu đã rõ vấn đề → bỏ qua bước này, gọi thẳng skill phù hợp.

---

## Thông tin tối thiểu để bắt đầu
- Một ý tưởng mơ hồ, một pain point chưa rõ, hoặc chỉ một câu "tôi muốn làm X"
- Không cần gì thêm — Discovery sẽ khai thác từ đó

---

## Khi nào gọi skill này

| Dấu hiệu | Ví dụ |
|---|---|
| Yêu cầu chung chung, chưa có scope | "Tôi muốn làm app quản lý nhân sự" |
| Mô tả giải pháp trước khi rõ vấn đề | "Tôi cần tính năng báo cáo" |
| Nhiều stakeholder, chưa thống nhất | "Team đang tranh luận về hướng đi" |
| Sau khi feedback vòng trước | "BRD cũ không đúng, cần làm lại" |
| Input là meeting notes chưa có kết luận | Notes ghi nhiều ý kiến chưa ngã ngũ |

---

## Cơ chế hoạt động — Chiết xuất GAP + Phân loại câu hỏi

Discovery hoạt động theo 3 bước: chiết xuất toàn bộ GAP, phân loại câu hỏi, trình bày 1 lần và chờ phản hồi.

```
Đọc nguồn → Chiết xuất GAP → Phân loại (🔴/🟡/⚪) → Trình bày → Nhận phản hồi 🔴 → Sinh report
```

**Không giới hạn số câu hỏi** — agent liệt kê TẤT CẢ điểm chưa rõ, phân loại rõ ràng để người dùng biết câu nào bắt buộc, câu nào tùy chọn.

---

## Bước A: Chiết xuất GAP

Agent đọc tất cả nguồn thông tin theo thứ tự ưu tiên:
1. Input người dùng (BRF, meeting notes, mô tả...)
3. Knowledge Base (``)
4. Artifact đã có trong thư mục dự án
5. Feature context + Global context

Sau khi đọc xong → liệt kê toàn bộ điểm chưa rõ, chưa có nguồn, hoặc cần xác nhận từ stakeholder.


---

## Bước B: Phân loại câu hỏi — BACCM-driven

Agent tự đánh giá ngầm theo 6 khái niệm BACCM (không hiển thị cho người dùng), sau đó dùng kết quả để phân loại từng câu hỏi:

> **Lưu ý quan trọng:** Toàn bộ bảng đánh giá BACCM bên dưới là quá trình nội bộ — chạy ngầm trong đầu agent, KHÔNG hiển thị ra cho người dùng. Người dùng chỉ thấy danh sách câu hỏi đã phân loại.

| Khái niệm | Câu hỏi agent tự hỏi | Mức đánh giá |
|---|---|---|
| **Need** (Nhu cầu) | Tôi có thể phát biểu vấn đề/cơ hội bằng 1-2 câu cụ thể không? | Đủ / Sơ bộ / Trống |
| **Change** (Thay đổi) | Tôi biết cần thay đổi gì trong quy trình/hệ thống/tổ chức không? | Đủ / Sơ bộ / Trống |
| **Solution** (Giải pháp) | Có ít nhất 1 hướng giải pháp đang được xem xét không? | Đủ / Sơ bộ / Trống |
| **Stakeholder** (Bên liên quan) | Tôi biết ai bị ảnh hưởng và ai là người ra quyết định không? | Đủ / Sơ bộ / Trống |
| **Value** (Giá trị) | Tôi có thể gắn lợi ích vào kết quả đo được (thời gian/tiền/rủi ro) không? | Đủ / Sơ bộ / Trống |
| **Context** (Bối cảnh) | Tôi biết đủ về hệ thống hiện tại, ràng buộc, môi trường không? | Đủ / Sơ bộ / Trống |

**Định nghĩa mức đánh giá:**
- **Đủ** — Có thể viết nội dung có nghĩa, không cần [TBD]
- **Sơ bộ** — Có thể viết 1 câu có nghĩa dù chưa đầy đủ, dùng [TBD] cho chi tiết
- **Trống** — Không có thông tin, nếu viết sẽ phải bịa

**Quy tắc phân loại câu hỏi:**

| Loại | Ký hiệu | Định nghĩa | Khi nào dùng |
|---|---|---|---|
| Bắt buộc | 🔴 | Thiếu thì artifact sai nghiệp vụ hoặc không dùng được | BACCM gap ở mức **Trống**, hoặc ảnh hưởng trực tiếp đến scope / business rule core / luồng chính |
| Nên có | 🟡 | Thiếu thì artifact vẫn dùng được nhưng chưa đầy đủ | BACCM gap ở mức **Sơ bộ**, hoặc liên quan đến edge case / integration detail / UX |
| Tham khảo | ⚪ | Thông tin bổ sung, có thể xác nhận sau ở bước khác | Thông tin nice-to-have, có thể giải quyết khi sinh Epic / US / Wireframe / API Spec |

---

## Bước C: Trình bày và chờ phản hồi — 1 VÒNG DUY NHẤT

Agent hiển thị toàn bộ danh sách câu hỏi theo format:

```
Tôi đã phân tích input và research, có [N] điểm cần làm rõ:

🔴 BẮT BUỘC (cần trả lời để sinh Discovery Report chính xác):
1. [Câu hỏi — kèm context ngắn tại sao quan trọng]
2. [...]

🟡 NÊN CÓ (trả lời nếu biết, bỏ qua cũng được):
3. [Câu hỏi]
4. [...]

⚪ THAM KHẢO (sẽ xác nhận ở bước sau nếu cần):
5. [Câu hỏi]
6. [...]

Hãy trả lời các câu 🔴. Các câu 🟡 và ⚪ trả lời được thì tốt, không thì tôi đánh dấu [TBD].
```

**Sau khi nhận phản hồi:**

| Phản hồi | Hành động |
|---|---|
| Trả lời đủ 🔴 | Sinh ngay, `[TBD]` cho 🟡/⚪ chưa trả lời |
| Trả lời đủ 🔴 + một số 🟡 | Sinh ngay với thông tin có được |
| Trả lời một phần 🔴 | Nhắc lại câu 🔴 chưa trả lời (**1 lần duy nhất**). Nếu vẫn không trả lời → sinh với `[TBD: CRITICAL — cần xác nhận]` |
| "Sinh đi" / bỏ qua hết | Sinh với `[TBD]` toàn bộ, đánh dấu 🔴 là `[TBD: CRITICAL]` |
| Bổ sung thêm yêu cầu mới | Ghi nhận → sinh ngay — **KHÔNG quay lại hỏi thêm** |

**Ngưỡng chuyển tổng hợp:**
- Tất cả 🔴 đã được trả lời → sinh Discovery Report ngay
- Tất cả 6 khái niệm BACCM ≥ **Sơ bộ** (dù chưa trả lời hết 🟡) → sinh ngay
- Đã nhắc lại 🔴 một lần mà vẫn không có phản hồi → sinh với `[TBD: CRITICAL]`

---

## Cách đặt câu hỏi — Pattern theo nguồn thông tin

> Câu hỏi phải thể hiện agent **đã hiểu** rule/thị trường/hệ thống, và **đang hỏi cách triển khai nội bộ**.

| Nguồn thông tin | Pattern câu hỏi |
|---|---|
| Sau Regulatory research | "[Thông tư X] quy định [rule Y]. Tổ chức sẽ triển khai rule này theo cách nào — [option A] hay [option B]?" |
| Sau Market research | "Thị trường thường xử lý [edge case Z] bằng [thông lệ phổ biến]. Tổ chức dự kiến xử lý giống vậy, hay có điều chỉnh?" |
| Từ Knowledge Base | "KB cho biết [hệ thống X] đang xử lý [chức năng Y]. Dự án này sẽ tích hợp vào X hay build riêng?" |
| Từ input người dùng | "Bạn đề cập [điểm A] nhưng chưa rõ [chi tiết B]. Cụ thể hơn là...?" |

**Câu hỏi cần tránh:**
```
❌ Hỏi điều đã có trong research/KB: "Non Pre-Funding hoạt động thế nào?"
❌ Leading: "Bạn có muốn dashboard real-time không?"
❌ Yes/No đơn thuần: "Hệ thống có vấn đề không?"
❌ Giả định: "Chắc do hệ thống chậm đúng không?"
✅ Hỏi cách triển khai: "Thông tư yêu cầu báo cáo cùng ngày. công ty gửi qua kênh nào — API, email, hay file?"
```

---

## Kỹ thuật phỏng vấn

**5 Whys — dùng khi câu trả lời còn ở mức triệu chứng:**
```
VD Need chỉ có "hệ thống chậm" → chưa đủ, đào sâu:
→ Tại sao chậm? "Vì nhiều bước thủ công"
→ Tại sao thủ công? "Vì không có API tích hợp"
→ Tại sao chưa có API? "Vì team chưa ưu tiên"
→ Root cause: Thiếu ưu tiên tích hợp → Need rõ hơn: "Giảm thao tác thủ công do thiếu tích hợp"
```

**Jobs-to-be-Done — dùng khi Stakeholder + Need đã có nhưng Value còn Trống:**
> "Khi [tình huống cụ thể], tôi muốn [hành động], để [kết quả]"
→ Kết quả trong JTBD = Value cần khai thác

**SMART check — dùng khi Value đã có nhưng còn mơ hồ:**

| ❌ Mơ hồ | ✅ SMART |
|---|---|
| "Người dùng hài lòng hơn" | "Giảm thời gian xử lý từ 2 ngày xuống 4 giờ trong Q3" |
| "Hệ thống nhanh hơn" | "95% request trả về trong < 2 giây" |

**Câu hỏi cần tránh:**
```
❌ Leading: "Bạn có muốn dashboard real-time không?" → gợi ý trả lời
❌ Yes/No: "Hệ thống có vấn đề không?" → không khai thác được
❌ Nhiều câu 1 lúc: "Ai dùng, dùng bao giờ, bao nhiêu lần?" → gây confusion
❌ Giả định: "Chắc do hệ thống chậm đúng không?" → dẫn dắt
```

---

## Xử lý tình huống khó

**Stakeholder đưa ra giải pháp ngay từ đầu:**
→ Ghi nhận vào Solution (BACCM), sau đó hỏi ngược cho Need:
"Giải pháp này giải quyết vấn đề gì cụ thể? Vấn đề đó đang xảy ra thế nào?"

**Nhiều stakeholder mâu thuẫn:**
→ Ghi nhận cả 2 góc nhìn — đây là thông tin quý cho Stakeholder (BACCM).
Hỏi: "Điều 2 bên đều đồng ý cần giải quyết là gì?"

**Không có stakeholder để phỏng vấn (chỉ có doc/code/notes):**
→ Extract BACCM từ tài liệu hiện có, đánh dấu `[ASSUMPTION: Cần xác nhận]` cho mỗi khái niệm suy luận

**Input quá ngắn, chỉ 1 câu:**
→ Bắt đầu bằng câu hỏi mở duy nhất: "Mô tả cho tôi nghe tình huống đang xảy ra — ai gặp vấn đề gì, khi nào?"
→ Sau đó chấm BACCM từ câu trả lời

---

## Output — Discovery Report

Sau khi BACCM đạt ngưỡng (hoặc đã hỏi đủ 3 lượt), tổng hợp thành Discovery Report:

**Tên file:** `DISCOVERY-[ten-bai-toan].md`
**Path:** theo quy tắc steering (Lightweight hoặc Full PRD)

```markdown
# Discovery: [Tên bài toán]

## BACCM Summary
| Khái niệm | Nội dung | Mức độ tin cậy |
|---|---|---|
| Need | [Vấn đề/cơ hội cụ thể] | Đủ / Sơ bộ |
| Change | [Điều cần thay đổi] | Đủ / Sơ bộ |
| Solution | [Hướng giải pháp đang xem xét] | Đủ / Sơ bộ |
| Stakeholder | [Ai bị ảnh hưởng, ai quyết định] | Đủ / Sơ bộ |
| Value | [Lợi ích đo được] | Đủ / Sơ bộ |
| Context | [Hệ thống, ràng buộc, môi trường] | Đủ / Sơ bộ |

## Vấn đề được xác nhận (Need)
[Phát biểu vấn đề rõ ràng — 2-3 câu]

## Bối cảnh hiện tại (Context)
[Hệ thống đang có, quy trình hiện tại, workaround đang dùng]

## Stakeholder chính
[Ai, vai trò, mức độ ảnh hưởng]

## Thay đổi cần thực hiện (Change)
[Điều gì cần khác đi trong quy trình/hệ thống/tổ chức]

## Hướng giải pháp sơ bộ (Solution)
[Các hướng đang xem xét — không cần chi tiết, chỉ cần định hướng]

## Tiêu chí thành công (Value — SMART)
- [Chỉ số 1: hiện tại → mục tiêu → thời hạn]
- [Chỉ số 2: ...]

## Root cause (5 Whys)
[Nguyên nhân gốc rễ, không phải triệu chứng]

## Câu hỏi còn mở [TBD]

### 🔴 CRITICAL — Chưa được trả lời, ảnh hưởng đến tính chính xác của artifact
[Liệt kê câu 🔴 chưa được trả lời — nếu có]

### 🟡 Nên bổ sung — Có thể xác nhận ở bước tiếp theo
[Liệt kê câu 🟡 chưa được trả lời]

### ⚪ Tham khảo — Xác nhận khi cần
[Liệt kê câu ⚪ chưa được trả lời]

## Đề xuất bước tiếp theo
[Theo bảng "Gợi ý tiếp theo" trong ba-po-agent.md — match trạng thái artifact hiện có]

```

---

## Sau khi sinh Discovery output
→ Cập nhật feature context: `artifacts.discovery`
→ Nếu tất cả BACCM ≥ Sơ bộ → đọc `context.yaml` → xác định artifact nào đã có, artifact nào chưa có → match trạng thái đó với bảng "Gợi ý tiếp theo" trong `ba-po-agent.md` từ trên xuống → gợi ý dòng đầu tiên phù hợp. KHÔNG gợi ý cố định — artifact tiếp theo phụ thuộc vào chế độ (Full Flow hay Direct) và những gì đã có.
> Ví dụ: Nếu chỉ có Discovery, chưa có Persona → match dòng "Có Discovery, chưa có Persona → Persona". DỪNG ngay khi tìm được dòng đầu tiên phù hợp, KHÔNG scan tiếp xuống dưới.
→ Nếu còn câu 🔴 CRITICAL chưa trả lời → gợi ý: "Còn [N] câu hỏi CRITICAL chưa được trả lời. Bạn muốn bổ sung trước khi tiếp tục, hay đi tiếp với [TBD]?"
→ Nếu chỉ còn 🟡/⚪ → gợi ý bước tiếp theo bình thường, các câu hỏi sẽ được giải quyết khi sinh artifact chi tiết

