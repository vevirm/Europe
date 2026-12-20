# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3993** (Main **1847** + Historical **2146**)
- Automatic queue still needing V2 verification: **137** (Main **82** + Historical **55**)
- Currently assigned to workers: **65** (Main **55** + Historical **10**)
- Bounded access-recovery retries still eligible: **34**
- Dropped after three failed recovery passes (archived): **216**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **72**

## Worker lanes

### Worker A
- Current package: `worker-a-20261220T090415Z-11822dd2b4aa`
- Assigned unresolved records: **36**
  1. `link:https://data.consilium.europa.eu/doc/document/WK-18171-2026-INIT/en/pdf` — Handling and further distribution are under the sole responsibility of community members.
  2. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=e6cf5c4a-fac0-11f1-b38b-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Commission Implementing Regulation (EU) 2026/2819 of 17 December 2026 on the distribution of tariff quotas opened under Regulation (EU) 2026/1384 of the European Parliament and of the Council addressing the negative trade-related effects of global overcapacity on the Union steel market and amending Regulation (EU) 2020/2170, amending Commission Implementing Regulation (EU) 2026/1930 and repealing Commission Implementing Regulation (EU) 2026/1457 - Publications Office of the EU
  3. `link:https://doi.org/10.1177/18681026261504469` — Narrating Digital Sovereignty: Strategic Narrative Contestation Between China's Digital Silk Road and the EU's De–risking AI Governance (2020–2025)
  4. `link:https://doi.org/10.1515/cjss-2026-0017` — The 10th Anniversary of the China-Poland Comprehensive Strategic Partnership: Achievements, Challenges, and Prospects
  5. `link:https://ecfr.eu/publication/chips-cables-and-drones-how-taiwan-can-help-europe-reduce-its-reliance-on-china/` — Chips, cables and drones: How Taiwan can help Europe reduce its reliance on China – European Council on Foreign Relations
  6. `link:https://doi.org/10.1080/19436149.2026.2772685` — Recolonization Risks in Critical Minerals: China, Central Asia, and the Global South’s Responses
  7. `link:https://doi.org/10.1080/13563467.2026.2773450` — Transnational infrastructure projects and derisking in the Black Sea–Caspian region
  8. `link:https://doi.org/10.1080/26889277.2026.2764444` — Accelerated development of high-strength steels with a focus on supply chain resilience and global warming potential
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261220T090424Z-05e70bddfe25`
- Assigned unresolved records: **29**
  1. `link:https://data.consilium.europa.eu/doc/document/ST-15418-2026-INIT/en/pdf` — Changes in comparison to the third Presidency compromise text included in document 14387/26 are marked in bold for additions and in strikethrough for deletions.
  2. `link:https://doi.org/10.1016/j.ecmx.2026.102552` — Techno-economic assessment of green hydrogen production based on renewable energy: a comparative study of North Africa, North America, and Europe
  3. `link:https://doi.org/10.1177/0308518x261499187` — Safe bonds, risky debt? Covered bonds and the financialisation of housing in Sweden
  4. `link:https://news.google.com/rss/articles/CBMixwFBVV95cUxQLVZCb09ES2FGTVdwWTJ2UHZ4R1o5QmJjLVFXVWtzVlJVdGwxTjJVU0Q3aGlpcjNFXzZjZVVVdDJGZWlsQUhxeUI4MENmd2xzTkZMQnBtdUFJTEk4d3lVVkh0ZWJMODdFUGh3S3BRcGF5cTNGeGRYZDFTOUJONEZLOXhOQ2RzeXhKWjVLRlpNUl9iRHlSV19UUlNrbmcxWUVlb1RmbEdoWVZaVmpMX2RsU1dKR2ROakp4ZDZZaVFMSHVCZmJFN3A4?oc=5` — Former German chancellor Schroeder leaves Russian company board after EU sanctions
  5. `link:https://borderlex.net/2026/12/18/perspectives-theres-fresh-thinking-on-global-trade-rules-but-wheres-europe/` — Perspectives: There’s fresh thinking on global trade rules - but where’s Europe? - Borderlex - European trade policy
  6. `link:https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52026XG06671` — Notice for the attention of the data subjects to whom the restrictive measures provided for in Council Decision 2012/642/CFSP and Council Regulation (EC) No 765/2006 concerning restrictive measures in view of the situation in Belarus and the involvement of Belarus in the Russian aggression against Ukraine apply
  7. `link:https://news.google.com/rss/articles/CBMiwgFBVV95cUxNVWkxS3hiR2Z4ZWRmUWNyNE1PaVpQZDNyNDZsbHcyZ1NrTlc0a0s2ZEJwaGJCNHNHR0NobUhjNV9jTkNxV3lXSS1yLVMtSk14M2pNNFFzTmxCdy0tcFQ5WDVobTYzellVeUJJRkJsNVhodUdlUTJTXzg1RENLTGtrRDlZZExRREdxQ1hSV04tNElIaVZpUjZMS2ZUVFNtTFF2VXFDR2MxS2JmaENrd3pVUG1pajJSUkVDMlEtb2p6YU9hZw?oc=5` — EU lifts sanctions on Georgian oil refinery after it halted Russian imports
  8. `link:https://borderlex.net/2026/12/16/eu-india-sign-trade-deal-aim-for-summer-2027-start/` — EU, India sign trade deal, aim for summer 2027 start - Borderlex - European trade policy
  - … plus 21 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
