> Historical reference only. The [BRD](BRD.md), [15-item scope](feature-list.md) and [acceptance criteria](../03-analysis/refined-user-stories.md) govern current work. Legacy priorities below do not set release scope.

# Software requirements · Review draft

[BRD](BRD.md) · [Features](feature-list.md) · [User stories](../03-analysis/user-stories.md)

The PO review is on 6 January 2027. This lightweight course document supports the demo. P0 is the proposed walkthrough, P1 needs scope or data review. These priorities concern the first draft only.

| ID | The application shall… | Basis |
|---|---|---|
| FR-001 | offer a reversible language choice without losing the selected area. | Proposed · SRC-006 |
| FR-002 | support manual area selection and a labeled skip path without GPS. | BR-006, BR-010 |
| FR-003 | associate each datum with its area, source, time, coverage and availability. | BR-009, BR-011, BR-013 |
| FR-004 | display risk with text and symbols, including Unknown for invalid inputs. | BR-007, BR-008 |
| FR-005 | show seven local rainfall dates in mm with gaps distinct from zero. | BR-001, BR-013 |
| FR-006 | display issuer status independently of experimental risk estimates. | BR-005, BR-012 |
| FR-007 | identify the type and coverage of each available hazard layer. | BR-002, BR-003, BR-004 |
| FR-008 | isolate route and shelter previews from live actions and label every sample screen. | Review only · SRC-005 |
| FR-009 | show a forecast window only when supported by the estimate’s evidence. | BR-007 |
| FR-010 | retain independent valid panels when another source fails. | BR-005, BR-011 |

## Cross-cutting checks

- NFR-01 — At 390 px and desktop width, verify readable labels, keyboard area selection and a text alternative to color.
- NFR-02 — Default to manual selection. No GPS request on load, stored coordinates, secrets in client code or real emergency actions in demo mode.
- NFR-03 — Drop superseded responses. Never present a stale warning check as a successful empty result.

[Acceptance scenarios](../03-analysis/refined-user-stories.md) define the proposed verification criteria.
