# Test plan · Planned, not executed

Use fixture mode first. For each case, follow the linked acceptance criteria and record build, device, language, expected vs actual result and evidence. Repeat P0 cases on mobile and desktop. Mark unsupported integrations as blocked.

| Case | Scenario | Acceptance criteria | Status |
|---|---|---|---|
| TC-001 | Language and first visit | [US-001 A/B](../03-analysis/refined-user-stories.md#us-001) | Not run |
| TC-002 | Area selection | [US-002 A/B](../03-analysis/refined-user-stories.md#us-002) | Not run |
| TC-003 | Local data | [US-003 A/B](../03-analysis/refined-user-stories.md#us-003) | Not run |
| TC-004 | Risk overview | [US-004 A/B](../03-analysis/refined-user-stories.md#us-004) | Not run |
| TC-005 | Rainfall | [US-005 A/B](../03-analysis/refined-user-stories.md#us-005) | Not run |
| TC-006 | Warnings | [US-006 A/B](../03-analysis/refined-user-stories.md#us-006) | Not run |
| TC-007 | Hazard layers | [US-007 A/B](../03-analysis/refined-user-stories.md#us-007) | Not run |
| TC-008 | Shelter preview | [US-008 A/B](../03-analysis/refined-user-stories.md#us-008) | Not run |
| TC-009 | Prediction feasibility | [US-009 A/B](../03-analysis/refined-user-stories.md#us-009) | Not run |
| TC-010 | Demo review | [US-010 A/B](../03-analysis/refined-user-stories.md#us-010) | Not run |

## Regression checks

- Tam Ky with no valid risk data must remain Unknown. A separate rainfall feed may still be valid.
- Run four estimated states against three official states (12 combinations). Simulated High must never trigger real instructions.
- Select two areas quickly and return the first response last. Confirm the second selection survives.
- Check VI and EN on narrow displays. Review KO and ZH as prototype options only.
