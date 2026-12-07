# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3677** (Main **1623** + Historical **2054**)
- Automatic queue still needing V2 verification: **82** (Main **37** + Historical **45**)
- Currently assigned to workers: **45** (Main **30** + Historical **15**)
- Bounded access-recovery retries still eligible: **32**
- Dropped after three failed recovery passes (archived): **213**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **37**

## Worker lanes

### Worker A
- Current package: `worker-a-20261207T083217Z-5745f35a7d9a`
- Assigned unresolved records: **36**
  1. `link:https://doi.org/10.1016/j.enpol.2026.115760` — Geopolitical risk and renewable energy in Europe: Institutions, shocks, and energy security
  2. `link:https://doi.org/10.1093/oxrep/grag017` — Critical minerals and industrial policy: a network-based approach to supply chain risk
  3. `link:https://www.atlanticcouncil.org/expert/alexander-alden/` — National Security
  4. `link:https://doi.org/10.2478/ie-2026-0041` — Why Strategic Autonomy and Decarbonisation Must Reinforce Each Other
  5. `link:https://doi.org/10.1093/icc/dtag060` — Time to accelerate or slow down: how the German automotive industry copes with the entry of Chinese electric vehicles into the European market
  6. `link:https://ecipe.org/wp-content/uploads/2026/12/ECI_OccasionalPaper_11-2026_LY02.pdf` — The Competitiveness Cost of Compliance and the Economic Reach of CS3D and CSRD
  7. `link:https://doi.org/10.1093/isagsq/ksag158` — From the Brussels Effect to Simplification: Narrative Practices and the Remaking of the European Union’s Digital Rulebook
  8. `link:https://doi.org/10.2139/ssrn.7675918` — Geoeconomic Stress and European Defence Readiness
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261207T083224Z-3a028a92e1a6`
- Assigned unresolved records: **9**
  1. `historical:id:83e7094366642e32` — Belgium: two years of the new FDI screening regime – Global Competition Review - CELIS Institute — recovery attempt 3/3
  2. `historical:id:3cb518406d952852` — EU FDI screening database would speed up national reviews, official says – Global Competition Review - CELIS Institute — recovery attempt 3/3
  3. `historical:id:252dd5e932ab753a` — EU unveils proposed reforms to FDI screening regime – Global Competition Review - CELIS Institute — recovery attempt 3/3
  4. `historical:id:72b669ea25c812b4` — EU must address FDI screening weaknesses, bloc’s top auditor says – Global Competition Review - CELIS Institute — recovery attempt 2/3
  5. `historical:id:fd83da8c2ebf0854` — A Key Development In M&A: Spanish FDI Screening – Law.com - CELIS Institute — recovery attempt 2/3
  6. `historical:id:cc6907d9a775500f` — Report: 5G set for 2021 investment boom | – Advanced Television - CELIS Institute — recovery attempt 2/3
  7. `historical:id:b5407abbf447371f` — France: New plant won’t change Huawei 5G phase-out – POLITICO.eu - CELIS Institute — recovery attempt 2/3
  8. `historical:id:9f4d7ac5ea0babd5` — FDI screening mechanism will lead to “bedlam”, EU lawyers say – Global Competition Review - CELIS Institute — recovery attempt 3/3
  - … plus 1 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
