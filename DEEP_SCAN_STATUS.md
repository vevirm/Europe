# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **4184** (Main **1981** + Historical **2203**)
- Automatic queue still needing V2 verification: **58** (Main **44** + Historical **14**)
- Currently assigned to workers: **22** (Main **20** + Historical **2**)
- Bounded access-recovery retries still eligible: **32**
- Dropped after three failed recovery passes (archived): **220**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **36**

## Worker lanes

### Worker A
- Current package: `worker-a-20261228T090057Z-3127ca8ddd36`
- Assigned unresolved records: **20**
  1. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=2ae22974-f3b9-11f1-a9c0-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Judgment of the General Court (Fourth Chamber, sitting with five Judges) of 9 December 2026. - Publications Office of the EU
  2. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=13c35d10-f2ec-11f1-a9c0-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — REPORT FROM THE COMMISSION TO THE COUNCIL AND THE EUROPEAN PARLIAMENT on the indicative projections of the annual consumption of critical raw materials in 2030, 2040 and 2050, and indicative benchmarks for extraction and processing per strategic raw material for 2030 pursuant to Article 44(1) of the Critical Raw Materials Act - Publications Office of the EU
  3. `link:https://doi.org/10.1177/2336825x261466888` — Turning legacy into alliance relevance: Czechia’s defense-industrial imaginary and the politics of selective sovereignty
  4. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=75d03cc3-f4c2-11f1-a9c0-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — ANNEXES to the Proposal for a REGULATION OF THE EUROPEAN PARLIAMENT AND OF THE COUNCIL amending Regulation (EU) 2018/858 of the European Parliament and of the Council for the purposes of strengthening the resilience of the internal market against certain risks affecting its economic security - Publications Office of the EU
  5. `link:https://doi.org/10.1596/46012` — Diagnostic Report on Romania's Disaster Recovery Framework
  6. `link:https://doi.org/10.1016/j.nxener.2026.101299` — Prospective techno-economic assessment of Chbika 1: From green hydrogen production in Morocco to green ammonia delivered in Europe
  7. `link:https://doi.org/10.1186/s13705-026-00622-7` — Securing sustainable energy supply for corporations in the 21st century: a systematic literature review
  8. `link:https://doi.org/10.1016/j.enconman.2026.122554` — Performance assessment of concentrated solar heat and power (CSHP) plant, solar PV-driven water electrolysis, and hydrogen storage to support continuous pyrolysis oil-based sustainable aviation fuel (SAF) production
  - … plus 12 more in the package manifest

### Worker B
- Current package: `worker-b-20261226T101037Z-7bac24825b38`
- Assigned unresolved records: **2**
  1. `link:https://doi.org/10.1177/09749284261508604` — Colonial Legacies in Africa–Europe Trade and the Eurocentric Bias of International Law — recovery attempt 2/3
  2. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=98e25a4c-fe17-11f1-b38b-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Working Party on Competitiveness and Growth (Public Procurement) on 9 and 10 December 2026 - Presentation by the Presidency and the forthcoming LT Presidency - Publications Office of the EU — recovery attempt 2/3

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
