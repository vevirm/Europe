# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **4184** (Main **1981** + Historical **2203**)
- Automatic queue still needing V2 verification: **90** (Main **62** + Historical **28**)
- Currently assigned to workers: **68** (Main **42** + Historical **26**)
- Bounded access-recovery retries still eligible: **32**
- Dropped after three failed recovery passes (archived): **220**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **22**

## Worker lanes

### Worker A
- Current package: `worker-a-20261230T092401Z-4934c99848c8`
- Assigned unresolved records: **36**
  1. `link:https://doi.org/10.1016/j.apenergy.2026.128619` — Between energy security and sustainable energy development: quantitative identification of transformational tensions and strategic equilibrium points in the ESSTM model based on the example of European Union countries
  2. `link:https://www.bruegel.org/sites/default/files/2026-12/WP%2036%202026_1.pdf` — How far has China got in building an alternative monetary system?
  3. `link:https://www.bruegel.org/policy-brief/bigger-budget-not-enough-how-make-european-union-innovation-funding-deliver#footnote_5_N1GIrZ1MPwwoOVsHXJa9NJMPOVbzkEybTyqCkFIxngg_1` — A bigger budget is not enough: how to make European Union innovation funding deliver
  4. `link:https://op.europa.eu/o/opportal-service/download-handler?identifier=1e5811c9-0328-11f2-ac06-01aa75ed71a1&format=pdf&language=en&productionSystem=cellar&part=` — Council Decision (EU) 2026/2871 of 16 December 2026 on the position to be taken on behalf of the European Union within the Partnership Council established by the Trade and Cooperation Agreement between the European Union and the European Atomic Energy Community, of the one part, and the United Kingdom of Great Britain and Northern Ireland, of the other part, on the application of accounting segregation to batteries for electrified vehicles and battery cells, battery modules and battery packs, and their main components, and on origin documents - Publications Office of the EU
  5. `link:https://doi.org/10.1016/j.ijhydene.2026.156430` — Supplying low-carbon electro-fuels and electro-chemicals: A life cycle assessment considering technological, geospatial, and temporal heterogeneities
  6. `link:https://www.bruegel.org/external-publication/european-companies-operating-china-what-explains-their-deteriorating-sentiment` — European companies operating in China: What explains their deteriorating sentiment?
  7. `link:https://op.europa.eu/en/publication-detail/-/publication/02ef1a95-f2b6-11f1-a9c0-01aa75ed71a1/language-en` — EU trade agreements - Publications Office of the EU
  8. `link:https://www.bruegel.org/external-publication/building-european-ankylosaurus` — Building the European Ankylosaurus
  - … plus 28 more in the package manifest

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
