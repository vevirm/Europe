# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3758** (Main **1670** + Historical **2088**)
- Automatic queue still needing V2 verification: **69** (Main **35** + Historical **34**)
- Currently assigned to workers: **56** (Main **22** + Historical **34**)
- Bounded access-recovery retries still eligible: **26**
- Dropped after three failed recovery passes (archived): **214**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **13**

## Worker lanes

### Worker A
- Current package: `worker-a-20261210T115638Z-d8c78ee84afd`
- Assigned unresolved records: **36**
  1. `historical:id:97b12f2245e07cbd` — EU Foreign Subsidies Regulation in Its Third Year | CELIS
  2. `historical:id:5a319fd680bc9bac` — Foreign Investment in EU Defence: Screening and Autonomy
  3. `historical:id:0d5a85fcd3a8b362` — FDI Screening, FSR and EU Strategic Technologies | CELIS
  4. `historical:id:1069f799196fc1d7` — EU Economic Security and the Transatlantic Shift | CELIS
  5. `historical:id:e88d9b703e4d51b9` — Sovereign Wealth Funds, Pension Funds and FDI Screening
  6. `historical:id:6fd93abedddc8abd` — Investment Screening in EU Candidate Countries | CELIS
  7. `historical:id:0fb85dc648516671` — Investment Screening in Defence: Security and Openness
  8. `historical:id:af5c7c33ac2a7766` — Export Controls and Outbound Investment Screening | CELIS
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261209T192112Z-915d8488d91e`
- Assigned unresolved records: **20**
  1. `link:https://doi.org/10.1016/j.ets.2026.100080` — A logistics trilemma: Assessing transport infrastructure and route viability for Kazakh oil exports to Europe — recovery attempt 3/3
  2. `link:https://doi.org/10.15407/ingedu2026.59.336` — Agricultural machinery manufacturing in Ukraine’s national economy: historical stages, production structure and development factors — recovery attempt 3/3
  3. `link:https://news.google.com/rss/articles/CBMi2AFBVV95cUxNM3RXT2NwbXpKZnN6Mm9Ec2NHVnY2ZGV6anBsTkVRcDJDUGt0MDRVN2JpYU0wenFNNm5Cd0J0MEJXSkhCdWgwbUN2R003d0Z0NjFsR2JRbEJBWHdlYlhhdjhoT2tkLWJnaTFIeFYzRV9jV3ZLb2R1V2NsV0xRNGkwWGVORFJGdkhOS055ZmZJOEhjMi0yNllXM05VcU14V1JqUDB6ZXQwSThxSzU5WGhtU0x5ZHFWVkdMLWZNOGEwcUZMZk8wWV9aRW9rbUdOcnhQWXRTdldyanI?oc=5` — Chinese AI for Europe’s defense + When artificial intelligence becomes emotional comfort - Table.Briefings — recovery attempt 3/3
  4. `link:https://doi.org/10.15407/ingedu2026.59.219` — Building a war economy and military capability potential: historical parallels, contemporary global challenges and lessons from the war in Ukraine — recovery attempt 3/3
  5. `link:https://doi.org/10.1080/08039410.2026.2772318` — Global Gateway and Green Hydrogen in Latin America and the Caribbean: Between Green De-Risking and Industrial Cooperation — recovery attempt 3/3
  6. `link:https://doi.org/10.1080/23745118.2026.2762325` — Resource security and the European Union’s geopolitical strategy: energy diversification and critical raw materials — recovery attempt 3/3
  7. `link:https://news.google.com/rss/articles/CBMivwFBVV95cUxNWnlXaFhKWlJmZGh4QU5NYWEyNExtWm9rb3VRZTY2eU1KVlU0VGJnSHFMdUoyb2pDQ0k4Q25Ja0J0eUZTQjEyTTFWT01zVklkTVZzRGtWX2JRb29GQmk0NkhXSHEwb281Ym9iRlp0WWlXaGhsQmwyU05Ddzg1STllVFJOM25pb2VhVUNMbndaeUo5QXZnRkpLd3VxdjdJYXRLR3pxb0xDR3JJeWhuVW5fT09ndW4xU2RmdXYwdGptRQ?oc=5` — Europe’s de-risking dilemma + How China is winning over Africa’s youth - Table.Briefings — recovery attempt 3/3
  8. `link:https://doi.org/10.1002/aepp.70145` — The EU –Mercosur Free Trade Agreement: Productivity, Structural Change, and Deforestation in Brazil — recovery attempt 2/3
  - … plus 12 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
