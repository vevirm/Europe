# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **4167** (Main **1965** + Historical **2202**)
- Automatic queue still needing V2 verification: **57** (Main **44** + Historical **13**)
- Currently assigned to workers: **21** (Main **20** + Historical **1**)
- Bounded access-recovery retries still eligible: **33**
- Dropped after three failed recovery passes (archived): **220**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **36**

## Worker lanes

### Worker A
- Current package: `worker-a-20261226T092158Z-7ecc5069090d`
- Assigned unresolved records: **19**
  1. `link:https://doi.org/10.1016/j.apenergy.2026.129610` — Mapping the cost-competitiveness of alternative industrial heat supply portfolios
  2. `link:https://doi.org/10.1177/09749284261508604` — Colonial Legacies in Africa–Europe Trade and the Eurocentric Bias of International Law
  3. `link:https://doi.org/10.1186/s41072-026-00254-2` — Maritime connectivity, green readiness, and trade openness in Asian economies: dynamic panel evidence under the EU carbon border adjustment mechanism
  4. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=eb440059-fe7f-11f1-b38b-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Ex‐post and ex‐ante evaluation of the protocol to the fisheries partnership agreement between the EU and the Republic of Mozambique - Publications Office of the EU
  5. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=ac36740a-fe7e-11f1-b38b-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Can strategic dependencies harm the acceleration towards net-zero transition? - Publications Office of the EU
  6. `link:https://doi.org/10.1016/j.stae.2026.100160` — Decarbonization Without Competitiveness? European Research and the Draghi Agenda
  7. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=54878a79-fdb6-11f1-b38b-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Critical raw materials - Publications Office of the EU
  8. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=085bb48d-fe81-11f1-b38b-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — EU-Australia economic analysis of the negotiated outcome of the EU-Australia trade agreement - Publications Office of the EU
  - … plus 11 more in the package manifest

### Worker B
- Current package: `worker-b-20261225T100726Z-6de291857ecf`
- Assigned unresolved records: **2**
  1. `link:https://doi.org/10.1080/23745118.2026.2778019` — The realist-normative divide: analyzing the geopolitical, economic, and security vectors of European Union-Pakistan relations amid domestic human rights regression — recovery attempt 3/3
  2. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=6776a2be-f7b7-11f1-a9c0-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Proposal for a Regulation of the European Parliament and of the Council on the European Union Agency for Cybersecurity (ENISA), the European cybersecurity certification framework, and ICT supply chain security and repealing Regulation (EU) 2019/881 (The Cybersecurity Act 2) Proposal for a Directive of the Europan Parliament and of the Council amending Directive (EU) 2022/2555 as regards simplification measures and alignment with the [Proposal for the Cybersecurity Act] - Information Note - Publications Office of the EU — recovery attempt 3/3

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
