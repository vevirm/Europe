# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3444** (Main **1490** + Historical **1954**)
- Automatic queue still needing V2 verification: **109** (Main **43** + Historical **66**)
- Currently assigned to workers: **72** (Main **7** + Historical **65**)
- Bounded access-recovery retries still eligible: **15**
- Dropped after three failed recovery passes (archived): **204**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **37**

## Worker lanes

### Worker A
- Current package: `worker-a-20261129T123342Z-ee3fa5b67277`
- Assigned unresolved records: **36**
  1. `historical:id:cd7aca6b026107fa` — Economic security: The strategic argument for Ukraine’s EU membership
  2. `historical:id:fe3ab3aaa79c043a` — EU-Mongolia Relations: Toward a Strategic Partnership
  3. `historical:id:d47d737421d21fce` — Why the proposed Brussels buyers club to procure critical minerals is a bad idea
  4. `historical:id:88070538e26b35bb` — What can the European Union learn from America's COVID-19 vaccine supply chain policy?
  5. `historical:id:4a9823e97c03f580` — Conference Report CFIS 2022 - CELIS Institute
  6. `historical:id:0d2f248c9ec50cab` — Smart diversification: Economic security through diplomacy
  7. `historical:id:d11c36385a3b8e9a` — Russia’s defeat in Ukraine must be the top transatlantic priority
  8. `historical:id:7a79ed6d8d245c95` — G7: Exit globalisation, enter the like-minded and economic security?
  - … plus 28 more in the package manifest

### Worker B
- Current package: `worker-b-20261129T123353Z-7d02d5b81b11`
- Assigned unresolved records: **36**
  1. `historical:id:665273fed080fd93` — Fostering Europe’s Strategic Autonomy - Digital sovereignty for growth, rules and cooperation
  2. `historical:id:212b341bf6cb0a69` — Fostering Europe’s Strategic Autonomy - A question of purpose and action
  3. `historical:id:a2c99ab8b8054146` — Fostering Europe’s Strategic Autonomy - A new Agenda for Trade and Investment
  4. `historical:id:20c3513e753e3598` — THE ROLE OF THE EUROPEAN UNION FOR THE SETTLEMENT OF THE CONFLICT IN SYRIA
  5. `historical:id:7f8ec3233587e102` — The EU–Japan cooperation: sluggish but gradual and stable road to strategic partnership
  6. `historical:id:62cf629ac4d80465` — Myanmar: Open for Business or Closed by Sanctions?
  7. `historical:id:1822648267fbfb5a` — The EU-Japan Economic Partnership Agreement: Second Best Option or New Generation of Preferential Trade Arrangements?
  8. `historical:id:624a760c665b4230` — The EU, China and Their Changing Relations
  - … plus 28 more in the package manifest

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
