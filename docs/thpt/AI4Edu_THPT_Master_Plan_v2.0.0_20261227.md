---
title: "AI4Edu THPT — Đề án tổng hợp chi tiết v2.0"
description: "Phương án 12 gói nội dung THPT và kế hoạch triển khai; draft chờ review độc lập"
---

# AI4EDU THPT — ĐỀ ÁN TỔNG HỢP CHI TIẾT v2.0
Ngày 27/12/2026 | Dự thảo để chủ nhiệm và giáo viên bộ môn xem xét
Phạm vi ưu tiên: Toán, Vật lí, Hóa học, Sinh học lớp 10–12. Nền tảng mở rộng theo môn và trường, có lộ trình 12 tháng, chưa triển khai thực tế. Đây là bản kế hoạch quyết định thống nhất, thay cho các bản đề xuất v1.0/v1.1 dùng để đối chiếu. Không thay đổi dự án tiểu học Hoàng Mai.

## I. Tóm tắt điều hành và mục tiêu
**Kết luận: GO WITH CHANGES.** Giữ một nền tảng dùng chung, một nguồn dữ liệu chuẩn, nhiều sản phẩm đầu ra, học được trong điều kiện mạng yếu và kiểm soát bởi giáo viên. Không làm 12 website riêng biệt. Tổ chức 12 gói môn–khối, bắt đầu đúng hai lát cắt Lý 10 và Hóa 10, dùng dữ liệu giả và có người phản biện độc lập.
Đề án tổng hợp từ tài liệu 5 trang và kế hoạch chi tiết cập nhật theo khối lớp/môn học (bản nội bộ được cung cấp cho nhóm, không đăng link ở repo công khai). Tài liệu mới mở rộng năng lực số, AI, an toàn mạng, hỗ trợ GV, PDCA và phạm vi môn. Các điểm này được đưa vào lõi, dữ liệu, workflow, roadmap và nghiệp vụ tương ứng, không triển khai song song hai hệ thống.
Mục tiêu năm 1: 12 gói cốt lõi có mapping từng YCCĐ được GV duyệt; tối thiểu hai hoạt động mẫu và 30 item đã review/gói vào mốc tháng 4–5; có cơ chế dữ liệu/rights/version, học liệu online/offline, mẫu ma trận/rubric và phản biện. Mục tiêu mở rộng Tin học/Công nghệ và các môn khác chỉ thực hiện nếu đủ người, nội dung, hạ tầng và chủ nhiệm duyệt.
### 1.1. Review hiện trạng và tài liệu đầu tiên
Theo báo cáo tập huấn được cung cấp, 67 GV đã tham gia; 58 phản hồi khảo sát, 49/58 tự nhận mức cơ bản (84,5%). Ba buổi có 18, 127, 61 file (tổng 206 lượt file, có thể trùng); 15 HTML ở buổi 3. Mạng và thiết bị thường mức 2–3/5. Các số liệu này là thông tin của đề án, chưa phải kết quả kiểm đếm độc lập từ thư mục sản phẩm gốc.

| Mục | Nhận xét | Yêu cầu sửa |
|---|---|---|
| Mục tiêu | Dựa trên nhu cầu GV thật, giải quyết phân mảnh | Chốt 4 môn 10–12 là phạm vi sản phẩm năm đầu; các môn khác chỉ là khả năng mở rộng. |
| Sản phẩm buổi 1–3 | Nguồn hạt giống tốt nhưng 206 lượt file không phải 206 học liệu đạt chuẩn | Bảng inventory: ID, môn/lớp, tác giả, quyền, phiên bản, M1–M4, trùng lặp, rubric, mức kiểm duyệt. Không nạp mù. |
| Yêu cầu sư phạm | Đúng hướng ma trận và YCCĐ, 4 hoạt động, giáo viên duyệt | Chương trình Bộ là canonical, SGK là ánh xạ; YCCĐ có mã và nguồn, phân biệt cốt lõi/chuyên đề tự chọn; không áp TT27 hay KHBD tiểu học. |
| Kiến trúc | PWA + dịch vụ + dữ liệu + LLM hợp lý về dài hạn | MVP modular monolith (một codebase, một CSDL), chưa microservices/RAG phức tạp, chưa nhiều tích hợp. |
| P0 hệ thống | Kho, ngân hàng, Studio và LLM đều P0 quá rộng; quản trị P1 không an toàn | Quyền truy cập, kiểm duyệt, tách đáp án, nhật ký, khả năng phục hồi là P0 bắt buộc. LLM authoring giới hạn, RAG sau khi kho có nguồn sạch. |
| Offline | Phù hợp wifi yếu nhưng chưa nêu giao thức/lưu trữ | Hai chế độ: luyện tập offline (học liệu đã duyệt, không nhạy cảm), kiểm tra chính thức có máy chủ/giấy và quy trình xử lý sự cố. Không đưa khóa đáp án vào gói thi của HS. |
| Đánh giá chung | Ý tưởng ma trận–đề–đáp án tốt | Kiểm tự động coverage, điểm, số câu, định dạng, đề tương đương; có quyền nhập đề Sở lớp 12, tách đáp án. AI chỉ đề xuất/rubric, người dạy quyết định điểm cuối. |
| KPI | 100 học liệu, 20 GV, giảm 50% thời gian... là mục tiêu có ích | Định nghĩa đơn vị, mẫu đo, đối chứng trước/sau, tiêu chí pass. Không hứa giảm 50% hay chất lượng 100% trước pilot. |
| Nguồn lực | 1–2 dev và 1 chuyên gia sư phạm phù hợp MVP | Bốn đầu mối chuyên môn theo 4 môn; mỗi môn phân người soạn/người phản biện độc lập, có chủ nhiệm chốt. Hạ tầng và ngân sách LLM cần chủ nhiệm duyệt. |
| Bản quyền | CC chỉ được gắn khi có quyền rõ | Không mặc định SGK, hình, video, file của GV là CC; lưu nguồn/giấy phép, chỉ xuất bản phần được phép. |
| Vận hành | Bản kế hoạch để ổn định bảo mật tới tháng 11–12 | Đưa security, backup, monitoring, accessibility và test từ tuần 1; chỉ hardening quy mô ở tháng 11–12. |

**Phạm vi MVP em đề xuất:** GV chọn lớp–môn–chủ đề/YCCĐ → nhập hoặc tạo câu hỏi → phản biện tự động và chuyên môn → duyệt → xuất 1 gói HTML luyện tập offline + 1 phiếu Word/PDF + 1 Excel ngân hàng/đề → giao qua link/QR; xem kết quả demo. Chỉ hai chủ đề Vật lí 10 và Hóa học 10 làm vertical slice ban đầu (có thể thay theo học kỳ thực tế), nhưng mô hình nội dung ngay từ đầu hỗ trợ đủ 12 gói. Chưa triển khai thi chính thức, học bạ số, AI chấm điểm cuối cùng, game tự phát sinh không kiểm duyệt, hay dữ liệu học sinh thật.
### 1.2. Review chi tiết bản kế hoạch cập nhật
Mục 1.1 — Khung pháp lý: Có căn cứ đúng về TT02, CV3456, TT18, QĐ2422, CV6206 và ba luật. Bổ sung CV5588, TT89/2026, TT13/2026/quy chế thi hợp nhất. Phân biệt văn bản pháp lý, hướng dẫn chuyên môn, quy ước nội bộ và đề xuất của nhóm xây dựng.
Mục 1.2 — Single source of truth: Chỉnh chuỗi phụ thuộc. YCCĐ không phải là con của bài SGK; một YCCĐ có thể ánh xạ nhiều bài/SGK, một bài nhiều YCCĐ. Đầu ra giữ ID/revision; đề, đáp án, kết quả là các thực thể riêng. Offline bắt buộc có phương án tương đương khả dụng, không bắt buộc mỗi bài đều có HTML và MP4 và QR; ngoại tuyến không thể phụ thuộc link QR đến web từ xa.
Mục 2 — Phân tầng lớp: Lớp 10 xây nền, lớp 11 xử lý dữ liệu, lớp 12 phản biện/ôn tập là thiết kế hợp lý. Đây là chiến lược sư phạm, không phải mức NC1 khác nhau; cả ba lớp cùng bậc NC1 theo hướng dẫn, tăng dần độ phức tạp và tự chủ. Lớp 12 không biến mọi hoạt động thành luyện thi.
Mục 3.1–3.3 — Nhóm STEM: chuyển các ví dụ thành seed có kiểm duyệt; sửa Vật lí 11 từ trường/lực từ và Toán 11 xác suất có điều kiện. Tách chủ đề thực thuộc CTGDPT khỏi “Bài 10/11/12” theo sách. Không gắn hardcode số bài khi chưa biết ấn bản. Thí nghiệm ảo là minh họa, không thay thế thực hành bắt buộc hoặc bằng chứng thực nghiệm thật.
Mục 3.4–3.7 — Mở rộng: hữu ích như backlog, nhưng các môn có mô hình đánh giá khác và phải có chuyên gia riêng. Tách GDQP-AN khỏi HĐTN-HN; thêm danh mục Giáo dục thể chất, Nội dung giáo dục địa phương, Âm nhạc, Mĩ thuật (theo phạm vi áp dụng) trước khi dùng cụm “toàn bộ môn”. Không triển khai nơi lưu nhật ký sức khỏe cá nhân, dữ liệu di truyền hoặc dấu hiệu nguy cơ của học sinh bằng AI trong MVP.
Mục 4 — Lộ trình: giữ PDCA và hỗ trợ nhóm giáo viên cơ bản; chuyển kiểm soát bảo mật, phân quyền, sao lưu, phục hồi, kiểm dữ liệu và accessibility lên tháng 1. Mục tiêu 100 học liệu, 20 GV, 5 đợt kiểm tra, 3 trường, 30 mentor, giảm 50% thời gian là mục tiêu đề nghị, không phải kết quả hoặc nghĩa vụ pháp lý; có điều kiện nghiệm thu trước khi mở rộng.
Các kết quả tập huấn từ ngày 26–28/12 là mô tả theo tài liệu ngày 27/12; vì kỳ bồi dưỡng chưa kết thúc tại mốc lập kế hoạch, cần ghi ngày chốt khảo sát/sản phẩm, không coi là báo cáo cuối kỳ. Cần kiểm 206 lượt file theo hash và nguồn quyền, không nhập tất cả tự động. Các khung 4C, bộ Master Prompt M1–M4 được dùng như mẫu nội bộ; tên/định nghĩa, phiên bản, quyền sử dụng và tiêu chí cần tổ trưởng xác nhận trước khi cấu hình.

## II. Căn cứ chương trình, chính sách và đánh giá
### 2.1. CTGDPT hiện hành và quy định chung
1. [Thông tư 32/2018/TT-BGDĐT và các chương trình môn học (bản gốc đăng lại trên cổng trường công lập)](https://thcsaimo.hanoi.edu.vn/van-ban-cua-bo-giao-duc/thong-tu-322018tt-bgddt-ve-ban-hanh-chuong-trinh-giao-duc-pho-thong/vbctmb/3769/529402). Đã đối chiếu mục V – nội dung và YCCĐ của bốn phụ lục trong [bản PDF văn bản Bộ](https://api-v5.hanoisoft.com.vn/storage/bactuliem/tieuhocdongngacb/ckfinder/userfiles/files/thong-tu-32-2018-tt-bgddt-ban-hanh-chuong-trinh-giao-duc-pho-thong-moi%20%281%29.pdf). Đây là CTGDPT 2018 đang áp dụng đủ lớp 10, 11, 12, không phải một CTGDPT 2026 hoàn toàn mới.
2. [TT20/2021](https://vanban.chinhphu.vn/default.aspx?docid=203766&pageid=27160) sửa Điều 3; [TT13/2022](https://vanban.chinhphu.vn/?docid=206343&pageid=27160) sửa chương trình tổng thể, nhất là cấu trúc môn lựa chọn; [TT17/2025](https://vanban.chinhphu.vn/?docid=215347&pageid=27160&typegroupid=6) sửa các môn sử–địa/công dân, không sửa trực tiếp bốn môn STEM này. Trong [chương trình tổng thể hợp nhất](https://moet.gov.vn/content/vanban/Lists/VBPQ/Attachments/1483/vbhn-chuong-trinh-tong-the.pdf), Toán bắt buộc, 105 tiết/năm/lớp; Vật lí, Hóa học, Sinh học do HS lựa chọn, 70 tiết/môn/năm/lớp. Cụm chuyên đề lựa chọn 35 tiết/môn/năm, tách khỏi nội dung cốt lõi; không mặc định HS học cả ba môn tự nhiên hay cả ba cụm chuyên đề. Thứ tự tuần và bài do trường/SGK lựa chọn.
3. [TT101/2026 – bản ký, Điều 2](https://xdcs.cdnchinhphu.vn/446259493575335936/2026/12/7/101-2026-tt-bgddt-signed-c8cf-975fb-1796623416386298361797.pdf) ban hành 30/11/2026, hiệu lực 15/01/2027, điều chỉnh tiểu học/ngoại ngữ, không đổi nội dung của bốn môn THPT. Bản tin web có lỗi ghi năm 2026; ngày lấy từ bản ký trang 4.
4. [TT22/2021](https://vanban.chinhphu.vn/?docid=203926&pageid=27160) về đánh giá THCS/THPT đã được sửa bởi [TT89/2026](https://vanban.chinhphu.vn/?classid=1&docid=220070&pageid=27160), có hiệu lực **01/12/2026**. [Giải thích chính thức](https://xaydungchinhsach.chinhphu.vn/thong-tu-89-2026-tt-bgddt-sua-doi-bo-sung-quy-dinh-ve-danh-gia-hoc-sinh-cac-cap-hoc-119261020155918241.htm) nêu: lớp 12 có kiểm tra định kỳ chung cuối học kỳ đối với môn Sở lựa chọn; kiểm tra máy tính cần hạ tầng/phần mềm đủ điều kiện, thông báo trước, đảm bảo xác thực, toàn vẹn, lưu trữ, bảo mật và khả năng truy xuất; có phương án phù hợp HS khuyết tật. Sản phẩm MVP chưa phải hệ thống khảo thí đủ điều kiện hoặc học bạ số chính thức. Khi sự cố ảnh hưởng bài làm phải theo quy trình nhà trường, kể cả kiểm tra lại/chuyển giấy theo văn bản.
5. [CV5512/2020](https://thcsandong.haiphong.edu.vn/van-ban-bo-gddt/cong-van-so-5512bgddt-gdtrh-vv-xay-dung-va-to-chuc-thuc-hien-ke-hoach-giao-duc/vbctmb/20343/86921) là hướng dẫn KHBD; [CV7991/2024 – hướng dẫn thực hiện](https://thanhphosoctrang.edu.vn/upload/thanhphosoctrang/files/shares/Namhoc20242025/Vanban/2024_CV_SGD__T_ThucHienKiemTraDanhGiaDoiVoiCapTHCS_THPT.pdf) là căn cứ ma trận/đặc tả. Cần nhập mẫu đang áp dụng của Sở/trường, không hardcode tỷ lệ dạng câu cho mọi môn. Bộ sản phẩm M1 kế hoạch/ma trận/đặc tả, M2 đề, M3 đáp án/rubric, M4 KHBD phải sinh từ cùng revision.
6. [Luật 91/2025/QH15](https://vanban.chinhphu.vn/?classid=1&docid=214590&pageid=27160), [NĐ356/2025](https://vanban.chinhphu.vn/default.aspx?docid=216387&pageid=27160) hiệu lực 01/01/2026 và [NĐ88/2026 về dữ liệu giáo dục](https://vanban.chinhphu.vn/?docid=217356&pageid=27160) hiệu lực 15/05/2026; [TT111/2026](https://vanban.chinhphu.vn/?docid=220775&orggroupid=4&pageid=27160) có hiệu lực 05/02/2027 nên đưa vào mốc kiểm tương lai. Không kết luận đạt pháp lý chỉ từ thiết kế; nhà trường xác định quyền xử lý, lưu giữ, chuyển dữ liệu, đồng ý/ủy quyền phù hợp, không gửi thông tin định danh lên LLM. [TT114/2026](https://vanban.chinhphu.vn/?docid=220821&pageid=27160) hiệu lực 06/02/2027; theo dõi phạm vi thay đổi liên quan trước triển khai.

**Chốt sư phạm:** cấu hình CTGDPT-version → môn–lớp → mạch nội dung → chủ đề → YCCĐ có nguồn → bài/SGK mapping → câu hỏi/hoạt động/rubric. Mọi YCCĐ trong gói phát hành phải được đối chiếu từng dòng với phụ lục Bộ và giáo viên ký xác nhận. Nội dung dưới đây là bản đồ triển khai theo mạch, không thay văn bản chính thức hay kế hoạch tuần của nhà trường.
### 2.2. NLS, giáo dục AI và an toàn mạng
[TT02/2025/TT-BGDĐT](https://vanban.chinhphu.vn/?classid=1&docid=212648&pageid=27160&typegroupid=6) và [CV3456/BGDĐT-GDPT ngày 27/6/2025, bản văn bản Bộ](https://filethpt.hcm.edu.vn/data/doc/2025/thpttanphong/2025_8/19/cv-3456-bgddt-hd-trien-khai-khung-nls_198202515.pdf) là căn cứ lập registry NLS. Khối 10–12 cùng NC1. Mỗi mã chỉ báo có nội dung, cấp/lớp, loại minh chứng và nguồn. Không coi một mã gắn vào bài là minh chứng năng lực nếu HS không thực hiện hoạt động.
[TT18/2026/TT-BGDĐT](https://vanban.chinhphu.vn/default.aspx?docid=217451&pageid=27160) hiệu lực 12/5/2026: khung dành cho GV/CBQL, có các mức cơ bản, thành thạo, nâng cao. Nhóm A/B/C và số 49/58 thuộc khảo sát/tổ chức lớp bồi dưỡng; không mặc nhiên là xếp loại chính thức theo TT18. Cần bảng tự đánh giá bằng rubric và minh chứng tương ứng, hỗ trợ giáo viên lên mức tiếp theo.
[QĐ2422/QĐ-BGDĐT ngày 18/8/2026 và CV5588 ngày 19/8/2026](https://xaydungchinhsach.chinhphu.vn/quyet-dinh-so-2422-qd-bgddt-ve-khung-noi-dung-giao-duc-tri-tue-nhan-tao-ai-cho-hoc-sinh-pho-thong-119260820163256297.htm) triển khai giáo dục AI từ năm học 2026–2027. Tách 12 tiết AI cốt lõi/lớp/năm thành chuyên đề trong kế hoạch giáo dục của cơ sở, có phương án thiết bị và offline. Lồng ghép AI ở môn học để củng cố/vận dụng, không tự tăng YCCĐ hoặc tính trùng tiết. Nội dung mở rộng do trường xác định. Quyết định cách bố trí theo kế hoạch thực tế, không tự thêm tiết chính khóa ngoài phê duyệt. Công cụ phải được nhà trường rà độ tuổi và điều khoản, không yêu cầu HS lập tài khoản cá nhân.
[CV6206/BGDĐT-GDPT ngày 14/9/2026](https://thcsgiathuy.hanoi.edu.vn/van-ban-bo-gd/vv-huong-dan-trien-khai-thuc-hien-giao-duc-an-toan-mang-toan-dien-trong-cac-co/vbctmb/5414/1106457) và [hướng dẫn của Bộ](https://dangcongsan.vn/bogiaoducdaotao/tin-tuc-hoat-dong/huong-dan-giao-duc-an-toan-mang-toan-dien-trong-cac-co-so-giao-duc-pho-thong.html): tích hợp an toàn mạng theo mục tiêu môn, độ tuổi, kế hoạch nhà trường; không phát sinh môn mới. ATM1–ATM8 và B/KK được sử dụng như khung mã hóa chủ đề và mức ưu tiên đề xuất của dự án. Chưa xác nhận từng mã/B/KK trong toàn bộ ma trận là chỉ báo nguyên văn của Bộ vì file phụ lục bản ký chưa đọc được đầy đủ; yêu cầu người phụ trách đối chiếu trước khi công bố.
[Luật AI 134/2025/QH15](https://vanban.chinhphu.vn/?classid=1&docid=216334&pageid=27160) hiệu lực 01/3/2026; [Luật An ninh mạng 116/2025/QH15](https://vanban.chinhphu.vn/?classid=&docid=216499&pageid=27160) hiệu lực 01/7/2026. Kết hợp Luật 91/2025, NĐ356/2025 và NĐ88/2026 đã nêu ở mục II. Không gắn nhãn “tuân thủ 100%” khi chưa xác định chủ thể xử lý, căn cứ xử lý, đồng ý/ủy quyền khi cần, quyền truy cập, thời hạn lưu, nhà cung cấp, chuyển dữ liệu, xử lý sự cố và yêu cầu pháp lý cụ thể.
### 2.3. Bốn chế độ đánh giá không được trộn lẫn
Luyện tập: bài học tương tác, tự chấm, phản hồi, giải thích; dùng dữ liệu giả hoặc được phép, không đồng nhất với điểm chính thức.
Đánh giá thường xuyên: giáo viên chọn hình thức/rubric/checklist phù hợp YCCĐ, xác nhận kết quả. Hệ thống lưu minh chứng, không tự kết luận năng lực học sinh bằng LLM.
Đánh giá định kỳ của trường/Sở: TT22/2021 được sửa bởi [TT89/2026 có hiệu lực 01/12/2026](https://vanban.chinhphu.vn/?classid=1&docid=220070&pageid=27160). Lớp 12 có đề định kỳ chung cuối HKI/HKII với môn do Sở lựa chọn. Nhà trường tổ chức, chịu trách nhiệm. Ma trận địa phương được cấu hình; kiểm tra máy tính chỉ khi đủ điều kiện; không lưu đáp án chưa mở vào client, cache hoặc gói offline học sinh. Thiết kế giấy dự phòng và quy trình khiếu nại/sự cố.
Luyện thi tốt nghiệp: [cấu trúc định dạng và đề minh họa từ Bộ](https://vqa.moet.gov.vn/vi/news/thong-bao/cau-truc-dinh-dang-de-thi-tot-nghiep-thpt-tu-nam-2025-74.html), [đề tham khảo chính thức](https://vqa.moet.gov.vn/vi/news/tin-tuc-su-kien/de-thi-tham-khao-ky-thi-tot-nghiep-thpt-tu-nam-2025-159.html), [02/VBHN-BGDĐT ngày 17/4/2026](https://vanban.chinhphu.vn/?docid=217887&pageid=27160) hợp nhất TT24/2024 với TT13/2026. Chủ yếu lớp 12; Toán và Văn bắt buộc thi, hai môn thi tự chọn theo quy chế. Không gọi mẫu luyện là đề thi chính thức hoặc áp mặc định thời gian/tỉ lệ/dạng câu này cho lớp 10,11.
Mẫu ôn thi dự kiến: Toán 90 phút; 12 MCQ ×0,25; 4 nhóm đúng/sai tối đa 1 điểm/nhóm; 6 trả lời ngắn ×0,5 = 10. Vật lí/Hóa/Sinh 50 phút: 18 MCQ ×0,25, 4 nhóm đúng/sai tối đa 1 điểm/nhóm, 6 trả lời ngắn ×0,25 = 10. Nhóm môn dùng 24 MCQ và 4 nhóm đúng/sai cũng tổng 10. Đúng/sai 4 ý, kiểm tính điểm từng mức (0/0,1/0,25/0,5/1 cho 0/1/2/3/4 ý đúng theo profile ôn thi định dạng hiện hành), không chấm mỗi ý bằng 1/4 tùy tiện. Trả lời ngắn phải kiểm quy tắc dấu, dấu thập phân, làm tròn, giới hạn biểu diễn theo mẫu đề đang áp dụng. Không sử dụng số điểm, số lượng câu hay profile trên như quy định cứng cho mọi đợt. Chốt phiên bản profile từ đề và hướng dẫn chấm công khai thực tế trước khi sử dụng.
GDQP-AN không phải môn chỉ nhận xét. Điều 5 TT22/2021 phân biệt các môn/hoạt động đánh giá bằng nhận xét và các môn kết hợp nhận xét với điểm số. HĐTN-HN có kết quả Đạt/Chưa đạt; 3 mức rubric nội bộ có thể hỗ trợ giáo viên nhưng không thay thế 2 mức chính thức. GDQP-AN theo quy định điểm số và thực hành phù hợp, chỉ đưa các nội dung học liệu giáo dục an toàn/kỹ năng số vào backlog, không mô phỏng kỹ thuật vũ khí.

## III. Thiết kế chương trình và sản phẩm theo 3 khối
### 3.1. Phân tầng sư phạm
| Khối | Trọng tâm môn học & năng lực số | Minh chứng và hình thức offline |
|---|---|---|
| 10 | Nền tảng, kiểm chứng thông tin, an toàn tài khoản, minh bạch nguồn và AI; làm quen MCQ/đúng-sai/trả lời ngắn trong luyện tập | Bài tương tác nhẹ, bảng kiểm nguồn, phiếu in và giải thích bằng lời; không cần tài khoản cá nhân |
| 11 | Phân tích số liệu, dự án liên môn, thử mô phỏng, quyền riêng tư/công bằng, kiểm nghiệm đầu ra AI | Bảng số liệu, biểu đồ, rubric, hồ sơ nhóm đã giảm định danh, phiếu in tương đương |
| 12 | Tư duy phản biện/đạo đức AI, trách nhiệm, nghiên cứu và hướng nghiệp; ôn tập phù hợp môn thi đã lựa chọn | Đề luyện versioned, thống kê theo YCCĐ, phản biện nguồn, không đưa điểm tự động thành điểm học bạ |
NC1 là cùng mức hướng dẫn cho ba lớp; mức độ tự chủ, độ phức tạp và tình huống tăng dần. Không đồng nhất NLS với môn Tin học, không đẩy nghĩa vụ 12 tiết giáo dục AI sang riêng các môn tự nhiên.
### 3.2. Phương án tổ chức 12 tiết AI cốt lõi cho từng khối (dự kiến để tổ chuyên môn đối chiếu)
Mỗi khối có một module plan 12 tiết tách biệt, hợp kế hoạch nhà trường. Các phân bổ dưới đây là **đề xuất cấu trúc**, không phải bảng phân phối tiết chính thức; đối chiếu từng yêu cầu của phụ lục QĐ2422 và CV5588 trước duyệt.
| Mạch | 10 (3 tiết đề nghị/mạch) | 11 (3 tiết đề nghị/mạch) | 12 (3 tiết đề nghị/mạch) |
|---|---|---|---|
| Con người là trung tâm | Vai trò kiểm soát con người, nhận diện rủi ro | Quy trình dùng AI an toàn, trách nhiệm và công bằng | Quyền kiểm soát, trách nhiệm giải trình trong vòng đời AI |
| Đạo đức AI | Minh bạch sử dụng AI, nguồn và quyền | Quyền dữ liệu, kiểm chứng và thiên lệch | Phản biện đạo đức, liêm chính học thuật, kiểm chứng bằng nguồn độc lập |
| Kĩ thuật và ứng dụng | Prompt, kiểm đầu ra, ứng dụng học tập an toàn | Khảo sát mô hình và dữ liệu giả, phân tích kết quả | Chọn công cụ phù hợp, đánh giá và cải thiện đầu ra |
| Thiết kế hệ thống AI | Thành phần hệ thống, input/output, giới hạn | Thiết kế bài toán, dữ liệu và kiểm thử | Dự án AI giáo dục đơn giản, đánh giá, tài liệu, phản biện |
Tổ chuyên môn tra mã chính xác 10.A1...12.A1 từ phụ lục, không gán mã suy đoán; hoạt động môn học có thể củng cố nhưng không tự tính trùng 12 tiết. Mỗi chuyên đề có bản giáo viên và phiếu offline, dữ liệu giả, tiêu chí minh chứng.
### 3.3. Quy ước khung an toàn mạng
ATM1 thông tin số; ATM2 ứng xử; ATM3 quyền riêng tư; ATM4 tài khoản/thiết bị/sự cố; ATM5 sức khỏe số; ATM6 tác quyền và sáng tạo; ATM7 sử dụng AI an toàn; ATM8 hỗ trợ và cộng đồng. Đây là mã nội bộ bám 8 chủ đề, cần kiểm lại nguyên văn, B/KK và cấp học so với văn bản. Tất cả hoạt động chọn theo YCCĐ và điều kiện thực tế. Không ép dùng mạng xã hội, tài khoản cá nhân, dữ liệu thật hay thiết bị của học sinh.
### 3.4. Mẫu đơn vị học liệu có thể dùng lại
Một LessonUnit có môn/khối/YCCĐ, mã nguồn và phiên bản SGK; mục tiêu, chuẩn đầu vào, phân hóa, hoạt động, chỉ báo NLS/AI/ATM và minh chứng, 1 KHBD M4, M1 ma trận, M2 đề/bài, M3 đáp án/rubric, 1 HTML offline, bản in, dữ liệu giả, quyền sử dụng, log GV duyệt và hash. Lưu mã YCCĐ và mapping nhiều-nhiều, không dùng số bài SGK làm chuẩn toàn quốc.
## IV. Khối lớp 10: Nền tảng và an toàn số

**Quy tắc chung cho từng gói:** có danh sách mạch/chủ đề, YCCĐ, bộ học liệu, 3 mức nhận thức theo ma trận được duyệt, câu hỏi đa dạng, rubric, thí nghiệm/mô phỏng thích hợp, bản in và offline. Chuyên đề lựa chọn có ID riêng. Không tự đặt thời lượng từng bài khi chưa có KHGD trường. Dùng ký hiệu nội bộ MATH10/PHY10/CHEM10/BIO10, không tự gọi đây là mã chính thức của Bộ.

### 1. Toán 10 — MATH10 (105 tiết nội dung cốt lõi/năm)

| Mạch/chủ đề cần phát triển | Học liệu và công cụ đề xuất |
|---|---|
| Mệnh đề, tập hợp, phép toán tập hợp | Thẻ khái niệm, sơ đồ Venn tương tác, bài đúng/sai và phản ví dụ. |
| Bất phương trình/hệ bất phương trình bậc nhất hai ẩn | Công cụ kéo miền nghiệm trên mặt phẳng, xác định điểm thuộc miền, bài ràng buộc thực tế. |
| Hàm số, hàm bậc hai, dấu tam thức và phương trình quy về bậc hai | Đồ thị có tham số; bảng biến thiên, nghiệm và điều kiện. |
| Tổ hợp, các quy tắc đếm, nhị thức Newton mức cốt lõi (n = 4 hoặc n = 5) | Mô phỏng cây đếm, hoán vị/chỉnh hợp/tổ hợp, tránh đếm trùng. |
| Hệ thức lượng trong tam giác và vectơ | Công cụ dựng tam giác, tổng vectơ, tích vô hướng; liên hệ hợp lực. |
| Tọa độ phẳng: đường thẳng, đường tròn, các đường conic ở mức yêu cầu cốt lõi | Vẽ và kéo điểm, khoảng cách, quan hệ vị trí; phân biệt dạng conic. |
| Thống kê mẫu không ghép nhóm, sai số, xác suất cổ điển | Nhập tập số liệu, biểu đồ, trung tâm/phân tán, mô phỏng phép thử. |

- **YCCĐ minh họa (diễn giải):** xác định miền nghiệm hệ bất phương trình, giải thích sự thay đổi hình dáng đồ thị parabol khi tham số đổi, vận dụng quy tắc đếm vào tình huống thực, tính xác suất trên không gian mẫu hữu hạn.
- **Sản phẩm đầu tiên:** bài tương tác đồ thị bậc hai và bộ bài tập có đáp án tính bằng code. Cho HS nêu điều kiện xác định, kiểm nghiệm bằng đồ thị; nhiệm vụ mở dùng rubric, không đánh giá chỉ đáp án.
- **Kiểm chất lượng:** so nghiệm và điều kiện; kiểm trục đối xứng, giao điểm, miền nghiệm, quy ước độ/radian. Sinh dữ liệu bằng template và seed có thể tái tạo, test cận và trường hợp suy biến.
- **Chuyên đề lựa chọn:** quy nạp/nhị thức Newton tổng quát n và hệ số (chuyên đề 10.1); hệ phương trình bậc nhất ba ẩn; ứng dụng sâu các đường conic. Tách khỏi phần chung, không gắn toàn bộ vào đề phổ thông.

**Tích hợp NLS/AI/ATM và minh chứng:** biểu đồ thống kê gây hiểu nhầm, HS so sánh hai nguồn, xác định tỷ lệ/trục, lập luận; đồ thị parabol và quy tắc đếm/nhị thức Newton n=4,5. Minh chứng: phiếu phân tích sai số và dữ liệu tổng hợp, offline giấy hoặc HTML tự chứa.
**Mã ứng viên từ kế hoạch mới (chưa duyệt từng chỉ báo):** 1.2.NC1a, 1.3.NC1a, 6.2.NC1a; ATM1/2. Tổ chuyên môn tra nguyên văn, mức độ và địa chỉ SGK/YCCĐ trước khi dùng; không tính hoàn thành chỉ vì đã gắn mã.

### 2. Vật lí 10 — PHY10 (70 tiết cốt lõi/năm nếu HS chọn môn)

| Mạch/chủ đề | Học liệu tương tác/đánh giá |
|---|---|
| Mở đầu, phương pháp, đo lường và sai số | Bảng đo ảo, đọc thang đo, ước lượng sai số, nhận diện an toàn phòng thực hành. |
| Động học | Mô phỏng vị trí–thời gian, vận tốc–thời gian; đọc độ dốc, dự đoán chuyển động, chuyển động biến đổi đều và ném trong phạm vi chương trình. |
| Động lực học: lực trong thực tiễn, tổng hợp và phân tích lực, cân bằng và mômen lực, khối lượng riêng và áp suất chất lỏng | Kéo vectơ lực, phân tích tình huống Newton, tổng hợp/phân tích lực và cân bằng/mômen; bài toán khối lượng riêng và áp suất chất lỏng. Kiểm thử bằng dữ liệu giả. |
| Công, năng lượng, công suất | Thanh năng lượng, đồ thị, hiệu suất và bài toán thực tiễn. |
| Động lượng | Mô phỏng va chạm trên mô hình giáo dục, so sánh tổng động lượng trước/sau. |
| Chuyển động tròn | Quan sát gia tốc hướng tâm, chu kỳ và tần số. |
| Biến dạng vật rắn | Đồ thị lực–độ dãn và vùng áp dụng mô hình đàn hồi. |

- **YCCĐ minh họa:** đọc đồ thị chuyển động, dùng kết quả thí nghiệm/số liệu để lý giải quan hệ lực–khối lượng–gia tốc, phân tích chuyển hóa năng lượng, xác định và giải thích sai số.
- **MVP PHY10-01:** Động học/đồ thị v–t. 1 KHBD, 1 mô phỏng thay tham số với đồ thị, 1 phiếu offline, 15 câu hỏi (5 nhận biết, 5 thông hiểu, 5 vận dụng – tỷ lệ đề nghị cho ngân hàng luyện, không áp đặt cho đề chính thức), 1 nhiệm vụ thực hành phân tích bảng số liệu. 
- **Kiểm chất lượng:** tính đại lượng và đơn vị SI, kiểm dấu và hướng vector, test giới hạn v=0 hoặc gia tốc=0 trong mô phỏng phù hợp, đối chiếu đồ thị với công thức đã duyệt. Mô phỏng không thay toàn bộ thí nghiệm trong chương trình.
- **Chuyên đề:** ứng dụng Vật lí trong nghề nghiệp; Trái Đất/bầu trời; Vật lí và bảo vệ môi trường.

**Tích hợp NLS/AI/ATM và minh chứng:** chuyển động, đồ thị độ dịch chuyển–thời gian/v–t, rơi tự do, ném, lực ma sát, tổng hợp/phân tích lực, cân bằng/mômen, khối lượng riêng/áp suất. Không đưa “dao động cơ” như kiến thức lớp 10; game phải kiểm lại nội dung/grade trước nhập kho. Bài 10/12 phụ thuộc SGK; không mặc định toàn quốc.
**Mã ứng viên từ kế hoạch mới (chưa duyệt từng chỉ báo):** 1.2.NC1a, 6.3.NC1a; ATM1/7. Tổ chuyên môn tra nguyên văn, mức độ và địa chỉ SGK/YCCĐ trước khi dùng; không tính hoàn thành chỉ vì đã gắn mã.

### 3. Hóa học 10 — CHEM10 (70 tiết cốt lõi/năm nếu HS chọn môn)

| Mạch/chủ đề | Học liệu và công cụ |
|---|---|
| Nhập môn, cấu tạo nguyên tử, đồng vị và electron | Mô hình nguyên tử, ghép orbital, bảng dữ liệu nguyên tố. |
| Bảng tuần hoàn | Tra cứu nguyên tố, biểu đồ xu hướng tính chất theo chu kỳ/nhóm. |
| Liên kết hóa học | Mô hình liên kết, phân cực, tương tác, lựa chọn biểu diễn cấu trúc. |
| Phản ứng oxi hóa–khử | Bài tập số oxi hóa, cân bằng phương trình, giải thích electron. |
| Năng lượng hóa học | Sơ đồ năng lượng, enthalpy, phân biệt phản ứng tỏa/thu nhiệt. |
| Tốc độ phản ứng | Mô phỏng đồ thị theo nhiệt độ/nồng độ/chất xúc tác trong mô hình giáo dục. |
| Nhóm halogen | Bảng so sánh tính chất và ứng dụng, câu hỏi dựa trên dữ liệu. |

- **YCCĐ minh họa:** mô tả cấu trúc nguyên tử, giải thích xu hướng tuần hoàn, viết và kiểm cân bằng phản ứng, giải thích diễn biến đồ thị động học.
- **MVP CHEM10-01:** Cấu tạo nguyên tử + xu hướng tuần hoàn, hoặc chủ đề tốc độ phản ứng nếu tổ đang dạy. 1 KHBD, 1 mô phỏng/biểu đồ tương tác, 15 câu được GV duyệt, 1 phiếu offline, 1 rubric giải thích.
- **Kiểm chất lượng:** dữ liệu nguyên tố từ nguồn xác nhận; bảo toàn số nguyên tử/điện tích khi tính phương trình; test đơn vị và làm tròn; giáo viên kiểm danh pháp và nội dung. Không hướng dẫn HS tự pha trộn hóa chất, tạo khí độc, phản ứng nguy hiểm. Chỉ mô phỏng hoặc hoạt động an toàn do giáo viên phê duyệt.
- **Chuyên đề:** cơ sở Hóa học nâng cao; phòng chống cháy nổ (chỉ nhận diện/giáo dục an toàn); thực hành Hóa học và CNTT.

**Tích hợp NLS/AI/ATM và minh chứng:** cấu tạo nguyên tử, bảng tuần hoàn, liên kết, redox, năng lượng, động học, halogen. Game liên kết và flashcard cấu hình e phải có kiểm tra hóa trị, điện tích, tính hợp lý. Câu hỏi có phương trình cân bằng và đơn vị.
**Mã ứng viên từ kế hoạch mới (chưa duyệt từng chỉ báo):** 1.2.NC1a, 3.2.NC1a; ATM1/6. Tổ chuyên môn tra nguyên văn, mức độ và địa chỉ SGK/YCCĐ trước khi dùng; không tính hoàn thành chỉ vì đã gắn mã.

### 4. Sinh học 10 — BIO10 (70 tiết cốt lõi/năm nếu HS chọn môn)

| Mạch/chủ đề | Học liệu và công cụ |
|---|---|
| Giới thiệu môn, phát triển bền vững, phương pháp nghiên cứu, cấp tổ chức sống | Sơ đồ cấp tổ chức, mini case, rubric thiết kế câu hỏi nghiên cứu. |
| Thành phần hoá học và cấu trúc tế bào | Sơ đồ tương tác, ghép chức năng bào quan, phân biệt tế bào. |
| Trao đổi chất, chuyển hóa năng lượng, thông tin tế bào | Mô phỏng vận chuyển qua màng, biểu đồ enzyme và năng lượng; giải thích có bằng chứng. |
| Chu kỳ tế bào, phân bào | Animation phân kỳ, nhận diện ảnh minh họa, sắp xếp các bước. |
| Vi sinh vật và virus | Sơ đồ khái niệm, bộ dữ liệu giả, so sánh cấu trúc và ứng dụng, đọc biểu đồ tăng trưởng ở mức an toàn. |

- **YCCĐ minh họa:** phân biệt bào quan theo cấu trúc/chức năng, giải thích vận chuyển qua màng, nhận biết giai đoạn phân bào, phân biệt virus với tế bào từ chứng cứ.
- **Lát cắt mở rộng BIO10-01:** cấu trúc tế bào và vận chuyển qua màng. 1 sơ đồ tương tác, 1 hoạt động dự đoán–quan sát–giải thích, 15 câu có đáp án/rubric, phiếu offline.
- **Kiểm chất lượng:** nhãn hình đúng, nguồn ảnh có quyền, đối chiếu thuật ngữ, không khẳng định nguyên nhân chỉ từ biểu đồ tương quan. Không dùng mẫu bệnh phẩm thật hoặc hướng dẫn nuôi cấy tác nhân gây bệnh; mô phỏng hoặc dữ liệu giả.
- **Chuyên đề lựa chọn:** công nghệ tế bào; công nghệ enzyme; ứng dụng vi sinh vật xử lý ô nhiễm (học liệu khái niệm, không hướng dẫn thực nghiệm sinh học rủi ro).

**Nghiệm thu chung lớp 10:** bảo đảm HS hiểu tham số/biểu diễn/năng lực thực hành cơ bản, chứ không chỉ chơi trò chơi. Mỗi chủ đề có checklist YCCĐ và ít nhất một sản phẩm minh chứng. Toàn bộ câu hỏi chỉ thuộc đúng khối/môn/chuyên đề đã chọn.

**Tích hợp NLS/AI/ATM và minh chứng:** tế bào, chuyển hóa, phân bào, vi sinh/virus. Infographic có nguồn và quyền; phân tích tuyên bố y sinh phổ thông, không tư vấn cá nhân hay đưa dữ liệu y tế thật. Offline bài đọc và sơ đồ.
**Mã ứng viên từ kế hoạch mới (chưa duyệt từng chỉ báo):** 1.2.NC1a, 3.2.NC1a; ATM1/6. Tổ chuyên môn tra nguyên văn, mức độ và địa chỉ SGK/YCCĐ trước khi dùng; không tính hoàn thành chỉ vì đã gắn mã.


## V. Khối lớp 11: Ứng dụng và dữ liệu số

### 5. Toán 11 — MATH11 (105 tiết nội dung cốt lõi/năm)

| Mạch/chủ đề | Học liệu và công cụ |
|---|---|
| Góc, hàm số, phương trình lượng giác | Đường tròn lượng giác, đồ thị sin/cos/tan/cot, giải và kiểm nghiệm nghiệm trong miền. |
| Dãy số, cấp số cộng, cấp số nhân | Bảng số, đồ thị, mô hình tích lũy và tăng trưởng. |
| Giới hạn dãy/hàm, hàm liên tục | Đồ thị phóng to, bảng giá trị, nhận diện điểm gián đoạn. |
| Lũy thừa, hàm mũ và logarit | Thanh trượt tham số, mô hình tăng/giảm, kiểm miền xác định. |
| Đạo hàm | Đồ thị tiếp tuyến, tốc độ biến thiên, quy tắc đạo hàm và đạo hàm cấp hai trong phạm vi. |
| Hình học không gian: song song, vuông góc, góc, khoảng cách, thể tích | Mô hình 3D nhẹ, bật/tắt các mặt và đường, đề có hình và chứng minh. |
| Thống kê mẫu ghép nhóm (xu hướng trung tâm); quy tắc cộng/nhân xác suất, biến cố độc lập | Bảng tần số, đọc biểu đồ, sơ đồ biến cố và mô phỏng độc lập. |

- **YCCĐ minh họa:** đọc tính tuần hoàn của đồ thị, vận dụng cấp số vào bài toán thực, tính và giải thích giới hạn trong trường hợp đơn giản, nhận biết ý nghĩa đạo hàm, lập luận quan hệ hình học.
- **Lát cắt mở rộng MATH11-01:** hàm lượng giác gắn với đồ thị tuần hoàn (liên môn Vật lí 11). Học sinh dự đoán chu kỳ và biên độ, giải bài tập, trình bày luận cứ. 
- **Kiểm:** miền nghiệm và nghiệm tổng quát; log chỉ trên miền hợp lệ; đối chiếu đồ thị với đại số; bài hình không gian không chấm đúng chỉ vì một hình minh họa. Cho phép cách viết đáp án tương đương có kiểm chứng.
- **Chuyên đề:** phép biến hình phẳng; yếu tố vẽ kỹ thuật; lý thuyết đồ thị ở mức làm quen.

**Tích hợp NLS/AI/ATM và minh chứng:** hàm mũ/logarit, lãi suất giả định, hình học không gian; xác suất hợp/giao/độc lập theo chương trình. Sửa “xác suất có điều kiện” của bản mới sang Toán 12. Minh chứng: giải thích giả định, kiểm tra lời giải AI bằng phép toán và ví dụ phản chứng; không quảng cáo sản phẩm tài chính.
**Mã ứng viên từ kế hoạch mới (chưa duyệt từng chỉ báo):** 1.3.NC1a, 5.2.NC1b, 6.2.NC1a; ATM2/5/7. Tổ chuyên môn tra nguyên văn, mức độ và địa chỉ SGK/YCCĐ trước khi dùng; không tính hoàn thành chỉ vì đã gắn mã.

### 6. Vật lí 11 — PHY11 (70 tiết cốt lõi/năm nếu chọn)

| Mạch/chủ đề | Học liệu, hoạt động |
|---|---|
| Dao động | Mô hình dao động điều hòa, đồ thị li độ/vận tốc/gia tốc, năng lượng. |
| Sóng | Mô phỏng truyền sóng, giao thoa, sóng dừng, liên hệ bước sóng–tần số. |
| Điện trường | Mô hình điện tích và đường sức, so sánh thế/điện thế, tụ điện trong phạm vi. |
| Dòng điện, mạch điện | Mô phỏng mạch thấp áp, đo ảo dòng–áp, đặc tuyến, công suất/năng lượng. |

- **YCCĐ minh họa:** giải thích quan hệ pha trong dao động từ đồ thị, xác định đại lượng sóng, đọc sơ đồ điện và số liệu đo, đưa ra dự đoán kiểm chứng.
- **Lát cắt mở rộng PHY11-01:** dao động điều hòa hoặc mạch điện thấp áp mô phỏng. 1 dashboard thí nghiệm ảo + bảng dữ liệu có thể tải CSV + phiếu phân tích. Liên môn Toán 11 nhưng khóa YCCĐ theo từng môn.
- **Kiểm:** đơn vị Hz/s/rad, bước mô phỏng ổn định và tách nhiễu; dữ liệu ảo không giả làm đo thật; kiểm mạch hở/ngắn trên mô phỏng an toàn, không hướng dẫn đấu điện lưới. 
- **Chuyên đề:** trường hấp dẫn; truyền thông tin vô tuyến; mở đầu điện tử học. Truy cập theo môn/chuyên đề HS thực tế chọn.

**Tích hợp NLS/AI/ATM và minh chứng:** dao động, sóng, điện trường, dòng điện và mạch điện. Con lắc đơn có thể làm nhiệm vụ minh họa dao động; thí nghiệm ảo phân tích dữ liệu có nguồn và sai số. Bỏ “từ trường & lực từ” khỏi danh mục Lý 11, chuyển sang Lý 12.
**Mã ứng viên từ kế hoạch mới (chưa duyệt từng chỉ báo):** 1.3.NC1a, 6.2.NC1a; ATM1/7. Tổ chuyên môn tra nguyên văn, mức độ và địa chỉ SGK/YCCĐ trước khi dùng; không tính hoàn thành chỉ vì đã gắn mã.

### 7. Hóa học 11 — CHEM11 (70 tiết cốt lõi/năm nếu chọn)

| Mạch/chủ đề | Học liệu và công cụ |
|---|---|
| Cân bằng hóa học, cân bằng trong dung dịch nước | Biểu đồ nồng độ theo thời gian, pH và dịch chuyển cân bằng; bài tập định tính/định lượng. |
| Nitrogen và sulfur | Bản đồ hợp chất, ứng dụng, ảnh hưởng môi trường, phân tích dữ liệu. |
| Đại cương hóa hữu cơ | Thẻ cấu trúc, phân loại, phổ minh họa, đồng phân và danh pháp. |
| Hydrocarbon | Bản đồ họ chất và quan hệ mạch carbon, bài tập cấu trúc/tính chất. |
| Dẫn xuất halogen, alcohol, phenol | So sánh nhóm chức, ứng dụng/an toàn. |
| Aldehyde, ketone, carboxylic acid | Nhận dạng nhóm chức, đối chiếu dữ kiện, sơ đồ chuyển hóa ở mức chương trình. |

- **YCCĐ minh họa:** giải thích chuyển dịch cân bằng trên đồ thị; đọc dữ liệu nhận biết nhóm chức; biểu diễn và phân biệt cấu tạo hữu cơ; thiết lập phản ứng hợp lệ từ dữ kiện.
- **Lát cắt mở rộng CHEM11-01:** cân bằng hóa học – kéo tham số mô hình, quan sát nồng độ, giải thích dựa trên cân bằng động; phiếu gồm bảng dữ kiện, nhận định và giải thích.
- **Kiểm:** kiểm cân bằng nguyên tố/điện tích, khối lượng, giới hạn giả thiết; pH không giải ngoài miền mô hình; kiểm tính duy nhất phương án đúng. Không nạp hướng dẫn thí nghiệm nguy hiểm vào trò chơi hoặc AI tutor.
- **Chuyên đề:** phân bón; thực hành/trải nghiệm Hóa hữu cơ; dầu mỏ và chế biến dầu mỏ (nội dung lý thuyết, môi trường, an toàn được duyệt).

**Tích hợp NLS/AI/ATM và minh chứng:** cân bằng, pH, N/S, nhóm hữu cơ và dẫn xuất, phương pháp tách/tinh chế hữu cơ theo phần tương ứng. Ví dụ địa phương tinh dầu cam Vinh là ngữ cảnh, không mặc định số bài. Video AI là minh họa có nhãn; kết quả thực nghiệm do GV kiểm; học sinh làm phiếu offline an toàn.
**Mã ứng viên từ kế hoạch mới (chưa duyệt từng chỉ báo):** 1.2.NC1a, 1.3.NC1a; ATM1/6. Tổ chuyên môn tra nguyên văn, mức độ và địa chỉ SGK/YCCĐ trước khi dùng; không tính hoàn thành chỉ vì đã gắn mã.

### 8. Sinh học 11 — BIO11 (70 tiết cốt lõi/năm nếu chọn)

| Mạch/chủ đề | Học liệu và công cụ |
|---|---|
| Trao đổi chất và năng lượng ở sinh vật | Sơ đồ dinh dưỡng khoáng, nước, quang hợp/hô hấp, tiêu hóa, tuần hoàn, trao đổi khí, bài tiết; đồ thị và case sinh lý. |
| Cảm ứng | Mô hình hướng động, phản ứng kích thích; sơ đồ thần kinh và tập tính. |
| Sinh trưởng, phát triển | Biểu đồ tăng trưởng, đối chiếu yếu tố điều hòa, vòng đời. |
| Sinh sản | Sơ đồ sinh sản vô tính/hữu tính ở thực vật/động vật; vận dụng giải thích trong phạm vi. |

- **YCCĐ minh họa:** giải thích đồ thị quang hợp/hô hấp, so sánh tổ chức trao đổi chất, phân tích phản ứng sinh vật đối với kích thích, phân biệt sinh trưởng/phát triển và sinh sản.
- **Lát cắt mở rộng BIO11-01:** quang hợp và trao đổi chất ở thực vật. 1 mô phỏng ánh sáng–chỉ số quang hợp bằng dữ liệu giáo dục giả, 1 bài phân tích biểu đồ, 1 thỏa thuận rubric. Không gán kết quả mô phỏng là kết quả sinh học thực nghiệm.
- **Kiểm:** không suy luận quan hệ nhân quả từ dữ liệu quan sát không kiểm soát; nhận biết điều kiện mô hình, nguồn và quyền ảnh; giáo viên kiểm giải thích sinh lý, không coi nội dung giáo dục là chẩn đoán/chăm sóc sức khỏe cá nhân.
- **Chuyên đề:** dinh dưỡng khoáng/nông nghiệp sạch; bệnh dịch và phòng ngừa ở mức kiến thức giáo dục; vệ sinh an toàn thực phẩm.

**Nghiệm thu chung lớp 11:** tăng yêu cầu giải thích và phân tích dữ liệu, vận dụng liên môn. Có nhiệm vụ tự luận/rubric và hoạt động thực hành, không đánh đồng điểm quiz với năng lực thực hành.

**Tích hợp NLS/AI/ATM và minh chứng:** trao đổi chất, cảm ứng, sinh trưởng, sinh sản. Đọc biểu đồ thí nghiệm giả lập quang hợp/hô hấp, phân biệt dữ liệu quan sát với dự đoán AI. Minh chứng: nhận xét xu hướng, giới hạn mô hình.
**Mã ứng viên từ kế hoạch mới (chưa duyệt từng chỉ báo):** 1.3.NC1a, 6.2.NC1a; ATM1/7. Tổ chuyên môn tra nguyên văn, mức độ và địa chỉ SGK/YCCĐ trước khi dùng; không tính hoàn thành chỉ vì đã gắn mã.


## VI. Khối lớp 12: Phản biện AI và ôn tập

### 9. Toán 12 — MATH12 (105 tiết nội dung cốt lõi/năm)

| Mạch/chủ đề | Học liệu và công cụ |
|---|---|
| Ứng dụng đạo hàm khảo sát hàm | Đồ thị, bảng biến thiên, đơn điệu/cực trị, cực đại–cực tiểu, tối ưu thực tế. |
| Nguyên hàm, tích phân và ứng dụng | Mô hình diện tích có dấu, tích phân, thể tích trong phạm vi; kiểm nghiệm kết quả. |
| Vectơ và tọa độ không gian | 3D nhẹ; điểm, vectơ, mặt phẳng, đường thẳng, mặt cầu; bài hình và tọa độ. |
| Thống kê mẫu ghép nhóm (độ phân tán) | Tính toán/tái hiện khoảng biến thiên, khoảng tứ phân vị, phương sai, độ lệch chuẩn theo mẫu đã duyệt. |
| Xác suất có điều kiện, quy tắc toàn phần và Bayes | Sơ đồ cây, bảng hai chiều, phân biệt xác suất có điều kiện và đảo điều kiện. |

- **YCCĐ minh họa:** từ dấu đạo hàm xác định sự biến thiên, giải một vấn đề tối ưu đơn giản; vận dụng tích phân tính diện tích; xác định đối tượng trong không gian; lý giải xác suất có điều kiện từ dữ kiện.
- **Lát cắt mở rộng MATH12-01:** khảo sát đồ thị và tối ưu. Lời giải từng bước có code kiểm kết quả; giáo viên duyệt lời giải và rubric. Có ngân hàng luyện tập theo nhiều dạng câu, không sao chép nguyên văn đề thi có bản quyền ngoài quyền cho phép.
- **Kiểm:** miền xác định, tiệm cận, cực trị và điểm biên; phân biệt diện tích và tích phân có dấu; kiểm rounding, mẫu số, xác suất điều kiện không bằng 0, nghiệm suy biến. Bài tự luận có thể có nhiều cách đúng, không chấm chỉ bằng một chuỗi.
- **Chuyên đề:** biến ngẫu nhiên rời rạc và đặc trưng; tối ưu; toán học trong tài chính. Tách nội dung chuyên đề với chuẩn đề chung và xem xét phạm vi thi hiện hành.

**Tích hợp NLS/AI/ATM và minh chứng:** đạo hàm/tối ưu, nguyên hàm–tích phân, Oxyz, xác suất có điều kiện/Bayes và thống kê. Tạo đề luyện có profile và giải thích; học sinh kiểm chứng giao điểm, cực trị và điều kiện. Tách luyện thi khỏi đề chính thức.
**Mã ứng viên từ kế hoạch mới (chưa duyệt từng chỉ báo):** 1.3.NC1a, 6.2.NC1a, 6.3.NC1a; ATM1/7. Tổ chuyên môn tra nguyên văn, mức độ và địa chỉ SGK/YCCĐ trước khi dùng; không tính hoàn thành chỉ vì đã gắn mã.

### 10. Vật lí 12 — PHY12 (70 tiết cốt lõi/năm nếu chọn)

| Mạch/chủ đề | Học liệu và công cụ |
|---|---|
| Vật lí nhiệt | Mô phỏng chuyển thể, nhiệt dung/nhiệt ẩn, đồ thị nhiệt và năng lượng. |
| Khí lí tưởng | Biểu đồ p–V–T, mô hình chuyển động phân tử, biến đổi trạng thái theo giả thiết. |
| Từ trường | Mô hình đường sức, lực từ trên mô hình, cảm ứng điện từ, đồ thị từ thông. |
| Hạt nhân và phóng xạ | Sơ đồ khái niệm, phân rã trên mô phỏng, đồ thị chu kỳ bán rã, nhận thức an toàn. |

- **YCCĐ minh họa:** đọc đường biến đổi trạng thái khí, giải thích mô hình chuyển động nhiệt, phân tích dữ liệu cảm ứng điện từ và đồ thị suy giảm số hạt nhân trên mô phỏng.
- **Lát cắt mở rộng PHY12-01:** khí lí tưởng (phù hợp sản phẩm tập huấn đã mô tả). Mô phỏng kéo p/V/T trong miền hợp lệ, đồ thị và câu hỏi giải thích; xuất HTML offline và worksheet.
- **Kiểm:** đổi nhiệt độ tuyệt đối đúng, đơn vị SI, bất biến giả thiết, đồ thị liên hệ với phương trình; kiểm mô hình phân rã không cho giá trị vô lý. Nội dung phóng xạ chỉ học từ mô phỏng/nguồn khoa học, không thực hành nguồn bức xạ.
- **Chuyên đề:** dòng điện xoay chiều; ứng dụng vật lí chẩn đoán y học ở mức kiến thức; vật lí lượng tử. Không coi mọi chuyên đề đều thuộc phần cốt lõi.

**Tích hợp NLS/AI/ATM và minh chứng:** nhiệt học, khí lí tưởng, từ trường/cảm ứng điện từ, hạt nhân. Mô phỏng động học phân tử, đọc dữ liệu đồ thị có kiểm thử; phân biệt mô phỏng và thực nghiệm, giới hạn an toàn. Thí nghiệm/ứng dụng hạt nhân chỉ giáo dục, không đưa quy trình nguy hiểm.
**Mã ứng viên từ kế hoạch mới (chưa duyệt từng chỉ báo):** 1.3.NC1a, 6.3.NC1a; ATM1/6/7. Tổ chuyên môn tra nguyên văn, mức độ và địa chỉ SGK/YCCĐ trước khi dùng; không tính hoàn thành chỉ vì đã gắn mã.

### 11. Hóa học 12 — CHEM12 (70 tiết cốt lõi/năm nếu chọn)

| Mạch/chủ đề | Học liệu và công cụ |
|---|---|
| Ester và lipid | Mô hình cấu trúc, đối chiếu nhóm chức/tính chất và ứng dụng. |
| Carbohydrate | Sơ đồ loại chất, dữ liệu đặc trưng, bài liên môn Sinh. |
| Hợp chất chứa nitrogen (amine, amino acid, peptide, protein, enzyme trong phạm vi) | Sơ đồ cấu trúc–tính chất, so sánh và vận dụng dữ liệu. |
| Polymer | Mô hình mắt xích, phân loại vật liệu, tình huống tái sử dụng và môi trường. |
| Pin điện và điện phân | Mô phỏng quá trình điện hóa, sơ đồ chiều electron/ion và dữ liệu thế điện cực. |
| Đại cương kim loại; nhóm IA, IIA; kim loại chuyển tiếp dãy thứ nhất và phức chất | Bảng so sánh tính chất, dữ liệu hóa học, mô phỏng màu/cấu trúc theo tài liệu đã duyệt. |

- **YCCĐ minh họa:** phân biệt nhóm chức và tính chất, biểu diễn quan hệ cấu trúc–ứng dụng, giải thích pin điện từ sơ đồ, sử dụng dữ kiện hóa học để lựa chọn vật liệu.
- **Lát cắt mở rộng CHEM12-01:** pin điện hóa trên phần mềm mô phỏng. Sơ đồ không dùng hóa chất thật, bảng dữ liệu điện cực được giáo viên xác minh, 1 phiếu giải thích, 15 câu luyện.
- **Kiểm:** nhận dạng anode/cathode theo loại hệ và quy ước, hướng điện tích, tính nhất quán phương trình và đơn vị, danh pháp và nguồn. Không cung cấp quy trình thực nghiệm nguy hiểm cho HS tự làm.
- **Chuyên đề:** cơ chế phản ứng hữu cơ ở mức chương trình; trải nghiệm thực hành vô cơ được giáo viên quản lý; cơ sở về phức chất.

**Tích hợp NLS/AI/ATM và minh chứng:** ester, lipid, carbohydrate, hợp chất chứa N, polymer, điện hóa, kim loại và phối trí. Câu hỏi phân biệt hình ảnh AI sai khoa học; kiểm phương trình, điều kiện, dấu điện cực. Không đưa hướng dẫn thí nghiệm nguy hiểm.
**Mã ứng viên từ kế hoạch mới (chưa duyệt từng chỉ báo):** 1.2.NC1a, 6.3.NC1a; ATM1/7. Tổ chuyên môn tra nguyên văn, mức độ và địa chỉ SGK/YCCĐ trước khi dùng; không tính hoàn thành chỉ vì đã gắn mã.

### 12. Sinh học 12 — BIO12 (70 tiết cốt lõi/năm nếu chọn)

| Mạch/chủ đề | Học liệu và công cụ |
|---|---|
| Di truyền học | Sơ đồ DNA–gene–biểu hiện gene, nhiễm sắc thể, quy luật di truyền, biến dị, di truyền quần thể và ứng dụng trong giới hạn chương trình. |
| Tiến hóa | Cây phát sinh, bằng chứng tiến hóa, chọn lọc tự nhiên, hình thành loài, thuyết tiến hóa hiện đại. |
| Sinh thái và môi trường | Nhân tố sinh thái, quần thể, quần xã, hệ sinh thái, sinh quyển; bảo tồn/phục hồi và phát triển bền vững. |

- **YCCĐ minh họa:** phân tích kết quả phép lai từ dữ kiện, giải thích cơ sở di truyền với giả thiết, phân biệt bằng chứng và diễn giải tiến hóa, phân tích mô hình biến đổi quần thể và mạng lưới sinh thái.
- **Lát cắt mở rộng BIO12-01:** mô phỏng di truyền Mendel và xác suất kiểu hình từ dữ kiện giả. Bảng ô lai, đồ thị tần số kỳ vọng, bài giải thích khác biệt giữa xác suất lý thuyết và mẫu quan sát; không suy diễn đặc điểm thật của học sinh hay gia đình.
- **Kiểm:** giả thiết gen/alen và mô hình xác suất minh bạch, không áp dụng đơn gen cho tính trạng phức tạp tùy tiện; nguồn khoa học cho claim; kiểm nghiệm mô hình sinh thái không vượt giả định; không xây chức năng dự báo bệnh hoặc nguy cơ gen cá nhân.
- **Chuyên đề:** sinh học phân tử; kiểm soát sinh học; sinh thái nhân văn.

**Nghiệm thu riêng lớp 12:** ngân hàng ôn luyện theo YCCĐ, hỗ trợ đề minh họa và dạng câu theo quy chế hiện hành; tuyệt đối khác luồng đề kiểm tra cuối kỳ chung do Sở cung cấp với các môn đã chọn. Không đoán đề, không dự báo điểm tốt nghiệp như quyết định chính thức. Mọi chế độ thi phải quản lý phạm vi, quyền đề–đáp án, phiên bản, giám sát và xử lý sự cố.

**Tích hợp NLS/AI/ATM và minh chứng:** di truyền, tiến hóa, sinh thái; phân tích sơ đồ/phả hệ giả và đạo đức dữ liệu di truyền. Câu hỏi suy luận có lời giải và kiểm xác suất. Không thu dữ liệu sức khỏe/phả hệ cá nhân học sinh.
**Mã ứng viên từ kế hoạch mới (chưa duyệt từng chỉ báo):** 1.3.NC1a, 4.2.NC1a, 6.3.NC1a; ATM3/7. Tổ chuyên môn tra nguyên văn, mức độ và địa chỉ SGK/YCCĐ trước khi dùng; không tính hoàn thành chỉ vì đã gắn mã.


## VII. Danh mục mở rộng ngoài 12 gói
Tin học: 10 kỹ năng tài nguyên Internet/ứng xử/lập trình Python bằng dữ liệu giả; 11 dữ liệu quan hệ và quyền riêng tư; 12 HTML, dữ liệu/AI theo định hướng phù hợp. Có sandbox thực hành, không yêu cầu tài khoản người học trên dịch vụ ngoài. Cần tách CS/ICT theo chương trình và sách.
Công nghệ: 10 thiết kế–công nghệ hoặc trồng trọt; 11 cơ khí hoặc chăn nuôi; 12 điện–điện tử hoặc lâm nghiệp–thủy sản theo định hướng được chọn. Mẫu quy trình, sơ đồ và STEM an toàn; không mặc định mọi HS học cả hai.
Ngữ văn: 10 đọc hiểu, lập luận, báo cáo; 11 nghị luận, đọc hiểu thể loại và viết theo quá trình; 12 tổng ôn, viết bài theo rubric. Nguồn ngữ liệu được phép, lưu phiên bản; AI không quyết định điểm và công cụ phát hiện AI không là bằng chứng kết luận gian lận.
Lịch sử: 10 văn minh/cách mạng công nghiệp; 11 Đông Nam Á/cải cách và chủ đề phù hợp chương trình; 12 các mạch lịch sử Việt Nam hiện đại. Timeline, tư liệu gốc, kiểm chứng mốc, chú thích bối cảnh; rà TT17/2025 trước khi hoàn thiện.
Địa lí: 10 bản đồ, tự nhiên/dân cư; 11 kinh tế–xã hội thế giới; 12 Việt Nam, vùng và chuyển dịch cơ cấu. Dùng dữ liệu chính thống có năm/nguồn; không thu vị trí cá nhân. Rà bản đồ/địa giới và CT sửa đổi năm 2025.
GDKT&PL: 10 kinh tế/pháp luật; 11 quyền và nghĩa vụ công dân; 12 kinh doanh, kinh tế và pháp luật phù hợp CT. Ví dụ giả lập lừa đảo, bảo vệ quyền; mọi văn bản luật phải có ngày hiệu lực, không biến chatbot thành tư vấn pháp lý.
Ngoại ngữ: 10 từ vựng/chủ đề và phản biện bản dịch, 11 nghe/nói/đọc/viết, 12 đọc hiểu, hướng nghiệp, tranh luận. Blueprint theo ngoại ngữ thực học và SGK đã chọn, có audio tải trước, transcript và quyền. Đề 40 câu/50 phút chỉ dùng cho profile luyện thi tương ứng, không áp mọi bài.
HĐTN-HN: 10 kỹ năng tự điều chỉnh, cân bằng số; 11 dự án tập thể và nghề nghiệp; 12 lựa chọn nghề dựa trên dữ liệu tuyển sinh chính thống. Rubric/formative và kết quả Đạt/Chưa đạt nếu áp dụng. Không công khai nhật ký cá nhân.
GDQP-AN: 10–12 tình huống công dân số, kiểm chứng thông tin, ứng xử an toàn phù hợp nội dung phê duyệt. Phương thức đánh giá riêng, không thay điểm chính thức bằng rubric HĐTN. Ngoài ra đầy đủ catalog cần bổ sung Giáo dục thể chất, Nội dung giáo dục địa phương, Âm nhạc/Mĩ thuật và các lựa chọn khác theo chương trình thực tế; chỉ triển khai khi có người phụ trách chuyên môn, phương án quyền và YCCĐ đã duyệt.
Không đặt mốc "toàn bộ môn" nếu chưa có catalog bắt buộc/lựa chọn, chuyên gia, SGK, điều kiện pháp lý và nguồn lực. Mỗi môn mới tạo pack theo cùng schema và backlog; không xây web độc lập. Giáo dục thể chất, Nội dung giáo dục địa phương, Âm nhạc/Mĩ thuật (theo điều kiện lựa chọn) cần kế hoạch riêng.

## VIII. Kiến trúc, dữ liệu, workflow và an toàn
### 8.1. Kiến trúc và ranh giới repo
Dùng **1 nền tảng + 12 gói nội dung**, không làm 12 website độc lập. AI4Edu hiện có [ma trận K–12](https://github.com/fossbk-spec/AI4Edu/blob/deb05415a18f275d750c7e52f62db767a8c41c92/ai4edu/config/curriculum_matrix.yaml), [PromptEngine](https://github.com/fossbk-spec/AI4Edu/blob/deb05415a18f275d750c7e52f62db767a8c41c92/ai4edu/core/prompt_engine.py) và cổng LLM đa nhà cung cấp. Đó là tài sản tái sử dụng; chưa phải lõi LMS THPT. Demo Streamlit hiện thiên về tiểu học, nên giữ riêng, không dùng nguyên CV2345/TT27 cho THPT.

Đề nghị:
- AI4Edu: tài liệu kiến trúc, schema công khai không chứa dữ liệu thực, SDK/prompt registry và tiêu chuẩn curriculum.
- Một repo triển khai riêng tư (tên tạm AI4Edu-THPT, chỉ tạo sau khi chủ nhiệm chốt), private database, object storage riêng, không đưa nội dung nội bộ lớp bồi dưỡng, đề chưa công bố hoặc PII lên GitHub public.
- Lõi ứng dụng: Next.js/TypeScript PWA + PostgreSQL (dev có thể dùng DB local tương thích; chọn một provider DB trước triển khai), modular monolith. Tránh tách thêm FastAPI/microservices chỉ để gọi LLM. Hợp thức hóa giao diện API/schema dùng chung từ AI4Edu; không sao chép toàn bộ codebase tiểu học khác hay dùng dữ liệu tiểu học.
- Frontend điện thoại/máy tính, văn bản tiếng Việt, KaTeX/MathML (Toán), đồ thị SVG/Canvas nhẹ (Lý/Hóa/Sinh), có alternative text, hướng bàn phím, bản in đen trắng dễ đọc.
- LLM gọi phía server, khóa riêng theo tổ chức/phiên (không ghi key vào os.environ chung như demo), hạn mức, kiểm prompt/output, timeout, báo model thực trả lời và log đã giảm PII. Không gọi LLM khi học sinh làm đề chính thức.
- MVP tìm kiếm bằng metadata/keyword và nguồn đã duyệt; sau pilot mới bổ sung RAG. Trích dẫn phải dẫn được tới đúng nguồn, phiên bản và đoạn; không hứa hết hallucination.
### 8.2. Mô-đun và phân quyền
| Mô-đun | Giai đoạn | Chức năng |
|---|---|---|
| Curriculum Registry | P0 | Phiên bản TT, môn/khối, YCCĐ, chủ đề cốt lõi/chuyên đề, mapping từng bộ sách, kế hoạch năm học. |
| Kho học liệu | P0 | Import file/metadata, dedup, phân quyền, quyền tác giả, source, phiên bản và review. |
| Ngân hàng câu hỏi | P0 | QID ổn định, nhiều kiểu câu, đáp án/rubric riêng, tagging YCCĐ, kiểm toán và trạng thái duyệt. |
| Studio | P0 | Từ kho sinh web/HTML offline, phiếu Word/PDF, Excel mẫu; chọn chủ đề/độ khó. Giáo viên preview và sửa. |
| Identity, RBAC, audit | P0 | Giáo viên/tổ/nhà trường/học sinh giả; mỗi quyền kiểm ở server; audit logs, anti-cross-school, backup/rollback. |
| LLM assistant | P1 | Tạo nháp KHBD, câu hỏi, gợi ý; kiểm cấu trúc/nguồn, phản biện, teacher approval; tắt được. |
| Ma trận ngân hàng/đánh giá | P1 | M1–M3 cùng revision, kiểm coverage, tổng điểm, đề bình hành, import đề được phép; demo luyện tập trước. |
| Lớp học và giao bài | P1 | QR/link, bài tập, attempt/sync idempotent, giáo viên phản hồi và thống kê có phạm vi. |
| Thí nghiệm và mô phỏng | P1 | Bộ renderer dùng chung; mô hình riêng theo môn, nguồn/giả thiết, data giả/được cấp quyền, review an toàn. |
| Báo cáo, cộng đồng, tích hợp | P2 | Dashboard theo năng lực, mentor, RAG, Form/Quizizz/Kahoot/Azota/LMS; mỗi tích hợp có API/quyền được duyệt. |
| Kiểm tra chính thức/học bạ | P3 có điều kiện | Chỉ làm sau cổng an toàn, nghiệm thu hạ tầng, xác thực, xử lý sự cố, hướng dẫn Sở/trường. |

**Vai trò:** Giáo viên soạn/chọn bài và duyệt kết quả môn mình; reviewer độc lập trả nhận xét hoặc yêu cầu sửa; tổ trưởng duyệt học liệu chia sẻ và ma trận; nhà trường quản lý tài khoản/chính sách và đối soát đánh giá; HS chỉ nhận học liệu/bài/điểm đã được phép; admin kỹ thuật quản trị hạ tầng không mặc định được đọc đáp án, ghi chú nhạy cảm. Phân quyền theo school_id, subject_id, grade/class và artifact status. Không cấp quyền rộng chỉ để tiện pilot.
### 8.3. Mô hình dữ liệu chung
- CurriculumVersion(id, source_document, published_at, effective_from, effective_to, hash, status).
- Subject, Grade, Topic, LearningOutcome, Competency: mã nội bộ, môn/khối, core/specialized, văn bản/trang, prerequisite, YCCĐ diễn giải/có căn cứ, reviewer.
- TextbookMapping: publisher/series/edition/year, book volume, chapter/lesson/page, outcome_ids, source/license, reviewer. Không dùng số bài làm ID toàn hệ thống; một YCCĐ có thể nhiều ánh xạ.
- School, AcademicYear, Class, CourseOffering, Enrollment, EnrollmentStatus; subject selection riêng từng HS.
- Resource/ResourceRevision: ID, version, author, scope, source/rights, content_ref, hash, outcome_ids, review_status.
- AssessmentItem/ItemRevision: type, stem, choices, outcome_ids, competency, nhận thức, expected time, scoring_policy_version, teacher reviewer. **AnswerKey** ở bảng/kho/endpoint riêng; rubric và lời giải không gửi trước thời điểm release.
- Blueprint/BlueprintRevision: kỳ/loại kiểm tra, chủ đề/outcome × mức nhận thức × kiểu câu × số câu × điểm; source policy version, approved_by/time.
- ExamForm/ExamFormRevision: item IDs/revisions, anchors, ordering, seed, scoring rule, total, key_ref, authority (GV/tổ/trường/Sở), approved hash and effective time.
- LessonPlan/Activity, LearningPackage/ExportManifest: revision nguồn, renderer version, format, public allowlist, hash, generated_at, approved_at. Không để mỗi file Form/web tự sửa câu hỏi riêng.
- Assignment, Attempt, Response, Result, SyncEvent, ReviewDecision, AuditEvent, Incident; client event UUID cho đồng bộ không trùng, version snapshot, trạng thái draft/final, người duyệt và log thay đổi; có chế độ thu hồi xuất bản.
- LLMRun: provider/model thực, prompt template revision, source IDs, input đã giảm định danh, output validation status, elapsed/cost band; không lưu key, bí mật, dữ liệu HS không được phép.

Ví dụ record đề xuất (không phải mã YCCĐ chính thức):
    id: PHY10.KIN.MOTION_GRAPH.01
    curriculum_version: CT2018-2026
    subject: physics
    grade: 10
    track: core
    outcome_summary: Đọc đồ thị chuyển động và xác định đại lượng phù hợp.
    source_reference: TT32/2018, phụ lục Vật lí, mục V, lớp 10
    source_page: chờ giáo viên xác nhận trang nhánh nguồn gốc
    status: DRAFT
    approved_by: null

Điều kiện chuyển VERIFIED/APPROVED: source reference chính xác đến dòng/trang; người soạn và người phản biện khác nhau; ngày, version, mức nhận thức và thiết bị được kiểm; không dùng nội dung nhạy cảm hoặc không rõ bản quyền. Mã phải được dữ liệu hóa để thay phiên bản CT mà không sửa ứng dụng.
**Các thực thể bổ sung cho NLS/AI/ATM, đào tạo GV và minh chứng:**
CompetencyFramework/Indicator: framework_code (NLS, AI, ATM), issuer, source_revision, grade_band, loại bắt buộc/khuyến khích/nội bộ, nguyên văn/diễn giải, verified_status. IntegrationMapping: outcome_id + indicator_id + activity_id + rationale + rubric_id, teacher reviewer, evidence criteria. Không sao chép mã chưa xác nhận thành “đạt”.
DigitalAIModule: 12 tiết cốt lõi theo lớp/năm và các chuyên đề mở rộng; lesson allocations có thời lượng, trạng thái reviewer, offline alternative; không đếm trùng tiết lồng ghép.
TeacherCompetencyProfile: tự đánh giá nhóm A/B/C (nội bộ), evidence theo TT18, mentor, buổi hỗ trợ và trạng thái; không công khai xếp hạng giáo viên. PortfolioEvidence: mã người học giả danh khi cần, tách khóa định danh, quyền GV/trường, thời hạn lưu, export đã loại thông tin định danh; chỉ dùng dữ liệu giả ở MVP.
### 8.4. Workflow biên soạn, phản biện và phát hành
1. **G0 Scope:** GV chọn môn/lớp/CT version, chủ đề, YCCĐ, bộ sách tùy chọn, đối tượng, mục đích (luyện tập/kiểm tra).
2. **G1 Evidence:** tìm học liệu được phép, ghi nguồn/giấy phép, xác định mục tiêu, ma trận & đặc tả M1. Không nạp trùng.
3. **G2 Draft:** Studio/AI tạo KHBD M4, câu hỏi, rubric/đáp án M3 và đề M2 từ item revisions. Câu hỏi Toán/Lý/Hóa định lượng có kiểm đáp án bằng code hoặc bảng dữ liệu đã xác minh; Sinh định tính đọc nguồn chứng cứ và rubric.
4. **G3 Validate:** kiểm kiểu dữ liệu, ma trận, phạm vi, trùng câu, điều kiện, đáp án đúng/sai, tổng điểm, hiển thị công thức, nguồn và quyền; reject hoặc mark INCONCLUSIVE, không tự pass.
5. **G4 Review:** giáo viên chuyên môn độc lập đọc đề và giải lại, đánh dấu từng lỗi/đề nghị sửa, tổ trưởng duyệt phần dùng chung. G5 do người có thẩm quyền quyết. Tách QA kỹ thuật khỏi chuyên môn.
6. **Release:** chốt content hash, xuất định dạng từ cùng manifest; trước giao bài đối chiếu file Word/PDF/Excel/HTML từng câu với source. Giáo viên kiểm preview. Sau cập nhật phiên bản, bài đã giao giữ revision cũ; rollback/thu hồi có nhật ký.

Cơ chế này có thể tham chiếu AI4W (gate/governance) và HDBS (biên soạn/review) ở mức governance, không áp textbook profile hoặc CKP catalog y sinh theo máy móc cho giáo dục phổ thông.
### 8.5. Offline, quyền dữ liệu, đánh giá và các adapter
- **Luyện tập:** PWA service worker lưu app shell, gói bài đã duyệt, hình nhẹ và manifest; IndexedDB queue attempt UUID, reconnect sync idempotent, hiển thị pending/synced/error, retry có giới hạn. Không lưu khóa/PII vào cache public. Bản HTML tĩnh có thể cung cấp lời giải đã được GV cho phép vì đây là học liệu tự học, không phải đề thi bảo mật.
- **Thi chính thức (ngoài MVP):** đề và đáp án chưa công bố giữ máy chủ có phân quyền, không nhúng trong JS/HTML/download/cache. Cần giám sát, định danh, truyền tải an toàn, hash, thời gian server, audit và đối soát người nộp; phương án dự phòng giấy theo TT89 và quy chế. Không tuyên bố “offline thi bảo mật tuyệt đối” nếu khóa đáp án đã tải về. Sự cố mạng không tự cho 0 điểm; có hồ sơ sự cố và quy chế kiểm tra lại.
- **M1 ma trận:** cấu hình theo CV/TT và Sở/trường, mức độ và loại câu (nhiều lựa chọn, đúng/sai, trả lời ngắn, tự luận, thực hành rubric); quy tắc chấm phiên bản hóa. Kiểm tổng số câu/điểm/thời gian và coverage; không áp chung một tỷ lệ mọi môn. Chấm trắc nghiệm quyết định có kiểm thử; AI tự luận chỉ đề xuất và nêu bằng chứng rubric; giáo viên chốt điểm.
- **Phân tích:** tỷ lệ hoàn thành/câu đúng/mức đạt YCCĐ, nêu mẫu số và dữ liệu thiếu; độ khó p = số đúng/số trả lời hợp lệ, độ phân biệt chỉ khi đủ mẫu và cảnh báo bất định. Không dùng xếp hạng công khai hay AI để kết luận năng lực của cá nhân từ vài câu. Không lưu xếp hạng như kết quả học bạ.
Một codebase Next.js/TS/PWA, registry nội dung và adapter tích hợp; BFF/API server và CSDL dự kiến PostgreSQL. Lõi phân quyền/tenant, metadata, review, export, audit và backup. LLM gateway dùng khóa phía server/per tenant, hạn mức, model registry, ghi phiên bản, filter dữ liệu nhạy cảm; RAG chỉ sau khi kiểm nguồn và giấy phép. GeoGebra, video, Google Forms/Sheets, NotebookLM, Gemini, Classroom là adapter tùy chọn; có bản hoạt động không cần các dịch vụ này. Không yêu cầu HS tạo tài khoản cá nhân.
Mã lớp/nhóm hoặc tên file có thể tái nhận dạng khi ghép với thông tin khác (ví dụ Lop11A_Nhom1_...). Phân biệt ẩn danh không thể tái nhận dạng hợp lý với giả danh có khóa liên kết. Không mặc nhiên coi 100% hồ sơ là ẩn danh. Không thu CCCD/SĐT hoặc sức khỏe/di truyền/định vị khi không cần; ngoại bộ chỉ nhận dữ liệu tổng hợp phù hợp. Học liệu/quiz offline được duyệt, có kiểm toàn vẹn, cache versioned, lưu lần làm idempotent; đề chính thức xử lý riêng.
### 8.6. Chuyển đổi sản phẩm tập huấn
Inventory theo hash, loại M1/M2/M3/M4, tác giả/nguồn/giấy phép, định dạng, grade/subject/outcome, chỉ báo, reviewer, trạng thái duplicate/blocked/needs-revision/approved. 206 lượt file chỉ để tính khối lượng sơ bộ; chọn 2 gói mẫu, làm sạch và kiểm độc lập. M1–M4 cùng revision, không nhập nội dung/đề hoặc PII khi chưa có quyền. RAG chỉ sử dụng nguồn đã duyệt.
## IX. Roadmap, Agile, quản trị và nguồn lực
| Mốc | Nội dung | Kết quả bàn giao đề xuất |
|---|---|---|
| Tuần 1–2 | Chốt schema/CT version, NLS/AI/ATM registry và kế hoạch 12 tiết AI; inventory file 3 buổi; chọn 2 GV phản biện/môn; chuẩn ID và quyền; stub 12 gói, pilot offline | 12 curriculum skeleton, mapping source và checklist; 2 chủ đề slice, ít nhất 2 KHBD/30 câu nháp được duyệt, 2 mô phỏng nhẹ, bản in. |
| Tuần 3–4 | MVP kho + ngân hàng + Studio + phân quyền demo; test schema/validation/exports/offline | 2 gói PHY10-01/CHEM10-01 chạy end-to-end, không PII, 5–10 GV thử trong môi trường giả. |
| Tháng 2–3 | Mở rộng Lý/Hóa các lớp 10–12, PDCA theo tổ, bổ sung Toán/Sinh đại diện; import sản phẩm đã duyệt, chạy teacher pilot | 6 gói Lý/Hóa có ít nhất 1 bài hoàn chỉnh mỗi tổ hợp; 4 gói Toán/Sinh đại diện tiếp theo, 12 skeleton; mục tiêu 20 GV xác nhận tham gia. |
| Tháng 4–5 | Đủ 12 gói với ít nhất 1 bài mẫu/chủ đề ưu tiên, trợ lý LLM có nhãn, workflow M1–M4 và chỉ báo NLS/AI/ATM đã duyệt; mở rộng chuyên đề theo nhu cầu | Mỗi gói ít nhất 2 bài mẫu, 30 câu đã review (360 câu toàn hệ), 1 activity/mô phỏng hợp môn; đo thời gian soạn, không mặc định đạt 50%. |
| Tháng 6–7 | Ma trận và đánh giá chung; đánh giá thử nghiệm có giám sát theo thẩm quyền | 12 ma trận mẫu/đề luyện, tối đa 5 đợt thử nội bộ giả lập có thống kê, đối soát phiên bản/điểm. Không thi chính thức trước đủ điều kiện. |
| Tháng 8–9 | Hoàn thiện 12 gói theo toàn mạch YCCĐ cốt lõi; chuyên đề lựa chọn riêng; kiểm độ phủ; xem xét Tin học/Công nghệ và thử trường thứ hai nếu được phép, chỉ sau duyệt phạm vi | Coverage report từng YCCĐ, chưa thấy nội dung nào thì flag, không tự tuyên bố hoàn tất; 100% item công bố có approval/source. |
| Tháng 10 | Mentor, thư viện mẫu, góp ý từ GV | Nhóm mentor theo môn; liệu trình onboarding 15–30 phút; không ép GV yếu học LLM nâng cao ngay. |
| Tháng 11–12 | Hardening, benchmark, backup/restore, review pháp lý và nhân rộng | UAT, security report, dữ liệu giả/authorized thực nghiệm, kế hoạch năm 2. Chỉ mở rộng thực khi đủ thẩm quyền. |

Mốc số lượng là đề xuất để quản lý công việc, không là chứng nhận chương trình đã hoàn tất. 20 GV không nhất thiết 67 GV ban đầu; không liên hệ/dùng tên khi chưa được phép. Khi 1–2 dev không đảm bảo ngân sách, ưu tiên 2 slices và schema, không chạy 12 tính năng song song; 4 nhóm GV có thể chuẩn bị nội dung theo cùng template và đưa vào hàng chờ kiểm duyệt.

**Chia việc Agile:**
- EPIC-01: schema CT/subject/grade/outcome/mapping + role; EPIC-02: kho/dedup/rights; EPIC-03: item/key/rubric/blueprint; EPIC-04: render/export offline; EPIC-05: teacher workflow and review; EPIC-06: LLM limited; EPIC-07: assignment/sync/analytics; EPIC-08: compliance/CI and test.
- Mỗi feature có user story, dữ liệu vào/ra, API/schema, phạm vi, tiêu chí nghiệm thu, ca âm, version/rollback. Mỗi PR một mục tiêu: brief → review độc lập → triển khai → verify → chủ nhiệm duyệt merge. 
- Phân người: chủ nhiệm sản phẩm chọn scope/ưu tiên; GV nòng cốt 4 môn xác nhận YCCĐ và bộ sách, reviewer khác người soạn; 1–2 dev làm lõi; QA/security kiểm quyền/dữ liệu và test; quản trị trường duyệt điều kiện sử dụng thật. Giữ nhật ký decisions/backlog, không sửa nội dung/điểm đã duyệt lặng lẽ.
### 9.1. PDCA 4 tuần và cặp đôi số
PDCA 4 tuần: tuần 1 Plan (chọn 3–5 địa chỉ như mục tiêu, không bắt buộc pháp lý; baseline và GV mentor). Tuần 2 Do (mỗi GV thử ít nhất một hoạt động nếu đủ điều kiện; nộp bản đã duyệt, có offline). Tuần 3 Check (dự giờ, kiểm YCCĐ, sản phẩm, rubric, test sự cố; không thu dữ liệu thật nếu chưa phép). Tuần 4 Act (fix, revision, report 1 trang, owner quyết định mở tiếp). PDCA theo từng tổ song song, không đồng nghĩa triển khai đồng loạt.
Theo nhóm A/B/C khảo sát, hướng dẫn theo nhiệm vụ nhỏ: GV cơ bản chọn mẫu→sửa→xuất; thành thạo cấu hình ma trận/chỉ báo; nâng cao làm mentor và xây pack. Kết quả TT18 phải dựa minh chứng, không xếp hạng GV tự động.
### 9.2. Sprint đầu tiên (đề nghị)
| Sprint/PR | Công việc | Điều kiện nghiệm thu |
|---|---|---|
| S0 – PR01 | BRIEF, registry CT/YCCĐ, school/role, policy version/rights | 12 skeletons; reject mismatch grade/subject/core; báo cáo mapping còn thiếu |
| S1 – PR02 | Repository content, import inventory, review state | Dữ liệu giả, hash dedup, quyền; review độc lập, audit trail |
| S1 – PR03 | Item/blueprint/rubric/answer key, score profiles | 0–4 ý đúng; tổng điểm/dạng câu; invalid/missing answer fail |
| S2 – PR04 | PHY10-01 renderer và export, CHEM10-01 validator | Hai slice, 30 câu, HTML offline/worksheet/Excel đồng bộ, không gửi secret |
| S2 – PR05 | RBAC, kiểm offline/sync, accessibility, báo cáo verification | Fake tenant/role negative, fresh offline, retry không trùng, backup/restore |
| Sau pilot | LLM nháp, tiếp 10 gói, PDCA, adapter ngoài | Chủ nhiệm GO từng PR; không deploy thật khi chưa duyệt |
Nguồn lực 1–2 dev + 4 đầu mối bộ môn/2 người soạn–review mỗi pack, QA/safety và chủ nhiệm. Ước tính scope theo pack, không xử lý 12 pack một lúc; kinh phí hosting, LLM, thiết bị và đào tạo cần đo theo pilot. Theo dõi QĐ4725 về đánh giá chuyển đổi số cơ sở giáo dục theo [hướng dẫn Bộ](https://moet.gov.vn/content/vanban/Lists/VBDH/Attachments/3697/huong-dan-nv-cntt-tk-nam-hoc-2024-2025-final.pdf), không tự chứng nhận đạt mức 3.
## X. Kiểm thử, Definition of Done, KPI và các quyết định chờ chốt
| Tiêu chí | Bằng chứng |
|---|---|
| 12 gói đúng CT | Manifest đủ 3×4, core/specialized riêng, không mã môn/lớp sai. Coverage trên danh sách YCCĐ đã xác minh, từng gói link trang nguồn chính thức. |
| Câu hỏi đúng | 100% câu công bố có đáp án/rubric được hai người kiểm phù hợp và trace tới item revision; câu tính có unit test, ca biên, không trùng đáp án, check công thức/unit; câu tự luận có rubric, không ép tự động. |
| Bản xuất khớp | 1 bộ nguồn xuất HTML, PDF/Word, Excel; số lượng, ký hiệu, đáp án/điểm thang, ID/revision khớp; test mở thật và đối soát. |
| Offline | Test máy yếu và ngắt mạng giữa bài; mở gói đã tải, lưu pending, reconnect không nhân đôi lần nộp, print được, hiển thị lỗi rõ. |
| An toàn | 0 sự cố định danh/đáp án trong bộ test; tenant isolation, cross-class access, cache/logout, role bypass, injection, prompt injection, quota key, log không chứa secret. Không lấy 0 lỗi trong test làm bảo đảm tuyệt đối. |
| LLM | Structured schema + kiểm nguồn; nếu thiếu nguồn thì abstain/flag, có model thực hiện, hạn mức, không gửi dữ liệu cá nhân; giáo viên duyệt lại.|
| Trải nghiệm | GV cơ bản hoàn thành tạo 1 gói học liệu theo 3 bước trong buổi thử; đo median thời gian/trước-sau, tỉ lệ hoàn thành và phản hồi. Trang app chạy điện thoại, bàn phím, zoom và tương phản; có nội dung thay thế ảnh/đồ thị. |
| Khảo thí | M1–M2–M3 cùng revision; 100% tổng điểm và mapping khớp trong test; đề chưa công bố không được tải; sự cố được ghi nhận và không tự gây mất điểm; quy trình chính thức riêng. |
| Vận hành | CI lint/schema/unit/integration/E2E (fake data), backup và restore thử, version/release manifest, rollback, reviewer và quyền merge. |

Bộ test tối thiểu: 12 validation fixtures (mỗi môn/khối), 4 sai môn/lớp/chuyên đề, 4 validator đặc thù, 8 role/tenant/answer access, 5 offline/sync, 4 export consistency, 8 LLM malformed/prompt/PII, 4 accessibility; tăng theo PR. Kiểm từng ca trên exact SHA với PASS/FAIL/SKIP/NOT_RUN/BLOCKED, không đếm mô tả test thành test đã chạy.
### 10.1. Ca nghiệm thu chi tiết bổ sung
PHY10-01: bảng t(s)=0,1,2,3,4 và v(m/s)=2,1,0,−1,−2. Vẽ đồ thị có nhãn, slope −1 m/s², đổi chiều tại 2 s, độ dịch chuyển 0 m (diện tích có dấu +2 và −2), quãng đường 4 m. Không nhầm tổng đại số với quãng đường. Một revision xuất HTML mở khi tắt mạng và phiếu in tương đương, đáp án tách riêng; không cần đăng nhập hoặc request bên ngoài.
CHEM10-01: câu mẫu cấu tạo nguyên tử/bảng tuần hoàn/liên kết theo chủ đề GV chốt, validator kiểm số proton/electron/điện tích và đáp án, mô hình/flashcard + phiếu offline; phản biện độc lập giải tất cả câu trước duyệt.
Curriculum regression: reject PHY11 magnetic field và MATH11 conditional probability nếu không có cross-context enrichment approved; lớp/SGK/YCCĐ lệch, core/elective lẫn, chỉ báo chưa xác minh, count 12 tiết AI trùng must-fail. Kiểm 0–4 ý đúng theo profile và điểm cộng tối đa =10; không tự gắn template tốt nghiệp vào kiểm tra định kỳ. Kiểm diễn giải NC1/Rubric theo minh chứng, không chỉ số thẻ.
Security/ops: token không gửi frontend; xác thực/phân quyền/same tenant, không truy cập đáp án khi chưa mở; test máy yếu, fresh offline, mất mạng giữa bài, không nhân đôi khi reconnect, browser logout/cache, export consistency, backup/restore. Accessibility bàn phím, tương phản và dữ liệu thay thế; test giả, không dùng học sinh thật.
KPI: số tài nguyên unique qua review/nguồn/quyền và version, tỷ lệ pass test, lỗi sau duyệt, phần trăm hoàn thành hoạt động GV; median thời gian soạn cùng loại bài trước/sau và cỡ mẫu, số lần offline thành công. Đo tách GV nhóm A/B/C, không lấy số file/kết quả model làm số học liệu đã đạt.
### 10.2. Quyết định chủ nhiệm cần xác nhận
Phương án trên dùng **YCCĐ của Bộ làm chuẩn trung lập**, vì chưa có căn cứ về bộ SGK và kế hoạch giáo dục cụ thể của các trường tham gia. Khi ánh xạ **đến từng bài, trang, tiết học**, cần xác nhận bộ sách/ấn bản áp dụng theo từng môn–lớp (KNTT, Cánh Diều, Chân trời sáng tạo hoặc bộ được phê duyệt khác), lịch học kỳ và chuyên đề nào trường thực hiện; không tự đoán.

Đề nghị khi chốt triển khai:
1. Dùng bộ sách nào làm bản mapping pilot, hay làm đủ các bộ từ đầu? Em khuyến nghị pilot bộ thực tế được GV chọn và schema hỗ trợ nhiều bộ.
2. Hai tổ/khối pilot đầu tiên là Vật lí 10 và Hóa học 10 hay theo chủ đề đang dạy của GV lớp tập huấn? Có thể đổi theo dữ liệu thực.
3. Chủ nhiệm có đồng ý codebase THPT riêng tư, AI4Edu giữ chuẩn và tài liệu dùng chung, không sửa bản tiểu học không? Chưa tạo repo hay deploy.
4. Chỉ teacher-demo với dữ liệu giả trước; nhà trường thống nhất quyền dữ liệu và điều kiện thử thật, hạ tầng/thời gian xử lý sự cố, chính sách Sở trước khi mở thi. 

**Nơi tham khảo cho dữ liệu 12 gói:** TT32/2018, phụ lục môn Toán phần V (trang in của từng phụ lục: lớp 10 bắt đầu sau trang 78, lớp 11 trang 89, lớp 12 trang 105); phụ lục Vật lí phần V bảng mạch, trang 7–9; Hóa học phần V, trang 7–10; Sinh học phần V, trang 7–12. Xem [bản PDF nguyên văn các phụ lục](https://api-v5.hanoisoft.com.vn/storage/bactuliem/tieuhocdongngacb/ckfinder/userfiles/files/thong-tu-32-2018-tt-bgddt-ban-hanh-chuong-trinh-giao-duc-pho-thong-moi%20%281%29.pdf). Khi sinh curriculum registry thực thi cần lưu đủ URL, trang, version, text/summary chuẩn và hash, giáo viên bộ môn kiểm từng YCCĐ. Không tuyên bố mọi YCCĐ đã được nhập/duyệt trong bản phương án này.


Thêm quyết định: phiên bản chính xác phụ lục NLS/AI/ATM, mẫu 4C và Master Prompt, giáo viên phụ trách mỗi môn, điều kiện thiết bị và 12 tiết AI. Nếu mở thêm môn, lập epic/curriculum pack riêng với reviewer, ngân sách và lịch. Không ép GV/học sinh sử dụng dịch vụ ngoài. Không đưa giáo viên, trường hoặc HS vào tài khoản/nhóm thật trước khi có quyền.
Kết luận: một hệ thống, 12 gói ưu tiên, 2 lát cắt MVP; NLS–AI–ATM tích hợp theo YCCĐ và minh chứng, có kế hoạch AI cốt lõi riêng; kho có nguồn, version, quyền và review; phương án offline luôn có. Phát hành theo gate/PR độc lập, chấp nhận bằng evidence. Chưa tạo repo, triển khai hoặc thu dữ liệu thật.


## Phụ lục A. Handoff phản biện độc lập cho Claude Code

**Trạng thái:** DRAFT — chưa nghiệm thu, chưa có phê duyệt kiến trúc, chưa tạo/chạy/deploy sản phẩm THPT. Bản công khai giữ nội dung chuyên môn và số liệu tổng hợp, không chứa URL tài liệu làm việc riêng tư, dữ liệu định danh, câu hỏi/đáp án khảo thí chưa công bố hoặc bí mật. Chủ nhiệm có thể cung cấp riêng bản Google Docs và hai tài liệu gốc cho reviewer nếu cần kiểm nguồn nội bộ.

### A1. Phạm vi review
Review độc lập toàn bộ đề án v2.0 trong chính file này; chỉ đọc, không thay đổi mã, không merge/approve thay chủ nhiệm, không chạy deploy hoặc tạo tài nguyên bên ngoài. Đọc CLAUDE.md của repo, xác định SHA base/head, tài liệu và cấu trúc hiện tại. Tách rõ project AI4Edu hiện có (demo tiểu học/SDK) với đề xuất THPT. Không suy diễn các module đã tồn tại hoặc được nghiệm thu chỉ từ đề án.
- Rà CTGDPT 2018 và các sửa đổi còn hiệu lực đến 27/12/2026; đối chiếu **từng** package, từng nhóm cốt lõi/chuyên đề, đặc biệt Toán 11/12 xác suất, Vật lí 11/12 từ trường, Toán 10 Newton n=4,5, Lý 10 động lực học. Không mặc định SGK/ấn bản hoặc số bài.
- Rà văn bản năng lực số, AI, ATM; tra đúng phụ lục, mã, phạm vi áp dụng, 12 tiết AI/lớp/năm; phân biệt chuyên đề và lồng ghép, internal codes và văn bản. Các mã ứng viên phải đánh dấu UNVERIFIED nếu chưa đủ nguồn.
- Rà TT22/2021 + TT89/2026 và quy chế TN THPT hiện hành; phân loại luyện tập, thường xuyên, định kỳ, luyện thi. Kiểm 0–4 ý đúng/sai, quy tắc trả lời ngắn, profile môn/khối/loại đánh giá, GDQP-AN vs HĐTN-HN. Không áp template thi tốt nghiệp cho mọi kỳ.
- Rà 12 gói có nguồn, outcome, minh chứng, bản offline, quyền và reviewer. Kiểm ca PHY10-01 độc lập và logic số liệu, CHEM10 theo chủ đề chưa chốt; yêu cầu fixture chuẩn hóa.
- Review kiến trúc module, ranh giới repo, schema, LLM, xuất đa định dạng, phân quyền, dữ liệu trẻ em, license, RAG, cache/answer security, nguy cơ trùng lần nộp, mất mạng, phục hồi, accessibility. Không gửi PII lên ngoài repo; chỉ dữ liệu giả.
- Rà Agile, PDCA, nguồn lực, roadmap, KPI; xác định phụ thuộc, điều kiện GO/NO-GO, tối thiểu hai vertical slices, không rollout đồng loạt. Rà điểm chờ user quyết định.
- Kiểm syntax Markdown và VitePress nếu môi trường có checkout/phụ thuộc sẵn: `npm run docs:build`, `git diff --check`. Nếu chưa chạy được, đánh dấu NOT_RUN/BLOCKED và lý do. Không dùng trạng thái CI để tuyên bố đã nghiệm thu nội dung.

### A2. Mẫu đầu ra review
1. Tóm tắt GO / GO WITH CHANGES / NO-GO; nêu phạm vi và SHA cụ thể.
2. Bảng findings: ID | mức (P0/P1/P2) | file/mục/dòng hoặc văn bản/trang | hiện trạng | ảnh hưởng | đề xuất | điều kiện nghiệm thu | bằng chứng.
3. Ma trận 12 packages: cốt lõi/chuyên đề, YCCĐ, source/reference, NC1/AI/ATM, item/worksheet, offline, tình trạng VERIFY/UNVERIFIED; nêu phần chưa xem.
4. Kiểm chính sách: văn bản, hiệu lực, URL chính thức, phần đã kiểm, phần còn treo/thiếu dữ liệu. Không bịa DOI/URL/số điều; hỏi chủ nhiệm nếu thiếu.
5. Kiểm thiết kế: data flow, trust boundaries, quyền, threat/negative tests và draft BRIEF cho 2 slice MVP.
6. Danh sách câu hỏi owner (SGK, đề thi, quyền, trường/tổ, repo private, budget); phân nhóm việc Codex có thể làm sau khi chủ nhiệm duyệt.
7. Kết quả kiểm lệnh (command, exit, timestamp, SHA) và giới hạn; đề xuất `REVIEW.md`, không triển khai trong lần review.

Sau khi Claude hoàn tất, chủ nhiệm duyệt từng BRIEF. Codex thực thi một PR/mục tiêu; Claude kiểm diff và test độc lập; chủ nhiệm quyết định merge. Không coi review AI là phê duyệt nhà trường hay pháp lý.
