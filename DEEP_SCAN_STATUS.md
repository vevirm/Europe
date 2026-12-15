# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3894** (Main **1772** + Historical **2122**)
- Automatic queue still needing V2 verification: **70** (Main **25** + Historical **45**)
- Currently assigned to workers: **70** (Main **25** + Historical **45**)
- Bounded access-recovery retries still eligible: **29**
- Dropped after three failed recovery passes (archived): **216**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **0**

## Worker lanes

### Worker A
- Current package: `worker-a-20261215T152111Z-19177c88c67c`
- Assigned unresolved records: **36**
  1. `historical:id:ff017ccca02ffb22` — Harbours of innovation: unlocking the circular opportunities of EU ports
  2. `historical:id:18f64c0404e934d7` — CFIS 24: Paris Insights – FDI and EU Strategic Autonomy - CELIS Institute
  3. `historical:id:4f9d424e6fd9cf1c` — Frames and Issue Linkage: EU Trade Policy in the Geoeconomic Turn
  4. `historical:id:39e6277eb52fd207` — Electricity grids and geopolitics: A game-theoretic analysis of the synchronization of the Baltic States’ electricity networks with Continental Europe
  5. `historical:id:9b3839e42b9fbc17` — More bark than bite? European digital sovereignty discourse and changes to the European Union’s external relations policy
  6. `historical:id:34e90804a1c7bf02` — EU poised to copy US subsidies for green technology – new evidence from China shows how it could backfire - Kiel Institute
  7. `historical:id:d6a8ab397dba784f` — Will Europe Defend Taiwan?
  8. `historical:id:b78dda748bf3e9cd` — The EU’s hegemonic imaginaries: from European strategic autonomy in defence to technological sovereignty
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261215T152118Z-a5ffd31edff3`
- Assigned unresolved records: **34**
  1. `historical:id:437ba936a19c314d` — Zooming In On French Industrial Policy
  2. `historical:id:0faeb1f2c45c6eb5` — Potential of a EU-Japan Digital Partnership for trade governance
  3. `historical:id:5c6b5361fafeba75` — Digital and dev cooperation: Global Gateway and EU-Japan partnership
  4. `historical:id:7d75ab501fa512f2` — Lithuania, China and EU lawfare to counter economic coercion
  5. `historical:id:ab51af6af30675b0` — How to boost Spain's business presence in Singapore: EU FTA
  6. `historical:id:7d02b161695d8e61` — Views from the capitals: Gas conflict in the eastern Mediterranean – European Council on Foreign Relations
  7. `historical:id:582c95586fb520f7` — China and Africa: A Mutually Opportunistic Partnership? (ARI)
  8. `historical:id:b009388c068b5451` — How to Take Advantage of Donald Trump's Strategy of Chaos
  - … plus 26 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
