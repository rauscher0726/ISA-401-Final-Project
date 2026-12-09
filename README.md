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
| Evan Ticar | [Web scraping  ] | [ ] |
| Jack Hibbard | [ ] | [ ] |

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
| Nfl Data and Player Summary Stats | [https://github.com/nflverse/nfldata] [https://github.com/nflverse/nflverse-data/releases/tag/stats_player]| [ Web Scraping] | [ ] | [ ] |
| [name] | [url] | [ LLM extraction ] | [ ] | [ ] |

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
