# Thuyết minh slide: Gaming Profiles 2025

Tài liệu thuyết minh theo bộ slide 20 trang trên Canva của Nhóm 11 (CSC17104, FIT · HCMUS). Số slide trong tài liệu này theo bản Canva. Bản `slides.pdf` hiện có trong repo là phiên bản 17 trang.
Với mỗi slide, tài liệu ghi lại:

- trên slide có gì (chữ và hình);
- ai trình bày;
- giải thích chi tiết;
- con số lấy ở mục nào của notebook nào;
- những câu giảng viên có thể hỏi.

Mọi con số đều lấy từ output của notebook trong repo. Nếu có chỗ không khớp với notebook, notebook là nguồn đúng. Mục cuối liệt kê những câu trên slide cần sửa hoặc phải nói cẩn thận.

## Tổng quan

| | |
| --- | --- |
| Thời lượng | 15 phút trình bày + 10 phút hỏi đáp (đề, mục 5) |
| Thành viên | Nguyễn Hữu Gia Minh (24127078, `minhnguyen1210`): Q1, Q4, EDA phía game · Cao Tiến Thiên (24127122, `CaoThien1402`): Q2, Q3, EDA phía người chơi |
| Mạch trình bày | dữ liệu và thiên lệch → EDA → tiền xử lý → 4 câu hỏi (mỗi câu 2 slide: vì sao hỏi + cách làm, rồi kết quả + độ vững) → key findings → hạn chế → bài học |
| Nguyên tắc | Kể câu chuyện của dữ liệu, không đọc code. Mỗi người trình bày câu hỏi của mình. Giảng viên có thể hỏi bất kỳ ai về bất kỳ phần nào. |

### Phân chia thời gian (đề xuất)

| Slide | Nội dung | Người nói | Thời gian |
| --- | --- | --- | --- |
| 1–3 | Mở đầu, nội dung, thành viên | Minh | 0:40 |
| 4–5 | Dataset, thu thập & thiên lệch | Thiên | 1:20 |
| 6–7 | EDA, tiền xử lý | Minh (phía game) + Thiên (phía người chơi) | 1:30 |
| 8 | Bốn câu hỏi | Minh | 0:20 |
| 9–10 | Q1 · Steam Winter Sale | Minh | 2:20 |
| 11–12 | Q2 · Hạng trophy | Thiên | 2:10 |
| 13–14 | Q3 · Người chơi quay lại | Thiên | 2:10 |
| 15–16 | Q4 · Dự đoán review | Minh | 2:30 |
| 17 | Key findings | mỗi người nói câu của mình | 0:40 |
| 18–19 | Hạn chế, bài học | Thiên | 0:50 |
| 20 | Cảm ơn & Q&A | cả nhóm | 0:10 |
| | **Tổng** | | **14:40** |

Slide 6, 7 và 18 có nhiều chữ. Chỉ nói ý chính, phần còn lại để người nghe tự đọc hoặc để dành cho phần hỏi đáp.

---

## Slide 1 · Gaming Profiles 2025

**Người nói:** Minh · **Thời gian:** 10 giây

**Trên slide:** tên đề tài, môn CSC17104, Nhóm 11 và tên, MSSV của hai thành viên.

**Nói gì:** Nhóm phân tích dữ liệu hành vi thật trên Steam, PlayStation và Xbox: giá game, thành tựu và review.

## Slide 2 · Nội dung trình bày

**Người nói:** Minh · **Thời gian:** 10 giây

**Trên slide:** 12 mục, mỗi mục ghi số slide tương ứng (ví dụ "Q1 · Steam Winter Sale (Slide 9–10)").

**Nói gì:** Mỗi câu hỏi có 2 slide. Slide đầu nói vì sao hỏi và cách làm, slide sau nói kết quả và kiểm tra độ vững. Không đọc từng dòng.

## Slide 3 · Thành viên & phân công

**Người nói:** Minh · **Thời gian:** 20 giây

**Trên slide:** ba thẻ (Gia Minh, Tiến Thiên, Cả nhóm) và một khung "Công nghệ & quy trình tái lập".

**Giải thích:**

- **Minh:** dựng repo và môi trường conda; làm Q1 (Steam Sale) và Q4 (ML); EDA phía game (9 bảng: games, achievements, prices của 3 nền tảng); viết module dùng chung trong `src/`.
- **Thiên:** pipeline dữ liệu hành vi; làm Q2 (trophy PlayStation) và Q3 (quay lại); EDA phía người chơi (12 bảng: players, history, purchased_games của 3 nền tảng và reviews, friends, private_steamids của Steam).
- **Cả nhóm:** mô tả nguồn dữ liệu (notebook 01), notebook tổng kết (04), bộ slide, review chéo qua pull request.
- **Tái lập:** Python và conda (`environment.yml` ghim version), Jupyter chạy "Restart & Run All". Thư viện: pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn, pyarrow.

**Câu có thể bị hỏi:**
- *"Làm sao chạy lại được dự án?"* Tạo môi trường từ `environment.yml`, tải dữ liệu Kaggle phiên bản 1 về `data/raw/` (lệnh có trong README), rồi chạy notebook theo thứ tự 01 → 02 → 03 → 04. Toàn bộ mất khoảng 10–15 phút.

---

## Slide 4 · Giới thiệu dataset

**Người nói:** Thiên · **Thời gian:** 40 giây

**Trên slide:** 4 ô số liệu (21 bảng · 4,0 GB; 3 nền tảng; khoảng 56,4 triệu dòng; CC0 · Kaggle v1 · 25/02/2025) và 3 khung: cấu trúc, độ phủ thời gian, lý do chọn.

**Giải thích:**

- **Cấu trúc 21 bảng = 6 bảng × 3 nền tảng + 3 bảng riêng của Steam.**
  - Phía game: `games`, `achievements`, `prices` (giá ở 5 cửa hàng: US, DE, GB, JP, RU).
  - Phía người chơi: `players`, `history` (45,5 triệu lượt mở thành tựu), `purchased_games`.
  - Riêng Steam: `reviews` (1,2 triệu), `friends`, `private_steamids`.
- **Độ phủ thời gian và câu hỏi dùng đến:**
  - lượt mở thành tựu 2008–2024 → Q2, Q3;
  - giá Steam 45 ngày đo, 2 ngày một lần, từ 28/11/2024 đến 24/2/2025, đi qua 2 đợt sale → Q1;
  - review 15/10/2010 – 9/1/2025 → Q4.
- **Vì sao chọn:**
  - một bộ dữ liệu có cả giá theo thời gian, hành vi có thời điểm, và review có nhãn sẵn (số vote);
  - ba nền tảng dùng chung cấu trúc bảng;
  - code thu thập được công khai, nên kiểm tra được dữ liệu sinh ra thế nào.
- Ngày 25/02/2025 là ngày đăng phiên bản 1. Đến nay vẫn chỉ có phiên bản này, và lệnh tải trong README ghim đúng phiên bản 1.

**Nguồn:** notebook 01, mục 1.1–1.3 và 2.1; README, mục Dataset.

**Câu có thể bị hỏi:**
- *"CC0 nghĩa là gì?"* Là public domain: được dùng, sửa, chia sẻ mà không bắt buộc ghi nguồn. Nhóm vẫn ghi nguồn.

## Slide 5 · Thu thập dữ liệu & thiên lệch

**Người nói:** Thiên · **Thời gian:** 40 giây

**Trên slide:** sơ đồ pipeline thu thập (Python + Apache Airflow → PostgreSQL → CSV), cách lấy mẫu, và 4 thiên lệch/lỗi ảnh hưởng đến Q1–Q4.

**Giải thích:**

- **Pipeline:** dự án GameStatsHub (`Smipe-a/gamestatshub`, CC0) chạy các script Python cho từng nền tảng, lập lịch bằng Apache Airflow, lưu vào PostgreSQL. File trên Kaggle là bản export CSV của cơ sở dữ liệu đó.
- **5 nguồn:** Steam API/Store, Exophase, TrueTrophies, TrueAchievements, PSPrices.
- **Cách lấy mẫu:**
  - PlayStation và Xbox: lấy người chơi từ leaderboard của Exophase, tức người săn thành tựu;
  - Steam: snowball sampling theo danh sách bạn bè, nên nghiêng về người có hồ sơ công khai và nhiều kết nối.
- **4 thiên lệch và lỗi:**
  1. **Mẫu hành vi rất nhỏ:** chỉ 4.838 người Steam, 5.000 người PlayStation và 4.984 người Xbox có lịch sử mở thành tựu, tức 1,1–1,8 % hồ sơ.
  2. **Lỗi lưu vote (Q4):**
     - 1 vote helpful bị lưu thành 0, nên nhãn của Q4 đặt ngưỡng từ 2 vote;
     - số vote từ 1.000 trở lên bị cắt còn 3 chữ số cuối (tối đa 999);
     - cột `posted` có thể là ngày sửa review, không phải ngày đăng.
  3. **Không có giá niêm yết (Q1):** cột giá Steam là giá sau giảm, nên giá thường phải ước lượng lại (xem slide 9 và mục cuối).
  4. **Dữ liệu thiếu và bất thường:**
     - Steam: 54,2 % thư viện rỗng, 41,9 % thiếu quốc gia;
     - 55,3 % lượt mở trên Steam nằm trong nhóm từ 5 lượt trở lên trong cùng một giây;
     - 7.570 game PlayStation và 830 game Xbox không có trong bảng `games`.

**Nguồn:** notebook 01, mục 1.2–1.4, 2.4, 2.7.

**Câu có thể bị hỏi:**
- *"Làm sao biết 1 vote bị lưu thành 0?"* Trong 1,2 triệu review không có review nào có `helpful == 1`, trong khi có 98.268 review có `helpful == 2`. Đọc script thu thập thì thấy chuỗi "1 person found this helpful" không được parse.
- *"Thiên lệch ảnh hưởng kết luận thế nào?"* Q2 và Q3 nói về người săn thành tựu, không phải mọi người chơi. Vì vậy nhóm so sánh bên trong nhóm (trong cùng game, cùng quy mô game) chứ không khẳng định mức tuyệt đối.

## Slide 6 · Quy trình khám phá dữ liệu

**Người nói:** Minh (bước 1–2) và Thiên (bước 3–4) · **Thời gian:** 50 giây

**Trên slide:** dòng phân công EDA (Minh: 9 bảng game; Thiên: 12 bảng người chơi; chung: mục 3 và `src/data_loading.py`) và 4 bước, mỗi bước ghi số mục trong notebook 01.

**Giải thích từng bước:**

1. **Đọc và tối ưu bộ nhớ (mục 2.1):**
   - ép kiểu dữ liệu qua `src/data_loading.py`, nhờ đó `history` dùng ít hơn 42–47 % bộ nhớ (đo trên 200.000 dòng);
   - đọc từng bảng lớn một rồi giải phóng; bảng lớn nhất là `history` của PlayStation, cần 1,6 GB;
   - chữ review chiếm 94 % bộ nhớ của bảng (715 MB so với 43 MB khi bỏ chữ), nên chỉ đọc khi cần.
2. **Tổng quan và khoá nối (mục 2.2–2.3):**
   - không có dòng hay khoá trùng ở cả 21 bảng;
   - loại 5.294 playtest của Steam;
   - `history` nối với `achievements` khớp 100 %, nhưng `games` thiếu 7.570 game PlayStation và 830 game Xbox. Nếu inner join với `games` thì mất 21,6 % lượt mở PlayStation, nên mọi phép nối với `games` đều là left join.
3. **Phân phối và dữ liệu thiếu (mục 2.4–2.7):**
   - outlier được kiểm tra bằng IQR và z-score. Giá rất lệch nên dùng trung vị, nhưng giữ nguyên các giá trị thật (ví dụ giá USD 999,98 là thật);
   - chuẩn hoá chữ hoa/thường của thể loại game;
   - 55,3 % lượt mở trên Steam là mở hàng loạt;
   - dữ liệu thiếu có quy luật: 47.669 tài khoản Steam thiếu ngày tạo cũng thiếu quốc gia, và 97,6 % trong số đó có danh sách bạn rỗng.
4. **Quan hệ giữa các biến → 4 câu hỏi (mục 2.8):**
   - Q1: 60–62 % game được giảm giá trong 2 đợt sale, nhưng sau sale giá không phải lúc nào cũng quay về như cũ;
   - Q2: tỉ lệ trophy Gold giảm khi game có nhiều trophy hơn (Spearman −0,67) và khi giá cao hơn (−0,33);
   - Q3: 35–40 % cặp (người chơi, game) chỉ kéo dài từ 1 ngày trở xuống, nên phải xử lý censoring và mở hàng loạt;
   - Q4: review càng dài càng nhiều vote (23,5 % ở review 1–3 từ, 65,7 % ở review trên 100 từ), còn tuổi của review gần như không liên quan (0,04).

**Câu có thể bị hỏi:** *"Outlier xử lý thế nào?"* Phát hiện bằng IQR và z-score, rồi xem từng trường hợp. Giá trị thật thì giữ. Lỗi do script thu thập (1 vote thành 0, ngày mặc định 2008) thì ghi lại thành giới hạn, hoặc xử lý trong câu hỏi liên quan.

## Slide 7 · Tiền xử lý dữ liệu

**Người nói:** Minh (khối 1 và 4) và Thiên (khối 2 và 3) · **Thời gian:** 40 giây

**Trên slide:** nguyên tắc chung (dùng hàm trong `src/`, log số dòng trước và sau bằng `report_rows`, lưu bảng lớn thành `data/processed/*.parquet`) và 4 khối, mỗi khối có 3 phần: vấn đề, xử lý, đầu ra.

| Khối | Vấn đề | Xử lý | Đầu ra |
| --- | --- | --- | --- |
| 1 · Giá Steam (Q1) | 4,41 triệu dòng, 20,5 % thiếu USD; 5.294 playtest; không có giá niêm yết | bỏ dòng thiếu USD (−907.148); giữ game có giá ở đủ 45 ngày; giá thường = trung vị giá ngoài sale | 77.495 game × 45 ngày (110 game thiếu ngày phát hành) |
| 2 · Trophy PlayStation (Q2) | 19,51 triệu lượt mở, 846.563 trophy; game ít người gây nhiễu; Platinum tự mở | bỏ game không có người chơi (→ 651.781 trophy); giữ game ≥ 30 người (−490.310); tách Platinum | `ps_trophy_unlock_rates.parquet` → 161.471 trophy / 4.439 game |
| 3 · Hành vi 3 nền tảng (Q3) | khoảng 45,5 triệu lượt mở; mở hàng loạt; censoring | gộp thành cặp (người chơi, game); gắn cờ 53.566 cặp mở hàng loạt; lọc 2019–2024, ≥ 30 ngày, bỏ cặp đã mở hết sớm | 2,28 triệu cặp → 853.904 cặp at-risk |
| 4 · Review Steam (Q4) | chữ nặng (94 % bộ nhớ); 1 vote = 0; 51 review có ngày lỗi; nguy cơ leakage | rút đặc trưng, bỏ chữ; xoá 51 review lỗi; đếm số review *trước* ngày đăng; lọc 2019–2023 | 1,20 triệu → 673.438 review (31,4 % có ≥ 2 vote) |

**Câu có thể bị hỏi:** *"Vì sao không xoá các cặp mở hàng loạt?"* Vì không chắc đó là gian lận: có thể là đồng bộ tài khoản, hoặc game mở nhiều thành tựu cùng lúc. Nhóm giữ chúng trong kết quả chính rồi bỏ ra để kiểm tra (slide 14). Khi bỏ ra, Steam giảm từ 33,6 % xuống 31,9 %, hai nền tảng còn lại gần như không đổi.

## Slide 8 · Bốn câu hỏi nghiên cứu

**Người nói:** Minh · **Thời gian:** 20 giây

**Trên slide:** 4 thẻ câu hỏi, mỗi thẻ ghi người phụ trách. Dòng cuối: mỗi người 2 câu (1 vừa, 1 nặng); Q1–Q3 phủ đủ 6/6 tiêu chí D1–D6; Q4 là bài toán phân loại.

**Nói gì:**

- Q1 (Minh), Q2 (Thiên), Q3 (Thiên) là câu hỏi phân tích; Q4 (Minh) là câu hỏi ML.
- Q1 dùng cả 6 tiêu chí D1–D6. Q2 và Q3 dùng D1 và D3–D6 (không có D2). Gộp lại, ba câu phủ đủ 6/6.

---

## Slide 9 · Q1 · Steam Winter Sale 2024

**Người nói:** Minh · **Thời gian:** 1 phút · **Notebook:** `02_analysis_q1.ipynb`, mục 1–6, 7.1

**Trên slide:**

- biểu đồ tỉ lệ game đang giảm giá theo ngày, tô 2 đợt sale (`q1_sale_timeline.png`);
- 3 ý của câu hỏi;
- vì sao đặt câu hỏi này;
- 5 bước giải quyết.

**Vì sao đặt câu hỏi (từ EDA):**

- Giá Steam được thu 2 ngày một lần, tổng cộng 45 ngày đo, và không có giá niêm yết.
- Có 2 đợt giảm giá rõ rệt:
  - Autumn Sale, khoảng 60 % game giảm, nhưng không có dữ liệu trước sale;
  - Winter Sale, khoảng 62 % game giảm, có đủ dữ liệu trước, trong và sau sale.
- So ngày 24/2 với ngày 18/12 thì 7,7 % game đắt hơn, nên nghi có tăng giá ngầm.

**Câu hỏi (Winter Sale 20/12/2024–1/1/2025, cửa hàng US):**

- **A:** bao nhiêu game được giảm, và giảm sâu đến đâu?
- **B:** ở cùng mức giá, game cũ có được giảm sâu hơn game mới không?
- **C:** sau sale, giá có quay về như cũ hay tăng lên?

**Các bước giải quyết:**

1. **Lọc và xoay bảng (D1, D2):** giữ 77.495 game có giá USD ở đủ 45 ngày, bỏ playtest, left join `games` để lấy ngày phát hành. Xoay thành 1 dòng mỗi game, 1 cột mỗi ngày.
2. **Tìm đợt sale từ dữ liệu:** một ngày là ngày sale nếu hơn 30 % game đang ở dưới giá cao nhất của chính nó. Ngày sale có 59,5–62,5 % game giảm, ngày thường chỉ 3,1–13,8 %, nên mọi ngưỡng từ khoảng 15 % đến 55 % đều cho cùng kết quả. Từ đó chia thành trước sale (7 ngày đo), trong sale (7) và sau sale (27).
3. **Biến phái sinh (D3):** giá thường = trung vị giá ở 34 ngày đo ngoài sale; độ sâu giảm = 1 − giá thấp nhất trong sale / giá thường.
4. **Ý B (D4, D5):** chia 4 mức giá (< 5, 5–10, 10–20, ≥ 20 USD) và so 5 nhóm tuổi game *trong từng mức giá*, vì game cũ thường cũng là game rẻ. Bootstrap 1.000 lần trên game để lấy khoảng tin cậy 95 %.
5. **Ý C và độ vững (D6):** so trung vị giá trước và sau sale; với nhóm "đắt hơn" thì xem từng ngày giá thay đổi. Sau đó đổi định nghĩa từ trung vị sang giá cao nhất và làm lại.

## Slide 10 · Q1 · Kết quả 3 ý & Kiểm tra độ vững

**Người nói:** Minh · **Thời gian:** 1 phút 20 giây · **Notebook:** `02_analysis_q1.ipynb`, mục 7.2–8

**Trên slide:**

- ý A;
- ý B kèm biểu đồ độ sâu theo tuổi và mức giá (`q1_depth_by_age_tier.png`);
- ý C, phần "bất ngờ nhất";
- kiểm tra độ vững kèm biểu đồ giá sau sale (`q1_after_sale.png`).

**Ý A:** 48.313 / 77.495 game (62,3 %) được giảm. Trung vị độ sâu là 50,5 % (IQR 40–75 %). Độ sâu dồn vào các mốc tròn 50 %, 80 %, 20 %, 75 %.

**Ý B:** Có, ở cả 4 mức giá. Game trên 10 năm được giảm sâu hơn game dưới 1 năm:

| Mức giá | Khoảng cách (điểm %) | CI 95 % |
| --- | --- | --- |
| < 5 USD | 26,2 | 24,9–27,5 |
| 5–10 USD | 31,7 | 30,6–32,9 |
| 10–20 USD | 38,2 | 36,9–39,6 |
| ≥ 20 USD | 31,8 | 29,1–34,5 |

Không khoảng nào chứa 0. Lưu ý khi nói: đây là khoảng cách của độ sâu **trung bình**, và biểu đồ cũng vẽ trung bình kèm CI.

**Ý C (bất ngờ nhất):**

- **Ban đầu:** 87,4 % game giữ nguyên giá, nhưng 11,7 % (9.105 game) trông đắt hơn sau sale.
- **Soi từng ngày:**
  - 5.397 game có giá "mới" thực ra đã từng xuất hiện trước sale. Một đợt giảm ngắn trước đó đã kéo trung vị trước sale xuống;
  - trong 3.708 game còn lại, 3.152 game tăng giá đúng ngày 3/1/2025, ngày đo đầu tiên sau sale;
  - tỉ lệ giá cũ / giá mới thường là 0,5, 0,2 hoặc 0,1, đúng các mức giảm 50, 80, 90 %. Ví dụ *Jagged Alliance 2 Gold*: 3,99 USD đến hết 1/1, rồi 19,99 USD từ 3/1.
- **Thực tế:** hầu hết chỉ là hết giảm giá. Chỉ 103 game (0,13 %) tăng dưới 20 %, giống một lần tăng giá thật.

**Kiểm tra độ vững (đổi trung vị → giá cao nhất):**

- ý A và B giữ nguyên: 62,8 % game được giảm, trung vị vẫn 50,5 %, độ sâu vẫn tăng theo tuổi;
- ý C: tỉ lệ "đắt hơn" giảm từ 11,7 % xuống 4,8 %. Biểu đồ trên slide cho thấy đúng điều này. Với cả hai định nghĩa, tăng giá thật vẫn rất hiếm.

**Câu có thể bị hỏi:**
- *"Vì sao bootstrap trung bình mà mô tả lại dùng trung vị?"* Độ sâu chỉ nhận vài giá trị tròn, nên bootstrap trung vị cho khoảng tin cậy rộng bằng 0. Trung vị dùng để mô tả, trung bình dùng để đo độ bất định.
- *"Có chứng minh được đó là hết giảm giá không?"* Không chứng minh được cho từng game, vì dữ liệu không có giá niêm yết. Có ba bằng chứng gián tiếp: ngày tăng trùng ngày sau sale, tỉ lệ giá khớp các mức giảm chuẩn, và 97,9 % số game này rẻ hơn giá mới ngay từ ngày đầu tiên của dữ liệu.
- *"Đo 2 ngày một lần có bỏ sót gì không?"* Có thể bỏ sót các đợt giảm rất ngắn, nhưng Winter Sale kéo dài 7 ngày đo.

---

## Slide 11 · Q2 · Hạng trophy có phản ánh độ khó?

**Người nói:** Thiên · **Thời gian:** 1 phút · **Notebook:** `02_analysis_q2.ipynb`, mục 1–6

**Trên slide:**

- biểu đồ hexbin: tỉ lệ trophy Gold trong game so với độ dễ của game (`q2_gold_share_vs_game_ease.png`);
- vì sao đặt câu hỏi;
- 3 câu hỏi;
- 4 bước giải quyết.

**Vì sao đặt câu hỏi:**

- Từ EDA: game PS5 có giá rẻ nhất (trung vị 6,99 USD) nhưng tỉ lệ Gold cao nhất (31 %).
- Gộp mọi game thì trung vị tỉ lệ mở của Gold (50,0 %) cao hơn Bronze (45,9 %), tức Gold trông *dễ hơn*.
- Game có nhiều Gold thì dễ hơn (Spearman 0,41), đúng như biểu đồ hexbin. Từ đó nghi có nghịch lý Simpson.

**Câu hỏi (PlayStation, 2008–2024):**

- Bronze, Silver, Gold có phản ánh độ khó thật không?
- Trong cùng một game, thứ tự độ khó có giữ được không?
- Vì sao khi gộp lại thì Gold trông dễ hơn Bronze?

**Cách giải quyết:**

1. **Định nghĩa (D1, D3):**
   - *người chơi của một game* = số người có ít nhất 1 trophy trong game đó;
   - *tỉ lệ mở* của một trophy = số người mở được / số người chơi của game.
2. **Lọc mẫu:**
   - chỉ giữ game có từ 30 người chơi trở lên (4.439 game), vì game ít người thì tỉ lệ nhảy quá mạnh;
   - tách Platinum ra, vì Platinum tự mở khi đã có đủ các trophy khác.
3. **Khống chế biến gây nhiễu (D4):** game chính là biến gây nhiễu. Với mỗi game, so trung vị tỉ lệ mở của từng hạng *trong game đó* (3.843 game có cả Gold và Bronze).
4. **Kiểm chứng (D5, D6):**
   - bootstrap 2.000 lần **trên game**, không trên trophy, vì các trophy trong cùng game không độc lập với nhau;
   - đổi ngưỡng số người chơi từ 30 lên 300;
   - tách riêng từng đời máy.

## Slide 12 · Q2 · Kết quả, giải mã & kiểm tra độ vững

**Người nói:** Thiên · **Thời gian:** 1 phút 10 giây · **Notebook:** `02_analysis_q2.ipynb`, mục 7–8

**Trên slide:**

- kết quả chính, gồm boxplot gộp và histogram chênh lệch trong từng game (`q2_pooled_vs_within_game.png`);
- thứ tự 3 hạng, gồm biểu đồ CI (`q2_grade_ordering_ci.png`);
- kiểm tra độ vững, gồm 2 biểu đồ theo ngưỡng người chơi (`q2_robustness_threshold.png`).

**Kết quả chính (D4):**

- **Gộp mọi game:** Gold 50,0 %, Bronze 45,9 %, nên Gold trông dễ hơn.
- **Trong từng game:** Gold khó hơn Bronze ở **83,7 %** của 3.843 game (CI 95 %: 82,6–84,9 %; 6,0 % hoà). Chênh lệch trung vị là −11,9 điểm phần trăm.

**Thứ tự 3 hạng (D5):**

- Trong cùng một game: Silver khó hơn Bronze ở 80,4 % game, Gold khó hơn Silver ở 65,3 %, Gold khó hơn Bronze ở 83,7 %.
- Cả ba khoảng tin cậy đều xa mốc 50 %. Cặp yếu nhất là Gold–Silver, với 13,3 % hoà.

**Giải mã nghịch lý Simpson:**

- Trophy Gold thường nằm trong game dễ hơn. Với mỗi trophy, lấy tỉ lệ mở trung bình của các trophy Bronze, Silver và Gold trong game đó. Sau đó lấy trung bình các giá trị này theo từng hạng: 62,3 % cho Gold và 44,0 % cho Bronze. Mỗi trophy được tính một lần, nên game có nhiều trophy cùng hạng đóng góp nhiều hơn vào trung bình của hạng đó.
- Khi gộp lại, độ dễ của game bị lẫn vào so sánh giữa các hạng.

**Kiểm tra độ vững (D6):**

| Cấu hình | Gold khó hơn Bronze trong game | Trung vị gộp Gold / Bronze |
| --- | --- | --- |
| ≥ 30 người | 83,7 % | 50,0 / 45,9 |
| ≥ 50 người | 86,0 % | 36,8 / 43,7 (đã đảo chiều) |
| ≥ 100 người | 85,8 % | 29,4 / 42,5 |
| ≥ 300 người | 81,4 % | 27,6 / 42,7 |
| PS3 | 87,1 % | 33,3 / 50,0 |
| PS4 | 83,9 % | 60,6 / 40,7 |
| PS5 | 78,9 % | 41,9 / 42,0 |
| PS Vita | 86,2 % | 93,6 / 50,5 |

- Theo ngưỡng người chơi, kết quả trong game nằm trong khoảng 81,4–86,0 %. Theo đời máy, khoảng 78,9–87,1 %.
- Kết quả gộp thì đảo chiều ngay từ ngưỡng 50 người: "Gold trông dễ hơn" chỉ là đặc điểm của các game ít người chơi.
- **Kết luận:** hạng trophy phản ánh độ khó *trong cùng một game*, nhưng không dùng được để so giữa hai game khác nhau.

**Câu có thể bị hỏi:**
- *"Tỉ lệ mở có phải là độ khó không?"* Chỉ là proxy. Tỉ lệ mở còn phụ thuộc vào trophy có thể bỏ lỡ (missable), trophy DLC và tuổi game. Nhóm chưa kiểm soát các yếu tố này.
- *"Bootstrap có đủ không, khi cùng 5.000 người chơi xuất hiện ở nhiều game?"* Không hoàn toàn: các game không thật sự độc lập, nên khoảng tin cậy thật rộng hơn một chút. Chênh lệch đủ lớn nên kết luận không đổi. Điểm này đã ghi trong phần hạn chế.

---

## Slide 13 · Q3 · Người chơi có quay lại game?

**Người nói:** Thiên · **Thời gian:** 1 phút · **Notebook:** `02_analysis_q3.ipynb`, mục 1–6, 7.1

**Trên slide:**

- vì sao đặt câu hỏi;
- câu hỏi;
- biểu đồ đường quay lại (`q3_return_curve.png`);
- 3 bước xử lý.

**Vì sao đặt câu hỏi (từ EDA):**

- 35–40 % cặp (người chơi, game) chỉ kéo dài từ 1 ngày trở xuống.
- 55,3 % lượt mở trên Steam nằm trong các nhóm từ 5 lượt trở lên trong cùng một giây.
- Hai vấn đề làm lệch phép so sánh: lịch sử bị cắt ở cuối (censoring), và người chơi đã mở hết thành tựu từ sớm.

**Câu hỏi (2019–2024):**

- Bao nhiêu phần trăm cặp có thêm thành tựu mới **từ 30 ngày trở lên** sau lần mở đầu tiên?
- Steam, PlayStation và Xbox khác nhau thế nào khi đã kiểm soát quy mô game?

**Đường quay lại trên slide** (tỉ lệ cặp còn mở thành tựu sau d ngày):

- người chơi rời đi rất sớm: chỉ 46–55 % còn mở sau 5 ngày, khoảng 1/3 sau 30 ngày (đường kẻ dọc), và 14–20 % sau 1 năm;
- sau tuần đầu, đường gần như nằm ngang.

**Các bước xử lý:**

1. **Lọc và censoring (D1, D3):** từ 2,28 triệu cặp còn **853.904 cặp at-risk**.
   - lượt mở đầu nằm trong 2019–2024. Đây là 6 năm gần nhất; các ngày đầu tiên của cả 3 nền tảng (12–13/9/2008) trông như giá trị mặc định;
   - được quan sát ít nhất 30 ngày. Lịch sử dừng ở Steam 15/12, PlayStation 29/12, Xbox 24/12/2024, nên cặp bắt đầu sau các mốc trừ 30 ngày thì không quan sát được việc quay lại (bỏ 5.558 cặp);
   - bỏ game chỉ có 1 thành tựu và cặp đã mở hết trước ngày 30 (218.412 cặp): họ không còn gì để quay lại, nên không thể tính là "không quay lại".
2. **Khống chế quy mô game (D4):**
   - gắn cờ 53.566 cặp mở hàng loạt;
   - chia game thành 3 nhóm quy mô (≤ 20, 21–50, > 50 thành tựu) và chuẩn hoá cả 3 nền tảng về cùng một cơ cấu quy mô.
3. **Độ tin cậy (D5, D6):**
   - bootstrap 2.000 lần **trên người chơi**, vì một người có nhiều cặp không độc lập với nhau;
   - thêm 8 cấu hình kiểm tra độ vững.

**Câu có thể bị hỏi:**
- *"Vì sao không dùng survival analysis?"* Nhóm xử lý censoring bằng cách bỏ các cặp quan sát chưa đủ 30 ngày, và vẽ đường quay lại theo d. Kaplan–Meier, dùng cả các cặp bị cắt, là hướng phát triển (slide 18).

## Slide 14 · Q3 · Kết quả 30+ ngày & 8 kiểm tra độ vững

**Người nói:** Thiên · **Thời gian:** 1 phút 10 giây · **Notebook:** `02_analysis_q3.ipynb`, mục 7.2–8

**Trên slide:**

- 3 ô kết quả theo nền tảng;
- biểu đồ theo quy mô game (`q3_return_by_game_size.png`);
- biểu đồ 8 kiểm tra độ vững (`q3_robustness.png`).

**Kết quả sau 30 ngày:**

| Nền tảng | Số cặp | Quay lại | CI 95 % | Cùng cơ cấu quy mô |
| --- | --- | --- | --- | --- |
| Steam | 152.366 | 33,6 % | 32,9–34,2 | 33,1 % |
| PlayStation | 346.095 | 33,5 % | 33,0–34,1 | 33,3 % |
| Xbox | 355.443 | 30,7 % | 29,6–31,7 | 30,9 % |

**Quy mô game quyết định hơn nền tảng (D4):**

- Từ game ≤ 20 thành tựu lên game > 50 thành tựu, tỉ lệ quay lại tăng 7 điểm (Xbox), 13 điểm (PlayStation), 16 điểm (Steam).
- Khi cho 3 nền tảng cùng cơ cấu quy mô, tỉ lệ của mỗi nền tảng thay đổi tối đa 0,5 điểm. Vậy chênh lệch giữa các nền tảng không đến từ quy mô game.
- Sau chuẩn hoá: Xbox thấp hơn Steam 2,3 điểm (CI −3,4 đến −1,1); PlayStation và Steam ngang nhau (+0,2, CI −0,6 đến +1,0).

**8 kiểm tra độ vững (D6):**

| Cấu hình | Steam | PlayStation | Xbox |
| --- | --- | --- | --- |
| chính: 30 ngày | 33,6 | 33,5 | 30,7 |
| 7 ngày | 45,7 | 51,2 | 42,9 |
| 90 ngày | 28,0 | 24,7 | 24,2 |
| bỏ cặp mở hàng loạt | 31,9 | 33,4 | 30,4 |
| giữ mọi cặp | 31,2 | 24,3 | 25,6 |
| bỏ mọi cặp đã mở hết | 31,8 | 28,9 | 26,3 |
| lượt đầu 2021–2024 | 29,4 | 29,5 | 27,5 |
| theo dõi ≥ 1 năm | 37,0 | 35,4 | 32,3 |

- **Xbox thấp nhất ở 7/8 cấu hình.** Ngoại lệ là "giữ mọi cặp", tức tính cả người đã mở hết thành tựu là "không quay lại". PlayStation khi đó tụt xuống 24,3 %, vì 32,3 % cặp PlayStation đã mở hết thành tựu (Xbox 21,6 %, Steam 9,6 %).
- **Thứ tự Steam–PlayStation đổi theo N:** sau 7 ngày PlayStation dẫn (51,2 % so với 45,7 %), sau 90 ngày Steam dẫn (28,0 % so với 24,7 %). Người chơi PlayStation quay lại sớm hơn, người chơi Steam quay lại muộn hơn.

**Câu có thể bị hỏi:**
- *"Không mở thành tựu thì có nghĩa là bỏ game không?"* Không hẳn. Vì vậy tỉ lệ này là **cận dưới** của tỉ lệ thật sự quay lại.
- *"Thời gian theo dõi khác nhau giữa các cặp thì sao?"* Cặp bắt đầu sớm có nhiều thời gian hơn để quay lại. Vì thế tỉ lệ giảm 3–4 điểm khi chỉ lấy 2021–2024, và tăng khi chỉ lấy cặp theo dõi ≥ 1 năm. So sánh giữa các nền tảng ít bị ảnh hưởng, vì ba nền tảng dừng cách nhau chưa đến 2 tuần.

---

## Slide 15 · Q4 · Thiết lập bài toán ML

**Người nói:** Minh · **Thời gian:** 1 phút 10 giây · **Notebook:** `03_ml_question.ipynb`, mục 1–11

**Trên slide:**

- 3 khung: bài toán và chống leakage; chọn giai đoạn và chia dữ liệu; mô hình, Pipeline và thước đo;
- biểu đồ tỉ lệ review có từ 2 vote theo năm, có tô vùng train/test (`q4_target_by_year.png`);
- khung lý do từ EDA.

**Bài toán và chống leakage:**

- **Mục tiêu:** đoán ngay lúc đăng xem review có đạt từ 2 vote helpful trở lên không (vì 1 vote bị lưu thành 0).
- **Người dùng:** một trang review cần xếp hạng review mới, khi chưa có ai vote.
- **6 biến có tại lúc đăng:**
  - số từ;
  - có ký tự ngoài ASCII không;
  - tuổi tài khoản;
  - tuổi game;
  - số review tác giả đã viết trước ngày đăng;
  - số review game đã có trước ngày đăng.
- **Loại vì leakage:**
  - `funny`, `awards`: chỉ có sau khi đăng;
  - tổng số review trên toàn dataset: chứa thông tin tương lai;
  - bạn bè, thư viện, giá: là ảnh chụp năm 2024–2025, không phải trạng thái lúc đăng.

**Chọn giai đoạn và chia dữ liệu:**

- **Giữ 2019–2023:** 673.438 review, 31,4 % positive.
  - Tỉ lệ có vote là 35–42 % trong 2013–2018, rồi giảm xuống 29–34 % từ 2019 (biểu đồ trên slide). Học trên các năm cũ sẽ học một mức vote không còn đúng.
  - Bỏ 2024 vì dữ liệu thu thập đầu 2025, review cuối 2024 chưa kịp nhận vote.
- **Chia theo thời gian:** train 2019–2022 (529.271 review, 31,0 % positive), test 2023 (144.167 review, 32,9 % positive).
- Tập test chỉ dùng **một lần**. Kết quả báo riêng cho 16,7 % review test là của tác giả mới (không có review nào trong các năm train).

**Mô hình, Pipeline và thước đo:**

- **Baseline:** `DummyClassifier`, cho mọi review cùng một xác suất.
- **Logistic Regression:** điền trung vị kèm cột cờ thiếu, rồi `log1p`, rồi chuẩn hoá.
- **Gradient Boosting:** `HistGradientBoostingClassifier`.
- Mọi bước tiền xử lý nằm trong `Pipeline`. Tinh chỉnh bằng `GridSearchCV` với `TimeSeriesSplit(3)`, **chỉ trên tập train**.
- **Thước đo: average precision (AP, diện tích dưới đường precision–recall).** Lớp positive chỉ chiếm khoảng 31–33 %, nên một mô hình luôn đoán "không" vẫn đạt accuracy khoảng 2/3 mà vô dụng. AP đo việc xếp review tốt lên đầu, đúng với nhu cầu của người dùng. Mốc cần vượt bằng tỉ lệ positive.

**Lý do từ EDA và làm sạch:**

- Review dài nhiều vote hơn (23,5 % → 65,7 %), và tác giả có nhiều review thì nhiều vote hơn (Spearman 0,37).
- Bỏ 51 review có ngày đăng trước ngày tạo tài khoản.
- Game Early Access được gán tuổi bằng 0.
- Chỉ đếm các review có ngày đăng *trước* review đang xét.

**Câu có thể bị hỏi:**
- *"Đề gợi ý chia theo nhóm, sao nhóm chia theo thời gian?"* Vì trong thực tế, lịch sử của tác giả là thông tin hợp lệ tại lúc đăng. Rủi ro "học thuộc tác giả" được kiểm tra bằng cách báo AP riêng cho tác giả mới. Chưa chạy GroupKFold theo tác giả; slide 18 ghi đây là hướng phát triển.
- *"Review 2023 có ít thời gian nhận vote hơn review 2019 không?"* Có, đây là một giới hạn. Tỉ lệ positive năm 2023 (32,9 %) không thấp hơn năm 2019 (32,6 %), nên ảnh hưởng có vẻ nhỏ, nhưng không đo được trực tiếp.

## Slide 16 · Q4 · Kết quả, diễn giải & phân tích lỗi

**Người nói:** Minh · **Thời gian:** 1 phút 20 giây · **Notebook:** `03_ml_question.ipynb`, mục 12–15

**Trên slide:**

- đường precision–recall (`q4_pr_curves.png`);
- permutation importance (`q4_permutation_importance.png`);
- phân tích lỗi theo nhóm (`q4_errors_by_group.png`).

**Hiệu năng trên test 2023:**

| Mô hình | CV AP (train) | Test AP |
| --- | --- | --- |
| Baseline (prior) | 0,307 | 0,329 |
| Logistic Regression (C = 0,01) | 0,642 | 0,640 |
| Gradient Boosting (lr = 0,05, 63 lá) | 0,659 | **0,662** |

- Mô hình tốt nhất có AP khoảng gấp đôi baseline.
- Test AP gần bằng CV AP, nên mô hình không overfit các năm train.
- Ở vùng điểm cao, precision rất cao. Đó là phần quan trọng với việc xếp hạng.

**Diễn giải (permutation importance):** xáo trộn từng biến trên 20.000 review test và đo AP giảm bao nhiêu.

| Biến | AP giảm |
| --- | --- |
| số review trước đó của tác giả | 0,173 |
| số từ | 0,079 |
| ký tự ngoài ASCII | 0,028 |
| số review trước đó của game | 0,025 |
| tuổi tài khoản | 0,024 |
| tuổi game | 0,008 |

- **Hướng tác động** (permutation importance không cho biết hướng, nên nhóm xem thêm tỉ lệ có vote theo từng nhóm):
  - tác giả chưa có review nào: 14,3 %; tác giả có ≥ 100 review: 70,1 %;
  - tài khoản dưới 1 năm: 14,4 %; trên 8 năm: 39,2 %;
  - game theo chiều ngược lại: review đầu tiên của game 64,5 %, game đã có ≥ 1.000 review 17,5 %.

**Phân tích lỗi:**

- **Tác giả mới là điểm yếu nhất:** AP 0,369 (mốc 0,181), so với 0,683 ở tác giả đã có lịch sử (mốc 0,359).
- **Game đông review:** AP giảm từ 0,842 (review đầu tiên của game) xuống 0,397 (game ≥ 1.000 review).
- **Lỗi tự tin nhất** là các review cực ngắn (1–4 từ). Mô hình không đọc nội dung, và nhãn 0 vẫn lẫn những review thực ra có 1 vote.

**Câu có thể bị hỏi:**
- *"Permutation importance có nói nhân quả không?"* Không. Nó chỉ cho biết mô hình dựa vào biến nào.
- *"Vì sao chỉ dùng 20.000 review để đo importance?"* Để chạy nhanh hơn. Mẫu được chọn ngẫu nhiên với `RANDOM_STATE`, lặp 5 lần, và độ lệch chuẩn rất nhỏ (≤ 0,004).

---

## Slide 17 · Key findings

**Người nói:** Minh nói Q1 và Q4, Thiên nói Q2 và Q3 · **Thời gian:** 40 giây

Mỗi câu hỏi chỉ nói một câu:

- **Q1 (bất ngờ nhất):** game cũ được giảm sâu hơn 26,2–38,2 điểm phần trăm. Sau sale, 11,7 % game có giá trung vị cao hơn trước sale, phần lớn có dấu hiệu hết giảm giá. Có 103 game (0,13 %) tăng dưới 20 % trong nhóm vượt mọi mức giá quan sát trước sale. Dữ liệu thiếu giá niêm yết để xác nhận các trường hợp này có tăng giá niêm yết hay không.
- **Q2:** gộp lại thì Gold trông dễ hơn Bronze, vì Gold nằm trong game dễ hơn; trong từng game, Gold khó hơn ở 83,7 % game.
- **Q3:** khoảng 1/3 quay lại sau 30 ngày; quy mô game quan trọng hơn nền tảng; Xbox thấp nhất ở 7/8 cấu hình.
- **Q4:** AP 0,662 so với 0,329; lịch sử tác giả là tín hiệu mạnh nhất; tác giả mới khó đoán (0,369).
- **Thông điệp chung:** kết quả gộp dễ đánh lừa. Kiểm soát biến gây nhiễu (D4) và kiểm tra độ vững (D6) mới cho thấy bản chất.

## Slide 18 · Hạn chế & hướng phát triển

**Người nói:** Thiên · **Thời gian:** 30 giây

**Hạn chế dữ liệu:**

- Mẫu hành vi chỉ khoảng 5.000 người mỗi nền tảng, lấy từ leaderboard săn thành tựu.
- 10,3 % cặp Steam có mở hàng loạt.
- Giá Steam là giá sau giảm. 1 vote bị lưu thành 0, và số vote bị cắt ở 999.

**Hạn chế phương pháp:**

| Câu | Hạn chế | Hướng phát triển |
| --- | --- | --- |
| Q1 | 1 đợt sale, chỉ cửa hàng US; game giảm giá suốt thời gian đo thì giá thường bị ước lượng sai | nhiều đợt sale, nhiều khu vực (dữ liệu có EUR, GBP, JPY), bổ sung giá niêm yết |
| Q2 | tỉ lệ mở chỉ là proxy (lẫn DLC, missable); 5.969 game không có trong `games` nên thiếu đời máy; bootstrap coi các game độc lập | kiểm soát trophy DLC, missable, tuổi game; kiểm tra tương tự với gamerscore của Xbox |
| Q3 | quay lại chỉ đo qua thành tựu, nên là cận dưới; PlayStation từ 33,5 % xuống 24,3 % tuỳ cách tính cặp đã mở hết | Kaplan–Meier (giữ cả cặp bị cắt), kiểm soát thể loại, chia cohort theo quý |
| Q4 | không đọc nội dung; permutation importance không phải nhân quả; tác giả mới AP thấp (0,369 so với 0,683) | dùng nội dung review để hỗ trợ tác giả mới; kiểm tra thêm trên 2024; thử chia theo tác giả |

## Slide 19 · Bài học rút ra

**Người nói:** Thiên · **Thời gian:** 20 giây

1. **Hiểu dữ liệu và đọc code thu thập:**
   - nhờ đọc code mới hiểu vì sao 1 vote bị lưu thành 0, số vote bị cắt ở 999, và giá Steam là giá sau giảm;
   - biết mẫu đến từ đâu và lịch sử dừng ở ngày nào.
2. **Tư duy phân tích và kiểm chứng độ vững:**
   - không tin kết quả gộp (Simpson ở Q2);
   - khoảng tin cậy hẹp chưa phải là toàn bộ độ bất định: chỉ đổi một định nghĩa mà 11,7 % thành 4,8 % (Q1); đổi 7 ngày thành 90 ngày thì thứ tự Steam–PlayStation đảo (Q3).
3. **Mô hình trung thực và dữ liệu lớn:**
   - chỉ dùng biến có trước lúc đăng, chia theo thời gian, báo riêng tác giả mới;
   - với 4 GB dữ liệu: ép kiểu, đọc từng bảng rồi giải phóng bộ nhớ, cache bằng parquet;
   - "bẫy pyarrow": engine `pyarrow` đọc lỗi bảng `achievements` của PlayStation, vì 8.431 mô tả có xuống dòng bên trong ô có ngoặc kép. Nên nhóm dùng parser mặc định.
4. **Tái lập, làm việc nhóm và dùng AI:**
   - ghim môi trường conda, log số dòng trước và sau mỗi bước, chạy lại từ kernel sạch, làm việc qua nhánh và pull request;
   - theo [`CONTRIBUTING.md`](CONTRIBUTING.md), AI chỉ dùng như gia sư để giải thích khái niệm, hàm thư viện và thông báo lỗi. [`LLM_USAGE.md`](LLM_USAGE.md) ghi lại những lần sử dụng thực tế, kể cả khi công cụ tạo bản nháp.

## Slide 20 · Cảm ơn & Q&A

**Người nói:** cả nhóm · **Thời gian:** 10 giây

Mọi thứ nằm trong repo `github.com/minhnguyen1210/Gaming-Profiles`: 6 notebook chạy theo thứ tự 01 → 04, thư viện `src/`, và 21 bảng dữ liệu (Kaggle CC0 v1, tải bằng lệnh trong README).

---

## Những chỗ trên slide cần sửa hoặc nói cẩn thận

Đã đối chiếu từng con số trên 20 slide với output notebook. Phần lớn đều khớp. Các chỗ dưới đây thì không khớp hoặc dễ bị hỏi vặn:

| Slide | Trên slide | Thực tế trong repo | Đề xuất |
| --- | --- | --- | --- |
| 19 | "dùng Claude Code & Codex (LLM_USAGE.md) như gia sư" | `CONTRIBUTING.md` quy định vai trò gia sư. `LLM_USAGE.md` ghi cả việc hỏi đáp và các lần Claude tạo bản nháp code, phần phân tích hoặc reflection. | Đề xuất: “Quy định của nhóm giới hạn AI ở vai trò gia sư. Nhật ký `LLM_USAGE.md` ghi lại mức hỗ trợ thực tế và cách nhóm kiểm tra.” |
| 3 | "Review chéo 100% qua GitHub PR" | Lịch sử Git có các PR do chính tác giả merge (#8, #9, #13, #18, #19, #20) | Bỏ "100%", hoặc chỉ ghi "review chéo qua GitHub PR". Đề nói điểm cá nhân có xét lịch sử Git. |
| 3 | "Tải dữ liệu qua scripts/download_data.sh" | README dùng lệnh `kaggle datasets download …/1` | Ghi theo README, hoặc nói cả hai đều dùng được. |
| 5 | "phải ước lượng lại giá gốc từ % giảm giá" | Q1 ước lượng giá thường bằng **trung vị giá ở các ngày ngoài sale**, không phải từ % giảm | Sửa thành "ước lượng giá thường = trung vị giá ngoài sale". |
| 9 | "PRE (7 ngày), SALE (7 ngày), POST (27 ngày)", "trung vị 34 ngày" | Đây là số **ngày đo** (2 ngày đo 1 lần), không phải số ngày lịch | Khi nói, dùng "ngày đo". |
| 17 | "Xbox thấp hơn Steam 2,3 điểm ở 7/8 phép thử" | 2,3 điểm là chênh lệch sau chuẩn hoá ở mốc 30 ngày; "7/8" là số cấu hình Xbox thấp nhất. Đây là hai kết quả riêng | Nói tách thành hai ý. |
| 18 | "5.969 game thiếu bản console" | 5.969 game có người chơi nhưng không có trong bảng `games`, nên không biết đời máy | Nói là "thiếu thông tin đời máy". |

## Phụ lục A · Thuật ngữ cần giải thích được

| Thuật ngữ | Giải thích ngắn | Dùng ở |
| --- | --- | --- |
| Điểm phần trăm | hiệu của hai tỉ lệ: 75 % − 40 % = 35 điểm, không phải 35 % | Q1, Q2, Q3 |
| Bootstrap | lấy mẫu lại có hoàn lại nhiều lần để ước lượng độ dao động của một con số; lấy mẫu theo đơn vị độc lập (game, người chơi) | Q1, Q2, Q3 |
| Khoảng tin cậy 95 % | khoảng từ phân vị 2,5 đến 97,5 của các lần bootstrap | Q1, Q2, Q3 |
| Biến gây nhiễu (D4) | biến ảnh hưởng đến cả hai phía của phép so sánh: tuổi game và mức giá (Q1), game và hạng trophy (Q2), quy mô game và nền tảng (Q3) | Q1–Q3 |
| Nghịch lý Simpson | xu hướng đúng trong từng nhóm nhưng đảo chiều khi gộp các nhóm | Q2 |
| Censoring | không quan sát được kết quả vì dữ liệu dừng trước khi kết quả kịp xảy ra | Q3 |
| At risk | các cặp vẫn còn có thể quay lại (chưa mở hết thành tựu) | Q3 |
| Leakage | dùng thông tin chưa có tại thời điểm dự đoán | Q4 |
| Average precision | diện tích dưới đường precision–recall; mốc ngẫu nhiên bằng tỉ lệ positive | Q4 |
| Permutation importance | xáo trộn một biến rồi đo AP giảm bao nhiêu | Q4 |

## Phụ lục B · Câu hỏi chéo

Đề cho phép giảng viên hỏi bất kỳ thành viên nào về bất kỳ phần nào, kể cả code người đó không viết.

**Thiên cần trả lời được về Q1 và Q4:**

- Đợt sale được tìm thế nào? Ngưỡng 30 % trên tỉ lệ game đang ở dưới giá cao nhất của chính nó.
- Vì sao 11,7 % trở thành 0,13 %? Xem slide 10.
- Vì sao dùng AP chứ không dùng accuracy? Lớp positive chỉ chiếm khoảng 1/3.
- Leakage nào đã bị loại? `funny`, `awards`, tổng số review toàn dataset, và các ảnh chụp 2024–2025.

**Minh cần trả lời được về Q2 và Q3:**

- Vì sao gộp lại thì Gold trông dễ hơn? Vì Gold thường nằm trong game dễ hơn. Khi lấy trophy làm đơn vị tính, tỉ lệ mở trung bình của game chứa trophy là 62,3 % với Gold và 44,0 % với Bronze.
- Vì sao bootstrap trên game (Q2) và trên người chơi (Q3)? Vì đó là đơn vị độc lập trong mỗi câu hỏi.
- Censoring xử lý thế nào? Bỏ các cặp được quan sát chưa đủ 30 ngày.
- "Cùng cơ cấu quy mô" là gì? Lấy trung bình tỉ lệ của từng nhóm quy mô với cùng một bộ trọng số (13,1 % / 48,3 % / 38,6 %).

## Phụ lục C · Hình trên từng slide

| Slide | Hình (trong `reports/figures`) |
| --- | --- |
| 5 | `collect_gamestatshub_pipeline.png` |
| 9 | `q1_sale_timeline.png` |
| 10 | `q1_depth_by_age_tier.png`, `q1_after_sale.png` |
| 11 | `q2_gold_share_vs_game_ease.png` |
| 12 | `q2_pooled_vs_within_game.png`, `q2_grade_ordering_ci.png`, `q2_robustness_threshold.png` |
| 13 | `q3_return_curve.png` |
| 14 | `q3_return_by_game_size.png`, `q3_robustness.png` |
| 15 | `q4_target_by_year.png` |
| 16 | `q4_pr_curves.png`, `q4_permutation_importance.png`, `q4_errors_by_group.png` |
