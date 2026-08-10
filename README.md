# YouTube Channel Analytics & Anomaly Detection

## Overview
An end-to-end data pipeline that pulls video performance data directly from the YouTube Data API v3, analyzes engagement patterns across 25 top creators, and flags statistically anomalous (viral/underperforming) videos using a z-score based detection method.

Unlike most portfolio projects built on static Kaggle CSVs, this project collects its own data live from Google's API — including building the ETL pipeline, handling rate limits, and cleaning real-world API data quirks.

## Objective
- Understand what drives engagement (likes + comments relative to views) across large YouTube channels
- Detect videos that performed unusually well or poorly relative to a channel's own baseline
- Test common assumptions (e.g. "bigger channels get lower engagement", "some days perform better") statistically rather than just visually

## Data Collection
- **Source:** YouTube Data API v3 (official Google API)
- **Scope:** 25 channels, 20 most recent videos each (~500 videos)
- **Method:** Used `channels().list()` and `playlistItems().list()` instead of `search()` wherever possible to minimize API quota cost (~3 units/channel vs. 100 units/channel for search) — a 96%+ quota reduction, which mattered since the free tier caps out at 10,000 units/day
- Data saved incrementally after every channel (checkpointing) so a mid-run failure never loses previously collected data

## Data Cleaning
- Converted API string fields to numeric types
- Found and removed a video with `views = 0` but non-zero likes/comments (a live API data inconsistency) that was producing `inf` values in engagement rate calculations
- Final dataset: 499 videos across 25 channels

## Feature Engineering
- `engagement_rate` = (likes + comments) / views
- `views_per_day` = views / days since upload (normalizes for video age when comparing older vs. newer content)
- `day_of_week`, `hour_published` extracted from upload timestamp

## Anomaly Detection
Used a per-channel z-score on `views_per_day` (threshold |z| > 1.5), computed **within each channel** rather than globally — since a "normal" MrBeast video and a "normal" small-channel video are on completely different scales.

**Result:** 42 anomalous videos identified out of 499.

**Pattern observed in anomaly titles:** High-performing outliers consistently used superlative language ("deadliest", "most dangerous", "hottest"), curiosity-gap framing ("Which one is cake?", "Guess The Footballer"), or personal-milestone hooks ("I'm finally 30"). This is a qualitative observation from manually reviewing the flagged titles, not a formal NLP analysis.

## Statistical Testing
- **Subscribers vs. engagement rate:** correlation = **-0.055** — negligible. Contrary to the common assumption that bigger channels have proportionally lower engagement, this sample shows no meaningful relationship.
- **Views vs. engagement rate:** correlation = **-0.34** (heatmap) — a moderate negative relationship. Highly-viewed videos tend to have proportionally lower engagement, likely because viral reach pulls in more casual viewers less likely to like/comment.
- **Day-of-week effect on engagement (ANOVA):** F = 0.895, **p = 0.4985** — not statistically significant. A boxplot suggested Thursday might perform better, but the formal test does not support that as a real effect at α = 0.05. Reporting this as a negative result rather than overselling a visual pattern.

## Visualizations
- `eda_day_of_week.png` — Engagement rate distribution by upload day
- `eda_subs_vs_engagement.png` — Subscribers vs. engagement rate (log scale)
- `eda_correlation.png` — Feature correlation heatmap

## Tech Stack
Python, YouTube Data API v3, Pandas, NumPy, Matplotlib, Seaborn, SciPy (ANOVA)

## Key Takeaways
1. Channel size does not meaningfully predict engagement rate in this sample — content and framing likely matter more than scale.
2. View count and engagement rate are inversely related — raw views alone are a weak proxy for audience connection.
3. Visually-apparent patterns (like day-of-week effects) don't always hold up under formal statistical testing — worth checking before acting on them.
4. Superlative and curiosity-driven titles correlate with anomalously high performance, a pattern worth exploring further with formal text analysis.

## Future Improvements
- Formal NLP/sentiment analysis on titles instead of manual pattern review
- Expand to more videos per channel for higher statistical power
- Track videos over time instead of a single snapshot, to see how engagement evolves post-upload
Superlative and curiosity-driven titles correlate with anomalously high performance, a pattern worth exploring further with formal text analysis.
Future Improvements
Formal NLP/sentiment analysis on titles instead of manual pattern review
Expand to more videos per channel for higher statistical power
Track videos over time instead of a single snapshot, to see how engagement evolves post-upload
