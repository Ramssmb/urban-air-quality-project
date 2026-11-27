<div align="center">🌍 AirQ Assistant
A practical, explainable urban air-quality intelligence toolkit
Current AQI · Hourly outlook · Activity guidance · Clean-air time planner
<p>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Data-Open--Meteo%20%2F%20CAMS-2E8B57" alt="Open-Meteo / CAMS">
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License">
</p>
Know the air. Plan your day. Breathe a little smarter.
</div>✨ What is AirQ Assistant?
AirQ Assistant is a Python-based urban air-quality assistant that turns hourly air-quality model data into useful, understandable information. Enter a city or coordinates to view the current Air Quality Index (AQI), inspect pollutant sub-indices, explore an hourly forecast, receive activity-specific GO / CAUTION / AVOID guidance, or find the cleanest consecutive time window for an outdoor activity.

A key design choice: the health-advice engine is deterministic and rule-based, not an LLM chatbot. Its decisions can be inspected, tested, and explained.
Data transparency: AirQ currently uses Open-Meteo geocoding and its CAMS-based air-quality model. These are modelled regional estimates, not readings from street-level sensors.

🚀 Highlights
Capability	What it does
🌫️ Current AQI	Calculates AQI and shows pollutant sub-indices
🇺🇸 US EPA scale	Supports the US EPA AQI scale
🇮🇳 India CPCB scale	Supports India's CPCB National AQI (NAQI) scale
🕒 Hourly forecast	Builds an hourly AQI outlook from available pollutant data
🏃 Activity advice	Gives GO / CAUTION / AVOID guidance for walking, running, cycling, and opening windows
🧑‍🤝‍🧑 User profiles	Supports general and more cautious sensitive profiles
🪟 Cleanest-window planner	Finds the best consecutive time block within the next 48 hours
🖥️ CLI + HTTP API	Use it from a terminal or integrate it through FastAPI
🧪 Testable core	Standard-library core and provider-injected tests; tests do not need live network access


🧭 How it works
```mermaid
flowchart TD
    A[User enters a city or coordinates] --> B[Resolve location]
    B --> C[Open-Meteo air-quality endpoint]
    C --> D[Hourly pollutant readings]
    D --> E[Unit conversion and averaging]
    E --> F[AQI sub-index per pollutant]
    F --> G[Overall AQI = highest sub-index]
    G --> H[Current AQI and hourly outlook]
    H --> I[Activity advice rules]
    H --> J[Cleanest-window planner]
    I --> K[CLI / FastAPI response]
    J --> K
```
System architecture
```mermaid
flowchart LR
    subgraph Input
      U[City name / latitude / longitude]
    end
    subgraph Provider
      GEO[Open-Meteo Geocoding]
      CAMS[Open-Meteo Air Quality<br/>CAMS model]
    end
    subgraph Core
      CLIENT[client.py]
      AQI[aqi.py]
      SERVICE[service.py]
      ADVICE[advice.py]
      WINDOW[windows.py]
    end
    subgraph Interfaces
      CLI[cli.py]
      API[api.py<br/>FastAPI]
    end
    U --> GEO --> CLIENT
    U --> CLIENT
    CAMS --> CLIENT --> AQI --> SERVICE
    SERVICE --> ADVICE
    SERVICE --> WINDOW
    SERVICE --> CLI
    SERVICE --> API
```
🧠 Decision logic
1. AQI calculation
For each pollutant with enough available history, AirQ:
1. Reads hourly concentrations for PM2.5, PM10, O₃, NO₂, SO₂, and CO.
2. Applies the averaging method used by the selected scale (see the implementation notes below).
3. Converts gas concentrations where the selected breakpoint table requires another unit.
4. Maps the averaged concentration to a pollutant sub-index using the configured breakpoint bands.
5. Selects the highest available sub-index as the overall AQI and identifies its pollutant as the dominant pollutant.
```mermaid
flowchart TD
    A[Hourly pollutant history] --> B{Enough data for averaging?}
    B -- No --> C[Skip pollutant]
    B -- Yes --> D[Average / NowCast]
    D --> E[Convert units if required]
    E --> F[Apply concentration breakpoint]
    F --> G[Calculate pollutant sub-index]
    C --> H{Any valid sub-index?}
    G --> H
    H -- No --> I[AQI unavailable]
    H -- Yes --> J[Highest sub-index]
    J --> K[Overall AQI + category + dominant pollutant]
```
2. Activity recommendation
The recommendation engine uses the calculated AQI level, activity, and profile. It returns a verdict and practical actions. The sensitive profile shifts the effective AQI level one level higher (up to level 5), so its advice is more cautious.

Supported activities: walk, run, cycle, windows
Supported profiles: general, sensitive
```mermaid
flowchart TD
    A[Current AQI level] --> B[Choose profile]
    B --> C{Sensitive profile?}
    C -- Yes --> D[Increase effective level by 1, max 5]
    C -- No --> E[Keep current level]
    D --> F[Compare with activity limit]
    E --> F
    F --> G{Effective level}
    G -- At or below limit --> H[GO]
    G -- One level above limit --> I[CAUTION]
    G -- More than one level above --> J[AVOID]
    H --> K[Activity-specific message]
    I --> K
    J --> K
```
3. Cleanest time window
The planner scans consecutive hourly blocks in the next 48 hours. A candidate is valid only when all hours have AQI results, the hours are consecutive, and every slot starts within the requested local-hour range.

Candidates are ranked by:
1. Lowest worst-hour AQI.
2. Lowest mean AQI when worst-hour values tie.
3. Earliest start time when both values tie.
This makes the recommendation cautious: a window is judged by its worst hour, not only its average.
🧪 Example usage
Install
# Core CLI
pip install -e .

# Optional HTTP API
pip install -e ".[api]"

# Development and tests
pip install -e ".[dev]"
Command-line examples
# Current AQI for Delhi using India CPCB NAQI
airq now "Delhi" --scale in

# Current AQI for Los Angeles using US EPA AQI
airq now "Los Angeles" --scale us

# 24-hour AQI forecast
airq forecast "Delhi" --hours 24 --scale in

# Advice for a sensitive user planning a run
airq advise "Lahore" --activity run --profile sensitive --scale in

# Find the cleanest 2-hour block between 06:00 and 20:00
airq window "Beijing" --hours 2 --earliest 6 --latest 20

# Use coordinates instead of a place name
airq now --lat 30.9 --lon 75.8 --scale in

# Machine-readable JSON output
airq now "Delhi" --scale in --json
Example output shape
The values below are illustrative only; actual results depend on the live provider response.
Delhi, Delhi, India  (28.613, 77.209)
India CPCB NAQI  |  as of YYYY-MM-DD HH:MM local

AQI  [value]  [category]  (driven by [dominant pollutant])

Sub-indices (averaged per scale rules):
  PM2.5  [value]   [concentration] ug/m3
  PM10   [value]   [concentration] ug/m3
🌐 HTTP API
Install the API extra and start the server:
pip install -e ".[api]"
uvicorn --factory airq.api:create_app --reload
The API is then available at http://127.0.0.1:8000. Interactive API documentation is available at /docs.
Method	Endpoint	Purpose
GET	/health	Health check and package version
GET	/v1/now	Current AQI and pollutant breakdown
GET	/v1/advice	Activity recommendation
GET	/v1/window	Cleanest time-window result


Example requests:
GET /v1/now?place=Delhi&scale=in
GET /v1/advice?place=Delhi&scale=in&activity=run&profile=sensitive
GET /v1/window?place=Delhi&scale=in&hours=2&earliest=6&latest=20
GET /health
Location can be supplied as place or as both lat and lon. The scale accepts us or in.
🗂️ Project structure
airq-assistant/
├── .github/
│   └── workflows/
│       └── ci.yml          # Continuous integration workflow
├── src/
│   └── airq/
│       ├── __init__.py
│       ├── advice.py       # Deterministic activity guidance
│       ├── aqi.py          # Averaging, breakpoints, AQI calculation
│       ├── api.py          # Optional FastAPI endpoints
│       ├── cli.py          # Command-line interface
│       ├── client.py       # Open-Meteo geocoding and data client
│       ├── errors.py       # Domain-specific errors
│       ├── models.py       # Location and pollutant-reading models
│       ├── service.py      # Location resolution and AQI snapshots
│       └── windows.py      # Cleanest consecutive-hour planner
├── tests/
│   ├── conftest.py
│   ├── test_advice.py
│   ├── test_api.py
│   ├── test_aqi.py
│   ├── test_cli.py
│   ├── test_client.py
│   └── test_windows.py
├── pyproject.toml
├── LICENSE
└── README.md
⚙️ Implementation notes
- Data provider: Open-Meteo Geocoding API and Open-Meteo Air Quality API (CAMS-based model output).
- Pollutants: PM2.5, PM10, ozone (O₃), nitrogen dioxide (NO₂), sulphur dioxide (SO₂), and carbon monoxide (CO).
- US scale: PM uses a 12-hour EPA-style NowCast; O₃ and CO use 8-hour means; NO₂ and SO₂ use latest-hour values in this implementation.
- India scale: PM2.5, PM10, NO₂, and SO₂ use 24-hour means; O₃ and CO use 8-hour means.
- Missing data: A pollutant is omitted when there is insufficient history for its averaging method. If no pollutant can produce a sub-index, AQI is unavailable.
- Location lookup: The first geocoding result is selected. The resolved location and coordinates are shown; use coordinates when a precise location is important.
- Core dependencies: Python standard library only. FastAPI and Uvicorn are optional.
🛠️ Development
pip install -e ".[dev]"
ruff check .
pytest
Tests use a fake/injected provider, so the test suite does not need live network access.
⚠️ Limitations & responsible use
- Not street-level monitoring: CAMS output is modelled on a coarse grid. It may smooth over traffic corridors, construction sites, and industrial hotspots, and can differ from local monitoring stations.
- AQI is approximate: The project uses simplified averaging and breakpoint handling. It is an approximation for informational use, not an official regulatory AQI calculation. Results may differ from official government portals.
- AQI scales are not interchangeable: US EPA AQI and India CPCB NAQI use different breakpoints and categories. Select the scale relevant to the location and audience.
- Forecast accuracy is not yet benchmarked: The project does not currently include backtesting against ground observations or published forecast-error metrics.
- Advice is not medical advice: Recommendations are rule-based general guidance, not a diagnosis or substitute for professional medical advice. The sensitive profile is a broad category, not an individualized health assessment.
For health-critical decisions, consult local official air-quality information and follow guidance from a qualified healthcare professional.
🗺️ Roadmap
- [ ] Add a ground-monitor data provider (for example, OpenAQ) and compare model estimates with observations.
- [ ] Backtest forecasts against observed measurements and publish error metrics.
- [ ] Add configurable personal thresholds and more granular user profiles.
- [ ] Add configurable pollution-threshold alerts and scheduled notifications.
🤝 Contributing
Contributions, bug reports, and ideas are welcome. Please open an issue to discuss a significant change before submitting a pull request. Add or update tests for behavior changes.
📄 License
Distributed under the MIT License. See LICENSE for details.
<div align="center">Built to make urban air-quality information easier to understand and act on.
</div>
