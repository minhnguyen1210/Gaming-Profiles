# Nhật ký quyết định

> Ghi lại mọi quyết định mà **cả hai** cần làm theo, để hai notebook không xử lý cùng một dữ liệu theo hai cách khác nhau,
> và để khi Q&A ai cũng trả lời được "vì sao nhóm chọn như vậy".
> Quy trình: một người đề xuất (qua PR hoặc khi họp) → người kia đồng ý → ghi một dòng vào bảng. Không xoá dòng cũ;
> nếu đổi ý thì thêm dòng mới và ghi "thay cho #…".

## Cần ghi những gì

- Quy tắc làm sạch dùng chung: bỏ game thử nghiệm (playtest, beta), xử lý giá trị thiếu, chuẩn hoá nhãn thể loại…
- Ngưỡng và tham số: ngưỡng outlier, khoảng thời gian phân tích, số tối thiểu để giữ một nhóm…
- Phạm vi: nền tảng, bảng, cột nào dùng hay bỏ.
- Chốt câu hỏi, người sở hữu, tiêu chí D1–D6.
- Thay đổi môi trường, công cụ, quy trình.

## Bảng quyết định

| # | Ngày | Quyết định | Lý do | Ảnh hưởng tới | Đề xuất | Đồng ý |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 2026-11-01 | Dùng **phiên bản 1** của dataset trên Kaggle (cập nhật 2025-02-25); script tải dữ liệu chốt phiên bản này | Tác giả ghi dataset "Regularly Updated"; chốt phiên bản để hai người và người chấm phân tích cùng một dữ liệu | toàn bộ | A | ✅ B |
| 2 | 2026-11-01 | Môi trường: Python 3.11, pandas 2.3, chỉ dùng kênh conda-forge, phiên bản ghi đầy đủ trong `environment.yml` | Cùng dòng Python với môn học; pandas 2 có nhiều tài liệu hơn pandas 3; tái lập được | toàn bộ | A | ✅ B |
| 3 | 2026-11-01 | Không commit dữ liệu; bảng trung gian tạo bằng code, lưu vào `data/processed/` | Dữ liệu 4 GB, GitHub chặn file > 100 MB; tái lập bằng script | toàn bộ | A | ✅ B |
| 4 | 2026-11-01 | File bắt buộc nộp viết tiếng Anh; file nội bộ (quy trình, kế hoạch, nhật ký) viết tiếng Việt | Người chấm đọc file nộp; nội bộ cần rõ ràng cho cả hai | tài liệu | A | ✅ B |
| 5 | 2026-11-01 | AI không thao tác Git, không có dấu vết AI trong Git history; bật hook `.githooks/commit-msg` | Điểm cá nhân dựa trên Git history; đề chỉ cho dùng AI như gia sư | Git | A | ✅ B |
| 6 | 2026-11-20 | Notebook 01 chia theo nhóm bảng như PR #1: **A** phía game (`games`, `achievements`, `prices`), **B** phía người chơi (`players`, `history`, `purchased_games`, `reviews`, `friends`, `private_steamids`). Làm xong notebook 01 rồi mới chọn 4 câu hỏi và người sở hữu | Khám phá xong toàn bộ dữ liệu trước thì cả hai đều hiểu mọi bảng trước khi đặt câu hỏi; giữ nguyên phần B đã làm trong PR #1 | notebook 01, Phase 3 | B (PR #1) | ✅ A |
| 7 | 2026-11-30 | **Loại 5.294 playtest** (tên chứa "Playtest") của Steam khỏi mọi phân tích ở mức game; vẫn giữ trong bảng gốc | Playtest không bao giờ có giá; 95 % trong 5.549 game Steam thiếu `genres` là playtest; giữ lại sẽ làm méo số đếm catalogue (notebook 01, mục 2.2, 2.7) | phân tích mức game | A | ✅ B |
| 8 | 2026-11-30 | **Genre:** gộp nhãn chỉ khác hoa thường (giữ cách viết phổ biến nhất), nhãn < 1 % số game thành "Other", thiếu thành "Unknown"; chỉ so genre **trong từng nền tảng** | PS/Xbox có nhãn "Puzzle"/"puzzle"; mỗi nền tảng một hệ nhãn (Steam 33 nhãn, có cả tag như *Indie*; PS 120, Xbox 113) nên không so chéo được (mục 2.6) | phân tích theo genre | A | ✅ B |
| 9 | 2026-11-30 | **Giá:** dùng `usd`; bỏ dòng không có giá USD (game không bán); giá 0 ở bất kỳ tiền tệ nào coi là thiếu; khi so giá **giữa 3 nền tảng** thì dùng ngày **22/02/2025** (phân tích chỉ trên Steam vẫn dùng đủ 45 ngày); không xoá outlier giá, dùng trung vị hoặc thang log | 22/02 là ngày duy nhất đủ dữ liệu ở cả 3 nền tảng (PS ngày 25/02 chỉ 1.374 dòng); 72 giá 0 nằm trên dòng có giá USD dương; ngưỡng IQR rơi vào giá bình thường (khoảng USD 20 Steam, 38 Xbox) (mục 2.4, 2.5) | phân tích giá | A | ✅ B |
| 10 | 2026-11-30 | Game của một dòng lấy từ `achievements.gameid` / `prices.gameid`; bảng `games` chỉ **left join khi cần thuộc tính** (genre, ngày phát hành) và báo số dòng không có thuộc tính | `games` của console thiếu 7.570 id PS và 830 id Xbox; inner join làm mất 26 % trophy PS (mục 2.3) | mọi phân tích dùng `games` | A | ✅ B |
| 11 | 2026-11-30 | Đơn vị phân tích hành vi là **cặp (người chơi, game)**: `history` gom một lần thành `data/processed/history_player_game.parquet` (lần mở đầu, lần mở cuối, số lần mở; 2.281.898 cặp) | `history` 45,5 triệu dòng; mọi lượt mở đều khớp `achievements` nên luôn biết game (mục 2.3) | phân tích hành vi | B | ✅ A |
| 12 | 2026-11-30 | **Mở hàng loạt** (≥ 5 lượt mở cùng người, cùng giây) được giữ lại nhưng gắn cờ; mọi phân tích theo thời gian lặp lại khi bỏ các lượt này (kiểm tra độ vững) | 55,3 % lượt mở Steam nằm trong nhóm như vậy (PS 1,5 %, Xbox 1,3 %): đồng bộ hoặc công cụ, không phải tốc độ người chơi (mục 2.4) | phân tích hành vi theo thời gian | B | ✅ A |
| 13 | 2026-11-30 | **Censoring:** chỉ số "sau N ngày" chỉ dùng cặp bắt đầu ít nhất N ngày trước ngày cuối của `history` trên nền tảng đó (15/12 Steam, 29/12 PS, 24/12/2024 Xbox) | Cặp bắt đầu muộn chưa đủ thời gian quan sát; năm bắt đầu tương quan âm với số ngày hoạt động (mục 2.4, 2.8) | phân tích hành vi theo thời gian | B | ✅ A |
| 14 | 2026-11-30 | **Người chơi Steam:** `country` < 1 % thành "Other", thiếu thành "Unknown"; không điền giá trị thiếu; `created` thiếu giữ nguyên (trong mô hình: imputer + cột đánh dấu thiếu trong `Pipeline`); thư viện rỗng là "không biết", chỉ dùng 46.941 thư viện không rỗng; bỏ cột `nickname` | Dữ liệu thiếu đi cùng nhau (hồ sơ riêng tư), không ngẫu nhiên; `nickname` định danh người, không có giá trị phân tích (mục 2.2, 2.6, 2.7) | phân tích theo quốc gia, tuổi tài khoản, thư viện | B | ✅ A |
| 15 | 2026-11-30 | **Review:** `helpful > 0` nghĩa là **≥ 2 vote**; 51 review đăng trước ngày tạo tài khoản là lỗi dữ liệu, loại khỏi mô hình review; đọc cột chữ `review` chỉ khi cần, đặc trưng đã lưu ở `data/processed/steam_review_features.parquet` | Script thu thập ghi 1 vote thành 0 và cắt số ≥ 1.000; cột chữ chiếm 94 % bộ nhớ (mục 1.4, 2.5, 2.8) | phân tích review, câu ML | B | ✅ A |
| 16 | 2026-11-29 | **Chốt 4 câu hỏi và người sở hữu** (theo bộ câu Q1–Q4 trong `QUESTIONS.md`): **A** giữ Q1 (sale Steam, non-ML) và Q4 (ML, review "helpful"); **B** giữ Q2 (hạng trophy PlayStation, non-ML) và Q3 (quay lại sau thành tựu đầu tiên, non-ML) | Mỗi người 2 câu, ít nhất 1 câu ML (đề, mục 3.3); cân bằng khối lượng: mỗi người một câu vừa và một câu nặng; Q2 và Q3 cùng dùng `history` | Phase 3–4, notebook 02_q1–q3, 03, README | A + B (họp) | ✅ A, ✅ B |
| 17 | 2026-12-07 | **Q3 — mẫu đủ điều kiện ở mốc N ngày:** áp dụng #13, chỉ giữ game có ít nhất hai thành tựu và loại cặp đã mở hết trước mốc N. Dùng N = 30 cho phân tích chính. Trong phạm vi game có ít nhất hai thành tựu và cặp đủ thời gian quan sát, mục 7.4 thử giữ cả cặp đã hoàn thành sớm và thử bỏ mọi cặp đã hoàn thành game. | Cặp hoàn thành trước mốc N đã hết cơ hội mở thêm thành tựu. Cặp hoàn thành từ mốc N trở đi có lượt mở đáp ứng định nghĩa quay lại. | `02_analysis_q3.ipynb`, mục 5 và 7.4 | B ([PR #12](https://github.com/minhnguyen1210/Gaming-Profiles/pull/12)) | Chờ A review |
