# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3532** (Main **1531** + Historical **2001**)
- Automatic queue still needing V2 verification: **56** (Main **20** + Historical **36**)
- Currently assigned to workers: **46** (Main **15** + Historical **31**)
- Bounded access-recovery retries still eligible: **21**
- Dropped after three failed recovery passes (archived): **205**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **10**

## Worker lanes

### Worker A
- Current package: `worker-a-20261201T125730Z-4a3bf1c2a689`
- Assigned unresolved records: **36**
  1. `link:https://www.businesseurope.eu/wp-content/uploads/2026/11/2026-11-30-Joint-statement-November-2026_FINAL.pdf` — EU businesses call for swift signature and implementation of the EU-India Free Trade Agreement - Joint statement
  2. `link:https://doi.org/10.2478/ie-2026-0054` — Chips Act 2.0 – A Game Changer?
  3. `link:https://www.ceps.eu/ceps-publications/advancing-europe-geo-economically-both-internally-and-externally/` — Advancing Europe geo-economically, both internally and externally – CEPS
  4. `link:https://doi.org/10.2478/jles-2026-0015` — Agricultural Undertakings in Italian Insolvency Law: Substantive Classification, Borderline Activities and Restructuring Tools in a European Perspective
  5. `link:https://doi.org/10.1016/j.techsoc.2026.103525` — The effect of artificial intelligence and robotics on SME exports: Evidence from the EU countries
  6. `link:https://doi.org/10.1016/j.ets.2026.100080` — A logistics trilemma: Assessing transport infrastructure and route viability for Kazakh oil exports to Europe
  7. `link:https://www.ispionline.it/en/publication/the-e3s-paradox-with-iran-sanctions-without-diplomatic-power-253656` — The E3’s Paradox with Iran: Sanctions Without Diplomatic Power | ISPI
  8. `link:https://borderlex.net/2026/11/30/eu-defends-its-export-controls-as-us-chip-bill-looms/` — EU defends its export controls as US chip bill looms - Borderlex - European trade policy
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261201T125737Z-b6c04ce4c4f5`
- Assigned unresolved records: **10**
  1. `historical:id:708d852398036b32` — EU's quest for energy security - What role for the Energy Union?
  2. `link:https://www.bruegel.org/first-glance/moving-closer-eu-uk-economic-and-security-relationship` — Moving closer: the EU-UK economic and security relationship — recovery attempt 3/3
  3. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=b20bca19-e82f-11f1-b745-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Presidency Flash for the Working Party on Competitiveness and Growth (Internal Market) on 24-25 November 2026 - Publications Office of the EU — recovery attempt 3/3
  4. `link:https://news.google.com/rss/articles/CBMihAFBVV95cUxQbkF3U1dUMGY4ZkV6NDUtOUNQTXloME80UXFxTmg5cnd6c0ctRVhaQ25MZ1pzZHZSclZGWjN2WW1vNEZnZUlIamJMbWViZTM1WXF2VEltWFZEcVhvNVpISjhibm53Snc4NjNSZDhfb3BCMzAxcmtuZ3B2OGhndk9UbGVNYkc?oc=5` — European arms makers race to untangle supply chains from China and US — recovery attempt 3/3
  5. `historical:id:0533a12327b52abd` — Financing Europe’s satellite infrastructure — recovery attempt 3/3
  6. `historical:id:83e7094366642e32` — Belgium: two years of the new FDI screening regime – Global Competition Review - CELIS Institute — recovery attempt 2/3
  7. `historical:id:9992a36ef024056b` — Macroeconomic policy and governance — recovery attempt 3/3
  8. `historical:id:d8ef449c89b45ea0` — Global economy and trade policy — recovery attempt 3/3
  - … plus 2 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
