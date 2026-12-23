# Netflix Strategy Report

An exploratory data analysis of **8,807 Netflix titles** (`6,131` Movies, `2,676` TV Shows) added between January 2008 and September 25, 2021, built with **Python, pandas, and matplotlib**.

## Key Questions & Findings

1. **Is Netflix moving from Movies to TV Shows?**
   Yes—gradually. TV Shows grew from **25.0%** of annual additions in 2018 to **33.7%** in partial-year 2021 (+8.7 percentage points).
   ![TV Share Trend](tv_share_trend.png)

2. **Which countries is Netflix betting on?**
   Exploding co-productions shows two distinct playbooks: movie-heavy volume engines (**United States**: 3,690 titles, 25.4% TV; **India**: 1,046 titles, 8.0% TV) vs. serialized TV hubs (**South Korea**: 73.6% TV; **Japan**: 62.6% TV).
   ![Top 10 Countries Mix](top10_countries_mix.png)

3. **How do age ratings and genres differ by country?**
   France skews most adult (`41.5% TV-MA`), Canada is the most family-friendly (`18.0% Children & Family`), India is heavily concentrated in `TV-14` (`54.7%`) and `Dramas` (`63.3%`), and Japan is dominated by `Anime Series` (`45.0%`).
   ![Country Ratings and Genres Heatmap](country_ratings_genres_heatmap.png)

4. **When is most content added?**
   Additions peak in **July (827 titles)** and **December (813 titles)**, with the slowest month in **February (563 titles)**.
   ![Monthly Content Additions](monthly_content_additions.png)

## Strategic Recommendation
India is Netflix's #2 market by catalog size (1,046 titles), yet only **8.0%** is TV Shows. Commissioning more local **Docuseries** (`0.9%` vs. `11.0%` UK), **Crime TV Shows** (`0.9%` vs. `6.0%` UK), and **Kids' TV** (`1.1%` vs. `13.7%` Canada) would balance its drama-heavy catalog and improve multi-week retention.

## Files
* `netflix_strategy_report.ipynb` — Complete analysis and visualization notebook
* `tv_share_trend.png`, `top10_countries_mix.png`, `country_ratings_genres_heatmap.png`, `monthly_content_additions.png` — Report charts

## Tools Used
Python, pandas, NumPy, matplotlib
