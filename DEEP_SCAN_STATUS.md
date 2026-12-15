# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3825** (Main **1737** + Historical **2088**)
- Automatic queue still needing V2 verification: **141** (Main **62** + Historical **79**)
- Currently assigned to workers: **72** (Main **38** + Historical **34**)
- Bounded access-recovery retries still eligible: **31**
- Dropped after three failed recovery passes (archived): **214**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **69**

## Worker lanes

### Worker A
- Current package: `worker-a-20261215T134522Z-6df41817a723`
- Assigned unresolved records: **36**
  1. `link:https://cdn.ceps.eu/2026/12/2026-19-ERCC-EU-Korea-nuclear-energy-no1-formatted.pdf` — Licensed to build? EU-Korea nuclear industry cooperation between the Westinghouse settlement and Made in Europe – CEPS
  2. `link:https://doi.org/10.82088/iaip2613` — When the Rules No Longer Rule: The EU and Canada’s Responses to Trump’s Tariffs
  3. `link:https://doi.org/10.1016/j.resconrec.2026.109148` — Critical raw material risks in advanced photovoltaic technologies and free-space luminescent solar concentrators: An integrated life-cycle and geopolitical assessment
  4. `link:https://doi.org/10.1080/09662839.2026.2774116` — Moving the goalposts: NATO burden-sharing and the politics of the GDP-based spending target
  5. `link:https://doi.org/10.2478/zireb-2026-0021` — The “Green Shield” Paradox and Imported Fossilflation: Asymmetric Deindustrialisation in the European LNG Crisis
  6. `link:https://www.businesseurope.eu/wp-content/uploads/2026/12/2026-12-14_Employers-Sanctions-Directive_Joint-Employers-Statement_FINAL.pdf` — Social partners hearing on the evaluation of the employers sanctions directive – Employers’ views
  7. `link:https://wiiw.ac.at/focus-of-the-month-a-deepening-storm-russia-s-war-in-ukraine-dlp-7817.pdf` — Monthly Report No. 12/2026 (publication)
  8. `link:https://doi.org/10.1016/j.enpol.2026.115751` — Socio-economic implications of South Africa's transition to renewable energy: A just transition perspective
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261215T134529Z-d69571932ae7`
- Assigned unresolved records: **36**
  1. `historical:id:4a325c58a5a1ca26` — EU Geoeconomics: A Framework for Analyzing Bilateral Relations in the European Union
  2. `historical:id:2692e258b53988a0` — Interregionalism in Transnational Interest Networks: Euro-Asian Civil Society and the EU–ASEAN Free Trade Agreement
  3. `historical:id:d5dc22ef3024cffa` — The service sector in the free-trade agreement between the EU and Singapore: closing the gap between policy and business realities
  4. `historical:id:ed8dbff1f3863631` — A case of failed interregionalism? Analyzing the EU-ASEAN free trade agreement negotiations
  5. `historical:id:c092dca68ced5395` — The tables have turned on the European Commission: the changing nature of the pre-negotiation phase in EU bilateral trade agreements
  6. `historical:id:7e9847c291f3bd7c` — Asymmetric industrial energy prices and international trade
  7. `historical:id:c6d220b808f5d74d` — Unleashing the potential of EU-India cooperation beyond the Free Trade Agreement
  8. `historical:id:62ad7dcc0440979a` — The future of EU economic security lies beyond the G7
  - … plus 28 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
