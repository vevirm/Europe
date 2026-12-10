# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3754** (Main **1666** + Historical **2088**)
- Automatic queue still needing V2 verification: **73** (Main **39** + Historical **34**)
- Currently assigned to workers: **37** (Main **33** + Historical **4**)
- Bounded access-recovery retries still eligible: **26**
- Dropped after three failed recovery passes (archived): **214**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **36**

## Worker lanes

### Worker A
- Current package: `worker-a-20261210T113223Z-3ae5cdeb9ded`
- Assigned unresolved records: **17**
  1. `link:https://doi.org/10.1186/s41072-026-00269-9` — Commercial optionality in LNG trade and shipping: contract flexibility, portfolio reallocation and resilience under systemic disruption
  2. `link:https://doi.org/10.1016/j.erss.2026.105120` — Sharing is caring? Cross-border cost allocation as risk governance in the planned Denmark–Germany hydrogen interconnector
  3. `link:https://doi.org/10.1017/sus.2026.10109` — Reducing environmental impacts and increasing secondary supply through circular strategies for magnets in the EU
  4. `link:https://doi.org/10.1016/j.eap.2026.12.012` — Carbon Leakage under the EU Emissions Trading System: The Role of Carbon Pricing and Policy Interactions
  5. `link:https://doi.org/10.1177/01622439261493209` — The Ship, the Cap, and the Moon: Enacting Europe in Outer Space
  6. `link:https://doi.org/10.1080/10584609.2026.2763436` — A Taxonomy of Artificial Intelligence (AI) Systems: Classifying Functions, Approaches, Capabilities, and Explainability (FACE)
  7. `link:https://doi.org/10.1016/j.ijhydene.2026.158115` — A comparative life-cycle and techno-economic assessment of renewable hydrogen supply chains: Domestic production in Italy and imports from Oman
  8. `link:https://www.cer.eu/sites/default/files/JG_semiconductor_9.12.26_fin_0.pdf` — US-China tech rivalry: Europe in the crossfire?
  - … plus 9 more in the package manifest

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
