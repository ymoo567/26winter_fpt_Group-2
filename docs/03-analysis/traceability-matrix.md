# Screen-to-test traceability

[Business needs](../02-requirements/BRD.md) · [Stories](user-stories.md) · [Diagrams](../04-design/architecture.md) · [Test plan](../07-verification/test-plan.md)

M numbers are screen items. US and TASK numbers retain their original meanings. Each row links to a primary check. D02 includes the activity flow.

| Item | Primary BR | Story and criteria | Diagram | Task | Test |
|---|---|---|---|---|---|
| M01 · Language selection | BR-014 | [US-001](refined-user-stories.md#us-001) | D02 D05 | [002](../dev_tasks/task_002.md) | TC-M01 |
| M02 · Choose a home area | BR-014 | [US-002](refined-user-stories.md#us-002) | D02 D05 | [003](../dev_tasks/task_003.md) | TC-M02 |
| M03 · Skip setup | BR-014 | [US-002](refined-user-stories.md#us-002) | D02 | [003](../dev_tasks/task_003.md) | TC-M03 |
| M04 · Current risk | BR-008 | [US-004](refined-user-stories.md#us-004) | D03 D04 | [005](../dev_tasks/task_005.md) | TC-M04 |
| M05 · Three-day risk outlook | BR-007 | [US-004](refined-user-stories.md#us-004) | D03 D04 | [005](../dev_tasks/task_005.md) | TC-M05 |
| M06 · Seven-day rainfall chart | BR-001 | [US-005](refined-user-stories.md#us-005) | D03 D05 | [006](../dev_tasks/task_006.md) | TC-M06 |
| M07 · Area map and list | BR-006 | [US-002](refined-user-stories.md#us-002) | D02 D04 | [003](../dev_tasks/task_003.md) | TC-M07 |
| M08 · Warning header | BR-012 | [US-006](refined-user-stories.md#us-006) | D02 D04 | [007](../dev_tasks/task_007.md) | TC-M08 |
| M09 · One priority action | BR-015 | [US-006](refined-user-stories.md#us-006) | D02 D05 | [007](../dev_tasks/task_007.md) | TC-M09 |
| M10 · Route preview and offline access | BR-016 | [US-008](refined-user-stories.md#us-008) | D02 D05 | [009](../dev_tasks/task_009.md) | TC-M10 |
| M11 · Automatic switch to the route | BR-016 | [US-008](refined-user-stories.md#us-008) | D02 D05 | [009](../dev_tasks/task_009.md) | TC-M11 |
| M12 · Estimated flooding time | BR-007 | [US-009](refined-user-stories.md#us-009) | D03 D04 | [010](../dev_tasks/task_010.md) | TC-M12 |
| M13 · Flood-aware walking directions | BR-016 | [US-008](refined-user-stories.md#us-008) | D02 D05 | [009](../dev_tasks/task_009.md) | TC-M13 |
| M14 · One nearby shelter | BR-016 | [US-008](refined-user-stories.md#us-008) | D01 D02 | [009](../dev_tasks/task_009.md) | TC-M14 |
| M15 · “It’s flooded outside” mode | BR-016 | [US-008](refined-user-stories.md#us-008) | D02 D05 | [009](../dev_tasks/task_009.md) | TC-M15 |

[US-003](refined-user-stories.md#us-003) and [US-010](refined-user-stories.md#us-010) add data and end-to-end checks. TASK-001 prepares fixtures. TASK-004 covers US-003 (BR-011, BR-013) for M04, M06 and M07. TASK-007 also covers BR-005 for official status. TASK-011 runs US-010 across all stages. TASK-008 / US-007 is [deferred](../02-requirements/backlog.md).
