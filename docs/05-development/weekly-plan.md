# Week 1 · MVP and data exploration

**AI-Based Flood Prediction and Early Warning System Using Public Environmental Data (Da Nang) · Dec 29, 2026 – Jan 6, 2027**

**Due Jan 6** — Demonstrate real rainfall in the app, deliver the cleaned data and sourced flood-event list, and explain the rainfall patterns on one summary page.

> Educational prototype only. This app does not issue official flood warnings.

## Shared task list

Each row has a lead for coordination and teammates who share the work. Proposed roles and dates are open to team confirmation. **To** is the planned handoff. **Due** is the task deadline. Effort is in person-days. TBD estimates need team confirmation. SE = Software Engineer.

| No. | Task | Lead | Contributors | Effort | From | To | Due | Status | Notes |
|---|---|---|---|---:|---|---|---|---|---|
| 1 | Finalize and submit the plan | PM | All roles | 0.5 | Dec 29 | Dec 29 | Before 08:00 Dec 30 | 🟢 Done | Track changes here. |
| 2 | Confirm the [feature list (M01–M15)](../02-requirements/feature-list.md) with the team and share it with the PO | BA | All roles | 1 | Dec 29 | Jan 6 | Daily before 08:00 ICT, Dec 31–Jan 6 | 🟠 In Review | Agree on the Week 1 subset by Dec 30. Post the agreed list in the group chat each morning. |
| 3 | Verify public APIs and collect Da Nang rainfall | SE | Developer, BA | TBD | Dec 29 | Jan 4 | Jan 6 | 🔵 In Progress | Share a real sample early. Record source, area, dates, units, time zone and gaps. |
| 4 | Build the flood-event list | BA | PM, Tester | TBD | Dec 30 | Jan 4 | Jan 6 | ⚪ Not Started | Record date, area and source link for every event. Merge duplicates and flag uncertainty. |
| 5 | Draft and refine [user stories](../03-analysis/user-stories.md) | BA | Designer, Tester | TBD | Dec 30 | Dec 30 | Dec 30 | 🟠 In Review | After design review, check [acceptance criteria](../03-analysis/refined-user-stories.md) against the screens. |
| 6 | Review the dashboard mock-up and [UML diagrams](../04-design/architecture.md) | Designer | SE, BA | TBD | Dec 30 | Dec 30 | Dec 30 | 🟠 In Review | Designer checks language selection and missing data. SE checks architecture and flow. Sketch only if needed. |
| 7 | Prepare the [development plan](dev_plan.md) and [task files](../dev_tasks/) | PM | Developer, SE | TBD | Dec 30 | Dec 30 | Dec 30 | 🟠 In Review | Link tasks to refined stories and identify dependencies. |
| 8 | Review development tasks before implementation | PM | All roles | TBD | Dec 30 | Dec 30 | Dec 30 | ⚪ Not Started | Resolve feedback and confirm owners, effort and handoffs. |
| 9 | Select the stack and set up the environment | Developer | SE | 1 | Dec 30 | Dec 31 | Jan 6 | ⚪ Not Started | Agree on the stack Dec 30 and run the app locally Dec 31. |
| 10 | Clean rainfall and match events | SE | Tester, Developer | TBD | Dec 31 | Jan 5 | Jan 6 | ⚪ Not Started | Start with the sample. Check duplicates, units and local dates. Separate zero from missing rain. Match by date and area. |
| 11 | Explore rainfall and build the summary page | BA | Designer, SE | TBD | Dec 31 | Jan 5 | Jan 6 | ⚪ Not Started | Prepare charts on the sample and rerun the statistics below on cleaned data. |
| 12 | Integrate rainfall and build the MVP | Developer | SE, Designer | 4 | Dec 31 | Jan 5 | Jan 6 | ⚪ Not Started | SE connects the API or real export by Jan 4. Show area map, rainfall bars, date, mm, source and gaps. Label any simulated risk header clearly. |
| 13 | Check flood coverage and choose the prediction target | PM | BA, SE, Tester | TBD | Jan 4 | Jan 5 | Jan 6 | ⚪ Not Started | Record the evidence and PO decision below. |
| 14 | Prepare scenarios, review UI and report defects | Tester | Designer, Developer | 2.5 | Dec 31 | Jan 6 | Jan 6 | ⚪ Not Started | Draft [tests](../07-verification/test-plan.md) Dec 31. On Jan 5–6 verify values and charts against cleaned rows, review risk labels and retest fixes. |
| 15 | Deploy and demonstrate all three outputs | PM | SE, All roles | 1 | Jan 5 | Jan 6 | Jan 6 | ⚪ Not Started | SE deploys on free hosting. PM leads the Jan 6 review using the checklist below. |

## Jan 4–5 · Choose the prediction target

Record the evidence before selecting the Week 2 model. A large download alone does not establish that enough floods were recorded.

- **Jan 4** — Count distinct sourced events by year and area. Report usable matches, dates with reliable non-flood evidence, and gaps. Leave unverified days unlabeled. If downloads slip, freeze a documented subset for the demo and continue collection separately.
- **Jan 5** — Check whether earlier training years and the reserved recent years both have adequate event coverage for a meaningful comparison. Agree on sufficiency with the PO. Do not use test performance to choose a target or threshold.

| Evidence | Week 2 direction |
|---|---|
| Adequate flood and non-flood records | Estimate flood probability. Start with the PO’s proposed logistic regression baseline. |
| Too few flood records | Predict whether the next 24-hour rainfall total exceeds the 95th percentile of comparable training-period totals. Check rainfall so far, humidity and soil moisture available at prediction time. Label results as heavy-rain probability. |
| Missing inputs or uncertain coverage | Document the gap and confirm a reduced scope with the PO. Keep the real-rainfall demo. |

**Decision log** — Matched events by year: TBD · Coverage gaps: TBD · Selected target and rationale: TBD · PM to record on Jan 5.

## Jan 6 · Acceptance checklist

- [ ] **Working MVP** — Open the app, select a location or date and verify a real rainfall value against its source. Show missing data explicitly.
- [ ] **Clean rainfall dataset and flood-event list** — Share both files with coverage notes, cleaning decisions and a source for every event.
- [ ] **Rainfall summary page** — Include location, period, aggregation interval, units, sample size, missingness, mean, median, spread (standard deviation or IQR), percentiles including P95, histograms and boxplots. Explain one finding and one limitation in plain language.

For each analysis, state the question, method and reason, assumptions, result and local meaning. Every team member should be able to explain the takeaway.

## Tracking

**Daily BA update (task 2)** — Before 08:00 Da Nang time each day, share the latest team-agreed feature list in the PO group chat. Highlight changes since yesterday or write “No changes” and include the list link. Keep pending proposals separate. Record the latest post date and message link in Notes.

Update Status and Notes with evidence links, gaps and next steps. Append new work only when needed for these outputs. Design and testing are part of the tasks above. Model training starts in Week 2.

⚪ Not Started · 🔵 In Progress · 🟠 In Review · 🔴 Blocked · 🟢 Done

[Previous 20-task plan](https://github.com/ymoo567/26winter_fpt_Group-2/blob/bcfc42a65b2a2212170db8d69a08f7e8172b7ff7/docs/05-development/weekly-plan.md) · [PO meeting notes](../02-requirements/interviews/SRC-001.md)
