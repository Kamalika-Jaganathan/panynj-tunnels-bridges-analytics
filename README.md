# Port Authority of NY & NJ — Tunnels & Bridges Traffic, Toll Violation & Congestion Pricing Analytics (2013–2030)

![Census](https://img.shields.io/badge/Census-1.454B%20Crossings-0F294A?style=flat-square)
![Reconciliation](https://img.shields.io/badge/Data%20Reconciliation-0%20Discrepancy-0D9488?style=flat-square)
![Forecast%20Accuracy](https://img.shields.io/badge/2025%20External%20Validation-%2B0.1%25%20vs%20Published-2563EB?style=flat-square)
![Stack](https://img.shields.io/badge/Stack-Power%20BI%20%7C%20Python%20%7C%20H2O%20AutoML%20%7C%20scikit--learn-1B365D?style=flat-square)

**Course:** BANL-6900-01 Analytics Capstone · University of New Haven (Tagliatela College of Engineering, Fall 2026)  
**Corporate Sponsor:** Port Authority of New York & New Jersey (PANYNJ) — Armando Guzman, Program Manager  
**Faculty Advisor:** Dr. Pindaro Demertzoglou  
**Team (Group 5):** **Kamalika Chinnathambi Jaganathan**, Emine Akgul, Vedapriya Nakka, Nista Sunuwar, Reshma Shaik

---

## Executive Summary

This end-to-end transportation analytics capstone examines the **complete 12.5-year eastbound census of 1,454,450,250 vehicle crossings and 81,105,494 toll violations** (January 2013 – May 2025, reconciled to raw lane records with zero discrepancy) across all six Port Authority crossings: **George Washington Bridge (GWB), Lincoln Tunnel (LT), Holland Tunnel (HT), Goethals Bridge (GB), Outerbridge Crossing (OBX), and Bayonne Bridge (BB)**.

Combining census-scale data engineering (`pandas`, `NumPy`), statistical variance decomposition, ±5-week event studies, a **2024 placebo-controlled congestion pricing evaluation**, and **ex-ante Gradient Boosting forecasting (`H2O AutoML` rebuilt in `scikit-learn`)**, the project delivers an offline, self-contained **7-page Executive Power BI Dashboard** and an implementation roadmap grounded in real Port Authority constraints.

### Headline KPIs at a Glance

| Metric | Verified Result | Operational Context |
|:---|:---|:---|
| **Total Census Volume** | **1,454,450,250** eastbound vehicles | 100% population across 27,157 facility-days & 894 facility-months (Jan 2013 – May 2025) |
| **Cumulative Toll Violations** | **81,105,494** (`5.58%` rate) | Peaked at `13.02%` (2020), settled at `3.51%` (2024); **GWB holds `51.9%`** (`42.1M`) |
| **Dominant Traffic Driver** | **`98.2%`** Crossing Identity | Capacity & corridor set the baseline (`GWB 50.2M` vs. `Bayonne 4.2M` in 2024) |
| **2025 Congestion Pricing Shift** | **`-6.6%` LT / `-5.1%` HT / `-1.4%` Network** | Lincoln shows clearest signal (`-3.7%` gap vs. `+1.3%` 2024 placebo); no network-wide drop |
| **2026–2030 Forecast Baseline** | **`121.6M` vehicles/year** (Flat) | H2O (`121.6M`), Python (`121.3M`), & Seasonal-Level (`122.0M`) agree within `0.6%` |
| **Real-World 2025 Validation** | **`+0.1%` vs. Published PANYNJ Actuals** | Model forecast `121.61M` vs. published preliminary 2025 volume `121.49M` |

---

## Key Analytical Findings (Q1 – Q6)

| Project Question | Method Used | Verified Findings & Management Takeaway |
|:---|:---|:---|
| **Q1. Top 5 Factors Affecting Usage** | Shapley / variance decomposition + unseen 2024–May 2025 GBM holdout | **Crossing identity (`98.2%`)** dominates total variation. Within a crossing: **Year (`56.2%`)** — a proxy label for pandemic, toll hikes, cashless conversions, construction & hybrid work (not a causal driver) — followed by **Month (`15.5%`)**, **Weather (`14.0%`)**, and **Day of Week (`13.6%`)**. Excluding 2020–2021 makes Month the largest within-crossing factor (`~32%`). |
| **Q2. Toll Violators (Year, Month, Week, Facility)** | Complete census reconciliation across 149 months & 648 weeks | Violations climbed from `2.58%` (2013) to `13.02%` (2020) as cash share shrank (`17.3%` $\rightarrow$ `6.2%`) while E-ZPass held near `~80%`, stabilizing at `3.51%` (2024). **GWB accounts for `51.9%`** (`~500K` vehicles/yr per 1% point). **Watch item:** May 2025 jumped to `6.39%` (double April's `2.88%`) — flagged for billing-timing verification. |
| **Q3. Busiest Times, Mix, Weather, Holidays & NYC Events** | Hourly/daily profiling + ±5-week same-weekday event studies | Weekday peaks hit **06:00–08:00** (`22,400 veh/hr` at 06:00, NJ/Manhattan) vs. **16:00–18:00** (Staten Island & weekends). **August (`106`)** and **Friday (`103`)** are busiest. **Lincoln Tunnel is `10.2%` buses**; overnight `02:00–04:00` is **`14–17%` large trucks**. Rain cuts traffic `2.4–4.3%`; Independence Day `-22.4%`; **NYC Marathon** `-5.2%` network / **`-17%` at OBX & Goethals** (11 races); **Winter Storm Jonas** `-90.6%`. |
| **Q4. 2025 Congestion Pricing Shift by Facility** | Pre-pricing regression baseline + **2024 placebo test** + Jan–Apr speed analysis | Jan–May 2025 network volume fell `-1.4%` (`-680,229` vehicles), within normal placebo noise (`-1.6%`). **Lincoln Tunnel (`-6.6%` YoY; `-3.7%` gap vs. `+1.3%` placebo)** shows the clearest ~4–5% shift; **Holland (`-5.1%`)** is ambiguous vs. `-5.6%` placebo. **Goethals gained `+134,902` (`+1.9%`)** (~16% of tunnel loss), and eastbound tunnel speeds improved **`+2.1` to `+3.4 mph`**. Confirmed by full-year 2025 published PANYNJ data (Lincoln `-5.5%`, Holland `-3.2%`, Network `-0.8%`). |
| **Q5. Post-2025 Forecast (2026–2030)** | Ex-ante `H2O AutoML` GBM + `scikit-learn` + Seasonal-level rolling backtests | Excluding pandemic months and same-month leakage, all three independent models forecast **flat volume at `121.3M–122.0M`/yr** (`121.91M` in leap year 2028). Rolling backtests proved adding a rising linear trend **worsened** monthly error (`3.6–4.2%` vs. `2.3%` flat GBM). Reliable to ~2027 (`±2%` budgeting band); refresh every January. |
| **Q6. Python Model Rebuild & Validation** | `H2O AutoML` (v3.46, 20 models, 5-fold CV, seed 42) rebuilt in `scikit-learn` | Selected the **best single GBM** over Stacked Ensemble (`RMSE 1,547` vs. `1,393` on ~54K daily facility vehicles) for full explainability and reproducibility. Python `scikit-learn` rebuild matched H2O closely: **`R² = 0.9981` vs. `0.9984`**, average monthly unseen error **`2.94%` vs. `2.48%`**, and 2026 forecast **`121.3M` vs. `121.6M`**. |

---

## Executive Power BI Dashboard Architecture

The deliverable [`Fall 2026_6900_01_Group 5_Dashboard.pbix`](./Fall%202026_6900_01_Group%205_Dashboard.pbix) is **100% self-contained** (all tables embedded inside the VertiPaq model — zero external file or database links required) and features an executive **7-page layout** with interactive top-bar page navigation:

1. **Executive Overview:** Landing command center with 4 hero census KPIs, 6 "Answers at a Glance" cards (Q1–Q6), and a 4-point Strategic Action Roadmap.
2. **Q1 Drivers:** Network-wide vs. within-crossing factor importance comparisons.
3. **Q2 Violations:** 13-year annual rate curve, 149-month trend (highlighting May 2025), facility share donut (`GWB 51.9%`), and a 6×13 Facility × Year heatmap illustrating staggered cashless tolling spikes.
4. **Q3 Busiest times:** Weekday vs. weekend hourly profiles, monthly & day-of-week indices, and vehicle-class mix by crossing.
5. **Q3 Holidays & events:** Federal holiday impacts and 11-year NYC Marathon / Hurricane Ida / Winter Storm Jonas event effects.
6. **Q4 Pricing:** Live `-680.2K` network KPI card, facility YoY shifts, 2025 baseline gap vs. 2024 placebo test, and eastbound/westbound speed changes.
7. **Q5–Q6 Forecast:** Multi-model 2013–2030 trajectory, 6-crossing small-multiples forecast grid, and H2O AutoML RMSE leaderboard.

*(No Power BI Desktop? View all 7 rendered pages directly in [`Fall 2026_6900_01_Group 5_Dashboard.pdf`](./Fall%202026_6900_01_Group%205_Dashboard.pdf).)*

---

## Practical Recommendations for the Port Authority

* **Plan per Crossing, Decide Pricing & Capital at Network Level:** Run a monthly per-crossing scorecard (1 analyst, existing data, zero new tools) while testing toll/capital options across neighboring bridges together.
* **Prioritize GWB Violation Recovery & Billing Audits:** Request internal paid vs. unpaid violation outcomes to target collectible leakage at GWB (`~500K` crossings per 1% point), audit May 2025's `6.39%` spike, and sample overnight violations (`6–7%` vs. `4%` daytime).
* **Schedule Shifts & Maintenance Around True Facility Peaks:** Shift existing staffing (no added headcount) to `06:00–08:00` (NJ/Manhattan) and `16:00–18:00` (Staten Island); lock truck-compatible maintenance into `02:00–04:00` (`~3K veh/hr`) outside August and holiday weekends; deploy Marathon and storm playbooks.
* **Close 5 Data Gaps & Retrain Annually:** Collect E-ZPass tag-region origin/destination, MTA zone entries, violation payment outcomes, dated toll/lane-change logs, and continuous PABT counts; retrain the forecast every January (`±2%` budget range) and re-run Q4 on full-year 2025–2026 data.

---

## Repository Contents

| File / Folder | Description |
|:---|:---|
| `Fall 2026_6900_01_Group 5_Project Document.pdf` | Complete 22-page executive final report answering Q1–Q6 with external 2025/2026 validation, Roadmap, Limitations & References |
| `Fall 2026_6900_01_Group 5_Dashboard.pbix` | Self-contained 7-page Power BI Executive Dashboard (data fully embedded) |
| `Fall 2026_6900_01_Group 5_Dashboard.pdf` | Static PDF preview of all 7 dashboard pages |
| `Project Resources.docx` *(and `.pdf`)* | Complete inventory of data sources, technologies, modeling tools & reproducibility notes |
| `Fall 2026_6900_01_Group 5_Presentation.pptx` | 10-slide executive capstone presentation deck |
| `Fall 2026_6900_01_Group 5_Dataset/` | 47-sheet reconciled Excel workbook (`.xlsx`), AutoML CSVs, H2O Flow export (`35 pp.`), and Python Jupyter notebook export (`36 pp.`) |

---

## My Specific Contributions (Kamalika Chinnathambi Jaganathan)

* Compiled and verified the 12.5-year toll violation tables (Q2) and January–May 2024 vs. 2025 facility traffic-shift baselines (Q4).
* Redesigned the embedded Power BI deliverable into a unified 7-page executive dashboard (`Executive Overview`, interactive top `pageNavigator`, KPI highlight strips, Port Authority theme, and executive takeaway callouts) while preserving all underlying data queries and model integrity.
* Performed cross-document quality assurance across the final report, H2O Flow exports, and dashboard; contributed practical implementation and monthly governance recommendations; and presented Q2 Toll Violators and Recommended Next Steps.
