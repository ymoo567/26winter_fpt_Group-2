# Week 1 — Project Plan

**AI-Based Flood Prediction and Early Warning System Using Public Environmental Data (Da Nang) · Dec 29, 2026 – Jan 6, 2027**

**Goal** — Select an area on the Da Nang map, view seven days of rainfall forecasts and check the warning status.

**Plan submission** — Before 08:00 on Dec 30, 2026. [PO meeting notes](../02-requirements/interviews/SRC-001.md)

Each person in charge (PIC) owns the output and can ask teammates for help. Roles and effort are proposed. The PM should confirm estimates with each PIC before submitting. The BA collects feature ideas from all six roles.

## Tasks

Effort is in person-days. From and To indicate planned work dates. Due is the delivery deadline. SE stands for Software Engineer.

| No. | Task | PIC | Effort | From | To | Due | Status | Notes |
|---|---|---|---:|---|---|---|---|---|
| 1 | Finalize and submit plan | PM | 0.5 | Dec 29 | Dec 29 | Before 08:00 Dec 30 | 🟢 Done |  |
| 2 | Review the [feature list (F01–F15)](../02-requirements/feature-list.md) with the PO using the mockup to illustrate each feature | BA | 1 | Dec 29 | Dec 30 | Jan 6 | 🟠 In Review |  |
| 3 | Verify public APIs and data coverage | SE | 1 | Dec 29 | Dec 30 | Jan 6 | 🔵 In Progress |  |
| 4 | Select stack with SE | Developer | 0.5 | Dec 30 | Dec 30 | Jan 6 | ⚪ Not Started |  |
| 5 | Sketch dashboard (optional) | Designer | 1 | Dec 30 | Dec 31 | Jan 6 | ⚪ Not Started |  |
| 6 | Set up development environment | Developer | 0.5 | Dec 31 | Dec 31 | Jan 6 | ⚪ Not Started |  |
| 7 | Integrate public APIs | SE | 2 | Dec 31 | Jan 4 | Jan 6 | ⚪ Not Started |  |
| 8 | Build area map, rainfall bars and risk header | Developer | 2 | Dec 31 | Jan 5 | Jan 6 | ⚪ Not Started |  |
| 9 | Prepare test scenarios | Tester | 1 | Dec 31 | Dec 31 | Jan 6 | ⚪ Not Started |  |
| 10 | Review risk labels and simulation clarity | Designer | 0.5 | Jan 5 | Jan 5 | Jan 6 | ⚪ Not Started |  |
| 11 | Test MVP and report defects | Tester | 1 | Jan 5 | Jan 6 | Jan 6 | ⚪ Not Started |  |
| 12 | Deploy MVP on free hosting | SE | 0.5 | Jan 5 | Jan 6 | Jan 6 | ⚪ Not Started |  |
| 13 | Lead final review and demo | PM | 0.5 | Jan 6 | Jan 6 | Jan 6 | ⚪ Not Started |  |
| 14 | Prepare user stories | BA | TBD | Dec 30 | Dec 30 | Dec 30 | 🟠 In Review | [Stories](../03-analysis/user-stories.md) · Check both resident groups. |
| 15 | Create UML and architecture diagrams | SE | TBD | Dec 30 | Dec 30 | Dec 30 | 🟠 In Review | [Diagrams](../04-design/architecture.md) · Check the mock-up flow. |
| 16 | Refine user stories | BA | TBD | Dec 30 | Dec 30 | Dec 30 | 🟠 In Review | [Acceptance criteria](../03-analysis/refined-user-stories.md) · Review after 14–15. |
| 17 | Update UI/UX mock-up | Designer | TBD | Dec 30 | Dec 30 | Dec 30 | 🟠 In Review | Review language selection and missing-data states. |
| 18 | Prepare development plan | PM | TBD | Dec 30 | Dec 30 | Dec 30 | 🟠 In Review | [Plan](dev_plan.md) · Align with reviewed stories. |
| 19 | Break down development tasks | PM | TBD | Dec 30 | Dec 30 | Dec 30 | 🟠 In Review | [Task files](../dev_tasks/) · Check dependencies and owners. |
| 20 | Review development tasks | PM | TBD | Dec 30 | Dec 30 | Dec 30 | ⚪ Not Started | Collect team feedback and record decisions before implementation. |

**Estimated effort for tasks 1–13** — 12 person-days including the optional mock-up, 11 without it. Estimates for tasks 14–20 are pending PIC confirmation.

## Demo checks

- **BA / PM** — Review [F01–F15](../02-requirements/feature-list.md) and [deferred work](../02-requirements/backlog.md) with the PO. Confirm which features belong in the demo.
- **SE** — Check map and weather access, gauges and historical flood coverage from 2020 where available. Report gaps before choosing an AI horizon.
- **Developer / Designer** — Use F01–F09 to design the main flow (M01–M09) with labeled estimates, source time, rainfall bars and a companion table. Keep F10–F15 in a separate simulation (M10–M15).
- **Tester** — Confirm missing risk inputs show Unknown, an offline warning feed shows Unavailable, and neither implies safety.

## Weekly Milestones

| Date | Milestone | Responsible |
|---|---|---|
| Dec 29 | Confirm task owners and estimates | PM |
| Dec 30 | Feature list, tech stack, data sources and review of tasks 14–20 | BA, Developer, SE, Designer, PM |
| Dec 31 | Test scenarios, optional mock-up and environment setup | Tester, Designer, Developer |
| Jan 4 | Core Feature Development | Developer, SE |
| Jan 5 | Integration, deployment preparation and testing | Developer, SE, Tester |
| Jan 6 | MVP First Draft & PO Review | All Members |

## Expected Deliverables

- [ ] [Feature list (F01–F15)](../02-requirements/feature-list.md) reviewed with PO · [Retained and deferred work](../02-requirements/backlog.md)
- [ ] UI/UX Mock-up (Optional)
- [ ] Tech Stack Selection
- [ ] Public API & Data Source List
- [ ] MVP First Draft

**Internal checks** — Record test results and flag any simulated data. Use the BRD and PRD as working notes.

## Task Status

⚪ Not Started · 🔵 In Progress · 🟠 In Review · 🔴 Blocked · 🟢 Done
