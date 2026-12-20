# CashIQ – AI-Powered Personal Financial Copilot

CashIQ is a complete, full-stack fintech web application built for Indian personal finance (**INR ₹**, **DD MMM YYYY**). It unifies multiple bank accounts via an Account Aggregator (Setu AA-compatible) architecture, automatically categorizes transactions, detects recurring payments/EMIs/subscriptions, forecasts 30/60/90-day cash flows, scores financial health (0–100), simulates hypothetical what-if decisions, and provides a grounded **CashIQ Copilot** conversational assistant.

---

## Demo Credentials (Judge Quick Start)

| Method | Credentials / Details |
| :--- | :--- |
| **One-Click Demo Login** | Click **"One-Click Judge Demo Login (Aarav Sharma)"** on `/login` |
| **Email Login** | `demo@cashiq.in` / `Demo@1234` |
| **Mobile Number Login** | `9876543210` / `Demo@1234` |
| **Google Sign-In (OAuth 2.0)** | Works immediately in Demo OAuth mode; set `GOOGLE_CLIENT_ID` & `VITE_GOOGLE_CLIENT_ID` for live Google OAuth |
| **New Account + Email OTP** | Register at `/register`, click **Send OTP** (auto-displays demo OTP if SMTP is unconfigured; sends real email if SMTP env vars are set) |
| **Demo PAN Verification** | `ABCDE1234F` (Success) · `FAILX0000Z` (Simulated Failure) |
| **Simulated AA OTP** | Any 6-digit number (e.g., `123456`) |

---

## Architecture & Tech Stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS (Light & Dark themes), Recharts, Lucide React, React Router, Axios, `@react-oauth/google`
- **Backend:** Python 3.11+, FastAPI, Pydantic v2, SQLAlchemy 2.0, PostgreSQL (with SQLite local dev fallback), `passlib[bcrypt]`, `python-jose` (JWT), `google-auth`
- **Financial Intelligence:** Pandas, NumPy, Scikit-learn (`TfidfVectorizer` + `MultinomialNB` transaction categorizer, `Ridge` trend-adjusted cash-flow forecaster)
- **Integrations:** Clean adapter pattern for **Setu Account Aggregator**, **Setu PAN Verification**, **Google OAuth 2.0**, **SMTP Email OTP**, and **OpenAI / Gemini LLM** (with deterministic grounded fallback)

---

## Quick Start (One-Command Local Run)

Inside the extracted `cashiq` folder:

```bash
# 1. First-time setup (creates Python .venv, installs backend & frontend packages)
npm run setup

# 2. Start BOTH FastAPI backend (port 8000) and React frontend (port 5173) together
npm start
```

Open **http://localhost:5173** (API Swagger docs: **http://localhost:8000/docs**).

---

## Alternative Manual / Docker Setup

### Option A: Docker Compose (PostgreSQL + Backend + Frontend)
```bash
cp .env.example .env
docker compose up --build
```
- Frontend: `http://localhost:5173`
- Backend API & Swagger UI: `http://localhost:8000/docs`

### Option B: Run Manually (Without Docker)

**1. Start Backend**
```bash
cd backend
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```
*(Uses local SQLite `cashiq_dev.db` automatically if `DATABASE_URL` is not set; set `DATABASE_URL=postgresql+psycopg2://...` for PostgreSQL.)*

**2. Start Frontend**
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:5173`.

---

## Environment Variables (`.env`)

| Variable | Purpose |
| :--- | :--- |
| `DATABASE_URL` | PostgreSQL connection URI (`postgresql+psycopg2://user:pass@host:5432/cashiq_db`) |
| `SECRET_KEY` | JWT signing & HMAC-SHA256 key (never commit production keys) |
| `GOOGLE_CLIENT_ID` / `VITE_GOOGLE_CLIENT_ID` | Google Cloud Console OAuth 2.0 Web Client ID |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` | Real 6-digit Email OTP delivery (falls back to Demo OTP when empty) |
| `AA_PROVIDER`, `SETU_AA_CLIENT_ID`, `SETU_AA_CLIENT_SECRET` | Set `AA_PROVIDER=setu` for Setu AA Sandbox; `demo` uses simulated AA adapter |
| `PAN_PROVIDER`, `SETU_PAN_CLIENT_ID`, `SETU_PAN_CLIENT_SECRET` | Set `PAN_PROVIDER=setu` for Setu PAN Sandbox; `demo` uses simulated PAN adapter |
| `LLM_PROVIDER`, `OPENAI_API_KEY`, `GEMINI_API_KEY` | `deterministic` (default grounded engine), `openai`, or `gemini` |

---

## Simulated vs. Real Integrations

CashIQ strictly separates demo simulations from live providers and displays a persistent **"DEMO DATA – Simulated financial information"** banner whenever running in demo mode:
- **PAN Verification:** Masked in the UI (`AB***12**F`) and stored via one-way keyed HMAC-SHA256 hash—never claims government verification in demo mode.
- **Account Aggregator:** Clearly states that PAN verification alone does not grant bank access; requires explicit institution discovery, consent approval, and OTP step (OTPs/passwords are never stored).
- **CashIQ Copilot:** Always executes backend calculation tools against the user's real database rows before generating explanations—never invents balances or transactions.

---

## API Groups (Swagger UI at `/docs`)

`/api/auth` · `/api/users` · `/api/pan` · `/api/banks` · `/api/accounts` · `/api/consents` · `/api/transactions` · `/api/analytics` · `/api/recurring` · `/api/health` · `/api/forecast` · `/api/simulator` · `/api/copilot` · `/api/recommendations` · `/api/notifications`
