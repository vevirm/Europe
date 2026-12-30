# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **4184** (Main **1981** + Historical **2203**)
- Automatic queue still needing V2 verification: **94** (Main **62** + Historical **32**)
- Currently assigned to workers: **58** (Main **43** + Historical **15**)
- Bounded access-recovery retries still eligible: **32**
- Dropped after three failed recovery passes (archived): **220**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **36**

## Worker lanes

### Worker A
- Current package: `worker-a-20261230T134643Z-d2808d2a2b54`
- Assigned unresolved records: **26**
  1. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=2ae22974-f3b9-11f1-a9c0-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Judgment of the General Court (Fourth Chamber, sitting with five Judges) of 9 December 2026. - Publications Office of the EU
  2. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=13c35d10-f2ec-11f1-a9c0-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — REPORT FROM THE COMMISSION TO THE COUNCIL AND THE EUROPEAN PARLIAMENT on the indicative projections of the annual consumption of critical raw materials in 2030, 2040 and 2050, and indicative benchmarks for extraction and processing per strategic raw material for 2030 pursuant to Article 44(1) of the Critical Raw Materials Act - Publications Office of the EU
  3. `link:https://doi.org/10.1177/2336825x261466888` — Turning legacy into alliance relevance: Czechia’s defense-industrial imaginary and the politics of selective sovereignty
  4. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=75d03cc3-f4c2-11f1-a9c0-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — ANNEXES to the Proposal for a REGULATION OF THE EUROPEAN PARLIAMENT AND OF THE COUNCIL amending Regulation (EU) 2018/858 of the European Parliament and of the Council for the purposes of strengthening the resilience of the internal market against certain risks affecting its economic security - Publications Office of the EU
  5. `link:https://doi.org/10.1596/46012` — Diagnostic Report on Romania's Disaster Recovery Framework
  6. `link:https://doi.org/10.1016/j.nxener.2026.101299` — Prospective techno-economic assessment of Chbika 1: From green hydrogen production in Morocco to green ammonia delivered in Europe
  7. `link:https://doi.org/10.1186/s13705-026-00622-7` — Securing sustainable energy supply for corporations in the 21st century: a systematic literature review
  8. `link:https://doi.org/10.1016/j.enconman.2026.122554` — Performance assessment of concentrated solar heat and power (CSHP) plant, solar PV-driven water electrolysis, and hydrogen storage to support continuous pyrolysis oil-based sustainable aviation fuel (SAF) production
  - … plus 18 more in the package manifest

### Worker B
- Current package: `worker-b-20261230T092407Z-87de521d1741`
- Assigned unresolved records: **32**
  1. `historical:id:7d75ab501fa512f2` — Lithuania, China and EU lawfare to counter economic coercion
  2. `historical:id:ab51af6af30675b0` — How to boost Spain's business presence in Singapore: EU FTA
  3. `historical:id:7d02b161695d8e61` — Views from the capitals: Gas conflict in the eastern Mediterranean – European Council on Foreign Relations
  4. `historical:id:582c95586fb520f7` — China and Africa: A Mutually Opportunistic Partnership? (ARI)
  5. `historical:id:b009388c068b5451` — How to Take Advantage of Donald Trump's Strategy of Chaos
  6. `link:https://doi.org/10.1080/1523908x.2026.2753155` — The geopolitics of green industrial policy integration: comparing divergent pathways and functional convergence in EU and South Korean hydrogen strategies — recovery attempt 2/3
  7. `link:https://news.google.com/rss/articles/CBMihAFBVV95cUxOcnpuc0FCRzZjNXFLRFJWSk02YlZ2SkVlV1ZsWTd0ck9Vdnh5bjFuMGc3UHBSdWlFSFpqbkU5dWNjUFV3dWFoTFJLdWZ5RVBWUzUwNWxxQnlIQV95aVhMQnFZSzk5dWpXV1NjTWVSem04ZmsyakVFczBxcUhUdTByTEpDblI?oc=5` — EU weighs tighter export controls to prevent battery waste going to China — recovery attempt 2/3
  8. `link:https://doi.org/10.1080/00396338.2026.2755240` — Establishing Hybrid Deterrence in Europe — recovery attempt 2/3
  - … plus 24 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
