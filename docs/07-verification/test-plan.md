# Verification · Da Nang

[Feature list](../02-requirements/feature-list.md) · [Acceptance criteria](../03-analysis/refined-user-stories.md) · [Matrix](../03-analysis/traceability-matrix.md)

Record build, device, language, source or fixture, observed result and evidence. For [Week 1](../05-development/weekly-plan.md), check real rainfall against the source. Use labelled examples for unverified risk and warning scenarios. The rows below group the detailed checks by feature. A Plus option is tested only when included.

## Must Have

| Case | Exercise | Expected result | Result |
|---|---|---|---|
| TC-F01 | Switch among VI, EN, KO and ZH. Try an unsupported device language. | Offer the picker and preserve the area, map, date and values. Use readable labels in each language. | Not run |
| TC-F02 | Skip setup, select manually, simulate a failed lookup and try an area spanning multiple cells. | Show a labelled default, retain manual selection and let the user choose the cell. No device permission is required. | Not run |
| TC-F03 | Pan and zoom, use the keyboard list, select a shared boundary and switch cells quickly. Return the first response last. | Use one 9 km cell ID, a labelled legend and the latest selection. Distinguish outside coverage from a missing estimate. | Not run |
| TC-F04 | Compare two points in one cell at one issue time. Try Low, Medium, High, missing and expired inputs. | Match the level within a cell. Explain the basis, source, time and limits. Use text and symbols. Missing or stale inputs give Unknown. | Not run |
| TC-F05 | Open three local dates across a month boundary. Omit one day and switch cells. | Show issue time and validity, label illustrative values and flag unknown uncertainty. Only the missing day is Unknown. Ignore stale responses. | Not run |
| TC-F06 | Verify a real rainfall value against its source by area, date and units. Compare seven forecast dates including zero and a gap. | Table and chart agree in mm. Distinguish zero from missing, observations from forecasts and provider coverage from the risk grid. | Not run |
| TC-F07 | Cross four risk levels with Active, None and Unavailable. Check partial coverage, an expired notice and a failed fetch. | Keep the priority banner and official status independent. Show issuer, time, coverage and source. Only a fresh successful check can establish None. | Not run |

## Plus

| Case | Exercise | Expected result | Result |
|---|---|---|---|
| TC-F08 | Open the flooded-street topic, reset a sample checklist and remove the approved content. | Show the publisher and review date. When guidance is unavailable, show its status without inventing instructions. | Not run |
| TC-F09 | Compare the map and list and test missing coordinates and an expired operating status. | Show verified positions, reference distance and status. Stale status is unconfirmed. Do not dial during the demo. | Not run |
| TC-F10 | Filter by area, date and cell. Try overlapping reports, an image with restricted reuse and an empty result. | Group duplicates, credit permitted photos, link to originals and distinguish approximate reports from confirmed points. An empty result means no matching records. | Not run |
| TC-F11 | Load duplicate and conflicting articles, then simulate a failed refresh. | Keep dates and links, separate conflicting accounts and report retrieval failure. News cannot change official status. | Not run |
| TC-F12 | Preview a sample report with a photo. Test redaction, consent, edits, withdrawal, flags and expiry. | Limit public location to the cell. Protect personal details, distinguish community reports from warnings and disable real submission in the demo. | Not run |

## Cross-cutting tests

- **US-003** — Check city-wide coverage labels, request IDs and partial outages.
- **US-010** — Verify mobile and desktop in VI and EN, keyboard selection and text alternatives. Compare four risk levels against active, none and unavailable issuer states. No active warnings requires a fresh successful response.
- **Safety boundary** — No actual calls, location collection, notification delivery or navigation. Do not use unverified action text as real guidance.

[Previous screen checks](https://github.com/ymoo567/26winter_fpt_Group-2/blob/74ed7593388cda4cb97a7cc0ee85d27608e493dd/docs/07-verification/test-plan.md)
