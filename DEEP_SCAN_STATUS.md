# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3706** (Main **1642** + Historical **2064**)
- Automatic queue still needing V2 verification: **68** (Main **25** + Historical **43**)
- Currently assigned to workers: **17** (Main **8** + Historical **9**)
- Bounded access-recovery retries still eligible: **22**
- Dropped after three failed recovery passes (archived): **214**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **51**

## Worker lanes

### Worker A
- Current package: `worker-a-20261208T120357Z-8b8a10d80034`
- Assigned unresolved records: **16**
  1. `link:https://doi.org/10.1177/30497531261508109` — SME competitiveness in Europe: What can be done?
  2. `link:https://doi.org/10.47743/saeb-2026-0042` — Energy Poverty and Socioeconomic Risk as Determinants of Youth Labour Market Exclusion in the European Union
  3. `link:https://data.consilium.europa.eu/doc/document/ST-16578-2026-INIT/en/pdf` — 16578/26 2 TREE.1.A EN In parallel, the Commission proposed a targeted amen
  4. `link:https://globaltradealert.org/reports/Europes-price-floor-could-rescue-Chinas-weakest-carmakers/#note-33` — Europe's price floor could rescue China's weakest carmakers - Global Trade Alert
  5. `link:https://www.businesseurope.eu/publications/businesseurope-reaction-to-the-publication-of-the-new-merger-guidelines/` — BusinessEurope reaction to the publication of the new Merger Guidelines
  6. `link:https://news.google.com/rss/articles/CBMioAFBVV95cUxQX1pzVldGVXNlLV9QeGctZXdxSzNvc0Z1eUlCbW44YjZmQUVXdkRWM21ZSjVRTmVST245MDk1SUNRNXZtNzBxYllrb0k1YkhBWEozdmFNZzZpaHItNlNpTnAyQUI5Vm5sUlZDanBORXBWekdadS1acGREWldWOTBXQnJpbjFrMXROWnc2eEFobllkMHd5elNvVGlfYzJydndL?oc=5` — EU to slash exports on critical minerals, scrap metal in bid to tackle Chinese dependence
  7. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=98b90063-ee3e-11f1-a9c0-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — AOB for the meeting of the Competitiveness Council of 03 December 2026: Advocating for stronger REACH enforcement in the context of the proposed REACH restriction on PFAS - Information from France - Publications Office of the EU
  8. `historical:id:842377e3101a1cf8` — Challenges and prospects of a transatlantic free trade area - Institut Jacques Delors
  - … plus 8 more in the package manifest

### Worker B
- Current package: `worker-b-20261208T120402Z-117b6c32abe6`
- Assigned unresolved records: **1**
  1. `link:https://news.google.com/rss/articles/CBMitAFBVV95cUxOY3MzbUxMXzRqQVltM3gwMUg3c2JuOEhXU1V6djBCTHFuNHZaQ3dNMDBlb01vR2dLZVhmQmpXZnM5OFJmUGt2ZTVWalpoRlBCMnVQc0JIdzl5WER1SFRQWTFBMHdKNkFMWFR3SnNadHJTMmRGdkhDUlN1enJrNkhoYzNmMXZFWTZaU1VWRGtrbmFVMnlIUzBoUFBxemE3UTJfdXczNXIyS2lhRk1RLWltRXNsaXc?oc=5` — EDP Eyes European Growth But Warns About Grid Bottleneck Threat — recovery attempt 2/3

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
