# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **4280** (Main **2043** + Historical **2237**)
- Automatic queue still needing V2 verification: **44** (Main **31** + Historical **13**)
- Currently assigned to workers: **36** (Main **24** + Historical **12**)
- Bounded access-recovery retries still eligible: **8**
- Dropped after three failed recovery passes (archived): **224**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **8**

## Worker lanes

### Worker A
- Current package: `worker-a-20270102T095453Z-fe62758919bb`
- Assigned unresolved records: **36**
  1. `link:https://doi.org/10.1016/j.resourpol.2026.106132` — European critical minerals securitization and limited domestic politicization: The case of manganese production in the Czech Republic
  2. `link:https://doi.org/10.1177/10704965261520907` — Economic Growth and Pollution in The European Union: Testing Renewable Energy Consumption and Foreign Direct Investment as Mediating Channels
  3. `link:https://doi.org/10.1080/09662839.2026.2780651` — The dynamic sequence of wedging, binding and state’s response: Sino-American competition on 5G in Germany and Sweden (2016–2024)
  4. `link:https://doi.org/10.1016/j.apenergy.2026.129653` — Building the EU-MENA hydrogen bridge: How do alternative demand scenarios shape infrastructure investments and trade?
  5. `link:https://doi.org/10.1080/14786451.2026.2713927` — The role of local heating and cooling plans as pathways to buildings decarbonisation in Greece
  6. `link:https://doi.org/10.1016/j.sftr.2026.102405` — Renewable energy consumption and inflation across regulatory quality regimes: panel threshold evidence from the European Union
  7. `link:https://doi.org/10.1016/j.enpol.2026.115779` — Energy policy complexity, renewables and geopolitical risk: Dose-response evidence from EU imports of secondary materials
  8. `link:https://doi.org/10.1163/18719732-bja10189` — Trade Agreements, Environmental Rights and the International Community
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261231T161916Z-c9f733b09ac7`
- Assigned unresolved records: **0**

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
