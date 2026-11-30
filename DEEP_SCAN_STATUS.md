# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3475** (Main **1521** + Historical **1954**)
- Automatic queue still needing V2 verification: **104** (Main **21** + Historical **83**)
- Currently assigned to workers: **62** (Main **11** + Historical **51**)
- Bounded access-recovery retries still eligible: **20**
- Dropped after three failed recovery passes (archived): **204**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **42**

## Worker lanes

### Worker A
- Current package: `worker-a-20261130T121301Z-1f32dc2659ff`
- Assigned unresolved records: **44**
  1. `link:https://doi.org/10.2478/ie-2026-0039` — Green Transition, Energy and Economic Security: An Avoidable Dilemma
  2. `link:https://doi.org/10.2478/ie-2026-0032` — Tracking the EU Clean Industrialisation Process: A Focus on Batteries and Electric Vehicles
  3. `link:https://doi.org/10.1016/j.ssaho.2026.104039` — Socio-economic performance, the energy crisis, and trust in government: Evidence from the Russia–Ukraine conflict in Europe
  4. `link:https://doi.org/10.1111/jwip.70047` — Green trademarks as a tool for Greenwashing: Rethinking India's Legal framework for Sustainable claims
  5. `link:https://doi.org/10.1017/sus.2026.10078` — Deradicalizing transformations: how EU green transition neutralizes degrowth, justice, and decoloniality
  6. `link:https://doi.org/10.2478/ie-2026-0040` — Europe’s Twin Imperative: Securing Energy Supply While Advancing Climate Goals
  7. `link:https://wiiw.ac.at/publications-2-all-all-all-10-year-desc-0-.html` — wiiw Research Reports
  8. `link:https://news.google.com/rss/articles/CBMirgFBVV95cUxQSEMzTmtSVlJMOWcxZmprS0pkei0xOUtBbE1nX2pUYXNWVlJCaXY2YlREaUJKLTFmck1qN1FhOTZoRWpkYk1KMHdEbkhmTnFwUFVwNFd0c3p1UGR4YzI0eW9rVzNGS3ZGNXRYUThtcG1leFc1LXIwajZrMWVWWkpFZmhGMUMxSVR4VnV5Ulh4VHB5aV9EdkZmQnlubmR4NzhvZUdJdXdFd2lSemNYbGc?oc=5` — PODCAST: Netanyahu's power play, Spain election and Japan's data center backlash
  - … plus 36 more in the package manifest

### Worker B
- Current package: `worker-b-20261130T121316Z-3f0bc1228059`
- Assigned unresolved records: **18**
  1. `historical:id:732e290285677a0e` — Spreading ‘green’ infrastructural harm: mapping conflicts and socio-ecological disruptions within the European Union’s transnational energy grid
  2. `historical:id:fd83da8c2ebf0854` — A Key Development In M&A: Spanish FDI Screening – Law.com - CELIS Institute
  3. `historical:id:0ebea08e5d1969b8` — COVID-19 And The Global Tightening Of The FDI Screening – Government, Public Sector – India – Mondaq News Alerts - CELIS Institute
  4. `historical:id:407a8f8a6a8b6d72` — Extraterritorial sanctions with a Chinese trademark – CEPS
  5. `historical:id:bc9517e8003a53a8` — Extraterritorial sanctions on trade and investments and European responses – CEPS
  6. `historical:id:6b8e338dd530b038` — The EU-US Trade and Technology Council: Mapping the challenges and opportunities for transatlantic cooperation on trade, climate and digital
  7. `historical:id:bdf9f28667e9c030` — Russia’s destabilisation of Ukraine: A litmus test for transatlantic partners
  8. `historical:id:d9ef8873038a5e8c` — Requesting Trade Sanctions? The European Parliament and the Generalized Scheme of Preferences
  - … plus 10 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
