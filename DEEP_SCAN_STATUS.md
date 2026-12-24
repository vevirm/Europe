# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **4114** (Main **1921** + Historical **2193**)
- Automatic queue still needing V2 verification: **82** (Main **63** + Historical **19**)
- Currently assigned to workers: **46** (Main **39** + Historical **7**)
- Bounded access-recovery retries still eligible: **39**
- Dropped after three failed recovery passes (archived): **219**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **36**

## Worker lanes

### Worker A
- Current package: `worker-a-20261224T120924Z-929ec56768f7`
- Assigned unresolved records: **35**
  1. `link:https://defence-industry-space.ec.europa.eu/eu-defence-industry/eu-ukraine-export-and-defence-industrial-cooperation-knowledge-hub_en` — EU-Ukraine Export and Defence Industrial Cooperation Knowledge Hub
  2. `link:https://www.ispionline.it/en/publication/tradeai-a-global-upgrade-underway-255213` — Trade&AI: A Global Upgrade Underway | ISPI
  3. `link:https://doi.org/10.82088/iaicom2648` — Why Economic Security Must Be at the Heart of EU Enlargement
  4. `link:https://doi.org/10.1111/ecpo.70085` — Expansion Versus Diversion in Global Green Markets: Evidence From Green Industrial Policy Announcements
  5. `link:https://international-partnerships.ec.europa.eu/publications-library/final-evaluation-promove-comercio-unido-programme_en` — Final evaluation of the Promove Comercio Unido programme
  6. `link:https://doi.org/10.1111/soin.70076` — Assessing How European Women View Abortion Access Relative to Other Supports for Addressing Gender‐Based Violence
  7. `link:https://www.ispionline.it/en/publication/how-italians-see-the-world-findings-from-the-new-ispi-ipsos-doxa-survey-255811` — How Italians See the World: Findings from the New ISPI-IPSOS DOXA Survey | ISPI
  8. `link:https://doi.org/10.1002/sd.72045` — Russian Gas Dependence and Industrial Gas Price Adjustment After Europe's 2022 Energy Crisis: Evidence and Sustainability Trade‐Offs Across 24 EU Countries
  - … plus 27 more in the package manifest

### Worker B
- Current package: `worker-b-20261222T142554Z-9fdbc59fd82e`
- Assigned unresolved records: **11**
  1. `link:https://doi.org/10.1162/asep.a.1020` — South Korea's Economic Security Strategy — recovery attempt 3/3
  2. `link:https://doi.org/10.1016/j.enpol.2026.115769` — Energy solidarity and third-party access: EU gas and LNG security amid the geopolitics of the energy transition — recovery attempt 3/3
  3. `link:https://doi.org/10.1177/18681026261504469` — Narrating Digital Sovereignty: Strategic Narrative Contestation Between China's Digital Silk Road and the EU's De–risking AI Governance (2020–2025) — recovery attempt 2/3
  4. `link:https://doi.org/10.1515/cjss-2026-0017` — The 10th Anniversary of the China-Poland Comprehensive Strategic Partnership: Achievements, Challenges, and Prospects — recovery attempt 2/3
  5. `link:https://doi.org/10.1080/19436149.2026.2772685` — Recolonization Risks in Critical Minerals: China, Central Asia, and the Global South’s Responses — recovery attempt 2/3
  6. `link:https://doi.org/10.1080/23745118.2026.2778019` — The realist-normative divide: analyzing the geopolitical, economic, and security vectors of European Union-Pakistan relations amid domestic human rights regression — recovery attempt 2/3
  7. `link:https://doi.org/10.1163/22134514-bja10130` — Cybersecurity and Data Protection in the Age of IoT: A Comparative Legal Analysis in Jordan and the European Union — recovery attempt 2/3
  8. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=6776a2be-f7b7-11f1-a9c0-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Proposal for a Regulation of the European Parliament and of the Council on the European Union Agency for Cybersecurity (ENISA), the European cybersecurity certification framework, and ICT supply chain security and repealing Regulation (EU) 2019/881 (The Cybersecurity Act 2) Proposal for a Directive of the Europan Parliament and of the Council amending Directive (EU) 2022/2555 as regards simplification measures and alignment with the [Proposal for the Cybersecurity Act] - Information Note - Publications Office of the EU — recovery attempt 2/3
  - … plus 3 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
