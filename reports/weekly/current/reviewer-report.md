# SCC Nexus Limited — UK Environmental Intelligence
**Weekly review:** 2026-W53 | **Evidence as of:** 2027-01-01T11:56:22+00:00

## Executive summary
- **552** distinct catalogue candidates, of which only **2** currently qualify for independent testing.
- **24** source endpoints were blocked by network policy; they have not been established as missing or permanently inaccessible.
- **15** official direct adapters and **17** monitoring-network enumerations remain missing.
- **Scientific decision: HOLD.** No claim of national completeness, scientific admissibility, exposure effects or historical data accuracy.
- Evidence age: **0.0 days** — within 7-day reporting threshold.
- **Upstream continuity:** One or more input receipts changed. This may reflect a fresh check, reclassification or revision, not necessarily new observations.
- **Original catalogue handoff exported:** 2027-01-01T11:54:14+00:00 (0.0 days ago). This is an export receipt date, not an original-provider observation timestamp.

## Harvestability and coverage
| Measure | Latest count | Change from prior distinct week |
|---|---:|---:|
| Discovery records | 584 | -3 |
| Distinct candidate datasets | 552 | -2 |
| Pollutant-relevant datasets | 374 | -3 |
| Explicit air-context datasets | 282 | -2 |
| Machine-readable candidates | 338 | +17 |
| Endpoint probes | 120 | +3 |
| Reachable endpoints | 98 | +8 |
| Safety-policy blocks | 24 | -1 |
| Candidates for independent tests | 2 | +1 |
| Missing direct provider adapters | 15 | +0 |
| Unreconciled monitoring networks | 17 | +0 |
| Registered source systems | 16 | +0 |
| Cross-media source signals | 399 | -4 |

## Priority recommendations
- **P0 — Official data connectors:** 15 required direct adapters absent. Evidence needed: Provider-native endpoint, bounded test and exact schema receipt.
- **P0 — Monitoring network coverage:** 17 inventories lack reconciled stations. Evidence needed: Native active/closed station IDs and registry snapshots.
- **P0 — Transport security:** 24 blocked URLs; not confirmed missing. Evidence needed: Source-verified redirect origins and secure allowlist review.
- **P1 — Historical integrity:** Historical year-by-network completeness not demonstrated. Evidence needed: Original files, versions, checksums, stations and date grids.
- **P1 — Scientific admissibility:** Independent measurement validation and corroboration incomplete. Evidence needed: Raw observations, units, QA flags, second-method reproduction.

## SCC and VVIP claim boundary
SCC = Search, Corroborate, Communicate. VVIP = Validation, Verification, Integrity, Provenance. Discovery and software checks do not grant scientific publication permission. SCC Air Quality reacquires and validates evidence independently in its separate project.

---
## Independent technical and scientific reviewer appendix

### 1. Acquisition provenance and evidence vintage
The underlying focused discovery retained 16 successful searches from 16 queries. These are from the original recorded discovery run, not fresh weekly observations.
A weekly report run reads previously committed files only. It does not prove any original-provider API or environmental station has been updated this week.
Original discovery handoff exported: 2027-01-01T11:54:14+00:00 (distinct from the most recent endpoint qualification receipt).
Previous comparable week: 2026-W52.

### 2. Authoritative source connector gaps
| Direct source adapter ID | Status |
|---|---|
| actris-data-portal | MISSING |
| air-quality-england | MISSING |
| breathe-london-api | MISSING |
| ceda-moles | MISSING |
| defra-get-air-pollution-data | MISSING |
| laqm-central | MISSING |
| londonair-api | MISSING |
| ni-air-sos | MISSING |
| ni-air-spatial-register | MISSING |
| scottish-air-quality-api | MISSING |
| ukair-data-archive | MISSING |
| ukair-locally-managed | MISSING |
| ukair-sos | MISSING |
| wales-air-atom | MISSING |
| wales-air-sos | MISSING |

### 3. Unreconciled monitoring network inventories
| Network ID | Status |
|---|---|
| acid-gas-aerosol | NOT ENUMERATED |
| aurn | NOT ENUMERATED |
| automatic-hydrocarbon | NOT ENUMERATED |
| automatic-mercury | NOT ENUMERATED |
| black-carbon | NOT ENUMERATED |
| heavy-metals | NOT ENUMERATED |
| locally-managed-automatic | NOT ENUMERATED |
| marga | NOT ENUMERATED |
| national-ammonia | NOT ENUMERATED |
| nonautomatic-hydrocarbon | NOT ENUMERATED |
| pah | NOT ENUMERATED |
| particle-concentrations-numbers | NOT ENUMERATED |
| precip-net | NOT ENUMERATED |
| rural-no2 | NOT ENUMERATED |
| stratospheric-ozone-uv | NOT ENUMERATED |
| tomps | NOT ENUMERATED |
| urban-no2 | NOT ENUMERATED |

### 4. Network metadata signals
| Source | Jurisdiction | Adapter | Discovery signals | Reachable |
|---|---|---|---:|---:|
| ukair-sos | United Kingdom | MISSING | 19 | 0 |
| ukair-data-archive | United Kingdom | MISSING | 5 | 0 |
| defra-get-air-pollution-data | United Kingdom | MISSING | 0 | 0 |
| ukair-locally-managed | United Kingdom | MISSING | 2 | 0 |
| laqm-central | England, Scotland and Wales with scheme-specific rules | MISSING | 5 | 0 |
| scottish-air-quality-api | Scotland | MISSING | 29 | 2 |
| wales-air-sos | Wales | MISSING | 0 | 0 |
| wales-air-atom | Wales | MISSING | 0 | 0 |
| ni-air-sos | Northern Ireland | MISSING | 4 | 0 |
| ni-air-spatial-register | Northern Ireland | MISSING | 1 | 0 |
| londonair-api | Greater London | MISSING | 29 | 9 |
| air-quality-england | England | MISSING | 0 | 0 |
| breathe-london-api | Greater London | MISSING | 2 | 2 |
| actris-data-portal | European with UK facilities | MISSING | 0 | 0 |
| ceda-moles | United Kingdom and international research holdings | MISSING | 7 | 0 |
| openair-ukaq | United Kingdom | NOT_CANONICAL | 0 | 0 |

### 5. Policy-blocked sources by publisher and category
Safety denials remain UNKNOWN reachability. They must never be automatically unblocked, counted as dataset losses or promoted to research-ready.
| Publisher | Blocked |
|---|---:|
| City of Bradford Metropolitan District Council | 1 |
| City of York Council | 21 |
| Greater London Authority | 2 |

| Safety category | Count |
|---|---:|
| redirect_disallowed | 24 |

### 6. Historical and scientific interpretation safeguards
- Reconcile official UK station and network IDs with source-native records.
- Audit yearly completeness, start/end dates, missing intervals, revisions, retrospective corrections, UTC/BST transitions, units and measurement methods.
- Check ratified versus provisional data, source licences and reuse restrictions.
- Validate row-level observation files using independent tools and researchers.
- Do not treat a year-index URL, successful HTTP request, metadata title or automated QA gate as a complete historical time series.
- Registry references 4 historical revision rules; these are not evidence of fully exercised checks.

### 7. Verified-input SHA-256 fingerprints
| Source type | SHA-256 |
|---|---|
| catalogue | ae9464104c4120c0dc96f4a7438cde34ac9a0e7016e6a02696254ccf43dce140 |
| coverage | 29354d710fd12bb8d2451807540f4190490d38696e8fb19a75444b5c1f4fe4bc |
| handoff | a4fffb7dc79daa757e03eeeeeeb1c717f2ae0874ed62fd0da067e321161a7a47 |
| harvest | a92c271da7998801204a00edd4331c9bf553ab131080c6f98055dbb0c4948fba |
| manifest | 01f2dabf372ff8a3d052fb2d98f0fa1869f2840fef01ac71c645108855cd5bb1 |
| matrix | abaf61eb0be84ec5a5b5084bf858fadf65890f296c72240cc4f798ca9511f688 |
| policy | e8d2551f65aed32acc3dce27af3d24a86dfb958d405b51e2355ab1e64bb081ee |

### 8. Reviewer evidence requests
| Priority | Review gate | Current limitation | Required new evidence |
|---|---|---|---|
| P0 | Official data connectors | 15 required direct adapters absent | Provider-native endpoint, bounded test and exact schema receipt |
| P0 | Monitoring network coverage | 17 inventories lack reconciled stations | Native active/closed station IDs and registry snapshots |
| P0 | Transport security | 24 blocked URLs; not confirmed missing | Source-verified redirect origins and secure allowlist review |
| P1 | Historical integrity | Historical year-by-network completeness not demonstrated | Original files, versions, checksums, stations and date grids |
| P1 | Scientific admissibility | Independent measurement validation and corroboration incomplete | Raw observations, units, QA flags, second-method reproduction |
| P1 | External peer scrutiny | Scientific publication approval not present | Named reviewer assessment, limitations and recorded sign-off |

### 9. Publication and independent scrutiny
A named scientific reviewer must examine original observations, reproduce findings, approve licensing and limitations, and record an explicit decision. This report does not constitute that approval.
The accompanying machine-readable receipt, snapshot, summary metrics, gap register and bundle manifest support independent inspection.
