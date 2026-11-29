# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3414** (Main **1488** + Historical **1926**)
- Automatic queue still needing V2 verification: **139** (Main **45** + Historical **94**)
- Currently assigned to workers: **72** (Main **40** + Historical **32**)
- Bounded access-recovery retries still eligible: **11**
- Dropped after three failed recovery passes (archived): **204**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **67**

## Worker lanes

### Worker A
- Current package: `worker-a-20261129T114004Z-8735a8947212`
- Assigned unresolved records: **36**
  1. `link:https://economy-finance.ec.europa.eu/publications/who-finances-whom-europe-revamped-finflows-coherent-dataset-domestic-and-cross-border-financial_en` — Who Finances Whom in Europe? The Revamped Finflows: A Coherent Dataset on Domestic and Cross Border Financial Investment Stocks and Flows
  2. `link:https://doi.org/10.1007/s43681-026-01538-w` — Algorithmic equity and digital jurisprudence: contestable AI, cybersecurity, and blockchain evidence in contemporary justice systems
  3. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=367eefb5-e9a5-11f1-b745-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Preparation of the Competitiveness Council (Internal Market, Industry, Research, and Space) on 3 December 2026: Regulation on accelerating industrial capacity and decarbonisation (Industrial Accelerator Act) - Policy debate - Publications Office of the EU
  4. `link:https://doi.org/10.1016/j.sciaf.2026.e03765` — Do droughts cross borders? Climate-induced agricultural import demand and deforestation leakage
  5. `link:https://www.ispionline.it/en/publication/after-the-dust-settles-rethinking-the-mena-region-252082` — MED 2026: What Lies Ahead for Mediterranean Security? | ISPI
  6. `link:https://data.consilium.europa.eu/doc/document/ST-16058-2026-INIT/en/pdf` — 16058/26 2 ANNEX COMPET.1 EN ANNEX Industrial Accelerator Act: Strengthening Europe’s Resilience Time is of the essence for European industry.
  7. `link:https://doi.org/10.1016/j.inteco.2026.100765` — Trade and Climate Policy Interactions: The Case of an EU-India FTA and a Carbon Border Adjustment Mechanism
  8. `link:https://doi.org/10.1177/22779779261505227` — Implementing Corporate Sustainability Due Diligence Within the Governance Practices of Finnish State-owned Enterprises
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261129T114013Z-8ab995065450`
- Assigned unresolved records: **36**
  1. `link:https://defence-industry-space.ec.europa.eu/battleverses-first-open-cascade-call-attracts-over-400-proposals-across-europe-2026-11-27_en` — BATTLEVERSE's first open cascade call attracts over 400 proposals from across Europe
  2. `link:https://cordis.europa.eu/article/id/468814-holistic-digital-ecosystems-for-more-sustainable-mining` — Holistic digital ecosystems for more sustainable mining
  3. `historical:id:abc19d04b889dc2e` — Chinese investment rises to 7-year high - Chinese FDI in Europe: 2025 Update
  4. `historical:id:5264b9f2ebc43272` — Beyond Tariffs & Subsidies - How China's EV Dominance is Shaping EU Trade Strategy - Egmont Institute
  5. `historical:id:7e526e8f00e2e882` — Trade and economic security - Institut Jacques Delors
  6. `historical:id:a9043a5474b2421a` — CELIS Update on Investment Screening and Economic Security – April 2026 - CELIS Institute
  7. `historical:id:9e77e71468b556a9` — Can – and should – the EU align with US economic security policy? - CELIS Institute
  8. `historical:id:246694f29b67a566` — The Public Procurement Act: How Economic Security Considerations and Industrial Policy Increasingly Shape EU Procurement Law - CELIS Institute
  - … plus 28 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
