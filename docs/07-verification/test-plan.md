# Verification · Mobile demo

Use fictional data. Record build, device, language, fixture, observed result and evidence for each case. Run M10–M15 only in isolated simulation. All cases below are planned.

| Case | Exercise | Expected result | Result |
|---|---|---|---|
| TC-M01 | Select each of VI, EN, KO and ZH, then switch from the overview. | Keep the area and risk unchanged. For an unsupported locale show the picker. Confirm translations with speakers. | Not run |
| TC-M02 | Select manually, then try the simulated location option and deny access. | Manual selection remains available. Label simulated locations. Verify returning-user behavior only when preferences are actually stored. | Not run |
| TC-M03 | Skip without granting access, then open the area list. | Label any default as a demo area. Do not request coordinates or imply it is home. | Not run |
| TC-M04 | Exercise Low, Medium, High and missing risk in the same area. | Use text and distinct symbols, show source time and mark estimates unofficial. Missing data gives Unknown, never Low. | Not run |
| TC-M05 | Load three local dates spanning a month boundary, with one missing level. | Show today and the next two days. Mark only the missing date Unknown. Label the horizon as illustrative. | Not run |
| TC-M06 | Load seven local dates including zero and one missing rainfall value. | Display mm bars with matching accessible values. Preserve zero, label gaps and keep rain independent of risk. | Not run |
| TC-M07 | Select two areas quickly, including Tam Ky, then deliver the older response last. | Retain the last selection. Update the heading, map and panels together. Mark missing risk with a question mark and text. | Not run |
| TC-M08 | Change Low to Medium with an unavailable official feed. | Show the yellow Get ready header with text. Identify the estimate separately and mark official status unavailable. | Not run |
| TC-M09 | Enter Medium, then remove the approved message. | Show one labeled sample action during the demo. With no approved content, show availability information and no invented instruction. | Not run |
| TC-M10 | Open Medium preview and simulate disconnection without a valid cache. | Label the sample. Do not claim a saved route without verified storage and freshness. Provide a way back. | Not run |
| TC-M11 | Choose the High demo scenario and separately simulate tapping a notification. | Both fixture paths open the sample view with a return control. A real estimate cannot launch navigation or push an alert. | Not run |
| TC-M12 | Load a sample onset time, then remove the timing evidence. | Mark example time as simulated. Hide unsupported times and never derive an evacuation deadline. | Not run |
| TC-M13 | Inspect hatching, dashed line and X, then start and stop the simulated steps. | Show sample turn, street and distance only in simulation. Stop clears the cue. No live directions or safety claim. | Not run |
| TC-M14 | Inspect the sample distance and time, then remove the shelter record. | Identify the sample explicitly. No verified record means no recommendation. The call control must not dial. | Not run |
| TC-M15 | Choose the flooded-outside branch while directions are active and return to preview. | Stop the cue, display only a clearly marked example checklist and disable dialing. Returning must not resume guidance automatically. | Not run |

## Cross-cutting tests

- **US-003** — Check city-wide coverage labels, request IDs and partial outages.
- **US-010** — Verify mobile and desktop in VI and EN, keyboard selection and text alternatives. Compare four risk levels against active, none and unavailable issuer states. No active warnings requires a fresh successful response.
- **Safety boundary** — No actual calls, location collection, notification delivery or navigation. Do not use unverified action text as real guidance.

[Traceability](../03-analysis/traceability-matrix.md)
