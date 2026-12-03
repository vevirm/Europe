# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3595** (Main **1546** + Historical **2049**)
- Automatic queue still needing V2 verification: **20** (Main **11** + Historical **9**)
- Currently assigned to workers: **20** (Main **11** + Historical **9**)
- Bounded access-recovery retries still eligible: **20**
- Dropped after three failed recovery passes (archived): **213**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **0**

## Worker lanes

### Worker A
- Current package: `worker-a-20261203T083213Z-3169847a0d21`
- Assigned unresolved records: **20**
  1. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=38d67121-ea10-11f1-b745-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Semiconductor industrial policy - Publications Office of the EU — recovery attempt 2/3
  2. `link:https://doi.org/10.1080/1523908x.2026.2753155` — The geopolitics of green industrial policy integration: comparing divergent pathways and functional convergence in EU and South Korean hydrogen strategies — recovery attempt 2/3
  3. `link:https://news.google.com/rss/articles/CBMihAFBVV95cUxOcnpuc0FCRzZjNXFLRFJWSk02YlZ2SkVlV1ZsWTd0ck9Vdnh5bjFuMGc3UHBSdWlFSFpqbkU5dWNjUFV3dWFoTFJLdWZ5RVBWUzUwNWxxQnlIQV95aVhMQnFZSzk5dWpXV1NjTWVSem04ZmsyakVFczBxcUhUdTByTEpDblI?oc=5` — EU weighs tighter export controls to prevent battery waste going to China — recovery attempt 2/3
  4. `link:https://doi.org/10.1080/00396338.2026.2755240` — Establishing Hybrid Deterrence in Europe — recovery attempt 2/3
  5. `link:https://doi.org/10.1080/23745118.2026.2770746` — Governing strategic interdependence in EU–China relations: Spain’s differentiated de-risking — recovery attempt 2/3
  6. `link:https://doi.org/10.1016/j.techsoc.2026.103525` — The effect of artificial intelligence and robotics on SME exports: Evidence from the EU countries — recovery attempt 2/3
  7. `link:https://doi.org/10.1016/j.ets.2026.100080` — A logistics trilemma: Assessing transport infrastructure and route viability for Kazakh oil exports to Europe — recovery attempt 2/3
  8. `link:https://borderlex.net/2026/11/30/eu-countries-eye-next-china-sectors-before-hybrid-safeguard/` — EU countries eye next China sectors before hybrid safeguard - Borderlex - European trade policy — recovery attempt 2/3
  - … plus 12 more in the package manifest

### Worker B
- Current package: `worker-b-20261201T125737Z-b6c04ce4c4f5`
- Assigned unresolved records: **0**

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
