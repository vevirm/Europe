# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3595** (Main **1546** + Historical **2049**)
- Automatic queue still needing V2 verification: **122** (Main **78** + Historical **44**)
- Currently assigned to workers: **72** (Main **67** + Historical **5**)
- Bounded access-recovery retries still eligible: **20**
- Dropped after three failed recovery passes (archived): **213**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **50**

## Worker lanes

### Worker A
- Current package: `worker-a-20261205T112846Z-1ea2b9c47b12`
- Assigned unresolved records: **36**
  1. `link:https://data.consilium.europa.eu/doc/document/WK-16125-2026-INIT/en/pdf` — Handling and further distribution are under the sole responsibility of community members.
  2. `link:https://doi.org/10.1080/14782804.2026.2770564` — Chinese state ownership, electricity grids and submarine cables in Portugal: vulnerability, leverage and European economic security
  3. `link:https://data.consilium.europa.eu/doc/document/ST-16357-2026-REV-2/en/pdf` — As regards permanent magnets and critical raw materials, it advocates stronger EU measures to improve their collection, selective removal, recove
  4. `link:https://data.consilium.europa.eu/doc/document/ST-16357-2026-REV-1/en/pdf` — As regards permanent magnets and critical raw materials, it advocates stronger EU measures to improve their collection, selective removal, recovery and retention within the Eur
  5. `link:https://celis.institute/wp-content/uploads/2026/11/CELIS_Non-Paper_02-2026.pdf` — Investment Screening and Economic Security: CFIS 2026
  6. `link:https://merics.org/en/report/profiling-european-countries-resilience-towards-china-2026-update` — Profiling European countries' resilience towards China - 2026 Update
  7. `link:https://doi.org/10.47459/lasr.2026.24.2` — Main Challenges Facing the European Defence Industry in Light of the Russo-Ukrainian War
  8. `link:https://www.ispionline.it/en/publication/russias-hybrid-war-with-europe-active-measures-in-the-ai-era-253601` — Russia’s Hybrid War With Europe: Active Measures in the AI Era | ISPI
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261205T112858Z-5cba5472cb2b`
- Assigned unresolved records: **36**
  1. `link:https://doi.org/10.1002/aiv2.70011` — Who Owns the Output? Authorship, Creative Labour, and Innovation Capability in Human‐AI Collaboration
  2. `link:https://defence-industry-space.ec.europa.eu/info-session-civilian-companies-edip-industrial-reinforcement-actions-ira-2026-12-03_en` — Info Session for civilian companies - EDIP Industrial Reinforcement Actions (IRA)
  3. `link:https://defence-industry-space.ec.europa.eu/commission-receives-expressions-interest-9-member-states-allocate-remaining-safe-loans-2026-12-02_en` — Commission receives expressions of interest from 9 Member States to allocate remaining SAFE loans
  4. `link:https://defence-industry-space.ec.europa.eu/launch-tour-commissioner-kubilius-visited-sweden-and-italy-november-2026-12-01_en` — Launch Tour: Commissioner Kubilius visited Sweden and Italy in November
  5. `link:https://doi.org/10.1016/j.iref.2026.106174` — Measuring Geoeconomic Fragmentation Risk: A Multidimensional Index for the European Union
  6. `link:https://doi.org/10.1007/s40518-026-00303-1` — The Changing Logic of Security of Supply through the Lens of the European Gas System
  7. `link:https://doi.org/10.1002/jwmg.70311` — Methods for evaluating compliance with and the effectiveness of lead shot restrictions in Europe
  8. `link:https://doi.org/10.1086/745137` — Dominant Currency Pricing in International Trade of Services
  - … plus 28 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
