# Da Nang Flood Watch · Business Requirements Document

## 1. Document control

v0.1 · 29 Dec 2026 · Draft for review · BA maintains the document · Mike coordinates review with Gem.

## 2. Executive summary

Help people in Da Nang check expected rain, local hazards and active warnings before leaving home. The first review is on 6 January 2027.

## 3. Problem

A visitor looking at a flood-prone street needs to know whether the map describes past exposure or an active warning. The team needs to validate this use case with residents and visitors.

## 4. Objectives and measures

Proposed demo targets, pending PO review.

| ID | Objective | Measure |
|---|---|---|
| BO-001 | Help users interpret local conditions | MET-001 — Pass all accepted location, forecast and hazard checks below. Report missing layers separately. |
| BO-002 | Prevent misleading warning states | MET-002 — Correctly distinguish active, no active warning and unavailable in 3 of 3 test scenarios. |
| BO-003 | Support a first review | MET-003 — Demonstrate one area from selection through warning status by 6 Jan. |

## 5. Scope

The PO requested the map, forecast, flood information and warnings. Terrain and landslides are additional requirements awaiting release scheduling. Public alert delivery and automated evacuation advice are outside the proposed demo. ML/DL evaluation remains a month-long goal.

## 6. Stakeholders

See [user needs and team responsibilities](../01-intake/stakeholders.md). The primary user is still open.

## 7. Business requirements and acceptance checks

| ID | Requirement | Acceptance criterion and verification |
|---|---|---|
| BR-001 | Users shall be able to check seven days of rainfall forecasts for Da Nang. | AC-001 — Compare seven consecutive local dates, amounts and units against the source. |
| BR-002 | Users shall be able to identify flood-prone areas. | AC-002 — Compare a known mapped area and its classification with the selected source. |
| BR-003 | Users shall be able to identify low-lying terrain. | AC-003 — Check two locations against the agreed elevation criterion and reference. |
| BR-004 | Users shall be able to distinguish landslide susceptibility from flood susceptibility. | AC-004 — Inspect a landslide example and verify its label and classification against the source. |
| BR-005 | Users shall be able to check warning status for an affected area. | AC-005 — Replay all three MET-002 cases and verify area, source and status. |
| BR-006 | Users shall be able to explore Da Nang on an interactive map. | AC-006 — Select two areas and verify the displayed location matches each selection. |

## 8. Business rules

- BRU-001 — Distinguish historical susceptibility, official warnings and model estimates. Rainfall alone cannot establish a flood warning.
- BRU-002 — Show missing or stale information as unavailable. A failed check cannot establish that no warning is active.
- BRU-003 — Label simulations and identify the source and time of each observation or forecast where available.

## 9. Constraints

CON-001 — Public APIs. CON-002 — Free hosting. CON-003 — Six-person team, one month, first draft due 6 Jan 2027.

## 10. Assumptions, dependencies and risks

- ASM-001 — Users may check conditions on a phone before travel. Validate during review.
- DEP-001 — Coverage, permitted reuse and update times must be checked for each source.
- RSK-001 — Missing layers may mislead users. Label gaps and use clearly marked simulations for demonstrations.
- RSK-002 — Insufficient historical observations may prevent model validation. Check data availability before choosing the target.

## 11. Traceability

| Requirements | Objective | Need | Source |
|---|---|---|---|
| BR-001, BR-002, BR-006 | BO-001 | SN-001, SN-002 | SRC-001 |
| BR-003, BR-004 | BO-001 | SN-002 | SRC-002 |
| BR-005 | BO-002 | SN-001 | SRC-001 |
| BR-006, BR-001, BR-005 | BO-003 | SN-003 | SRC-001 |

## 12. Open decisions

Suggested owners and review dates, not confirmed assignments.

| ID | Question | Owner | Target |
|---|---|---|---|
| OQ-001 | Which user and flood-risk definition take priority? | BA + PO | 30 Dec 2026 |
| OQ-002 | Which sources support each layer, elevation reference and freshness limit? | Software engineer | 31 Dec 2026 |
| OQ-003 | Include terrain and landslides on 6 Jan? Is an on-screen warning enough? | PM + PO | 31 Dec 2026 |
| OQ-004 | Predict water level or flood risk? Which horizon and observations support evaluation? | Developer + software engineer | 6 Jan 2027 |

## 13. Glossary and references

[Glossary](../01-intake/glossary.md) · [Source register](../01-intake/sources.md)

## 14. Approval

Awaiting PO review. Formal checklist scoring and sponsor approval have not been completed.

## 15. Appendix

[PO notes](interviews/SRC-001.md) · [Intake draft](../01-intake/intent.md)
