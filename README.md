# NFL Teams Distance Prediction

ISA 401 Final Project, Fall 2026, Team 2, Section A

## Submission

| Item | Link |
|---|---|
| Dashboard (Tableau Public or Power BI) | https://public.tableau.com/app/profile/evan.ticar/viz/ISA401ProjectNFLData/Story1 |
| Recorded technical presentation (YouTube, unlisted) | [link] |
| This repository | [link] |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| Andrew Rauscher | The API section as well as three visuals | [https://USERNAME.github.io/portfolio/#...] |
| Evan Ticar | Web scraping data visuals where I built 3 visuals and made the Tableau project | [ https://github.com/evanticar/business_intelligence/blob/main/Data/ISA%20401%20Final%20Project] |
| Jack Hibbard | The LLM extraction section. I scraped 12 news articles in R, used an LLM to pull each team's projected travel miles and preseason Vegas win total into a table, checked every number against its article, merged it with ESPN records into one row per team per season (96 rows), and built the travel vs. Vegas analysis and charts. Code and data: [`jack-hibbard/`](jack-hibbard/) | [ ] |

Each member adds this project to their own portfolio site, in their own words, with a link
back to this repository and the dashboard, and updates the Skills section of their portfolio
and of their `business_intelligence` README with skills they used in this project.

## The Question

How do NFL teams play at home vs when they are away and does the distance of the game matter.

We choose this question because we thought that it would be interesting because we all like watching Football and we wanted to know if our teams have a worse chance of winning if they have to travel a further distance.

## Data Sources

At least three real-world sources, collected with at least two methods (web scraping, API,
LLM extraction from text).

| Source | Link | Method | One row is | Code |
|---|---|---|---|---|
| [API Sports & OpenCage] | [https://dashboard.api-football.com/ & https://opencagedata.com/dashboard] | API | [one listing on one date] | `markdowns/01_acquire.Rmd` |
| Nfl Data and Player Summary Stats | [https://github.com/nflverse/nfldata] [https://github.com/nflverse/nflverse-data/releases/tag/stats_player]| [ Web Scraping] | [WR Rec Yards and Miles Traveled] | [Evan Ticar R Markdown ] |
| News articles: projected travel miles and preseason Vegas win totals, 2022-2024 (12 articles, listed below) | See the list below | Web scraping + LLM extraction | one team in one season | `jack-hibbard/markdowns/01_acquire.Rmd` |

### Jack's sources (LLM extraction)

For each season there is a primary article (used in the data) and a second outlet (used only to check it).

**Travel miles and time zones**

| Season | Primary | Check |
|---|---|---|
| 2022 | [Yahoo Finance (C. Popejoy)](https://finance.yahoo.com/news/travelling-distance-every-nfl-team-183339711.html) | [Yahoo Sports (List Wire)](https://sports.yahoo.com/many-miles-nfl-team-travel-214925409.html) |
| 2023 | [Yahoo Sports](https://sports.yahoo.com/32-nfl-team-travel-totals-141532544.html) | [49ers Webzone](https://www.49erswebzone.com/articles/168907-49ers-2nd-most-traveled-nfl-team-2023/) |
| 2024 | [CBS Sports](https://www.cbssports.com/nfl/news/nfl-schedule-2024-full-list-of-how-many-miles-each-team-will-travel-and-time-zones-they-will-cross/) | [Bleacher Report](https://bleacherreport.com/articles/10121164-nfl-schedule-release-2024-travel-mileage-totals-for-all-32-teams-ahead-of-reveal) |

**Preseason Vegas win totals**

| Season | Primary | Check |
|---|---|---|
| 2022 | [Yahoo Sports (Tipico lines, 8/28)](https://ca.sports.yahoo.com/news/nfl-betting-guide-jets-inspire-195049602.html) | [Sports Illustrated (9/2)](https://www.si.com/nfl/2022/09/02/win-total-predictions-fan-nation-2022) |
| 2023 | [Bleacher Report (DraftKings lines, 9/4)](https://bleacherreport.com/articles/10087903-nfl-2023-overunder-wins-breakdown-for-all-32-teams) | [Fox Sports (9/4)](https://www.foxsports.com/stories/nfl/2023-nfl-over-under-win-total-odds-predictions-picks-for-all-32-teams) |
| 2024 | [SportsBettingDime (DraftKings lines, 8/31)](https://www.sportsbettingdime.com/?p=631528) | [Fox Sports (8/22)](https://www.foxsports.com/stories/nfl/2024-25-nfl-over-under-win-total-odds-predictions-picks-all-32-teams) |

**Team records:** [ESPN standings API](https://site.api.espn.com/apis/v2/sports/football/nfl/standings) (wins, losses, ties, home and road records), joined to the articles on team and season.

**LLM:** OpenAI gpt-5.6-luna through the R package `ellmer`, with a fixed output schema. Every number comes with the exact quote it was read from, and the results are saved in `jack-hibbard/data/raw/` so the pipeline runs without an API key.

## Pipeline

| Step | File | What it does |
|---|---|---|
| 1. Acquire | `markdowns/01_acquire.Rmd` | [ ] |
| 2. Clean and transform | `markdowns/02_clean.Rmd` | [ ] |
| 3. Merge | `markdowns/03_merge.Rmd` | [ ] |
| 4. Validate and summarize | `markdowns/04_validate.Rmd` | [ ] |

Raw files go in `data/raw/`; the cleaned and merged files go in `data/processed/`.

## How to Reproduce

1. R version: [4.x.x]. Packages: [list them, or point to the setup chunk that installs them].
2. API keys: create a `.Renviron` file in this folder with these names (values are your own):
   - `[KEY_NAME]=`
3. Knit the four files in `markdowns/` in order, 01 to 04.

## The Final Dataset

- File: `data/processed/[name].csv`
- One row is: [ ]
- Rows and columns: [ ]

| Column | Type | Description | Source |
|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] |

## Data Issues and How We Handled Them

[Missing values, inconsistent formats, duplicate records, mismatched keys: what you found and what you did.]

## Validation Table

The observations that break an expected rule (impossible values, duplicates, invalid labels or
codes, failed joins). Produced in `markdowns/04_validate.Rmd`.

| Rule | Rows that break it | What we did |
|---|---|---|
| [ ] | [ ] | [ ] |

## Limitations

[Assumptions, gaps in the data, and what the dataset cannot answer.]
