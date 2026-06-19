# Weather Insights Dashboard

A single-page weather dashboard for current conditions, trend visualization, and period-over-period comparison in Berlin.

## Overview
This project is a frontend-only weather application built in a single `index.html` file. It fetches weather data from the Open-Meteo API, computes summary metrics in the browser, and visualizes trends/comparisons using Chart.js. It is useful as a lightweight analytics-style UI that requires no backend or build step.

## Key Features
- Fetches weather for a selected date and shows:
  - average daily temperature (from hourly values)
  - maximum daily wind speed (from hourly values)
- Plots weather trends across a selected date range for:
  - temperature (computed as average of daily max/min)
  - wind speed (daily max)
- Compares two custom time periods on the same chart
- Generates a compact inference summary for comparisons (average, min/max, difference, percentage change, trend)
- Includes input validation and UX states for each section:
  - loading spinners
  - error messaging
  - button disabling during requests
- Section-based in-page navigation with smooth scrolling
- Reuses charts safely by destroying prior Chart.js instances before re-render

## Tech Stack
Detected from the actual codebase:

- **HTML5** (app structure)
- **CSS3** (embedded styles in `index.html`)
- **Vanilla JavaScript (ES6+)** (business logic and API integration)
- **Chart.js** via CDN: `https://cdn.jsdelivr.net/npm/chart.js`
- **Open-Meteo Forecast API**: `https://api.open-meteo.com/v1/forecast`
- **VS Code Live Server setting** in `.vscode/settings.json` (port `5501`)

## Folder Structure / How It Works
```text
weather/
├── index.html              # Entire application: UI, styles, and JS logic
└── .vscode/
    └── settings.json       # Live Server default port (5501)
```

Runtime flow:
1. User chooses date(s) and metric(s) in one of three sections.
2. Browser fetches hourly/daily data from Open-Meteo for fixed coordinates (Berlin: `52.52, 13.41`).
3. Client-side JS computes derived metrics and updates cards/charts.
4. UI toggles loading, error, and result states based on request lifecycle.

## Setup Instructions
No package installation is required.

```bash
# 1) Clone the repo
git clone <your-repo-url>

# 2) Enter the project
cd weather

# 3) Run a local static server on the configured port
python3 -m http.server 5501
```

Open in browser:

```text
http://localhost:5501/index.html
```

## Usage Example
### 1) API request used by the app (single-day weather)
```bash
curl -s "https://api.open-meteo.com/v1/forecast?latitude=52.52&longitude=13.41&start_date=2026-06-10&end_date=2026-06-10&hourly=temperature_2m,wind_speed_10m&timezone=auto" | head -c 220
```

Sample output:
```json
{"latitude":52.52,"longitude":13.419998,"generationtime_ms":...,"timezone":"Europe/Berlin","hourly_units":{"time":"iso8601","temperature_2m":"°C","wind_speed_10m":"km/h"},"hourly":{"time":["2026-06-10T00:00",...
```

### 2) In-app usage
1. Open **Current Weather**.
2. Select a date and click **Fetch Weather**.
3. The UI renders average temperature and max wind speed cards for that day.

## Notable Technical Decision
### Client-side derivation + deterministic chart lifecycle
Instead of forwarding raw API values directly to the UI, the app computes higher-level metrics in the browser (daily average temperature, period deltas, percent change) and renders them consistently across cards, charts, and inference text. In addition, each chart render explicitly destroys any previous Chart.js instance before creating a new one. This prevents stale overlays and memory growth during repeated interactions—an important reliability detail in interactive dashboards.
