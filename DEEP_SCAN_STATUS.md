# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3791** (Main **1703** + Historical **2088**)
- Automatic queue still needing V2 verification: **157** (Main **85** + Historical **72**)
- Currently assigned to workers: **72** (Main **27** + Historical **45**)
- Bounded access-recovery retries still eligible: **30**
- Dropped after three failed recovery passes (archived): **214**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **85**

## Worker lanes

### Worker A
- Current package: `worker-a-20261214T091325Z-508321270b5a`
- Assigned unresolved records: **36**
  1. `link:https://news.google.com/rss/articles/CBMi8AFBVV95cUxQbDRzTHZGaFhaVENNUlQzVUVFRXNBcm9EUGxRbTlyVzA2ZTdaU3BHaW1PaHhuOFhINm5zdXNQaU1oMDlYR2JkSzA4U1c3UnpwdWQxLTFzNXJsVUcxdU9vT19TQk5XNmpBc2dKTjQwaTV0czNIenU2Y0pTYllIeWh1ZXNYODctd05tZjdvWlVuMnc4Ylhsa1dLOU5Sbk9CekJuRTQxOGNmbGFJMFY0bUdKMkwtQXkyWFNoZEluVVVQUUl6c1Zjb2pWMEFFa3pOS2F6SlZIa21KTDVEUnB1d1NZQnExdk02VFBfTENYWXEzQkY?oc=5` — Methane regulation: Council greenlights updated import rules to safeguard security of supply - Council, European Union
  2. `link:https://news.google.com/rss/articles/CBMivAFBVV95cUxQQWpUc1d5cTVjUHVmREtISnljMGNIc3FDR2wzUE5xYmlHS1ZSbUFVRVVNMVhEajlmejRERkdmdS0zSkh5OTNwRUR3X094M2haY2ExRng2czRKMVlFSEwyNlpVNkpTN3hSb01pZkxqTGFEVDFuaHlkSHAxNS1DUjloYi1Hak14aEZPQUtYN2ExRUlUSXVsNWdNSHBtQ0ZRNkxaYXUtbmJtVkdBb0RVVGZuM1lZWXJ1N3lnODFIMg?oc=5` — Ford Otosan CEO says Turkey could consider retaliation over EU's Made in Europe rules
  3. `link:https://borderlex.net/2026/12/08/textile-makers-demand-rebalancing-mechanism-as-chinese-imports-soar/` — Textile makers demand ‘rebalancing mechanism’ as Chinese imports soar - Borderlex - European trade policy
  4. `link:https://news.google.com/rss/articles/CBMi3wFBVV95cUxQTjh0Zk9pZUtoTENuOHFaOXJkWkQ5cl9YYXNSck53UklCWFU2VlVEeUt2TUk0V2FkWGZVVVBFZFVQamgxRUJQaTNoYlBoaTFjX2xZT3ZOOHdLY2FIcFNEMnRZQmxPZG1rdkQtTzBjNTM1SGRZclJoSVNrS3F0X1N6UVNBblJ0ZmMwN1VieF9tbEhEVFZVMDVUcU0tVzF0bTRpN2g0U2ZybVFCM1lWUGk4QVJ4X0FBNEZVdjFZR0VDLTdrODBqR3JobUtfVzJwbVFnLXBpcXhnOWJCVXc3MnFn?oc=5` — This WEEK: Diplomats seek EU-budget and Russia-sanctions deals, as far-right leaders flex power in Rome and Magdeburg
  5. `link:https://news.google.com/rss/articles/CBMib0FVX3lxTE5BTzJRa1ZianNpRnJBcmJpTncyTW9YTThYVURacV8xa2I1bWd4bkMzblhOWFdIX1VDQ3BVNmo3MUVEeGZHSnI4MGR3S2xzOGFQYzVmNm1QblgwVzNucHRWYTRid1p6Q2NGVDFMQWF5QQ?oc=5` — Competitiveness Council (Research and space), 4 December 2026 - Council, European Union
  6. `link:https://borderlex.net/2026/12/01/exclusive-panama-offers-to-be-reserve-host-for-2028-wto-ministerial/` — Exclusive: Panama offers to be reserve host for 2028 WTO ministerial - Borderlex - European trade policy
  7. `link:https://borderlex.net/2026/12/01/wto-members-warn-eu-over-pesticide-limits-on-imported-food/` — WTO members warn EU over pesticide limits on imported food - Borderlex - European trade policy
  8. `link:https://op.europa.eu/en/publication-detail/-/publication/da3417e3-ed36-11f1-b745-01aa75ed71a1/language-en` — The political foundations of industrial policy - Publications Office of the EU
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261214T091329Z-1fcf6de065f6`
- Assigned unresolved records: **36**
  1. `historical:id:24ed348a6dbd75ff` — Energy Security and Investment Screening in the EU | CELIS
  2. `historical:id:312d86df3de544d1` — Investment Screening & Economic Security: October 2025
  3. `historical:id:bbd0997476ae0ca9` — Investment Screening & Economic Security: September 2025
  4. `historical:id:01563ddaca6b0b8d` — Stakeholder Perspectives on EU Regulatory Frameworks: Navigating Critical Raw Materials, Battery Innovation, and Recycling Challenges
  5. `historical:id:dd6c03c95f7a7f3d` — Legal Research Programme
  6. `historical:id:14e2bc72e3df039c` — Turning the Tide: Towards Open Economic Security - Ten Reflections
  7. `historical:id:16ef4775fc61fa78` — Towards a European economic security model
  8. `historical:id:a83bcb05b3208d69` — The economics of economic security
  - … plus 28 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
