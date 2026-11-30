# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3532** (Main **1531** + Historical **2001**)
- Automatic queue still needing V2 verification: **46** (Main **10** + Historical **36**)
- Currently assigned to workers: **10** (Main **5** + Historical **5**)
- Bounded access-recovery retries still eligible: **21**
- Dropped after three failed recovery passes (archived): **205**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **36**

## Worker lanes

### Worker A
- Current package: `worker-a-20261130T130335Z-0d5c3b67b805`
- Assigned unresolved records: **2**
  1. `historical:id:cc6907d9a775500f` — Report: 5G set for 2021 investment boom | – Advanced Television - CELIS Institute — recovery attempt 2/3
  2. `historical:id:b5407abbf447371f` — France: New plant won’t change Huawei 5G phase-out – POLITICO.eu - CELIS Institute — recovery attempt 2/3

### Worker B
- Current package: `worker-b-20261130T130022Z-96bfe56dc878`
- Assigned unresolved records: **8**
  1. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=38d67121-ea10-11f1-b745-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Semiconductor industrial policy - Publications Office of the EU — recovery attempt 2/3
  2. `link:https://doi.org/10.1080/1523908x.2026.2753155` — The geopolitics of green industrial policy integration: comparing divergent pathways and functional convergence in EU and South Korean hydrogen strategies — recovery attempt 2/3
  3. `link:https://news.google.com/rss/articles/CBMihAFBVV95cUxOcnpuc0FCRzZjNXFLRFJWSk02YlZ2SkVlV1ZsWTd0ck9Vdnh5bjFuMGc3UHBSdWlFSFpqbkU5dWNjUFV3dWFoTFJLdWZ5RVBWUzUwNWxxQnlIQV95aVhMQnFZSzk5dWpXV1NjTWVSem04ZmsyakVFczBxcUhUdTByTEpDblI?oc=5` — EU weighs tighter export controls to prevent battery waste going to China — recovery attempt 2/3
  4. `link:https://doi.org/10.1080/00396338.2026.2755240` — Establishing Hybrid Deterrence in Europe — recovery attempt 2/3
  5. `link:https://doi.org/10.1080/23745118.2026.2770746` — Governing strategic interdependence in EU–China relations: Spain’s differentiated de-risking — recovery attempt 2/3
  6. `historical:id:72b669ea25c812b4` — EU must address FDI screening weaknesses, bloc’s top auditor says – Global Competition Review - CELIS Institute — recovery attempt 2/3
  7. `historical:id:fd83da8c2ebf0854` — A Key Development In M&A: Spanish FDI Screening – Law.com - CELIS Institute — recovery attempt 2/3
  8. `historical:id:9f4d7ac5ea0babd5` — FDI screening mechanism will lead to “bedlam”, EU lawyers say – Global Competition Review - CELIS Institute — recovery attempt 3/3

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
