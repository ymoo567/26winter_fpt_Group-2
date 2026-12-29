# AI-Based Flood Prediction and Early Warning System Using Public Environmental Data (Da Nang)

A one-month web project to help residents and visitors in Da Nang, Vietnam, check rainfall forecasts, identify flood-prone areas and see whether a warning applies to their location.

[Week 1 plan](docs/05-development/weekly-plan.md) due **before 08:00 on 30 Dec 2026** · **First MVP draft** — 6 January 2027  
[Read the team discussion draft](./docs/01-intake/intent.md) · [BRD draft](docs/02-requirements/BRD.md) · [SDLC reference](https://github.com/ymoo567/SDLC-Prompt-Checklist)

## [Feature list and benchmark notes](docs/02-requirements/feature-list.md)

The team proposes **10 Must Have, 7 Should Have and 3 Could Have** features for the month. The proposed core adds search, local details, latest rainfall, source timestamps and estimated flood risk. The January 6 review covers a first draft. Terrain and landslides remain separate scope decisions.

## What should someone see before leaving home?

| Question | Requested feature |
| --- | --- |
| Where is my neighborhood? | Explore an interactive map of Da Nang. |
| How much rain is expected? | Check a seven-day rainfall forecast in a table. |
| Which areas are prone to flooding? | Highlight flood-prone areas and explain what the map labels mean. |
| Is there an active warning? | Show warnings for affected areas. |
| Where is the low ground? | Use terrain elevation to identify low-lying areas. |
| Where are landslides a concern? | Show landslide risk separately from flood risk. |

These are requirements under discussion. The team and Product Owner (PO) will select the first release scope after checking public data coverage. The app will use public APIs and free hosting. The technology stack is still open.

## First MVP walkthrough

Proposed demo for **6 January**: select an area on the map, read its seven-day forecast and check the warning status. If the warning feed is unavailable, show **Data unavailable**. Reserve **No active warnings** for a successful check that returns none.

Show estimated risk as Low, Medium or High with a text legend. Missing inputs mean **Unknown**, never Low. Keep estimates separate from official alerts.

## Data and prediction

- Keep terrain, historical hazard areas, official warnings and experimental predictions visually distinct. Low elevation or a rain forecast alone cannot establish that flooding will occur.
- Show the source and update time for each layer. Label sample data **Simulation**.
- For the ML/DL comparison, confirm how to estimate local flood risk, a forecast horizon and observations for evaluation. Compare both models with a simple baseline on a later, unseen period.
- Treat the prototype as a research demo. Refer to official warnings for safety decisions.

## How the team works

We adapt the [SDLC checklist workflow](https://github.com/ymoo567/SDLC-Prompt-Checklist/blob/HEAD/step-by-step-guidance.md) to a six-person team. The intake and BRD are drafts for review. Later phases are proposed.

| Phase | Output | Suggested lead |
| --- | --- | --- |
| Intake | [User needs and open questions](./docs/01-intake/intent.md) | PM + team |
| Requirements | [BRD draft](docs/02-requirements/BRD.md) — Business Requirements Document (BRD) covering users, goals and scope | Business Analyst |
| Analysis | `docs/03-analysis/` — Product Requirements Document (PRD) with priorities and acceptance criteria | Business Analyst + PM |
| Design | `docs/04-design/` — Map mock-up, data sources and API decisions | Designer + Software Engineer |
| Planning | [Week 1 plan](docs/05-development/weekly-plan.md) — Weekly tasks, owners and deadlines | PM |
| Implementation | Working map, forecast and warning flow in the application code | Developer + Software Engineer |
| Verification | `docs/07-verification/` — Test cases and demo results | Tester |

Use **Notion** for assignments and meeting notes, **GitHub** for code and reviewed documentation, and **Google Drive** for datasets, model files and slides.

[Stakeholders](docs/01-intake/stakeholders.md) · [Glossary](docs/01-intake/glossary.md) · [Sources](docs/01-intake/sources.md) · [PO notes](docs/02-requirements/interviews/SRC-001.md)

## Next decisions

- [ ] Confirm the primary user and first demo scenario with the PO.
- [ ] Check which sources cover Da Nang, their geographic detail and how often they update.
- [ ] Decide which map layers can ship in the first draft and whether on-screen warnings are sufficient.
- [ ] Confirm each estimate with its task owner. Keep the BRD and PRD as internal working notes.
