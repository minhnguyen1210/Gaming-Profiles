# Gaming Profiles 2025 — CSC17104 final project

Final project for **CSC17104 – Programming for Data Science** (Faculty of Information Technology,
University of Science, VNU-HCM). We carry out a complete data science workflow on the Kaggle dataset
*Gaming Profiles 2025 (Steam, PlayStation, Xbox)*.

The dataset links store catalogues, prices, achievement histories and reviews of Steam, PlayStation and Xbox in 21
tables. We use it to answer four questions: how deep the 2024 Steam Winter Sale discounts were and whether prices came
back afterwards (Q1), whether PlayStation trophy grades reflect real difficulty (Q2), how many players come back to a
game a month after their first achievement (Q3), and whether a Steam review's helpful votes can be predicted when it is
posted (Q4, machine learning). The three non-ML answers control for a confounder, report bootstrap intervals and are
checked under other reasonable choices; the model is tuned on earlier years and tested once on a later year.

## Team

| Member | Student ID | GitHub |
| --- | --- | --- |
| Nguyễn Hữu Gia Minh | 24127078 | [`minhnguyen1210`](https://github.com/minhnguyen1210) |
| Cao Tiến Thiên | 24127122 | [`CaoThien1402`](https://github.com/CaoThien1402) |

## Question ownership & task breakdown

Each member owns two questions (course brief, section 3.3); at least one question uses a machine learning model.

| Task | Owner | Notebook |
| --- | --- | --- |
| Data collection | both | `notebooks/01_collection_exploration.ipynb` |
| Data exploration: game tables (`games`, `achievements`, `prices`) | `minhnguyen1210` | `notebooks/01_collection_exploration.ipynb` |
| Data exploration: player tables (`players`, `history`, `purchased_games`, `reviews`, `friends`, `private_steamids`) | `CaoThien1402` | `notebooks/01_collection_exploration.ipynb` |
| Q1 (non-ML) | `minhnguyen1210` | `notebooks/02_analysis_q1.ipynb` |
| Q2 (non-ML) | `CaoThien1402` | `notebooks/02_analysis_q2.ipynb` |
| Q3 (non-ML) | `CaoThien1402` | `notebooks/02_analysis_q3.ipynb` |
| Q4 (ML) | `minhnguyen1210` | `notebooks/03_ml_question.ipynb` |
| Summary & reflection | both | `notebooks/04_summary_reflection.ipynb` |
| Slides | both | `slides.pdf` |

## Dataset

| | |
| --- | --- |
| **Name** | Gaming Profiles 2025 (Steam, PlayStation, Xbox) |
| **Source** | Kaggle: <https://www.kaggle.com/datasets/artyomkruglov/gaming-profiles-2025-steam-playstation-xbox> |
| **Author** | Artyom Kruglov; built by his GameStatsHub project: <https://github.com/Smipe-a/gamestatshub> |
| **Published** | Version 1, last updated 2025-02-25 (the download command in *How to run* pins this version) |
| **License** | CC0: Public Domain |
| **Collection method** | Web scraping and public APIs: Steam + Steam Web API (Steam games and users), Exophase (PlayStation and Xbox player rankings and history), TrueAchievements (Xbox games), TrueTrophies (PlayStation games), PSPrices (PlayStation and Xbox prices) |
| **Temporal coverage** | Achievement unlocks 2008-09-12 to 2024-12-29; reviews 2010-10-15 to 2025-01-09; Steam prices every two days from 2024-11-28 to 2025-02-24, PlayStation and Xbox prices 2025-02-22 to 2025-02-25 (notebook 01, section 2.4) |
| **Size** | 4.0 GB (4,034,016,221 bytes), 21 CSV files, about 56.4 million rows |

Each platform has six tables; Steam has three more. Row counts are those of version 1 (notebook 01, section 2.2).

| Table | One row is | Steam | PlayStation | Xbox |
| --- | --- | ---: | ---: | ---: |
| `games` | a game (title, developers, publishers, genres, supported languages, release date) | 98,248 | 23,151 | 10,489 |
| `achievements` | an achievement / trophy of a game | 1,939,027 | 846,563 | 351,111 |
| `players` | a player profile | 424,683 | 356,600 | 274,450 |
| `history` | one achievement unlocked by one player, with timestamp | 10,693,879 | 19,510,083 | 15,275,900 |
| `purchased_games` | a player and the list of game ids in their library | 102,548 | 46,582 | 46,466 |
| `prices` | the price of a game on one date (USD, EUR, GBP, JPY, RUB) | 4,414,273 | 62,816 | 22,638 |
| `reviews` | a user review of a game, with its helpful and funny votes | 1,204,534 | – | – |
| `friends` | a player and their list of friends | 424,683 | – | – |
| `private_steamids` | a Steam player for whom no review was collected (private profile or no review written; see notebook 01, section 1.4) | 227,963 | – | – |

**Why this dataset.** It records observed behaviour (time-stamped achievements, real store prices, real reviews) rather
than survey answers, covers three platforms with one table structure, and is real, imperfect data with known collection
artefacts, released under CC0 and traceable to its collection code (notebook 01, section 1.5).

**Known limitations and biases** (details in notebook 01, section 1.4):

- **Not a random sample of players.** PlayStation and Xbox players come from achievement leaderboards and Steam players
  were reached through friend lists, so results describe achievement hunters and connected public profiles, not the
  average player.
- **Small behavioural sample.** Unlock histories exist for only about 5,000 players per platform (1 to 2 % of the
  profiles).
- **Collection artefacts.** A single helpful vote is stored as 0 and vote counts above 999 are cut; a review's `posted`
  date can be the date of its last edit; Steam prices are store prices after any discount, with no list price; 55.3 % of
  the Steam unlocks come in bulk (five or more in the same second).
- **Gaps that are not random.** 54.2 % of the Steam libraries are empty and 41.9 % of the Steam players have no country
  (mostly private profiles); 7,570 PlayStation and 830 Xbox game ids have no row in `games`.
- **Snapshots.** Profiles, libraries and friend lists are a single snapshot from late 2024 to early 2025. Steam prices
  cover 45 dates (28 November 2024 to 24 February 2025); PlayStation and Xbox prices only two or three dates.

### Related public work and how we differ

| Work | What it covers |
| --- | --- |
| GameStatsHub [`analysis/overview.ipynb`](https://github.com/Smipe-a/gamestatshub/blob/main/analysis/overview.ipynb) (dataset author) | games per platform and per release year, genres, top publishers/developers, achievements per game, top player countries |
| GameStatsHub [`analysis/behavior.ipynb`](https://github.com/Smipe-a/gamestatshub/blob/main/analysis/behavior.ipynb) (dataset author) | 2024 activity by hour/weekday/month, detection of achievement manipulation, MAU/WAU, completion rates (Kruskal–Wallis + Dunn tests), share of never-launched games, purchases by region/year/genre, ARPU and LTV with GDP per capita |
| Public notebooks in the dataset's [*Code* tab](https://www.kaggle.com/datasets/artyomkruglov/gaming-profiles-2025-steam-playstation-xbox/code) (listed on 8 December 2026) | *2025 Gaming Profiles: A Regional Platform Analysis* and *2025 Gaming Profiles: Regional Platform Analysis*; *Gaming Platforms Analysis 2025: Player Behavior Se…*; *Analysis and classification of gaming platform* and *Categorical Model of Gaming Profiles*; *OLS Regression on Steam data*; *Cyber Guard*, *Cyber Guard - Copy* and *Cyber Guard - Gaming Anomaly Detection BI DSS*; *new 30k* |

Q1 follows Steam prices over 45 dates around the 2024 Winter Sale (discount depth by game age and price tier, prices
after the sale); the dataset author uses prices only as averages, for ARPU and LTV.

Q2 compares PlayStation trophy grades with the share of players who unlock each trophy, inside each game, and explains
why the pooled comparison reverses (Simpson's paradox); the dataset author measures completion rates and detects
achievement manipulation, but does not relate grades to difficulty.

Q3 follows player–game pairs from their first achievement to a later unlock in the same game and compares return rates
across platforms by the number of achievements per game; the dataset author reports completion rates and overall
activity (MAU/WAU), not whether players come back to a game.

Q4 predicts helpful votes on Steam reviews at posting time; neither notebook of the dataset author analyses the
`reviews` table.

The Kaggle notebooks compare platforms and regions, classify platforms or profiles, fit a regression on Steam data,
detect anomalies, or describe player behaviour. None of them studies discounts around a Steam sale, trophy grades
against unlock rates, returning to a game after the first achievement, or helpful votes on reviews. We do not reuse
their code or questions.

## Questions

| # | Question | Owner | Type | Depth criteria |
| --- | --- | --- | --- | --- |
| Q1 | During Steam's 2024 Winter Sale, how deep were the discounts, and how did the depth vary with game age and regular price tier? After the sale, did prices return to their pre-sale level, or did some games become more expensive? | `minhnguyen1210` | non-ML | D1, D2, D3, D4, D5, D6 |
| Q2 | Do PlayStation trophy grades (Bronze, Silver, Gold) reflect how hard the trophies really are, measured by the share of players who unlock them? Why do Gold trophies look as easy as Bronze ones when all games are pooled? | `CaoThien1402` | non-ML | D1, D3, D4, D5, D6 |
| Q3 | What share of eligible player–game pairs record another achievement in the same game at least 30 days after the first unlock? How does that share differ across Steam, PlayStation and Xbox when accounting for the number of achievements per game? | `CaoThien1402` | non-ML | D1, D3, D4, D5, D6 |
| Q4 | At the moment a Steam review is posted, can we predict whether it will receive at least two "helpful" votes? Beyond its length, which characteristics of the review, its author and the game drive that prediction? | `minhnguyen1210` | ML | — |

Depth criteria: D1 combining data, D2 reshaping & time, D3 derived variables, D4 controlling for a confounder,
D5 quantifying uncertainty, D6 robustness check. Each non-ML question uses at least two; together they cover
all six. Q4 is the machine learning question: instead of D1–D6 it meets the six ML requirements of the brief
(prediction-time features and excluded leakage columns, time-based split, two models and a baseline in a scikit-learn
`Pipeline`, cross-validated tuning with one test evaluation, error analysis, interpretation).

**Why these questions** (section 2 of each notebook):

- **Q1:** buyers want to know whether waiting for a sale pays off and whether buying right after it costs more;
  developers can compare their discount with games of the same age and price.
- **Q2:** developers assign a grade to every trophy, and trophy hunters use the grade to judge effort; the question is
  also a real case of Simpson's paradox.
- **Q3:** developers decide how much content to offer after the first hours of play, and platforms could time reminders
  by when players stop coming back.
- **Q4:** a review site has to rank new reviews before anyone has voted; a good score lets buyers see useful reviews first.

## Key findings

1. **Steam discounts grow with game age (Q1).** 62.3 % of 77,495 games were discounted in the 2024 Winter Sale, by a
   median of 50.5 %. In every price tier, games older than ten years were cut 26 to 38 percentage points more than
   games younger than one year (95 % bootstrap intervals far from zero).
2. **Prices came back after the sale (Q1).** 87.4 % of the games cost the same after the sale as before it. Most games
   that first look more expensive were ending a discount; only 103 games (0.13 %) show a small rise that looks like a
   real price increase.
3. **Trophy grades track difficulty only inside a game (Q2).** Pooled over all games, the median Gold trophy (50.0 %
   unlock rate) looks easier than the median Bronze (45.9 %). Inside a game, Gold is harder than Bronze in 83.7 % of
   3,843 games (95 % interval 82.6 % to 84.9 %): Gold trophies sit in easier games, a case of Simpson's paradox.
4. **About a third of eligible player–game pairs record another unlock after 30 days (Q3).** An unlock at least 30 days
   after the first was observed for 33.6 % of eligible pairs on Steam, 33.5 % on PlayStation and 30.7 % on Xbox. The rate
   rises by 7 to 16 percentage points from small to large games. At day 30, after standardizing to the same mix of game
   sizes, Xbox is 2.3 percentage points below Steam, while Steam and PlayStation have similar rates.
5. **Who writes a review predicts its helpful votes (Q4).** On 2023 reviews, gradient boosting reaches an average
   precision of 0.662 against 0.329 for a constant score. The author's number of earlier reviews matters most: 14.3 %
   of the reviews by first-time authors get at least two votes, against 70.1 % for authors with 100 or more earlier
   reviews. The model is much weaker for new authors (0.369).

**Most surprising: finding 2.** Our exploration suggested that Steam prices do not always come back after a sale
(7.7 % of the games cost more on 24 February than on 18 December, notebook 01, section 2.4), and comparing median
prices before and after the sale even gave 11.7 %. Checking the dates showed that almost all of these games were coming
back from a discount: 5,397 of the 9,105 had already been sold at the new price before the sale, and 3,152 of the other
3,708 jump on 3 January, the first date after it. Only 103 games (0.13 %) look like a real price increase, and the
conclusion holds under both definitions of the pre-sale price (notebook `02_analysis_q1`, sections 7.3 and 7.4).

## How to run

Requirements: conda (Miniconda or Miniforge), about 5 GB of free disk space and an internet connection for the
download. All commands below are run from the project root.

### 1. Create the environment

```bash
conda env create -f environment.yml
conda activate gaming-ds
```

The environment uses only the `conda-forge` channel. On a fresh Miniconda install, conda may stop with
`CondaToSNonInteractiveError` (Terms of Service of the default Anaconda channels). Either remove those
channels from your conda configuration and run the command again:

```bash
conda config --add channels conda-forge
conda config --remove channels defaults
```

or accept the Terms of Service with the `conda tos accept ...` commands printed in the error message.

### 2. Download the data (~4 GB, not committed)

**Option A — Kaggle CLI (recommended).** Run from the project root with `gaming-ds` active. No Kaggle account is
needed: the CLI prints an "Authentication required" notice and then downloads the public dataset anonymously.

```bash
kaggle datasets download artyomkruglov/gaming-profiles-2025-steam-playstation-xbox/1 -p data/raw --unzip
```

The `/1` pins version 1 of the dataset, the version we analysed.

**Option B — manual.** On the Kaggle page, make sure *Version 1* is selected, click *Download* and unzip the
archive, then move the `steam/`, `playstation/` and `xbox/` folders into `data/raw/`.

Either way the 21 files must end up as `data/raw/<platform>/<table>.csv`, e.g. `data/raw/steam/history.csv`:
six tables (`games`, `achievements`, `players`, `history`, `purchased_games`, `prices`) for each of `steam`,
`playstation` and `xbox`, plus `reviews`, `friends` and `private_steamids` for Steam. To check that every file is in
place (it prints `21 of 21 files present`):

```bash
python -c "from src.config import RAW_DIR, TABLES; n = sum((RAW_DIR / p / f'{t}.csv').exists() for p in TABLES for t in TABLES[p]); print(n, 'of 21 files present')"
```

### 3. Run the notebooks in order

`01_collection_exploration` → `02_analysis_q1` → `02_analysis_q2` → `02_analysis_q3` → `03_ml_question`
→ `04_summary_reflection`

Use the `gaming-ds` environment as the kernel: in VS Code, pick the `gaming-ds` interpreter; with JupyterLab,
run `jupyter lab` from a terminal where `gaming-ds` is active. Run each notebook from top to bottom
(*Restart & Run All*); every path comes from `src/config.py`, so nothing needs to be edited.

The order matters: notebook 01 writes `history_player_game.parquet` (used by Q3) and `steam_review_features.parquet`
(used by Q4) to `data/processed/`. Q2 and Q3 also save a small cache there on their first run, so later runs are
faster. A full run takes roughly 10 to 15 minutes on a laptop, most of it in notebook 01, which reads the 4 GB of raw
files. Each figure is also saved as a PNG file in the folder set by `FIG_DIR` in `src/config.py`, which the notebooks
create when they run.

## Team workflow

Each member committed the work they own, and every change reached the main branch through a pull request on GitHub
(<https://github.com/minhnguyen1210/Gaming-Profiles>). No data file is committed.

## Repository structure

```
.
├── README.md
├── environment.yml              # conda env "gaming-ds"
├── LLM_USAGE.md                 # use of LLM tools (course brief, section 6)
├── slides.pdf                   # presentation (17 slides)
├── data/
│   ├── raw/                     # downloaded dataset, data/raw/<platform>/<table>.csv (not included)
│   └── processed/               # intermediate tables written by the notebooks (not included)
├── notebooks/
│   ├── 01_collection_exploration.ipynb
│   ├── 02_analysis_q1.ipynb
│   ├── 02_analysis_q2.ipynb
│   ├── 02_analysis_q3.ipynb
│   ├── 03_ml_question.ipynb
│   └── 04_summary_reflection.ipynb
└── src/
    ├── __init__.py
    ├── config.py                # paths, platforms, table names, RANDOM_STATE
    ├── data_loading.py          # load_table / load_all; load_game_table, load_player_table and list-column helpers
    └── utils.py                 # report_rows: row count after each step that changes the data
```
