# Week 1 · MVP and data exploration

**AI-Based Flood Prediction and Early Warning System Using Public Environmental Data (Da Nang) · Dec 29, 2026 – Jan 6, 2027**

**Due Jan 6** — Demonstrate real rainfall in the app, deliver the cleaned data and sourced flood-event list, and explain the rainfall patterns on one summary page.

> Educational prototype only. This app does not issue official flood warnings.

## Shared task list

Each row has a lead for coordination and teammates who share the work. Proposed roles and dates are open to team confirmation. **To** is the planned handoff. **Due** is the PO deadline. SE = Software Engineer.

| ID | Task | Lead | Contributors | From | To | Due | Status | Notes |
|---|---|---|---|---|---|---|---|---|
| W1-01 | Collect Da Nang rainfall data | SE | Developer, BA | Dec 29 | Jan 4 | Jan 6 | 🔵 In Progress | Share the first usable sample early. Record source, location, dates, units, time zone and gaps. |
| W1-02 | Build the flood-event list | BA | PM, Tester | Dec 30 | Jan 4 | Jan 6 | ⚪ Not Started | One row per event with date, area and source link. Merge duplicate reports and flag uncertain dates. |
| W1-03 | Clean and align the data | SE | Tester, Developer | Dec 31 | Jan 5 | Jan 6 | ⚪ Not Started | Start with the sample. Check duplicates, units and local dates. Distinguish zero from missing rain. Match events by date and area. |
| W1-04 | Create the rainfall summary page | BA | Designer, SE | Dec 31 | Jan 5 | Jan 6 | ⚪ Not Started | Prepare the layout now. Recalculate all statistics and charts on the cleaned data. |
| W1-05 | Build the working MVP | Developer | Designer, SE | Dec 31 | Jan 5 | Jan 6 | ⚪ Not Started | Start with a real sample file. Display location, date, rainfall in mm, source and gaps. Live API access is optional. |
| W1-06 | Check data sufficiency and review all three outputs | PM | All roles | Jan 4 | Jan 6 | Jan 6 | ⚪ Not Started | Jan 4 inventory, Jan 5 target decision, Jan 6 demo. Tester compares app values and charts with cleaned rows. |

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

Update Status and Notes with evidence links, gaps and next steps. Append new work only when needed for these outputs. Design and testing are part of the tasks above. Model training starts in Week 2.

⚪ Not Started · 🔵 In Progress · 🟠 In Review · 🔴 Blocked · 🟢 Done

[Previous 20-task plan](https://github.com/ymoo567/26winter_fpt_Group-2/blob/bcfc42a65b2a2212170db8d69a08f7e8172b7ff7/docs/05-development/weekly-plan.md) · [PO meeting notes](../02-requirements/interviews/SRC-001.md)
