# Da Nang Flood AI-Based Flood Prediction and Early Warning System Using Public Environmental Data

**Requirements gathering · Team discussion draft · 29 Dec 2026**

## What should users be able to do?

Imagine someone in Da Nang checking their phone before leaving home. Can they see how much rain is expected, whether their area is flood-prone, and whether a warning is active?

**Proposed audience** — Residents and visitors. Confirm who to prioritize with the PO.

## What the PO asked for

- Show an interactive map of Da Nang.
- Display a table with the next seven days of rainfall forecasts.
- Highlight areas at risk of flooding.
- Show warnings for affected areas.

Build a web app using public APIs and free hosting. The team can choose the tech stack. The first MVP draft is due on 6 Jan 2027.

## Week 1 commitments

The PM submits the [weekly plan](../05-development/weekly-plan.md) **before 08:00 on 30 Dec 2026**. Each task has one accountable role and an estimate to confirm with that role. By 6 Jan, bring a feature list, technology choice, public data sources and a working first draft. A simple mock-up is optional.

## Map details discussed with the PO

List zoom controls, a legend and distinct risk levels separately. The PO illustrated three levels and a banner for a possible event within six hours. The forecast horizon and thresholds remain open. Separate landslide susceptibility from flood risk. See the [meeting summary](../02-requirements/interviews/SRC-001.md).

## Additional map requirements

- Show terrain elevation on the map so users can identify low-lying areas in Da Nang.
- Highlight areas at high risk of landslides and distinguish them from flood-risk areas.

## Ideas to discuss

Choose one or two additions for the first draft.

| User question | Feature idea |
| --- | --- |
| What about my neighborhood? | Tap an area to see its forecast and warnings together. |
| When is the heaviest rain expected today? | Show an hourly rainfall chart for the next 24 hours. |
| Is this warning still current? | Show the source, issue time and expiry if available. |
| What do the map colors mean? | Add a legend with text labels and a separate “Data unavailable” state. |
| Can I read this as a visitor? | Offer Vietnamese and English labels. |

## Questions for the team and PO

1. Who should we design for first, and what decision are they trying to make?
2. Does “at risk” mean historically flood-prone, currently under warning, or predicted to flood? Which can we support with public data?
3. Is an on-screen warning enough for the first draft? Should we add notifications later?
4. For the one-month ML/DL goal, should we predict river level or flood risk? What observations can we use to check the result?

Keep historical risk, official warnings and experimental predictions clearly labeled. A seven-day rain forecast alone does not establish flood risk. Label sample data as a simulation.

## Decisions to record after discussion

- Primary user and use case —
- Features selected for 6 Jan —
- Data sources to verify and who will check them —
- Ideas to revisit later this month —
