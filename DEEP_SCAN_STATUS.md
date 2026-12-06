# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3656** (Main **1602** + Historical **2054**)
- Automatic queue still needing V2 verification: **83** (Main **44** + Historical **39**)
- Currently assigned to workers: **47** (Main **38** + Historical **9**)
- Bounded access-recovery retries still eligible: **31**
- Dropped after three failed recovery passes (archived): **213**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **36**

## Worker lanes

### Worker A
- Current package: `worker-a-20261206T081932Z-5ef0b485283c`
- Assigned unresolved records: **22**
  1. `link:https://doi.org/10.1093/cjres/rsag046` — The strategic autonomy paradox: reshored dependence and uneven regional recoupling in Europe’s battery industry
  2. `link:https://doi.org/10.1002/waf2.70103` — The Architecture of a Post‐American Security Order in Europe: NATO's Existential Crisis and the Case for Strategic Autonomy
  3. `link:https://doi.org/10.1093/isagsq/ksag157` — The Quantum Race Imaginary: A Comparative Study of the EU, the US, and Australia
  4. `link:https://doi.org/10.1080/00396338.2026.2751332` — Greece and Israel’s Pragmatic Strategic Partnership
  5. `link:https://doi.org/10.1111/jcms.70209` — Securitisation of EU–China Relations? China's Interpretation of the EU's Post‐Ukraine Security Turn and Its Policy Implications
  6. `link:https://doi.org/10.1002/aepp.70145` — The EU –Mercosur Free Trade Agreement: Productivity, Structural Change, and Deforestation in Brazil
  7. `link:https://doi.org/10.2196/103202` — Cybersecurity-Related Standards for Connected Medical Devices in the European Union: Systematic Review
  8. `link:https://doi.org/10.1371/journal.pone.0363321` — CO2 emission responses to Russian gas supply curtailments in four major European economies: A descriptive comparison
  - … plus 14 more in the package manifest

### Worker B
- Current package: `worker-b-20261205T131742Z-967f081c14c4`
- Assigned unresolved records: **25**
  1. `link:https://doi.org/10.1016/j.ets.2026.100080` — A logistics trilemma: Assessing transport infrastructure and route viability for Kazakh oil exports to Europe — recovery attempt 2/3
  2. `link:https://borderlex.net/2026/11/30/eu-countries-eye-next-china-sectors-before-hybrid-safeguard/` — EU countries eye next China sectors before hybrid safeguard - Borderlex - European trade policy — recovery attempt 2/3
  3. `link:https://doi.org/10.15407/ingedu2026.59.336` — Agricultural machinery manufacturing in Ukraine’s national economy: historical stages, production structure and development factors — recovery attempt 2/3
  4. `link:https://news.google.com/rss/articles/CBMi2AFBVV95cUxNM3RXT2NwbXpKZnN6Mm9Ec2NHVnY2ZGV6anBsTkVRcDJDUGt0MDRVN2JpYU0wenFNNm5Cd0J0MEJXSkhCdWgwbUN2R003d0Z0NjFsR2JRbEJBWHdlYlhhdjhoT2tkLWJnaTFIeFYzRV9jV3ZLb2R1V2NsV0xRNGkwWGVORFJGdkhOS055ZmZJOEhjMi0yNllXM05VcU14V1JqUDB6ZXQwSThxSzU5WGhtU0x5ZHFWVkdMLWZNOGEwcUZMZk8wWV9aRW9rbUdOcnhQWXRTdldyanI?oc=5` — Chinese AI for Europe’s defense + When artificial intelligence becomes emotional comfort - Table.Briefings — recovery attempt 2/3
  5. `link:https://news.google.com/rss/articles/CBMihAFBVV95cUxNd1J2cWZuSlBORDh0TUp5YTc5em5zV2RxQTN1MGpVT0wxemR0NFlmclVkNVVXeTdXTENEVWFsMTU3eThUQVZNWmo0c3BhSzR6anhNN0FYVFhCdjFSeVdLbWV5U1Z0aVc3MTdKU2owT3dSOVR2Y0VPdzFia3huNWRQUDliZkc?oc=5` — France threatens to oppose ‘Made in Europe’ deal over inclusion of Japan and South Korea — recovery attempt 2/3
  6. `historical:id:83e7094366642e32` — Belgium: two years of the new FDI screening regime – Global Competition Review - CELIS Institute — recovery attempt 3/3
  7. `historical:id:3cb518406d952852` — EU FDI screening database would speed up national reviews, official says – Global Competition Review - CELIS Institute — recovery attempt 3/3
  8. `historical:id:252dd5e932ab753a` — EU unveils proposed reforms to FDI screening regime – Global Competition Review - CELIS Institute — recovery attempt 3/3
  - … plus 17 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
