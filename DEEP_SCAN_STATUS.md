# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **4114** (Main **1921** + Historical **2193**)
- Automatic queue still needing V2 verification: **47** (Main **35** + Historical **12**)
- Currently assigned to workers: **47** (Main **35** + Historical **12**)
- Bounded access-recovery retries still eligible: **39**
- Dropped after three failed recovery passes (archived): **219**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **0**

## Worker lanes

### Worker A
- Current package: `worker-a-20261222T142549Z-5291e62485b4`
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
