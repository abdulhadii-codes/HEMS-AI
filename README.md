# HEMS AI

Home energy intelligence for Pakistan (CUI competition, Problem Set 06). One connected data model drives every module: change an appliance and the bill, forecast, budget, carbon and insights all update.

## Modules
- **Command center:** KPIs, daily/weekly/monthly charts, solar, battery, home and grid energy flow
- **Appliances:** new accounts and new buildings start empty (friendly empty state). Add by type (Light, Fan, AC, TV, Heater, Refrigerator, Door lock, Curtain, Camera, Water pump, Custom) with a name and a picked or typed room; duplicate names in the same room are rejected; rename or move a room inline; remove with confirmation (down to zero). The Smart house, bill, forecast, insights and reports all rebuild from whatever appliances exist. Guest mode still opens a sample household that can be cleared.
- **Tariff engine:** Pakistani residential categories (Lifeline, Protected, Unprotected slabs, Time-of-Use peak and off-peak), each household assigned a category by the admin, automatic eligibility rules (Lifeline above 100 units falls to Protected, Protected above 200 falls to Unprotected), bill comparison across tariffs, editable rates (Admin), tariff history
- **Bill and forecast:** bill so far, predicted bill and units, 7-day forecast, confidence and assumptions
- **What-if simulator:** change hours, solar size, peak shifting and see units, bill and savings instantly
- **Budget and carbon:** budget tracking with warnings, configurable emission factor
- **Insights and alerts:** transparent rules-based insights, anomaly days, notifications
- **Home page:** hero, live dashboard preview, interactive peak-shifting demo, bento feature tiles, how it works, and honest limits
- **Administrator interface:** removed from the app at the owner's request (switched off with `ADMIN_UI=false` at the top of `app.js`; set it to `true` to bring it back). Database roles and policies remain. Rates are changed in the database, and each user sets their own tariff category on the Account page.
- **Buildings:** each account can hold several buildings (Home, University, Hospital, Commercial, Industrial, Office), each with its own appliances, floors and rooms, solar, budget and meter data, plus a comparison table and a building switcher
- **Meter data import:** CSV upload (date or timestamp plus kWh; hourly rows are summed per day) with row-by-row validation. Imported days are treated as actual readings and everything else stays labelled simulated; charts fade simulated days
- **Reports:** CSV export and a PDF report (branding, building, period, energy, cost, peak share, forecast, unusual days, solar, carbon, savings, recommendations and a daily chart), generated in the browser
- **What-if simulator:** appliance hours, solar size, battery size, tariff category and peak shifting, with battery saving and backup-hours estimates
- **Guest mode:** "Continue as guest" opens a sample household with no sign-up. Changes are kept only while the browser tab is open, and guests cannot reach admin pages or the Account page.
- **Accounts:** no preset accounts or passwords. Anyone can create a household account on the Sign in page. Each household's appliances, budget and solar settings are saved separately, and users change their own password and tariff category under Account.
- **AI advisor:** grounded analysis and Q&A with confidence and limits, prompt-injection refusal, local fallback
- **Project page:** architecture, where AI is used, data and assumptions, Pakistan deployment path, feeder-scale simulator
- Dark and light themes, collapsible sidebar, mobile bottom navigation, offline PWA

## Honesty notes
- All meter data is simulated demonstration data, labelled in the UI. Solar and battery are demo data.
- Tariff rates are base energy rates from NEPRA schedules reported in 2026 (Unprotected blocks 6 and 7 derived from old rate minus the reported cut). They exclude fixed charges, taxes and fuel adjustments, so estimates are not official bills. Enter current LESCO or MEPCO rates in the Tariff engine.
- The AI advisor page calls `/.netlify/functions/advise` (free-tier LLM). Until the function is deployed with an API key it runs in clearly labelled local mode, using rules and arithmetic only.
- Login runs in the browser only, so it is a demo-grade lock, not real security: anyone can read the page source and the accounts live in browser storage. Real security needs a backend (Supabase or Netlify Identity). Change every demo password and do not publish real passwords in the repo.
- `netlify/functions/advise.js` is the Claude endpoint used by the AI advisor page. It only accepts computed numbers, validates the JSON answer, caps savings at the bill and requires confidence and limits.


## Cloud setup (Supabase)
1. The database project `hems-ai` already has the schema from `supabase/migrations/001_core_schema.sql` and `002_private_helpers.sql` and `003_user_own_tariff_category.sql`. `config.js` holds its URL and public anon key.
2. In the Supabase dashboard open Authentication, Sign In / Providers, Email, and turn **Confirm email** off (usernames use fake emails like name@hems.app).
3. Open the site and create your account. Optional: to bring back the administrator interface set `ADMIN_UI=true` in `app.js` and promote a user with `update public.profiles set role = 'admin' where username = 'their_username';`
4. Deploy to Netlify (see below). Add `GROQ_API_KEY`, `SUPABASE_URL` and `SUPABASE_ANON_KEY` as environment variables (see `.env.example`).
5. See `docs/ARCHITECTURE_AND_SECURITY.md` for architecture, API and security notes.

## Files
- `index.html` home, `features.html`, `how-it-works.html`, `try-it.html`: separate pages for each menu item
- `app.html` the dashboard (sign in, household modules, admin console)
- `style.css` and `app.js` shared by every page, `sw.js` offline cache, `manifest.json` installable app
- `netlify/functions/advise.js` the AI function

## Run and deploy
For the live AI advisor, add ONE free key in Netlify > Site settings > Environment variables: `GROQ_API_KEY` (console.groq.com, no card) or `GEMINI_API_KEY` (aistudio.google.com). `ANTHROPIC_API_KEY` also works. Optional: `AI_PROVIDER` and `AI_MODEL`.
Open `index.html`, or `npx serve .`. Deploy: push to GitHub, import in Netlify, publish directory `.`, no build command.

## Not built yet
This app is an energy-intelligence platform, not a device remote: there are no manual on/off, brightness, scenes, schedules or voice control. The Smart house page is an automatic presence and window simulation. Guided demo mode, scheduler tab, gamification, Urdu interface, server-side login and a hosted database, 

## Known limits
- Excel (.xlsx) import is not built yet; CSV only.
- In cloud mode accounts and data live in Supabase. In local demo mode (no config.js values) they live in browser storage.
- Forecast and anomaly detection are statistical rules (weekday averages, standard deviations), not trained machine-learning models.

## Documents
`docs/ARCHITECTURE_AND_SECURITY.md`, `docs/TESTING_REPORT.md`, `docs/COMPETITION_CHECKLIST.md`, `docs/DEMO_SCRIPT.md`
