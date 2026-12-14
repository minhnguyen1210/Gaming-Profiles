# Thuyết minh slide: Gaming Profiles 2025

Tài liệu đi kèm bộ slide của Nhóm 11 (CSC17104, FIT · HCMUS). Bản Canva có 20 slide, bản PDF nộp kèm là `slides.pdf`.
Với mỗi slide, tài liệu ghi lại:

- ai trình bày;
- slide muốn nói điều gì;
- giải thích chi tiết;
- con số lấy ở mục nào của notebook nào;
- những câu giảng viên có thể hỏi.

Mọi con số dưới đây đều lấy từ output của notebook trong repo. Nếu có chỗ không khớp với notebook, notebook là nguồn đúng.
Lời thoại chi tiết từng slide nằm ở kịch bản thuyết trình riêng của nhóm; tài liệu này tập trung vào ý chính, nguồn số liệu
và câu hỏi.

## Tổng quan

| | |
| --- | --- |
| Thời lượng | 15 phút trình bày + 10 phút hỏi đáp (đề, mục 5) |
| Thành viên | Nguyễn Hữu Gia Minh (24127078): Q1, Q4, EDA phía game · Cao Tiến Thiên (24127122): Q2, Q3, EDA phía người chơi |
| Mạch trình bày | dữ liệu đến từ đâu và lệch thế nào → khám phá → tiền xử lý → 4 câu hỏi, mỗi câu: vì sao hỏi, cách làm, kết quả, vì sao tin được → hạn chế → bài học |
| Nguyên tắc | Kể câu chuyện của dữ liệu, không đọc code. Mỗi người trình bày câu hỏi của mình. Cả hai phải trả lời được câu hỏi về phần của người kia. |

### Phân chia người nói và thời gian

| Lượt | Slide | Nội dung | Người nói | Thời gian |
| --- | --- | --- | --- | --- |
| 1 | 1–10 | Bìa, nội dung, thành viên, dataset, thu thập & thiên lệch, EDA, tiền xử lý, bốn câu hỏi, Q1 | Minh | ~7:10 |
| 2 | 11–14 | Q2 (2 slide), Q3 (2 slide) | Thiên | ~3:30 |
| 3 | 15–16 | Q4 (2 slide) | Minh | ~2:00 |
| 4 | 17–20 | Key findings, hạn chế & hướng phát triển, bài học, cảm ơn & Q&A | Thiên | ~2:15 |
| | **20 slide** | | **Minh 12 slide (~9:10) · Thiên 8 slide (~5:45) · đổi người 3 lần** | **~14:55** |

Nếu bị quá giờ: ở slide 6 chỉ nêu tên 4 bước và 4 tín hiệu; ở slide 18 chỉ đọc cột hạn chế.

---

## Slide 1 · Gaming Profiles 2025

**Người nói:** Minh · **Thời gian:** 25 giây

**Nói gì:** Nhóm 11 phân tích dữ liệu thật về giá game, thành tựu và review trên Steam, PlayStation và Xbox (21 bảng CSV,
4,0 GB, khoảng 56,4 triệu dòng). Nhóm đặt 4 câu hỏi: 3 câu phân tích và 1 câu machine learning.

## Slide 2 · Nội dung trình bày

**Người nói:** Minh · **Thời gian:** 20 giây

**Nói gì:** 12 mục, mỗi mục ghi số slide. Đi theo trình tự: nhóm & dataset (3–4) → thu thập & thiên lệch (5) → EDA (6) →
tiền xử lý (7) → bốn câu hỏi (8) → Q1 (9–10), Q2 (11–12), Q3 (13–14), Q4 (15–16) → key findings (17) → hạn chế (18) →
bài học & Q&A (19–20). Không đọc từng dòng.

## Slide 3 · Thành viên & phân công

**Người nói:** Minh · **Thời gian:** 25 giây

**Nói gì:**

- Minh: dựng repo & môi trường conda, EDA phía game (9 bảng: `games`, `achievements`, `prices` × 3 nền tảng), đóng gói
  hàm dùng chung trong `src/`, Q1 (giá Steam) và Q4 (ML).
- Thiên: pipeline hành vi người chơi, EDA phía người chơi (12 bảng: `players`, `history`, `purchased_games` × 3 nền tảng
  và 3 bảng riêng của Steam), Q2 (trophy PlayStation) và Q3 (người chơi quay lại), chuẩn hoá cách trình bày kiểm định và
  biểu đồ.
- Cả nhóm: thu thập & mô tả nguồn (notebook 01), tổng kết (notebook 04), slide, làm việc qua branch & Pull Request.
- Khung dưới: Python, conda (`environment.yml`), Jupyter (Restart & Run All); pandas, NumPy, Matplotlib, SciPy,
  scikit-learn, pyarrow; tải dữ liệu bằng Kaggle CLI.

**Câu có thể bị hỏi:** *"Ai review code của ai?"* Mỗi thay đổi đi qua một pull request trên GitHub. Lịch sử nằm trong tab
Pull requests của repo. Trả lời đúng như lịch sử: phần lớn PR được người còn lại xem, nhưng không phải PR nào cũng có
review.

---

## Slide 4 · Giới thiệu dataset

**Người nói:** Minh · **Thời gian:** 45 giây

**Ý chính:** Đây là dữ liệu hành vi thật, đủ lớn và có thời gian, không phải một bảng khảo sát.

**Giải thích:**

- **Gaming Profiles 2025**, Kaggle, tác giả Artyom Kruglov (dự án GameStatsHub), phiên bản 1 cập nhật 25/02/2025, giấy
  phép CC0.
- 21 bảng CSV, 4,0 GB, khoảng 56,4 triệu dòng. Mỗi nền tảng có 6 bảng chung:
  - 3 bảng game: `games`, `achievements`, `prices` (5 tiền tệ);
  - 3 bảng người chơi: `players`, `history`, `purchased_games`.
- Steam có thêm 3 bảng riêng: `reviews`, `friends`, `private_steamids`.
- Phần nhóm dùng nhiều nhất:
  - 45,5 triệu lượt mở thành tựu có thời điểm (2008–2024), cho Q2 và Q3;
  - giá Steam mỗi 2 ngày, 45 ngày từ 28/11/2024 đến 24/2/2025, đi qua 2 đợt sale, cho Q1;
  - khoảng 1,2 triệu review Steam (2010 đến 01/2025), cho Q4.

**Nguồn:** `01_collection_exploration.ipynb`, mục 1 và 2.1; README, mục Dataset.

**Câu có thể bị hỏi:**
- *"Vì sao chọn dataset này?"* Vì có cả ba loại dữ liệu trong một bộ: giá theo thời gian, hành vi người chơi có thời điểm,
  và review có nhãn sẵn (số vote helpful). Nhờ vậy đủ cho cả câu hỏi phân tích lẫn câu hỏi ML.
- *"CC0 nghĩa là gì?"* Là public domain: được dùng, sửa và chia sẻ mà không bắt buộc ghi nguồn. Nhóm vẫn ghi nguồn trong
  README.

## Slide 5 · Thu thập dữ liệu & thiên lệch

**Người nói:** Minh · **Thời gian:** 45 giây

**Ý chính:** Mọi kết luận chỉ đúng cho *nhóm người chơi có trong dữ liệu*, không cho mọi game thủ.

**Giải thích:**

- **Quy trình thu thập (sơ đồ bên trái):** Python + Apache Airflow → PostgreSQL → CSV (repo `Smipe-a/gamestatshub`), chạy
  từ khoảng 10/2024 đến 02/2025.
- **5 nguồn:**
  - Steam Web API và Steam Store cho Steam;
  - Exophase cho bảng xếp hạng và lịch sử người chơi của PlayStation và Xbox;
  - TrueTrophies và TrueAchievements để bù thông tin game console còn thiếu;
  - PSPrices cho giá console.
- **Cách lấy mẫu:**
  - PlayStation và Xbox: lấy từ leaderboard của Exophase, tức những người săn thành tựu;
  - Steam: lấy bằng snowball sampling theo danh sách bạn bè, nên nghiêng về người có hồ sơ công khai và nhiều kết nối.
- **4 thiên lệch & lỗi (khung bên phải):**
  1. Mẫu hành vi nhỏ: chỉ 4.838 người Steam, 5.000 người PlayStation và 4.984 người Xbox có lịch sử mở thành tựu, tức
     1,1–1,8 % số người trong bảng `players`.
  2. Lỗi lưu vote (Q4): 1 vote helpful được lưu thành 0, nên `helpful > 0` thực ra có nghĩa là có từ 2 vote trở lên; vote
     từ 1.000 trở lên chỉ giữ 3 chữ số cuối, nên giá trị lớn nhất là 999; `posted` có thể là ngày sửa.
  3. Giá Steam là giá **sau khi đã giảm**, không có giá niêm yết (Q1). Vì vậy Q1 lấy giá thường = trung vị giá các ngày
     ngoài sale.
  4. Dữ liệu thiếu và bất thường: 54,2 % thư viện Steam rỗng, 41,9 % người chơi Steam thiếu quốc gia, 55,3 % lượt mở trên
     Steam là mở hàng loạt (từ 5 lượt trong cùng một giây), và 7.570 game PlayStation, 830 game Xbox không có trong `games`.

**Nguồn:** `01_collection_exploration.ipynb`, mục 1.2–1.4 và 3.2.

**Câu có thể bị hỏi:**
- *"Thiên lệch này ảnh hưởng đến kết quả thế nào?"*
  - Q2 và Q3 nói về người săn thành tựu, nên tỉ lệ mở và tỉ lệ quay lại cao hơn người chơi bình thường.
  - Q4 thì nhãn bị nhiễu: một số review "0 vote" thật ra có 1 vote.
  - Vì vậy nhóm so sánh *bên trong* nhóm (trong cùng game, cùng nền tảng) chứ không khẳng định mức tuyệt đối.
- *"Làm sao biết 1 vote bị lưu thành 0?"* Trong 1,2 triệu review không có review nào có `helpful == 1`, trong khi có 98.268
  review có `helpful == 2`. Đọc script thu thập thì thấy lý do: chuỗi "1 person found this helpful" không được parse.

## Slide 6 · Quy trình khám phá dữ liệu

**Người nói:** Minh · **Thời gian:** 1 phút

**Ý chính:** EDA đi theo đúng các bước đề yêu cầu, và chính EDA sinh ra 4 câu hỏi.

**Phân công EDA (dòng trên cùng):** Minh làm 9 bảng phía game, Thiên làm 12 bảng phía người chơi; mục 3 của notebook 01 và
`src/data_loading.py` làm chung.

**Giải thích theo 4 bước:**

1. **Đọc & tối ưu bộ nhớ (mục 2.1):**
   - chọn kiểu dữ liệu gọn cho từng cột qua `src/data_loading.py`; `history` dùng ít hơn 42–47 % bộ nhớ so với mặc định;
   - các bảng đều đọc được vào bộ nhớ (lớn nhất là `history` PlayStation, khoảng 1,6 GB), nên đọc lần lượt từng bảng lớn;
   - chữ review chiếm 94 % bộ nhớ của bảng review (715 MB khi có chữ, 43 MB khi không), nên chỉ đọc khi cần.
2. **Tổng quan & khoá nối (mục 2.2–2.3):**
   - không bảng nào có dòng hay khoá trùng; phát hiện 5.294 bản Steam Playtest (không có giá, bị bỏ ở các phân tích giá);
   - `history` → `achievements` khớp 100 %, nhưng 7.570 game PlayStation và 830 game Xbox không có trong `games`;
   - nếu inner join với `games` sẽ mất 21,6 % lượt mở PlayStation, nên mọi phép nối với `games` là left join và có in số
     dòng trước và sau.
3. **Phân phối & dữ liệu thiếu (mục 2.4–2.7):**
   - outlier kiểm tra bằng IQR và z-score; giá lệch phải mạnh nên dùng trung vị; giá cao như 999,98 USD là thật nên giữ;
   - nhãn thể loại gộp chữ hoa/thường; 55,3 % lượt mở Steam là mở hàng loạt;
   - chỗ thiếu có quy luật: 47.669 tài khoản Steam thiếu ngày tạo, và 97,6 % trong số đó cũng có danh sách bạn rỗng.
4. **Quan hệ giữa các biến → 4 câu hỏi (mục 2.8):**
   - khoảng 60–62 % game Steam nằm dưới giá cao nhất của chính nó trong mùa sale, và sau sale giá không luôn về cũ → Q1;
   - tỉ lệ trophy Gold giảm khi game có nhiều trophy hơn (Spearman −0,67) và khi giá cao hơn (−0,33) → Q2;
   - 35–40 % cặp người chơi–game chỉ kéo dài 1 ngày trở xuống, cần xử lý censoring và mở hàng loạt → Q3;
   - review dài nhận nhiều vote hơn (23,5 % → 65,7 %), tuổi review gần như không ảnh hưởng (Spearman 0,04) → Q4.

**Nguồn:** `01_collection_exploration.ipynb`, mục 2.1–2.8.

**Câu có thể bị hỏi:** *"Outlier xử lý thế nào?"* Nhóm phát hiện outlier bằng IQR và z-score, rồi kiểm tra từng trường
hợp. Giá cao nhất và thư viện rất lớn là dữ liệu thật nên giữ lại. Những gì do script gây ra (1 vote thành 0, ngày mặc định
2008) thì được ghi lại thành giới hạn, hoặc xử lý trong câu hỏi liên quan.

## Slide 7 · Tiền xử lý dữ liệu

**Người nói:** Minh · **Thời gian:** 55 giây

**Ý chính:** Mỗi vấn đề tìm thấy trong EDA dẫn đến một quyết định xử lý cụ thể, có số dòng trước và sau.

**Nguyên tắc chung (dòng trên cùng):** hàm dùng chung ở `src/`; luôn in số dòng trước–sau (`report_rows`); bảng lớn lưu ở
`data/processed/*.parquet`.

| Luồng | Vấn đề | Xử lý | Đầu ra | Nguồn |
| --- | --- | --- | --- | --- |
| 1. Giá Steam (`prices`, `games`) | 4,41 triệu dòng, 20,5 % thiếu USD; 5.294 playtest; không có giá niêm yết | bỏ dòng không có giá USD (−907.148 dòng), chỉ giữ game có giá ở đủ 45 ngày; playtest tự rơi ra vì không bao giờ có giá; giá thường = trung vị ngày ngoài sale | 77.495 game × 45 ngày (110 id không có ngày phát hành) cho Q1 | Q1, mục 5 |
| 2. Trophy PlayStation (`achievements`, `history`) | 19,51 triệu lượt mở, 846.563 trophy; nhiều game ít người; Platinum tự mở | bỏ trophy của game không có người chơi (→ 651.781), giữ game từ 30 người chơi (−490.310), tách Platinum | `ps_trophy_unlock_rates.parquet`: 161.471 trophy / 4.439 game cho Q2 | Q2, mục 5 |
| 3. Hành vi mở khoá (`history`) | 45,5 triệu lượt mở; 55,3 % lượt mở trên Steam là mở hàng loạt; censoring | gộp thành 2.281.898 cặp (người chơi, game); gắn cờ 53.566 cặp có mở hàng loạt (giữ ở kết quả chính, bỏ ra ở kiểm tra độ vững); lọc 2019–2024, đủ 30 ngày, loại cặp đã xong | `history_player_game.parquet` → 853.904 cặp at-risk cho Q3 | nb01 mục 2.3–2.4; Q3 mục 5 |
| 4. Review Steam (`reviews`, `players`) | 1,2 triệu review, chữ rất nặng; 1 vote lưu thành 0; 51 review lỗi ngày; rủi ro leakage | đặc trưng thay cho chữ (số từ, có ký tự ngoài ASCII không); bỏ 51 review đăng trước ngày tạo tài khoản; đếm review trước ngày đăng; lọc 2019–2023 | `steam_review_features.parquet` (1.204.534 dòng) → 673.438 review (31,4 % từ 2 vote) cho Q4 | nb01 mục 2.5; Q4 mục 4 |

**Câu có thể bị hỏi:** *"Vì sao không xoá luôn các cặp mở hàng loạt?"* Vì không chắc chúng là gian lận. Có thể đó là đồng
bộ tài khoản, hoặc game mở nhiều thành tựu cùng lúc. Nên nhóm giữ chúng ở kết quả chính rồi bỏ ra để kiểm tra. Kết quả:
Steam giảm từ 33,6 % xuống 31,9 %, hai nền tảng còn lại gần như không đổi.

## Slide 8 · Bốn câu hỏi nghiên cứu

**Người nói:** Minh · **Thời gian:** 30 giây

**Nói gì:** Đọc tên 4 câu hỏi và người phụ trách (Minh: Q1, Q4; Thiên: Q2, Q3). Nhấn mạnh rằng Q1–Q3 là câu hỏi phân
tích, mỗi câu dùng ít nhất 2 tiêu chí D1–D6 và cả ba câu phủ đủ 6/6; Q4 là câu hỏi ML.

---

## Slide 9 · Q1 · Đặt vấn đề & cách giải quyết

**Người nói:** Minh · **Thời gian:** 1 phút · **Notebook:** `02_analysis_q1.ipynb`, mục 1–6

**Vì sao hỏi (khung dưới trái):** Giá Steam ghi 2 ngày một lần trong 45 ngày và không có giá niêm yết. Biểu đồ sale timeline
cho thấy 2 đợt giảm sâu: Autumn Sale (khoảng 60 %, thiếu ngày trước sale) và Winter Sale (khoảng 62 %, có đủ trước, trong
và sau). EDA so 24/02 với 18/12 thấy 7,7 % game đắt hơn sau sale, nên nghi có tăng giá ngầm.

**3 ý cần trả lời:**

- **Ý A:** bao nhiêu game giảm giá và giảm sâu cỡ nào?
- **Ý B:** game cũ có giảm sâu hơn game mới ở cùng mức giá không?
- **Ý C:** hết sale, giá có quay về như cũ hay tăng lên?

**Cách làm (5 bước trên slide):**

1. **Lọc & xoay bảng (D1, D2):** giữ 77.495 game có giá USD đủ 45 ngày, bỏ playtest; left join `games` lấy ngày phát
   hành.
2. **Tìm đợt sale từ dữ liệu, không giả định ngày:** ngày sale là ngày có hơn 30 % game ở dưới giá cao nhất của chính nó.
   Ngày sale có 59,5–62,5 % game giảm, ngày thường chỉ 3,1–13,8 %, nên mọi ngưỡng trong khoảng 15–55 % đều cho cùng kết
   quả. Chia thành trước sale (7 ngày), Winter Sale (7 ngày, 20/12/2024–1/1/2025) và sau sale (27 ngày). Chỉ Winter Sale
   có dữ liệu cả trước lẫn sau, nên dùng đợt này.
3. **Biến phái sinh (D3):** giá thường = trung vị giá ở 34 ngày ngoài sale; độ sâu giảm = 1 − giá thấp nhất trong sale /
   giá thường.
4. **Ý B, kiểm soát biến gây nhiễu (D4) và độ bất định (D5):** chia 4 mức giá (< 5, 5–10, 10–20, ≥ 20 USD) và 5 nhóm tuổi,
   so tuổi game *trong từng mức giá*, vì game cũ cũng thường là game rẻ; bootstrap 1.000 lần trên game, tính CI 95 %.
5. **Ý C và độ vững (D6):** so trung vị giá trước/sau sale, soát theo từng ngày các game trông như tăng giá, và thử đổi
   trung vị thành giá cao nhất.

## Slide 10 · Q1 · Kết quả 3 ý & kiểm tra độ vững

**Người nói:** Minh · **Thời gian:** 1 phút 05 giây · **Notebook:** `02_analysis_q1.ipynb`, mục 7.2–7.4 và 8

**Ý A:** 62,3 % game (48.313 / 77.495) được giảm giá; trung vị độ sâu 50,5 % (IQR 40–75 %). Độ sâu dồn vào các số tròn:
50 %, 80 %, 20 %, 75 %.

**Ý B (biểu đồ dưới trái):** game > 10 năm được giảm sâu hơn game < 1 năm **26–38 điểm phần trăm ở cả 4 mức giá**:

| Mức giá | Khoảng cách (điểm %) | CI 95 % |
| --- | --- | --- |
| < 5 USD | 26,2 | 24,9–27,5 |
| 5–10 USD | 31,7 | 30,6–32,9 |
| 10–20 USD | 38,2 | 36,9–39,6 |
| ≥ 20 USD | 31,8 | 29,1–34,5 |

Không khoảng nào chứa 0, nên khoảng cách này không phải do ngẫu nhiên.

**Ý C (phát hiện bất ngờ nhất):**

1. **Ban đầu:** so trung vị giá trước và sau sale thì 87,4 % game giữ nguyên giá, nhưng 11,7 % (9.105 game) trông đắt hơn;
   ở EDA, so ngày 24/2 với ngày 18/12, con số là 7,7 %.
2. **Soi theo ngày:**
   - 5.397 game có giá "mới" thực ra đã từng xuất hiện trước sale. Một đợt giảm ngắn giữa hai mùa sale đã kéo trung vị
     trước sale xuống, chứ giá không hề tăng;
   - 3.708 game còn lại có giá cao hơn mọi giá trước sale. Nhưng 3.152 game trong số đó tăng đúng ngày **3/1/2025**, ngày
     đầu tiên sau sale;
   - tỉ lệ giá cũ / giá mới thường là 0,5, 0,2 hoặc 0,1, đúng các mức giảm chuẩn 50, 80, 90 %;
   - 97,9 % số game này rẻ hơn giá mới ở mọi ngày trước sale, ngay từ ngày đầu của dữ liệu. Tức là chúng đang được giảm giá
     từ trước khi dữ liệu bắt đầu, và hết giảm khi sale kết thúc. Ví dụ *Jagged Alliance 2 Gold*: 3,99 USD đến 1/1, rồi
     19,99 USD từ 3/1.
3. **Thực tế:** chỉ **103 game (0,13 %)** tăng dưới 20 %, giống một lần tăng giá niêm yết thật.

**Kiểm tra độ vững (biểu đồ dưới phải, D6):** dùng giá cao nhất thay cho trung vị thì Ý A và B gần như giữ nguyên (62,8 %
game được giảm, trung vị vẫn 50,5 %, độ sâu vẫn tăng theo tuổi: 40, 50, 55, 66, 75 %), còn tỉ lệ "đắt hơn" ở Ý C giảm từ
11,7 % xuống 4,8 %. Với cả hai định nghĩa, game tăng giá thật vẫn là thiểu số.

**Lưu ý khi nói:** "26–38 điểm" là chênh lệch **trung bình** độ sâu giữa game > 10 năm và game < 1 năm, không phải trung vị.
Biểu đồ `q1_depth_by_age_tier.png` cũng vẽ trung bình kèm CI.

**Câu có thể bị hỏi:**
- *"Vì sao bootstrap trung bình mà bảng lại dùng trung vị?"* Độ sâu chỉ nhận vài giá trị tròn (50, 75, 80 %), nên bootstrap
  trung vị cho khoảng tin cậy rộng bằng 0, không có ý nghĩa. Trung vị dùng để mô tả, trung bình dùng để đo độ bất định.
- *"Có chứng minh được đó là hết giảm giá chứ không phải tăng giá không?"* Không chứng minh được cho từng game, vì dữ liệu
  không có giá niêm yết. Đây là giới hạn đã ghi trong notebook. Ba bằng chứng gián tiếp là: ngày tăng giá trùng ngày sau
  sale, tỉ lệ giá đúng các mức giảm chuẩn, và giá thấp ngay từ đầu dữ liệu.
- *"Giá lấy 2 ngày một lần, có bỏ sót gì không?"* Có thể bỏ sót các đợt giảm rất ngắn. Điều này không làm thay đổi kết luận
  về Winter Sale, vì đợt sale kéo dài 7 ngày đo.

## Slide 11 · Q2 · Đặt vấn đề & cách giải quyết

**Người nói:** Thiên · **Thời gian:** 50 giây · **Notebook:** `02_analysis_q2.ipynb`, mục 1–6

**Vì sao hỏi (khung dưới trái, biểu đồ hexbin trên trái):**

- PS5 rẻ nhất (trung vị 6,99 USD) nhưng có nhiều Gold nhất (31 % ở trung vị) (notebook 01, mục 2.8).
- Gộp mọi game: trung vị tỉ lệ mở của Gold (50,0 %) còn cao hơn Bronze (45,9 %), tức Gold trông dễ hơn.
- Game có nhiều Gold thì dễ hơn (Spearman 0,41). Nhóm nghi đây là nghịch lý Simpson.

**Câu hỏi:** Các hạng trophy PlayStation (Bronze, Silver, Gold) có phản ánh độ khó thật không, đo bằng tỉ lệ người chơi mở
được? Trong cùng một game, thứ tự đó có giữ không? Vì sao gộp lại thì Gold trông dễ hơn Bronze?

**Cách làm (4 bước trên slide):**

1. **Định nghĩa (D1, D3):**
   - *người chơi của một game*: số người có ít nhất 1 trophy trong game đó;
   - *tỉ lệ mở* của một trophy = số người mở được / số người chơi của game đó, tính từ 19,5 triệu dòng lịch sử.
2. **Lọc mẫu:** chỉ giữ game có từ 30 người chơi trở lên: còn 4.439 game và 161.471 trophy. Không so Platinum, vì Platinum
   tự mở khi đã có đủ các trophy khác, nên nó đo việc hoàn thành game chứ không đo độ khó của chính nó.
3. **Kiểm soát biến gây nhiễu (D4):** game chính là biến gây nhiễu. Với mỗi game, so trung vị tỉ lệ mở của Gold với Bronze
   *trong game đó* (3.843 game có cả hai hạng).
4. **Bootstrap & độ vững (D5, D6):**
   - bootstrap 2.000 lần **trên game**, không trên trophy, vì các trophy trong cùng một game không độc lập với nhau;
   - đổi ngưỡng số người chơi (30, 50, 100, 300) và tách theo từng đời máy (PS3, PS4, PS5, Vita).

## Slide 12 · Q2 · Kết quả, giải mã & kiểm tra độ vững

**Người nói:** Thiên · **Thời gian:** 55 giây · **Notebook:** `02_analysis_q2.ipynb`, mục 7–8

**Kết quả chính (khung trên trái, D4):**

- **Khi gộp mọi game:** trung vị tỉ lệ mở của Gold là 50,0 %, Bronze là 45,9 %. Gold trông *dễ hơn*.
- **Trong từng game:** Gold khó hơn Bronze ở **83,7 % của 3.843 game** (CI 95 %: 82,6–84,9 %; 6,0 % hoà). Chênh lệch điển
  hình là 11,9 điểm phần trăm.

**Thứ tự 3 hạng & giải mã Simpson (khung trên phải):**

- Trong game: Silver khó hơn Bronze ở 80,4 % game, Gold khó hơn Silver ở 65,3 % game, Gold khó hơn Bronze ở 83,7 % game.
  Gold–Silver là cặp yếu nhất, với 13,3 % hoà.
- Vì sao hai cách nhìn ngược nhau: trung bình, game của một trophy Gold có tỉ lệ mở 62,3 %, game của một trophy Bronze chỉ
  có 44,0 %; game có nhiều Gold thì dễ hơn (Spearman 0,41). Khi gộp lại, độ dễ của game bị lẫn vào so sánh giữa các hạng.

**Kiểm tra độ vững (khung dưới, D6):**

- Đổi ngưỡng 30 → 300 người chơi: kết quả *gộp* đảo chiều ngay ở mốc 50 (trung vị Gold 36,8 % đã thấp hơn Bronze 43,7 %),
  còn kết quả *trong game* vẫn vững ở 81,4–86,0 %.
- Tách PS3, PS4, PS5, Vita: trong game, Gold vẫn khó hơn Bronze ở 78,9–87,1 % game.
- Kết luận: hạng phản ánh độ khó trong cùng một game, không dùng để so giữa hai game.

**Câu có thể bị hỏi:**
- *"Nghịch lý có bền không?"* Kết quả *trong game* rất bền: 78,9–87,1 % ở mọi ngưỡng và mọi đời máy. Còn kết quả *gộp* thì
  không bền: ở ngưỡng 50 người chơi, trung vị Gold (36,8 %) đã thấp hơn Bronze (43,7 %). Vì vậy "Gold trông dễ hơn" là đặc
  điểm của các game ít người chơi. Đây chính là lý do không nên tin vào cách gộp.
- *"Tỉ lệ mở có phải là độ khó không?"* Nó chỉ là proxy. Tỉ lệ mở còn phụ thuộc vào trophy có thể bỏ lỡ, trophy trong DLC
  phải mua thêm, và tuổi của game. Nhóm chưa kiểm soát các yếu tố này (xem slide 18).
- *"Vì sao bootstrap trên game?"* Vì kết luận nói về tỉ lệ game. Các trophy trong cùng một game phụ thuộc nhau, nên nếu
  bootstrap trên trophy thì khoảng tin cậy sẽ hẹp hơn thực tế.

## Slide 13 · Q3 · Đặt vấn đề & cách giải quyết

**Người nói:** Thiên · **Thời gian:** 50 giây · **Notebook:** `02_analysis_q3.ipynb`, mục 1–6

**Vì sao hỏi (khung trái):** ở EDA, 35–40 % cặp người chơi–game chỉ kéo dài 1 ngày trở xuống; 55,3 % lượt mở Steam thuộc
cụm từ 5 lượt trong cùng một giây; censoring và "xong sớm" làm lệch so sánh.

**Câu hỏi (2019–2024):** Bao nhiêu phần trăm cặp (người chơi, game) có thêm thành tựu mới **từ 30 ngày trở lên** sau lần mở
đầu tiên? Ba nền tảng khác nhau thế nào khi đã tính đến số thành tựu của game?

**Định nghĩa cần nói rõ:**

- *Quay lại* = có một lượt mở từ ngày thứ 30 trở đi sau lượt đầu tiên. Nghĩa là "có từng quay lại", không phải "chơi liên
  tục". Biểu đồ trên phải là đường quay lại theo số ngày d (0–365).
- **Censoring:** lịch sử của mỗi nền tảng dừng ở một ngày cố định (Steam 15/12, PlayStation 29/12, Xbox 24/12/2024). Cặp
  nào bắt đầu chưa đủ 30 ngày trước ngày đó thì không thể quan sát được việc quay lại, nên bị loại (5.558 cặp).
- **At risk:** game phải có ít nhất 2 thành tựu, và người chơi chưa mở hết trước ngày 30. Người đã mở hết thì không còn gì
  để quay lại, nên không bị tính là "không quay lại".
- **Khung thời gian:** lượt mở đầu nằm trong 2019–2024, tức 6 năm gần nhất. Các ngày đầu tiên của cả ba nền tảng
  (12–13/9/2008) trông như giá trị mặc định.

**Cách làm (3 bước trên slide):**

1. **Lọc & censoring (D1, D3):** 2.281.898 cặp → **853.904 cặp at-risk** (2019–2024, đủ 30 ngày, loại cặp đã xong).
2. **Kiểm soát quy mô game (D4):** game có nhiều thành tựu thì còn nhiều thứ để mở. So trong từng nhóm quy mô (≤ 20,
   21–50, > 50 thành tựu), rồi chuẩn hoá về **cùng một cơ cấu quy mô** cho cả 3 nền tảng. 53.566 cặp có mở hàng loạt được
   gắn cờ để dùng ở kiểm tra độ vững (D6).
3. **Độ tin cậy (D5, D6):** bootstrap 2.000 lần **trên người chơi**, không trên cặp, vì một người có nhiều cặp không độc
   lập với nhau; 8 cấu hình kiểm tra độ vững.

## Slide 14 · Q3 · Kết quả 30+ ngày & kiểm tra độ vững

**Người nói:** Thiên · **Thời gian:** 55 giây · **Notebook:** `02_analysis_q3.ipynb`, mục 7–8

**Ba thẻ số (trên cùng):**

| Nền tảng | Cặp at-risk | Tỉ lệ quay lại sau 30 ngày | CI 95 % | Cùng cơ cấu quy mô |
| --- | --- | --- | --- | --- |
| Steam | 152.366 | **33,6 %** | 32,9–34,2 | 33,1 % |
| PlayStation | 346.095 | **33,5 %** | 33,0–34,1 | 33,3 % |
| Xbox | 355.443 | **30,7 %** | 29,6–31,7 | 30,9 % |

- Phần lớn người chơi rời đi rất sớm: chỉ 46–55 % còn mở thành tựu sau 5 ngày, và 14–20 % sau 1 năm.
- **Quy mô game quan trọng hơn nền tảng (biểu đồ dưới trái):** từ game nhỏ đến game lớn, tỉ lệ tăng 7 điểm trên Xbox, 13
  điểm trên PlayStation và 16 điểm trên Steam.
- **Khi cho cùng cơ cấu quy mô:**
  - tỉ lệ của mỗi nền tảng thay đổi tối đa 0,5 điểm;
  - Xbox thấp hơn Steam **2,3 điểm** (CI −3,4 đến −1,1);
  - PlayStation và Steam ngang nhau (+0,2, CI −0,6 đến +1,0).

**Kiểm tra độ vững (biểu đồ dưới phải, mục 7.4):**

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

- Xbox thấp nhất ở **7/8 cấu hình**. Ngoại lệ là "giữ mọi cặp": 32,3 % cặp PlayStation đã mở hết thành tựu (Xbox 21,6 %,
  Steam 9,6 %), nên khi tính họ là "không quay lại" thì PlayStation bị kéo xuống mạnh nhất (33,5 % → 24,3 %).
- Thứ tự Steam và PlayStation đổi theo N: sau 7 ngày PlayStation dẫn, sau 90 ngày Steam dẫn. Người chơi PlayStation quay
  lại sớm hơn, người chơi Steam quay lại muộn hơn.

**Câu có thể bị hỏi:**
- *"Không mở thành tựu thì có nghĩa là bỏ game không?"* Không hẳn. Người vẫn chơi nhưng không mở gì thì trông như đã rời
  đi. Vì vậy tỉ lệ này là **cận dưới** của tỉ lệ quay lại.
- *"Vì sao không dùng survival analysis?"* Nhóm xử lý censoring bằng cách loại các cặp quan sát chưa đủ 30 ngày, và vẽ
  đường quay lại theo d. Một mô hình sống sót đầy đủ như Kaplan–Meier, dùng cả các cặp bị cắt, là hướng phát triển ghi ở
  slide 18.
- *"Thời gian theo dõi khác nhau giữa các cặp thì sao?"* Đó là giới hạn đã ghi. Cặp bắt đầu sớm có nhiều thời gian quay
  lại hơn. Vì thế tỉ lệ giảm 3–4 điểm khi chỉ lấy 2021–2024 và tăng khi chỉ lấy cặp theo dõi ≥ 1 năm. So sánh giữa các
  nền tảng ít bị ảnh hưởng, vì ba nền tảng dừng cách nhau khoảng 2 tuần, và Xbox vẫn thấp nhất ở cả hai cấu hình đó.

## Slide 15 · Q4 · Thiết lập bài toán ML

**Người nói:** Minh · **Thời gian:** 1 phút · **Notebook:** `03_ml_question.ipynb`, mục 1–11

**Bài toán & chống leakage (khung trên trái):**

- **Câu hỏi:** tại thời điểm đăng, có đoán được một review Steam sẽ nhận **từ 2 vote helpful trở lên** không? Ngoài độ dài,
  yếu tố nào quyết định?
- **Người dùng kết quả:** một trang review cần xếp hạng review *mới*, trước khi có ai vote.
- **Target** = `helpful > 0`. Vì 1 vote bị lưu thành 0 (slide 5), target này có nghĩa là từ 2 vote trở lên.
- **6 biến có tại lúc đăng:** số từ (`n_words`); có ký tự ngoài ASCII không (`is_ascii`); tuổi tài khoản; tuổi game (review
  đăng trước ngày phát hành, tức early access, được gán tuổi 0); số review tác giả đã viết *trước ngày đăng*; số review game
  đã có *trước ngày đăng*.
- **Loại vì leakage:**
  - `funny`, `awards`: có sau khi đăng;
  - tổng số review của tác giả hoặc game trên toàn dataset: chứa thông tin tương lai;
  - số bạn bè, thư viện, quốc gia, giá: là ảnh chụp năm 2024–2025, không phải trạng thái lúc đăng;
  - các ID: mô hình sẽ học thuộc từng người, từng game.

**Chọn giai đoạn & chia dữ liệu (khung trên giữa, biểu đồ dưới trái):**

- Giữ 2019–2023: 673.438 review, 31,4 % positive.
- **Vì sao chỉ từ 2019:** tỉ lệ có vote là 35–42 % trong 2013–2018, rồi giảm xuống 29–34 % từ 2019. Mô hình học trên các năm
  cũ sẽ học một mức vote không còn đúng.
- **Vì sao bỏ 2024:** dữ liệu thu thập đầu 2025, nên review cuối 2024 chưa kịp nhận vote.
- **Theo thời gian:** train 2019–2022 (529.271 review, 31,0 % positive), test 2023 (144.167 review, 32,9 % positive), test
  chỉ dùng **một lần**.
- **Báo riêng tác giả mới**, chiếm 16,7 % tập test: tác giả không có review nào trong các năm train.

**Mô hình, pipeline & thước đo (khung trên phải):**

- **Baseline:** cho mọi review cùng một điểm (tỉ lệ positive).
- **Logistic Regression:** Pipeline gồm điền trung vị kèm cột cờ thiếu, `log1p`, chuẩn hoá.
- **Gradient Boosting** (`HistGradientBoostingClassifier`).
- Tinh chỉnh bằng `GridSearchCV` với 3 fold theo thứ tự thời gian (`TimeSeriesSplit`) **chỉ trên tập train**.
- **Metric: average precision (AP).** Chỉ khoảng 1/3 review là positive, nên một mô hình luôn đoán "không" vẫn đúng 2/3
  (accuracy cao mà vô dụng). AP đo việc xếp review tốt lên đầu, đúng với nhu cầu của người dùng. Mốc cần vượt là tỉ lệ
  positive.

**Lý do từ EDA & làm sạch (khung dưới phải):** tỉ lệ có vote tăng theo độ dài (23,5 % ở 1–3 từ → 65,7 % ở > 100 từ) và
theo số review của tác giả (Spearman 0,37); bỏ 51 review đăng trước ngày tạo tài khoản.

**Câu có thể bị hỏi:**
- *"Đề gợi ý chia theo nhóm, sao nhóm chia theo thời gian?"* Vì trong thực tế, lịch sử của tác giả đã biết là thông tin hợp
  lệ tại lúc đăng. Rủi ro "học thuộc tác giả" được kiểm tra bằng cách báo AP riêng cho tác giả mới. Chưa chạy GroupKFold
  theo tác giả: đây là điểm có thể bổ sung.
- *"Review 2023 có ít thời gian nhận vote hơn review 2019 không?"* Có. Đây là giới hạn về thời gian tích luỹ vote. Tỉ lệ
  positive năm 2023 (32,9 %) không thấp hơn năm 2019 (32,6 %), nên ảnh hưởng không lớn, nhưng nhóm không đo được trực tiếp.

## Slide 16 · Q4 · Kết quả, diễn giải & phân tích lỗi

**Người nói:** Minh · **Thời gian:** 1 phút · **Notebook:** `03_ml_question.ipynb`, mục 12–15

**Hiệu năng trên test 2023 (khung trên trái, dùng một lần):**

| Mô hình | CV AP (train) | Test AP |
| --- | --- | --- |
| Baseline | 0,307 | 0,329 |
| Logistic Regression (C = 0,01) | 0,642 | 0,640 |
| Gradient Boosting (lr = 0,05, 63 lá) | 0,659 | **0,662** |

- Mô hình tốt nhất có AP khoảng **gấp đôi** baseline.
- Test gần bằng CV (0,662 so với 0,659), nên mô hình không overfit các năm train.

**Diễn giải (khung trên phải, permutation importance trên 20.000 review của tập test):**

| Feature | AP giảm khi xáo trộn |
| --- | --- |
| số review trước đó của tác giả | 0,173 |
| số từ của review | 0,079 |
| có ký tự ngoài ASCII không | 0,028 |
| số review trước đó của game | 0,025 |
| tuổi tài khoản | 0,024 |
| tuổi game | 0,008 |

- **Hướng tác động** (permutation importance không cho biết hướng, nên nhóm xem thêm tỉ lệ):
  - tác giả chưa có review nào: 14,3 % review có từ 2 vote; tác giả có ≥ 100 review: **70,1 %**;
  - tài khoản dưới 1 năm: 14,4 %; trên 8 năm: 39,2 %;
  - review đầu tiên của một game: **64,5 %**; game đã có ≥ 1.000 review: chỉ 17,5 %. Có lẽ vì ít review khác phải cạnh
    tranh.

**Phân tích lỗi (khung dưới):**

- **Tác giả mới:** AP chỉ **0,369** (mốc là 0,181), so với 0,683 ở tác giả đã có lịch sử (mốc 0,359). Không có lịch sử thì
  mô hình gần như chỉ dựa vào độ dài.
- **Game đông review:** AP 0,397 với game có ≥ 1.000 review, so với 0,842 cho review đầu tiên của game.
- **Các lỗi tự tin nhất** phần lớn là review rất ngắn (1–4 từ). Mô hình không đọc được nội dung review, và nhãn "0" vẫn lẫn
  review thật ra có 1 vote.

**Câu có thể bị hỏi:**
- *"Permutation importance có nói nhân quả không?"* Không. Nó chỉ cho biết mô hình *dựa vào* feature nào.
- *"Vì sao không dùng nội dung review?"* Mô hình văn bản nằm ngoài phạm vi môn học. Script thu thập cũng đã xoá định dạng
  của review. Dùng nội dung là hướng phát triển (slide 18).
- *"Review có ký tự ngoài ASCII được vote nhiều hơn (41,0 % so với 26,8 %), vì sao?"* Dữ liệu không đủ để giải thích. Nhóm
  chỉ báo lại đúng những gì quan sát được.

---

## Slide 17 · Key findings

**Người nói:** Thiên · **Thời gian:** 40 giây

Mỗi câu hỏi một khung:

- **Q1 (Minh, ★ bất ngờ nhất):** 62,3 % game giảm (trung vị 50,5 %); game > 10 năm giảm sâu hơn game < 1 năm 26,2–38,2
  điểm; sau sale, 11,7 % trông đắt hơn thực chất là hết giảm giá, chỉ 103 game (0,13 %) tăng giá thật.
- **Q2 (Thiên):** gộp lại thì Gold (50,0 %) trông dễ hơn Bronze (45,9 %) vì Gold nằm ở game dễ hơn (62,3 % so với 44,0 %);
  trong từng game Gold khó hơn ở 83,7 % của 3.843 game, vững qua ngưỡng 30 → 300 người (81,4–86,0 %) và 4 đời máy.
- **Q3 (Thiên):** khoảng 1/3 quay lại sau 30 ngày (33,6 / 33,5 / 30,7 %); quy mô game quan trọng hơn nền tảng (+7–16 điểm);
  Xbox thấp hơn Steam khoảng 2,3 điểm, thấp nhất ở 7/8 phép thử.
- **Q4 (Minh):** AP 0,662 so với 0,329 (CV 0,659) trên 144.167 review 2023; lịch sử tác giả là tín hiệu mạnh nhất (0,173 so
  với 0,079 của độ dài; 14,3 % → 70,1 %); tác giả mới khó đoán (0,369).

**Thông điệp chung (khung dưới):** kết quả gộp dễ đánh lừa (tưởng tăng giá, tưởng Gold dễ hơn Bronze); kiểm soát biến gây
nhiễu (D4) và kiểm tra độ vững (D6) giúp chạm tới bản chất.

## Slide 18 · Hạn chế & hướng phát triển

**Người nói:** Thiên · **Thời gian:** 40 giây

| Nhóm | Nội dung |
| --- | --- |
| Hạn chế dữ liệu | mẫu hành vi chỉ khoảng 5.000 người mỗi nền tảng, lấy từ bảng xếp hạng săn thành tựu; 10,3 % cặp Steam có mở hàng loạt; giá Steam US là giá sau giảm, không có giá niêm yết; 1 vote helpful lưu thành 0, vote từ 1.000 chỉ giữ 3 chữ số cuối |
| Hạn chế phương pháp | Q1: chỉ một đợt Winter Sale ở cửa hàng US; giá nền là trung vị ngoài sale nên game giảm suốt kỳ bị nhiễu · Q2: tỉ lệ mở chỉ là proxy của độ khó (lẫn DLC, trophy có thể bỏ lỡ); 5.969 game không có thông tin đời máy · Q3: đo quay lại qua thành tựu nên là cận dưới; PlayStation đổi từ 33,5 % xuống 24,3 % khi tính cặp đã xong là "không quay lại" · Q4: chưa đọc nội dung review; permutation importance không phải nhân quả; tác giả mới AP thấp (0,369 so với 0,683) |
| Hướng phát triển | Q1: thêm đợt sale, thêm khu vực (dữ liệu có EUR, GBP, JPY), giá niêm yết · Q2: kiểm soát trophy DLC, trophy có thể bỏ lỡ và tuổi game; kiểm chứng với điểm achievement của Xbox · Q3: survival curve đầy đủ (Kaplan–Meier) dùng cả cặp bị cắt, kiểm soát thể loại và cohort · Q4: dùng nội dung review để hỗ trợ tác giả mới; thử test trên 2024 và chia theo tác giả |

## Slide 19 · Bài học rút ra

**Người nói:** Thiên · **Thời gian:** 35 giây

Mỗi bài học gắn với một ví dụ cụ thể trong dự án:

1. **Hiểu dữ liệu & đọc code thu thập:** nhờ đọc code mới biết 1 vote bị lưu thành 0, vote từ 1.000 chỉ giữ 3 chữ số cuối và
   giá Steam là giá sau giảm (Q1, Q4); biết bối cảnh mẫu (khoảng 5.000 người từ bảng xếp hạng) và 3 nền tảng dừng ở các
   ngày khác nhau trong tháng 12/2024.
2. **Tư duy phân tích & kiểm chứng độ vững:** kết quả gộp có thể đảo chiều (Q2: đổi ngưỡng 30 → 50 là đảo); chỉ đổi một
   định nghĩa mà con số đổi từ 11,7 % thành 4,8 % (Q1); 7 ngày và 90 ngày đổi thứ tự Steam–PlayStation (Q3); bootstrap
   theo đúng đơn vị độc lập (game, người chơi).
3. **Mô hình trung thực & dữ liệu lớn:** không dùng thông tin tương lai, chia theo thời gian, báo riêng tác giả mới, dùng AP
   (Q4); với 4 GB / 45,5 triệu dòng thì chọn kiểu dữ liệu gọn, đọc từng bảng, lưu bảng trung gian dạng parquet.
4. **Tái lập, làm việc nhóm & dùng AI có kiểm chứng:** môi trường conda có ghi version, in số dòng trước–sau
   (`report_rows`), chạy lại từ kernel sạch; làm việc qua nhánh & Pull Request; mọi lần dùng AI ghi trong `LLM_USAGE.md`,
   nhóm tự chạy lại và kiểm chứng số liệu.

## Slide 20 · Cảm ơn & Q&A

**Người nói:** Thiên · **Thời gian:** 20 giây

Mọi thứ nằm trong repo `github.com/minhnguyen1210/Gaming-Profiles`: 6 notebook, chạy theo thứ tự 01 → 04. README có lệnh
tải dữ liệu (Kaggle, phiên bản 1) và cách tạo môi trường. Mời thầy và các bạn đặt câu hỏi; cả hai cùng trả lời.

---

## Phụ lục A · Thuật ngữ cần giải thích được

| Thuật ngữ | Giải thích ngắn | Dùng ở |
| --- | --- | --- |
| Điểm phần trăm (pp) | hiệu của hai tỉ lệ: 75 % − 40 % = 35 điểm, không phải 35 % | Q1, Q2, Q3 |
| Bootstrap | lấy mẫu lại có hoàn lại nhiều lần để ước lượng độ dao động của một con số; lấy mẫu lại theo *đơn vị độc lập* (game, người chơi) | Q1, Q2, Q3 |
| Khoảng tin cậy 95 % | khoảng từ phân vị 2,5 đến 97,5 của các lần bootstrap | Q1, Q2, Q3 |
| Biến gây nhiễu / D4 | biến ảnh hưởng đến cả hai phía của phép so sánh (tuổi game và mức giá; game và hạng trophy; quy mô game và nền tảng) | Q1, Q2, Q3 |
| Nghịch lý Simpson | xu hướng đúng trong từng nhóm nhưng đảo chiều khi gộp các nhóm | Q2 |
| Censoring | không quan sát được kết quả vì dữ liệu dừng trước khi kết quả kịp xảy ra | Q3 |
| At risk | những cặp còn có khả năng quay lại (chưa mở hết thành tựu) | Q3 |
| Leakage | dùng thông tin chưa có tại thời điểm dự đoán | Q4 |
| Average precision | diện tích dưới đường precision–recall; mốc ngẫu nhiên bằng tỉ lệ positive | Q4 |
| Permutation importance | xáo trộn một feature rồi đo AP giảm bao nhiêu | Q4 |

## Phụ lục B · Câu hỏi chéo (đề cho phép hỏi bất kỳ ai về bất kỳ phần nào)

**Thiên cần trả lời được về Q1 và Q4:**

- Đợt sale được tìm như thế nào? Ngưỡng 30 % trên tỉ lệ game dưới giá cao nhất của chính nó.
- Vì sao 11,7 % trở thành 0,13 %? Xem slide 10.
- Vì sao dùng AP chứ không dùng accuracy? Lớp positive chỉ chiếm khoảng 1/3.
- Leakage nào đã bị loại? `funny`, `awards`, tổng số review toàn dataset, các ảnh chụp 2024–2025.

**Minh cần trả lời được về Q2 và Q3:**

- Vì sao gộp lại thì Gold trông dễ? Gold nằm trong game dễ hơn (62,3 % so với 44,0 %).
- Vì sao bootstrap trên game (Q2) và trên người chơi (Q3)? Vì đó là các đơn vị độc lập.
- Censoring xử lý thế nào? Loại cặp quan sát chưa đủ 30 ngày.
- "Cùng cơ cấu quy mô" là gì? Lấy trung bình tỉ lệ của từng nhóm quy mô theo cùng một bộ trọng số (13,1 % / 48,3 % / 38,6 %).

## Phụ lục C · Hình trong `reports/figures` theo từng slide

| Slide | Hình đang dùng |
| --- | --- |
| 5 · Thu thập | `collect_gamestatshub_pipeline.png` |
| 9 · Q1 đặt vấn đề | `q1_sale_timeline.png` |
| 10 · Q1 kết quả | `q1_depth_by_age_tier.png`, `q1_after_sale.png` |
| 11 · Q2 đặt vấn đề | `q2_gold_share_vs_game_ease.png` |
| 12 · Q2 kết quả | `q2_pooled_vs_within_game.png`, `q2_grade_ordering_ci.png`, `q2_robustness_threshold.png` |
| 13 · Q3 đặt vấn đề | `q3_return_curve.png` |
| 14 · Q3 kết quả | `q3_return_by_game_size.png`, `q3_robustness.png` |
| 15 · Q4 thiết lập | `q4_target_by_year.png` |
| 16 · Q4 kết quả | `q4_pr_curves.png`, `q4_permutation_importance.png`, `q4_errors_by_group.png` |
