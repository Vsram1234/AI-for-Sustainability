# AI-Based Smart Window Control System

A Streamlit application for sustainable home automation. The project demonstrates AI-style pattern detection, classification, prediction, decision support, agentic automation, explainable AI prompting, energy-saving estimates, sustainability scoring, dashboards, and report export.

## Features

- Manual, sample dataset, and offline weather-snapshot inputs
- Device-location weather input using browser geolocation
- Real weather lookup with Open-Meteo by default
- Optional AccuWeather lookup when `ACCUWEATHER_API_KEY` is configured
- Weather condition display: `Sunny`, `Cloudy`, or `Rainy`
- AI weather suggestions through Groq when `GROQ_API_KEY` is configured
- Input validation for temperature, humidity, rain probability, AQI, wind speed, and time
- Data preprocessing for time period and indoor/outdoor temperature gap
- AI pattern detection for heat, cold, humidity, rain, pollution, wind, and comfort
- Classification into comfort, rain, pollution, wind, dust, and energy-saving modes
- Window action prediction: `Open`, `Close`, `Partial`, or `No Change`
- Automatic actuator command generation: `OPEN_WINDOW`, `OPEN_WINDOW_PARTIAL`, `CLOSE_WINDOW`, or `HOLD_POSITION`
- Configurable real-time AI agent refresh for live weather calculations
- Door security recommendation: `Lock`, `Unlock`, or `No Change`
- Decision support with confidence and explainable reasoning
- IBM Granite-ready prompt generation for LLM explanations
- Energy saving, monthly cost saving, carbon reduction, and green score estimates
- Dashboard metrics, environmental chart, agent activity log, TXT report, and PDF export

## Run

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

For AccuWeather support, set an API key before running the app:

```bash
export ACCUWEATHER_API_KEY="your_api_key_here"
streamlit run app.py
```

For AI-generated weather suggestions, set the Groq key before running the app:

```bash
export GROQ_API_KEY="your_groq_key_here"
streamlit run app.py
```

If `GROQ_API_KEY` is not set or the API is unavailable, the app still provides a local AI-style suggestion from the rule engine.

## Project Structure

- `app.py` starts the Streamlit dashboard.
- `dashboard.py` renders the UI, workflow panels, charts, and report downloads.
- `ai_engine.py` contains validation, preprocessing, pattern detection, classification, prediction, decision support, explainable AI, and sustainability scoring.
- `weather.py` provides offline weather data and sample dataset loading.
- `weather.py` also integrates live coordinate-based weather through Open-Meteo and optional AccuWeather.
- `prompt.py` stores the IBM Granite / LLM explanation prompt.
- `utils.py` stores report, PDF, and shared helper functions.
- `assets/` stores image assets.
- `data/sample_data.csv` stores test scenarios.

## AI Workflow

```text
Real-Time Weather Readings
      |
Data Validation
      |
Data Preprocessing
      |
Pattern Detection
      |
Classification
      |
Prediction
      |
Decision Support
      |
Explainable AI / IBM Granite Prompt
      |
Window + Door Recommendation
      |
Window Actuator Command
      |
Energy Saving + Sustainability Score
      |
Dashboard + Report
```

## Automatic Agent Loop

```text
AI Agent Starts
      |
Read Device Location
      |
Fetch Real-Time Weather
      |
Calculate Temperature, Rain, AQI, Humidity, Wind
      |
Detect Weather Pattern
      |
Predict Window State
      |
Generate Actuator Command
      |
Update Dashboard and Report
      |
Repeat on Refresh Interval
```

In `Device Location Weather` mode, enable `AI agent automatic operation`. The app refreshes on the selected interval, fetches current weather again, recalculates the decision, and updates the command shown on the dashboard.

## Example Scenarios

- Heavy rain or unhealthy AQI recommends `Close`.
- Heavy rain, strong wind, night operation, or safety preference recommends door `Lock`.
- Cool, clean outdoor air recommends `Open` for natural ventilation.
- Moderate rain risk, night operation, or user safety preference can recommend `Partial`.
- Hot outdoor conditions trigger energy-saving mode to reduce cooling losses.

## Notes

The current implementation uses deterministic AI-style scoring so the project runs offline and is easy to explain during review. The prompt in `prompt.py` can be sent to IBM Granite through watsonx.ai if cloud credentials are added later.
