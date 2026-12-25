# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **4146** (Main **1946** + Historical **2200**)
- Automatic queue still needing V2 verification: **63** (Main **49** + Historical **14**)
- Currently assigned to workers: **27** (Main **25** + Historical **2**)
- Bounded access-recovery retries still eligible: **42**
- Dropped after three failed recovery passes (archived): **219**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **36**

## Worker lanes

### Worker A
- Current package: `worker-a-20261225T094636Z-a22a4976f02a`
- Assigned unresolved records: **24**
  1. `link:https://doi.org/10.1016/j.tre.2026.105460` — Geopolitical stress testing of dual maritime chokepoint shocks in container shipping networks
  2. `link:https://doi.org/10.54648/eerr2026044` — The Progressive Framing of a Common Defence Policy by Other Means
  3. `link:https://doi.org/10.48550/arxiv.2612.37369` — European shortage risks in critical medicine supply chains
  4. `link:https://doi.org/10.1177/01956574261512982` — The Impact of CBAM on the International Competitiveness of Manufacturing Across Countries: Evidence from the Global Input-Output Price Model
  5. `link:https://data.consilium.europa.eu/doc/document/ST-15816-2026-INIT/en/pdf` — Changes in comparison to the Commission proposal (doc.
  6. `link:https://doi.org/10.1016/j.finr.2026.100179` — Spillovers between socially responsible investments and European conventional markets
  7. `link:https://www.atlanticcouncil.org/issue/digital-sovereignty/` — Digital Sovereignty
  8. `link:https://www.atlanticcouncil.org/issue/security-partnerships/` — Security Partnerships
  - … plus 16 more in the package manifest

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
