# US baby name forecasts: rising names for 2027 and AI predictions for 2030–2050

Two small open datasets from [BabyNameScore](https://www.babynamescore.com), built on US Social Security Administration (SSA) birth counts.

- **Scottie** is forecast to go from #126 to about #70 for US girls in 2027, after 14 straight years of growth (166 babies in 2020, 2,228 in 2025).
- Asked for the most popular names of 2050, ChatGPT, Gemini and Claude rarely stick with today's leaders: only 5 of their 30 top-five picks are in the 2025 top 10.

## 1. `rising_2027_forecast.csv`: names forecast to rise by 2027

126 rows (62 girls, 64 boys) in three groups. The full list with the story behind each name: **[The baby names rising in 2027](https://www.babynamescore.com/baby-names-rising-2027)**.

| column | meaning |
|---|---|
| `sex` | `F` or `M` |
| `group` | `enter_top100_2027`: forecast to enter the US top 100 in 2027 · `top500_biggest_movers`: inside the 2025 top 500, the largest forecast climb in rank · `below_top500_fast_risers_top25`: fast risers outside the top 500 |
| `group_rank` | order inside the group, as on the page (the top 500 group is ordered by `forecast_rank_gain`) |
| `name` | SSA spelling |
| `rank_2025` | US rank in 2025 |
| `births_2015`, `births_2020`, `births_2022`, `births_2024`, `births_2025` | US births in that year (blank = fewer than 5, which SSA does not publish) |
| `forecast_births_2027` | point forecast for 2027 |
| `forecast_births_2027_low`, `forecast_births_2027_high` | 10th and 90th percentile of the forecast |
| `forecast_rank_2027` | forecast US rank in 2027 |
| `forecast_rank_gain` | `rank_2025` minus `forecast_rank_2027` |
| `forecast_pct_change_2025_2027` | forecast change in births from 2025 to 2027, in percent |
| `us_growth_streak_years` | consecutive years of US growth up to 2025 |
| `evidence` | one-line summary of the US trend and of other countries' birth data |
| `name_page` | the name's page on BabyNameScore, when there is one |

A name can enter the top 100 with flat births when the names above it shrink faster; Parker (boys) is one.

## 2. `name_time_machine_ai_predictions.csv`: what ChatGPT, Gemini and Claude predict

480 rows: 4 target years × 2 sexes × 3 models × top 20.

In November 2026 we asked ChatGPT, Gemini and Claude the same names-only question five times for each year: which names will be most popular for US babies in 2030, 2035, 2040 and 2050. Each model's combined top 20 is a Borda count over its five runs (20 points for #1 down to 1 for #20).

| column | meaning |
|---|---|
| `target_year` | 2030, 2035, 2040 or 2050 |
| `sex` | `F` or `M` |
| `model` | `chatgpt`, `gemini` or `claude` (the consumer chat apps, November 2026) |
| `rank` | the model's combined rank, 1–20 |
| `name` | the name as the model wrote it |
| `runs_listed_of_5` | in how many of the 5 runs the name appeared |
| `rank_2025`, `births_2025` | actual SSA 2025 rank and births (blank if fewer than 5 births) |
| `name_page` | the name's page on BabyNameScore, when there is one |

Side-by-side lists: [2030](https://www.babynamescore.com/baby-names-2030) · [2035](https://www.babynamescore.com/baby-names-2035) · [2040](https://www.babynamescore.com/baby-names-2040) · [2050](https://www.babynamescore.com/baby-names-2050).

## Sources and license

SSA birth counts are US government data in the public domain. The forecasts, the AI-prediction collection and their curation are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Please credit: **BabyNameScore, https://www.babynamescore.com/baby-names-rising-2027**

To compare two names side by side, see [BabyNameScore comparisons](https://www.babynamescore.com/compare).
