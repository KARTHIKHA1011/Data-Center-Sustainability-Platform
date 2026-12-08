# Roadmap

_Last updated: 2026-12-06._ This replaces the earlier "designed but not built"
roadmap. Forecasting, the what-if engine, the recommendation engine, the
Preferences page and ESG reporting from that roadmap are now implemented. The
original design notes are kept at the bottom of this file for reference.

## Where the project stands

**Built:** telemetry ingestion with validation and duplicate protection; rule
based flags (idle servers, stale, duplicate and over-provisioned storage);
CPU and power estimation models; 15 and 60 minute CPU and memory forecasts
(plus 6 and 24 hour window averages); a what-if engine with safety checks
(same server type and region, CPU and memory under 75%, network under 75% of
link capacity, predicted inlet temperature under 30 °C, plus forecast checks);
priority-weighted recommendations with approve, snooze and dismiss; role based
access; ESG and compliance reporting; a React dashboard.

**Known gaps:** all telemetry is simulated; no end-to-end evaluation; no
persistence baseline for the forecasts; forecasting algorithm is picked on the
same test set that is reported; the idle server's memory forecast is not
checked (only its CPU); the power model is weak (R² 0.42) yet drives every
savings estimate; no automated tests, CI or containers; `main.py` and
`recommendations.py` are each about 2,000 lines; safety limits, tariff, carbon
and water factors are hard-coded.

**Scope boundary:** recommendations only, a human always approves, and there
is no direct hardware control. See "Explicitly out of scope" at the end of this
file.

---

## Phase 1: Quick wins

### 1. Persistence baseline
- **Problem:** a forecast R² of 0.886 and MAE of about 6.5% means little on its
  own. The simplest possible forecast is "CPU in 15 minutes equals CPU now". If
  it scores close to the model, the model adds little.
- **Catch in the simulator:** the simulator draws each reading around a fixed
  per-server load level, with no drift or daily cycle. "CPU now" is then a
  noisy copy of that level, while the model's previous-hour mean recovers it. So
  the model probably beats persistence mainly by learning each server's usual
  level, not by predicting changes. This has not been measured yet.
- **Steps:**
  1. Take the same held-out test samples used for the forecast tables.
  2. Predict "same as the latest reading" for each.
  3. Also predict "the server's average over the last hour".
  4. Report MAE and R² for both next to Linear Regression, Random Forest and
     XGBoost.
- **Outcome:** a table row showing whether the forecasting is worth having.
  Beating both baselines is real evidence. If it does not, fix it before
  claiming anything.

### 2. Memory check on the idle server
- **Problem:** the paper says memory is forecast for the servers involved. In
  the code, the idle server's forecast check looks only at CPU. A server at 5%
  CPU but 70% memory would pass as safe to empty.
- **Steps:**
  1. In `recommendations.py`, forecast the idle server's memory as well as its
     CPU.
  2. Require both to stay under their idle limits.
  3. Use the forecast memory when working out how much lands on the target.
  4. Update the Fig. 4 and Fig. 5 text to match.
- **Outcome:** paper and code agree, and a real edge case is covered.

### 3. Fairer model selection
- **Problem:** the last 20% of the data picks the winning algorithm and also
  reports its score, which is slightly flattering.
- **Steps:**
  1. Keep the last 20% locked away.
  2. Inside the first 80%, build time-ordered windows (train on the first 50%,
     validate on the next 10%; then train on the first 60%, validate on the
     next 10%; and so on).
  3. Average each algorithm's error over those windows and apply the 5% rule
     to the averages.
  4. Retrain the winner on the full 80% and test once on the last 20%.
- **Outcome:** an honest test score. Tables and Fig. 9 numbers will shift
  slightly. Linear Regression will likely still win, but that is not
  guaranteed. Note that a retrain uses the current database, so sample counts
  and dates change too.

### 4. Keep the docs current
- **Problem:** this file used to say forecasting, what-if and recommendations
  were not built.
- **Steps:** mark each item done, partly done or not started. Review
  `ARCHITECTURE.md` and `DECISIONS.md` for the same kind of drift.
- **Outcome:** docs that match the code.

---

## Phase 2: Make it solid

### 5. Automated tests
- **Problem:** there are no tests. The safety checks decide whether a move is
  safe, and one wrong edit could break them silently.
- **Steps:** use pytest with FastAPI's test client and a throwaway database.
  Example tests:
  - a target at 74.9% CPU after the move passes, and one at 75.1% fails
  - 30.1 °C fails the thermal check
  - a target in another region is never offered
  - a server below its threshold for 6 hours is flagged, and the flag clears
    when load rises
  - the savings formulas return known numbers for known inputs
  - an operations engineer who tries to approve a recommendation gets a 403
- **Outcome:** a change shows its effect in seconds.

### 6. Docker
- **Problem:** running GreenOps means installing Python, Postgres and Node, then
  starting four simulators by hand.
- **Steps:**
  1. Write a Dockerfile each for the backend and the frontend.
  2. Write a `docker-compose.yml` that starts Postgres, backend, frontend and
     the simulators.
  3. Run the database migrations on startup.
  4. Keep passwords and the JWT secret in an environment file.
- **Outcome:** `docker compose up` runs the whole project, which helps demos
  and reviewers.

### 7. CI (GitHub Actions)
- **Problem:** tests only help if someone runs them.
- **Steps:** add a workflow that installs dependencies, runs the tests and
  builds the frontend on every push. Turn on branch protection so failing code
  cannot merge into `main`.
- **Outcome:** broken code cannot reach `main` unnoticed.

### 8. Split the big files
- **Problem:** `main.py` (about 2,000 lines) and `recommendations.py` (about
  1,950) mix many jobs, which makes them hard to read and review.
- **Steps:**
  1. Move code into separate router files: users and auth, telemetry, servers,
     forecasts, recommendations, analytics, reports and compliance.
  2. Split `recommendations.py` into candidate search, what-if, scoring and
     lifecycle.
  3. Change no behavior. Run the tests before and after.
- **Outcome:** code that is easier to understand, with proof that nothing
  broke. Do this after item 5.

### 9. Settings for fixed numbers
- **Problem:** the 75% and 30 °C limits, tariff, carbon factor, water factors,
  the 0.9 overhead factor, the 6 hour idle window and the 90 day stale rule are
  written into the code.
- **Steps:** keep them in one settings table (the project already has
  `site_settings`), with today's values as defaults. Add a settings page that
  only an infrastructure manager can edit.
- **Also fix:** `RecommendationDetail.jsx` tells users to "Adjust the tariff in
  Preferences", but no tariff setting appears to exist there. Either add it or
  change the text.
- **Outcome:** another site can use its own values without code changes, and
  item 14 becomes easy.

---

## Phase 3: Prove it works

### 10. Known-answer test
- **Problem:** nothing shows that idle and storage detection is accurate.
- **Steps:**
  1. Write a scenario file that decides in advance which servers are idle and
     which volumes are stale, duplicated or over-provisioned. Include tricky
     cases, such as a server that is only briefly quiet.
  2. Run it and compare GreenOps's flags with the planted truth.
  3. Compute precision (how many flags were right) and recall (how many real
     problems were found).
- **Outcome:** two numbers you can report. This closes the gap of having no
  end-to-end evaluation of detection.

### 11. Compare with simple alternatives
- **Problem:** a result means little without alternatives.
- **Steps:**
  1. Run a plain rule ("CPU below 20% for 6 hours, move to the least-loaded
     server") and a Beloglazov-style consolidation heuristic on the same
     simulated fleet and period.
  2. Compare energy saved, number of moves, and how often each plan pushes a
     target past 75% CPU or 30 °C.
- **Outcome:** a clear claim, such as "GreenOps saves a little less but never
  overloads a target". If the claim does not hold, you find that out too.

### 12. Estimated versus actual savings
- **Problem:** the what-if numbers rely on a power model with R² 0.42, and
  nothing checks them.
- **Steps:**
  1. Add an "apply move" function to the simulator that switches the source off
     and adds 0.9 times its load to the target.
  2. Run about 20 recommended moves and measure the real change in facility
     power.
  3. Compare with each estimate and report the average error.
- **Note:** the simulator uses its own power formula, so this tests the
  pipeline and the power model, not real hardware.
- **Outcome:** a real error figure for the savings.

### 13. Ranges instead of single numbers
- **Problem:** "saves 12 kWh" hides how uncertain it is.
- **Steps:**
  1. Take the model's errors on held-out data and use the 10th and 90th
     percentile errors as a range.
  2. Carry that range through the energy, cost and carbon formulas.
  3. Show "8 to 15 kWh" on the recommendation.
  4. Use the upper bound of the forecast in the safety check, and let wide
     ranges lower the rank.
- **Outcome:** operators can see how much to trust each recommendation.

### 14. Sensitivity analysis
- **Problem:** the limits, tariff and weights are assumptions.
- **Steps:** change one at a time (tariff ₹6, ₹8 and ₹10; limit 70, 75 and 80%;
  the 0.9 factor at 0.85 and 0.95; each weight up and down). Each time, record
  whether the top recommendation changes and whether any candidate flips
  between safe and unsafe.
- **Outcome:** a table showing which assumptions matter.

---

## Phase 4: Real data

### 15. Real telemetry
- **Problem:** everything runs on a simulator.
- **Steps:**
  1. Write small adapters that read real sources and send them to the existing
     endpoints: Prometheus for CPU, memory and network, power meters or IPMI
     for power, the building system for cooling, disk or array tools for
     storage.
  2. Work out the inputs that do not exist directly, such as workload
     intensity.
  3. Add per-monitor API keys.
- **Outcome:** the same pipeline running on real equipment. The ingestion layer
  is source-independent, but expect unit and scale mismatches.

### 16. Time-series database
- **Problem:** if all monitors run continuously, telemetry adds about a quarter
  of a million rows a day (13 servers, three streams every 15 seconds, plus
  storage), which is tens of millions a year. Plain tables handle that badly.
- **Steps:** use TimescaleDB (an add-on to Postgres, so most code stays).
  Turn telemetry tables into time-partitioned tables, add hourly summaries for
  analytics and ESG reports, and delete or shrink old raw readings.
- **Outcome:** faster queries and longer history for forecasting.

### 17. Retrain on real data
- **Problem:** models trained on simulated and Kaggle data will not carry over.
- **Steps:** retrain on real history with time-ordered splits. Hold out whole
  servers to check the model on servers it has never seen. Report errors per
  server and compare against persistence.
- **Outcome:** scores that show how the model will behave in production.

### 18. "Movable" flag
- **Problem:** telemetry cannot show whether a workload can move. A GPU job, a
  licensed application or a database may be fixed in place.
- **Steps:** add a movable yes/no field per server or workload, with an
  optional reason, set by an infrastructure manager. Make the what-if engine
  skip non-movable sources, and optionally skip targets marked "do not add
  load".
- **Outcome:** no impossible recommendations.

### 18b. Criticality, SLA and redundancy gating (carried over)
- Carried over from the original roadmap (see the historical section 5 below).
  Add declared fields per server (criticality tier, SLA tier, redundancy role)
  and apply them as a gate before a consolidation candidate is proposed, not as
  a weighted score. This also covers part of what the "movable" flag does.

### 19. Model monitoring
- **Problem:** real workloads change, and a good model slowly gets worse.
- **Steps:**
  1. Compare each forecast with what actually happened 15 minutes later. The
     forecasts table already stores forecasts, so the groundwork exists.
  2. Track the live error per model and per server.
  3. Alert when it rises well above the training error (for example 1.5 times).
  4. Retrain on a schedule, run the new model quietly alongside the current one
     for a week, and switch only if it wins. Keep old versions so you can roll
     back.
- **Outcome:** models that stay accurate, or at least tell you when they stop
  being accurate.

---

## Phase 5: Close the loop

### 20. Measure real savings
- **Problem:** a recommendation only matters if it saves energy.
- **Steps:** when an operator marks an action executed, compare power in
  matching windows before and after (same hours of the day, similar load).
  Store the measured saving in the decision record and show it beside the
  estimate on the Approved Actions page. Use the gap to correct future
  estimates.
- **Outcome:** measured savings you can report, and a system that learns from
  outcomes. Changes in load make this tricky, so use matched windows.

### 21. Alerts and multi-site
- **Problem:** operators should not have to watch a dashboard, and real
  organizations run several sites.
- **Steps:**
  1. Alerts: choose triggers (a new high-severity flag, a safety limit breach,
     a new recommendation) and send them by email, Slack or Teams. Avoid
     duplicates and let each user choose what they receive.
  2. Multi-site: add a site table, link every server to a site, give each site
     its own tariff, grid factor and limits, and restrict users to their sites.
- **Outcome:** a tool that is useful day to day and ready for larger
  deployments.

---

## Why this order

Phase 1 is cheap and removes things a reviewer could pick at. Phase 2 lets you
change code safely. Phase 3 produces the missing evidence. Phase 4 needs real
equipment. Phase 5 only makes sense once the system runs for real.

If only five things get done: items 1, 3, 5, 10 and 12.

---

## Data sources for the next version

All current telemetry is simulated. These are the data sources to bring in, in
this order. None has been downloaded or tested yet, so any improvement is
expected, not measured. Check each source's terms again before using it.

### D1. Alibaba 2018 machine usage (forecasting check)
- **What:** per-machine CPU, memory, network and disk readings from about 4,000
  machines over 8 days. Each row carries a `machine_id`, so one machine's rows
  are one server's history.
- **Link:** https://github.com/alibaba/clusterdata
- **Terms:** research or study use only; a short form is required to download.
- **Use:** pick a sample of machines, map `cpu_util_percent` and
  `mem_util_percent`, then run the persistence baseline and the forecasting
  models on them (see item 1).
- **Gaps:** no power or server type; network is normalized, not in Gbps; no
  workload intensity. The models must be retrained without the missing inputs.
- **Do not use** the small processed copy at zenodo.org/records/14564935 for
  this: it holds averages over the whole data center, not single machines.
- **Expected benefit:** shows whether the forecasting holds up on real servers.

### D2. Cloud data center logs (power model)
- **What:** workload, energy and temperature data from a cloud data center
  (about 797 MB), by Ilager, Toosi, Jha, Brandic and Buyya.
- **Link:** https://zenodo.org/records/10069402
- **Terms:** CC BY 4.0; cite the authors' UCC 2023 paper.
- **Use:** map its columns to ours, retrain the three algorithms in
  `train_model.py` and test on later data.
- **Expected benefit:** a better power model than the one trained on the Kaggle
  data (R² 0.42).

### D3. SPECpower results (realistic simulator)
- **What:** published power of real server models from idle to full load.
- **Link:** https://www.spec.org/power_ssj2008/results/
- **Terms:** SPEC fair use rules (https://www.spec.org/products/fairuse/); state
  the source and the date the data was retrieved.
- **Use:** pick one server model for each of the four server types and use its
  idle and peak power in `simulators/power_monitor.py`.
- **Expected benefit:** simulated power behaves more like real hardware.

### D4. Electricity Maps (carbon-aware scheduling)
- **What:** hourly grid carbon intensity, including India.
- **Link:** https://portal.electricitymaps.com/datasets (past data) and
  https://app.electricitymaps.com/auth/signup (API access)
- **To confirm:** that Southern India hourly data for 2021 to 2024 is
  available for download with a free account.
- **Terms:** free for academic research with attribution; use in a product needs
  a paid plan (https://www.electricitymaps.com/free). Forecasts and India
  history in free access are not confirmed. Keep the token in `.env`.
- **Use:** store hourly values, build a typical day, and suggest the cleanest
  start time for flexible jobs. GreenOps has no concept of a "job" yet, so that
  has to be added first.
- **Keep separate:** the fixed 0.710 kg CO2/kWh factor stays for ESG reporting.
  The two sources may count emissions differently, so do not mix them.
- **Expected benefit:** lower carbon for flexible work. It does not save energy.

### D5. Our own machines (live data)
- **What:** CPU, memory and network readings from a laptop or lab machine.
- **Use:** a small collector script that posts to `/telemetry/server` every 15
  seconds. Power would still have to be estimated.
- **Expected benefit:** real live data in the dashboard, useful for demos.

---

## Original design notes (historical)

The sections below are the original roadmap, kept for reference. Items 2, 3, 4
and 6 below have since been built. Item 5 (criticality and SLA gating) is still
open and is tracked as item 18b above. Item 1 (UI visual pass) should be
checked against the current pages.

---

## 1. UI visual pass for Storage, Analytics, Model Eval (smallest, do this first)

`Overview.jsx`, `Servers.jsx`, and `ServerDetail.jsx` were rebuilt to use
real visual components (`RingGauge`, `CapacityBar`, `Sparkline` from
`components.jsx`) instead of plain metric cards with caption text. The other
three pages still have the older "text + explanation" treatment:

- **`Storage.jsx`** — could use a stacked composition bar showing
  stale/duplicate/over-provisioned GB as proportions of total storage,
  instead of a flat list of flag rows.
- **`Analytics.jsx`** — currently uses plain `recharts` line charts; could
  get gradient-filled area charts (see the `cpuFill` gradient already defined
  in `ServerDetail.jsx` as a pattern to reuse) for visual consistency with
  the rest of the dashboard.
- **`ModelEval.jsx`** — the MAE/RMSE/R² comparison is currently a plain
  table; could get a horizontal bar chart comparing the three algorithms
  visually (see the bar chart built for the presentation deck's Model
  Comparison slide as a reference for the visual shape, though that was
  pptxgenjs, not React).

**Before starting:** read `DECISIONS.md` → "The UI was rebuilt..." section
for the four real bugs that visual rework surfaced last time, so they don't
recur. Screenshot the result with a headless browser before calling it done.

---

## 2. Workload forecasting

**What it needs to answer:** given recent history, what will this server's
CPU/demand likely be in the next 15–60 minutes? Not "what will happen" in
general — just "does the near-term trend look safe to act on."

**Two levels, build the simple one first:**

**Level 1 — trend extrapolation (no ML):**
```
rate_of_change = (latest_reading - reading_n_intervals_ago) / n_intervals
forecast = latest_reading + (rate_of_change × intervals_ahead)
```

**Level 2 — regression using lagged features (same technique as the existing
CPU model, different inputs):**
```
Inputs:  cpu_5min_ago, cpu_10min_ago, cpu_15min_ago, cpu_20min_ago,
         time_of_day, avg_cpu_last_hour
Output:  cpu_15min_from_now
```
Train/evaluate the same way as `train_model.py` — historical sequences,
train/test split, MAE/RMSE/R².

**Honest limitation to preserve in any implementation:** this can only
project continuation of existing patterns (daily cycles, gradual trends). It
cannot predict a one-off event (sudden traffic surge, another server failing
over). This is why a risk engine (below) and human approval must remain even
after a good forecast — never let forecasting alone authorize an action.

---

## 3. What-if simulation engine

**Job:** for each `idle_server` flag, find a safe consolidation target and
estimate the consequence of moving the workload there — without actually
moving anything.

**Algorithm (designed, not built):**
```
1. Candidates = every server NOT currently flagged idle
2. For each candidate, check ALL of:
     post_move_cpu     = target.cpu + source.cpu × overhead_factor   (0.85–0.95)
     post_move_memory   = target.memory + source.memory × overhead_factor
     post_move_network    = target.network + source.network × overhead_factor
   All three must stay under a safety limit (e.g. 75%) — checked against
   BOTH current state and the forecast from item 2 above.
3. Also require: target.server_type == source.server_type (or a defined
   compatibility table), and same datacenter_region (unless the workload is
   explicitly tagged latency-tolerant — not currently modeled).
4. Feed the hypothetical post-move state into the ALREADY-TRAINED power
   model (`power_model.joblib`) to estimate power draw after the move.
5. If multiple targets pass, pick the one with the MOST headroom left over
   afterward — not just the first one that fits.
```

**Honest limitation to preserve:** this assumes the workload is movable at
all. A real system needs a separate "is this workload relocatable" flag from
the ops team — telemetry alone cannot know this. Do not build silent
assumptions that everything is movable.

---

## 4. Sustainability impact + recommendation engine

**Once a what-if candidate exists, compute for it:**
```
Energy saved  = (power_before − power_after) × time_window
Cost saved    = Energy saved × tariff
Carbon avoided = Energy saved × carbon_intensity_factor
Water saved    = Energy saved × WUE_factor[cooling_type]
```

**Then rank candidates:**
```
score = (energy_weight   × energy_saved)
      + (cost_weight     × cost_saved)
      + (carbon_weight   × carbon_avoided)
      + (water_weight    × water_saved)
      − (risk_weight     × risk_score)
```
Weights should be organization-configurable (a future Preferences page), not
hardcoded.

**Important design requirement, explicitly discussed:** energy and water
savings can trade off against each other (a more electricity-efficient
cooling method sometimes uses more water, and vice versa). **Show both
numbers side by side on every recommendation card — do not collapse them
into a single opaque score without also surfacing the raw trade-off.** This
was a specific, deliberate ask — don't lose it in implementation.

**Output shape (designed):**
```
1. Consolidate S4 → S2                    Score: 84
   → Energy saved: 12 kWh | Cost saved: ₹96 | Carbon avoided: 5.2 kg CO2e
   → Water: -0.3 L (uses slightly more, evaporative cooling on S2)
   → Risk: Low
   → Reason: S4 idle 6+ hours, S2 has headroom, forecast shows no near-term spike
```

---

## 5. Criticality / SLA / redundancy gating

**Problem this solves:** a server at 15% CPU could be running a critical
database, backup service, or SLA-bound workload. Telemetry alone cannot
know this — see `DECISIONS.md` for the full reasoning.

**Design:** add a declared (not measured) field per server:
```json
{
  "criticality_tier": "low" | "medium" | "high",
  "sla_tier": "...",
  "redundancy_role": "primary" | "secondary" | "none"
}
```
This should be a **gate before** a consolidation candidate is even proposed
in the what-if engine — not a weighted factor blended into the recommendation
score:
```
IF avg_cpu < threshold
   AND criticality_tier != "high"
   AND redundancy_role != "primary"
   → propose as consolidation candidate
ELSE
   → flag as "idle, but protected — requires manual review"
```
In a real deployment this would come from a CMDB, SLA record, or
orchestration platform tag (Kubernetes labels, VMware tags) — likely data
that already exists elsewhere in the organization for other purposes
(billing, compliance), not something to invent from scratch.

---

## 6. ESG reporting + Preferences page

Lowest priority — depends on everything above existing first.

- **Preferences page:** UI for setting the energy/cost/carbon/water/risk
  weights used in the recommendation engine's scoring formula.
- **ESG report:** aggregated period summary (energy/cost/carbon/water
  totals + accepted recommendations log), exportable — a different artifact
  from the live operational dashboard, meant for compliance/disclosure use.

---

## Explicitly out of scope (do not build)

Carried over from the original problem statement's scope boundary — do not
implement any of these regardless of how reasonable they seem in isolation:

- Automatic server shutdown or workload migration — recommendations only,
  human always approves
- Direct hardware control of any kind
- Full enterprise-wide cloud integration
