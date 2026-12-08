01 Acquire (Jack’s LLM section)
================

- [Source 1: News articles (web scraping, text
  only)](#source-1-news-articles-web-scraping-text-only)
- [Source 2: Team records by season (API, ESPN) — STAND-IN for
  Andrew](#source-2-team-records-by-season-api-espn--stand-in-for-andrew)
- [Source 3: LLM extraction — JACK](#source-3-llm-extraction--jack)
- [Save the raw data](#save-the-raw-data)

> **Scope.** Team umbrella: *does travel affect NFL teams’ records?*
> Seasons **2022–2024**. **Jack’s question:** do the teams that travel
> the most fall short of what Las Vegas expected them to win? Raw
> records mix up travel with team quality (the West Coast teams that fly
> the most are often good teams). Comparing each team to its **preseason
> win total** takes team quality out, because the betting market already
> priced it in.
>
> Jack’s part = **LLM extraction** of two things from news articles:
> projected travel miles and preseason win totals. Records come from
> ESPN’s API (a **stand-in for Andrew’s API piece**).

## Source 1: News articles (web scraping, text only)

Two kinds of article, each republished by outlets in their own layout
(photo-gallery captions, “Team, miles” lists, tables, team-by-team
betting write-ups). We collect the text and let the LLM turn it into
rows.

- **Travel:** each May, Bill Speros (Boston Herald, now Bookies.com)
  projects every team’s regular-season travel: straight-line air miles
  between stadiums and time-zone changes.
- **Win totals:** sportsbooks post an over/under on each team’s wins. We
  use **late-preseason lines (late Aug / early Sep)**, the market’s last
  expectation before kickoff.

Each season has a **primary** article (all 32 teams; the value we use)
and a **secondary** article (another outlet’s copy or another book’s
line; never merged, only used to check the primary in `04`).

What one row is: **one article.**

``` r
articles <- tribble(
  ~article_id,       ~dataset,     ~season, ~role,       ~outlet,                         ~url,
  "2022_yahoofin",   "travel",     2022,    "primary",   "Yahoo (C. Popejoy)",            "https://finance.yahoo.com/news/travelling-distance-every-nfl-team-183339711.html",
  "2022_listwire",   "travel",     2022,    "secondary", "Yahoo (List Wire)",             "https://sports.yahoo.com/many-miles-nfl-team-travel-214925409.html",
  "2023_yahoo",      "travel",     2023,    "primary",   "Yahoo Sports",                  "https://sports.yahoo.com/32-nfl-team-travel-totals-141532544.html",
  "2023_49erswz",    "travel",     2023,    "secondary", "49ers Webzone",                 "https://www.49erswebzone.com/articles/168907-49ers-2nd-most-traveled-nfl-team-2023/",
  "2024_cbs",        "travel",     2024,    "primary",   "CBS Sports",                    "https://www.cbssports.com/nfl/news/nfl-schedule-2024-full-list-of-how-many-miles-each-team-will-travel-and-time-zones-they-will-cross/",
  "2024_br",         "travel",     2024,    "secondary", "Bleacher Report",               "https://bleacherreport.com/articles/10121164-nfl-schedule-release-2024-travel-mileage-totals-for-all-32-teams-ahead-of-reveal",
  "2022_wt_yahoo",   "win_total",  2022,    "primary",   "Yahoo Sports (Tipico, 8/28)",   "https://ca.sports.yahoo.com/news/nfl-betting-guide-jets-inspire-195049602.html",
  "2022_wt_si",      "win_total",  2022,    "secondary", "Sports Illustrated (9/2)",      "https://www.si.com/nfl/2022/09/02/win-total-predictions-fan-nation-2022",
  "2023_wt_br",      "win_total",  2023,    "primary",   "Bleacher Report (DraftKings, 9/4)", "https://bleacherreport.com/articles/10087903-nfl-2023-overunder-wins-breakdown-for-all-32-teams",
  "2023_wt_fox",     "win_total",  2023,    "secondary", "Fox Sports (9/4)",              "https://www.foxsports.com/stories/nfl/2023-nfl-over-under-win-total-odds-predictions-picks-for-all-32-teams",
  "2024_wt_sbd",     "win_total",  2024,    "primary",   "SportsBettingDime (DraftKings, 8/31)", "https://www.sportsbettingdime.com/?p=631528",
  "2024_wt_fox",     "win_total",  2024,    "secondary", "Fox Sports (8/22)",             "https://www.foxsports.com/stories/nfl/2024-25-nfl-over-under-win-total-odds-predictions-picks-all-32-teams"
)

get_article_text <- function(url) {
  page <- request(url) |>
    req_user_agent("Mozilla/5.0 (Macintosh) ISA 401 class project") |>
    req_timeout(30) |>                  # some sites stall instead of answering
    req_retry(max_tries = 3) |>
    req_perform() |>
    resp_body_string() |>
    read_html()
  xml2::xml_remove(html_elements(page, "script, style, noscript, nav, footer"))
  # Keep table cells apart: without this "1." "Chargers" "37,086" "42" collapse to
  # "1.Chargers37,08642" and miles can't be told from time zones.
  cells <- html_elements(page, "td, th")
  xml2::xml_text(cells) <- paste0(xml2::xml_text(cells), " | ")
  html_text2(html_element(page, "body")) |>
    str_replace_all("[ \t]+", " ") |>   # squish spaces but keep line breaks
    str_replace_all("\\s*\\n\\s*", "\n") |>
    str_trim()
}

articles <- articles |>
  mutate(text = map_chr(url, get_article_text),
         n_chars = nchar(text),
         scraped_on = Sys.Date())

articles |> select(article_id, dataset, role, outlet, n_chars)
```

    ## # A tibble: 12 × 5
    ##    article_id    dataset   role      outlet                              n_chars
    ##    <chr>         <chr>     <chr>     <chr>                                 <int>
    ##  1 2022_yahoofin travel    primary   Yahoo (C. Popejoy)                     5557
    ##  2 2022_listwire travel    secondary Yahoo (List Wire)                      7339
    ##  3 2023_yahoo    travel    primary   Yahoo Sports                           4299
    ##  4 2023_49erswz  travel    secondary 49ers Webzone                          5726
    ##  5 2024_cbs      travel    primary   CBS Sports                             3541
    ##  6 2024_br       travel    secondary Bleacher Report                        4712
    ##  7 2022_wt_yahoo win_total primary   Yahoo Sports (Tipico, 8/28)           16283
    ##  8 2022_wt_si    win_total secondary Sports Illustrated (9/2)              19059
    ##  9 2023_wt_br    win_total primary   Bleacher Report (DraftKings, 9/4)     45797
    ## 10 2023_wt_fox   win_total secondary Fox Sports (9/4)                      32173
    ## 11 2024_wt_sbd   win_total primary   SportsBettingDime (DraftKings, 8/3…    9472
    ## 12 2024_wt_fox   win_total secondary Fox Sports (8/22)                     24106

``` r
stopifnot(all(articles$n_chars > 1000))   # a blocked or empty page fails loudly here
```

## Source 2: Team records by season (API, ESPN) — STAND-IN for Andrew

ESPN’s public standings endpoint returns every team’s overall, home, and
road record for a season. Swap this chunk for Andrew’s API code when the
team merges.

What one row is: **one team in one regular season.**

``` r
get_standings <- function(season) {
  resp <- request("https://site.api.espn.com/apis/v2/sports/football/nfl/standings") |>
    req_url_query(season = season) |>
    req_retry(max_tries = 3) |>
    req_perform() |>
    resp_body_json()
  map_dfr(resp$children, \(conf) map_dfr(conf$standings$entries, \(e) {
    stats <- set_names(map_chr(e$stats, \(s) as.character(s$displayValue %||% NA)),
                       map_chr(e$stats, "name"))
    tibble(season = season, conference = conf$abbreviation,
           team = e$team$displayName, team_abbr = e$team$abbreviation,
           wins = stats["wins"], losses = stats["losses"], ties = stats["ties"],
           overall = stats["overall"], home = stats["Home"], road = stats["Road"],
           point_diff = stats["pointDifferential"])
  }))
}

standings_raw <- map_dfr(2022:2024, get_standings)
count(standings_raw, season)
```

    ## # A tibble: 3 × 2
    ##   season     n
    ##    <int> <int>
    ## 1   2022    32
    ## 2   2023    32
    ## 3   2024    32

``` r
stopifnot(nrow(standings_raw) == 96)
```

## Source 3: LLM extraction — JACK

The model (`ellmer` + OpenAI `gpt-5.6-luna`, as in class) reads one
article at a time and fills a fixed schema. Same three rules for both
datasets:

- **Team names are restricted to ESPN’s 32 names** (Source 2), so the
  output joins to the records with no fuzzy matching (“Niners”, “Bolts”,
  “Houton Texans” all map to one name).
- **No guessing:** a team the article doesn’t give a number for is left
  out.
- **Evidence:** for every row the model copies the exact words it read
  the number from. In `04` we check that each quote really appears in
  the article and contains that number.

What one row is: **one team in one season, as reported by one article.**

``` r
team_names <- sort(unique(standings_raw$team))
stopifnot(length(team_names) == 32)

team_field <- type_enum(team_names, "The team's full name. Map nicknames and typos ('Bolts', 'Niners', 'Houton Texans') to it.")
evidence_field <- type_string("The exact words from the article (copied character for character, at most 25 words) that show this team's number.")

type_travel <- type_object(
  teams = type_array(
    type_object(
      team = team_field,
      miles_traveled = type_number("This season's total projected miles for the team, exactly as written (no rounding)."),
      time_zones_crossed = type_number("This season's time-zone changes for the team if the article states them as a number; otherwise null.",
                                       required = FALSE),
      evidence = evidence_field
    ),
    "One entry per team that the article gives an exact season mileage total for. Skip approximate figures and any other season's figures."
  ),
  league_total_miles = type_number("The league-wide total miles for this season if the article states an exact figure; otherwise null.",
                                   required = FALSE)
)

type_win_total <- type_object(
  teams = type_array(
    type_object(
      team = team_field,
      win_total = type_number("The team's regular-season over/under win total (e.g. 10.5). If the article gives both an opening and a current/updated line, use the current one."),
      evidence = evidence_field
    ),
    "One entry per team that the article gives a season win total for. Ignore point spreads, odds like -110, playoff odds, and past seasons' records."
  )
)
```

``` r
# Calls cost money, so results are cached per article: only articles missing from the cache are
# sent to the model. Delete a CSV to force a full re-extraction of that dataset.
cache_path <- c(travel = "../data/raw/llm_travel_extracted.csv",
                win_total = "../data/raw/llm_win_totals_extracted.csv")
read_cache <- \(p) if (file.exists(p)) read_csv(p, show_col_types = FALSE) else tibble(article_id = character())
has_key <- nzchar(Sys.getenv("OPENAI_API_KEY"))

extract_one <- function(article_id, dataset, season, text) {
  chat <- chat_openai(
    model = "gpt-5.6-luna",
    system_prompt = "You turn sports articles into data. Use only figures written in the article.
                     Never estimate, round, or fill in a team that is not listed.",
    params = params(reasoning_effort = "none")
  )
  task <- if (dataset == "travel") {
    paste0("Season: ", season, ". Extract each team's projected ", season, " regular-season travel.")
  } else {
    paste0("Season: ", season, ". Extract each team's ", season, " regular-season win total (over/under).")
  }
  out <- chat$chat_structured(paste0(task, "\n\nArticle:\n", text),
                              type = if (dataset == "travel") type_travel else type_win_total)
  teams <- as_tibble(out$teams)
  if (nrow(teams) == 0) teams <- tibble(team = NA_character_, evidence = NA_character_)
  teams <- mutate(teams, article_id = article_id, .before = 1)
  if (dataset == "travel") teams <- mutate(teams, league_total_stated = out$league_total_miles %||% NA_real_)
  teams
}

llm <- map(c(travel = "travel", win_total = "win_total"), \(d) {
  cache <- read_cache(cache_path[[d]])
  to_do <- articles |> filter(dataset == d, !article_id %in% cache$article_id)
  if (nrow(to_do) > 0 && !has_key) {
    stop("These articles are not in ", cache_path[[d]], " and no OPENAI_API_KEY is set: ",
         paste(to_do$article_id, collapse = ", "))
  }
  if (nrow(to_do) > 0) {
    new_rows <- pmap_dfr(select(to_do, article_id, dataset, season, text), extract_one) |>
      mutate(extracted_on = Sys.Date(), model = "gpt-5.6-luna")
    cache <- bind_rows(cache, new_rows)
    write_csv(cache, cache_path[[d]])
  }
  cache |> filter(article_id %in% articles$article_id[articles$dataset == d])
})

map(llm, \(x) count(x, article_id, name = "rows_extracted"))
```

    ## $travel
    ## # A tibble: 6 × 2
    ##   article_id    rows_extracted
    ##   <chr>                  <int>
    ## 1 2022_listwire             32
    ## 2 2022_yahoofin             32
    ## 3 2023_49erswz              32
    ## 4 2023_yahoo                32
    ## 5 2024_br                   32
    ## 6 2024_cbs                  32
    ## 
    ## $win_total
    ## # A tibble: 6 × 2
    ##   article_id    rows_extracted
    ##   <chr>                  <int>
    ## 1 2022_wt_si                32
    ## 2 2022_wt_yahoo             31
    ## 3 2023_wt_br                32
    ## 4 2023_wt_fox               32
    ## 5 2024_wt_fox               32
    ## 6 2024_wt_sbd               32

## Save the raw data

``` r
write_csv(select(articles, -text), "../data/raw/articles_index.csv")
write_rds(articles, "../data/raw/articles_text.rds")   # full text, kept for the LLM audit in 04
write_csv(standings_raw, "../data/raw/standings_raw.csv")
```
