# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3956** (Main **1813** + Historical **2143**)
- Automatic queue still needing V2 verification: **112** (Main **64** + Historical **48**)
- Currently assigned to workers: **40** (Main **37** + Historical **3**)
- Bounded access-recovery retries still eligible: **34**
- Dropped after three failed recovery passes (archived): **216**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **72**

## Worker lanes

### Worker A
- Current package: `worker-a-20261218T122720Z-d301afe79567`
- Assigned unresolved records: **36**
  1. `link:https://doi.org/10.1162/asep.a.1020` — South Korea's Economic Security Strategy
  2. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=caac45fc-f7cd-11f1-a9c0-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — REPORT FROM THE COMMISSION TO THE EUROPEAN PARLIAMENT AND THE COUNCIL pursuant to Article 4 of Regulation (EU) 2026/687 implementing the bilateral safeguard clauses of the EU-Mercosur Partnership Agreement and the EU-Mercosur Interim Trade Agreement for agricultural products - Publications Office of the EU
  3. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=b4443b0e-f7ce-11f1-a9c0-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — COMMISSION STAFF WORKING DOCUMENT Accompanying the document Report from the Commission to the European Parliament and to the Council pursuant to Article 4 of Regulation (EU) 2026/687 implementing the bilateral safeguard clauses of the EU-Mercosur Partnership Agreement and the EU-Mercosur Interim Trade Agreement for agricultural products - Publications Office of the EU
  4. `link:https://doi.org/10.1016/j.onehlt.2026.101705` — Economic and trade impacts of aflatoxin regulations: A comparative analysis of EU, US, China, Iran, and African standards
  5. `link:https://doi.org/10.1007/s10842-026-00491-y` — Reinterpreting EU State Aid Rules: Lessons from the EU Chips Act for Industrial Policy in Strategic Industries
  6. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=0b776eb5-f8a3-11f1-b38b-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — COUNCIL DECISION on the position to be taken on behalf of the European Union within the Partnership Council established by the Trade and Cooperation Agreement between the European Union and the European Atomic Energy Community, of the one part, and the United Kingdom of Great Britain and Northern Ireland, of the other part, on the application of accounting segregation to batteries for electrified vehicles and battery cells, battery modules and battery packs, and their main components, and on origin documents - Publications Office of the EU
  7. `link:https://egmontinstitute.be/putting-politics-back-into-geoeconomics/` — Putting Politics Back into Geoeconomics - Egmont Institute
  8. `link:https://doi.org/10.1186/s13731-026-00687-w` — Macro drivers of national innovation in Southeast Europe: a cross-country panel analysis
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261218T122728Z-a1f4c525a341`
- Assigned unresolved records: **4**
  1. `historical:id:12a21c7753f6a9c0` — Fiscal Integration in an Experimental Union: How Path‐Breaking Was the EU's Response to the COVID‐19 Pandemic?
  2. `link:https://doi.org/10.1177/17480485261511809` — Constructing Green Security: REPowerEU and the Securitization of EU Energy Transition Discourse — recovery attempt 2/3
  3. `link:https://doi.org/10.54648/eerr2026041` — The Cost of Unanimity — recovery attempt 2/3
  4. `historical:id:ce1f07bca35aac07` — Interdependence of the British economy: contribution to Brexit debate — recovery attempt 2/3

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
