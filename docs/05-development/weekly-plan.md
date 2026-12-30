# Week 1 · MVP and data exploration

**AI-Based Flood Prediction and Early Warning System Using Public Environmental Data (Da Nang) · Dec 29, 2026 – Jan 6, 2027**

**Due Jan 6** — Demonstrate real rainfall in the app, deliver the cleaned data and sourced flood-event list, and explain the rainfall patterns on one summary page.

> Educational prototype only. This app does not issue official flood warnings.

## Tasks

Effort is in person-days. From and To are planned work dates. Due is the deadline (Da Nang time). SE = Software Engineer. † = proposed, pending team confirmation.

| No. | Task | PIC | Effort | From | To | Due | Status | Notes |
|---|---|---|---:|---|---|---|---|---|
| 1 | Finalize and submit plan | PM | 0.5 | Dec 29 | Dec 29 | Before 08:00 Dec 30 | 🟢 Done | Initial plan sent |
| 2 | Share [F01–F13](../02-requirements/feature-list.md) with PO | BA | 1 | Dec 29 | Dec 31 | Before 08:00 ICT on Dec 31 | 🟠 In Review | Subject to data review |
| 3 | Verify APIs and collect rainfall | SE + Developer | 1.5† | Dec 29 | Jan 4 | Jan 6 | 🔵 In Progress | Share sample early |
| 4 | Build a trial model on partial data | Developer + Tester | 1† | Dec 30 | Jan 4† | Jan 5† | 🔵 In Progress | Exploratory only |
| 5 | Select stack with SE | Developer | 0.5 | Dec 30 | Dec 30 | Jan 6 | ⚪ Not Started | Agree on data fields |
| 6 | Review dashboard mock-up | Designer | 0.5† | Dec 30 | Dec 30 | Dec 30 | 🟠 In Review | Languages and legend |
| 7 | Set up development environment | Developer | 0.5 | Dec 31 | Dec 31 | Jan 6 | ⚪ Not Started | Local sample data |
| 8 | Integrate public APIs | SE | 2 | Dec 31 | Jan 4 | Jan 6 | ⚪ Not Started | Area selection |
| 9 | Build map, rainfall and alert panels | Developer | 2 | Dec 31 | Jan 5 | Jan 6 | ⚪ Not Started | Label simulations |
| 10 | Review [Week 1 tests](../07-verification/test-plan.md) | Tester | 1 | Dec 31 | Dec 31 | Jan 6 | ⚪ Not Started | Missing or stale data |
| 11 | List flood events with sources | BA | 1.5† | Dec 30 | Jan 4 | Jan 6 | ⚪ Not Started | Date, area, source |
| 12 | Clean rainfall and match events | SE + Developer | 1† | Dec 31 | Jan 5 | Jan 6 | ⚪ Not Started | Zero vs. missing |
| 13 | Analyze rainfall and build summary | BA | 1.5† | Dec 31 | Jan 5 | Jan 6 | ⚪ Not Started | Charts and P95 |
| 14 | Test MVP and report defects | Tester | 1 | Jan 5 | Jan 6 | Jan 6 | ⚪ Not Started | Mobile and data checks |
| 15 | Deploy MVP on free hosting | SE | 0.5 | Jan 5 | Jan 6 | Jan 6 | ⚪ Not Started | Rehearse Jan 5 |
| 16 | Lead final review and demo | PM | 0.5 | Jan 6 | Jan 6 | Jan 6 | ⚪ Not Started | Record PO feedback |

## Delivery details

- **7–10** — Start with the local prototype. For Jan 6, select one area, show seven daily rainfall bars and keep warning status separate from risk estimates. Verify real rainfall against its source.

- **2** — The team discussed F01–F12. F13 is proposed for review. BA posts the current proposal once in the PO group chat on Dec 31 before 08:00. The seven core features (F01–F07) and six additions (F08–F13) cover the month and may change after data review.
- **3–4, 8–9** — Share a real rainfall sample early. Label simulated warnings clearly.
- **6, 14** — Designer checks the map legend and warnings on Jan 5. Tester verifies displayed values against the cleaned data.
- **11–13** — Record each event’s date, area and source. Remove duplicates, align local dates and units, and distinguish missing values from zero. BA and SE review the prediction target together.

<details>
<summary>Dec 30 design and development reviews</summary>

- 🟠 In Review — BA checks [stories](../03-analysis/user-stories.md) and [acceptance criteria](../03-analysis/refined-user-stories.md). SE checks [UML diagrams](../04-design/architecture.md) against the mock-up.
- 🟠 In Review — Developer coordinates the [development plan](dev_plan.md) and [task breakdown](../dev_tasks/).
- ⚪ Not Started — Developer leads the team review before implementation.

</details>

## Jan 4–5 · Choose the prediction target

Record the evidence before selecting the Week 2 model. A large download alone does not establish that enough floods were recorded.

- **Jan 4** — Count distinct sourced events by year and area. Report usable matches, dates with reliable non-flood evidence, and gaps. Leave unverified days unlabeled. If downloads slip, freeze a documented subset for the demo and continue collection separately.
- **Jan 5** — Check whether earlier training years and the reserved recent years both have adequate event coverage for a meaningful comparison. Agree on sufficiency with the PO. Do not use test performance to choose a target or threshold.

| Evidence | Week 2 direction |
|---|---|
| Adequate flood and non-flood records | Estimate flood probability. Start with the PO’s proposed logistic regression baseline. |
| Too few flood records | Predict whether the next 24-hour rainfall total exceeds the 95th percentile of comparable training-period totals. Check rainfall so far, humidity and soil moisture available at prediction time. Label results as heavy-rain probability. |
| Missing inputs or uncertain coverage | Document the gap and confirm a reduced scope with the PO. Keep the real-rainfall demo. |

**Decision log** — Jan 4 — Count matched events by year and document coverage gaps. Jan 5 — BA records the target and rationale after review. Proposed target† — flood probability if coverage permits, otherwise assess the 24-hour heavy-rain fallback.

## Jan 6 · Acceptance checklist

- [ ] **Working MVP** — Open the app, select a location or date and verify a real rainfall value against its source. Show missing data explicitly.
- [ ] **Clean rainfall dataset and flood-event list** — Share both files with coverage notes, cleaning decisions and a source for every event.
- [ ] **Rainfall summary page** — Include location, period, aggregation interval, units, sample size, missingness, mean, median, spread (standard deviation or IQR), percentiles including P95, histograms and boxplots. Explain one finding and one limitation in plain language.

For each analysis, state the question, method and reason, assumptions, result and local meaning. Every team member should be able to explain the takeaway.

## Tracking

**Daily plan report (PM)** — Each day, update the weekly plan with the latest task statuses, schedule changes and blockers. Share a screenshot of the updated plan with the PO.

Before updating this table, compare the latest [BRD](../02-requirements/BRD.md), [feature list](../02-requirements/feature-list.md), [story and design mapping](../03-analysis/traceability-matrix.md), [development plan](dev_plan.md), [task files](../dev_tasks/) and [test plan](../07-verification/test-plan.md). Reconcile changes to scope, owners and dates. Flag conflicts in Notes. A proposal alone does not establish progress.

Update Status and Notes with evidence links, gaps and next steps. Append new work only when needed for these outputs. Design and testing are part of the tasks above. Task 4 uses the first available data to try out the modeling workflow. Dec 30 is the first reported activity date. Confirm the timing with the team. The Jan 4–5 target review and formal Week 2 baseline remain unchanged.

⚪ Not Started · 🔵 In Progress · 🟠 In Review · 🔴 Blocked · 🟢 Done

[Previous 20-task plan](https://github.com/ymoo567/26winter_fpt_Group-2/blob/bcfc42a65b2a2212170db8d69a08f7e8172b7ff7/docs/05-development/weekly-plan.md) · [PO meeting notes](../02-requirements/interviews/SRC-001.md)
