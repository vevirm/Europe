# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **4315** (Main **2066** + Historical **2249**)
- Automatic queue still needing V2 verification: **9** (Main **8** + Historical **1**)
- Currently assigned to workers: **9** (Main **8** + Historical **1**)
- Bounded access-recovery retries still eligible: **9**
- Dropped after three failed recovery passes (archived): **224**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **0**

## Worker lanes

### Worker A
- Current package: `worker-a-20270102T103914Z-07cb668ad431`
- Assigned unresolved records: **9**
  1. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=38d67121-ea10-11f1-b745-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Semiconductor industrial policy - Publications Office of the EU — recovery attempt 3/3
  2. `link:https://doi.org/10.1177/09749284261508604` — Colonial Legacies in Africa–Europe Trade and the Eurocentric Bias of International Law — recovery attempt 3/3
  3. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=98e25a4c-fe17-11f1-b38b-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Working Party on Competitiveness and Growth (Public Procurement) on 9 and 10 December 2026 - Presentation by the Presidency and the forthcoming LT Presidency - Publications Office of the EU — recovery attempt 3/3
  4. `link:https://doi.org/10.4337/9781035369188.00028` — State aid, tax integration and state sovereignty — recovery attempt 2/3
  5. `link:https://doi.org/10.1002/jci3.70057` — Critical Infrastructure Cybersecurity Governance: An Assessment of Türkiye's Policy Effectiveness — recovery attempt 2/3
  6. `link:https://doi.org/10.1080/23745118.2026.2785736` — The European Union in US–China technology competition: asymmetric interdependence in semiconductors and critical raw materials — recovery attempt 2/3
  7. `link:https://doi.org/10.1111/eulj.70035` — Rearming Europe Through Industry Consolidation: Is the EU Merger Control Ready? — recovery attempt 2/3
  8. `historical:id:9ba48558c609c100` — Strengthening Digital Sovereignty in EU Public Governance — recovery attempt 2/3
  - … plus 1 more in the package manifest

### Worker B
- Current package: `worker-b-20261231T161916Z-c9f733b09ac7`
- Assigned unresolved records: **0**

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
