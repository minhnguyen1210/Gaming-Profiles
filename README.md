# Gaming Profiles 2025 — CSC17104 final project

Final project for **CSC17104 – Programming for Data Science** (Faculty of Information Technology,
University of Science, VNU-HCM). We carry out a complete data science workflow on the Kaggle dataset
*Gaming Profiles 2025 (Steam, PlayStation, Xbox)*. The project brief is in
[`docs/CSC17104_2026_Final_Project.pdf`](docs/CSC17104_2026_Final_Project.pdf).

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

Each member owns two questions (spec 3.3); at least one question uses a machine learning model.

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
| **Published** | Version 1, last updated 2025-02-25 (the download script is pinned to this version) |
| **License** | CC0: Public Domain |
| **Collection method** | Web scraping and public APIs: Steam + Steam Web API (Steam games and users), Exophase (PlayStation and Xbox player rankings and history), TrueAchievements (Xbox games), TrueTrophies (PlayStation games), PSPrices (daily PlayStation and Xbox prices) |
| **Temporal coverage** | 2008-09-12 to 2025-01-12 according to the GameStatsHub README; price snapshots run until 2025-02-25 |
| **Size** | 4.0 GB (4,034,016,221 bytes), 21 CSV files |

Each platform has six tables; Steam has three more.

| Table | One row is | Platforms |
| --- | --- | --- |
| `games` | a game (title, developers, publishers, genres, supported languages, release date) | all |
| `achievements` | an achievement / trophy of a game | all |
| `players` | a player profile | all |
| `history` | one achievement unlocked by one player, with timestamp | all |
| `purchased_games` | a player and the list of game ids in their library | all |
| `prices` | the price of a game on one date (USD, EUR, GBP, JPY, RUB) | all |
| `reviews` | a user review of a game | Steam |
| `friends` | a player and their list of friends | Steam |
| `private_steamids` | a Steam player for whom no review was collected (private profile or no review written; see notebook 01, section 1.4) | Steam |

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
at least four.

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
4. **About a third of players come back after a month (Q3).** 33.6 % on Steam, 33.5 % on PlayStation and 30.7 % on Xbox
   record another achievement in the same game 30 days or more after their first one. Game size matters more than the
   platform: the rate rises by 7 to 16 points from small to large games, and with the same mix of game sizes Xbox stays
   about 2.3 points below Steam while Steam and PlayStation are level.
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

Requirements: conda (Miniconda or Miniforge), about 5 GB of free disk space, and a bash shell (Git Bash on Windows).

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

**Option A — script (recommended).** Run from the repo root with `gaming-ds` active; on Windows, use Git Bash.
No Kaggle account is needed: the Kaggle CLI prints an "Authentication required" notice and then downloads
the public dataset anonymously.

```bash
bash scripts/download_data.sh           # skipped if all 21 files are already in data/raw/
bash scripts/download_data.sh --force   # download again
```

The script downloads version 1 of the dataset and checks that all 21 files are in place.

**Option B — manual.** On the Kaggle page, make sure *Version 1* is selected, click *Download* and unzip the
archive, then move the `steam/`, `playstation/` and `xbox/` folders into `data/raw/`.

Either way the files must end up as `data/raw/<platform>/<table>.csv`, e.g. `data/raw/steam/history.csv`.

### 3. Run the notebooks in order

`01_collection_exploration` → `02_analysis_q1` → `02_analysis_q2` → `02_analysis_q3` → `03_ml_question`
→ `04_summary_reflection`

Use the `gaming-ds` environment as the kernel: in VS Code, pick the `gaming-ds` interpreter; with JupyterLab,
run `jupyter lab` from a terminal where `gaming-ds` is active.

Intermediate tables are written to `data/processed/` (not committed).

## Team workflow

The internal working agreement and the phase plan are written in Vietnamese for the two team members:

- [`CONTRIBUTING.md`](CONTRIBUTING.md): Git workflow, commit conventions, review checklist.
- [`docs/PROJECT_PLAN.md`](docs/PROJECT_PLAN.md): phases, task breakdown and checklists derived from the brief.
- [`docs/DECISIONS.md`](docs/DECISIONS.md): log of decisions shared by both members (cleaning rules, thresholds, scope).
- [`docs/QUESTIONS.md`](docs/QUESTIONS.md): the candidate questions and the feasibility evidence behind the four chosen ones (`DECISIONS.md` #16).

In short: every change reaches `main` through a pull request reviewed by the other member, each member commits
the work they own, and no data files are committed.

## Repository structure

```
.
├── README.md
├── environment.yml              # conda env "gaming-ds"
├── LLM_USAGE.md                 # required by the course brief (section 6)
├── CONTRIBUTING.md              # team working agreement (Vietnamese)
├── slides.pdf                   # presentation (added in phase 6)
├── .github/                     # pull request and issue templates
├── .githooks/commit-msg         # commit message check (see CONTRIBUTING.md)
├── data/
│   ├── raw/                     # downloaded dataset, data/raw/<platform>/<table>.csv (not tracked)
│   └── processed/               # intermediate tables (not tracked)
├── docs/
│   ├── CSC17104_2026_Final_Project.pdf   # project brief
│   ├── PROJECT_PLAN.md          # phase plan and task breakdown (Vietnamese)
│   ├── DECISIONS.md             # decision log (Vietnamese)
│   └── QUESTIONS.md             # candidate questions and evidence (Vietnamese)
├── notebooks/
│   ├── 01_collection_exploration.ipynb
│   ├── 02_analysis_q1.ipynb
│   ├── 02_analysis_q2.ipynb
│   ├── 02_analysis_q3.ipynb
│   ├── 03_ml_question.ipynb
│   └── 04_summary_reflection.ipynb
├── reports/
│   └── figures/                 # exported plots
├── scripts/
│   └── download_data.sh         # fetch the dataset into data/raw/
└── src/
    ├── __init__.py
    ├── config.py                # paths, platforms, table names, RANDOM_STATE
    ├── data_loading.py          # load_table / load_all; load_game_table, load_player_table and list-column helpers
    └── utils.py                 # report_rows: row count after each step that changes the data
```
