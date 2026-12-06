# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3677** (Main **1623** + Historical **2054**)
- Automatic queue still needing V2 verification: **62** (Main **23** + Historical **39**)
- Currently assigned to workers: **37** (Main **7** + Historical **30**)
- Bounded access-recovery retries still eligible: **32**
- Dropped after three failed recovery passes (archived): **213**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **25**

## Worker lanes

### Worker A
- Current package: `worker-a-20261206T084603Z-d8c78ee84afd`
- Assigned unresolved records: **36**
  1. `historical:id:97b12f2245e07cbd` — EU Foreign Subsidies Regulation in Its Third Year | CELIS
  2. `historical:id:5a319fd680bc9bac` — Foreign Investment in EU Defence: Screening and Autonomy
  3. `historical:id:0d5a85fcd3a8b362` — FDI Screening, FSR and EU Strategic Technologies | CELIS
  4. `historical:id:1069f799196fc1d7` — EU Economic Security and the Transatlantic Shift | CELIS
  5. `historical:id:e88d9b703e4d51b9` — Sovereign Wealth Funds, Pension Funds and FDI Screening
  6. `historical:id:6fd93abedddc8abd` — Investment Screening in EU Candidate Countries | CELIS
  7. `historical:id:0fb85dc648516671` — Investment Screening in Defence: Security and Openness
  8. `historical:id:af5c7c33ac2a7766` — Export Controls and Outbound Investment Screening | CELIS
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261206T084612Z-af815a79046c`
- Assigned unresolved records: **1**
  1. `link:https://doi.org/10.1002/aepp.70145` — The EU –Mercosur Free Trade Agreement: Productivity, Structural Change, and Deforestation in Brazil — recovery attempt 2/3

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
