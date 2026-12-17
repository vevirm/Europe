# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3894** (Main **1772** + Historical **2122**)
- Automatic queue still needing V2 verification: **137** (Main **70** + Historical **67**)
- Currently assigned to workers: **67** (Main **45** + Historical **22**)
- Bounded access-recovery retries still eligible: **29**
- Dropped after three failed recovery passes (archived): **216**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **70**

## Worker lanes

### Worker A
- Current package: `worker-a-20261217T103449Z-314f7f8ee36b`
- Assigned unresolved records: **36**
  1. `link:https://egmontinstitute.be/app/uploads/2026/12/Mouctar-Bah_Policy_Brief_425.pdf?type=pdf` — Africa Policy Briefs Archives - Egmont Institute
  2. `link:https://doi.org/10.54648/eerr2026036` — EU Strategic Autonomy in Security and Defence: Political and Legal Aspects
  3. `link:https://doi.org/10.1016/j.jdec.2026.11.002` — Implementing blockchain for supply chain resilience: Challenges and insights from European business organisations
  4. `link:https://doi.org/10.1016/j.clsr.2026.106381` — Cloud sovereignty and contestability: what role for the EU Digital Markets Act and the Data Act?
  5. `link:https://ecfr.eu/wp-content/uploads/2026/12/Mightier-than-the-sword-The-EU8217s-legal-armoury-against-US-tech-coercion-v2.pdf` — Mightier than the sword: The EU’s legal armoury against US tech coercion – European Council on Foreign Relations
  6. `link:https://cdn.ceps.eu/2026/12/2026-20-ERCC-EU-Korea-energy-cooperation-no2-formatted.pdf` — Nuclear power in Korea’s evolving electricity system and market – CEPS
  7. `link:https://www.atlanticcouncil.org/in-depth-research-reports/issue-brief/a-practical-agenda-for-us-brazil-trade-and-investment-beyond-tariffs/` — A practical agenda for US-Brazil trade and investment—beyond tariffs
  8. `link:https://doi.org/10.1080/19436149.2026.2770307` — Cyprus at the Crossroads: Political Equality, Israeli Strategy, and the Securitization of the Eastern Mediterranean
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261217T103500Z-836603c203e3`
- Assigned unresolved records: **31**
  1. `link:https://news.google.com/rss/articles/CBMiswFBVV95cUxORmhXdTUwNUdvVl8xaEhJUTFoaTFJQktxdnZaUG82Vzh1TWx5MEpNcF96YjZ2dndYd3ZLZHhrQkNpZEtBVXJSb0JaUmVxZVNXWF8yekpqenpjMTRpWm9UQktMVlZ1QWs2c1N4S1J0bGxqUm9neDJWUzg1YVR0NHY0VENYNVV5M2dqdU5Sc0puNFM4eklBU1hIaUU3VFpER2RDYkRzdkMyZ1hEN3ZFQUFlVlJBbw?oc=5` — Terma Buys Satellite Maker to Tap Europe’s Military Space Push
  2. `link:https://borderlex.net/2026/12/14/week-ahead-eu-and-india-south-east-asia-us-grilling-in-geneva-uk-trade-policy/` — Week Ahead: EU and India, South East Asia, US grilling in Geneva, UK trade policy - Borderlex - European trade policy
  3. `link:https://news.google.com/rss/articles/CBMirgFBVV95cUxNZzdvOHBjTkgxT1Y5bE1STXNLYVhVTUpRNzB1dUNyeExUSEQtX0lSajhWcFVvWVRSRGc1WDdzbFZ4NmdtemxmSmdVcl80aVhhVjdGZW13NkJna09OcEhXY0pWdlh0ejdhUjNjMjZsRTMyTElqc21BSHhhRG0tclpIcU5GSWNvOHVfem1Ja1BFZTAyLUYzcUFkbm91QVQ4eW1kb0JXN3NwNGZrbTY2YXc?oc=5` — EU and India Sign Trade Agreement in Shift Away From Trump
  4. `link:https://news.google.com/rss/articles/CBMihAFBVV95cUxQNGNWOUpQcnN5MXZoNFUtaTY0YnpNcTNqYklUdVl5VnVuOGdmTmxqS3ZYaGo2TWw4ODU2SzJHUGVMWEJTOUJZWnRTQnlKem1hUVVMOFdpdE5ENGxVV1NTOW9OQzZ6NktTXzBfSEVoOVpMSnJha1lDVmpaVmFocGdibmQteTI?oc=5` — Turkey threatens retaliation against ‘Made in Europe’ rules
  5. `link:https://news.google.com/rss/articles/CBMixgFBVV95cUxNbkpEV3hCcTFmaTBkc1Z5c0VpRHJwOHRTRXA4Q0dEMWxHem1MT3pHTHN5eFBIMVNydExhUEhGR0Z6b0M1R3NLNWhRQUdBbzA5RlFzbnpEZ2JvQTRXRnczMmt4czd5QjBpXzJFNFc4b3lqUDB0QTNheWxKNHRJTjJfbzh0am05YnI5OExpbW1JZTU2Z1hMREFPYWJQLVNaeS0taTlkVUF1UFNDUTB1Z01vYkZPemlCYVBQR0Y1em9QeDY2RXhnU0E?oc=5` — Trump and Xi pushed EU and India closer: Who wins from their trade deal and what’s left unresolved?
  6. `link:https://defence-industry-space.ec.europa.eu/latvia-lithuania-and-romania-receive-payments-worth-over-eur21-billion-under-safe-instrument-2026-12-15_en` — Latvia, Lithuania, and Romania receive payments worth over €2.1 billion under SAFE instrument
  7. `link:https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52026XG06588` — Notice for the attention of the persons and entity subject to the restrictive measures provided for in Council Decision (CFSP) 2019/797, as amended by Council Decision (CFSP) 2026/2747, and in Council Regulation (EU) 2019/796, as implemented by Council Implementing Regulation (EU) 2026/2748 concerning restrictive measures against cyber-attacks threatening the Union or its Member States
  8. `link:https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52026XG06590` — Notice for the attention of the data subjects to whom the restrictive measures provided for in Council Decision 2014/145/CFSP and Council Regulation (EU) No 269/2014 concerning restrictive measures in respect of actions undermining or threatening the territorial integrity, sovereignty and independence of Ukraine apply
  - … plus 23 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
