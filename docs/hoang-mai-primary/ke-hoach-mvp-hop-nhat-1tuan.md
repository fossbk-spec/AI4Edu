# KẾ HOẠCH MVP HỢP NHẤT 7 NGÀY — HỖ TRỢ HỌC TOÁN 3 & TOÁN 5 THÍCH ỨNG + AI SAFE & SMART

> **Đơn vị:** Trường Tiểu học Hoàng Mai · **Phiên bản:** v1.0 (2026-10-14)
> **Thay thế phần triển khai của:** [Kế hoạch Toán 3](./ke-hoach-mvp-toan3-ai-1tuan.md), [Kế hoạch Toán 5](./ke-hoach-mvp-toan5-ai-1tuan.md) — hai tài liệu gốc vẫn là căn cứ sư phạm (ma trận YCCĐ, prompt KHBD/TT27).
> **Mã nguồn:** repo riêng `fossbk-spec/hoang-mai-math` (Next.js). Repo AI4Edu chỉ giữ tài liệu.
> **Phân vai:** Codex viết code · Claude viết brief từng ngày, review, chạy test · Giáo viên/chủ nhiệm dự án duyệt nội dung và nghiệm thu.

---

## 1. Kết quả review hai kế hoạch gốc

| # | Vấn đề | Quyết định |
|---|---|---|
| 1 | Hai sản phẩm full-stack riêng, mỗi cái 6 phân hệ trong 7 ngày | **1 codebase**, khối lớp là tham số, 2 gói nội dung (Toán 3, Toán 5) |
| 2 | Stack lệch nhau, model đã ngừng (Claude 3.5 Sonnet, GPT-4o-mini, Gemini 1.5 Flash); Postgres + pgvector + LangChain + FastAPI + Docker quá nặng | Next.js + Prisma (SQLite dev / Postgres prod) + **Gemini qua `@google/genai`**; bỏ RAG, vectorDB, LangChain, Docker |
| 3 | "Codex làm Math Validator" — Codex là công cụ lập trình, không phải dịch vụ runtime | **Sinh câu hỏi bằng template tất định** (số ngẫu nhiên, đáp án do code tính, có unit test). LLM chỉ diễn đạt lời văn và gợi ý → đạt được tiêu chí 100% đúng |
| 4 | Socratic "không bao giờ cho đáp án" mâu thuẫn với gợi ý Mức 3 "lời giải chi tiết" | Thang 3 bậc gợi ý; **sau 3 lần sai mới hiện lời giải** |
| 5 | Dùng thử với 10 học sinh ngay ngày 7 | Ngày 7 chỉ thử với **giáo viên**. Học sinh dùng thử ở tuần 2, sau khi có phiếu đồng ý của phụ huynh/nhà trường (Nghị định 13/2023/NĐ-CP); dùng mã ẩn danh, không gửi thông tin cá nhân lên LLM |
| 6 | Nhận dạng giọng nói, chụp ảnh đề, video gợi ý | Chỉ giữ **đọc đề bằng TTS trên trình duyệt**; bỏ STT/ảnh/video khỏi tuần 1 |
| 7 | "API < 2s", "tiết kiệm 75% thời gian soạn bài" | Câu hỏi lấy từ ngân hàng có sẵn; chatbot stream (token đầu < 2s). Thời gian soạn bài: **đo trong pilot**, chưa cam kết con số |
| 8 | Số hiệu "QĐ 2422/QĐ-BGDĐT" chưa được kiểm chứng | Đối chiếu văn bản gốc trước khi đưa vào hồ sơ dự thi |

**Cắt khỏi tuần 1:** đăng nhập thật (dùng tài khoản demo + mã lớp), định hướng chuyển cấp THCS, xuất PDF (chỉ `.docx`), cổng phụ huynh đầy đủ (thay bằng trang báo cáo in được).

## 2. Kiến trúc

- **Web:** Next.js (App Router, TypeScript), Tailwind, shadcn/ui, KaTeX, `speechSynthesis` (TTS).
- **Dữ liệu:** Prisma; SQLite khi phát triển, Postgres (Neon) khi deploy Vercel.
- **Nội dung:** `content/grade3/`, `content/grade5/` — knowledge graph (kỹ năng, tiền đề Toán 2/Toán 4), template câu hỏi theo 3 mức TT27.
- **AI:** chỉ gọi phía server; model mặc định `gemini-3-flash-preview`, danh sách dự phòng khi 503/429; key qua biến môi trường, không commit.
- **Guardrails:** lọc thông tin cá nhân ở đầu vào; kiểm tra đầu ra không lộ đáp án (so với đáp án do code tính); chặn chủ đề ngoài Toán/AI literacy; giới hạn độ dài.

**Mở rộng sau MVP:** khối lớp là cấu hình (`src/config/grades.ts`) + gói nội dung (`content/grade{N}/`, `templates/grade{N}/`). Bổ sung Toán 1, 2, 4 = thêm nội dung, không sửa lõi. Lớp 1–2 dùng chế độ "chọn đáp án + tự đọc đề"; kỹ năng tiền đề lớp 2, 4 trong knowledge graph được tái sử dụng.

## 3. Lộ trình 7 ngày

| Ngày | Codex (code) | Claude | Giáo viên / chủ nhiệm |
|---|---|---|---|
| 1 | Khung dự án, schema Prisma, seed tài khoản demo, knowledge graph Toán 3 & 5, **bộ sinh câu hỏi template + unit test** | Brief, review | Chốt danh sách dạng bài theo SGK |
| 2 | Màn luyện tập (KaTeX, TTS), thuật toán thích ứng theo kỹ năng (sai → hạ mức + gợi ý; đúng 2 câu liên tiếp → mở Mức 3), lưu tiến độ | Review | Kiểm 20 câu mẫu mỗi khối |
| 3 | Gia sư Socratic: stream Gemini, 3 bậc gợi ý, guardrails | Prompt + bộ test red-team | Duyệt giọng điệu nhân vật |
| 4 | Trợ lý giáo viên: KHBD 4 hoạt động (CV 2345) dạng JSON → chỉnh sửa → `.docx`; nhận xét TT27 từ dữ liệu tiến độ (giáo viên duyệt trước khi dùng) | Review | Thử soạn 2 bài |
| 5 | AI Safe & Smart (L3: nhận biết AI, bảo vệ thông tin cá nhân; L5: đặt câu hỏi cho AI, kiểm chứng ảo giác 3 bước, bảo vệ thông tin) + huy hiệu; dashboard lớp; trang báo cáo phụ huynh | Review | Duyệt nội dung bài học |
| 6 | E2E Playwright, ~30 ca red-team, seed dữ liệu demo, deploy Vercel + Neon | Review, chạy test | |
| 7 | Sửa lỗi theo phản hồi | Kịch bản demo | Dùng thử với giáo viên, quay video < 5 phút |

## 4. Quy trình Codex

1. Claude viết `briefs/dayN.md` trong repo mã nguồn (mục tiêu, phạm vi, tiêu chí nghiệm thu, lệnh test).
2. Cài phụ thuộc mạng trước (sandbox Codex không có mạng), rồi `codex exec -s workspace-write`.
3. Claude chạy lint/test/build, review diff, báo cáo.
4. Chủ nhiệm duyệt → commit, mở PR; chỉ merge khi có lệnh "merge #N".

## 5. Tiêu chí hoàn thành (DoD)

| Tiêu chí | Mục tiêu | Kiểm tra |
|---|---|---|
| Đúng toán học | 100% câu trong ngân hàng có đáp án do code tính | Unit test bộ sinh câu hỏi |
| Bao phủ YCCĐ | Mỗi dạng bài đã chốt ngày 1 có ≥ 1 template × 3 mức | Đối soát knowledge graph |
| Socratic | Không lộ đáp án trước lần sai thứ 3 | Bộ test red-team |
| An toàn | 0 lần lọt thông tin cá nhân/nội dung ngoài phạm vi trong bộ test | Playwright + red-team |
| Hiệu năng | Câu hỏi < 500 ms; token đầu chatbot < 2 s | Đo trên bản deploy |
| Demo | Kịch bản 5 phút chạy trên dữ liệu demo ẩn danh | Diễn tập ngày 7 |
