# GreenOps Phase 2

_Written: 2026-12-08._ "Phase 2" here means the next version of GreenOps as a
whole. It is not the same as "Phase 2: Make it solid" in [ROADMAP.md](ROADMAP.md),
which has more detail on several items below.

**Status: none of the features in this file is built yet.** Effort figures are
rough guesses for one person.

**Scope boundary (unchanged):** GreenOps recommends, a person approves, and
GreenOps does not control hardware or move workloads itself.

---

## 1. Core features, in build order

### 1.1 Security hardening (1 to 2 weeks)
1. Require authentication and role checks consistently across the API.
2. Give monitors their own API keys.
3. Restrict allowed origins to the frontend.
4. Limit failed logins, lock accounts and add rate limiting.
5. Add a "block user" action (the `is_active` field already exists).
6. Use HTTPS and encrypted disk storage in deployment.
7. Update the report downloads to work with authentication.

**Done when:** a request without valid credentials gets no data and changes nothing.

### 1.2 Automated tests (about 1 week to start)
1. pytest with a separate test database.
2. Cover login and roles, safety limits, the same-region rule, savings formulas
   and idle flags.
3. Run them in GitHub Actions on every push.

**Done when:** breaking a safety limit on purpose makes a test fail.

### 1.3 Criticality and movability flags (3 to 5 days)
1. Per server: movable (yes/no), criticality (low/medium/high), role
   (primary/secondary/none) and a reason.
2. Editable by the infrastructure manager only.
3. Check them before searching for targets. A protected server shows as
   "idle, but protected: review manually".

**Done when:** a protected server never receives a consolidation recommendation.

### 1.4 Editable limits and tariff (3 to 5 days)
1. Move the safety limits, tariff, carbon factor and water factors into
   `site_settings`, with today's values as defaults.
2. Add a settings page for the infrastructure manager.
3. Restrict allowed ranges, record who changed what, and leave past decision
   records unchanged.

### 1.5 Docker (1 to 2 days)
Dockerfiles for backend and frontend, a compose file with database and
simulators, migrations at startup, secrets in `.env`.

**Done when:** `docker compose up` works on a clean machine.

### 1.6 Audit and security logs (3 to 5 days)
Events table (who, what, when, from where, result) for logins, failures,
blocks, role and settings changes. Read-only page with filters and CSV export.
No passwords or tokens in logs, and no edit or delete route.

### 1.7 Time-series database (3 to 5 days)
Back up first. Add TimescaleDB to PostgreSQL, partition the telemetry tables by
time (primary keys must include the timestamp), add hourly summaries,
compression and retention. Time the analytics queries before and after.

### 1.8 Savings verification (about 1 week)
Add "apply move" to the simulator, record power before and after, store the
measured saving beside the estimate and show both on Approved Actions. In
simulation this checks the pipeline only. Real savings need real servers with
power meters.

### 1.9 Stronger power model (about 1 week, plus data)
Fit idle and peak power per server, or retrain on real data (see D3). Compare
with the current model on later data it has not seen, and switch only if it is
clearly better. A different algorithm alone is unlikely to help much.

### 1.10 Fleet-wide optimization (1 to 2 weeks)
Plan all consolidations together (for example with OR-Tools), with the safety
checks as hard constraints, so two moves cannot claim the same spare capacity.
Compare against the current one-at-a-time method.

### 1.11 Alerts and notifications (3 to 5 days)
Triggers: new flag, safety breach, new recommendation, monitor gone silent.
Email or Slack, per-user preferences, no repeats.

### 1.12 Multiple-user testing (2 to 3 days)
Load test with Locust or k6. Test two managers acting on the same
recommendation at the same time.

---

## 2. Further features

| Feature | Why |
|---|---|
| Carbon-aware scheduling | Run flexible jobs when the grid is cleaner. Needs hourly carbon data (D5) and a new "job" concept (power, duration, deadline). Saves carbon, not energy. |
| Backup and restore | The decision history must not be lost. |
| Monitor health check | Warn when readings stop, so decisions are not made on old data. |
| Model monitoring | Track live forecast error and detect drift. |
| Single sign-on and two-factor login | Expected by larger organizations. |
| Ticketing integration | Approved actions become tickets in the team's own system. |

### Ideas for later
- Anomaly detection (power spikes, failing fans, stuck sensors).
- Ranges on forecasts and savings instead of single numbers.
- Explainable ranking: show each term's contribution to a score.
- Rightsizing, power capping and sleep-state recommendations.
- Cooling setpoint advice and hot-spot flags.
- Capacity planning ("when do we run out of power or cooling?").
- Reports aligned with the GHG Protocol, BRSR and CSRD.
- Embodied carbon and hardware refresh advice.
- Multi-site support.
- An assistant that explains flags and recommendations from the data.

---

## 3. Data sources

None has been downloaded or tested yet. Check terms again before use.

### Use first

| ID | Source | Use | Terms |
|---|---|---|---|
| D1 | [Processed cluster traces](https://zenodo.org/records/14564935), about 1.1 MB | Check forecasting on real server data | Listed CC BY 4.0; treat the Alibaba part as research or study only |
| D2 | [SPECpower results](https://www.spec.org/power_ssj2008/results/) | Realistic idle and peak power in the simulator | [SPEC fair use](https://www.spec.org/products/fairuse/): state source and retrieval date |
| D3 | [Cloud data center logs](https://zenodo.org/records/10069402), about 797 MB | Retrain the power model | CC BY 4.0, cite the authors' paper |
| D4 | Our own machines | Live CPU and memory readings for demos (power still estimated) | Our own data |
| D5 | [Electricity Maps](https://www.electricitymaps.com/free) | Hourly carbon intensity for scheduling | Free for academic research with attribution; product use is paid. India history and forecasts in free access not confirmed |

Keep the 0.710 kg CO2/kWh factor for ESG reporting. Electricity Maps may count
emissions differently, so do not mix the two.

### Other candidates

| Source | Possible use | Terms or note |
|---|---|---|
| [M100 ExaData](https://zenodo.org/record/7588815) | Power model with fan and temperature inputs | CC BY 4.0; large |
| [Azure traces](https://github.com/Azure/AzurePublicDataset) | CPU forecasting | CC BY 4.0; CPU only |
| [Alibaba 2018](https://github.com/alibaba/clusterdata) | Forecasting and idle detection | Research or study only |
| [Google traces](https://github.com/google/cluster-data) | Power for machine groups | CC BY 4.0; BigQuery only |
| [OCP server power](https://zenodo.org/records/11372221) | Effect of load and fans on power | CC BY 4.0 |
| [Replayed Azure VMs with power](https://zenodo.org/records/14775781) | Second power-model check | CC BY 4.0 |
| [Cloud-native energy study](https://zenodo.org/records/14935965) | Small cluster power test | CC BY 4.0 |
| [US water dataset paper](https://arxiv.org/abs/2405.17469) | Weather effect on water use | Dataset license not confirmed; US only |
| [Open-Meteo](https://open-meteo.com/) | Live weather for cooling and water estimates | Check terms for the intended use |
| [GB Carbon Intensity](https://carbonintensity.org.uk/) | Test a scheduler with real forecasts | Great Britain only |
| Server Machine Dataset | Test anomaly detection | License not checked |

---

## 4. Still left to do on the current version

### Code
- [ ] Check the idle server's forecast **memory** as well as CPU before
      recommending consolidation.
- [ ] Choose algorithms without using the test set. Both the estimation models
      (`train_model.py`) and the forecasting models
      (`train_workload_forecast.py`) currently do. Use cross-validation inside
      the training data.
- [ ] Add a persistence baseline for the forecasts.
- [ ] Savings estimate: "before" uses measured power but "after" uses the power
      model's prediction, so model error goes straight into the saving. Consider
      measured target power plus the model's predicted **change**.
- [ ] `RecommendationDetail.jsx` says the tariff can be adjusted in
      Preferences, but there is no tariff setting there.

### Evaluation
- [ ] Known-answer simulation to measure idle and storage detection
      (precision and recall).
- [ ] Compare with a simple threshold rule and a consolidation heuristic.
- [ ] Estimated versus simulated actual savings.
- [ ] Sensitivity analysis on limits, tariff and weights.

### Repository and docs
- [ ] Review `ARCHITECTURE.md` and `DECISIONS.md` against the code.
- [ ] A leftover Git folder exists at `project/backend/.git`. Check it before
      removing it.

### Paper and conference
- [ ] ICEAMST presentation (confirm date and format).
- [ ] For any extended paper: add a contribution statement, number the
      equations, add a literature comparison table and report the evaluation
      above.
