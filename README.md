# GreenOps — Intelligent Data Center Resource Optimization & Sustainability Management

Submission for **IPS12: Intelligent Data Center Resource Optimization and
Sustainability Management Platform**.

Data centers can see *what's happening* (CPU%, PUE) but nothing tells them
*what to do about it*. GreenOps is a resource intelligence and
sustainability decision-support layer that sits **above** existing
monitoring tools (it doesn't replace them). It observes four telemetry
domains, detects waste with explainable rules, forecasts near-term demand,
simulates and ranks consolidation/storage recommendations, and estimates
their energy/cost/carbon/water impact — with a human always approving
before anything happens.

**Not an autoscaler.** GreenOps never controls infrastructure
automatically, and never will — every recommendation is reviewed and
accepted/snoozed/dismissed by an operator.

**Mental model:** `OBSERVE → ANALYZE → PREDICT → EVALUATE → RECOMMEND`

---

## Status

The current version is built and runs end to end on simulated telemetry:

- Rule-based waste detection (idle servers, stale/duplicate/over-provisioned storage)
- Per-server-type, dataset-derived idle thresholds
- CPU and power estimation models trained on a public Kaggle dataset
- CPU and memory forecasts 15 and 60 minutes ahead, with 6 and 24 hour
  window averages
- What-if simulation for consolidation: ranks candidates of the same server
  type **and region**, and checks CPU, memory, network throughput and predicted
  inlet temperature, plus the 15-minute forecast of the target (CPU, memory)
  and of the source (CPU)
- Weighted, configurable recommendation ranking
- Operator decisions (approve / snooze / dismiss), recorded with who decided
  and their role
- Manual "approved actions" attestation (mark a decision as actually executed)
- ESG decision-log report with CSV and PDF export
- Compliance-readiness panel: indicative alignment with the EU Delegated
  Regulation (EU) 2024/1364 data-centre indicators and SEBI BRSR Core,
  never described as "compliant" or "certified"
- Login (JWT) with three roles: infrastructure manager, sustainability
  manager, operations engineer

**This is a prototype.** Run it on your own machine or a trusted network; it is
not hardened for exposure to untrusted users.

**Known limitations:**

- All live telemetry is simulated, so savings are estimates and have not been
  measured on real equipment.
- No end-to-end evaluation of detection accuracy or savings yet, and no
  automated tests.
- The power model is weak (R² 0.42) and feeds the savings estimate.
- Model algorithms are chosen on the same held-out data that is reported, so
  the scores may be slightly optimistic.
- Nothing gates a recommendation on business criticality or SLA: telemetry
  shows how hard a server is working, not why it matters.
- Storage and electrical capacity of the target are not checked.
- Nothing is ever executed automatically.

What comes next: [Phase 2 plan](project/docs/PHASE2.md) and
[roadmap](project/docs/ROADMAP.md).

---

## Architecture

```
4 simulators (server / power / cooling / storage), each posting JSON every 15-30s
        |  HTTP POST
   FastAPI (Pydantic validation)
        |
   SQLAlchemy -> PostgreSQL
        |
  +-----------+--------------+---------------+
  |           |              |               |
Rule engine  Forecasting   ML validation   Compliance /
(no ML)      (lagged CPU/  models (CPU +   ESG layer
             memory model) power estimate)
  |           |              |               |
  +-----------+--------------+---------------+
                     |
        Recommendation engine (rank, what-if
        simulation, safety gates)
                     |
          React dashboard (role-aware)
```

**Where the training data comes from.** Live telemetry is 100% simulated (no
real data-center access was available). The two estimation models are trained
on a static, public, 10,000-row Kaggle dataset (`green_ai_datacenter.csv`).
The forecasting models are trained on the telemetry stored in the database,
which comes from the simulators.

---

## How to run it

You need Python 3.10+, Node.js and PostgreSQL. Commands below are for Windows
PowerShell.

### 1. Backend setup

```powershell
cd project/backend
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

Edit `.env`: set `DATABASE_URL` to your PostgreSQL database and
`JWT_SECRET_KEY` to a long random string.

### 2. Database and models (one time)

Run the migrations **before** starting the app or seeding users. Alembic does
not read `.env`, so set the database URL in the shell first:

```powershell
$env:DATABASE_URL = "postgresql://username:password@localhost:5432/greenops"
alembic upgrade head
python -m app.compute_thresholds
python -m app.train_model
```

Create the three demo accounts (`infra@`, `sustainability@` and
`operations@greenops.local`), choosing your own passwords:

```powershell
$env:INFRA_PASSWORD = "choose-one"
$env:SUSTAINABILITY_PASSWORD = "choose-one"
$env:OPERATIONS_PASSWORD = "choose-one"
python seed_users.py
```

### 3. Run

API at http://localhost:8000:

```powershell
uvicorn app.main:app --reload --env-file .env
```

Simulators, each in its own terminal from `project/simulators` (all four are
needed for live data):

```powershell
python server_monitor.py
python power_monitor.py
python cooling_monitor.py
python storage_monitor.py
```

Frontend at http://localhost:5173, from `project/frontend`:

```powershell
npm install
npm run dev
```

### 4. Retraining the forecasts (optional)

Trained forecast models are included. To retrain them on your own collected
telemetry (set `DATABASE_URL` in the shell first, as above):

```powershell
python -m app.train_workload_forecast
```

### Schema changes

Schema changes go through Alembic, not manual `ALTER TABLE`:

```powershell
alembic revision --autogenerate -m "describe the change"
alembic upgrade head
```

---

## The four telemetry domains

| Domain | Simulator | Fields posted | Feeds into |
|---|---|---|---|
| Server | `server_monitor.py` | CPU, memory, network throughput, workload intensity | Idle-server flag, ML model inputs, forecasting |
| Power | `power_monitor.py` | IT power, facility power | PUE = facility ÷ IT; feeds energy → cost → carbon → water |
| Cooling | `cooling_monitor.py` | inlet temperature, cooling efficiency, cooling type | WUE factor lookup, thermal safety gate |
| Storage | `storage_monitor.py` | total/used/duplicate storage, last-accessed age | stale / duplicate / over-provisioned flags |

Detection is deliberately **rule-based, not ML** — explainable, no training
data required on day one:

| Flag | Rule |
|---|---|
| `idle_server` | avg CPU over last 6h below that server type's dataset-derived threshold |
| `stale_data` | not accessed in over 90 days |
| `duplicate_data` | duplicate data exceeds 20% of total storage |
| `overprovisioned` | used storage below 30% of total capacity |

Per-type idle thresholds (`threshold = mean_cpu − 1.5×std_cpu`, clamped to
`[5, 35]`), computed once from the Kaggle dataset:

| Type | Threshold | Severity weight |
|---|---|---|
| GPU | 16.9% | 1.66x |
| Compute | 17.3% | 1.22x |
| Storage | 16.8% | 1.06x |
| Edge | 18.9% | 1.0x (baseline) |

---

## Sustainability metrics — trust levels

| Metric | Basis | Trust level |
|---|---|---|
| PUE | `facility_power ÷ it_power` | Real ratio of two simulated numbers — the one figure here that's genuinely "physical" |
| Energy (kWh) | True timestamp-based integration of power readings | Correct given simulated input |
| Cost | Energy × an illustrative ₹8/kWh tariff | Estimate |
| Carbon | Energy × a sourced emission factor (default: CEA India FY2024-25 grid average, editable) | Estimate, but sourced, not arbitrary |
| Water (total + WUE rate) | Energy × per-cooling-type WUE factor, weighted per server | Estimate, built on published factors, not a meter |

In production, cost/carbon/water would be replaced by a real tariff, a live
grid carbon-intensity API, and an actual facility water meter.

---

## The models

**Estimation** (trained on the Kaggle "Green AI Data Center Telemetry"
dataset, 80/20 random split):

| | CPU model | Power model |
|---|---|---|
| Target | CPU utilization | Power draw (rescaled to live IT-power range) |
| Role | Offline validation: how well the features explain CPU behavior | Basis for the what-if engine's energy estimate |
| MAE | 4.509 % | 0.213 kW (rescaled) |
| R² | 0.845 | 0.422 |

The datacenter region column is missing for 39.9% of rows and is not used as a
model input.

**Forecasting** (trained on stored simulator telemetry, chronological 80/20
split):

| Forecast | MAE | R² |
|---|---|---|
| CPU, 15 minutes | 6.440 | 0.886 |
| Memory, 15 minutes | 6.585 | 0.851 |
| CPU, 60 minutes | 6.514 | 0.886 |
| Memory, 60 minutes | 6.560 | 0.851 |

Selection rule: Linear Regression is kept unless Random Forest or XGBoost
lowers MAE by more than 5%. Linear Regression was selected for all six. Expect
live prediction error to be higher than the offline figures for the estimation
models: the simulators use their own simplified formulas, so live data differs
from the training data.

---

## Frontend

React + Vite + `react-router-dom` + `recharts`. Pages: Overview, Servers,
Server Detail, Storage, Analytics, Model Evaluation, Recommendations (list)
+ Recommendation Detail, Approved Actions, Preferences, Reports (ESG +
compliance readiness), User Management, Login.

- Verdict pills + plain-English relationship text instead of gauges/rings/
  progress bars.
- Role-aware navigation (infrastructure manager, sustainability manager,
  operations engineer), with operator decisions and user administration
  role-checked on the server.

---

## Project structure

```
README.md                    # this file
project/
  backend/
    .env.example              # copy to .env (never commit .env)
    seed_users.py             # creates the three demo accounts
    alembic/                  # schema migrations
    app/
      main.py                 # FastAPI app, all endpoints
      models.py                 # SQLAlchemy tables
      schemas.py                  # Pydantic validation
      database.py                   # Postgres connection, swappable via DATABASE_URL
      rules_engine.py                 # Idle/storage rules, PUE/WUE/energy math, per-type thresholds
      compliance.py                     # Compliance-readiness layer (EU 2024/1364, BRSR Core)
      recommendations.py                  # Flag -> recommendation mapping, what-if simulation, ranking
      forecasting.py                        # Near-term CPU/memory forecasting
      auth.py                                 # JWT auth, role guards
      train_workload_forecast.py                # Trains forecast models from stored telemetry
      compute_thresholds.py                       # Derives per-type idle thresholds from the dataset
      train_model.py                                # Trains CPU + power estimation models
      data/                                           # Kaggle dataset + derived thresholds
      ml_artifacts/                                     # Generated models + metrics
    requirements.txt
  simulators/
    server_monitor.py    power_monitor.py    cooling_monitor.py    storage_monitor.py
  frontend/
    src/
      api.js    App.jsx    Layout.jsx    AuthContext.jsx    index.css
      pages/
        Overview.jsx    Servers.jsx    ServerDetail.jsx    Storage.jsx
        Analytics.jsx    ModelEval.jsx    Login.jsx    UserManagement.jsx
        Recommendations.jsx    RecommendationDetail.jsx    ApprovedActions.jsx
        Preferences.jsx    Reports.jsx    ComplianceReadiness.jsx
  frontend-static-legacy/     # old single-file HTML dashboard, reference only
  docs/
    PHASE2.md  ROADMAP.md  ARCHITECTURE.md  DECISIONS.md  PROJECT_FLOW.md
    diagrams/       # activity diagrams, DFD, ER diagram
    experiments/    # region-imputation experiment results
    paper_figures/  # figures used in the paper
```

---

## Non-negotiable design decisions

1. Data provenance stays honest: live telemetry is simulated, estimation
   models train on a public dataset and forecasting models on stored
   simulator telemetry. Never blurred in copy.
2. Per-server-type idle thresholds, never one flat global number.
3. The CPU model excludes its own target from its inputs; the power model
   includes CPU. That asymmetry is intentional.
4. Model selection favors simplicity — a more complex model needs a
   meaningful accuracy edge to be chosen.
5. Water, cost, and carbon are estimates from published or placeholder
   constants — never presented as measured.
6. PUE is the only metric trustworthy as a "real" ratio.
7. No gauges, rings, or progress bars in the UI.
8. Every recommendation is reviewed by a human. Nothing executes
   automatically.
