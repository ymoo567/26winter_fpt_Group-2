# Development plan · 30 Dec 2026

[Weekly schedule](weekly-plan.md) tracks people and deadlines. The IDs below describe engineering work and are independent of the weekly row numbers.

**Before implementation** — Read the [requirements](../02-requirements/SRS.md), [stories](../03-analysis/user-stories.md), [design](../04-design/architecture.md) and [refined criteria](../03-analysis/refined-user-stories.md). Confirm scope, dependencies and test evidence for each task. Record reviewer, decision and date in its file. All entries start as proposals.

## Proposed sequence for 6 January

1. Dec 30–31 — Review the mock-up, select the stack and agree on the data contract. Set up a fixture-only build.
2. Jan 4 — Integrate area selection and independent forecast, risk and notice panels.
3. Jan 5 — Test missing inputs, stale responses and mobile layout. Rehearse on free hosting.
4. Jan 6 — Demo one area, seven rainfall dates and independent warning status. Disclose simulated panels and record PO feedback.

P1 items can proceed separately. No live route guidance, validated three-day prediction or API availability is assumed.

| Task | PIC | Scope | Prerequisites |
|---|---|---|---|
| [001 · Set up demo](../dev_tasks/task_001.md) | Developer | P0 | Stack decision |
| [002 · Localize onboarding](../dev_tasks/task_002.md) | Designer | P1 | 001 |
| [003 · Build area selection](../dev_tasks/task_003.md) | Developer | P0 | 001 |
| [004 · Normalize area data and provenance](../dev_tasks/task_004.md) | SE | P0 | 001 |
| [005 · Render risk and three-day outlook](../dev_tasks/task_005.md) | Developer | P0 | 003, 004 |
| [006 · Build the seven-day rainfall display](../dev_tasks/task_006.md) | Developer | P0 | 003, 004 |
| [007 · Separate estimates and official notices](../dev_tasks/task_007.md) | Developer | P0 | 005 |
| [008 · Review hazard data and layer separation](../dev_tasks/task_008.md) | SE | P1 | 004 |
| [009 · Isolate sample shelter and route screens](../dev_tasks/task_009.md) | Designer | Review only | 007 |
| [010 · Assess the prediction target and horizon](../dev_tasks/task_010.md) | SE | P1 | 004 |
| [011 · Run end-to-end acceptance checks](../dev_tasks/task_011.md) | Tester | P0 | 003, 005, 006, 007 |

**Completion** — Link the reviewed change, test results and known gaps. Update [traceability](../03-analysis/traceability-matrix.md) and the weekly status after verification. If the host fails, demonstrate a labeled local build.
