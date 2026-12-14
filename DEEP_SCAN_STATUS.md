# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3825** (Main **1737** + Historical **2088**)
- Automatic queue still needing V2 verification: **123** (Main **51** + Historical **72**)
- Currently assigned to workers: **51** (Main **24** + Historical **27**)
- Bounded access-recovery retries still eligible: **32**
- Dropped after three failed recovery passes (archived): **214**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **72**

## Worker lanes

### Worker A
- Current package: `worker-a-20261214T091849Z-d3df1a4cae30`
- Assigned unresolved records: **36**
  1. `historical:id:af5c7c33ac2a7766` — Export Controls and Outbound Investment Screening | CELIS
  2. `historical:id:97ae4d20a7eb210d` — Economic Security in OECD Countries: CFIS 24 Panel | CELIS
  3. `historical:id:58858116b9c8094e` — EU Foreign Subsidies Regulation: First Year in Practice
  4. `historical:id:2d78f61145668874` — An Economic Assessment of the EU–Japan Economic Partnership Agreement with Realistic Preference Utilization Rates
  5. `historical:id:e9b76e6623cfac70` — Foreign Investment Attraction and EU Membership
  6. `historical:id:348e029c0be59361` — Implications of EU Economic and Financial Sanctions against Russian Federation
  7. `historical:id:fab980f9322ae81f` — The EU's Geoeconomic Turn: From Policy Laggard to Institutional Innovator
  8. `historical:id:8d7e7c3f7a48017a` — Organizational Overlap and Bureaucratic Actors: How EU–NATO Relations Empower the European Commission
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261214T091858Z-e820f63783ff`
- Assigned unresolved records: **15**
  1. `historical:id:fd83da8c2ebf0854` — A Key Development In M&A: Spanish FDI Screening – Law.com - CELIS Institute — recovery attempt 3/3
  2. `historical:id:cc6907d9a775500f` — Report: 5G set for 2021 investment boom | – Advanced Television - CELIS Institute — recovery attempt 3/3
  3. `historical:id:b5407abbf447371f` — France: New plant won’t change Huawei 5G phase-out – POLITICO.eu - CELIS Institute — recovery attempt 3/3
  4. `historical:id:7f8ec3233587e102` — The EU–Japan cooperation: sluggish but gradual and stable road to strategic partnership — recovery attempt 3/3
  5. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=38d67121-ea10-11f1-b745-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Semiconductor industrial policy - Publications Office of the EU — recovery attempt 2/3
  6. `link:https://doi.org/10.1080/1523908x.2026.2753155` — The geopolitics of green industrial policy integration: comparing divergent pathways and functional convergence in EU and South Korean hydrogen strategies — recovery attempt 2/3
  7. `link:https://news.google.com/rss/articles/CBMihAFBVV95cUxOcnpuc0FCRzZjNXFLRFJWSk02YlZ2SkVlV1ZsWTd0ck9Vdnh5bjFuMGc3UHBSdWlFSFpqbkU5dWNjUFV3dWFoTFJLdWZ5RVBWUzUwNWxxQnlIQV95aVhMQnFZSzk5dWpXV1NjTWVSem04ZmsyakVFczBxcUhUdTByTEpDblI?oc=5` — EU weighs tighter export controls to prevent battery waste going to China — recovery attempt 2/3
  8. `link:https://doi.org/10.1080/00396338.2026.2755240` — Establishing Hybrid Deterrence in Europe — recovery attempt 2/3
  - … plus 7 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
