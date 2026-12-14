# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3758** (Main **1670** + Historical **2088**)
- Automatic queue still needing V2 verification: **190** (Main **118** + Historical **72**)
- Currently assigned to workers: **72** (Main **72** + Historical **0**)
- Bounded access-recovery retries still eligible: **27**
- Dropped after three failed recovery passes (archived): **214**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **118**

## Worker lanes

### Worker A
- Current package: `worker-a-20261214T073212Z-97c9e22d2e35`
- Assigned unresolved records: **36**
  1. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=8a2ef881-f4e8-11f1-a9c0-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Working Party on Competitiveness and Growth (Public Procurement) - Publications Office of the EU
  2. `link:https://data.consilium.europa.eu/doc/document/WK-16154-2026-ADD-2/en/pdf` — Handling and further distribution are under the sole responsibility of community members.
  3. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=d5da6fcc-ee51-11f1-a9c0-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — COMMISSION STAFF WORKING DOCUMENT IMPACT ASSESSMENT REPORT Accompanying the document Proposal for a REGULATION OF THE EUROPEAN PARLIAMENT AND OF THE COUNCIL on strengthening energy security in the electricity and gas sectors, amending Regulations (EU) 2019/942 and (EU) 2024/1789, and repealing Regulations (EU) 2017/1938 and (EU) 2019/941 - Publications Office of the EU
  4. `link:https://doi.org/10.82088/iaidoc2604` — The Reshaping of the European Economic Sovereignty
  5. `link:https://institutdelors.eu/content/uploads/2026/09/R133-A_Franco-German_Agenda_for_European-Economic_Security_Fabry_Kohler-Suzuki_EN_DIGITAL_VERSION.pdf` — A Franco-German Agenda for European Economic Security - Institut Jacques Delors
  6. `link:https://doi.org/10.69473/iasr.2026.29.3.229` — The European Union-New Zealand Free Trade Agreement: The Inclusion of Normative Provisions in a Like-Minded Partnership
  7. `link:https://doi.org/10.82088/iaip2615` — A European Industrial Policy for Strategic Autonomy
  8. `link:https://www.bruegel.org/sites/default/files/2026-12/PB%2024%202026_0.pdf` — How to ensure European energy security beyond the current crisis
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261214T073222Z-ab2dddba19ac`
- Assigned unresolved records: **36**
  1. `link:https://doi.org/10.1016/j.egyr.2026.109975` — Green hydrogen uptake in the European Union: Enablers, barriers, and pathways
  2. `link:https://doi.org/10.1016/j.jclepro.2026.149947` — Assessing microplastic fibre emission potential in Europe's textile waste trade
  3. `link:https://www.iss.europa.eu/sites/default/files/2026-07/2026-07%20Autonomy%20through%20partnerships.pdf` — Autonomy through partnerships: Charting the EU's global digital engagement
  4. `link:https://doi.org/10.1016/j.iref.2026.106207` — Time-varying transmission of exogenous and endogenous crises among US, EU, and MENA region
  5. `link:https://doi.org/10.1093/jaenfo/jnag025` — Between cooperation and coercion: ex post enforcement, market investigation tools, and digital regulation in the EU, UK, and Germany
  6. `link:https://doi.org/10.82088/iaip2619` — Squaring the Circle: Integrating Climate and Trade Policies in Italy
  7. `link:https://www.bruegel.org/external-publication/nato-military-capabilities-and-russian-threat-difference-differences-analysis` — NATO military capabilities and the Russian threat: A difference-in-differences analysis of the 2014 Russian invasion
  8. `link:https://data.consilium.europa.eu/doc/document/ST-14866-2026-INIT/en/pdf` — 14866/26 2 LIFE.5 LIMITE EN The text is as it appears in the Biotech Act (2025/0406) incorporating all changes made by the IE
  - … plus 28 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
