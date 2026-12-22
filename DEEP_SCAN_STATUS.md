# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **4051** (Main **1895** + Historical **2156**)
- Automatic queue still needing V2 verification: **113** (Main **64** + Historical **49**)
- Currently assigned to workers: **70** (Main **33** + Historical **37**)
- Bounded access-recovery retries still eligible: **38**
- Dropped after three failed recovery passes (archived): **216**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **43**

## Worker lanes

### Worker A
- Current package: `worker-a-20261222T102728Z-029a07e343b0`
- Assigned unresolved records: **36**
  1. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=c4097591-f8d6-11f1-b38b-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — WORKING PARTY ON COMPETITIVENESS AND GROWTH (Industry) (Chips Act 2.0) - Publications Office of the EU
  2. `link:https://doi.org/10.65864/xbjfdouah3` — Strategic Vulnerability and Optimal Tariffs: Theory and Evidence on De-risking
  3. `link:https://op.europa.eu/en/publication-detail/-/publication/dead2e91-f836-11f1-a9c0-01aa75ed71a1/language-en` — CORDIS results pack on enhancing critical infrastructure resilience - Publications Office of the EU
  4. `link:https://doi.org/10.2478/raft-2026-0037` — From Geographical Position to Strategic Influence: The Role of Central and Eastern Europe in the Evolving Transatlantic Security Architecture
  5. `link:https://onebillionresilient.org/2026/11/16/antalyas-chief-heat-officers-cop31/` — Antalya’s two new Chief Heat Officers join the Atlantic Council’s Climate Resilience Center global network at COP31
  6. `link:https://doi.org/10.1016/j.iref.2026.106271` — Does the Belt and Road Initiative Integrate and Sustain Development?
  7. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=2b443679-f901-11f1-b38b-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Study on exploring dual-use infrastructure and military communities in Europe’s regions - Publications Office of the EU
  8. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=c5260af4-f4a2-11f1-a9c0-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — REPORT FROM THE COMMISSION TO THE COUNCIL AND THE EUROPEAN PARLIAMENT on the indicative projections of the annual consumption of critical raw materials in 2030, 2040 and 2050, and indicative benchmarks for extraction and processing per strategic raw material for 2030 pursuant to Article 44(1) of the Critical Raw Materials Act - Publications Office of the EU
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261222T102743Z-ad0971626286`
- Assigned unresolved records: **34**
  1. `historical:id:58858116b9c8094e` — EU Foreign Subsidies Regulation: First Year in Practice
  2. `historical:id:2d78f61145668874` — An Economic Assessment of the EU–Japan Economic Partnership Agreement with Realistic Preference Utilization Rates
  3. `historical:id:ff017ccca02ffb22` — Harbours of innovation: unlocking the circular opportunities of EU ports
  4. `historical:id:e9b76e6623cfac70` — Foreign Investment Attraction and EU Membership
  5. `historical:id:18f64c0404e934d7` — CFIS 24: Paris Insights – FDI and EU Strategic Autonomy - CELIS Institute
  6. `historical:id:348e029c0be59361` — Implications of EU Economic and Financial Sanctions against Russian Federation
  7. `historical:id:4f9d424e6fd9cf1c` — Frames and Issue Linkage: EU Trade Policy in the Geoeconomic Turn
  8. `historical:id:39e6277eb52fd207` — Electricity grids and geopolitics: A game-theoretic analysis of the synchronization of the Baltic States’ electricity networks with Continental Europe
  - … plus 26 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
