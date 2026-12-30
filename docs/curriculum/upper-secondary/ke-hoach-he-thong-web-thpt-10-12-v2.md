# Kế hoạch xây dựng hệ thống web hỗ trợ dạy và học THPT (lớp 10–12) — Bản v2

> ⚠️ **Đã được thay bằng [bản v3](./ke-hoach-he-thong-web-thpt-10-12-v3).** Giữ lại để tra cứu.

> **Phiên bản:** 2.0 · **Ngày lập:** 28/12/2026 · **Trạng thái:** Đề xuất chờ phê duyệt
> **Thay thế:** Bản v1 ngày 27/12/2026 (`ke-hoach-he-thong-web-thpt-10-12.docx`)
> **Căn cứ:** Kết quả Buổi 1, 2, 3 — Lớp bồi dưỡng THPT-62 (Vinh, 26–28/12/2026) và khảo sát đầu khóa 58 giáo viên
> **Repo:** AI4Edu (fossbk-spec). Bản Markdown này là bản nguồn; bản .docx chỉ là bản xuất để in/chia sẻ.

## 1. Tóm tắt điều hành

Bản v1 đúng về định hướng nhưng quá rộng so với nguồn lực 1–2 lập trình viên: bốn mô-đun cùng ưu tiên P0 trong năm tháng đầu, chưa quyết định kiến trúc, chưa có ngân sách và KPI chưa đo được. Bản v2 giữ nguyên tầm nhìn 12 tháng — một ngân hàng dữ liệu dùng chung cho mọi môn THPT lớp 10–12, LLM hỗ trợ có giáo viên duyệt, đánh giá chung theo ma trận — nhưng thu hẹp điểm khởi đầu thành một MVP làm được trong 90 ngày và đặt cổng kiểm chứng (go/no-go) trước mỗi lần mở rộng.

**MVP 90 ngày (05/01–04/04/2027):** Vật lí và Hóa học lớp 10, 1–2 tổ chuyên môn, 10–15 giáo viên pilot, 4–6 lớp học sinh. Chỉ ba năng lực: (1) kho học liệu + ngân hàng câu hỏi dùng chung có kiểm duyệt một cấp, (2) tạo bài luyện tập/kiểm tra từ ngân hàng và xuất ra web luyện tập, Google Form, bản in, (3) trợ lý LLM giới hạn ở gợi ý câu hỏi và thẩm định lỗi, luôn có giáo viên duyệt. Mọi thứ còn lại — chấm tự luận bằng LLM, cộng đồng/mentor trên hệ thống, đa trường, mọi môn — đều hoãn sau cổng kiểm chứng.

**Nguyên tắc không đổi:** một nguồn dữ liệu duy nhất, nhiều cách trình bày; giáo viên là người duyệt cuối; thiết kế cho wifi lớp học yếu (khảo sát: đa số chấm 2–3/5) nên có gói luyện tập offline và bản in.

## 2. Những thay đổi chính so với bản v1

| Hạng mục | Bản v1 | Bản v2 |
|---|---|---|
| Phạm vi khởi đầu | Mọi môn 10–12, 4 mô-đun P0 | Vật lí + Hóa lớp 10, 3 năng lực MVP |
| Thời gian | "Tháng 1–12" không mốc tuyệt đối | Mốc ngày cụ thể, sprint 2 tuần, cổng go/no-go |
| Kiến trúc | Mô tả lớp chung chung | Quyết định cụ thể: monolith mô-đun, tái dùng `ai4edu/core`, đóng băng `app.py` Streamlit làm demo tiểu học |
| Kiểm duyệt | 2 cấp ngay từ đầu | 1 cấp tổ chuyên môn ở MVP, thêm cấp trường khi mở rộng |
| Mentor | Tháng 10 | Ngay từ pilot: 3–5 mentor nòng cốt |
| Offline | Gói bài học offline + tự chấm | Tách gói luyện tập offline (có đáp án, chỉ để luyện) khỏi kiểm tra chính thức (online hoặc giấy, đáp án không xuống client) |
| KPI | "Giảm 50% thời gian soạn", "≥100 học liệu/câu hỏi" | Có baseline, cách đo và ngưỡng đạt/không đạt cho từng KPI |
| Ngân sách | Chưa có | Ước tính chi phí vận hành, LLM và nhân lực theo giai đoạn |
| Dữ liệu hạt giống | ≥100 học liệu/câu hỏi | 200 câu hỏi đã duyệt (100/môn) + 20 học liệu, chỉ lấy sản phẩm đạt chuẩn của lớp 62 |

## 3. Căn cứ từ lớp tập huấn 62

| Buổi | Kết quả kiểm chứng | Hệ quả cho thiết kế |
|---|---|---|
| 1 – Ý tưởng & thẩm định AI | 18 file ý tưởng, bẫy lỗi AI, game và trợ lý mẫu | Giáo viên cần mẫu sẵn và công cụ thẩm định, không cần thêm công cụ sinh nội dung tự do |
| 2 – Hồ sơ M1–M4 | 127 file; phần lớn cặp đủ kế hoạch, ma trận/đặc tả, đề, đáp án riêng, KHBD CV5512; vẫn còn trùng lặp, lệch phiên bản, đáp án có lúc gộp vào đề | Ngân hàng câu hỏi phải gắn ma trận/đặc tả và tách quyền đáp án ngay từ mô hình dữ liệu |
| 3 – Triển khai số | 61 file; 15 HTML, Google Form tự chấm, link Netlify, script Apps Script; mỗi cặp một file riêng, câu hỏi trùng ở hai nơi | Một nguồn dữ liệu sinh nhiều định dạng; không để giáo viên tự quản lý file rời |

Khảo sát đầu khóa (58 phản hồi): 49/58 tự định vị Nhóm A cơ bản, 8 Nhóm B, 1 Nhóm C. Năng lực yếu nhất: trợ lý AI tùy chỉnh/NotebookLM, gamification và khảo thí số, quản trị kho dùng chung, thẩm định học liệu, mentor đồng nghiệp. Internet lớp học và thiết bị học sinh chủ yếu 2–3/5. Kết luận thiết kế: giao diện phải nhẹ, mẫu sẵn cho giáo viên cơ bản, mentor đi kèm từ ngày đầu, và không phụ thuộc mạng ổn định trong giờ học.

## 4. Phạm vi MVP 90 ngày

### 4.1. Trong phạm vi

- **Người dùng:** giáo viên Vật lí/Hóa lớp 10 của 1–2 tổ chuyên môn (10–15 người), học sinh 4–6 lớp, 1 quản trị viên hệ thống, 3–5 mentor kiêm kiểm duyệt viên.
- **Kho dùng chung:** học liệu và câu hỏi theo cấu trúc Môn → Lớp → Chương → Bài → Yêu cầu cần đạt → Mức độ nhận thức. Tìm kiếm theo từ khóa và bộ lọc; chưa làm tìm kiếm ngữ nghĩa.
- **Ngân hàng câu hỏi:** ba dạng câu — trắc nghiệm 4 lựa chọn, đúng/sai, trả lời ngắn (số hoặc text khớp chính xác). Mỗi câu bắt buộc có: đáp án, lời giải, mức độ, yêu cầu cần đạt, nguồn gốc, trạng thái kiểm duyệt, người duyệt.
- **Tạo bài:** chọn câu theo ma trận đơn giản (số câu × mức độ), trộn thứ tự câu/lựa chọn, xuất ba định dạng từ cùng một dữ liệu: trang web luyện tập (link/QR), Google Form, bản in Word/PDF kèm đáp án tách riêng cho giáo viên.
- **Luyện tập offline:** tải một file HTML tự chứa cho bài luyện tập; đáp án nằm trong file nên chỉ dùng luyện tập, ghi rõ trên giao diện.
- **Trợ lý LLM giới hạn:** gợi ý câu hỏi mới từ học liệu đã duyệt, viết lại câu hỏi, rà soát bẫy lỗi AI theo checklist. Mọi đầu ra ở trạng thái "nháp AI", giáo viên duyệt mới vào ngân hàng. Ghi nhật ký model, prompt, chi phí.
- **Tài khoản và phân quyền:** đăng nhập Google; bốn vai trò giáo viên, kiểm duyệt viên, quản trị, học sinh (học sinh chỉ vào bài luyện tập bằng link/QR, không cần tài khoản ở MVP).
- **Báo cáo tối thiểu:** số lượt làm bài luyện tập, tỉ lệ đúng theo câu và theo yêu cầu cần đạt, xuất CSV.

### 4.2. Ngoài phạm vi (hoãn có chủ đích)

Chấm tự luận bằng LLM; sinh KHBD tự động hoàn chỉnh; RAG trên toàn bộ kho; tìm kiếm ngữ nghĩa; cộng đồng/hỏi đáp trên hệ thống; đa trường/đa tổ chức; ứng dụng di động native; phân tích độ khó/độ phân biệt chính thức (chỉ thu thập dữ liệu, chưa công bố chỉ số khi cỡ mẫu nhỏ); tích hợp LMS/Quizizz/Kahoot/Azota; các môn và khối lớp khác.

### 4.3. Tiêu chí MVP đạt

MVP chỉ được coi là đạt khi đồng thời: hệ thống chạy ổn định 4 tuần pilot cuối; ít nhất 10 giáo viên dùng thật ít nhất 2 lần/tuần; ngân hàng có 200 câu đã duyệt; ít nhất 30 bài luyện tập/kiểm tra được tạo từ hệ thống; không có sự cố lộ đáp án kiểm tra; chi phí LLM trung bình không vượt ngưỡng ở mục 9.

## 5. Kiến trúc và quyết định kỹ thuật

### 5.1. Tái dùng hay viết mới

| Thành phần hiện có | Quyết định |
|---|---|
| `ai4edu/core/llm_provider.py` (Gemini/Claude/OpenAI) | Tái dùng làm thư viện cổng LLM, bổ sung ghi nhật ký chi phí và giới hạn hạn mức |
| `ai4edu/services`, `ai4edu/models` | Tham khảo mô hình; viết lại theo miền THPT trong ứng dụng mới, không kéo theo dữ liệu tiểu học |
| `app.py` Streamlit (1.302 dòng) | Đóng băng làm demo Toán/Tiếng Việt tiểu học; không phát triển tính năng THPT trên Streamlit vì yếu về phân quyền, đa người dùng và offline |
| `docs/` VitePress | Giữ làm trang tài liệu/hướng dẫn; kế hoạch và hướng dẫn sử dụng viết Markdown trong repo |
| Dữ liệu chương trình tiểu học trong `ai4edu/data` | Không dùng cho MVP; dữ liệu Vật lí/Hóa 10 nhập mới theo chuẩn metadata |

### 5.2. Stack đề xuất

- **Ứng dụng:** monolith mô-đun (chưa microservices): backend Python FastAPI, frontend React + Vite dạng PWA nhẹ, một repo, một lần triển khai.
- **Dữ liệu:** PostgreSQL cho dữ liệu cấu trúc; lưu trữ file S3-compatible cho học liệu; hàng đợi tác vụ chỉ thêm khi xuất file/LLM gây nghẽn thật.
- **Xác thực:** Google OAuth, phân quyền theo vai trò trong ứng dụng.
- **Triển khai:** một máy chủ đám mây nhỏ hoặc nền tảng container; sao lưu cơ sở dữ liệu hằng ngày, giữ 14 bản; môi trường staging tách production.
- **Chất lượng ngay từ sprint 0:** CI chạy test và kiểm tra cú pháp, test khói cho luồng tạo bài/xuất file/phân quyền đáp án, file LICENSE và README cập nhật cho repo.

Lý do chọn monolith: đội 1–2 người, miền nghiệp vụ chưa ổn định; tách dịch vụ sớm chỉ tăng chi phí vận hành. Khi mở rộng đa trường mới xét tách module đánh giá và LLM.

### 5.3. Mô hình dữ liệu lõi

`Subject → Grade → Chapter → Lesson → LearningOutcome → Question / Material → Matrix → Assessment → Attempt → Result`, kèm `User`, `Role`, `Review` (kiểm duyệt), `AILog` (nhật ký LLM), `Version` cho câu hỏi/học liệu. Câu hỏi đã dùng trong một bài kiểm tra thì đóng băng phiên bản đó; sửa câu hỏi tạo phiên bản mới, không sửa ngược lịch sử.

### 5.4. An toàn đáp án và offline

- Đáp án kiểm tra chính thức chỉ ở máy chủ, vai trò giáo viên/kiểm duyệt mới xem được; bản xuất cho học sinh không chứa đáp án.
- Gói HTML offline chỉ cho luyện tập và phải ghi rõ "bản luyện tập — có đáp án trong file".
- Kiểm tra chính thức làm online trên hệ thống hoặc in giấy; không hứa hẹn kiểm tra offline bảo mật trên thiết bị học sinh.

## 6. Dữ liệu hạt giống và kiểm duyệt

- Nguồn: chỉ chọn sản phẩm đạt chuẩn của lớp 62 (đủ M1–M4, đáp án tách riêng, khớp ma trận) và sản phẩm Buổi 3 chạy được; không nạp toàn bộ 127 + 61 file.
- Mục tiêu cuối tháng 1/2027: 200 câu hỏi đã duyệt (100 Vật lí 10, 100 Hóa 10, phủ các chương học kì 2 trước) và 20 học liệu.
- Quy trình một cấp: giáo viên đóng góp → mentor/kiểm duyệt viên duyệt theo checklist tối đa 10 phút/câu (đúng kiến thức, khớp yêu cầu cần đạt, đáp án duy nhất, lời giải đủ, nguồn rõ, không trùng) → công bố trong tổ.
- Nhập liệu bằng mẫu CSV/Excel chuẩn để giáo viên cơ bản không phải học giao diện phức tạp; hệ thống kiểm tra lỗi định dạng và báo từng dòng.
- Bản quyền: chỉ nạp nội dung giáo viên tự tạo hoặc có quyền chia sẻ; nội dung SGK chỉ liên kết tới nguồn chính thức, không sao chép nguyên văn vào kho. Mỗi học liệu ghi nguồn và điều kiện sử dụng.

## 7. Lộ trình 12 tháng với cổng kiểm chứng

| Giai đoạn | Thời gian | Nội dung | Cổng đạt để đi tiếp |
|---|---|---|---|
| 0. Nền móng | 05/01–01/02/2027 | Chốt mô hình dữ liệu, metadata, checklist duyệt; dựng CI/test/LICENSE; nhập dữ liệu hạt giống; đo baseline thời gian soạn bài | 200 câu + 20 học liệu đã duyệt; baseline đo xong |
| 1. MVP | 02/02–04/04/2027 | Kho, ngân hàng câu hỏi, tạo bài, xuất web/Form/in, luyện tập offline, LLM giới hạn, báo cáo tối thiểu; pilot 4 tuần cuối | Đạt toàn bộ tiêu chí mục 4.3 |
| 2. Đánh giá chung | 04–06/2027 | Sinh đề theo ma trận đầy đủ, trộn đề tương đương, tự chấm trên hệ thống, báo cáo lớp/yêu cầu cần đạt, phân tích câu hỏi khi đủ mẫu | ≥3 đợt kiểm tra chung của tổ; không lộ đáp án; giáo viên hài lòng ≥4/5 |
| 3. Mở rộng khối/môn | 07–09/2027 | Thêm Vật lí/Hóa 11–12, rồi Toán và Sinh; RAG trên học liệu đã duyệt; sinh KHBD có duyệt | Mỗi môn mới có ≥150 câu đã duyệt trước khi mở cho giáo viên |
| 4. Nhân rộng có kiểm soát | 10–12/2027 | Thêm tổ/trường thứ hai, kiểm duyệt 2 cấp, thư viện prompt và sản phẩm mẫu, đánh giá tác động, kế hoạch năm 2 | Trường thứ hai tự vận hành được với hỗ trợ ≤4 giờ/tuần |

Nếu không đạt cổng, dừng mở rộng và sửa nguyên nhân gốc (chất lượng câu hỏi, tải kiểm duyệt, trải nghiệm giáo viên cơ bản) thay vì thêm tính năng.

### Backlog 90 ngày theo sprint

| Sprint | Trọng tâm | Bàn giao kiểm chứng được |
|---|---|---|
| 0 (05–18/01) | Chuẩn dữ liệu, repo hygiene, baseline | Schema, mẫu nhập CSV, CI xanh, báo cáo baseline |
| 1 (19/01–01/02) | Tài khoản, phân quyền, kho học liệu | Giáo viên đăng nhập, tải/tìm học liệu; test phân quyền đáp án |
| 2 (02–15/02) | Ngân hàng câu hỏi + kiểm duyệt | Nhập 200 câu, luồng duyệt một cấp chạy thật |
| 3 (16/02–01/03) | Tạo bài + xuất web/Form/in | Một bài tạo một lần, xuất đủ ba định dạng khớp nội dung |
| 4 (02–15/03) | Luyện tập offline + báo cáo | File HTML offline, báo cáo tỉ lệ đúng theo câu |
| 5 (16–29/03) | LLM giới hạn + nhật ký chi phí | Gợi ý câu hỏi từ học liệu duyệt, hạn mức và log đầy đủ |
| 6 (30/03–04/04) | Pilot, sửa lỗi, đo KPI | Báo cáo pilot và quyết định go/no-go giai đoạn 2 |

Lịch có thể trượt tối đa 2 tuần do nghỉ Tết và lịch trường; trượt hơn phải cắt phạm vi, không cắt kiểm duyệt và test phân quyền.

## 8. KPI và cách đo

| KPI | Baseline | Mục tiêu MVP | Cách đo |
|---|---|---|---|
| Thời gian tạo một bài luyện tập 20 câu | Đo ở sprint 0 với 5 giáo viên làm theo cách cũ | Giảm ≥40% so baseline | Bấm giờ cùng một nhiệm vụ chuẩn trước/sau |
| Giáo viên dùng thật | 0 | ≥10 giáo viên, ≥2 lần/tuần trong pilot | Nhật ký hệ thống, không tính tài khoản thử |
| Câu hỏi đã duyệt | 0 | 200 câu, 100/môn | Trạng thái kiểm duyệt trong hệ thống |
| Bài tạo từ hệ thống | 0 | ≥30 bài | Đếm bài đã xuất ít nhất một định dạng |
| Chất lượng câu hỏi | — | ≥90% câu qua duyệt không sửa nội dung ở vòng 2 | Nhật ký kiểm duyệt |
| Sự cố lộ đáp án | — | 0 | Báo cáo sự cố + test phân quyền tự động |
| Chi phí LLM | — | ≤150.000 đồng/giáo viên/tháng ở pilot | Nhật ký `AILog` theo người dùng |
| Hài lòng giáo viên | — | ≥4/5, tỉ lệ trả lời ≥70% | Khảo sát cuối pilot 5 câu |

Chưa đặt KPI kết quả học sinh ở MVP: 90 ngày quá ngắn và nhiễu quá lớn để quy kết nhân quả; chỉ theo dõi tỉ lệ đúng theo yêu cầu cần đạt làm tín hiệu tham khảo.

## 9. Nguồn lực và ngân sách ước tính

Ước tính lập kế hoạch, cần chốt lại khi chọn nhà cung cấp cụ thể:

| Hạng mục | MVP 90 ngày | Giai đoạn mở rộng |
|---|---|---|
| Nhân sự | 1 lập trình viên chính, 1 hỗ trợ bán thời gian; 1 giáo viên nòng cốt làm chủ nhiệm sản phẩm kiêm nhiệm; 3–5 mentor kiểm duyệt | Thêm 1 lập trình viên khi nhân rộng trường thứ hai |
| Hạ tầng | 300.000–800.000 đồng/tháng (máy chủ nhỏ, lưu trữ, sao lưu, tên miền) | 1–3 triệu đồng/tháng tùy số trường |
| LLM | Trần 150.000 đồng/giáo viên/tháng; mô hình rẻ cho gợi ý/viết lại, mô hình mạnh chỉ cho thẩm định | Theo hạn mức từng trường, báo cáo hằng tháng |
| Thời gian giáo viên | Kiểm duyệt tối đa 2 giờ/tuần/mentor; đào tạo 2 buổi 90 phút + hỗ trợ tại tổ | Ghi vào kế hoạch chuyên môn, không làm ngoài giờ không ghi nhận |

Rủi ro ngân sách lớn nhất không phải máy chủ mà là thời gian kiểm duyệt của giáo viên; vì vậy checklist 10 phút/câu và mục tiêu 200 câu là trần, không phải sàn để chạy theo số lượng.

## 10. An toàn, pháp lý và vận hành

- **Dữ liệu học sinh tối thiểu:** MVP không bắt học sinh tạo tài khoản; kết quả luyện tập gắn mã lớp/mã ẩn danh do giáo viên quản lý. Khi có tài khoản học sinh ở giai đoạn sau phải có quy chế của trường, thời hạn lưu dữ liệu và quy trình xóa.
- **Lưu trữ và xóa:** sao lưu hằng ngày giữ 14 bản; dữ liệu pilot rà soát và xóa hoặc ẩn danh sau 12 tháng nếu không còn mục đích sư phạm.
- **Nội dung AI:** nhãn "nháp AI — chưa duyệt" cho tới khi giáo viên duyệt; lưu model, thời gian, người duyệt; không gửi thông tin cá nhân học sinh lên LLM.
- **Bản quyền:** ghi nguồn từng học liệu; không nạp nguyên văn SGK/tài liệu thương mại; nội dung đóng góp ghi điều kiện chia sẻ trong tổ/trường trước khi nghĩ tới giấy phép mở.
- **Vận hành:** một đầu mối hỗ trợ, kênh báo lỗi duy nhất, nhật ký sự cố; cập nhật hệ thống ngoài giờ học; trang trạng thái đơn giản cho giáo viên pilot.

## 11. Rủi ro chính và giảm thiểu

| Rủi ro | Giảm thiểu trong v2 |
|---|---|
| Phạm vi phình trở lại | Danh sách ngoài phạm vi mục 4.2; thêm tính năng phải đổi lấy cắt tính năng khác |
| Giáo viên cơ bản ngại dùng | Mẫu nhập CSV, đào tạo 2 buổi, mentor từ ngày đầu, giao diện chỉ ba luồng chính |
| Kiểm duyệt quá tải | Một cấp, checklist 10 phút, trần 200 câu MVP, ghi nhận giờ chuyên môn |
| Nội dung AI sai | Chỉ gợi ý từ học liệu đã duyệt, nháp AI bắt buộc duyệt, nhật ký truy vết |
| Lộ đáp án | Tách gói luyện tập/kiểm tra, test phân quyền tự động, đáp án không xuống client |
| Wifi yếu | PWA nhẹ, HTML luyện tập offline, bản in luôn xuất được |
| Phụ thuộc một lập trình viên | Monolith đơn giản, tài liệu vận hành trong repo, CI/test, sao lưu tự động |

## 12. Quyết định cần phê duyệt trước khi bắt đầu

1. Chốt pilot: trường/tổ chuyên môn nào, danh sách 10–15 giáo viên và 3–5 mentor.
2. Chốt chủ nhiệm sản phẩm và người có quyền cắt phạm vi khi trượt lịch.
3. Chốt trần ngân sách hạ tầng + LLM cho 90 ngày đầu.
4. Chốt quy chế dữ liệu học sinh và điều kiện chia sẻ học liệu trong tổ.
5. Chốt ngày bắt đầu chính thức; nếu trượt khỏi 05/01/2027, dịch toàn bộ mốc và giữ nguyên độ dài sprint.

## 13. Kết luận

Bản v2 không giảm tham vọng cuối cùng — hệ thống dùng chung mọi môn THPT 10–12 — mà giảm rủi ro bằng cách chứng minh trước một vòng khép kín nhỏ: câu hỏi đã duyệt → tạo bài một lần → xuất nhiều định dạng → học sinh luyện tập → giáo viên xem báo cáo. Nếu vòng này chạy thật với Vật lí/Hóa lớp 10 trong 90 ngày, việc mở rộng sang đánh giá chung, khối lớp và môn học khác là bài toán nhân bản có kiểm soát. Nếu không chạy, hệ thống dừng ở quy mô nhỏ và bài học thu được vẫn rẻ hơn nhiều so với xây toàn bộ tầm nhìn ngay từ đầu.
