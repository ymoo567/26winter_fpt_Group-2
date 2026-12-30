# AI-Based Flood Prediction and Early Warning System Using Public Environmental Data (Da Nang) · Business Requirements Document

## 1. Document control

v0.6 · 30 Dec 2026 · Draft for review · BA maintains the document · Mike coordinates review with Gem.

**v0.6** — [M01–M15](feature-list.md) govern demo scope. See [item-level coverage](../03-analysis/traceability-matrix.md). Original IDs remain stable.

**v0.5** — Updated resident profiles from SRC-006. See [software requirements](SRS.md) and [traceability](../03-analysis/traceability-matrix.md). No new operational warning or routing authority is assumed.

**v0.4** — Added proposed BR-007 through BR-013 from the [team feature list](feature-list.md) (SRC-004). The previous checklist score has not been reassessed for this revision.

**v0.3** — Aligned scheduling and demo scope with [SRC-001](interviews/SRC-001.md). The checklist in §15 records the v0.2 review.

**Revision from v0.1** — Added user scenarios, operating limits, recovery targets and a 20-item review. The six original requirement IDs are unchanged. New targets and policies are proposals for the team.

## 2. Executive summary

Help people in Da Nang check expected rain, local hazards and active warnings before leaving home. The first review is on 6 January 2027.

**Vision** — Give local Vietnamese and foreign residents one place to interpret local rainfall and hazards without confusing a forecast with an official alert. The one-month project will also assess whether public data can support a useful experimental prediction.

## 3. Problem and workflows

A foreign resident looking at a flood-prone street needs to know whether the map describes past exposure or an active warning. The team needs to validate this use case with local Vietnamese and foreign residents.

**Current workflow (hypothesis)** — A person checks a weather forecast, looks up the area separately and searches for a warning. The sources may cover different places or times. Validate this with users before claiming a time saving.

**Proposed workflow** — Choose a language and area or skip setup. Compare current risk, three daily levels and seven rain bars. Change areas or review the rising-risk header. Use explicit demo controls for the simulated shelter and flooded-outside branches.

## 4. Objectives and measures

Proposed demo targets, pending PO review.

| ID | Objective | Measure |
|---|---|---|
| BO-001 | Help users interpret local conditions | MET-001 — Pass all accepted location, forecast and hazard checks below. Report missing layers separately. |
| BO-002 | Prevent misleading warning states | MET-002 — Correctly distinguish active, no active warning and unavailable in 3 of 3 test scenarios. |
| BO-003 | Support a first review | MET-003 — Demonstrate one area from selection through warning status by 6 Jan. |

**User outcome (proposed)** — BO-004 / MET-004: at least 4 of 5 pilot participants should correctly distinguish a simulated estimate from an official warning without coaching. The tester records anonymous counts during a two-scenario walkthrough. No results are available yet. Financial ROI is outside this prototype evaluation. Value is assessed through comprehension and demo readiness.

## 5. Scope

Review M01–M07, then M08–M09. M10–M15 are isolated simulations. The mock-up illustrates four languages, a three-day outlook and seven rainfall bars. Confirm the PO's table preference with an equivalent text table. Neither time window validates a model.

[Backlog](backlog.md) controls release applicability. BR-002 to BR-004, BR-009 and BR-010 are deferred. BR-005, BR-007, BR-012 and BR-013 use simulated checks until sources are approved. No live navigation, evacuation orders or emergency calls.

**Operating boundary** — Cover only areas within Da Nang supported by the source. A city forecast must retain its city label when viewing a neighborhood. No street-level guarantee, individual safety determination or round-the-clock emergency service is offered.

**Feature-list guidance** — Capture the seven-day table (BR-001), zoom and legend (BR-006), risk levels (BR-002) and a possible warning banner (BR-005). Three levels and a six-hour lead time were illustrative. Confirm the classification and data coverage before assigning operational meaning. Landslide risk came up in the demo discussion (SRC-001, 16:38). Its release date remains open.

## 6. Stakeholders and scenarios

See [user needs and team responsibilities](../01-intake/stakeholders.md). Both resident groups are in scope.

| Proposed user | Context and experience | Review scenario |
|---|---|---|
| Local Vietnamese resident (STK-001) | Knows the neighborhood, may have no forecasting experience | Before commuting, compare today's rain forecast with a warning for the selected area. |
| Foreign resident (STK-002) | May prefer a different language or place-name spelling | Check a destination marked flood-prone and explain whether a warning is active. |
| PO (STK-003) | Reviews scope and demo readiness | Ask the team to demonstrate a feed outage and identify simulated layers. |

Internal roles: PM coordinates scope, BA maintains evidence, designer checks labels, developer builds the user flow, software engineer verifies feeds and tester records results. External parties include data publishers and warning authorities. Sponsor identity and provider contacts remain open (OQ-005).

## 7. Business requirements and acceptance checks

| ID | Requirement | Acceptance criterion and verification |
|---|---|---|
| BR-001 | Users shall be able to check seven days of rainfall forecasts for Da Nang. | AC-001 — Compare seven consecutive local dates, amounts and units against the source. |
| BR-002 | Users shall be able to identify flood-prone areas. | AC-002 — Compare a known mapped area and its classification with the selected source. |
| BR-003 | Users shall be able to identify low-lying terrain. | AC-003 — Check two locations against the agreed elevation criterion and reference. |
| BR-004 | Users shall be able to distinguish landslide susceptibility from flood susceptibility. | AC-004 — Inspect a landslide example and verify its label and classification against the source. |
| BR-005 | Users shall be able to check warning status for an affected area. | AC-005 — Replay all three MET-002 cases and verify area, source and status. |
| BR-006 | Users shall be able to explore Da Nang on an interactive map. | AC-006 — Select two areas and verify the displayed location matches each selection. |

### Proposed additions for PO review

| ID | Requirement | Acceptance check |
|---|---|---|
| BR-007 | Users shall be able to view estimated future flood risk for a selected area. | AC-007 — Verify area, issue time and forecast window against a test case. Evaluate model skill separately. |
| BR-008 | Users shall be able to interpret risk through a labeled color legend. | AC-008 — Test Low, Medium, High and Unknown. Missing inputs must never yield Low. |
| BR-009 | Users shall be able to check the latest available rainfall. | AC-009 — Compare amount, units, period and measured or estimated status with the provider. |
| BR-010 | Users shall be able to find Da Nang locations by name. | AC-010 — Try a known place and an unmatched query. Verify selection or an explicit no-match result. |
| BR-011 | Users shall be able to inspect local conditions for the selected area. | AC-011 — Switch areas and check rainfall, risk and forecast context for stale values. |
| BR-012 | Users shall be able to distinguish elevated estimated risk from an official warning. | AC-012 — Test high estimated risk with no active official warning and with an unavailable official feed. Keep both statuses visible. |
| BR-013 | Users shall be able to check data provenance and freshness. | AC-013 — Inspect provider and update time for each layer. Test missing and stale data. |

### Mobile additions · SRC-005 and SRC-006

| ID | Requirement | Acceptance check |
|---|---|---|
| BR-014 | Residents shall be able to complete localized setup without sharing location. | M01–M03 · Switch language, select manually and skip. |
| BR-015 | Residents shall be able to identify the priority message for a changed estimate. | M08–M09 · One action appears with a labeled sample status. |
| BR-016 | Reviewers shall be able to explore the simulated route without initiating a real-world action. | M10–M15 · Test preview, high scenario, back, stop and flooded-outside states. |

## 8. Business rules

- BRU-001 — Distinguish historical susceptibility, official warnings and model estimates. Rainfall alone cannot establish a flood warning.
- BRU-002 — Show missing or stale information as unavailable. A failed check cannot establish that no warning is active.
- BRU-003 — Label simulations and identify the source and time of each observation or forecast where available.

- BRU-004 — Use Unknown when the risk estimate lacks valid inputs. An unavailable official feed is a separate state. A seven-day rainfall forecast implies no specific risk horizon.

## 9. Constraints

CON-004 — Submit the [weekly plan](../05-development/weekly-plan.md) before 08:00 on 30 Dec 2026. Assign one accountable role to each task and confirm estimates with the owners (SRC-001, 22:14–27:14).

CON-001 — Free public APIs. CON-002 — Free hosting. CON-003 — Six-person team, one month, first draft due 6 Jan 2027.

**Data use and access (proposed)** — Use public environmental data and manual area selection. Avoid collecting precise user locations, personal profiles or participant names. Give viewers read-only access to the demo. Limit publishing rights to designated maintainers and keep credentials out of client code and version control.

Before publishing a layer, record publisher, dataset version, geographic scope, attribution, reuse terms, update schedule and review date. Keep the evidence with the test record. Withhold layers with unresolved rights. Privacy and local publication obligations need review (OQ-006).

**Availability and recovery (proposed)** — Target 100% completion of three scheduled demo checks (before, during and after review). This measures demo readiness only. If the app fails, the PO cannot review the live workflow. The software engineer should restore the last working demo within 30 minutes (recovery time objective). If recovery is delayed, use a labeled offline walkthrough and record the outage. Test recovery before the demo. Never replay an old warning as current.

## 10. Assumptions, dependencies and risks

- ASM-001 — Users may check conditions on a phone before travel. Validate during review.
- DEP-001 — Coverage, permitted reuse and update times must be checked for each source.
- RSK-001 — Missing layers may mislead users. Label gaps and use clearly marked simulations for demonstrations.
- RSK-002 — Insufficient historical observations may prevent model validation. Check data availability before choosing the target.

- ASM-002 — Manual area selection and an on-screen status may meet first-draft needs. Confirm with the PO.
- DEP-002 — BR-001 requires seven local forecast dates. BR-002 to BR-004 require distinct hazard and elevation sources. BR-005 requires a verified issuer, coverage and validity period. BR-006 depends on map access and hosting.
- RSK-003 — API quotas or hosting outages could interrupt review. Test on the free tier, retain an offline example and log any fallback.
- RSK-004 — A user could misread historical exposure as a live alert. Use separate labels, then run MET-004 and revise confusing labels before wider use.

## 11. Traceability

| Requirements | Objective | Need | Source |
|---|---|---|---|
| BR-014, BR-015 | BO-001, BO-002 | SN-001, SN-002 | SRC-005, SRC-006 |
| BR-016 | BO-003 | SN-003 | SRC-005 |
| BR-007, BR-009, BR-010, BR-011 | BO-001 | SN-001, SN-002 | SRC-004 |
| BR-008, BR-012, BR-013 | BO-002 | SN-001, SN-002 | SRC-004 |
| BR-001, BR-002, BR-006 | BO-001 | SN-001, SN-002 | SRC-001 |
| BR-003, BR-004 | BO-001 | SN-002 | SRC-002 |
| BR-005 | BO-002 | SN-001 | SRC-001 |
| BR-006, BR-001, BR-005 | BO-003 | SN-003 | SRC-001 |

| Requirement | Why it matters | Feasibility check before live use |
|---|---|---|
| BR-001 | Plan around expected rain | Confirm units, dates and geographic resolution. |
| BR-002 | Recognize historical exposure | Verify the hazard definition and mapped extent. |
| BR-003 | Identify low ground | Confirm elevation datum and classification rule. |
| BR-004 | Avoid confusing different hazards | Check independent landslide coverage and labels. |
| BR-005 | Distinguish a warning from missing information | Verify issuer, expiry and outage handling. |
| BR-006 | Tie information to the intended place | Test two selections against source boundaries. |
| BR-007 | Anticipate local risk | Check rainfall, river, terrain and event history from 2020 where available. |
| BR-008 | Prevent false reassurance | Exercise all four display states. |
| BR-009 | Explain present conditions | Verify observation latency and coverage. |
| BR-010 | Find an unfamiliar destination | Check place-name coverage. |
| BR-011 | Avoid location mismatches | Compare geographic resolution across feeds. |
| BR-012 | Identify who issued an alert | Test independent estimate and authority states. |
| BR-013 | Judge data freshness | Verify timestamps and expiry rules. |

BO-004 links BR-012 and BR-005 to SN-001 and SN-002 (SRC-001, SRC-002). The pilot target is a team proposal.

## 12. Open decisions

Suggested owners and review dates, not confirmed assignments.

| ID | Question | Owner | Target |
|---|---|---|---|
| OQ-001 | Which resident scenarios and flood-risk definition take priority? | BA + PO | 30 Dec 2026 |
| OQ-002 | Which sources support each layer, elevation reference and freshness limit? | Software engineer | 31 Dec 2026 |
| OQ-003 | Include terrain and landslides on 6 Jan? Is an on-screen warning enough? | PM + PO | 31 Dec 2026 |
| OQ-004 | Can local risk be estimated directly or via river level? Confirm in-house AI scope, horizon, thresholds and validation observations. | Developer + software engineer | 6 Jan 2027 |
| OQ-005 | Confirm sponsor, publisher contacts and pilot participants. | PM | 31 Dec 2026 |
| OQ-006 | Which local publication, attribution and privacy conditions apply? | BA + PM | 4 Jan 2027 |
| OQ-007 | Approve targets, access rules and fallback procedure after rehearsal? | PO + Tester | 5 Jan 2027 |
| OQ-008 | Which M01–M15 flows should be shown on Jan 6? Confirm chart/table and simulation limits. | BA + PO | 31 Dec 2026 |

## 13. Glossary and references

[Glossary](../01-intake/glossary.md) · [Source register](../01-intake/sources.md)

## 14. Approval

Awaiting PO review. The desk review below covers document quality. Sponsor approval, user validation and operational tests remain outstanding.

## 15. Appendix

[PO notes](interviews/SRC-001.md) · [Intake draft](../01-intake/intent.md)

### BRD checklist review · 29 Dec 2026

[Source workbook](https://github.com/ymoo567/SDLC-Prompt-Checklist/blob/HEAD/analysis/BRD_IEEE_29148_Checklist.xlsx) · Worksheet rows 2–21 · **12 Pass / 8 Partial**. Pass means the draft addresses the question. It does not certify compliance or indicate a successful product test. Follow-up owners and dates are proposed in §12.

| Row | Topic | Result | Evidence or remaining action |
|---|---|---|---|
| 2 | Purpose and drivers | Pass | §§2–3, risk of confusing exposure and active alerts |
| 3 | Objectives and success | Pass | §4, MET-001 to MET-004 and ROI rationale |
| 4 | Scope | Partial | §5, confirm first-release layers (OQ-003) |
| 5 | Vision | Pass | §2, project purpose and one-month evaluation |
| 6 | Stakeholders | Partial | §6, confirm sponsor and providers (OQ-005) |
| 7 | Personas | Pass | §6, two proposed profiles and contexts |
| 8 | Constraints | Partial | §9, verify publication conditions (OQ-006) |
| 9 | Current workflow | Partial | §3, validate the hypothesis with users (OQ-001, OQ-005) |
| 10 | Target workflow | Pass | §3, area selection to warning check |
| 11 | Scenarios | Pass | §6, resident, visitor and PO walkthroughs |
| 12 | Single, clear obligations | Pass | §7, six individually testable shall statements |
| 13 | Capability coverage | Partial | §§5–7, settle hazard definition and alert channel (OQ-001, OQ-003) |
| 14 | Traceability | Pass | §§7 and 11, IDs, needs, sources and rationale |
| 15 | Feasibility | Partial | §11, validate source availability and model evidence (OQ-002, OQ-004) |
| 16 | Compliance | Partial | §9, document applicable rules and reuse rights (OQ-006) |
| 17 | Continuity | Partial | §9, rehearse recovery and confirm targets (OQ-007) |
| 18 | Security and access | Pass | §9, viewer and publisher permissions |
| 19 | Assumptions | Pass | §10, ASM-001 and ASM-002 |
| 20 | Dependencies | Pass | §10, DEP-001 and DEP-002 |
| 21 | Risks | Pass | §10, RSK-001 to RSK-004 and fallback actions |
