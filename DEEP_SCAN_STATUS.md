# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3993** (Main **1847** + Historical **2146**)
- Automatic queue still needing V2 verification: **137** (Main **82** + Historical **55**)
- Currently assigned to workers: **72** (Main **27** + Historical **45**)
- Bounded access-recovery retries still eligible: **34**
- Dropped after three failed recovery passes (archived): **216**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **65**

## Worker lanes

### Worker A
- Current package: `worker-a-20261220T095013Z-8346fc61cc10`
- Assigned unresolved records: **36**
  1. `historical:id:af5c7c33ac2a7766` — Export Controls and Outbound Investment Screening | CELIS
  2. `historical:id:97ae4d20a7eb210d` — Economic Security in OECD Countries: CFIS 24 Panel | CELIS
  3. `historical:id:58858116b9c8094e` — EU Foreign Subsidies Regulation: First Year in Practice
  4. `historical:id:2d78f61145668874` — An Economic Assessment of the EU–Japan Economic Partnership Agreement with Realistic Preference Utilization Rates
  5. `historical:id:ff017ccca02ffb22` — Harbours of innovation: unlocking the circular opportunities of EU ports
  6. `historical:id:e9b76e6623cfac70` — Foreign Investment Attraction and EU Membership
  7. `historical:id:18f64c0404e934d7` — CFIS 24: Paris Insights – FDI and EU Strategic Autonomy - CELIS Institute
  8. `historical:id:348e029c0be59361` — Implications of EU Economic and Financial Sanctions against Russian Federation
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261220T095019Z-53adb3b02231`
- Assigned unresolved records: **36**
  1. `historical:id:437ba936a19c314d` — Zooming In On French Industrial Policy
  2. `historical:id:0faeb1f2c45c6eb5` — Potential of a EU-Japan Digital Partnership for trade governance
  3. `historical:id:5c6b5361fafeba75` — Digital and dev cooperation: Global Gateway and EU-Japan partnership
  4. `historical:id:7d75ab501fa512f2` — Lithuania, China and EU lawfare to counter economic coercion
  5. `historical:id:ab51af6af30675b0` — How to boost Spain's business presence in Singapore: EU FTA
  6. `historical:id:7d02b161695d8e61` — Views from the capitals: Gas conflict in the eastern Mediterranean – European Council on Foreign Relations
  7. `historical:id:582c95586fb520f7` — China and Africa: A Mutually Opportunistic Partnership? (ARI)
  8. `historical:id:b009388c068b5451` — How to Take Advantage of Donald Trump's Strategy of Chaos
  - … plus 28 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
