# Kế hoạch xây dựng hệ thống web hỗ trợ dạy và học THPT (lớp 10–12) — Bản v3

> **Phiên bản:** 3.0 · **Ngày lập:** 30/12/2026 · **Trạng thái:** Dự thảo chờ phê duyệt
> **Thay thế:** [Bản v2 ngày 28/12/2026](./ke-hoach-he-thong-web-thpt-10-12-v2) khi bản này được duyệt
> **Căn cứ:** Bản v2; kết quả lớp bồi dưỡng THPT-62 (Vinh, 26–28/12/2026) và khảo sát đầu khóa 58 giáo viên; chương trình Vật lí và Sinh học ban hành kèm Thông tư 32/2018/TT-BGDĐT
> **Repo:** AI4Edu (fossbk-spec). Bản Markdown này là bản nguồn.

## 1. Tóm tắt điều hành

Bản v3 bắt đầu với **Vật lí 10 và Sinh học 10**, rồi mở rộng sang khối và môn khác theo cổng kiểm chứng. Kiến trúc, ngân sách và nguyên tắc an toàn của bản v2 được giữ nguyên. Hóa học 10 chuyển sang giai đoạn 4.

**MVP 90 ngày (05/01–04/04/2027):** 1–2 tổ chuyên môn, 10–15 giáo viên pilot, 4–6 lớp học sinh. Ba năng lực: (1) kho học liệu và ngân hàng câu hỏi dùng chung có kiểm duyệt; (2) tạo bài luyện tập/kiểm tra và xuất ra web, bản in, Google Form; (3) trợ lý LLM giới hạn, chỉ bật khi hai năng lực đầu đã chạy ổn định.

**Vì sao chọn cặp môn này:** hai môn thử hai yêu cầu dữ liệu khác nhau. Vật lí cần công thức, đơn vị, đồ thị và đáp án số có sai số cho phép. Sinh học cần hình có chú thích, sơ đồ quá trình và câu hỏi khái niệm. Phần dùng được cho cả hai môn sẽ dễ mang sang các môn còn lại hơn.

**Nguyên tắc không đổi:** một nguồn dữ liệu, nhiều cách trình bày; giáo viên là người duyệt cuối; thiết kế cho wifi lớp học yếu.

**Giới hạn chính là thời gian kiểm duyệt của giáo viên**, không phải tốc độ lập trình. Lịch mở rộng ở mục 7 tính theo giới hạn này.

## 2. Những thay đổi chính so với bản v2

| Hạng mục | Bản v2 | Bản v3 |
|---|---|---|
| Môn khởi đầu | Vật lí + Hóa học 10 | Vật lí + Sinh học 10 |
| Nội dung đầu tiên | "Các chương học kì 2 trước" | Nêu rõ chủ đề, yêu cầu cần đạt và số câu (mục 6) |
| Mốc 200 câu | Cuối tháng 1 | 30 câu cuối tháng 1; 120 câu trước pilot; 200 câu cuối pilot |
| Tết (06/02/2027) | Trùng sprint 2 | Dành riêng 02–15/02, không giao hạn cho giáo viên |
| Kiểm duyệt | Một cấp | Một cấp, nhưng người duyệt khác người soạn và tự giải trước khi xem đáp án |
| Dữ liệu học sinh | Mã lớp/mã ẩn danh | Dùng dữ liệu giả cho đến khi trường duyệt quy chế dữ liệu |
| Nạp đáp án thật | Chưa quy định thời điểm | Chỉ sau khi test phân quyền đạt |
| Câu trả lời ngắn | Khớp chính xác | Đáp án số có đơn vị và sai số cho phép; nhận cả dấu phẩy và dấu chấm thập phân |
| Hình ảnh | Chưa quy định riêng | Bắt buộc có nguồn, quyền sử dụng và mô tả thay thế |
| Trợ lý LLM | Một sprint riêng (16–29/03) | Làm sau cùng; là phần đầu tiên bị cắt nếu trễ |
| Mở rộng | Lí/Hóa 11–12, rồi Toán và Sinh trong 07–09/2027 | Mỗi giai đoạn hai gói môn–khối; xong 12 gói trong năm 2028 |

## 3. Căn cứ từ lớp tập huấn 62

| Buổi | Kết quả kiểm chứng | Hệ quả cho thiết kế |
|---|---|---|
| 1 – Ý tưởng & thẩm định AI | 18 file ý tưởng, bẫy lỗi AI, game và trợ lý mẫu | Giáo viên cần mẫu sẵn và công cụ thẩm định, không cần thêm công cụ sinh nội dung tự do |
| 2 – Hồ sơ M1–M4 | 127 file; phần lớn cặp đủ kế hoạch, ma trận/đặc tả, đề, đáp án riêng, KHBD CV5512; vẫn còn trùng lặp, lệch phiên bản, đáp án có lúc gộp vào đề | Ngân hàng câu hỏi phải gắn ma trận/đặc tả và tách quyền đáp án ngay từ mô hình dữ liệu |
| 3 – Triển khai số | 61 file; 15 HTML, Google Form tự chấm, link Netlify, script Apps Script; mỗi cặp một file riêng, câu hỏi trùng ở hai nơi | Một nguồn dữ liệu sinh nhiều định dạng; không để giáo viên tự quản lý file rời |

Khảo sát đầu khóa (58 phản hồi): 49/58 tự định vị Nhóm A cơ bản, 8 Nhóm B, 1 Nhóm C. Năng lực yếu nhất: trợ lý AI tùy chỉnh/NotebookLM, gamification và khảo thí số, quản trị kho dùng chung, thẩm định học liệu, mentor đồng nghiệp. Internet lớp học và thiết bị học sinh chủ yếu 2–3/5. Kết luận thiết kế: giao diện phải nhẹ, mẫu sẵn cho giáo viên cơ bản, mentor đi kèm từ ngày đầu, và không phụ thuộc mạng ổn định trong giờ học.

## 4. Phạm vi MVP 90 ngày

### 4.1. Trong phạm vi

- **Người dùng:** giáo viên Vật lí/Sinh học lớp 10 của 1–2 tổ chuyên môn (10–15 người), học sinh 4–6 lớp, 1 quản trị viên hệ thống, 3–5 mentor kiêm kiểm duyệt viên.
- **Kho dùng chung:** học liệu và câu hỏi theo cấu trúc Môn → Lớp → Chương → Bài → Yêu cầu cần đạt → Mức độ nhận thức. Tìm kiếm theo từ khóa và bộ lọc; chưa làm tìm kiếm ngữ nghĩa.
- **Ngân hàng câu hỏi:** ba dạng câu — trắc nghiệm 4 lựa chọn, đúng/sai, trả lời ngắn (số kèm đơn vị và sai số cho phép, hoặc text trong danh sách đáp án chấp nhận). Mỗi câu bắt buộc có: đáp án, lời giải, mức độ, yêu cầu cần đạt, nguồn gốc, trạng thái kiểm duyệt, người soạn, người duyệt. Câu có hình phải thêm nguồn, quyền sử dụng và mô tả thay thế.
- **Tạo bài:** chọn câu theo ma trận đơn giản (số câu × mức độ), trộn thứ tự câu/lựa chọn, xuất ba định dạng từ cùng một dữ liệu: trang web luyện tập (link/QR) và bản in Word/PDF trước pilot, Google Form trong pilot. Đáp án tách riêng cho giáo viên.
- **Luyện tập offline:** tải một file HTML tự chứa cho bài luyện tập; đáp án nằm trong file nên chỉ dùng luyện tập, ghi rõ trên giao diện.
- **Trợ lý LLM giới hạn (chỉ làm nếu pilot ổn định, xem mục 7):** gợi ý câu hỏi mới từ học liệu đã duyệt, viết lại câu hỏi, rà soát bẫy lỗi AI theo checklist. Mọi đầu ra ở trạng thái "nháp AI", giáo viên duyệt mới vào ngân hàng. Ghi nhật ký model, prompt, chi phí.
- **Tài khoản và phân quyền:** đăng nhập Google; bốn vai trò giáo viên, kiểm duyệt viên, quản trị, học sinh (học sinh chỉ vào bài luyện tập bằng link/QR, không cần tài khoản ở MVP).
- **Báo cáo tối thiểu:** số lượt làm bài luyện tập, tỉ lệ đúng theo câu và theo yêu cầu cần đạt, xuất CSV.

### 4.2. Ngoài phạm vi (hoãn có chủ đích)

Chấm tự luận bằng LLM; sinh KHBD tự động hoàn chỉnh; RAG trên toàn bộ kho; tìm kiếm ngữ nghĩa; cộng đồng/hỏi đáp trên hệ thống; đa trường/đa tổ chức; ứng dụng di động native; phân tích độ khó/độ phân biệt chính thức (chỉ thu thập dữ liệu, chưa công bố chỉ số khi cỡ mẫu nhỏ); tích hợp LMS/Quizizz/Kahoot/Azota; các môn và khối lớp khác.

### 4.3. Tiêu chí MVP đạt

MVP chỉ được coi là đạt khi đồng thời: hệ thống chạy ổn định 4 tuần pilot cuối; ít nhất 10 giáo viên dùng thật ít nhất 2 lần/tuần; ngân hàng có 200 câu đã duyệt; ít nhất 30 bài luyện tập/kiểm tra được tạo từ hệ thống; không có sự cố lộ đáp án kiểm tra. Nếu trợ lý LLM đã bật, chi phí trung bình không vượt ngưỡng ở mục 9.

## 5. Kiến trúc và quyết định kỹ thuật

### 5.1. Tái dùng hay viết mới

| Thành phần hiện có | Quyết định |
|---|---|
| `ai4edu/core/llm_provider.py` (Gemini/Claude/OpenAI) | Tái dùng làm thư viện cổng LLM, bổ sung ghi nhật ký chi phí và giới hạn hạn mức |
| `ai4edu/services`, `ai4edu/models` | Tham khảo mô hình; viết lại theo miền THPT trong ứng dụng mới, không kéo theo dữ liệu tiểu học |
| `app.py` Streamlit (1.302 dòng) | Đóng băng làm demo Toán/Tiếng Việt tiểu học; không phát triển tính năng THPT trên Streamlit vì yếu về phân quyền, đa người dùng và offline |
| `docs/` VitePress | Giữ làm trang tài liệu/hướng dẫn; kế hoạch và hướng dẫn sử dụng viết Markdown trong repo |
| Dữ liệu chương trình tiểu học trong `ai4edu/data` | Không dùng cho MVP; dữ liệu Vật lí/Sinh học 10 nhập mới theo chuẩn metadata |

### 5.2. Stack đề xuất

- **Ứng dụng:** monolith mô-đun (chưa microservices): backend Python FastAPI, frontend React + Vite dạng PWA nhẹ, một repo, một lần triển khai.
- **Dữ liệu:** PostgreSQL cho dữ liệu cấu trúc; lưu trữ file S3-compatible cho học liệu; hàng đợi tác vụ chỉ thêm khi xuất file/LLM gây nghẽn thật.
- **Xác thực:** Google OAuth, phân quyền theo vai trò trong ứng dụng.
- **Triển khai:** một máy chủ đám mây nhỏ hoặc nền tảng container; sao lưu cơ sở dữ liệu hằng ngày, giữ 14 bản; môi trường staging tách production.
- **Chất lượng ngay từ sprint 0:** CI chạy test và kiểm tra cú pháp, test khói cho luồng tạo bài/xuất file/phân quyền đáp án, file LICENSE và README cập nhật cho repo.

Lý do chọn monolith: đội 1–2 người, miền nghiệp vụ chưa ổn định; tách dịch vụ sớm chỉ tăng chi phí vận hành. Khi mở rộng đa trường mới xét tách module đánh giá và LLM.

### 5.3. Mô hình dữ liệu lõi

`Subject → Grade → Chapter → Lesson → LearningOutcome → Question / Material → Matrix → Assessment → Attempt → Result`, kèm `User`, `Role`, `Review` (kiểm duyệt), `AILog` (nhật ký LLM), `Version` cho câu hỏi/học liệu. Câu hỏi đã dùng trong một bài kiểm tra thì đóng băng phiên bản đó; sửa câu hỏi tạo phiên bản mới, không sửa ngược lịch sử.

Trường bổ sung ở bản v3: `Question.author_id` khác `Review.reviewer_id`; `answer_value`, `answer_unit`, `tolerance` cho câu số; `Media` gồm nguồn, quyền sử dụng, mô tả thay thế. Mỗi `LearningOutcome` lưu số trang trong Thông tư 32. Tên bài theo bộ sách là lớp ánh xạ riêng, không dùng làm khóa chính.

### 5.4. An toàn đáp án và offline

- Đáp án kiểm tra chính thức chỉ ở máy chủ, vai trò giáo viên/kiểm duyệt mới xem được; bản xuất cho học sinh không chứa đáp án.
- Gói HTML offline chỉ cho luyện tập và phải ghi rõ "bản luyện tập — có đáp án trong file".
- Kiểm tra chính thức làm online trên hệ thống hoặc in giấy; không hứa hẹn kiểm tra offline bảo mật trên thiết bị học sinh.

## 6. Nội dung khởi đầu và kiểm duyệt

### 6.1. Chọn chủ đề theo lịch dạy

Theo khung toàn quốc, học kì I năm học 2026–2027 kết thúc trước 18/01/2027 và năm học kết thúc trước 31/5/2027 ([giaoduc.net.vn](https://giaoduc.net.vn/khung-ke-hoach-thoi-gian-nam-hoc-toan-quoc-tu-nam-hoc-2026-2027-post262027.gd)). Pilot 08/03–04/04 vì vậy rơi vào học kì II.

Bảng dưới là **ước tính** từ thời lượng của Thông tư 32, với 2 tiết/tuần, 36 tiết ở học kì I và học kì II bắt đầu 11/01. Tổ chuyên môn phải thay bằng kế hoạch dạy học thật của trường ở sprint 0.

| | 11/01–31/01 | 15/02–07/03 | 08/03–04/04 (pilot) | Sau 04/04 |
|---|---|---|---|---|
| **Vật lí 10** | Phần cuối Động lực học | Công, năng lượng, công suất | Phần cuối năng lượng, Động lượng | Phần cuối Động lượng, Chuyển động tròn, Biến dạng của vật rắn |
| **Sinh học 10** | Thông tin tế bào, chu kì tế bào | Phân bào, công nghệ tế bào | Vi sinh vật | Phần cuối Vi sinh vật, Virus |

Hai gói mẫu PHY10-01 (đồ thị vận tốc–thời gian) và BIO10-01 (cấu trúc tế bào, vận chuyển qua màng) thuộc phần đầu năm học. Chúng được giữ cho giai đoạn 2 để dùng từ tháng 9/2027.

### 6.2. Các gói của MVP

| Gói | Chủ đề | Thời lượng theo TT32 | Trang* | Câu trước pilot | Câu cuối pilot |
|---|---|---|---|---:|---:|
| PHY10-02 | Công, năng lượng, công suất | 10 tiết | 13 | 35 | 50 |
| PHY10-03 | Động lượng | 6 tiết | 14 | 25 | 35 |
| PHY10-04 | Chuyển động tròn; biến dạng của vật rắn | 4 + 4 tiết | 14–15 | 0 | 15 |
| BIO10-02 | Chu kì tế bào và phân bào | Thuộc Sinh học tế bào (54%) | 19 | 25 | 30 |
| BIO10-03 | Vi sinh vật | Cùng Virus: 27%, khoảng 19 tiết | 20–21 | 35 | 45 |
| BIO10-04 | Virus và các ứng dụng | Tính chung ở trên | 21 | 0 | 25 |
| | **Tổng** | | | **120** | **200** |

*Số trang in trong chương trình từng môn, ban hành kèm Thông tư 32/2018/TT-BGDĐT. Số câu là đề xuất của dự án, điều chỉnh sau khi đo thời gian duyệt.

Mỗi gói khi hoàn chỉnh có: bảng yêu cầu cần đạt, 1 kế hoạch bài dạy, 1 hoạt động tương tác, 1 phiếu dùng khi mất mạng, bộ câu hỏi kèm lời giải và 1 nhiệm vụ có sản phẩm minh chứng. Học liệu cả hai môn tối thiểu 20 đơn vị.

### 6.3. Gói khởi động PHY10-02: Công, năng lượng, công suất

**Yêu cầu cần đạt dùng cho 15 câu đầu** (tóm tắt, giáo viên đối chiếu nguyên văn):

| Mã nội bộ | Yêu cầu cần đạt | Số câu |
|---|---|---:|
| PHY10-02.a | Nêu biểu thức tính công, đơn vị; tính công trong trường hợp đơn giản | 3 |
| PHY10-02.b | Rút ra động năng bằng công của lực tác dụng khi vật bắt đầu từ trạng thái nghỉ | 2 |
| PHY10-02.c | Nêu và vận dụng công thức thế năng trong trường trọng lực đều | 2 |
| PHY10-02.d | Phân tích chuyển hóa động năng–thế năng; vận dụng bảo toàn cơ năng | 4 |
| PHY10-02.e | Vận dụng công suất, liên hệ với lực và vận tốc | 2 |
| PHY10-02.g | Nêu định nghĩa và vận dụng hiệu suất | 2 |

- **Hoạt động tương tác:** vật rơi từ độ cao thay đổi được. Học sinh dự đoán, quan sát hai cột động năng và thế năng, rồi giải thích. Có lựa chọn bật lực cản để thấy khi nào cơ năng không bảo toàn.
- **Nhiệm vụ thực hành:** lập bảng số liệu và tính hiệu suất của một thiết bị nâng, dùng số liệu cho sẵn.
- **Yêu cầu chưa phủ bằng câu hỏi:** chế tạo mô hình minh họa bảo toàn năng lượng. Giáo viên đánh giá bằng sản phẩm, không thay bằng trắc nghiệm.

**Ca kiểm tính đúng** (lấy g = 9,8 m/s², bỏ qua lực cản):

| Tình huống | Kết quả phải ra |
|---|---|
| Vật 2 kg thả từ nghỉ ở độ cao 5 m, mốc thế năng tại mặt đất | Cơ năng 98 J; khi còn cách đất 2 m: thế năng 39,2 J, động năng 58,8 J, tốc độ ≈ 7,67 m/s; sát đất ≈ 9,90 m/s |
| Nâng đều vật 50 kg lên 6 m trong 12 s, công suất toàn phần 350 W | Công có ích 2940 J; công suất có ích 245 W; hiệu suất 70% |

### 6.4. Gói khởi động BIO10-02: Chu kì tế bào và phân bào

| Mã nội bộ | Yêu cầu cần đạt | Số câu |
|---|---|---:|
| BIO10-02.a | Nêu khái niệm chu kì tế bào; trình bày các giai đoạn và quan hệ giữa chúng dựa vào sơ đồ | 4 |
| BIO10-02.b | Giải thích nguyên phân dựa vào nhân đôi và phân li nhiễm sắc thể | 3 |
| BIO10-02.c | Giải thích phân chia bất thường có thể dẫn đến ung thư; nêu biện pháp phòng tránh | 2 |
| BIO10-02.d | Giải thích giảm phân, thụ tinh và nguyên phân là cơ sở của sinh sản hữu tính | 3 |
| BIO10-02.e | So sánh nguyên phân và giảm phân | 2 |
| BIO10-02.g | Trình bày một số nhân tố ảnh hưởng đến giảm phân | 1 |

- **Hoạt động tương tác:** sắp xếp hình các kì và kéo nhãn vào nhiễm sắc thể, thoi phân bào, màng nhân. Hình tự vẽ hoặc có giấy phép rõ ràng.
- **Nhiệm vụ thực hành:** đếm số tế bào ở từng kì trên một hình cho sẵn, tính tỉ lệ và nêu giới hạn của kết luận.
- **Yêu cầu chưa phủ bằng câu hỏi:** làm và quan sát tiêu bản. Hoạt động số chỉ hỗ trợ chuẩn bị, không thay thực hành.
- **Lưu ý:** nội dung ung thư ở mức kiến thức phổ thông, có nguồn y tế chính thức; không hỏi bệnh sử của học sinh hoặc gia đình.

**Ca kiểm tính đúng** với tế bào có 2n = 8:

| Thời điểm | Số nhiễm sắc thể mỗi tế bào | Số chromatid mỗi tế bào |
|---|---|---:|
| Kì giữa nguyên phân | 8 kép | 16 |
| Kì sau nguyên phân | 16 đơn | 0 |
| Mỗi tế bào con sau nguyên phân | 8 đơn | 0 |
| Mỗi tế bào sau giảm phân I | 4 kép | 8 |
| Mỗi tế bào sau giảm phân II | 4 đơn | 0 |

### 6.5. Hai gói phải sẵn sàng khi pilot bắt đầu

- **PHY10-03 Động lượng:** định nghĩa động lượng, bảo toàn trong hệ kín, liên hệ lực với tốc độ thay đổi động lượng, thay đổi năng lượng khi va chạm. Ca kiểm: xe 2 kg chạy 3 m/s dính vào xe 1 kg đứng yên thì cùng chạy 2 m/s; động lượng giữ 6 kg·m/s; động năng giảm từ 9 J còn 6 J.
- **BIO10-03 Vi sinh vật:** nhóm và kiểu dinh dưỡng, các pha sinh trưởng của quần thể vi khuẩn, yếu tố ảnh hưởng, kháng sinh và tác hại của lạm dụng, ứng dụng. Ca kiểm: 1.000 tế bào, thời gian thế hệ 20 phút, sau 2 giờ có 64.000 tế bào nếu luôn ở pha lũy thừa. Không đưa hướng dẫn nuôi cấy tác nhân gây bệnh; thực hành theo quy định an toàn phòng thí nghiệm của trường.

### 6.6. Quy trình kiểm duyệt

1. Người soạn nhập câu hỏi bằng mẫu CSV/Excel; hệ thống báo lỗi định dạng từng dòng.
2. Người duyệt, **khác người soạn**, tự giải khi chưa xem đáp án, rồi so kết quả.
3. Người duyệt kiểm theo checklist: đúng kiến thức, khớp yêu cầu cần đạt, đáp án duy nhất, lời giải đủ, đơn vị và sai số đúng, nguồn và quyền rõ, không trùng.
4. Câu đạt được công bố trong tổ. Câu có đáp án lệch quay lại người soạn, không sửa thẳng khi duyệt.

**Tải kiểm duyệt:** 200 câu × 10 phút ≈ 33 giờ. Bốn người duyệt, 2 giờ/tuần mỗi người, cần hơn 4 tuần, chưa tính sửa và duyệt lại. Phải đo thời gian thật trên 30 câu đầu. Nếu trung vị vượt 15 phút/câu, giảm số câu hoặc thêm người duyệt; không rút ngắn checklist.

**Nguồn:** ưu tiên sản phẩm lớp 62 đủ M1–M4, đáp án tách riêng, khớp ma trận. Chưa kiểm kê được số sản phẩm Sinh học 10 dùng được; đây là việc của sprint 0. Nội dung sách giáo khoa chỉ liên kết tới nguồn chính thức, không sao chép nguyên văn.

**Repo công khai:** chỉ đưa yêu cầu, dữ liệu giả và ca kiểm. Câu hỏi và đáp án dùng cho kiểm tra chính thức không được đưa vào repo này.

## 7. Lộ trình mở rộng với cổng kiểm chứng

| Giai đoạn | Thời gian | Thêm | Lý do | Cổng đạt để đi tiếp |
|---|---|---|---|---|
| 1. MVP | 05/01–04/04/2027 | Vật lí 10, Sinh học 10 (học kì II) | Chứng minh vòng khép kín | Toàn bộ tiêu chí mục 4.3 |
| 2. Đủ năm học lớp 10 | 04–06/2027 | Phần học kì I của hai môn; đề theo ma trận, đánh giá chung | Sẵn sàng cho cả năm học mới | ≥150 câu học kì I/môn; ≥3 đợt kiểm tra chung; không lộ đáp án; hài lòng ≥4/5 |
| 3. Lên lớp 11 | 07–09/2027 | Vật lí 11, Sinh học 11 | Cùng tổ chuyên môn; học sinh pilot lên lớp 11 | Mỗi gói ≥150 câu; hai môn lớp 10 chạy ổn định đầu năm học |
| 4. Môn mới ở khối quen | 10–12/2027 | Hóa học 10, Toán 10 | Chỉ thêm yếu tố môn mới; cần người soạn và người duyệt mới | Mỗi gói ≥150 câu; thêm môn không phải sửa mô hình dữ liệu lõi |
| 5. Hoàn thiện 12 gói | 2028 | Vật lí 12, Sinh học 12; sau đó Hóa học và Toán 11–12 | Lớp 12 gắn với thi tốt nghiệp nên cần quy trình đã ổn định | Chốt lịch chi tiết ở cổng cuối 2027 |

Trường thứ hai và kiểm duyệt hai cấp chỉ xem xét sau cổng giai đoạn 4, để không vừa thêm môn vừa thêm trường. Các môn ngoài 12 gói quyết định sau giai đoạn 5.

### 7.1. Điều kiện mở một gói môn–khối

1. Có người soạn và người duyệt là hai người khác nhau, đã được phân công giờ.
2. Yêu cầu cần đạt được giáo viên bộ môn đối chiếu nguyên văn; nội dung cốt lõi và chuyên đề được tách riêng.
3. Ít nhất 150 câu đã duyệt, ưu tiên chủ đề sắp dạy.
4. Kiểm lại ngẫu nhiên 20 câu bởi giáo viên chưa tham gia gói: không có câu sai đáp án. Nếu có, rà lại toàn bộ gói.
5. Giai đoạn trước đạt cổng và không còn sự cố lộ đáp án chưa xử lý.

Mỗi giai đoạn thêm khoảng 300 câu, tương đương 50 giờ duyệt. Với 8 giờ duyệt/tuần cần hơn 6 tuần, nên hai gói mỗi quý là mức hợp lý. Tháng 7–8 là thời gian hè: nếu giáo viên không làm việc, dời lịch giai đoạn 3 chứ không giảm chuẩn.

Nếu không đạt cổng, dừng mở rộng và sửa nguyên nhân gốc thay vì thêm tính năng.

### 7.2. Kế hoạch 90 ngày

| Sprint | Trọng tâm | Bàn giao kiểm chứng được |
|---|---|---|
| 0 (05–18/01) | Chốt lịch dạy và bộ sách, bảng yêu cầu cần đạt, schema, mẫu CSV, CI, LICENSE; đo baseline; kiểm kê sản phẩm lớp 62 | Giáo viên hai môn ký duyệt bảng yêu cầu cần đạt; báo cáo baseline |
| 1 (19/01–01/02) | Đăng nhập, phân quyền, nhập–duyệt–xuất cho một chủ đề mỗi môn | Test phân quyền đạt bằng dữ liệu giả, sau đó 30 câu PHY10-02 và BIO10-02 đi hết vòng tới web và bản in; đo được thời gian duyệt |
| Tết (02–15/02) | Chỉ sửa lỗi kỹ thuật | Không giao hạn cho giáo viên |
| 2 (16/02–07/03) | Tạo bài theo ma trận, luyện tập offline, báo cáo tối thiểu; mở rộng ngân hàng | 60 câu đã duyệt/môn; web, bản in và file offline khớp nội dung; đào tạo giáo viên 2 buổi |
| 3 (08–21/03) | Pilot tuần 1–2; xuất Google Form | Nhật ký dùng thật, danh sách lỗi đã phân loại |
| 4 (22/03–04/04) | Pilot tuần 3–4; trợ lý LLM nếu ổn định; đo KPI | 100 câu đã duyệt/môn; báo cáo pilot và quyết định go/no-go |

**Trước khi pilot với học sinh thật:** trường phải duyệt quy chế dữ liệu. Nếu chưa có vào 08/03, pilot chỉ với giáo viên và dữ liệu giả; tiêu chí dùng trên lớp chưa được coi là đạt.

**Thứ tự cắt khi trễ:** trợ lý LLM → Google Form → số câu của PHY10-04 và BIO10-04. Không cắt kiểm duyệt, test phân quyền hoặc sao lưu. Nếu cắt số câu, tiêu chí 200 câu chưa đạt và cổng MVP phải lùi lại. Nếu các quyết định ở mục 12 chưa xong vào 05/01, dời toàn bộ mốc và chọn lại chủ đề theo lịch dạy mới.

## 8. KPI và cách đo

| KPI | Baseline | Mục tiêu MVP | Cách đo |
|---|---|---|---|
| Thời gian tạo một bài luyện tập 20 câu | Đo ở sprint 0 với 5 giáo viên làm theo cách cũ | Giảm ≥40% so baseline | Bấm giờ cùng một nhiệm vụ chuẩn trước/sau |
| Giáo viên dùng thật | 0 | ≥10 giáo viên, ≥2 lần/tuần trong pilot | Nhật ký hệ thống, không tính tài khoản thử |
| Câu hỏi đã duyệt | 0 | 200 câu, 100/môn | Trạng thái kiểm duyệt trong hệ thống |
| Bài tạo từ hệ thống | 0 | ≥30 bài | Đếm bài đã xuất ít nhất một định dạng |
| Chất lượng câu hỏi | — | ≥90% câu qua duyệt không sửa nội dung ở vòng 2 | Nhật ký kiểm duyệt |
| Thời gian duyệt một câu | Đo trên 30 câu đầu | Trung vị ≤10 phút | Nhật ký kiểm duyệt |
| Sự cố lộ đáp án | — | 0 | Báo cáo sự cố + test phân quyền tự động |
| Chi phí LLM (nếu đã bật) | — | ≤150.000 đồng/giáo viên/tháng ở pilot | Nhật ký `AILog` theo người dùng |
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

Rủi ro ngân sách lớn nhất không phải máy chủ mà là thời gian kiểm duyệt của giáo viên; vì vậy phải đo thời gian duyệt sớm và điều chỉnh số câu theo thực tế, không chạy theo số lượng. Chi phí giai đoạn 5 (năm 2028) cần lập lại khi qua cổng cuối 2027.

## 10. An toàn, pháp lý và vận hành

- **Dữ liệu giả trước:** không nhập kết quả của học sinh thật, kể cả dưới mã ẩn danh, cho đến khi trường duyệt quy chế dữ liệu.
- **Đáp án:** không nạp đáp án thật trước khi test phân quyền đạt.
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
| Kiểm duyệt quá tải | Đo trên 30 câu đầu, tối đa hai gói mỗi quý, ghi nhận giờ chuyên môn |
| Nội dung lệch lịch dạy | Chốt kế hoạch dạy học thật ở sprint 0, chọn chủ đề theo tuần pilot |
| Thiếu sản phẩm Sinh học 10 từ lớp 62 | Kiểm kê ở sprint 0; nếu thiếu, tăng giờ soạn hoặc giảm số câu |
| Hình Sinh học vi phạm bản quyền | Tự vẽ hoặc dùng hình có giấy phép; thiếu nguồn thì không được duyệt |
| Nội dung AI sai | Chỉ gợi ý từ học liệu đã duyệt, nháp AI bắt buộc duyệt, nhật ký truy vết |
| Lộ đáp án | Tách gói luyện tập/kiểm tra, test phân quyền tự động, đáp án không xuống client |
| Wifi yếu | PWA nhẹ, HTML luyện tập offline, bản in luôn xuất được |
| Phụ thuộc một lập trình viên | Monolith đơn giản, tài liệu vận hành trong repo, CI/test, sao lưu tự động |

## 12. Quyết định cần phê duyệt trước khi bắt đầu

1. Duyệt phạm vi v3: Vật lí 10 và Sinh học 10, Hóa học 10 chuyển sang giai đoạn 4.
2. Chốt trường và tổ pilot, 10–15 giáo viên, ít nhất một người soạn và một người duyệt khác nhau cho mỗi môn.
3. Cung cấp bộ sách, ấn bản và kế hoạch dạy học học kì II của trường pilot.
4. Chốt chủ nhiệm sản phẩm và người có quyền cắt phạm vi khi trễ.
5. Chốt trần ngân sách hạ tầng và LLM cho 90 ngày đầu.
6. Chốt quy chế dữ liệu học sinh, điều kiện chia sẻ học liệu, và ứng dụng đặt ở repo riêng tư hay công khai.
7. Chốt ngày bắt đầu chính thức.

## 13. Mức độ kiểm chứng của bản này

| Nội dung | Tình trạng |
|---|---|
| Yêu cầu cần đạt và thời lượng của các gói mục 6 | Đã đọc trong văn bản Thông tư 32/2018; bản trong kế hoạch là tóm tắt, **chưa** được giáo viên bộ môn duyệt |
| Kết quả các ca kiểm tính đúng | Đã tính lại; giáo viên cần xác nhận cách diễn đạt và quy ước làm tròn |
| Lịch dạy ở mục 6.1 | **Ước tính**, chưa có kế hoạch dạy học của trường |
| Thời gian duyệt 10 phút/câu | **Giả định** từ bản v2, chưa đo |
| Số sản phẩm Sinh học 10 của lớp 62 | **Chưa kiểm kê** |

Kế hoạch chỉ mở rộng khi vòng nhỏ chạy thật: câu hỏi đã duyệt → tạo bài một lần → xuất nhiều định dạng → học sinh luyện tập → giáo viên xem báo cáo.
