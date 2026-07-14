# 🏗️ BIM-AI Decision Making System

An AI-assisted risk and decision-support system for civil engineering / BIM (Building Information Modeling) portfolios — combining exploratory analytics, a Random Forest risk classifier, and a local LLM (Llama 3.2 via Ollama) that turns model output into actionable project decisions.

*Built for EM 622-A, Stevens Institute of Technology.*

## What it does

Given a portfolio of construction projects (cost, schedule, safety, and site telemetry data), the system:

1. **Explores the portfolio** — 5 charts covering risk by project type, cost overrun by city, schedule delay distribution, variable correlations, and completion vs. safety risk
2. **Predicts risk** — a Random Forest classifier trained on 15 engineered features (cost overrun %, schedule ratio, safety score, vibration, crack width, etc.) to classify projects as Low / Medium / High risk, with feature-importance ranking to show which variables actually drive risk
3. **Simulates scenarios** — an interactive dashboard tab where you adjust cost, schedule, and safety sliders and get a live risk prediction plus a composite risk gauge
4. **Generates decision plans** — feeds the prediction and project metrics to a local Llama 3.2 model, which returns a structured plan (situation summary, two options, a recommendation, and the single biggest red flag) rather than just a risk score
5. **Advises at the portfolio level** — an AI advisor tab that answers open-ended questions ("which 3 projects should I pause to save budget?") using aggregate portfolio stats as context

## Dashboard

| Tab | What's in it |
|---|---|
| 📊 **Portfolio Overview** | Live-filtered KPIs, risk-by-type, overrun-by-city, delay distribution, safety scatter |
| 🗺️ **Geospatial Map** | Project bubbles plotted on a US map, city-level rollups |
| 🔬 **Project Simulator** | Slider-driven "what-if" risk prediction + AI-generated decision plan |
| 🤖 **AI Advisor** | Free-text portfolio strategy questions answered against live filtered data |

## Why the local LLM

Ollama runs the model locally rather than calling a hosted API — no API keys, no per-call cost, and the model only ever sees the aggregated project stats it's given in-prompt, not raw uploaded data.

## Stack

`Python` · `pandas` / `NumPy` · `scikit-learn` (Random Forest) · `Plotly` · `Streamlit` · `Ollama` (Llama 3.2)

## Run it

```bash
pip install -r requirements.txt

# Ollama must be installed and running locally, with the model pulled:
ollama pull llama3.2

streamlit run dashboard.py
```

The dashboard expects a CSV with columns matching `bim_ai_civil_engineering_dataset.csv` (cost, schedule, safety, and location fields per project) — upload your own via the sidebar or use the sample dataset.

## Notebook

The original analysis and dashboard-writer notebook is in [`BIM_Decision_System.ipynb`](./BIM_Decision_System.ipynb) — run top to bottom in Colab to regenerate the 5 charts, retrain the model, and launch the dashboard via `pyngrok`/localhost tunnel.

---

Part of my AI/ML product work — see my [portfolio](https://render-reflection-relay.lovable.app) for the product-management side of this and related projects.
