# Refined user stories

[Stories](user-stories.md) · [Matrix](traceability-matrix.md) · [Design](../04-design/architecture.md)

Use [F01–F12](../02-requirements/feature-list.md) as the reference for the checks below. These checks are proposed. Record actual results in the [test plan](../07-verification/test-plan.md).

## US-001

**AC-F01 · Language Picker · Must Have** — Switch among VI, EN, KO and ZH. Try an unsupported device language. Offer the picker and preserve the area, map, date and values. Use readable labels in each language.

## US-002

**AC-F02 · Location Selection · Must Have** — Skip setup, select manually, simulate a failed lookup and try an area spanning multiple cells. Show a labelled default, retain manual selection and let the user choose the cell. No device permission is required.

**AC-F03 · Interactive Flood Map · Must Have** — Pan and zoom, use the keyboard list, select a shared boundary and switch cells quickly. Return the first response last. Use one 9 km cell ID, a labelled legend and the latest selection. Distinguish outside coverage from a missing estimate.

## US-003

F03–F07 · Track providers and request IDs independently. Reject old responses and preserve valid independent series when one source times out. Verify city-level labels and local timestamps.

## US-004

**AC-F04 · Current Flood Risk · Must Have** — Compare two points in one cell at one issue time. Try Low, Medium, High, missing and expired inputs. Match the level within a cell. Explain the basis, source, time and limits. Use text and symbols. Missing or stale inputs give Unknown.

**AC-F05 · Three-Day Risk Outlook · Must Have** — Open three local dates across a month boundary. Omit one day and switch cells. Show issue time and validity, label illustrative values and flag unknown uncertainty. Only the missing day is Unknown. Ignore stale responses.

## US-005

**AC-F06 · Seven-Day Rainfall Forecast · Must Have** — Verify a real rainfall value against its source by area, date and units. Compare seven forecast dates including zero and a gap. Table and chart agree in mm. Distinguish zero from missing, observations from forecasts and provider coverage from the risk grid.

## US-006

**AC-F07 · Flood Alerts and Warnings · Must Have** — Cross four risk levels with Active, None and Unavailable. Check partial coverage, an expired notice and a failed fetch. Keep the priority banner and official status independent. Show issuer, time, coverage and source. Only a fresh successful check can establish None.

**AC-F08 · Safety Guidelines · Plus** — Open the flooded-street topic, reset a sample checklist and remove the approved content. Show the publisher and review date. When guidance is unavailable, show its status without inventing instructions.

## US-007

Deferred · [Hazard layers](../02-requirements/backlog.md). Keep a verified hazard footprint separate from the F03 risk grid.

## US-008

**AC-F09 · Nearby Shelters · Plus** — Compare the map and list and test missing coordinates and an expired operating status. Show verified positions, reference distance and status. Stale status is unconfirmed. Do not dial during the demo.

## US-009

The former onset-time scenario is outside the current feature list. F05 covers daily outlooks only.

## US-010

F01–F07 · Test on a narrow phone and desktop, including keyboard selection and VI/EN labels. Repeat with disconnected feeds, retaining unavailable states and simulated labels. Record defects and review decisions.

## US-011

**AC-F10 · Historical Flood Photos · Plus** — Filter by area, date and cell. Try overlapping reports, an image with restricted reuse and an empty result. Group duplicates, credit permitted photos, link to originals and distinguish approximate reports from confirmed points. An empty result means no matching records.

## US-012

**AC-F11 · Local Flood News Summaries · Plus** — Load duplicate and conflicting articles, then simulate a failed refresh. Keep dates and links, separate conflicting accounts and report retrieval failure. News cannot change official status.

## US-013

**AC-F12 · Community Flood Reports · Plus** — Preview a sample report with a photo. Test redaction, consent, edits, withdrawal, flags and expiry. Limit public location to the cell. Protect personal details, distinguish community reports from warnings and disable real submission in the demo.
