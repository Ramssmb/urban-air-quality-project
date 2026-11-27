 <div align="center">

# 🌍 AirQ Assistant

### A practical, explainable urban air-quality intelligence toolkit

**Current AQI · Hourly Forecast · Activity Guidance · Clean-Air Time Planner**

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![FastAPI](https://img.shields.io/badge/API-FastAPI-green?logo=fastapi)
![Data](https://img.shields.io/badge/Data-Open--Meteo%20%2F%20CAMS-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)

*Know the air. Plan your day. Breathe a little smarter.*

</div>

---

## ✨ About the Project

AirQ Assistant is a Python-based urban air-quality assistant that transforms air pollution data into useful and understandable information.

Users can enter a city or coordinates to check the current Air Quality Index (AQI), view pollutant levels, explore hourly forecasts, receive activity recommendations, and find the cleanest time for outdoor activities.

The system uses Open-Meteo geocoding and CAMS-based air-quality model data to provide air-quality information.

**Key idea:** The health-advice engine uses deterministic, rule-based logic rather than an AI chatbot, making its recommendations explainable and testable.

## 🚀 Features

| Feature | Description |
|---|---|
| 🌫️ Live AQI | Displays current Air Quality Index |
| 📊 Pollutant Analysis | Shows PM2.5, PM10, CO, NO2, SO2 and O3 |
| 🇮🇳 India AQI | Supports CPCB National AQI scale |
| 🇺🇸 US AQI | Supports US EPA AQI scale |
| 🕒 Hourly Forecast | Provides future air-quality information |
| 🏃 Activity Advice | GO / CAUTION / AVOID recommendations |
| 👥 User Profiles | General and sensitive profiles |
| 🪟 Cleanest Time Planner | Finds the best consecutive hours for outdoor activities |
| 🖥️ CLI | Command-line interface |
| 🌐 REST API | Optional FastAPI integration |

## 🧠 How the System Works

The project follows a simple data-processing pipeline.

```mermaid
flowchart TD
    A[User enters city or coordinates]
    A --> B[Resolve Location]
    B --> C[Open-Meteo API]
    C --> D[Collect Air Quality Data]
    D --> E[Process Pollutant Values]
    E --> F[Calculate AQI]
    F --> G[Generate Hourly Forecast]
    G --> H[Activity Recommendation]
    G --> I[Cleanest Time Planner]
    H --> J[Display Results]
    I --> J
```

## 🏗️ System Architecture

```mermaid
flowchart LR
    U[User Input]
    GEO[Geocoding API]
    DATA[Air Quality API]
    CLIENT[client.py]
    AQI[aqi.py]
    SERVICE[service.py]
    ADVICE[advice.py]
    WINDOW[windows.py]
    CLI[CLI]
    API[FastAPI]

    U --> GEO
    GEO --> CLIENT
    DATA --> CLIENT
    CLIENT --> AQI
    AQI --> SERVICE
    SERVICE --> ADVICE
    SERVICE --> WINDOW
    SERVICE --> CLI
    SERVICE --> API
```

## ⚙️ Main Logic

### 1. AQI Calculation

The system collects pollutant data and calculates individual pollutant sub-indices.

Steps:

1. Collect PM2.5, PM10, O3, NO2, SO2 and CO data.
2. Apply the required averaging method.
3. Convert pollutant units when necessary.
4. Calculate pollutant sub-indices using breakpoint values.
5. Select the highest sub-index as the overall AQI.
6. Identify the dominant pollutant.

```mermaid
flowchart TD
    A[Pollutant Data]
    A --> B[Calculate Average]
    B --> C[Apply Breakpoints]
    C --> D[Calculate Sub-Indices]
    D --> E[Find Highest Sub-Index]
    E --> F[Final AQI]
    F --> G[Determine AQI Category]
```

### 2. Activity Recommendation

The system provides recommendations based on AQI levels, activity type and user profile.

Supported activities:

- Walking
- Running
- Cycling
- Opening windows

Supported profiles:

- General
- Sensitive

```mermaid
flowchart TD
    A[Current AQI]
    A --> B[Select User Profile]
    B --> C{Sensitive Profile?}
    C -->|Yes| D[Increase Effective AQI Level]
    C -->|No| E[Keep AQI Level]
    D --> F[Check Activity Limit]
    E --> F
    F --> G{AQI Level}
    G -->|Safe| H[GO]
    G -->|Moderate| I[CAUTION]
    G -->|High| J[AVOID]
```

### 3. Cleanest Time Planner

The system checks the next 48 hours and identifies the best consecutive time period for outdoor activities.

It considers:

- Lowest worst-hour AQI.
- Lowest average AQI when worst-hour values are equal.
- Earliest available time when both values are equal.

This helps users choose a better time for outdoor activities.

## 💻 Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/airq-assistant.git
```

Move into the project directory:

```bash
cd airq-assistant
```

Install the project:

```bash
pip install -e .
```

Install optional API dependencies:

```bash
pip install -e ".[api]"
```

Install development dependencies:

```bash
pip install -e ".[dev]"
```

## ▶️ Usage

### Check Current AQI

```bash
airq now "Delhi" --scale in
```

### Check US AQI

```bash
airq now "Los Angeles" --scale us
```

### View Air Quality Forecast

```bash
airq forecast "Delhi" --hours 24 --scale in
```

### Get Health Recommendations

```bash
airq advise "Lahore" --activity run --profile sensitive --scale in
```

### Find the Cleanest Time

```bash
airq window "Beijing" --hours 2 --earliest 6 --latest 20
```

### Search Using Coordinates

```bash
airq now --lat 30.9 --lon 75.8 --scale in
```

### Get JSON Output

```bash
airq now "Delhi" --scale in --json
```

## 🌐 REST API

Start the API server:

```bash
pip install -e ".[api]"
uvicorn --factory airq.api:create_app --reload
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

### Available Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/v1/now` | Current AQI |
| GET | `/v1/advice` | Activity recommendations |
| GET | `/v1/window` | Cleanest time window |

Example:

```text
GET /v1/now?place=Delhi&scale=in
```

```text
GET /v1/advice?place=Delhi&scale=in&activity=run&profile=sensitive
```

```text
GET /v1/window?place=Delhi&scale=in&hours=2&earliest=6&latest=20
```

## 📁 Project Structure

```text
airq-assistant/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── src/
│   └── airq/
│       ├── __init__.py
│       ├── advice.py
│       ├── aqi.py
│       ├── api.py
│       ├── cli.py
│       ├── client.py
│       ├── errors.py
│       ├── models.py
│       ├── service.py
│       └── windows.py
│
├── tests/
│   ├── conftest.py
│   ├── test_advice.py
│   ├── test_api.py
│   ├── test_aqi.py
│   ├── test_cli.py
│   ├── test_client.py
│   └── test_windows.py
│
├── pyproject.toml
├── LICENSE
└── README.md
```

## 🔬 Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Open-Meteo API | Air-quality and location data |
| CAMS | Atmospheric composition model data |
| FastAPI | REST API development |
| Pytest | Software testing |
| Ruff | Code quality and linting |
| Mermaid | Architecture diagrams |

## ⚠️ Limitations

- The project uses modelled air-quality data, not direct street-level sensor readings.
- Pollution estimates may differ from official monitoring stations.
- AQI results are approximate and may differ from official regulatory calculations.
- Forecast accuracy has not yet been benchmarked against ground observations.
- Recommendations are general information and not medical advice.

## 🔮 Future Improvements

- [ ] Integrate real-world ground-monitoring stations.
- [ ] Add interactive pollution maps.
- [ ] Improve prediction accuracy using machine learning.
- [ ] Add real-time pollution alerts.
- [ ] Develop a web-based dashboard.
- [ ] Add more personalized health recommendations.
- [ ] Compare predicted AQI with actual observed AQI.

## 🧪 Testing

Run tests:

```bash
pytest
```

Check code quality:

```bash
ruff check .
```

The test suite uses a fake provider, so tests do not require live API access.

## 🤝 Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Add tests where appropriate.
5. Submit a pull request.

## 📄 License

This project is distributed under the MIT License. See the `LICENSE` file for details.

---

<div align="center">

### 🌍 AirQ Assistant

**Making air-quality information easier to understand and act on.**

*Know the air. Make smarter decisions. Stay safe.*

</div>
