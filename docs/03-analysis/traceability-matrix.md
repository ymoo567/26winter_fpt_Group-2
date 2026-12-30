# Feature-to-test traceability

[Feature list](../02-requirements/feature-list.md) · [BRD](../02-requirements/BRD.md) · [Stories](user-stories.md) · [Diagrams](../04-design/architecture.md) · [Tests](../07-verification/test-plan.md)

Use the feature ID across documents. For example, F03 links to AC-F03 and TC-F03. The independent BR, US, diagram and task IDs retain their own numbering. Priority below describes the parent feature. Each [detailed check](../02-requirements/feature-list.md#detailed-feature-checks) has its own priority.

| Feature | Priority | Related BR | Story | Views | Task | Test |
|---|---|---|---|---|---|---|
| F01 · Language Picker | Must Have | BR-014 | [US-001](refined-user-stories.md#us-001) | D02 D05 | [002](../dev_tasks/task_002.md) | TC-F01 |
| F02 · Location Selection | Must Have | BR-006, BR-014 | [US-002](refined-user-stories.md#us-002) | D02 D04 | [003](../dev_tasks/task_003.md) | TC-F02 |
| F03 · Interactive Flood Map | Must Have | BR-006, BR-008, BR-011 | [US-002](refined-user-stories.md#us-002) | D02 D04 | [003](../dev_tasks/task_003.md) | TC-F03 |
| F04 · Current Flood Risk | Must Have | BR-008, BR-012, BR-013 | [US-004](refined-user-stories.md#us-004) | D03 D04 | [005](../dev_tasks/task_005.md) | TC-F04 |
| F05 · Three-Day Risk Outlook | Must Have | BR-007 | [US-004](refined-user-stories.md#us-004) | D03 D04 | [005](../dev_tasks/task_005.md) | TC-F05 |
| F06 · Seven-Day Rainfall Forecast | Must Have | BR-001, BR-013 | [US-005](refined-user-stories.md#us-005) | D03 D05 | [006](../dev_tasks/task_006.md) | TC-F06 |
| F07 · Flood Alerts and Warnings | Must Have | BR-005, BR-012, BR-015 | [US-006](refined-user-stories.md#us-006) | D02 D04 | [007](../dev_tasks/task_007.md) | TC-F07 |
| F08 · Safety Guidelines | Plus | BR-015 (message only) | [US-006](refined-user-stories.md#us-006) | D02 D05 | [009](../dev_tasks/task_009.md) | TC-F08 |
| F09 · Nearby Shelters | Plus | — | [US-008](refined-user-stories.md#us-008) | D02 D05 | [009](../dev_tasks/task_009.md) | TC-F09 |
| F10 · Historical Flood Photos | Plus | — | [US-011](refined-user-stories.md#us-011) | D02 D05 | Unassigned | TC-F10 |
| F11 · Local Flood News Summaries | Plus | — | [US-012](refined-user-stories.md#us-012) | D02 D05 | Unassigned | TC-F11 |
| F12 · Community Flood Reports | Plus | — | [US-013](refined-user-stories.md#us-013) | D02 D05 | Unassigned | TC-F12 |

A dash means no direct business requirement. F09 describes shelter information only. BR-016 concerns the earlier route simulation. F10–F12 are proposals without assigned development tasks.

- [001](../dev_tasks/task_001.md) prepares the demo. [004](../dev_tasks/task_004.md) covers [US-003](refined-user-stories.md#us-003) for independent sources, coverage and late responses.
- [010](../dev_tasks/task_010.md) reviews forecast evidence for F05. [011](../dev_tasks/task_011.md) covers [US-010](refined-user-stories.md#us-010) for the core flow.
- [008](../dev_tasks/task_008.md) remains deferred. [Previous screen mapping](https://github.com/ymoo567/26winter_fpt_Group-2/blob/74ed7593388cda4cb97a7cc0ee85d27608e493dd/docs/03-analysis/traceability-matrix.md) · [Backlog](../02-requirements/backlog.md)
