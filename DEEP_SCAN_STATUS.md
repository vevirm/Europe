# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **4146** (Main **1946** + Historical **2200**)
- Automatic queue still needing V2 verification: **50** (Main **38** + Historical **12**)
- Currently assigned to workers: **39** (Main **27** + Historical **12**)
- Bounded access-recovery retries still eligible: **42**
- Dropped after three failed recovery passes (archived): **219**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **11**

## Worker lanes

### Worker A
- Current package: `worker-a-20261224T123626Z-5291e62485b4`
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

### Worker B
- Current package: `worker-b-20261224T123631Z-6ce38b88db8a`
- Assigned unresolved records: **3**
  1. `link:https://doi.org/10.1002/sd.72045` — Russian Gas Dependence and Industrial Gas Price Adjustment After Europe's 2022 Energy Crisis: Evidence and Sustainability Trade‐Offs Across 24 EU Countries — recovery attempt 2/3
  2. `link:https://doi.org/10.1111/eulj.70034` — Towards a Security‐Oriented EU Energy Law: Strategic Autonomy in a Geopolitical Energy Order — recovery attempt 2/3
  3. `link:https://doi.org/10.1111/twec.70186` — Reshaping Trade After Brexit: Firms' Adjustment to Uncertainty and Non‐Tariff Barriers — recovery attempt 2/3

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
