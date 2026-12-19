# HEMS AI

### Home Energy Management & Intelligence Platform

**[🚀 Live Demo — Explore HEMS AI](https://hemsai.netlify.app/)**

HEMS AI is a web-based energy management platform designed to help households understand, monitor, and optimize their electricity consumption.

Built with a focus on Pakistan's residential energy landscape, it combines appliance-based consumption estimates, electricity tariff calculations, forecasting, scenario simulation, and AI-assisted energy insights in one platform.

The goal is to make household energy usage easier to understand and help users make more informed decisions about electricity consumption and costs.

> **Project Status:** Working prototype with demonstration data and estimated calculations. Live utility-meter integration and direct smart-device control are not currently supported.

---

## Key Features

- **Energy Dashboard** — Consumption and cost indicators, daily, weekly, and monthly charts, energy-flow visualizations, and household summaries.
- **Appliance Management** — Add, rename, move, and remove appliances; organize them by rooms and buildings.
- **Multi-Building Support** — Manage separate energy settings and appliance data for different building types.
- **Pakistan-Based Tariff Engine** — Lifeline, Protected, Unprotected, and Time-of-Use categories, including tariff eligibility logic and peak/off-peak comparisons.
- **Bill Estimation & Forecasting** — Estimated electricity consumption and costs, seven-day forecasts, confidence indicators, and assumptions.
- **What-If Simulator** — Explore changes to appliance operating hours, solar capacity, battery capacity, tariff categories, and peak-hour usage.
- **Budget & Carbon Tracking** — Monitor configured electricity budgets and estimate carbon emissions.
- **Meter Data Import** — Import CSV readings, validate individual rows, and aggregate hourly readings into daily totals.
- **Energy Reports** — Export data to CSV and generate PDF summaries with consumption and cost analysis.
- **Insights & Alerts** — Rule-based recommendations, unusual consumption indicators, and in-app notifications.
- **AI Energy Advisor** — Ask questions about calculated energy figures and receive AI-assisted explanations and recommendations.
- **Guest Mode** — Explore a sample household without creating an account.
- **Responsive Design & PWA** — Dark and light themes, mobile-friendly layouts, and offline-capable application support.

## How It Works

1. Create an account or explore the platform using guest mode.
2. Configure buildings, rooms, appliances, and energy settings.
3. Calculate estimated electricity consumption and costs.
4. Explore forecasts, tariff comparisons, and energy-saving scenarios.
5. Review insights, recommendations, and generated reports.

All major modules use a connected energy data model to keep calculations and visualizations consistent when household settings change.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive design |
| Vanilla JavaScript | Application logic and calculations |
| Supabase | Authentication and database |
| Netlify Functions | Server-side functionality |
| Groq / Gemini / Anthropic | AI-assisted analysis |
| PWA | Offline application support |

The application uses a lightweight frontend architecture without React, Flutter, or a frontend build framework.

## Getting Started

### Run Locally

Requirements: Node.js (for the local development server).

Clone the repository:

```bash
git clone <your-repository-url>
```

Navigate to the project directory:

```bash
cd gridwise-ai
```

Start the local server:

```bash
npx serve .
```

Open the local URL provided by the server.

Cloud account functionality and live AI responses require the appropriate services to be configured.

## Deployment

HEMS AI can be deployed using Netlify.

1. Push the project to GitHub.
2. Import the repository into Netlify.
3. Configure the required environment variables.
4. Deploy the application.

The project includes a Netlify configuration and serverless AI functionality.

Private API credentials must remain server-side and should never be committed to the repository.

## Data & Limitations

HEMS AI currently focuses on energy analysis, estimation, and decision support.

- Built-in meter readings are simulated demonstration data.
- Imported CSV readings are identified separately.
- Solar and battery flows are modelled demonstrations rather than live hardware readings.
- Forecasting and anomaly detection use statistical and rule-based calculations, not trained machine-learning models.
- Electricity bills are estimates and may exclude taxes, fixed charges, fuel adjustments, and other applicable charges.
- Tariff rates should be checked against the latest applicable electricity schedules.
- The AI advisor uses an external provider when configured and a rules-based local fallback otherwise.
- Direct appliance control, live smart-meter integration, scheduling, and voice control are not currently implemented.
- CSV import is supported; Excel import is not currently available.
- The current authentication implementation should not be considered production-grade security.

## Project Documentation

Additional technical documentation is available in the `docs/` directory:

- `ARCHITECTURE_AND_SECURITY.md` — Architecture and security considerations.
- `TESTING_REPORT.md` — Testing results and outstanding issues.
- `COMPETITION_CHECKLIST.md` — Internal feature checklist.
- `DEMO_SCRIPT.md` — Demonstration guide.

---

**HEMS AI — Understand Your Energy. Make Smarter Decisions.**
