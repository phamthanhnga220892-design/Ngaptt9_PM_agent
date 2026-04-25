# Skill: Roadmap

## Mục đích
Tạo roadmap sản phẩm theo định hướng outcome — gắn Epic với OKR, thể hiện thứ tự triển khai theo Now/Next/Later, chia sẻ được với stakeholder mà không cam kết timeline cứng nhắc.

---

## Thông tin tối thiểu để sinh được artifact
- Ít nhất 2–3 Epic hoặc nhóm tính năng
- Không cần Prioritization trước đó — nhưng nếu có RICE score thì roadmap sẽ có căn cứ hơn

---

## Nguồn lấy thông tin (theo thứ tự ưu tiên)
1. File Prioritization (nếu có) → RICE score, MoSCoW, ICE để xếp thứ tự
2. `context.yaml → artifacts.epics[]` → danh sách Epic và RICE score
3. File BRD → business goals và OKR làm mục tiêu gắn vào
4. Input trực tiếp → danh sách tính năng hoặc Epic

---

## Cấu trúc Roadmap — Now / Next / Later

### Tại sao dùng Now/Next/Later thay vì timeline cứng

- **Timeline cứng** (Q1/Q2/Q3) dễ tạo kỳ vọng sai — stakeholder hiểu là cam kết, không phải kế hoạch
- **Now/Next/Later** truyền đạt được thứ tự ưu tiên và hướng đi mà không cam kết ngày cụ thể
- Confidence giảm dần: Now = rõ nhất, Later = còn nhiều unknown

### Định nghĩa từng horizon

| Horizon | Thời gian dự kiến | Confidence | Mức độ chi tiết |
|---|---|---|---|
| **Now** | Sprint hiện tại đến ~2 tháng | 80–100% | Đã có Epic + US + AC |
| **Next** | 2–6 tháng tới | 50–80% | Đã có Epic, US còn sơ bộ |
| **Later** | 6 tháng+ | < 50% | Chỉ có tên / ý tưởng |

---

## Gắn Roadmap với OKR

Mỗi initiative trong roadmap phải trả lời được: *"Cái này đóng góp vào OKR nào?"*

**Cấu trúc OKR gắn vào roadmap:**

```
Objective: [Mục tiêu định tính — truyền cảm hứng]
  Key Result 1: [Chỉ số đo được — VD: tăng retention từ 40% lên 60%]
  Key Result 2: [...]

  → Epic gắn vào: EPIC-001, EPIC-003
  → Horizon: Now
```

**Quy tắc gắn OKR:**
- 1 Epic có thể đóng góp vào nhiều KR
- 1 KR phải có ít nhất 1 Epic Now/Next đang thực hiện
- Nếu Epic không gắn được với OKR nào → cần xem lại có nên làm không

---

## Các loại Roadmap view

Tùy đối tượng xem, agent sinh view phù hợp:

### View 1: Executive Summary (cho C-level / stakeholder)
- Chỉ hiển thị: Objective, Key Results, tên Epic lớn, horizon
- Không có: chi tiết kỹ thuật, story point, dependency

### View 2: Product Team (cho PM/PO/BA)
- Hiển thị: Epic, RICE score, horizon, OKR link, dependency giữa Epic
- Có section: Open Questions, Risks, Decisions needed

### View 3: Dev Team (cho Tech Lead/Dev)
- Hiển thị: Epic → US mapping, dependency kỹ thuật, milestone
- Có section: Tech debt items, infrastructure needs

---

## Nội dung từng Epic trong Roadmap

Mỗi Epic trong roadmap cần ghi rõ:

```
[EPIC-ID] Tên Epic
Horizon:     Now / Next / Later
OKR link:    [Objective / Key Result liên quan]
RICE score:  [Nếu đã tính]
Value:       [1 câu — tại sao làm cái này]
Dependencies:[Epic hoặc hệ thống cần có trước]
Status:      Not started / In progress / Done
```

---

## Roadmap review cadence

Ghi vào roadmap khi nào cần review:
- **Now items**: Review mỗi sprint (2 tuần)
- **Next items**: Review mỗi tháng
- **Later items**: Review mỗi quý hoặc khi có major market shift

**Triggers cần re-prioritize ngay:**
- Stakeholder đổi business goal
- Phát hiện technical blocker lớn
- Competitor ra tính năng quan trọng
- User research đảo ngược assumption cũ

---

## Quy tắc sinh output
- 1 file Roadmap chính, đặt tên: `ROADMAP-[ten-du-an].md`
- Có thể có thêm view riêng: `ROADMAP-executive.md`, `ROADMAP-dev.md`
- Path output: theo quy tắc trong steering (Lightweight hoặc Full PRD tùy trạng thái dự án)
- Dùng template: `templates/roadmap.md`

---

## Sau khi sinh
→ Cập nhật `context.yaml`: `artifacts.roadmap`
→ Gợi ý: "Roadmap xong. Bạn muốn tôi tạo User Story cho Epic nào trong Now trước?"
