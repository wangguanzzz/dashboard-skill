---
name: dashboard-dev
description: Develop and extend the information collection dashboard. Use this whenever the user asks to add a new data source, panel, widget, chart, or any feature to the dashboard — whether they say "add", "put", "show", "display", "include", or just describe what they want on the dashboard. The first step for any dashboard addition is always to check the WorldMonitor repo for existing data sources and presentation patterns before writing new code.
---

# Dashboard Development Skill

## Core Principle: Check WorldMonitor First

**Before writing any new dashboard code, always — always — check the WorldMonitor repo first.**

WorldMonitor (https://github.com/koala73/worldmonitor) is the reference implementation for this dashboard project. It has 435+ curated data sources, a mature service layer, and polished UI components. We want to:
1. Reuse existing data sources wherever possible
2. Learn from existing presentation patterns
3. Not reinvent sources, but may reimagine presentation

---

## Dashboard Numbering Rule

**Each widget/panel on the dashboard gets a unique number, displayed on screen.**

When adding a new widget:
- **Never modify, delete, or replace existing widgets** — only ADD new ones
- Assign the next sequential number to the new widget
- Display the number prominently in the widget header (e.g., `[01]`, `[02]`, etc.)
- The number makes it easy to reference specific widgets for editing or removal

Example widget header:
```html
<div class="section-title">[01] 📷 TEHRAN — 德黑兰</div>
```

---

## Workflow

### Step 1: Understand What to Add

Clarify with the user:
- **What data?** (e.g., "US stock indices", "climate data", "news headlines")
- **What presentation?** (e.g., "card grid", "ticker", "chart", "map layer")
- **Any specific source they want?** If they name a source, skip discovery and go straight to confirming the WorldMonitor source config

### Step 2: Check WorldMonitor

Search the WorldMonitor repo for:
1. **Data sources** — Check `src/config/feeds.ts` for relevant RSS feeds or API sources
2. **Service layer** — Check `src/services/<domain>/` for existing data fetchers
3. **UI components** — Check `src/components/` for relevant panel types
4. **Config files** — Check `src/config/markets.ts`, `src/config/feeds.ts`, `src/config/panels.ts`

**Where to look by data type:**

| Data Type | Look In |
|-----------|---------|
| News / Geopolitics | `src/config/feeds.ts`, `src/services/news/` |
| Market / Finance | `src/config/markets.ts`, `src/services/market/` |
| Military / Conflict | `src/services/conflict/`, `src/services/military/` |
| Climate / Environment | `src/services/climate/`, `src/services/wildfires/` |
| Cyber | `src/services/cyber/` |
| Aviation | `src/services/aviation/` |
| Maritime | `src/services/maritime/` |

**Web fetch the relevant files:**
- Feeds: `https://raw.githubusercontent.com/koala73/worldmonitor/main/src/config/feeds.ts`
- Markets: `https://raw.githubusercontent.com/koala73/worldmonitor/main/src/config/markets.ts`
- Services index: `https://github.com/koala73/worldmonitor/tree/main/src/services`

### Step 3: Report Back

Always report before coding:

```
**WorldMonitor Research for [data type]:**

✅ Found relevant sources:
- [source name] — [type: wire/gov/intel/mainstream/market/tech]
  Feed: [RSS URL or API]
  Tier: [1-4, lower = more authoritative]

⚠️ WorldMonitor has this component:
- [Component name] — [what it does]
  Location: src/components/[Name].ts

❌ Not found in WorldMonitor — will build from scratch
```

Then wait for user confirmation before proceeding.

### Step 4: Implement

After user confirms:

1. **Determine widget number** — Check existing widgets in `index.html`, assign next sequential number (zero-padded, e.g., `03`, `04`)
2. **Data layer** — Fetch from the identified sources (RSS, API, or build new fetcher)
3. **Server endpoint** (if needed) — Add to `server.py` for server-side fetch + cache
4. **Frontend** — Add HTML/JS widget to `index.html` as a **new section**, following the existing dashboard style, with number displayed in header
5. **Version control** — Commit with `git add . && git commit -m "描述"`

**Dashboard architecture:**
```
dashboard/
├── index.html       # Main dashboard — ADD ONLY, never modify existing widgets
├── server.py        # Authenticated HTTP server (port 80)
├── fetch_*.py       # Data fetchers (called by cron or on-demand)
├── data/            # JSON cache files (git-ignored)
│   └── *.json
└── .gitignore
```

**Widget numbering convention:**
- Zero-padded 2-digit numbers: `01`, `02`, `03`, etc.
- Display in section title: `<div class="section-title">[03] 📈 NASDAQ</div>`
- Number stays with the widget — not reused even if widget is later removed

### Step 5: Data Freshness

- Static data (source configs): cache in `data/*.json`, refresh via cron or on demand
- Yahoo Finance data: fetch client-side in browser JS (avoids server-side rate limits)
- RSS feeds: server-side fetch with caching
- Cron job: add to crontab for periodic refresh

---

## Presentation Patterns

Use these as references when building new widgets:

- **Cards**: Dark background (`#1a1a2e`), rounded corners, border `#2a2a4a`
- **Colors**: Positive=`#00d26a`, Negative=`#ff4757`, Purple accent=`#6c5ce7`
- **Font**: System font stack (-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto)
- **Background**: Dark (`#0f0f1a`)
- **Auto-refresh**: For live data, refresh in browser JS every 30-60 seconds
- **Widget header**: Always include `[XX]` number prefix for easy reference

---

## Data Source Patterns from WorldMonitor

### Tier System (for news feeds)
- Tier 1: Wire services — Reuters, AP News, AFP, Bloomberg
- Tier 2: Major outlets — BBC, Guardian, Al Jazeera, Financial Times
- Tier 3: Specialty — Defense One, Janes, Bellingcat
- Tier 4: Aggregators — Hacker News, TechCrunch

### Source Types
`wire` | `gov` | `intel` | `mainstream` | `market` | `tech` | `other`

---

## Anti-Patterns (Don't Do These)

- ❌ **Never modify, replace, or remove existing widgets** — only ADD new ones
- ❌ Don't write a fetcher without checking if WorldMonitor already has the source
- ❌ Don't use a lower-tier source if a higher-tier one exists for the same topic
- ❌ Don't build a new component from scratch if WorldMonitor has a similar one — study it first
- ❌ Don't skip reporting back findings before coding
- ❌ Don't commit `data/*.json` (always git-ignore data files)
