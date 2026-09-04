<div align="center">

# 🏙️ ACUD Smart Planning System
### AI-Powered Event & Crowd Intelligence for Egypt's New Administrative Capital

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Built%20with-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![scikit-learn](https://img.shields.io/badge/ML-scikit--learn-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-8E75B2?logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](#license)

</div>

---

## 📌 The Problem

Egypt's **New Administrative Capital (ACUD)** is one of the largest urban development projects in the world — a city designed to host government functions, cultural landmarks, sports venues, and large-scale public events. As the city grows, its event organizers and city planners face three recurring, high-stakes questions:

1. **Will this event succeed?** Before committing budget, artists, and venues, planners need to know whether an event is likely to draw a strong crowd — but this decision is usually made on gut feeling rather than data.
2. **Is a venue at risk of dangerous overcrowding?** Large gatherings (concerts, expos, sporting events) can quickly become unsafe if attendance, staffing, and gate capacity aren't balanced — and by the time it's visibly unsafe, it's often too late to react.
3. **What are visitors actually saying — and what should we do about it?** Post-event feedback piles up across surveys and reviews, but manually reading thousands of comments to extract actionable insight doesn't scale.

On top of the planning side, **visitors themselves** need a way to explore the Capital without guessing which landmarks, malls, or venues will be packed on a given day and hour.

## 💡 The Solution

**ACUD Smart Planning System** is a single Streamlit web application with two integrated experiences:

- An **Admin Intelligence Suite** — three machine-learning-driven phases that turn raw operational and feedback data into predictions, risk alerts, and AI-generated recommendations.
- **CrowdSense** — a public-facing visitor tool that forecasts crowd levels across the Capital's landmarks and venues, suggests quieter alternatives, and answers questions through an AI concierge chatbot.

Both experiences share one cohesive editorial design system (deep charcoal, brass-gold accents, Cormorant Garamond typography) so the platform feels like a single, polished product rather than a collection of prototypes.

---

## ✨ Features

### 🔐 Admin Suite

| Phase | What it does | Model |
|---|---|---|
| **1 — Event Success Prediction** | Predicts an event's expected attendance rate from ~30 inputs (artist popularity, marketing spend, pricing, venue, weather, logistics) and estimates resulting attendance and revenue. Surfaces the top drivers behind each prediction and gives tailored recommendations to improve outlook. | Random Forest Regressor (scikit-learn) |
| **2 — Crowd Risk Classification** | Classifies live event conditions (attendance, capacity, gate count, staffing) into **Low / Medium / High** crowd-safety risk, with an occupancy-ratio breakdown of what's driving the risk. For Medium/High risk, Gemini generates specific, actionable remediation steps for operations teams. | Feed-forward Neural Network (MLPClassifier) + Gemini |
| **3 — AI Feedback Analyzer** | Ingests raw visitor feedback (bundled datasets or a fresh upload) and produces a structured report: sentiment breakdown by aspect, standout praise and complaints, and prioritized recommendations — using a map-reduce prompting strategy so it scales to large feedback sets. | Google Gemini |

### 🌐 CrowdSense (Public Visitor Tool)

- **Crowd forecasting** by location, day, hour, and context (holidays, special events, season) with an at-a-glance Low/Medium/High indicator.
- **Smart alternatives** — when a location is likely to be crowded, CrowdSense recommends comparable nearby venues matched to the visitor's budget, group type, and preferred style.
- **AI concierge chatbot** that answers questions about the Capital's landmarks, best visiting times, and navigation using the underlying crowd-pattern data.
- **Interactive landmark gallery** showcasing the Capital's cathedral, mosque, opera house, iconic tower, and green river district.

### 🖥️ Unified Platform Design
- One login-gated entry point for Admins; open, no-login access for visitors.
- Shared editorial theme (color system, typography, Plotly chart styling) across every screen.
- Graceful degradation — the app runs cleanly even if optional assets (logo, photos) are missing.

---

## 🧠 How It Works

```
                         ┌─────────────────────────┐
                         │        app.py            │
                         │  (Streamlit entry point) │
                         └────────────┬──────────────┘
                                      │
                 ┌────────────────────┼────────────────────┐
                 │                    │                    │
          ┌──────▼──────┐     ┌───────▼───────┐    ┌────────▼────────┐
          │   Admin      │     │   Admin        │    │   Visitor        │
          │  (login)     │     │  Intelligence  │    │   CrowdSense      │
          └──────┬──────┘     │    Phases       │    │   Experience      │
                 │            └───────┬───────┘    └────────┬────────┘
                 │                    │                     │
        ┌────────▼────────┐  ┌────────▼────────┐   ┌────────▼────────┐
        │ Phase 1          │  │ Phase 2          │   │ Live crowd        │
        │ Random Forest    │  │ Neural Network   │   │ prediction +      │
        │ (event success)  │  │ + Gemini         │   │ AI chatbot +      │
        │                  │  │ (crowd risk)     │   │ smart alternatives│
        └──────────────────┘  └──────────────────┘   └──────────────────┘
                 │
        ┌────────▼────────┐
        │ Phase 3          │
        │ Gemini map-reduce│
        │ (feedback →      │
        │  insight report) │
        └──────────────────┘
```

Each phase is trained live from CSV datasets bundled with the app (cached with `st.cache_resource`/`st.cache_data`), so predictions always reflect the shipped data — no separate model-training step is required to run the app.

---

## 🛠️ Tech Stack

- **Frontend / App Framework:** [Streamlit](https://streamlit.io/)
- **Data & ML:** pandas, NumPy, scikit-learn (Random Forest Regressor, MLP Classifier)
- **Generative AI:** Google Gemini (`google-genai`) for remediation guidance, feedback analysis, and the visitor chatbot
- **Visualization:** Plotly
- **Notebook / Research:** Jupyter (`Phase_1_ML_Project.ipynb`) documenting the original event-success modeling process

---

## 📂 Project Structure

```
ACUD-Project-AI/
├── ACUD_Smart_Planning_System_v3/     # Main Streamlit application
│   ├── app.py                         # Single entry point (Admin + Visitor)
│   ├── requirements.txt
│   ├── assets/                        # Logos, landmark photos, chat icons
│   ├── 01_event_success_prediction_actual_expanded__2_.csv   # Phase 1 data
│   ├── crowd_risk_dataset_15000.csv                          # Phase 2 data
│   ├── ACUD_Event_Feedback_Dataset.csv                       # Phase 3 data
│   ├── Arts_Theatre_Festival_Feedback_Long.csv                # Phase 3 data
│   ├── Corporate_Tech_Conference_Feedback_Short.csv            # Phase 3 data
│   ├── Sports_Events_Feedback_Average.csv                      # Phase 3 data
│   └── CrowdSense_Dummy_Dataset_Enhanced_LLM.csv               # CrowdSense data
├── Phase_1_ML_Project.ipynb           # Research notebook: event-success modeling
├── ACUD_Event_Success_Prediction.pptx # Project presentation deck
└── ACUD_LOGO_1.png                    # Project logo
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- A [Google Gemini API key](https://ai.google.dev/) (required for the AI-powered features: Phase 2 remediation, Phase 3 analysis, and the CrowdSense chatbot)

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/ACUD-Project-AI.git
cd ACUD-Project-AI/ACUD_Smart_Planning_System_v3

# Install dependencies
pip install -r requirements.txt
```

### Configuration

Set your Gemini API key as an environment variable before launching:

```bash
export GEMINI_API_KEY="your-api-key-here"
```

### Run the app

```bash
streamlit run app.py
```

The app will open in your browser. From the landing screen, choose **Admin** to explore the intelligence phases (login required) or **User** to jump straight into CrowdSense.

> ⚠️ **Note:** Admin credentials are configured inside `app.py`. Replace the default demo credentials before any real deployment.

---

## 📊 Datasets

| Dataset | Used by | Description |
|---|---|---|
| `01_event_success_prediction_actual_expanded__2_.csv` | Phase 1 | Historical event records with marketing, pricing, venue, and outcome data |
| `crowd_risk_dataset_15000.csv` | Phase 2 | 15,000 simulated crowd scenarios labeled by risk level |
| `ACUD_Event_Feedback_Dataset.csv`, `Arts_Theatre_Festival_Feedback_Long.csv`, `Corporate_Tech_Conference_Feedback_Short.csv`, `Sports_Events_Feedback_Average.csv` | Phase 3 | Visitor feedback across four event domains, with aspect/sentiment ground truth for evaluation |
| `CrowdSense_Dummy_Dataset_Enhanced_LLM.csv` | CrowdSense | Historical crowd patterns by location, day, hour, and event context |

---

## 🗺️ Roadmap

- [ ] Replace simulated crowd data with live sensor / ticketing feeds
- [ ] Add role-based access control for multiple admin teams
- [ ] Deploy as a multi-tenant service for other venues across the Capital
- [ ] Expand the feedback analyzer to support Arabic-language reviews natively

---

## 📄 License

This project is licensed under the MIT License — see the `LICENSE` file for details.

---

<div align="center">
Built for the New Administrative Capital · Egypt 🇪🇬
</div>
