# TikTok Google Play Review Analysis

Scrape, clean, and analyze TikTok (`com.zhiliaoapp.musically`) user reviews from the [Google Play Store](https://play.google.com/store/apps/details?id=com.zhiliaoapp.musically&hl=en_us) for the past 30 days. Outputs structured datasets and an HTML summary report.

## Live report (GitHub Pages)

**[View the interactive report →](https://yechen-gif.github.io/TikTok-Customer-Review-Analysis/review.html)**

Hosted via [GitHub Pages](https://pages.github.com/) from [Yechen-gif/TikTok-Customer-Review-Analysis](https://github.com/Yechen-gif/TikTok-Customer-Review-Analysis) (`review.html` only on the remote).

## Requirements

- Python 3.10+
- Dependencies in `requirements.txt`

```bash
pip install -r requirements.txt
```

## Quick start

Run the full pipeline (scrape + report):

```bash
python3 run_pipeline.py
```

Or run each step separately:

```bash
python3 scrape_tiktok_reviews.py   # fetch & clean data
python3 analyze_tiktok_reviews.py  # build review.html
```

Open `review.html` in a browser to view charts, pain points, and insights.

## Project structure

```
.
├── scrape_tiktok_reviews.py   # Scraper (paginated, last 30 days)
├── analyze_tiktok_reviews.py  # Analysis + HTML report generator
├── run_pipeline.py            # Scrape then analyze
├── requirements.txt
├── review.html                # Generated report (after analyze)
└── data/
    ├── reviews_raw.json       # Raw API responses
    ├── reviews_clean.csv      # Cleaned tabular data
    └── reviews_clean.parquet  # Same data, Parquet format
```

## Data schema (`reviews_clean.csv`)

| Column | Description |
|--------|-------------|
| `review_id` | Unique review identifier |
| `user_name` | Reviewer display name |
| `content` | Review text |
| `score` | Star rating (1–5) |
| `thumbs_up` | Helpful vote count |
| `review_created_at` | ISO 8601 timestamp (UTC) |
| `review_date` | Date only (YYYY-MM-DD) |
| `app_version` | App version when review was written |
| `reply_content` | Developer reply text (if any) |
| `reply_date` | Developer reply timestamp |

## Analysis outputs

The report (`review.html`) includes:

- Review volume and rating trends (daily charts)
- Rating distribution and sentiment breakdown
- Pain-point categories from 1–2★ reviews (with sample quotes)
- Frequent topics (TF-IDF terms)
- Key metrics and insights

## Configuration

Edit constants at the top of `scrape_tiktok_reviews.py`:

| Constant | Default | Description |
|----------|---------|-------------|
| `APP_ID` | `com.zhiliaoapp.musically` | Google Play app ID |
| `DAYS_BACK` | `30` | How many days of reviews to keep |
| `BATCH_SIZE` | `200` | Reviews per API page |
| `LANG` / `COUNTRY` | `en` / `us` | Store locale |

## Notes

- **Proxy**: The scraper clears proxy environment variables before requests. Cursor/sandbox HTTP proxies can block `play.google.com` and return zero reviews without this step.
- **Rate limits**: Scraping paginates through thousands of reviews; a full 30-day run may take several minutes.
- **Google Play limits**: Only written reviews are returned (not every star-only rating). Historical depth depends on what Google exposes via the public store UI.

## License

Scripts are provided as-is for research and analysis. Respect Google Play Terms of Service when scraping.
