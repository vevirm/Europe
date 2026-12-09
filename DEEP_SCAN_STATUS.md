# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3722** (Main **1649** + Historical **2073**)
- Automatic queue still needing V2 verification: **89** (Main **40** + Historical **49**)
- Currently assigned to workers: **37** (Main **22** + Historical **15**)
- Bounded access-recovery retries still eligible: **22**
- Dropped after three failed recovery passes (archived): **214**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **52**

## Worker lanes

### Worker A
- Current package: `worker-a-20261209T180559Z-855b581ca98c`
- Assigned unresolved records: **36**
  1. `link:https://data.consilium.europa.eu/doc/document/WK-16431-2026-INIT/en/pdf` — Handling and further distribution are under the sole responsibility of community members.
  2. `link:https://data.consilium.europa.eu/doc/document/ST-13545-2026-REV-1/en/pdf` — Changes in comparison to the Commission proposal, document ST 10094/26 + ADD1, are marked in bold for additions and in strikethrough for deletions.
  3. `link:https://rhg.com/wp-content/uploads/2026/12/Securing-Europes-Wind-Industry-Amid-Growing-Chinese-Competition.pdf` — Securing Europe’s Wind Industry Amid Growing Chinese Competition
  4. `link:https://doi.org/10.1177/2336825x261514996` — Weaponising infrastructure: Energy connectivity and differentiated vulnerability in Central Europe after Russia’s full-scale invasion of Ukraine
  5. `link:https://institutmontaigne.org/ressources/configuration-site/institut-montaigne-business-review-2025.pdf` — Cleantech Competitiveness Support Initiative
  6. `link:https://ecfr.eu/publication/the-jungle-playbook-how-the-eu-can-adapt-to-survive/` — The jungle playbook: How the EU can adapt to survive – European Council on Foreign Relations
  7. `link:https://rhg.com/research/new-excess-capacity-tariffs-will-hit-china-harder/` — New “Excess Capacity” Tariffs Will Hit China Harder
  8. `link:https://doi.org/10.1016/j.trip.2026.102152` — The role of ports in the transition to low-emission trucks – a multi-system transition analysis
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261209T180611Z-d8d7b9539437`
- Assigned unresolved records: **1**
  1. `historical:id:2812f1a117f555b9` — Another perfect storm for European defence – but can the Union really make strength?

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
