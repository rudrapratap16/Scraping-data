# Startup Funding Tracker

Automatically collects weekly Indian startup funding data from [Inc42's Funding Galore](https://inc42.com/tag/funding-galore/) reports and saves it as CSV files.

## How it works

1. A GitHub Actions workflow runs on a cron schedule (Saturdays, 18:30 UTC / Sundays, 12:00 AM IST).
2. `scripts/scraper.py` finds the latest funding report on Inc42.
3. BeautifulSoup locates the report link, and Pandas extracts and cleans the funding table.
4. The result is saved to `weekly_data/` and committed back to the repository.

## Tech stack

Python, BeautifulSoup, Pandas, lxml, GitHub Actions

## Project structure

```
.
├── .github/workflows/schedule-script.yml   # Scheduled workflow
├── scripts/scraper.py                      # Scraper
└── weekly_data/                            # Weekly CSV outputs
```

## Data format

Files are named `Till-YYYY-MM-DD - <report-slug>.csv`, where the date is the day the scraper ran.

| Column | Description |
|---|---|
| Date | Date of the funding deal |
| Name | Startup name |
| Sector | Industry sector |
| Subsector | Industry subsector |
| Business Model | B2B, B2C, etc. |
| Funding Round Size | Amount raised |
| Funding Round Type | Seed, Series A, Debt, etc. |
| Investors | Participating investors |

## Run locally

```bash
git clone https://github.com/rudrapratap16/Scraping-data.git
cd Scraping-data
pip install pandas beautifulsoup4 lxml
python scripts/scraper.py
```

To run it on GitHub instead, open the **Actions** tab, select **Run Python Script Weekly** and click **Run workflow**.

## Limitations

- The scraper depends on Inc42's page layout, so changes to the site can break it.
- It fetches only the latest report on each run.

## Data source

Funding data comes from [Inc42](https://inc42.com). This project is for educational purposes.
