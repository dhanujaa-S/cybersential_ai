# CyberSentinel AI (Round 1 Prototype)

Decision-support web app for security analysts handling conflicting, incomplete, or delayed alerts. Built for **GSX BuildX '27**.

> **Synthetic data notice:** All alerts, weights, costs, and scenarios in this repository are **synthetic**. Nothing is blocked automatically — **the analyst always makes the final decision.**

## Problem

Firewall, IDS, login monitor, and endpoint tools frequently raise alerts that contradict each other (e.g., impossible travel + large outbound transfer alongside a clean endpoint scan), arrive late, or are missing key context. CyberSentinel AI combines them into one incident view, separates supporting from contradicting and missing evidence for each explanation, and compares response actions by expected cost.

## Architecture

```mermaid
flowchart LR
    Rules["/data/rules.json\n(weights, costs, reliability)"] --> Engine["Evidence Engine\n(backend/app/engine.py)"]
    Scenarios["/data/scenarios/*.json\n(synthetic alerts)"] --> Engine
    Engine --> API["FastAPI Backend\n(backend/app/main.py)"]
    Memory["In-Memory Decisions\n(Round 1 only)"] <--> API
    API <--> UI["React + Vite + Tailwind\nDashboard (frontend/)"]
    UI --> Analyst["Security Analyst\n(final decision)"]
```

## How Scoring Works

All scoring is **deterministic and rule-based**. No LLM alters any score. Weights, source reliability, delay thresholds, missing-evidence checks, and action costs live in [`data/rules.json`](data/rules.json).

1. **Weighted alert score per hypothesis** (`attack`, `legitimate`, `misconfiguration`):
   $$\text{score}(h) = \sum_i \text{weight}(signal_i, h) \times \text{reliability}(source_i)$$
2. **Relative support** (shown as relative support, *not* true probabilities):
   $$\text{support}(h) = \text{softmax}\!\left(\frac{\text{score}}{2}\right)$$
3. **Evidence split per hypothesis**:
   - Positive weight → **Supporting**
   - Negative weight → **Contradicting**
   - Zero weight → **Neutral**
4. **Delayed alert flag**: flagged `delayed` if `received_time - event_time > 10 minutes`.
5. **What-if action comparison** (costs 0–10, lower is better):
   $$\text{expected\_cost}(a) = \sum_h \text{support}(h) \times \text{cost}(a, h)$$
   The action with the lowest expected cost is marked **Suggested**.

## Repository Structure

```text
/backend
  /app        # Pydantic models, deterministic evidence engine, FastAPI app
  /tests      # pytest unit & API tests
  requirements.txt
/frontend     # React + Vite + TypeScript + Tailwind one-page dashboard
/data
  rules.json
  /scenarios  # account_takeover.json, travelling_employee.json, bad_firewall_rule.json
.env.example
.gitignore
README.md
```

## Run Steps

### 1. Backend (FastAPI)

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pytest -v
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

API endpoints:
- `GET /api/scenarios`
- `GET /api/incidents/{id}`
- `POST /api/incidents/{id}/decision` (`{ "action": "...", "reason": "..." }`, stored in memory)

### 2. Frontend (React + Vite)

In a second terminal:

```powershell
cd frontend
npm.cmd install
npm.cmd run dev
```

Open `http://localhost:5173`. Vite proxies `/api/*` requests to `http://127.0.0.1:8000`.

## Limitations

- **Hand-set weights and costs:** Values in `data/rules.json` are illustrative hackathon parameters, not learned from historical incident outcomes.
- **Synthetic data only:** Scenarios are hand-crafted to demonstrate conflicting, normal, and delayed-alert cases.
- **Not tested on real logs:** Real SIEM/EDR telemetry has schema drift, duplicate events, and correlation noise not modeled in Round 1.
- **In-memory decisions:** Decisions reset when the backend restarts (no database in Round 1).
- **No automatic containment:** The app is decision-support only and never executes response actions.
