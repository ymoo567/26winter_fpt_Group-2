# Refined user stories

[Stories](user-stories.md) · [Matrix](traceability-matrix.md) · [Design](../04-design/architecture.md)

Use labeled fixtures. Each numbered case is a proposed acceptance check, not a test result.

## US-001

**AC-M01 · Language selection** — Select each of VI, EN, KO and ZH, then switch from the overview. Keep the area and risk unchanged. For an unsupported locale show the picker. Confirm translations with speakers.

## US-002

**AC-M02 · Choose a home area** — Select manually, then try the simulated location option and deny access. Manual selection remains available. Label simulated locations. Verify returning-user behavior only when preferences are actually stored.

**AC-M03 · Skip setup** — Skip without granting access, then open the area list. Label any default as a demo area. Do not request coordinates or imply it is home.

**AC-M07 · Area map and list** — Select two areas quickly, including Tam Ky, then deliver the older response last. Retain the last selection. Update the heading, map and panels together. Mark missing risk with a question mark and text.

## US-003

M04, M06, M07 · Use separate providers and request IDs. Reject old responses and preserve valid independent series when one source times out. Verify city-level labels and local timestamps.

## US-004

**AC-M04 · Current risk** — Exercise Low, Medium, High and missing risk in the same area. Use text and distinct symbols, show source time and mark estimates unofficial. Missing data gives Unknown, never Low.

**AC-M05 · Three-day risk outlook** — Load three local dates spanning a month boundary, with one missing level. Show today and the next two days. Mark only the missing date Unknown. Label the horizon as illustrative.

## US-005

**AC-M06 · Seven-day rainfall chart** — Load seven local dates including zero and one missing rainfall value. Display mm bars with matching accessible values. Preserve zero, label gaps and keep rain independent of risk.

## US-006

**AC-M08 · Warning header** — Change Low to Medium with an unavailable official feed. Show the yellow Get ready header with text. Identify the estimate separately and mark official status unavailable.

**AC-M09 · One priority action** — Enter Medium, then remove the approved message. Show one labeled sample action during the demo. With no approved content, show availability information and no invented instruction.

## US-007

Deferred · [Hazard layers](../02-requirements/backlog.md). Sample route shading is not a verified overlay.

## US-008

**AC-M10 · Route preview and offline access** — Open Medium preview and simulate disconnection without a valid cache. Label the sample. Do not claim a saved route without verified storage and freshness. Provide a way back.

**AC-M11 · Automatic switch to the route** — Choose the High demo scenario and separately simulate tapping a notification. Both fixture paths open the sample view with a return control. A real estimate cannot launch navigation or push an alert.

**AC-M13 · Flood-aware walking directions** — Inspect hatching, dashed line and X, then start and stop the simulated steps. Show sample turn, street and distance only in simulation. Stop clears the cue. No live directions or safety claim.

**AC-M14 · One nearby shelter** — Inspect the sample distance and time, then remove the shelter record. Identify the sample explicitly. No verified record means no recommendation. The call control must not dial.

**AC-M15 · “It’s flooded outside” mode** — Choose the flooded-outside branch while directions are active and return to preview. Stop the cue, display only a clearly marked example checklist and disable dialing. Returning must not resume guidance automatically.

## US-009

**AC-M12 · Estimated flooding time** — Load a sample onset time, then remove the timing evidence. Mark example time as simulated. Hide unsupported times and never derive an evacuation deadline.

## US-010

M01–M15 · Test on a narrow phone and desktop, including keyboard selection and VI/EN labels. Repeat with disconnected feeds, retaining unavailable states and simulated labels. Record defects and review decisions.
