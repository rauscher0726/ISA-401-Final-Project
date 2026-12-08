# Jack Hibbard's section: NFL travel vs. Vegas win totals (2022–2024)

ISA 401 Final Project, Team 2, Section A. This folder holds the R code and data for Jack's part,
laid out like the course template (`markdowns/01`–`04`, `data/raw`, `data/processed`). Each
section below can be copied into the team README.

**Team umbrella:** does travel affect NFL teams' records?
**Jack's question:** do the teams that travel the most fall short of what Las Vegas expected them
to win? Raw records mix travel up with team quality (the West Coast teams that fly the most are
often good teams). Comparing each team to its preseason win total takes team quality out, because
the betting market already priced it in.

## Start here

**What this is:** Jack's part of the project. An LLM reads 12 news articles and pulls out each
team's projected travel miles and preseason Vegas win total for 2022–2024. That's joined to team
records (96 team-seasons), every LLM number is checked, and then: did the teams that travel the
most fall short of Vegas?

**Answer: no.** Travel doesn't predict beating or missing the Vegas win total (r = −0.01, p = 0.89).
The 8 most-traveled teams each year beat their win total 54% of the time; the 8 least-traveled,
38% (difference not significant, p = 0.34).

**Reading this on GitHub? Open the `.md` files.** They show the code, its output, and the charts.
The `.html` files are the same thing for a browser: GitHub only shows their raw code, so download
one first to view it.

| Looking for… | Open |
|---|---|
| The code with its output | [`markdowns/01_acquire.md`](markdowns/01_acquire.md) → [`02_clean.md`](markdowns/02_clean.md) → [`03_merge.md`](markdowns/03_merge.md) → [`04_validate.md`](markdowns/04_validate.md) |
| How the LLM is set up (prompt and schema) | [`01_acquire.md`](markdowns/01_acquire.md), section "Source 3" |
| Proof the LLM numbers are right | [`04_validate.md`](markdowns/04_validate.md): "Validation table" and "Planted-error test" |
| The main results (correlations, regression, tiers) | [`04_validate.md`](markdowns/04_validate.md), section "Results" |
| The final dataset | [`data/processed/nfl_team_season_final.csv`](data/processed/nfl_team_season_final.csv) (one row = one team in one season) |
| The data Tableau uses | [`data/processed/tableau_nfl_travel_vegas.csv`](data/processed/tableau_nfl_travel_vegas.csv) |
| The finished charts and dashboards | [Tableau Public](https://public.tableau.com/app/profile/jack.hibbard/viz/jack_travel_vs_vegas_public) |
| Quick chart previews made in R | [`figures/`](figures/) (drawn by [`05_charts.md`](markdowns/05_charts.md); `markdowns/md-figures/` only holds the images the `.md` pages display) |
| Text to paste into the team README | The sections below follow the team README's headings |
| How to run it yourself | [How to Reproduce](#how-to-reproduce) (no API key needed) |

**What each data file is**

| File | What's in it |
|---|---|
| `data/raw/articles_index.csv` | The 12 articles: outlet, season, URL |
| `data/raw/llm_*_extracted.csv` | Exactly what the LLM returned, one row per team per article |
| `data/raw/standings_raw.csv` | Team records from the ESPN API |
| `data/processed/nfl_team_season_final.csv` | **The final dataset** (96 rows × 49 columns) |
| `data/processed/tableau_*.csv` | Slim copies for Tableau (readable column names; the "can we trust it" table) |
| `data/processed/travel_clean.csv`, `win_totals_clean.csv`, `standings_clean.csv` | Each source cleaned, before the merge |
| `data/processed/travel_all_articles.csv`, `win_totals_all_articles.csv` | LLM output from every article, including the second outlets used for checking |
| `data/processed/validation_table.csv` | The 17 validation rules and how many rows break each |
| `data/processed/source_disagreements.csv` | Rows where two articles gave different numbers |
| `data/processed/results_*.csv` | Correlations, regression, sensitivity check, travel-tier averages |

**Terms used below:** *primary / second outlet* = the article we use vs. another article we only
use to check it. *Win total* = the sportsbook's preseason over/under on a team's wins.
*Wins vs. Vegas* = actual wins (scaled to 17 games) minus the win total. Columns starting `wt_` are
about win totals; `alt_` columns are the second outlet's numbers.

## What's Jack's and what's a stand-in

| Part | Whose | Notes |
|---|---|---|
| LLM extraction (travel miles, time zones, win totals) | **Jack** | Jack's assigned method |
| Scraping the 12 news articles | Jack | Only to get the article text the LLM reads |
| ESPN standings API (team records) | **Stand-in for Andrew's API piece** | Marked "STAND-IN" in `01` and `02`; swap in Andrew's code when the team merges |
| Charts (`05_charts.Rmd`, `figures/`) | Jack | R previews of Jack's Tableau charts; not part of the required 01–04 pipeline |

## Data Sources

| Source | Link | Method | One row is | Code |
|---|---|---|---|---|
| Travel-mileage articles: Yahoo Finance (2022), Yahoo Sports (2023), CBS Sports (2024); second copies: Yahoo List Wire, 49ers Webzone, Bleacher Report | URLs in `data/raw/articles_index.csv` | Web scraping (text) + **LLM extraction** | One team's projected miles and time zones crossed in one season | `markdowns/01_acquire.Rmd` (Sources 1, 3) |
| Preseason win-total articles: Yahoo/Tipico (2022), Bleacher Report/DraftKings (2023), SportsBettingDime/DraftKings (2024); second copies: SI, Fox Sports | URLs in `data/raw/articles_index.csv` | Web scraping (text) + **LLM extraction** | One team's over/under win total for one season | `markdowns/01_acquire.Rmd` (Sources 1, 3) |
| ESPN standings | https://site.api.espn.com/apis/v2/sports/football/nfl/standings | API (stand-in for Andrew) | One team in one regular season: W-L-T, home, road, point differential | `markdowns/01_acquire.Rmd` (Source 2) |

LLM: `ellmer` with OpenAI `gpt-5.6-luna`, structured output (team names forced to ESPN's 32), with an
evidence quote kept for every value.

## Pipeline

| Step | File | What it does |
|---|---|---|
| 1. Acquire | `markdowns/01_acquire.Rmd` | Scrapes the 12 articles, pulls ESPN standings for 2022–2024, runs the LLM extraction (cached) |
| 2. Clean and transform | `markdowns/02_clean.Rmd` | Parses records, checks each article lists 32 teams once, ranks miles, attaches the second outlet's values and flags disagreements |
| 3. Merge | `markdowns/03_merge.Rmd` | Joins records + travel + win totals on `team` + `season` (one-to-one, 96 rows); computes wins vs. Vegas and travel tiers |
| 4. Validate and summarize | `markdowns/04_validate.Rmd` | Checks the LLM against a rule-based parse and the article text, 17 validation rules, planted-error test, summaries, correlations, regression, tier comparison |
| 5. Charts (extra) | `markdowns/05_charts.Rmd` | The 6 charts in `figures/` and the Tableau CSVs |

Each `.Rmd` has two knitted copies next to it: `.html` (open in a browser) and `.md` (GitHub markdown, shows the code, output, and charts on GitHub; chart images are in `markdowns/md-figures/`).

## How to Reproduce

1. R 4.6.1. Packages: `install.packages(c("tidyverse", "httr2", "rvest", "ellmer", "broom", "scales", "knitr", "rmarkdown"))`
2. API keys: create a `.Renviron` file in this folder (it is in `.gitignore`) with
   - `OPENAI_API_KEY=`

   **Optional:** the LLM results are saved in `data/raw/llm_travel_extracted.csv` and
   `data/raw/llm_win_totals_extracted.csv`, so the key is only used for an article missing from those
   files. Step 1 needs internet (article pages + ESPN).
3. Open `markdowns/` in RStudio and knit 01 → 05 in order.

`data/raw/articles_text.rds` (the full text of the 12 articles) is not in this repo, so the articles
aren't republished. Knitting `01_acquire.Rmd` scrapes them again and recreates it before 02–05 run.

Tested 12/8: a fresh copy with no API key knits 01–05 and reproduces every file in `data/processed/` byte for byte.

## The Final Dataset

- File: `data/processed/nfl_team_season_final.csv` (Tableau copy with readable names: `data/processed/tableau_nfl_travel_vegas.csv`)
- One row is: **one NFL team in one regular season** (2022–2024)
- Rows and columns: 96 rows × 49 columns; no missing miles, time zones, or win totals

| Column(s) | Type | Description | Source |
|---|---|---|---|
| `season`, `conference`, `team`, `team_abbr` | int / chr | Season and team (ESPN's names) | ESPN API |
| `games`, `wins`, `losses`, `ties`, `win_pct`, `home_*`, `road_*`, `point_diff` | int / dbl | Overall, home, and road record; point differential | ESPN API |
| `miles_traveled`, `time_zones_crossed` | dbl | Projected regular-season travel miles and time zones crossed | LLM extraction |
| `miles_rank`, `travel_tier` | int / chr | Rank within season (1 = most miles); Top 8 / Middle 16 / Bottom 8 | Computed |
| `miles_z`, `tz_z` | dbl | Miles and time zones as z-scores within each season | Computed |
| `win_total` | dbl | Late-preseason over/under win total | LLM extraction |
| `wins_17`, `wins_vs_vegas`, `vegas_result` | dbl / chr | Wins on a 17-game basis (ties = half); wins minus the win total; Over / Under / Push | Computed |
| `travel_source`, `travel_url`, `travel_evidence`, `wt_source`, `wt_url`, `wt_evidence` | chr | Article each value came from and the exact quote the LLM used | LLM extraction |
| `alt_travel_source`, `alt_miles`, `alt_tz`, `alt_wt_source`, `alt_win_total`, `wt_gap` | chr / dbl | The second outlet's values, for comparison | LLM extraction |
| `teams_reported`, `wt_teams_reported` | int | Teams listed in the primary article (should be 32) | Computed |
| `travel_disputed`, `wt_disputed`, `wt_filled_from_secondary`, `any_disputed`, `has_travel`, `has_win_total` | lgl | Quality flags | Computed |

## Data Issues and How We Handled Them

- **Team names:** the LLM had to pick from ESPN's 32 team names, so the join needs no fuzzy matching.
- **Duplicates:** `02` stops with an error if an article lists a team twice (none did).
- **Missing win total:** the 2022 Browns had no line in the primary article ("off the board" during
  Deshaun Watson's suspension). Filled from SI's 9/2 line (9.5) and flagged `wt_filled_from_secondary`.
- **16-game seasons:** the 2022 Bills and Bengals played 16 games (cancelled game), so wins are scaled to 17 games before comparing to the win total.
- **Sources disagree (primary kept, flagged):** 2022 Chiefs travel is 17,746 (primary) vs. 16,746 (List
  Wire); 16,746 fits the primary's own ranking, so 17,746 is likely a typo. In 2023, Yahoo and
  49ers Webzone differ on 10 teams (Yahoo's 2023 Bucs value equals its 2022 value, so it looks
  carried over). Results are re-run with these rows swapped and dropped in `04`; the answer doesn't change.

## Validation Table

Full table: `data/processed/validation_table.csv` (17 rules), produced in `markdowns/04_validate.Rmd`.

| Rule | Rows that break it | What we did |
|---|---|---|
| LLM value not word-for-word in the article | 2 (2022 List Wire Rams, Patriots) | Article says "top the 17,000-mile mark by 204"; the LLM correctly did the math (17,204 and 18,944 match the primary list). Secondary article only, kept as is |
| Primary win-total article missing a team | 1 (2022 Browns) | Filled from the second outlet, flagged |
| Second travel copy differs from the primary | 11 (2022 Chiefs + 10 teams in 2023) | Primary kept, flagged `travel_disputed`, sensitivity check in `04` |
| Impossible miles, time zones, or win totals; win totals not summing to ~272 games; failed joins; missing values; wrong game counts; duplicates | 0 | — |

Other checks: all 383 evidence quotes appear word for word in their article; the LLM matches an
independent regex parse on 381/383 rows (the 2 above).

**Planted-error test** (end of `04_validate`): six kinds of error are planted in a copy of the LLM
output and the checks are re-run. All 6 are caught, and knitting stops if a check ever misses one.

| Error planted | Rules that caught it |
|---|---|
| Changed win total (2024 SBD Chiefs 11.5 → 9.5) | Evidence quote does not contain the value; disagrees with the rule-based parse |
| Made-up win total (2022 Yahoo: Browns 8.5, not in the article) | Evidence quote not in the article; disagrees with the rule-based parse |
| Fake evidence quote (2023 Yahoo Seahawks) | Evidence quote not in the article |
| Transposed miles (2024 CBS Seahawks 25,797 → 27,597) | Value not in the article; evidence quote does not contain the value; disagrees with the rule-based parse |
| Wrong time zones (2023 49ers Webzone Broncos 32 → 23) | Disagrees with the rule-based parse |
| Duplicate row (2024 Bleacher Report Dolphins twice) | Same team twice in one article |

The 2022 records were also checked by hand against Wikipedia's 2022 NFL standings (32/32 W-L-T match).

## Limitations

- Travel is projected straight-line miles between stadiums, not actual flights.
- Win totals are one sportsbook's late-preseason line per season (books differ by about half a win).
- Vegas misses by about 2.4 wins on average, so an effect smaller than ~1 win can't be detected with 96 team-seasons.
- Secondhand copies of the travel list can disagree (2022 Chiefs, 2023).
