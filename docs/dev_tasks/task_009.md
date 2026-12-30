# TASK-009 · Isolate sample shelter and route screens

**Designer · Review only · Awaiting review**

[Development plan](../05-development/dev_plan.md) · [Matrix](../03-analysis/traceability-matrix.md) · [Test plan](../07-verification/test-plan.md)

**Prerequisites** — 007

Specify transitions and copy with the developer. Keep the sample route isolated from device services and use an explicit scenario trigger.

## Review checks

- [ ] [US-008](../03-analysis/refined-user-stories.md#us-008) · TC-M10 — Label the sample. Do not claim a saved route without verified storage and freshness. Provide a way back.
- [ ] [US-008](../03-analysis/refined-user-stories.md#us-008) · TC-M11 — Both fixture paths open the sample view with a return control. A real estimate cannot launch navigation or push an alert.
- [ ] [US-008](../03-analysis/refined-user-stories.md#us-008) · TC-M13 — Show sample turn, street and distance only in simulation. Stop clears the cue. No live directions or safety claim.
- [ ] [US-008](../03-analysis/refined-user-stories.md#us-008) · TC-M14 — Identify the sample explicitly. No verified record means no recommendation. The call control must not dial.
- [ ] [US-008](../03-analysis/refined-user-stories.md#us-008) · TC-M15 — Stop the cue, display only a clearly marked example checklist and disable dialing. Returning must not resume guidance automatically.

Record reviewer, decision, date and evidence here before closing the task.
