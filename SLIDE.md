# Thuyết minh slide: Gaming Profiles 2025

Tài liệu đi kèm bộ slide của Nhóm 11 (CSC17104, FIT · HCMUS). Bản Canva có 18 slide, bản PDF nộp kèm là `slides.pdf`.
Với mỗi slide, tài liệu ghi lại:

- ai trình bày;
- slide muốn nói điều gì;
- giải thích chi tiết;
- con số lấy ở mục nào của notebook nào;
- những câu giảng viên có thể hỏi.

Mọi con số dưới đây đều lấy từ output của notebook trong repo. Nếu có chỗ không khớp với notebook, notebook là nguồn đúng.

## Tổng quan

| | |
| --- | --- |
| Thời lượng | 15 phút trình bày + 10 phút hỏi đáp (đề, mục 5) |
| Thành viên | Nguyễn Hữu Gia Minh (24127078): Q1, Q4, EDA phía game · Cao Tiến Thiên (24127122): Q2, Q3, EDA phía người chơi |
| Mạch trình bày | dữ liệu đến từ đâu và lệch thế nào → khám phá → 4 câu hỏi, mỗi câu: câu hỏi, cách làm, kết quả, vì sao tin được → hạn chế → bài học |
| Nguyên tắc | Kể câu chuyện của dữ liệu, không đọc code. Mỗi người trình bày câu hỏi của mình. Cả hai phải trả lời được câu hỏi về phần của người kia. |

### Phân chia thời gian (đề xuất)

| Slide | Nội dung | Người nói | Thời gian |
| --- | --- | --- | --- |
| 1–3 | Mở đầu, nội dung, thành viên | Minh | 0:45 |
| 4–5 | Dataset, thu thập & thiên lệch | Thiên | 1:30 |
| 6–7 | Khám phá & tiền xử lý | Minh (phía game) + Thiên (phía người chơi) | 1:45 |
| 8 | Bốn câu hỏi | Minh | 0:30 |
| 9–10 | Q1 · Steam Winter Sale | Minh | 2:30 |
| 11 | Q2 · Hạng trophy | Thiên | 2:00 |
| 12 | Q3 · Người chơi quay lại | Thiên | 2:00 |
| 13–14 | Q4 · Dự đoán review | Minh | 2:30 |
| 15 | Key findings | mỗi người nói câu của mình | 0:45 |
| 16–17 | Hạn chế, bài học | Thiên | 0:45 |
| 18 | Cảm ơn & Q&A | cả nhóm | 0:15 |
| | **Tổng** | | **15:15**: cắt bớt ở slide 6–7 nếu bị quá giờ |

---

## Slide 1 · Gaming Profiles 2025

**Người nói:** Minh · **Thời gian:** 15 giây

**Nói gì:** Nhóm 11 phân tích dữ liệu thật về giá game, thành tựu và review trên Steam, PlayStation và Xbox. Dữ liệu được thu thập từ cuối 2024 đến đầu 2025.

## Slide 2 · Nội dung trình bày

**Người nói:** Minh · **Thời gian:** 10 giây

**Nói gì:** Giới thiệu thứ tự trình bày: dữ liệu và thiên lệch của nó, EDA, bốn câu hỏi, rồi hạn chế và bài học. Không đọc từng dòng.

## Slide 3 · Thành viên & phân công

**Người nói:** Minh · **Thời gian:** 20 giây

**Nói gì:**

- Minh làm Q1 (giá Steam) và Q4 (mô hình ML), cùng phần EDA phía game (giá, catalogue, review).
- Thiên làm Q2 (trophy PlayStation) và Q3 (người chơi quay lại), cùng phần EDA phía người chơi (lịch sử mở thành tựu, hồ sơ).
- Cả nhóm cùng làm phần thu thập dữ liệu, notebook tổng kết, slides và review chéo bằng pull request trên GitHub.

**Câu có thể bị hỏi:** *"Ai review code của ai?"* Mỗi thay đổi đi qua một pull request, và người còn lại đọc rồi góp ý trước khi merge. Lịch sử nằm trong tab Pull requests của repo.

---

## Slide 4 · Giới thiệu dataset

**Người nói:** Thiên · **Thời gian:** 45 giây

**Ý chính:** Đây là dữ liệu hành vi thật, đủ lớn và có thời gian, không phải một bảng khảo sát.

**Giải thích:**

- **Gaming Profiles 2025**, Kaggle, tác giả Artyom Kruglov (dự án GameStatsHub), phiên bản 1, giấy phép CC0.
- 21 bảng CSV, khoảng 4 GB, khoảng 56,4 triệu dòng, trên 3 nền tảng. Mỗi nền tảng có:
  - catalogue game và danh sách thành tựu/trophy;
  - giá theo ngày;
  - hồ sơ người chơi và thư viện game;
  - lịch sử mở thành tựu.
- Steam có thêm review và danh sách bạn bè.
- Phần nhóm dùng nhiều nhất:
  - 45,5 triệu lượt mở thành tựu có thời điểm (2008–2024), cho Q2 và Q3;
  - giá Steam mỗi 2 ngày, 45 ngày từ 28/11/2024 đến 24/2/2025, đi qua 2 đợt sale, cho Q1;
  - khoảng 1,2 triệu review Steam, cho Q4.

**Nguồn:** `01_collection_exploration.ipynb`, mục 1 và 2.1; README, mục Dataset.

**Câu có thể bị hỏi:**
- *"Vì sao chọn dataset này?"* Vì có cả ba loại dữ liệu trong một bộ: giá theo thời gian, hành vi người chơi có thời điểm, và review có nhãn sẵn (số vote helpful). Nhờ vậy đủ cho cả câu hỏi phân tích lẫn câu hỏi ML.
- *"CC0 nghĩa là gì?"* Là public domain: được dùng, sửa và chia sẻ mà không bắt buộc ghi nguồn. Nhóm vẫn ghi nguồn trong README.

## Slide 5 · Thu thập dữ liệu & thiên lệch

**Người nói:** Thiên · **Thời gian:** 45 giây

**Ý chính:** Mọi kết luận chỉ đúng cho *nhóm người chơi có trong dữ liệu*, không cho mọi game thủ.

**Giải thích:**

- **Nguồn gốc:** tác giả dataset viết script scraping và gọi API:
  - Steam Web API và Steam Store cho Steam;
  - Exophase cho game, bảng xếp hạng và lịch sử người chơi của PlayStation và Xbox;
  - TrueTrophies và TrueAchievements để bù thông tin game console còn thiếu;
  - PSPrices cho giá console.
- **Người chơi không được chọn ngẫu nhiên:**
  - PlayStation và Xbox: lấy từ leaderboard của Exophase, tức những người săn thành tựu chuyên nghiệp;
  - Steam: lấy bằng snowball sampling theo danh sách bạn bè, nên nghiêng về người có hồ sơ công khai và nhiều kết nối.
- **Mẫu hành vi nhỏ:** chỉ 4.838 người Steam, 5.000 người PlayStation và 4.984 người Xbox có lịch sử mở thành tựu, tức 1,1–1,8 % số người trong bảng `players`.
- **Lỗi do script thu thập** (nhóm phát hiện khi đọc code thu thập):
  - 1 vote helpful được lưu thành 0, nên `helpful > 0` thực ra có nghĩa là có từ 2 vote trở lên;
  - số vote từ 1.000 trở lên chỉ giữ lại 3 chữ số cuối, nên giá trị lớn nhất là 999;
  - giá Steam là giá **sau khi đã giảm**, nên dữ liệu không có giá niêm yết.

**Nguồn:** `01_collection_exploration.ipynb`, mục 1.2–1.4.

**Câu có thể bị hỏi:**
- *"Thiên lệch này ảnh hưởng đến kết quả thế nào?"*
  - Q2 và Q3 nói về người săn thành tựu, nên tỉ lệ mở và tỉ lệ quay lại cao hơn người chơi bình thường.
  - Q4 thì nhãn bị nhiễu: một số review "0 vote" thật ra có 1 vote.
  - Vì vậy nhóm so sánh *bên trong* nhóm (trong cùng game, cùng nền tảng) chứ không khẳng định mức tuyệt đối.
- *"Làm sao biết 1 vote bị lưu thành 0?"* Trong 1,2 triệu review không có review nào có `helpful == 1`, trong khi có 98.268 review có `helpful == 2`. Đọc script thu thập thì thấy lý do: chuỗi "1 person found this helpful" không được parse.

## Slide 6 · Quy trình khám phá dữ liệu

**Người nói:** Minh (bước 1–2, phía game) và Thiên (bước 3–4, phía người chơi) · **Thời gian:** 1 phút

**Ý chính:** EDA đi theo đúng các bước đề yêu cầu, và chính EDA sinh ra 4 câu hỏi.

**Giải thích:**

1. **Đọc dữ liệu:** chọn kiểu dữ liệu gọn cho từng cột, vì 4 GB không đọc thẳng được. Chữ review chiếm 94 % bộ nhớ của bảng review (715 MB khi có chữ, 43 MB khi không), nên chỉ đọc khi cần.
2. **Tổng quan & nối bảng:**
   - xác định một dòng là gì, ý nghĩa từng cột và khoá nối;
   - phát hiện 7.570 game PlayStation và 830 game Xbox có trong `achievements` và `prices` nhưng không có trong `games`, tức phần export bị thiếu. Mọi phép nối đều là left join và có in số dòng trước và sau.
3. **Thời gian, cột số, cột phân loại, dữ liệu thiếu:**
   - xem phân phối và giá trị lạ (ví dụ giá USD 999,98 là thật, không phải lỗi);
   - kiểm tra chỗ thiếu có theo quy luật không. Ví dụ, người chơi Steam thiếu ngày tạo tài khoản cũng hay thiếu quốc gia và có danh sách bạn rỗng.
4. **Quan hệ giữa các biến → 4 câu hỏi:**
   - khoảng 60 % game Steam nằm dưới giá cao nhất của chính nó trong mùa sale, nên sinh ra Q1;
   - tỉ lệ trophy Gold khác nhau giữa các game, nên sinh ra Q2;
   - phần lớn người chơi ngừng mở thành tựu sớm, nên sinh ra Q3;
   - review dài nhận nhiều vote hơn, nên sinh ra Q4.

**Nguồn:** `01_collection_exploration.ipynb`, mục 2.1–2.8.

**Câu có thể bị hỏi:** *"Outlier xử lý thế nào?"* Nhóm phát hiện outlier bằng IQR và z-score, rồi kiểm tra từng trường hợp. Giá cao nhất và thư viện rất lớn là dữ liệu thật nên giữ lại. Những gì do script gây ra (1 vote thành 0, ngày mặc định 2008) thì được ghi lại thành giới hạn, hoặc xử lý trong câu hỏi liên quan.

## Slide 7 · Tiền xử lý dữ liệu

**Người nói:** Minh (dòng 1 và 3) và Thiên (dòng 2) · **Thời gian:** 45 giây

**Ý chính:** Mỗi vấn đề tìm thấy trong EDA dẫn đến một quyết định xử lý cụ thể, có số dòng trước và sau.

| Vấn đề | Xử lý | Kết quả | Nguồn |
| --- | --- | --- | --- |
| 5.294 playtest không có giá; nhiều dòng giá thiếu USD | bỏ dòng không có giá USD (−907.148 dòng), chỉ giữ game có giá ở đủ 45 ngày; playtest tự rơi ra vì không bao giờ có giá | 77.495 game cho Q1 | Q1, mục 5 |
| 45,5 triệu lượt mở; 55,3 % lượt mở trên Steam nằm trong nhóm từ 5 lượt trở lên cùng một giây (mở hàng loạt) | gộp thành 2.281.898 cặp (người chơi, game); gắn cờ 53.566 cặp có mở hàng loạt; vẫn giữ trong phân tích chính, bỏ ra ở phần kiểm tra độ vững | dữ liệu cho Q3 | nb01 mục 2.3–2.4; Q3 mục 5 |
| review: 1 vote lưu thành 0, phần chữ rất nặng | 1.204.534 review → đặc trưng (số từ, có ký tự ngoài ASCII không), không dùng phần chữ | dữ liệu cho Q4 | nb01 mục 2.5; Q4 mục 4 |

**Câu có thể bị hỏi:** *"Vì sao không xoá luôn các cặp mở hàng loạt?"* Vì không chắc chúng là gian lận. Có thể đó là đồng bộ tài khoản, hoặc game mở nhiều thành tựu cùng lúc. Nên nhóm giữ chúng ở kết quả chính rồi bỏ ra để kiểm tra. Kết quả: Steam giảm từ 33,6 % xuống 31,9 %, hai nền tảng còn lại gần như không đổi.

## Slide 8 · Bốn câu hỏi nghiên cứu

**Người nói:** Minh · **Thời gian:** 30 giây

**Nói gì:** Đọc tên 4 câu hỏi. Nhấn mạnh rằng Q1–Q3 là câu hỏi phân tích, mỗi câu dùng ít nhất 2 tiêu chí chiều sâu D1–D6, còn Q4 là câu hỏi ML. Mỗi câu hỏi có một người phụ trách, đã ghi ở slide 3.

---

## Slide 9 · Q1 · Steam Winter Sale 2024

**Người nói:** Minh · **Thời gian:** 1 phút 15 giây · **Notebook:** `02_analysis_q1.ipynb`

**Câu hỏi:** Trong Steam Winter Sale 2024 (20/12/2024–1/1/2025, giá cửa hàng US):

- giảm giá sâu tới đâu?
- độ sâu thay đổi thế nào theo tuổi game và mức giá thường?
- sau sale giá có quay về như cũ không?

**Cách làm:**

- **Tìm đợt sale từ dữ liệu, không giả định ngày.** Một ngày được tính là ngày sale nếu hơn 30 % game ở dưới giá cao nhất của chính nó. Ngày sale có 59,5–62,5 % game giảm, ngày thường chỉ 3,1–13,8 %, nên mọi ngưỡng trong khoảng 15–55 % đều cho cùng kết quả. Tìm được 2 đợt: Autumn Sale và Winter Sale. Chỉ Winter Sale có dữ liệu cả trước lẫn sau, nên dùng đợt này.
- **Giá thường** là trung vị giá ở các ngày ngoài sale. **Độ sâu giảm giá** = 1 − giá thấp nhất trong sale / giá thường.
- **Kiểm soát biến gây nhiễu (D4):** so các nhóm tuổi game *trong từng mức giá* (< 5, 5–10, 10–20, ≥ 20 USD), vì game cũ cũng thường là game rẻ.
- **Độ bất định (D5):** bootstrap 1.000 lần trên game, tính khoảng tin cậy 95 % của khoảng cách giữa game > 10 năm và game < 1 năm.

**Kết quả trên slide:**

- 62,3 % game (48.313 / 77.495) được giảm giá; trung vị độ sâu 50,5 % (IQR 40–75 %). Độ sâu dồn vào các số tròn: 50 %, 80 %, 20 %, 75 %.
- Game > 10 năm được giảm sâu hơn game < 1 năm **26–38 điểm phần trăm ở cả 4 mức giá**:

| Mức giá | Khoảng cách (điểm %) | CI 95 % |
| --- | --- | --- |
| < 5 USD | 26,2 | 24,9–27,5 |
| 5–10 USD | 31,7 | 30,6–32,9 |
| 10–20 USD | 38,2 | 36,9–39,6 |
| ≥ 20 USD | 31,8 | 29,1–34,5 |

  Không khoảng nào chứa 0, nên khoảng cách này không phải do ngẫu nhiên.

**Lưu ý khi nói:** "26–38 điểm" là chênh lệch **trung bình** độ sâu giữa game > 10 năm và game < 1 năm, không phải trung vị. Biểu đồ trên slide (`q1_depth_by_age_tier.png`) cũng vẽ trung bình kèm CI.

**Câu có thể bị hỏi:**
- *"Vì sao bootstrap trung bình mà bảng lại dùng trung vị?"* Độ sâu chỉ nhận vài giá trị tròn (50, 75, 80 %), nên bootstrap trung vị cho khoảng tin cậy rộng bằng 0, không có ý nghĩa. Trung vị dùng để mô tả, trung bình dùng để đo độ bất định.
- *"Giá thường tính bằng trung vị, nếu đổi cách tính thì sao?"* Đã kiểm tra ở mục 7.4 (D6). Dùng giá cao nhất thay cho trung vị thì 62,8 % game được giảm (so với 62,3 %), trung vị vẫn là 50,5 %, và độ sâu vẫn tăng theo tuổi (40, 50, 55, 66, 75 %).

## Slide 10 · Q1 · Phát hiện bất ngờ nhất

**Người nói:** Minh · **Thời gian:** 1 phút 15 giây · **Notebook:** `02_analysis_q1.ipynb`, mục 7.3–7.4

**Ý chính:** Thoạt nhìn tưởng nhiều game tăng giá sau sale, nhưng kiểm tra kỹ thì hầu như không có.

**Giải thích theo từng ô trên slide:**

1. **Ban đầu:**
   - so trung vị giá trước và sau sale thì 11,7 % game (9.105 game) trông đắt hơn;
   - ở EDA, so ngày 24/2 với ngày 18/12, con số là 7,7 %.
2. **Kiểm tra theo ngày:**
   - 5.397 game có giá "mới" thực ra đã từng xuất hiện trước sale. Một đợt giảm ngắn giữa hai mùa sale đã kéo trung vị trước sale xuống, chứ giá không hề tăng;
   - 3.708 game còn lại có giá cao hơn mọi giá trước sale. Nhưng 3.152 game trong số đó tăng đúng ngày **3/1/2025**, ngày đầu tiên sau sale;
   - tỉ lệ giá cũ / giá mới thường là 0,5, 0,2 hoặc 0,1, đúng các mức giảm chuẩn 50, 80, 90 %;
   - 97,9 % số game này rẻ hơn giá mới ở mọi ngày trước sale, ngay từ ngày đầu của dữ liệu. Tức là chúng đang được giảm giá từ trước khi dữ liệu bắt đầu, và hết giảm khi sale kết thúc. Ví dụ *Jagged Alliance 2 Gold*: 3,99 USD đến 1/1, rồi 19,99 USD từ 3/1.
3. **Thực tế:**
   - 87,4 % game giữ nguyên giá;
   - chỉ **103 game (0,13 %)** tăng dưới 20 %, giống một lần tăng giá niêm yết thật.
4. **Vì sao tin được (D6):**
   - đổi định nghĩa giá trước sale từ trung vị sang giá cao nhất thì tỉ lệ "đắt hơn" giảm từ 11,7 % xuống 4,8 %;
   - với cả hai định nghĩa, game tăng giá thật vẫn là thiểu số.

**Hình gợi ý cho slide này:** `reports/figures/q1_after_sale.png` (11,7 % → 4,8 % theo hai định nghĩa).

**Câu có thể bị hỏi:**
- *"Có chứng minh được đó là hết giảm giá chứ không phải tăng giá không?"* Không chứng minh được cho từng game, vì dữ liệu không có giá niêm yết. Đây là giới hạn đã ghi trong notebook. Ba bằng chứng gián tiếp là: ngày tăng giá trùng ngày sau sale, tỉ lệ giá đúng các mức giảm chuẩn, và giá thấp ngay từ đầu dữ liệu.
- *"Giá lấy 2 ngày một lần, có bỏ sót gì không?"* Có thể bỏ sót các đợt giảm rất ngắn. Điều này không làm thay đổi kết luận về Winter Sale, vì đợt sale kéo dài 7 ngày đo.

## Slide 11 · Q2 · Hạng trophy có phản ánh độ khó?

**Người nói:** Thiên · **Thời gian:** 2 phút · **Notebook:** `02_analysis_q2.ipynb`

**Câu hỏi:** Các hạng trophy PlayStation (Bronze, Silver, Gold) có phản ánh độ khó thật không, đo bằng tỉ lệ người chơi mở được? Nếu gộp mọi game thì Gold trông dễ ngang hoặc dễ hơn Bronze. Điều đó có đúng trong từng game không?

**Định nghĩa:**

- *Người chơi của một game*: số người có ít nhất 1 trophy trong game đó.
- *Tỉ lệ mở* của một trophy = số người mở được / số người chơi của game đó.
- Chỉ giữ game có từ 30 người chơi trở lên: còn 4.439 game và 161.471 trophy.
- Không so Platinum, vì Platinum tự mở khi đã có đủ các trophy khác, nên nó đo việc hoàn thành game chứ không đo độ khó của chính nó.

**Cách làm (ba ý bên trái slide):**

1. **Tỉ lệ mở trophy:** tính cho từng trophy từ 19,5 triệu dòng lịch sử.
2. **So trong một game (D4):** game chính là biến gây nhiễu. Với mỗi game, so trung vị tỉ lệ mở của Gold với Bronze *trong game đó*.
3. **Bootstrap & độ vững (D5, D6):**
   - bootstrap 2.000 lần **trên game**, không trên trophy, vì các trophy trong cùng một game không độc lập với nhau;
   - đổi ngưỡng số người chơi (30, 50, 100, 300) và tách theo từng đời máy (PS3, PS4, PS5, Vita).

**Kết quả:**

- **Khi gộp mọi game:** trung vị tỉ lệ mở của Gold là 50,0 %, Bronze là 45,9 %. Gold trông *dễ hơn*.
- **Trong từng game:** Gold khó hơn Bronze ở **83,7 % của 3.843 game** (CI 95 %: 82,6–84,9 %; 6,0 % hoà). Chênh lệch điển hình là 11,9 điểm phần trăm.
- **Vì sao hai cách nhìn ngược nhau (nghịch lý Simpson):**
  - trophy Gold nằm trong những game dễ hơn: game chứa một trophy Gold có tỉ lệ mở trung bình 62,3 %, game chứa một trophy Bronze chỉ có 44,0 %;
  - game có nhiều Gold thì dễ hơn (tương quan Spearman 0,41);
  - khi gộp lại, độ dễ của game bị lẫn vào so sánh giữa các hạng.
- **Cả thứ tự Bronze → Silver → Gold đều đúng trong game:** Silver khó hơn Bronze ở 80,4 % game, Gold khó hơn Silver ở 65,3 % game. Gold–Silver là cặp yếu nhất, với 13,3 % hoà.

**Hình gợi ý thêm:** `reports/figures/q2_grade_ordering_ci.png` (ba cặp hạng, có CI, so với mốc 50 %).

**Câu có thể bị hỏi:**
- *"Nghịch lý có bền không?"* Kết quả *trong game* rất bền: 78,9–87,1 % ở mọi ngưỡng và mọi đời máy. Còn kết quả *gộp* thì không bền: ở ngưỡng 50 người chơi, trung vị Gold (36,8 %) đã thấp hơn Bronze (43,7 %). Vì vậy "Gold trông dễ hơn" là đặc điểm của các game ít người chơi. Đây chính là lý do không nên tin vào cách gộp.
- *"Tỉ lệ mở có phải là độ khó không?"* Nó chỉ là proxy. Tỉ lệ mở còn phụ thuộc vào trophy có thể bỏ lỡ, trophy trong DLC phải mua thêm, và tuổi của game. Nhóm chưa kiểm soát các yếu tố này (xem slide 16).
- *"Vì sao bootstrap trên game?"* Vì kết luận nói về tỉ lệ game. Các trophy trong cùng một game phụ thuộc nhau, nên nếu bootstrap trên trophy thì khoảng tin cậy sẽ hẹp hơn thực tế.

## Slide 12 · Q3 · Người chơi có quay lại game?

**Người nói:** Thiên · **Thời gian:** 2 phút · **Notebook:** `02_analysis_q3.ipynb`

**Câu hỏi:** Bao nhiêu phần trăm cặp (người chơi, game) có thêm thành tựu mới **từ 30 ngày trở lên** sau lần mở đầu tiên? Ba nền tảng khác nhau thế nào khi đã tính đến số thành tựu của game?

**Định nghĩa cần nói rõ:**

- *Quay lại* = có một lượt mở từ ngày thứ 30 trở đi sau lượt đầu tiên. Nghĩa là "có từng quay lại", không phải "chơi liên tục".
- **Censoring:** lịch sử của mỗi nền tảng dừng ở một ngày cố định (Steam 15/12, PlayStation 29/12, Xbox 24/12/2024). Cặp nào bắt đầu chưa đủ 30 ngày trước ngày đó thì không thể quan sát được việc quay lại, nên bị loại (5.558 cặp).
- **At risk:** game phải có ít nhất 2 thành tựu, và người chơi chưa mở hết trước ngày 30. Người đã mở hết thì không còn gì để quay lại, nên không bị tính là "không quay lại".
- **Khung thời gian:** lượt mở đầu nằm trong 2019–2024, tức 6 năm gần nhất. Các ngày đầu tiên của cả ba nền tảng (12–13/9/2008) trông như giá trị mặc định.
- Từ 2.281.898 cặp còn lại **853.904 cặp**.

**Cách làm:**

1. **Đường quay lại:** tỉ lệ cặp có lượt mở sau d ngày, với d từ 0 đến 365. Đường này cho thấy người chơi rời đi khi nào.
2. **Kiểm soát quy mô game (D4):** game có nhiều thành tựu thì còn nhiều thứ để mở. So trong từng nhóm quy mô (≤ 20, 21–50, > 50 thành tựu), rồi chuẩn hoá về **cùng một cơ cấu quy mô** cho cả 3 nền tảng.
3. **Bootstrap trên người chơi (D5):** 2.000 lần. Resample người chứ không resample cặp, vì một người có nhiều cặp không độc lập với nhau.
4. **Kiểm tra độ vững (D6):** 8 cấu hình khác nhau (bảng bên dưới).

**Kết quả:**

- Tỉ lệ quay lại sau 30 ngày:
  - Steam **33,6 %** (CI 32,9–34,2);
  - PlayStation **33,5 %** (33,0–34,1);
  - Xbox **30,7 %** (29,6–31,7).
- Phần lớn người chơi rời đi rất sớm: chỉ 46–55 % còn mở thành tựu sau 5 ngày, và 14–20 % sau 1 năm.
- **Quy mô game quan trọng hơn nền tảng:** từ game nhỏ đến game lớn, tỉ lệ tăng 7 điểm trên Xbox, 13 điểm trên PlayStation và 16 điểm trên Steam.
- **Khi cho cùng cơ cấu quy mô:**
  - tỉ lệ của mỗi nền tảng thay đổi tối đa 0,5 điểm;
  - Xbox thấp hơn Steam **2,3 điểm** (CI −3,4 đến −1,1);
  - PlayStation và Steam ngang nhau (+0,2, CI −0,6 đến +1,0).

**Kiểm tra độ vững (mục 7.4):**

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

- Xbox thấp nhất ở **7/8 cấu hình**. Ngoại lệ là "giữ mọi cặp": PlayStation có 32,3 % cặp đã mở hết thành tựu, nên khi tính họ là "không quay lại" thì PlayStation bị kéo xuống mạnh nhất.
- Thứ tự Steam và PlayStation đổi theo N: sau 7 ngày PlayStation dẫn, sau 90 ngày Steam dẫn. Người chơi PlayStation quay lại sớm hơn, người chơi Steam quay lại muộn hơn.

**Hình gợi ý thêm:** `reports/figures/q3_return_curve.png` (đường quay lại) và `reports/figures/q3_robustness.png` (8 cấu hình).

**Câu có thể bị hỏi:**
- *"Không mở thành tựu thì có nghĩa là bỏ game không?"* Không hẳn. Người vẫn chơi nhưng không mở gì thì trông như đã rời đi. Vì vậy tỉ lệ này là **cận dưới** của tỉ lệ quay lại.
- *"Vì sao không dùng survival analysis?"* Nhóm xử lý censoring bằng cách loại các cặp quan sát chưa đủ 30 ngày, và vẽ đường quay lại theo d. Một mô hình sống sót đầy đủ như Kaplan–Meier, dùng cả các cặp bị cắt, là hướng phát triển ghi ở slide 16.
- *"Thời gian theo dõi khác nhau giữa các cặp thì sao?"* Đó là giới hạn đã ghi. Cặp bắt đầu sớm có nhiều thời gian quay lại hơn. Vì thế tỉ lệ giảm 3–4 điểm khi chỉ lấy 2021–2024 và tăng khi chỉ lấy cặp theo dõi ≥ 1 năm. So sánh giữa các nền tảng ít bị ảnh hưởng, vì ba nền tảng dừng cách nhau chưa tới 2 tuần, và Xbox vẫn thấp nhất ở cả hai cấu hình đó.

## Slide 13 · Q4 · Thiết lập bài toán ML

**Người nói:** Minh · **Thời gian:** 1 phút 15 giây · **Notebook:** `03_ml_question.ipynb`, mục 1–11

**Bài toán:**

- **Câu hỏi:** tại thời điểm đăng, có đoán được một review Steam sẽ nhận **từ 2 vote helpful trở lên** không? Ngoài độ dài, yếu tố nào quyết định?
- **Người dùng kết quả:** một trang review cần xếp hạng review *mới*, trước khi có ai vote.
- **Target** = `helpful > 0`. Vì 1 vote bị lưu thành 0 (slide 5), target này có nghĩa là từ 2 vote trở lên.
- **Chỉ dùng thông tin có tại lúc đăng:**
  - số từ;
  - có ký tự ngoài ASCII không;
  - tuổi tài khoản;
  - số review tác giả đã viết *trước ngày đăng*;
  - tuổi game;
  - số review game đã có *trước ngày đăng*.
- **Loại vì leakage:**
  - `funny`, `awards`: có sau khi đăng;
  - tổng số review của tác giả hoặc game trên toàn dataset: chứa thông tin tương lai;
  - số bạn bè, thư viện, quốc gia: là ảnh chụp năm 2024–2025, không phải trạng thái lúc đăng;
  - các ID: mô hình sẽ học thuộc từng người, từng game.

**Chia dữ liệu:**

- **Theo thời gian:** train 2019–2022 (529.271 review), test 2023 (144.167 review), test chỉ dùng **một lần**. Cross-validation cũng dùng 3 fold theo thứ tự thời gian (`TimeSeriesSplit`).
- **Vì sao chỉ từ 2019:** tỉ lệ có vote là 35–42 % trong 2013–2018, rồi giảm xuống 29–34 % từ 2019. Mô hình học trên các năm cũ sẽ học một mức vote không còn đúng.
- **Vì sao bỏ 2024:** dữ liệu thu thập đầu 2025, nên review cuối 2024 chưa kịp nhận vote.
- **Báo riêng tác giả mới**, chiếm 16,7 % tập test: tác giả không có review nào trong các năm train.

**Mô hình:**

- **Baseline:** cho mọi review cùng một điểm.
- **Logistic Regression:** Pipeline gồm điền trung vị kèm cột cờ thiếu, `log1p`, chuẩn hoá.
- **Gradient Boosting** (`HistGradientBoostingClassifier`).
- Tinh chỉnh bằng `GridSearchCV` **chỉ trên tập train**.
- **Metric: average precision (AP).** Chỉ khoảng 1/3 review là positive, nên một mô hình luôn đoán "không" vẫn đúng 2/3 (accuracy cao mà vô dụng). AP đo việc xếp review tốt lên đầu, đúng với nhu cầu của người dùng. Mốc cần vượt là tỉ lệ positive.

**Hình gợi ý cho slide này:** `reports/figures/q4_target_by_year.png` (tỉ lệ target theo năm, tô vùng train/test).

**Câu có thể bị hỏi:**
- *"Đề gợi ý chia theo nhóm, sao nhóm chia theo thời gian?"* Vì trong thực tế, lịch sử của tác giả đã biết là thông tin hợp lệ tại lúc đăng. Rủi ro "học thuộc tác giả" được kiểm tra bằng cách báo AP riêng cho tác giả mới. Chưa chạy GroupKFold theo tác giả: đây là điểm có thể bổ sung.
- *"Review 2023 có ít thời gian nhận vote hơn review 2019 không?"* Có. Đây là giới hạn về thời gian tích luỹ vote. Tỉ lệ positive năm 2023 (32,9 %) không thấp hơn năm 2019 (32,6 %), nên ảnh hưởng không lớn, nhưng nhóm không đo được trực tiếp.

## Slide 14 · Q4 · Kết quả mô hình

**Người nói:** Minh · **Thời gian:** 1 phút 15 giây · **Notebook:** `03_ml_question.ipynb`, mục 12–15

**Hiệu năng trên test 2023 (dùng một lần):**

| Mô hình | CV AP (train) | Test AP |
| --- | --- | --- |
| Baseline | 0,307 | 0,329 |
| Logistic Regression (C = 0,01) | 0,642 | 0,640 |
| Gradient Boosting (lr = 0,05, 63 lá) | 0,659 | **0,662** |

- Mô hình tốt nhất có AP khoảng **gấp đôi** baseline.
- Test gần bằng CV (0,662 so với 0,659), nên mô hình không overfit các năm train.

**Feature quan trọng (permutation importance trên tập test):**

| Feature | AP giảm khi xáo trộn |
| --- | --- |
| số review trước đó của tác giả | 0,173 |
| số từ của review | 0,079 |
| có ký tự ngoài ASCII không | 0,028 |
| số review trước đó của game | 0,025 |
| tuổi tài khoản | 0,024 |
| tuổi game | 0,008 |

- **Hướng tác động** (permutation importance không cho biết hướng, nên nhóm xem thêm tỉ lệ):
  - tác giả chưa có review nào: 14,3 % review có vote; tác giả có ≥ 100 review: **70,1 %**;
  - review đầu tiên của một game: **64,5 %**; game đã có ≥ 1.000 review: chỉ 17,5 %. Có lẽ vì ít review khác phải cạnh tranh.

**Điểm yếu (phân tích lỗi):**

- **Tác giả mới:** AP chỉ **0,369** (mốc là 0,181), so với 0,683 ở tác giả đã có lịch sử (mốc 0,359). Không có lịch sử thì mô hình gần như chỉ dựa vào độ dài.
- **Game đông review:** AP 0,397 với game có ≥ 1.000 review, so với 0,842 cho review đầu tiên của game.
- **Các lỗi tự tin nhất** đều là review rất ngắn. Mô hình không đọc được nội dung review.

**Hình gợi ý thêm:** `reports/figures/q4_permutation_importance.png`, `reports/figures/q4_errors_by_group.png`.

**Câu có thể bị hỏi:**
- *"Permutation importance có nói nhân quả không?"* Không. Nó chỉ cho biết mô hình *dựa vào* feature nào.
- *"Vì sao không dùng nội dung review?"* Mô hình văn bản nằm ngoài phạm vi môn học. Script thu thập cũng đã xoá định dạng của review. Dùng nội dung là hướng phát triển (slide 16).
- *"Review có ký tự ngoài ASCII được vote nhiều hơn (41,0 % so với 26,8 %), vì sao?"* Dữ liệu không đủ để giải thích. Nhóm chỉ báo lại đúng những gì quan sát được.

---

## Slide 15 · Key findings

**Người nói:** Minh nói Q1 và Q4, Thiên nói Q2 và Q3 · **Thời gian:** 45 giây

Mỗi câu hỏi chỉ một câu:

- **Q1:** game càng cũ càng được giảm sâu (+26–38 điểm); sau sale chỉ 0,13 % game thực sự tăng giá.
- **Q2:** gộp lại thì Gold trông dễ hơn Bronze, nhưng trong từng game Gold khó hơn ở 83,7 % game (nghịch lý Simpson).
- **Q3:** khoảng 1/3 quay lại sau 30 ngày; quy mô game quan trọng hơn nền tảng; Xbox thấp nhất khoảng 2–3 điểm.
- **Q4:** AP 0,662 so với 0,329; lịch sử tác giả là tín hiệu mạnh nhất; tác giả mới khó đoán (0,369).

## Slide 16 · Hạn chế & hướng phát triển

**Người nói:** Thiên · **Thời gian:** 25 giây

| Hạn chế | Hướng phát triển |
| --- | --- |
| Q1: một đợt sale, một cửa hàng (US), không có giá niêm yết | thêm đợt sale, thêm khu vực (dữ liệu có DE, GB, JP, RU), giá niêm yết |
| Q2: tỉ lệ mở chỉ là proxy của độ khó | kiểm soát trophy DLC và tuổi game |
| Mẫu là người săn thành tựu (Q2, Q3); Q4 không đọc nội dung | Q3: survival curve đầy đủ (Kaplan–Meier) dùng cả cặp bị cắt; Q4: dùng nội dung review |

## Slide 17 · Bài học rút ra

**Người nói:** Thiên · **Thời gian:** 20 giây

Mỗi bài học gắn với một ví dụ cụ thể trong dự án:

1. **Đọc code thu thập:** nhờ đọc code mới biết 1 vote bị lưu thành 0 và giá Steam là giá sau giảm.
2. **Nhìn vào bên trong nhóm:** kết quả gộp có thể đảo chiều (Q2).
3. **Kiểm tra độ vững:** chỉ đổi một định nghĩa mà con số đổi từ 11,7 % thành 4,8 % (Q1).
4. **Mô hình trung thực:** không dùng thông tin tương lai, chia theo thời gian (Q4).
5. **Tái lập được:** môi trường conda có ghi version, in số dòng sau mỗi bước, làm việc qua Git và pull request.

## Slide 18 · Cảm ơn & Q&A

**Người nói:** cả nhóm · **Thời gian:** 15 giây

Mọi thứ nằm trong repo `github.com/minhnguyen1210/Gaming-Profiles`: 6 notebook, chạy theo thứ tự 01 → 04. README có lệnh tải dữ liệu (Kaggle, phiên bản 1) và cách tạo môi trường.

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

| Slide | Đang dùng | Có thể thêm |
| --- | --- | --- |
| 9 · Q1 | `q1_depth_by_age_tier.png` | `q1_sale_timeline.png` |
| 10 · Q1 bất ngờ | (chưa có) | `q1_after_sale.png` |
| 11 · Q2 | `q2_pooled_vs_within_game.png` | `q2_grade_ordering_ci.png`, `q2_robustness_threshold.png` |
| 12 · Q3 | `q3_return_by_game_size.png` | `q3_return_curve.png`, `q3_robustness.png` |
| 13 · Q4 thiết lập | (chưa có) | `q4_target_by_year.png` |
| 14 · Q4 kết quả | `q4_pr_curves.png` | `q4_permutation_importance.png`, `q4_errors_by_group.png` |
