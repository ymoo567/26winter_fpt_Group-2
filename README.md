# AI-Based Flood Prediction and Early Warning System Using Public Environmental Data (Da Nang)

A one-month web project to help local Vietnamese and foreign residents in Da Nang, Vietnam, check rainfall forecasts, compare local risk estimates and see whether a warning applies to their location.

[Week 1 plan](docs/05-development/weekly-plan.md) due **before 08:00 on 30 Dec 2026** · **First MVP draft** — 6 January 2027  
[Read the team discussion draft](./docs/01-intake/intent.md) · [BRD draft](docs/02-requirements/BRD.md) · [SDLC reference](https://github.com/ymoo567/SDLC-Prompt-Checklist)

## Feature list → Mobile mockup

The [feature list (F01–F15)](docs/02-requirements/feature-list.md) defines the proposed functions for the demo. The mobile mockup illustrates how residents use them. Each feature and its corresponding mockup item share the same number, such as F06 and M06 for the seven-day rainfall forecast.

| Features | Mockup items | What to review |
|---|---|---|
| F01–F03 · Language and location | M01–M03 | Choose a language and area or skip setup. |
| F04–F07 · Flood risk and rainfall | M04–M07 | Check current risk, the three-day outlook and seven days of rainfall. Switch areas on the map or list. |
| F08–F10 · Warnings and preparation | M08–M10 | Review the changing header and priority action. Preview a sample route. |
| F11–F15 · Evacuation and shelter guidance | M11–M15 | Explore the simulated route, flood onset time, shelter and flooded-street scenario. |

For January 6, start with the area and rainfall flow. Enter emergency scenarios only through demo controls.

The [original proposal](https://github.com/ymoo567/26winter_fpt_Group-2/blob/8d60e7b247d6d35017d085b9d14fd993151c492d/docs/02-requirements/feature-list.md) compares seven services and ranks 20 features (F01–F20) as 10 Must Have, 7 Should Have and 3 Could Have. The [backlog](docs/02-requirements/backlog.md) shows what the demo includes and what the team deferred.

## Data and prediction

- Keep terrain, historical hazard areas, official warnings and experimental predictions visually distinct. Low elevation or a rain forecast alone cannot establish that flooding will occur.
- Show the source and update time for each layer. Label sample data **Simulation**.
- For the ML/DL comparison, confirm how to estimate local flood risk, a forecast horizon and observations for evaluation. Compare both models with a simple baseline on a later, unseen period.
- Treat the prototype as a research demo. Refer to official warnings for safety decisions.

## Design review · 30 Dec 2026

Follow the teaching workflow before starting a task.

1. Read the [BRD](docs/02-requirements/BRD.md) and [feature list (F01–F15)](docs/02-requirements/feature-list.md), then check the mockup against each feature. SRS and SAP are optional background.
2. Compare [initial stories](docs/03-analysis/user-stories.md) with the [4+1 architecture diagrams](docs/04-design/architecture.md).
3. Review [refined stories](docs/03-analysis/refined-user-stories.md) and [traceability](docs/03-analysis/traceability-matrix.md).
4. Open the [development plan](docs/05-development/dev_plan.md), review the [individual tasks](docs/dev_tasks/) and use the [test plan](docs/07-verification/test-plan.md).

The mobile mock-up illustrates four languages, local risk, rainfall and sample routes. These are design proposals. The prototype does not provide verified emergency guidance.

## How the team works

We adapt the [SDLC checklist workflow](https://github.com/ymoo567/SDLC-Prompt-Checklist/blob/HEAD/step-by-step-guidance.md) to a six-person team. The design and tasks are drafts for team review.

| Phase | Output | Suggested lead |
| --- | --- | --- |
| Intake | [User needs and open questions](./docs/01-intake/intent.md) | PM + team |
| Requirements | [BRD draft](docs/02-requirements/BRD.md) — Business Requirements Document (BRD) covering users, goals and scope | Business Analyst |
| Analysis | `docs/03-analysis/` — User stories, acceptance criteria and traceability | Business Analyst + PM |
| Design | `docs/04-design/` — Map mock-up, data sources and API decisions | Designer + Software Engineer |
| Planning | [Week 1 plan](docs/05-development/weekly-plan.md) — Weekly tasks, owners and deadlines | PM |
| Implementation | Working map, forecast and warning flow in the application code | Developer + Software Engineer |
| Verification | `docs/07-verification/` — Test cases and demo results | Tester |

Use **Notion** for assignments and meeting notes, **GitHub** for code and reviewed documentation, and **Google Drive** for datasets, model files and slides.

[Stakeholders](docs/01-intake/stakeholders.md) · [Glossary](docs/01-intake/glossary.md) · [Sources](docs/01-intake/sources.md) · [PO notes](docs/02-requirements/interviews/SRC-001.md)

## Next decisions

- [ ] Confirm the first demo scenario for both resident groups with the PO.
- [ ] Check which sources cover Da Nang, their geographic detail and how often they update.
- [ ] Confirm the demo boundary and accessible table with the PO.
- [ ] Confirm each estimate with its task owner. Keep the BRD and PRD as internal working notes.
