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
| Andrew Rauscher | The API section as well as three visuals | [[https://USERNAME.github.io/portfolio/#...]](https://github.com/rauscher0726/business_intelligence) |
| Evan Ticar | Web scraping data visuals where I built 3 visuals and made the Tableau project | [ https://github.com/evanticar/business_intelligence/blob/main/Data/ISA%20401%20Final%20Project] |
| Jack Hibbard | The LLM extraction section. I scraped 12 news articles in R, used an LLM to pull each team's projected travel miles and preseason Vegas win total into a table, checked every number against its article, merged it with ESPN records into one row per team per season (96 rows), and built the travel vs. Vegas analysis and charts. | [jack-hibbard/](jack-hibbard/) · [Tableau Public](https://public.tableau.com/app/profile/jack.hibbard/viz/jack_travel_vs_vegas_public) |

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
| 1. Acquire | `markdowns/01_acquire.Rmd` | **Andrew:** pulls every 2022–2024 game from API-Sports and geocodes 35 cities with OpenCage. **Evan:** scrapes 96 team schedules from ESPN and downloads three seasons of nflverse weekly player stats. **Jack:** scrapes 12 news articles, pulls ESPN standings, and has an LLM extract each team's travel miles, time zones, and win total, with a word-for-word evidence quote. Saved API and LLM results are reused, so a re-knit makes no paid calls. |
| 2. Clean and transform | `markdowns/02_clean.Rmd` | **Andrew:** keeps the regular season, fixes city spellings, flags the suspended game and the international games, reshapes to one row per team per game, and checks every geocoded city. **Evan:** turns schedules into team-season records and round-trip miles, maps ESPN and nflverse team codes to full names, and rebuilds his yardage from the nflverse player stats. **Jack:** splits home and road records, stops on duplicate LLM rows, and keeps one travel figure and one win total per team-season, with the second outlet's value alongside for comparison. |
| 3. Merge | `markdowns/03_merge.Rmd` | **Andrew:** joins games to coordinates and calculates the straight-line miles of every trip. **Evan:** adds full team names to his team-season table. **Jack:** joins standings, travel miles, and win totals, and adds travel tiers and wins vs. Vegas. **Shared:** builds the final dataset (one row per team per season, all three members) and a game-level dataset (Andrew and Evan). |
| 4. Validate and summarize | `markdowns/04_validate.Rmd` | Runs 42 validation rules (each tagged with its owner) and writes the validation table; checks the LLM against the article text, a second pattern-based read, and six planted errors; compares the three members' records and travel measures; produces each member's results, the data dictionaries, and Jack's presentation charts. |

Raw files go in `data/raw/` (one folder per member: `andrew/`, `evan/`, `jack/`); the cleaned and merged files go in `data/processed/`. Jack's charts are saved to `figures/`.

## How to Reproduce

1. R version: 4.6.1 (2026-06-24 ucrt). Packages: httr, jsonlite, dplyr, curl, knitr, tidyverse, httr2, rvest, ellmer, broom (and rmarkdown to knit). The first chunk of `01_acquire.Rmd` (`shared-install-packages`) installs any that are missing.
2. API keys: create a `.Renviron` file in this folder with these names (values are your own):
   - `APISPORTS_KEY=`
   - `OPENCAGE_KEY=`
   - `OPENAI_API_KEY=` (needed only if an article is missing from Jack's saved LLM output)

   Leave the last line of the file blank. Keep these files in `data/raw/` so a re-knit matches our results and makes no paid calls:
   - `data/raw/evan/nfl_travel_skill_yards_by_game.csv`: Evan's game-level file. The code for its venue and trip-mile columns is not included (see Limitations).
   - `data/raw/jack/llm_travel_extracted.csv` and `llm_win_totals_extracted.csv`: Jack's saved LLM output.

   Everything else is downloaded on the first knit and reused afterward. To pull everything again, set `refresh_data <- TRUE` in `01_acquire.Rmd`.
3. Knit the four files in `markdowns/` in order, 01 to 04.

## The Final Dataset

- File: `data/processed/nfl_team_season_merged.csv`
- One row is: one NFL team in one regular season (2022, 2023, or 2024). This is the one level at which all three members' data meet.
- Rows and columns: 96 rows (32 teams × 3 seasons) and 35 columns, with no blank values.

Column prefixes show whose data each column came from: `api_` Andrew, `espn_` Evan, and `stand_`, `art_`, `vegas_` Jack.

| Column | Type | Description | Source |
|---|---|---|---|
| season | integer | NFL season (2022, 2023, or 2024) | All three (join key) |
| team | text | Team's full name | All three (join key) |
| conference | text | AFC or NFC | Jack: ESPN standings |
| team_abbr | text | ESPN team abbreviation | Jack: ESPN standings |
| api_wins | integer | Wins, counted from the API-Sports game results | Andrew: API-American-Football |
| api_losses | integer | Losses, counted from the API-Sports game results | Andrew: API-American-Football |
| api_ties | integer | Ties, counted from the API-Sports game results | Andrew: API-American-Football |
| api_road_miles_roundtrip | integer | Season road travel: straight-line miles from the team's home city to each road venue, doubled for the trip home | Andrew: derived (API-Sports + OpenCage) |
| espn_wins | integer | Wins, counted from the ESPN team schedules | Evan: ESPN schedule feed (web scraping) |
| espn_losses | integer | Losses, counted from the ESPN team schedules | Evan: ESPN schedule feed (web scraping) |
| espn_ties | integer | Ties, counted from the ESPN team schedules | Evan: ESPN schedule feed (web scraping) |
| espn_miles_traveled | integer | Season road travel: round trip from the team's stadium to each road opponent's stadium | Evan: derived (ESPN schedules + his stadium table) |
| stand_games | integer | Games played (16 for the 2022 Bills and Bengals) | Jack: ESPN standings |
| stand_wins | integer | Wins | Jack: ESPN standings |
| stand_losses | integer | Losses | Jack: ESPN standings |
| stand_ties | integer | Ties | Jack: ESPN standings |
| stand_win_pct | decimal | Win percentage, a tie counted as half a win | Jack: derived from ESPN standings |
| stand_home_win_pct | decimal | Home win percentage | Jack: derived from ESPN standings |
| stand_road_win_pct | decimal | Road win percentage | Jack: derived from ESPN standings |
| stand_point_diff | integer | Points scored minus points allowed | Jack: ESPN standings |
| art_miles_traveled | integer | Projected season travel miles from the primary news article | Jack: news articles, read by the LLM |
| art_miles_rank | integer | Rank within the season (1 = most miles) | Jack: derived |
| art_miles_z | decimal | Miles as a z-score within the season (0 = average team) | Jack: derived |
| art_time_zones_crossed | integer | Time-zone changes for the season, from the article | Jack: news articles, read by the LLM |
| art_tz_z | decimal | Time zones as a z-score within the season | Jack: derived |
| art_travel_tier | text | Top 8 (most miles), Middle 16, or Bottom 8 (fewest miles) within the season | Jack: derived |
| art_travel_source | text | Outlet of the article the miles came from | Jack: news articles |
| art_travel_disputed | TRUE/FALSE | TRUE if the second outlet gives different miles or time zones | Jack: derived |
| vegas_win_total | decimal | Preseason over/under win total | Jack: news articles, read by the LLM |
| vegas_source | text | Outlet (and sportsbook and date, where given) of the win total | Jack: news articles |
| vegas_filled_from_secondary | TRUE/FALSE | TRUE if the primary article had no line for the team and the second outlet's was used | Jack: derived |
| vegas_disputed | TRUE/FALSE | TRUE if the two outlets' lines differ by more than 1 win | Jack: derived |
| wins_17 | decimal | Wins on a 17-game basis (win % × 17), so the 16-game 2022 Bills and Bengals compare fairly | Jack: derived |
| wins_vs_vegas | decimal | wins_17 minus the win total (positive = won more than Vegas expected) | Jack: derived |
| vegas_result | text | Over, Under, or Push against the win total | Jack: derived |

Game-level companion: `data/processed/nfl_team_games_merged.csv` has one row per team per regular-season game: 1,632 rows (816 games × 2 teams) and 41 columns, from Andrew's and Evan's data. Our Tableau distance charts use this file. Its data dictionary is in section 4.5 of `04_validate.Rmd`.

## Data Issues and How We Handled Them

**Andrew (API-Sports and OpenCage)**

- Mixed game types: the API returns preseason, playoff, and Pro Bowl games, and preseason weeks reuse the labels "Week 1" to "Week 3". We filtered on the `stage` field, never on `week`, leaving 272 regular-season games per season.
- Inconsistent city spelling: the Patriots' city is "Foxboro" in 2022 and "Foxborough" in 2023–2024, and São Paulo had no accent. We standardized both, so each place maps to one point.
- A game with a winner that was never finished: Bills at Bengals (January 2, 2023) was suspended after Damar Hamlin's cardiac arrest, but the API lists Cincinnati as the winner. We marked it a no contest, with no winner or loser.
- Ties: Colts at Texans and Commanders at Giants (both 2022) have no winner. Their `win` value is blank, so they don't count as wins or losses.
- Home teams that traveled: 15 international games (London, Munich, Frankfurt, Mexico City, São Paulo) and the Bills' 2022 home game moved to Detroit. Distances use the actual venue, and an `international` flag marks the games abroad.
- Ambiguous city names: names such as Glendale, Arlington, and Cleveland exist in several states. Each search included the state or country, and every result was checked for the right country, the right state, and a location inside the continental US before it was saved.
- Santa Clara: it was matched to Santa Clara County rather than the city, about 20 miles from Levi's Stadium. We kept it, because the shift is too small to change any distance group.

**Evan (ESPN schedules and nflverse)**

- Mismatched team keys: ESPN uses abbreviations (ARI, WSH), nflverse uses its own codes (LA for the Rams, WAS for Washington), and the API uses full names. A crosswalk maps them all to full names.
- The suspended Bills-Bengals game: ESPN's schedules leave it out, so Buffalo and Cincinnati show 16 games in 2022. This is expected and kept.
- Negative yardage: 23 team-games have negative WR or TE receiving yards. These are real (a player can lose yards on a catch) and small, so they are kept.
- Which position field to use: nflverse has two, `position` and `position_group`, which differ for fullbacks. The rebuild tries both and keeps the one that matches Evan's file. The rebuilt yards match his file on all 1,630 team-games.
- International flag stored as text: Evan's file writes it as `True`/`False`, which R read as text, so it first appeared to disagree with Andrew's flag on all 1,630 rows. We converted it to TRUE/FALSE in `02_clean.Rmd`, and the two flags then agree on every row.

**Jack (news articles, ESPN standings, and LLM extraction)**

- Scraped tables ran together: "1." "Chargers" "37,086" "42" became "1.Chargers37,08642". The scraper adds a separator between table cells, so miles and time zones stay apart.
- Typos in the articles: for example "Houton Texans" and "9.500 miles". The LLM maps nicknames and typos to the 32 official team names, and the pattern-based read in step 4 accepts the dotted number.
- Missing values: the 2022 primary win-total article had no line for the Browns, who were off the board while Deshaun Watson's suspension was unsettled. We used the second outlet's line (9.5) and marked it in `vegas_filled_from_secondary`.
- Numbers the article implies but doesn't write: List Wire gives the 2022 Rams as "top the 17,000-mile mark by 204" and the Patriots as "56 short of" 19,000. The LLM returned 17,204 and 18,944, which three rules flag. We checked both against the text and kept them.
- Outlets that disagree: 11 team-seasons, 10 of them in 2023. We kept the primary article's figure, and the sensitivity check shows the result doesn't depend on that choice (see Validation Table). One looks like an error in the article: Yahoo's 2023 Tampa Bay figure (23,764) is exactly its 2022 figure, while the second outlet gives 18,056 and our own two measures give 17,892 and 17,880.
- Unequal games played: the 2022 Bills and Bengals played 16 games, so wins are put on a 17-game basis before comparing with Vegas.

**Shared (merging the three)**

- Different team-name formats: everyone's data is joined on full team name and season, after each member's crosswalk. The join keys are checked for duplicates first, and the team-season join uses `full_join` so a mismatch would appear as extra rows. All 96 team-seasons matched across all three members.
- The suspended game in the game-level join: its 2 team-game rows have no match in Evan's file, because his file leaves that game out. They are kept with Evan's columns blank.

## Validation Table

The observations that break an expected rule (impossible values, duplicates, invalid labels or
codes, failed joins). Produced in `markdowns/04_validate.Rmd`.

| Rule | Rows that break it | What we did |
|---|---|---|
| [Andrew] A team appears once per game (no duplicate team-game rows) | 0 | None found, no action needed |
| [Andrew] Every row has a travel distance (no failed coordinate joins) | 0 | None found, no action needed |
| [Andrew] Result is Win, Loss, Tie, or No contest | 0 | None found, no action needed |
| [Andrew] win is blank only for ties and the no contest game | 0 | None found, no action needed |
| [Andrew] point_margin equals team score minus opponent score | 0 | None found, no action needed |
| [Andrew] Home teams do not travel | 16 | Kept. 15 are international games and 1 is a game moved to a neutral site (Bills in Detroit, 2022); the `international` column flags the games abroad |
| [Andrew] Away teams travel at least 1 mile | 2 | Kept. These are visits to a shared stadium (Giants/Jets, Rams/Chargers); the distance charts filter them out using `travel_bucket` |
| [Andrew] Each season has 272 regular-season games (544 team rows) | 0 | None found, no action needed |
| [Evan] A team appears once per game in the skill-yards file | 0 | None found, no action needed |
| [Evan] Yardage values are not negative | 23 | Kept after review. Negative receiving yardage happens when a player loses yards on a catch; the values are small |
| [Evan] RB scrimmage yards equal rushing plus receiving yards | 0 | None found, no action needed |
| [Evan] Home games have 0 trip miles | 0 | None found, no action needed |
| [Evan] Every team abbreviation maps to a team name | 0 | None found, no action needed |
| [Evan] Each team plays 17 completed games per season (ESPN schedules) | 2 | Kept. The suspended Bills-Bengals game is excluded, so Buffalo and Cincinnati show 16 games in 2022 |
| [Evan] Every ESPN team-season has road miles | 0 | None found, no action needed |
| [Evan] Yards in the skill-yards file match the nflverse weekly player stats | 0 | None found, no action needed |
| [Jack] LLM: same team twice in one article | 0 | None found, no action needed |
| [Jack] LLM: primary article without exactly 32 teams (travel) | 0 | None found, no action needed |
| [Jack] Primary win-total article without 32 teams (gap filled from the second outlet) | 1 | 2022 Browns: used the second outlet's line and marked it in `vegas_filled_from_secondary` |
| [Jack] LLM: value not in the article text (possible hallucination) | 2 | 2022 List Wire Rams and Patriots: the article implies the number ("top the 17,000-mile mark by 204", "56 short of" 19,000). Checked against the text and kept |
| [Jack] LLM: evidence quote not found word for word in the article | 0 | None found, no action needed |
| [Jack] LLM: evidence quote does not contain the extracted value | 2 | Same two rows as above; checked and kept |
| [Jack] LLM: disagrees with the rule-based parse | 2 | Same two rows as above: the LLM did the arithmetic the article implies, which the pattern-based read cannot. LLM value kept |
| [Jack] LLM: impossible miles (< 5,000 or > 45,000) | 0 | None found, no action needed |
| [Jack] LLM: impossible time zones (< 0 or > 60) | 0 | None found, no action needed |
| [Jack] LLM: impossible win total (< 2.5 or > 13.5) | 0 | None found, no action needed |
| [Jack] LLM: a season's 32 win totals don't add up to about 272 games (265–280) | 0 | None found, no action needed |
| [Jack] Failed join: LLM row with no matching record | 0 | None found, no action needed |
| [Jack] Missing: team-season without miles or win total | 0 | None found, no action needed |
| [Jack] Records: games played is not 17 (except the cancelled 2022 Bills-Bengals game) | 0 | None found, no action needed |
| [Jack] Records: home + road games don't equal games played | 0 | None found, no action needed |
| [Jack] Sources disagree: second travel copy differs (primary kept) | 11 | Kept the primary outlet's figure and saved the rows in `jack_source_disagreements.csv`. The sensitivity check gives r = −0.014 (primary), −0.025 (second outlet's values), and −0.057 (disputed rows dropped), so the conclusion doesn't change |
| [Jack] Sources disagree: second win total differs by more than 1 win (primary kept) | 0 | None found, no action needed |
| [Shared] Every API team-game row finds a match in the skill-yards file | 2 | Kept (left join). These are the suspended Bills-Bengals rows, which Evan's file leaves out |
| [Shared] Both sources agree on the opponent | 0 | None found, no action needed |
| [Shared] Both sources agree on the team's score | 0 | None found, no action needed |
| [Shared] Both sources agree on whether the game was international | 0 | First flagged all 1,630 rows because Evan's flag was stored as the text "True"/"False". Converted it to TRUE/FALSE in `02_clean.Rmd`; the flags then agree on every row |
| [Shared] Trip distances agree within 100 miles | 0 | None found, no action needed |
| [Shared] Every team-season is found in all three members' data (no failed joins) | 0 | None found, no action needed |
| [Shared] Win-loss-tie records agree between the API data (Andrew) and the ESPN schedules (Evan) | 0 | None found, no action needed |
| [Shared] Win-loss-tie records agree between the API data (Andrew) and the ESPN standings (Jack) | 0 | None found, no action needed |
| [Shared] Season road miles agree within 10% | 15 | Kept both. Evan measures to the designated home team's stadium and Andrew to the actual venue, so teams that played abroad differ |

Two further checks back up the LLM extraction. All six planted errors were caught: a changed value, an invented value, a fake quote, transposed digits, wrong time zones, and a duplicate row. The three members' season travel measures are also strongly correlated: Andrew and Evan r = 0.906, Andrew and Jack 0.873, Evan and Jack 0.809.

## Limitations

- We can't answer whether travel causes teams to win or lose. The data shows association only. Jack's comparison with the Vegas win total accounts for team quality, but Andrew's and Evan's game-level results do not, and team quality is likely a much bigger driver of results than travel.
- The three travel measures differ by design:
  - Andrew's are straight-line distances between city-level coordinates, not flight paths.
  - Evan's use stadium coordinates and measure games abroad to the designated home team's stadium instead of the actual venue.
  - Jack's are preseason projections published in news articles, not measured travel.
- Santa Clara was matched to the county, which shifts the 49ers' location by about 20 miles in Andrew's distances.
- The LLM-extracted values were checked against the article text, a second pattern-based read, and planted errors, but they are only as accurate as the 12 articles. One article figure (2023 Buccaneers) appears to be carried over from the year before.
- Win totals are one outlet's late-preseason line per season; lines differ by sportsbook and date.
- Evan's game-level file: its yards are reproduced exactly from nflverse's player stats, but the code that built its game list, venues, and trip miles (from nflverse's schedule data and Evan's stadium table) was not included, so those columns are used as provided.
- Articles can change or disappear: the saved text from our scrape is used unless the data is refreshed.
- Small sample: only three seasons are included. Each game-level distance group has only 146 to 247 away games, and there are only 96 team-seasons, so small differences can be chance.
- Missing travel factors: rest days, weather, and game-by-game time zones are not included. Time zones crossed are available only per season, from Jack's articles.
