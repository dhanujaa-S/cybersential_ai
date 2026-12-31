# pytest cache directory #

This directory contains data from the pytest's cache plugin,
which provides the `--lf` and `--ff` options, as well as the `cache` fixture.

**Do not** commit this to version control.

See [the docs](https://docs.pytest.org/en/stable/how-to/cache.html) for more information.
CyberSentinel AI (Round 1 Prototype)

A decision-support web app that helps security analysts handle cyber alerts that are conflicting, incomplete or delayed. Built for GSX BuildX '27.

Note: All alerts, weights, costs and scenarios in this repository are synthetic. Nothing is blocked automatically. The analyst always makes the final decision.

The Problem

Firewalls, intrusion detection systems (IDS), login monitors and endpoint tools often disagree. For example, one incident may show impossible travel and a large outbound transfer, while the endpoint scan is clean. Alerts can also arrive late or lack key context.

What CyberSentinel AI Does
Feature	What you get
One incident view	Alerts from different tools in one place
Three explanations	Attack, legitimate activity or misconfiguration
Evidence split	Supporting, contradicting and missing evidence for each explanation
Delay flag	Marks alerts that arrived more than 10 minutes late
Action comparison	Ranks response actions by expected cost and suggests the lowest
Analyst decision	Records the chosen action and reason
How It Works
data/rules.json weights, costs, reliability
Evidence Engine backend/app/engine.py
data/scenarios/*.json synthetic alerts
FastAPI Backend backend/app/main.py
In-memory decisions
React Dashboard frontend/
Security Analyst final decision
Scoring

Scoring is rule-based and deterministic: the same input always gives the same result. No LLM changes any score. All settings are in data/rules.json.

Step 1: Score each explanation

$$\text{score}(h) = \sum_i \text{weight}(signal_i, h) \times \text{reliability}(source_i)$$

Step 2: Convert scores to relative support (not true probabilities)

$$\text{support}(h) = \text{softmax}\left(\frac{\text{score}(h)}{2}\right)$$

Step 3: Sort the evidence

Weight	Meaning
Positive	Supporting
Negative	Contradicting
Zero	Neutral

Step 4: Compare actions (cost 0 to 10, lower is better)

$$\text{expected cost}(a) = \sum_h \text{support}(h) \times \text{cost}(a, h)$$

The action with the lowest expected cost is marked Suggested.

Tech Stack
Frontend: React, Vite, TypeScript, Tailwind CSS
Backend: Python, FastAPI, Pydantic
Testing: pytest
Data: JSON files; decisions kept in memory
Project Structure
text
backend/
  app/                 Models, evidence engine, FastAPI app
  tests/               Unit and API tests
  requirements.txt
frontend/              One-page dashboard
data/
  rules.json           Weights, reliability, thresholds, costs
  scenarios/
    account_takeover.json
    travelling_employee.json
    bad_firewall_rule.json
.env.example
README.md
How to Run in VS Code
Prerequisites
Visual Studio Code
Python 3 (on Windows, tick Add Python to PATH during install)
Node.js (current LTS version)
Git
Optional: the Python extension for VS Code
1. Open the project
bash
git clone <your-repository-url>

In VS Code, choose File > Open Folder and select the cloned folder (the one containing backend, frontend and data).

2. Start the backend (Terminal 1)

Open a terminal with Terminal > New Terminal.

Windows (PowerShell):

powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload

macOS / Linux:

bash
cd backend
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload

Keep this terminal running.

3. Start the frontend (Terminal 2)

Click the + icon in the terminal panel to open a second terminal.

Windows (PowerShell):

powershell
cd frontend
npm.cmd install
npm.cmd run dev

macOS / Linux:

bash
cd frontend
npm install
npm run dev
4. Open the app

Go to http://localhost:5173 in your browser. The frontend forwards /api requests to the backend on port 8000.

To stop either server, click its terminal and press Ctrl + C.

Run the tests

From the backend folder:

powershell
.\.venv\Scripts\python.exe -m pytest -v

On macOS / Linux, use .venv/bin/python -m pytest -v.

Troubleshooting
Problem	Fix
python or npm is not recognised	Install it, then restart VS Code
Dashboard shows no data	Check that the backend terminal is still running
No module named app	Run the backend command from inside backend
Port 8000 is already in use	Stop the other program using that port
API Endpoints
Method	Endpoint	Purpose
GET	/api/scenarios	List scenarios
GET	/api/incidents/{id}	Get one incident
POST	/api/incidents/{id}/decision	Save a decision: { "action": "...", "reason": "..." }
Limitations
Weights and costs are set by hand, not learned from past incidents.
Scenarios are synthetic and the app is not tested on real logs. Real security data has format changes, duplicates and noise that are not modelled.
Decisions are lost when the backend restarts (no database yet).
The app advises only and never carries out a response action.
