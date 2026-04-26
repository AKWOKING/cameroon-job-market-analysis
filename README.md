# Cameroon Tech Job Market Miner

Automated web scraping and data mining system that tracks in-demand
technical skills across four Cameroonian job portals.

## Portals covered
| Portal | URL |
|---|---|
| Emploi.cm | https://www.emploi.cm |
| Talent.cm | https://cm.talent.com |
| Expertini.cm | https://cm.expertini.com |
| WorkConnect | https://www.workconnectjob.com |

---

## Setup (Windows + VS Code)

### 1. Clone / open the project
```
File → Open Folder → select cameroon-job-miner/
```

### 2. Create a virtual environment
Open the VS Code terminal (`` Ctrl+` ``) and run:
```bash
python -m venv venv
venv\Scripts\activate
```
You should see `(venv)` at the start of your prompt.

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run all scrapers
```bash
python run_scrapers.py
```

### 5. Run a single scraper (for testing)
```bash
python run_scrapers.py --portal emploi_cm
python run_scrapers.py --portal talent_cm
python run_scrapers.py --portal expertini_cm
python run_scrapers.py --portal workconnect
```

---

## Output

| File | Description |
|---|---|
| `data/jobs.db` | SQLite database — all job records, deduplicated |
| `data/exports/jobs_YYYYMMDD_HHMMSS.csv` | Timestamped CSV export after each run |
| `scraper.log` | Full request log for debugging |

### Database schema (`jobs` table)
| Column | Type | Notes |
|---|---|---|
| `id` | INTEGER | Auto-increment primary key |
| `hash` | TEXT | Deduplication key (title+company+source) |
| `title` | TEXT | Job title |
| `company` | TEXT | Employer name |
| `city` | TEXT | Location |
| `experience` | TEXT | Experience level |
| `skills_raw` | TEXT | Raw skills text from the page |
| `description` | TEXT | Full job description |
| `url` | TEXT | Direct link to listing |
| `date_posted` | TEXT | Posting date (raw string) |
| `source` | TEXT | Portal key (e.g. `emploi_cm`) |
| `scraped_at` | TEXT | ISO timestamp of the scraping run |

---

## Configuration (`config/settings.py`)

| Setting | Default | Description |
|---|---|---|
| `REQUEST_DELAY_MIN` | 2s | Minimum pause between requests |
| `REQUEST_DELAY_MAX` | 5s | Maximum pause between requests |
| `MAX_PAGES_PER_SITE` | 10 | Page limit per scraper run |
| `LOG_LEVEL` | INFO | DEBUG for verbose output |

---

## Project structure
```
cameroon-job-miner/
├── scrapers/
│   ├── base_scraper.py      ← shared utilities (all scrapers inherit this)
│   ├── emploi_cm.py
│   ├── talent_cm.py
│   ├── expertini_cm.py
│   ├── workconnect.py       ← auto-falls back to Selenium if needed
│   └── __init__.py
├── data/
│   ├── jobs.db              ← created on first run
│   └── exports/             ← timestamped CSVs
├── config/
│   └── settings.py          ← all configuration lives here
├── run_scrapers.py           ← entry point
├── requirements.txt
└── README.md
```

---

## Troubleshooting

**`ModuleNotFoundError`** — make sure your venv is activated (`venv\Scripts\activate`).

**Selenium / Chrome error** — `webdriver-manager` auto-downloads the right ChromeDriver.
If it fails, install Chrome from https://www.google.com/chrome/ first.

**Empty results from a portal** — the site's HTML structure may have changed.
Run with `LOG_LEVEL = "DEBUG"` in settings.py and inspect `scraper.log`.
The selectors to update are in the relevant `scrapers/*.py` file.

**Rate-limited / blocked** — increase `REQUEST_DELAY_MIN` and `REQUEST_DELAY_MAX`
in `config/settings.py`.
