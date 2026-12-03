# Deep Scan V2 work status

This file is generated from the authoritative Deep Scan sidecar plus the persistent worker-assignment ledger.
It shows what is verified, what each worker owns, and what is still eligible. Exhausted failures are closed, not work-by-hand.

Scheduling policy: preserve active worker reservations; fill new slots with Main Radar first, then Historical Radar. Do not fill packages artificially at saturation.
A validated unsuccessful recovery is one pass; packaging alone is not a pass. After **3** failed passes, close the work as **dropped**, keeping an audit. No work-by-hand loop.

- Authoritative V2 verified: **3563** (Main **1538** + Historical **2025**)
- Automatic queue still needing V2 verification: **52** (Main **19** + Historical **33**)
- Currently assigned to workers: **35** (Main **11** + Historical **24**)
- Bounded access-recovery retries still eligible: **17**
- Dropped after three failed recovery passes (archived): **213**
- Legacy work-by-hand requiring reconciliation: **0**
- Automatic queue pending and not yet assigned: **17**

## Worker lanes

### Worker A
- Current package: `worker-a-20261203T075419Z-4b01694a29d7`
- Assigned unresolved records: **35**
  1. `link:https://doi.org/10.1111/jcms.70190` — Neomercantilist Forbearance: The European Commission's Strategic Non‐Enforcement of State Aid Discipline on Export Credit
  2. `link:https://doi.org/10.1007/s10341-026-02084-9` — Assessing the Competitiveness of Apricot Exports: An Application of RCA, NRCA, and SRCA Indices
  3. `link:https://doi.org/10.1016/j.apenergy.2026.129183` — Decarbonising industrial hydrogen supply systems under EU taxonomy regulation: A multi-objective decision-support framework for existing facilities
  4. `link:https://doi.org/10.1111/dpr.70119` — Maritime chokepoints and India's strategic geography
  5. `link:https://doi.org/10.65864/ze29h967be` — The Technological Roots of Economic Dependence
  6. `link:https://data.consilium.europa.eu/doc/document/ST-16728-2026-INIT/en/pdf` — Their high stability accounts for their widespread use, but also gives rise to health concerns.
  7. `link:https://doi.org/10.1017/ipo.2026.10099` — “Strategic narratives and national role conceptions at the time of rearmament. Shocks, domestic contestation, and role change in Italy”
  8. `link:https://doi.org/10.15407/ingedu2026.59.336` — Agricultural machinery manufacturing in Ukraine’s national economy: historical stages, production structure and development factors
  - … plus 27 more in the package manifest

### Worker B
- Current package: `worker-b-20261201T125737Z-b6c04ce4c4f5`
- Assigned unresolved records: **0**

### Worker SINGLE
- Current package: `20260925T114333Z-23119bacb823`
- Assigned unresolved records: **0**

## Closure policy

Three unsuccessful recorded recovery attempts -> `dropped_after_3_failures` and
`admission_state.json: drop_unverifiable`; no further Deep Scan or manual-work queue.
The full attempt notes remain in `deep_scan_work_state.json`; see `DEEP_SCAN_DROPPED.json` for the compact index.
Records with fewer than three documented completed attempts are not auto-dropped.
