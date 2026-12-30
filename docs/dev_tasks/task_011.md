# TASK-011 · Run end-to-end acceptance checks

**Tester · Core · Awaiting review**

[Development plan](../05-development/dev_plan.md) · [Matrix](../03-analysis/traceability-matrix.md) · [Test plan](../07-verification/test-plan.md)

**Prerequisites** — 002–007, 009–010 (demo checks only)

Test both resident journeys on mobile and desktop. Record build, fixture, results and gaps, then rehearse the fallback with the PM.

## Review checks

- [ ] [US-001](../03-analysis/refined-user-stories.md#us-001) · TC-M01 — Keep the area and risk unchanged. For an unsupported locale show the picker. Confirm translations with speakers.
- [ ] [US-002](../03-analysis/refined-user-stories.md#us-002) · TC-M02 — Manual selection remains available. Label simulated locations. Verify returning-user behavior only when preferences are actually stored.
- [ ] [US-002](../03-analysis/refined-user-stories.md#us-002) · TC-M03 — Label any default as a demo area. Do not request coordinates or imply it is home.
- [ ] [US-004](../03-analysis/refined-user-stories.md#us-004) · TC-M04 — Use text and distinct symbols, show source time and mark estimates unofficial. Missing data gives Unknown, never Low.
- [ ] [US-004](../03-analysis/refined-user-stories.md#us-004) · TC-M05 — Show today and the next two days. Mark only the missing date Unknown. Label the horizon as illustrative.
- [ ] [US-005](../03-analysis/refined-user-stories.md#us-005) · TC-M06 — Display mm bars with matching accessible values. Preserve zero, label gaps and keep rain independent of risk.
- [ ] [US-002](../03-analysis/refined-user-stories.md#us-002) · TC-M07 — Retain the last selection. Update the heading, map and panels together. Mark missing risk with a question mark and text.
- [ ] [US-006](../03-analysis/refined-user-stories.md#us-006) · TC-M08 — Show the yellow Get ready header with text. Identify the estimate separately and mark official status unavailable.
- [ ] [US-006](../03-analysis/refined-user-stories.md#us-006) · TC-M09 — Show one labeled sample action during the demo. With no approved content, show availability information and no invented instruction.
- [ ] [US-008](../03-analysis/refined-user-stories.md#us-008) · TC-M10 — Label the sample. Do not claim a saved route without verified storage and freshness. Provide a way back.
- [ ] [US-008](../03-analysis/refined-user-stories.md#us-008) · TC-M11 — Both fixture paths open the sample view with a return control. A real estimate cannot launch navigation or push an alert.
- [ ] [US-009](../03-analysis/refined-user-stories.md#us-009) · TC-M12 — Mark example time as simulated. Hide unsupported times and never derive an evacuation deadline.
- [ ] [US-008](../03-analysis/refined-user-stories.md#us-008) · TC-M13 — Show sample turn, street and distance only in simulation. Stop clears the cue. No live directions or safety claim.
- [ ] [US-008](../03-analysis/refined-user-stories.md#us-008) · TC-M14 — Identify the sample explicitly. No verified record means no recommendation. The call control must not dial.
- [ ] [US-008](../03-analysis/refined-user-stories.md#us-008) · TC-M15 — Stop the cue, display only a clearly marked example checklist and disable dialing. Returning must not resume guidance automatically.

Record reviewer, decision, date and evidence here before closing the task.
