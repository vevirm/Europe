# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **4246** (Main **2021** + Historical **2225**)
- Automatic queue still needing V2 verification: **43** (Main **30** + Historical **13**)
- Currently assigned to workers: **40** (Main **28** + Historical **12**)
- Bounded access-recovery retries still eligible: **7**
- Dropped after three failed recovery passes (archived): **223**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **3**

## Worker lanes

### Worker A
- Current package: `worker-a-20261231T161859Z-f9544cfd2518`
- Assigned unresolved records: **36**
  1. `link:https://doi.org/10.1080/23738871.2026.2765655` — Securing the European Union’s critical infrastructure from cyber attack: dual-use technologies and the EU’s quest for strategic autonomy
  2. `link:https://doi.org/10.1080/23745118.2026.2785736` — The European Union in US–China technology competition: asymmetric interdependence in semiconductors and critical raw materials
  3. `link:https://doi.org/10.54503/3045-3216.2026.3-50` — Competitiveness In Transition: Geopolitics Versus Geoeconomics
  4. `link:https://doi.org/10.1111/eulj.70035` — Rearming Europe Through Industry Consolidation: Is the EU Merger Control Ready?
  5. `link:https://doi.org/10.1177/00084298261507600` — Protecting places of worship in Canada: Lessons from the European Union
  6. `link:https://doi.org/10.1021/acs.oprd.6c00025` — Considerations for Recycling of Acetonitrile in Oligonucleotide Synthesis
  7. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=2ae22974-f3b9-11f1-a9c0-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Judgment of the General Court (Fourth Chamber, sitting with five Judges) of 9 December 2026. - Publications Office of the EU
  8. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=13c35d10-f2ec-11f1-a9c0-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — REPORT FROM THE COMMISSION TO THE COUNCIL AND THE EUROPEAN PARLIAMENT on the indicative projections of the annual consumption of critical raw materials in 2030, 2040 and 2050, and indicative benchmarks for extraction and processing per strategic raw material for 2030 pursuant to Article 44(1) of the Critical Raw Materials Act - Publications Office of the EU
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261231T161916Z-c9f733b09ac7`
- Assigned unresolved records: **4**
  1. `historical:id:fba85a9a28d7956e` — Research data policy
  2. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=6776a2be-f7b7-11f1-a9c0-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Proposal for a Regulation of the European Parliament and of the Council on the European Union Agency for Cybersecurity (ENISA), the European cybersecurity certification framework, and ICT supply chain security and repealing Regulation (EU) 2019/881 (The Cybersecurity Act 2) Proposal for a Directive of the Europan Parliament and of the Council amending Directive (EU) 2022/2555 as regards simplification measures and alignment with the [Proposal for the Cybersecurity Act] - Information Note - Publications Office of the EU — recovery attempt 3/3
  3. `link:https://doi.org/10.1177/09749284261508604` — Colonial Legacies in Africa–Europe Trade and the Eurocentric Bias of International Law — recovery attempt 2/3
  4. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=98e25a4c-fe17-11f1-b38b-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Working Party on Competitiveness and Growth (Public Procurement) on 9 and 10 December 2026 - Presentation by the Presidency and the forthcoming LT Presidency - Publications Office of the EU — recovery attempt 2/3

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
