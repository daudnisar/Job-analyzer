# Job Market Trend Analyzer

A web dashboard that tracks job postings and visualizes which skills are
most in-demand — by overall count, by city, and over time.

## Project Structure

```
job-trend-analyzer/
├── backend/
│   ├── app.py                     # Flask entrypoint
│   ├── models/database.py         # SQLite schema + helper functions
│   ├── scraper/
│   │   ├── skill_extractor.py     # Keyword-based skill extraction
│   │   ├── rozee_scraper.py       # Live scraper (Rozee.pk)
│   │   └── seed_sample_data.py    # Sample data generator (for demo/dev)
│   └── routes/api.py              # REST API endpoints
├── frontend/
│   ├── templates/dashboard.html
│   └── static/{css,js}/
├── data/jobs.db                   # SQLite database (created on first run)
└── requirements.txt
```

## Setup

```bash
pip install -r requirements.txt
```

## Quick start (with sample data — works immediately, no internet needed)

```bash
cd backend
python scraper/seed_sample_data.py   # seeds ~150 realistic sample jobs
python app.py                        # starts server at http://127.0.0.1:5000
```

Open http://127.0.0.1:5000 in your browser.

## Using live data instead

```bash
cd backend
python scraper/rozee_scraper.py --query "python developer" --pages 3
```

**Important:** Rozee.pk's HTML structure may have changed since this was
written. Before your demo:
1. Open a Rozee.pk search results page in your browser.
2. Right-click a job card → Inspect, and check the actual class names.
3. Update the CSS selectors marked `# ADJUST` in `rozee_scraper.py`.
4. Always check https://www.rozee.pk/robots.txt and scrape at a reasonable
   rate (the script already waits `RATE_LIMIT_DELAY` seconds between requests).

If scraping gets blocked close to your demo date, fall back to
`seed_sample_data.py` — the dashboard works identically either way, since
both write to the same database schema.

## How skill extraction works

`skill_extractor.py` keeps a predefined list of ~60 common tech/job skills
and matches them against each job's title + description using
word-boundary regex (case-insensitive). This is simple, fast, and fully
explainable in your FYP report/viva — no black-box ML needed. You can
extend `KNOWN_SKILLS` with more terms relevant to your target job market.

## API Endpoints

| Endpoint | Description |
|---|---|
| `GET /api/stats/summary` | Total jobs, companies, cities, unique skills |
| `GET /api/stats/top-skills?limit=10` | Most in-demand skills |
| `GET /api/stats/jobs-by-city` | Job count per city |
| `GET /api/stats/skill-trend?skill=Python` | Mentions of a skill over time |
| `GET /api/jobs?page=1&city=&skill=` | Paginated job listings (filterable) |

## Next steps / ideas to extend for FYP scope

- Add more job sources (multiple scrapers feeding the same database)
- Scheduled scraping (cron / `APScheduler`) so the dashboard updates daily
- Export trend reports as PDF/CSV
- Simple NLP (e.g. spaCy) instead of keyword matching, for skill extraction
- User accounts + saved searches/alerts for specific skills or cities
