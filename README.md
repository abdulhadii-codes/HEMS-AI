# HEMS AI

### Home Energy Management & Intelligence Platform

HEMS AI is a browser-based energy management platform focused on household electricity use in Pakistan. It brings appliance-based consumption estimates, Pakistani tariff calculations, forecasting, scenario simulation, and energy insights into one interface.

The project was developed for **CUI Competition — Problem Set 06**. Its purpose is to make household electricity usage easier to understand and to help users explore practical ways to manage consumption and estimated costs.

> **Project status:** Working student-project prototype. Some features use demonstration data or estimates; this is not a live utility-meter or smart-device control system.

---

## What the platform includes

- **Energy dashboard** — consumption and cost indicators, daily/weekly/monthly charts, energy-flow visualizations, and household summaries.
- **Appliance management** — add, rename, move, and remove appliances; organize them by room and building.
- **Multi-building support** — maintain separate energy settings and appliance data for different building types.
- **Pakistan tariff calculations** — Lifeline, Protected, Unprotected, and Time-of-Use categories, including tariff eligibility logic and peak/off-peak comparisons.
- **Bill estimates and forecasts** — estimated consumption and costs, a seven-day forecast, confidence indicators, and stated assumptions.
- **What-if simulator** — explore changes to appliance hours, solar capacity, battery capacity, tariff category, and peak-hour usage.
- **Budget and carbon estimates** — monitor a configured budget and estimate emissions using a configurable factor.
- **Meter-data import** — import CSV readings, validate rows, and aggregate hourly readings into daily totals.
- **Reports** — export data to CSV and generate browser-produced PDF summaries.
- **Insights and alerts** — rule-based recommendations, unusual-day indicators, and in-app notifications.
- **AI energy advisor** — ask questions about the app's calculated energy figures; a labelled local fallback is available when a live AI provider is not configured.
- **Guest demonstration** — explore a sample household without creating an account.
- **Responsive interface and PWA support** — dark/light themes, mobile layouts, and an installable offline-capable shell.

## Screens and navigation

The project has separate public-facing pages and an application dashboard:

| File | Purpose |
|---|---|
| `index.html` | Home page and platform introduction |
| `features.html` | Feature overview |
| `how-it-works.html` | Explanation of the workflow |
| `try-it.html` | Demonstration entry point |
| `app.html` | Dashboard and household modules |

The shared application code and styles are in `app.js` and `style.css`.

## How it works

1. A user opens the platform and either explores the guest demonstration or creates an account.
2. The user configures buildings, rooms, appliances, and available energy settings.
3. HEMS AI calculates estimated consumption and electricity costs from the configured data and any imported readings.
4. Forecasting, tariff comparisons, budget tracking, and scenario simulations use the same household data.
5. The dashboard, insights, and reports present the resulting calculations.

This connected-data approach is intended to keep the platform's modules consistent when household settings change.

## Technology

- **Frontend:** HTML5, CSS3, vanilla JavaScript
- **Cloud services:** Supabase Authentication and PostgreSQL with Row Level Security (when configured)
- **Serverless function:** Netlify Functions
- **AI providers:** Groq, Google Gemini, or Anthropic (configured server-side)
- **Charts and reports:** browser-based visualizations and PDF generation
- **Deployment:** Netlify or a static web server
- **PWA:** Web App Manifest and service worker

No React, Flutter, or frontend build framework is required.

## Run locally

You need a recent version of Node.js if you want to use the local static server.

1. Clone the repository:

   ```bash
   git clone <your-repository-url>
   ```

2. Enter the project directory:

   ```bash
   cd gridwise-ai
   ```

3. Start a local server:

   ```bash
   npx serve .
   ```

4. Open the local address printed by the server.

You can also open `index.html` directly for a basic demonstration. Cloud account features and live AI responses require the relevant services to be configured.

## Deployment

The repository includes a `netlify.toml` configuration for publishing the site and deploying the `netlify/functions` directory.

At a high level:

1. Push the project to a GitHub repository.
2. Import that repository into Netlify.
3. Set the required service credentials in Netlify's environment-variable settings.
4. Deploy the site.

For the AI advisor, configure one supported provider key on the server side. The function supports Groq, Gemini, and Anthropic. Do not place private provider keys in frontend files or commit them to Git.

For cloud mode, configure the Supabase project and apply the SQL migrations in `supabase/migrations/`. The browser uses the public Supabase key; database permissions must be enforced by Row Level Security. Never use a Supabase `service_role` key in client-side code.

See `.env.example` for the names of the server-side environment variables. It is a template only; add actual secret values through your hosting provider's environment settings.

## Data, assumptions & limitations

HEMS AI is a prototype for analysis and demonstration. Interpret its outputs with these limitations in mind:

- Built-in meter readings are simulated demonstration data. User-imported CSV readings are identified separately in the interface.
- Solar and battery flows are modelled demonstrations, not readings from connected hardware.
- Forecasting and unusual-day detection use statistical and rule-based calculations; they are not trained machine-learning models.
- Electricity costs are estimates based on configured tariff rates. They may not include all taxes, fixed charges, fuel adjustments, duties, or other items on an official electricity bill.
- Tariff schedules can change. Verify rates against the latest applicable official schedule before relying on an estimate.
- The AI advisor explains figures calculated by the application. Its responses depend on the configured provider; local mode uses rules and arithmetic rather than a live language model.
- The platform does not currently provide direct appliance switching, brightness control, scenes, schedules, voice control, or live smart-meter integration.
- CSV import is supported; Excel (`.xlsx`) import is not implemented.
- The administrator interface is currently disabled in the application. Tariff rates are not edited through a public admin screen.

## Security notes

- Keep API keys and other private credentials out of source control.
- Use environment variables for server-side AI provider credentials.
- The Supabase browser key is a public/anon key, not a secret; it must only be used with correctly configured Row Level Security policies.
- Do not expose a Supabase `service_role` key in browser code.
- Review `docs/ARCHITECTURE_AND_SECURITY.md` before deploying or changing authentication and database policies.

## Project documentation

More detailed project material is available in the `docs/` directory:

- [`ARCHITECTURE_AND_SECURITY.md`](docs/ARCHITECTURE_AND_SECURITY.md) — system architecture, API flow, and security considerations.
- [`TESTING_REPORT.md`](docs/TESTING_REPORT.md) — tests performed and items not yet verified.
- [`COMPETITION_CHECKLIST.md`](docs/COMPETITION_CHECKLIST.md) — feature coverage against the competition problem set.
- [`DEMO_SCRIPT.md`](docs/DEMO_SCRIPT.md) — suggested demonstration flow.

## Current development boundaries

The project focuses on energy visibility, estimation, and decision support. Hardware integration, live meter feeds, direct appliance control, advanced machine-learning forecasting, Excel import, and a production-grade operational deployment are outside the current implementation.

---

**HEMS AI — Understand your energy. Make informed decisions.**

Developed for **CUI Competition — Problem Set 06**.
