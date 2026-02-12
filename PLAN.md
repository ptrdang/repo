# K-Pop Alert App — Implementation Plan

## Goal
Build a Python CLI app that monitors K-pop merchandise shops and news sources for keywords (e.g. "Cortis ball"), detects preorders/restocks, and sends instant alerts via Discord webhook and/or email.

---

## Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Scrapers   │────▶│  Alert Engine │────▶│ Notifiers    │
│  (per-shop)  │     │ (dedup/filter)│     │ (Discord/Email)
└──────────────┘     └──────────────┘     └──────────────┘
        │                    │
        ▼                    ▼
┌──────────────┐     ┌──────────────┐
│ News Monitor │     │   SQLite DB  │
│ (RSS/Google) │     │ (seen items) │
└──────────────┘     └──────────────┘
```

## Tech Stack
- **Python 3.10+**
- `requests` + `beautifulsoup4` — web scraping
- `feedparser` — RSS feed parsing (Google News, Reddit)
- `apscheduler` — periodic job scheduling
- `sqlite3` (stdlib) — local state/dedup database
- `pyyaml` — config file
- `rich` — CLI output formatting

## Monitored Sources

### Shops (HTML scraping)
1. **kpopmerch.com** — search endpoint
2. **ktown4u.com** — search endpoint
3. **cokodive.com** — search endpoint
4. **kpoptown.com** — search endpoint
5. **kpopusaonline.com** — product category pages
6. **saranghello.com** — search endpoint

### News / Community (RSS)
7. **Google News RSS** — `news.google.com/rss/search?q=...`
8. **Reddit r/kpop** — RSS feed (`reddit.com/r/kpop/search.json`)

## Notification Channels
- **Discord Webhook** — rich embeds with product image, price, link
- **Email (SMTP)** — fallback, plain-text summary
- **Console log** — always prints matches to terminal

---

## File Structure

```
repo/
├── config.yaml              # User configuration (keywords, shops, notifications)
├── requirements.txt         # Python dependencies
├── README.md                # Setup & usage instructions
├── kpop_alert/
│   ├── __init__.py
│   ├── main.py              # Entry point, scheduler setup
│   ├── config.py            # Load & validate config.yaml
│   ├── db.py                # SQLite helpers (seen items, dedup)
│   ├── models.py            # Data classes (Product, Alert)
│   ├── scrapers/
│   │   ├── __init__.py
│   │   ├── base.py          # BaseScraper ABC
│   │   ├── kpopmerch.py     # kpopmerch.com scraper
│   │   ├── ktown4u.py       # ktown4u.com scraper
│   │   ├── cokodive.py      # cokodive.com scraper
│   │   ├── kpoptown.py      # kpoptown.com scraper
│   │   ├── kpopusa.py       # kpopusaonline.com scraper
│   │   ├── saranghello.py   # saranghello.com scraper
│   │   └── google_news.py   # Google News RSS scraper
│   │   └── reddit.py        # Reddit RSS scraper
│   ├── notifiers/
│   │   ├── __init__.py
│   │   ├── base.py          # BaseNotifier ABC
│   │   ├── discord.py       # Discord webhook notifier
│   │   ├── email.py         # SMTP email notifier
│   │   └── console.py       # Console/terminal notifier
│   └── scheduler.py         # APScheduler job wiring
└── tests/
    ├── __init__.py
    ├── test_scrapers.py      # Unit tests for scrapers
    ├── test_db.py            # Unit tests for DB
    └── test_notifiers.py     # Unit tests for notifiers
```

---

## Config Example (`config.yaml`)

```yaml
keywords:
  - "cortis ball"
  - "ateez lightstick"
  - "stray kids skzoo"

check_interval_minutes: 10

shops:
  kpopmerch: true
  ktown4u: true
  cokodive: true
  kpoptown: true
  kpopusa: true
  saranghello: true

news:
  google_news: true
  reddit: true

notifications:
  discord:
    enabled: true
    webhook_url: "YOUR_DISCORD_WEBHOOK_URL"
  email:
    enabled: false
    smtp_host: "smtp.gmail.com"
    smtp_port: 587
    username: "you@gmail.com"
    password: "app-password"
    to: "you@gmail.com"
```

---

## Implementation Steps

### Step 1: Project scaffolding
- Create directory structure, `requirements.txt`, `config.yaml` template
- Write `README.md` with setup instructions

### Step 2: Core data layer
- `models.py` — `Product` dataclass (title, url, price, source, status, image_url, found_at)
- `db.py` — SQLite: create table, insert seen item, check if seen, get history
- `config.py` — YAML loader with validation

### Step 3: Base scraper + shop scrapers
- `base.py` — `BaseScraper` ABC with `search(keywords) -> list[Product]`
- Implement each shop scraper:
  - Hit the shop's search page with keyword query params
  - Parse HTML with BeautifulSoup to extract product cards
  - Return list of `Product` objects
  - Detect "preorder" / "sold out" / "add to cart" status from page text

### Step 4: News monitors
- `google_news.py` — fetch Google News RSS for each keyword, parse with feedparser
- `reddit.py` — fetch Reddit search RSS for r/kpop + r/kpopcollections

### Step 5: Notifiers
- `console.py` — print rich-formatted alerts to terminal
- `discord.py` — POST to webhook URL with embed (title, url, price, image, source)
- `email.py` — send SMTP email with product summary

### Step 6: Alert engine + dedup
- In `main.py`: run all scrapers, filter out already-seen items via DB, send new items to notifiers

### Step 7: Scheduler
- Use APScheduler to run the check loop every N minutes (from config)
- Support one-shot mode (`--once` flag) for testing

### Step 8: CLI entry point
- `python -m kpop_alert` runs the app
- Flags: `--once` (single run), `--config path` (custom config), `--verbose`

### Step 9: Tests
- Unit tests with mocked HTTP responses for each scraper
- DB tests
- Notifier tests (mock webhook/SMTP)

---

## Key Design Decisions

1. **Why Python?** — Best ecosystem for web scraping (BS4, requests), fast to prototype, good scheduler libraries.
2. **Why SQLite?** — Zero-config local persistence, perfect for a single-user CLI tool.
3. **Why Discord?** — Most K-pop fans are already on Discord; webhook setup takes 30 seconds.
4. **Scraping over APIs** — Most K-pop shops don't offer public APIs, so HTML scraping is necessary. User-Agent rotation and polite intervals prevent rate-limiting.
5. **RSS for news** — Avoids scraping Google/Reddit directly; RSS is lightweight and reliable.
