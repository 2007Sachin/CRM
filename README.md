# Revenue Command Center for a Voice-AI Platform

A revenue and unit-economics console for a usage-billed voice-AI business (modelled on a Bolna-style platform): which customers make money, which are about to churn, and what each call actually costs.

**Live demo:** [crm-rosy-gamma.vercel.app](https://crm-rosy-gamma.vercel.app) (demo mode, synthetic data)

![Revenue Command Center](docs/dashboard.png)

## Problem

A voice-AI platform pays per minute for the LLM, text-to-speech and telephony behind every call, and bills customers per minute. Revenue can grow while margin shrinks, because each customer runs a different stack. A standard CRM shows deals and seats, not cost per call.

## Approach

Price every call from its stack, then roll those numbers up to customer and sector level so growth, margin and churn sit on one screen.

```mermaid
flowchart LR
    C[Call: stack + duration] --> P[Pricing engine<br/>LLM + TTS + telephony cost/min<br/>+ markup]
    P --> M[Cost, revenue, margin %]
    M --> U[Customer view<br/>plan, usage trend, margin]
    U --> S[Segments<br/>cash cows, conversion targets,<br/>churn risk]
    U --> X[Sector revenue + funnel]
```

## What it does

- **Unit economics per call:** `services/pricing_engine.py` prices LLM, TTS and telephony per minute, adds a fixed per-minute markup, and flags calls under 20% margin.
- **Command center:** time to convert, signup → trial → paid funnel, revenue by sector (BFSI, EdTech, Health Tech and others).
- **Segments:** high-revenue customers, high-usage free-plan users worth converting, and churn risk (margin under 15% or falling usage).
- **Drill-down:** overview → customer lists → a customer drawer with call and latency history.

## Tech stack

React, TypeScript, Vite, Tailwind CSS, Recharts · FastAPI (Python) · Supabase (Postgres) · Vercel (one project serving the SPA and `/api`)

## Run locally

```bash
npm install
pip install -r api/requirements.txt
cp .env.example .env            # SUPABASE_URL, SUPABASE_KEY
npm run dev                     # front end
cd api && uvicorn index:app --reload   # API, in a second terminal
```

Database: run `schema.sql` in the Supabase SQL editor, then `python backend/seed.py` (or `seed.sql`) for sample data.

## API

| Method | Route | Returns |
| --- | --- | --- |
| POST | `/api/simulate-traffic` | Generates test calls |
| GET | `/api/analytics/pulse` | Latest 50 calls |
| GET | `/api/analytics/funnel` | Funnel metrics |
| GET | `/api/analytics/sectors` | Revenue by industry |
| GET | `/api/users/risk` | Customers at risk, with reasons |
| GET | `/api/command-center-data` | Churn risk, new arrivals, top performers |

## Product notes

- Margin is computed per call rather than per account, because two customers on the same plan can have very different stacks and costs.
- The public deployment runs in demo mode on synthetic customers, so it can be shared without a live database.
- Per-minute provider rates in the pricing engine are illustrative inputs, not quotes.
