# ANDRIPED AI SCALPER (simulation-only research and paper-trading app)

A FastAPI backend, a tested research/backtest/paper engine, and a mobile-first installable web app (PWA).
**There is no real-money trading, broker connection, order routing or payment code anywhere.** Tests assert this.

## Run locally
    pip install -r requirements.txt
    uvicorn app.main:app --port 8000        # open http://localhost:8000 ; API docs at /api/docs
Seeds three clearly labelled SYNTHETIC sample datasets on first start.

## Tests (what was actually run)
    python3 -m pytest tests --ignore=tests/ui_smoke.py     # 85 passed (engine 46 + API 39)
    BASE=http://localhost:8000 python3 tests/ui_smoke.py    # 25/25 browser steps passed (Chrome, 360px viewport)

## Layout
- `engine/`: indicators, OHLC validation, 5 research modules, backtester, paper ledger (pure Python, no network)
- `app/`: FastAPI API v1 (`main.py`) and SQLAlchemy models (`models.py`, 27 tables)
- `web/`: single-page app (hash router), service worker, manifest
- `schema.sql`: PostgreSQL DDL generated from the models; `Dockerfile`, `.env.example`, `requirements.txt`
- `tests/`: engine, API (auth, authorization, uploads, risk, exports) and browser smoke tests

## Use on Android
**Option 1 (works now): install as an app.** Deploy the server over HTTPS, open it in Chrome on the phone, menu > "Install app".
**Option 2: APK.** `android/` is a small WebView shell around your deployed server. **I could not build it in my sandbox** (network policy blocked
Google's Android SDK and Maven), so the APK build is **untested**. To build it in the cloud: push this folder to a GitHub repo, open
Actions > "Build Android APK" > Run workflow, enter your server's HTTPS URL, then download the `andriped-scalper-apk` artifact and install it
(allow "install unknown apps"). The APK is debug-signed, fine for personal use, not for Play Store.
APK limitations: the server must be deployed first (the app is only a window onto it); CSV *report downloads* use browser blob downloads, which a
WebView does not handle, so use the Chrome-installed version for exports. CSV *import* works.

## Deploy
    docker build -t andriped-scalper . && docker run -p 8000:8000 -e DATABASE_URL=postgresql+psycopg://USER:PASS@HOST/scalper andriped-scalper
Put it behind TLS. Set `APP_ENV=prod`. Not deployed by me: no hosting links exist.

## Feature checklist
Done and tested: sign-up/in/out, password reset (code returned only in dev), profile/settings, onboarding disclosure, dashboard, market explorer with
candlestick chart + SMA/EMA/Bollinger/support-resistance + RSI/MACD/ATR/ADX/stochastic, watchlists, CSV import with validation and timezone handling,
5 research modules with evidence/no-signal, strategy CRUD + versioning, async backtests with costs/metrics/comparison, paper orders (market/limit/stop),
SL/TP, journal, audit ledger, risk limits, analytics, CSV/JSON export, notifications with preferences, learning centre, help, about/disclosures,
account export and deletion, MT5 centre (honest "not supported" state).

## Known limitations (honest)
- **Not built:** native APK; live/read-only MT5 bridge (CSV import instead); real email delivery for password reset (needs SMTP); Alembic migrations (schema is `create_all` + `schema.sql`); websockets/SSE (backtests poll); a proper job queue (in-process thread pool).
- Backtest strategy builder supports one rule family (SMA cross) with ATR stops. Research modules are not yet selectable as backtest strategies.
- Strategy "walk-forward"/train-test split exists in the engine but is not exposed in the UI.
- Rate limiter is in-memory (single process). Sessions are bearer tokens in localStorage.
- Candle charts are hand-drawn SVG: no pinch-zoom or crosshair. Timeframes limited to the imported dataset's resolution.
- Not tested: PostgreSQL runtime (only SQLite), screen readers, real Android devices, load.
- Terms/privacy/risk text are placeholders requiring review by a qualified adult/legal professional.
- Sample data is synthetic random walk; results on it mean nothing about real markets.
