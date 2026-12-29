# Week 1 — Project Plan

**AI-Based Flood Prediction and Early Warning System Using Public Environmental Data (Da Nang) · Dec 29, 2026 – Jan 6, 2027**

**Goal** — Select an area on the Da Nang map, view seven days of rainfall forecasts and check the warning status.

**Plan submission** — Before 08:00 on Dec 30, 2026. [PO meeting notes](../02-requirements/interviews/SRC-001.md)

Each person in charge (PIC) owns the output and can ask teammates for help. Roles and effort are proposed. The PM should confirm estimates with each PIC before submitting. The BA collects feature ideas from all six roles.

## Tasks

Effort is in person-days. From and To indicate planned work dates. Due is the delivery deadline. SE stands for Software Engineer.

| No. | Task | PIC | Effort | From | To | Due | Status |
|---|---|---|---:|---|---|---|---|
| 1 | Finalize and submit plan | PM | 0.5 | Dec 29 | Dec 29 | Before 08:00 Dec 30 | 🔵 In Progress |
| 2 | Review [F01–F20](../02-requirements/feature-list.md) with the PO | BA | 1 | Dec 29 | Dec 30 | Jan 6 | 🔵 In Progress |
| 3 | Verify public APIs and data coverage | SE | 1 | Dec 29 | Dec 30 | Jan 6 | 🔵 In Progress |
| 4 | Select stack with SE | Developer | 0.5 | Dec 30 | Dec 30 | Jan 6 | ⚪ Not Started |
| 5 | Sketch dashboard (optional) | Designer | 1 | Dec 30 | Dec 31 | Jan 6 | ⚪ Not Started |
| 6 | Set up development environment | Developer | 0.5 | Dec 31 | Dec 31 | Jan 6 | ⚪ Not Started |
| 7 | Integrate public APIs | SE | 2 | Dec 31 | Jan 4 | Jan 6 | ⚪ Not Started |
| 8 | Build map, forecast table and warning display | Developer | 2 | Dec 31 | Jan 5 | Jan 6 | ⚪ Not Started |
| 9 | Prepare test scenarios | Tester | 1 | Dec 31 | Dec 31 | Jan 6 | ⚪ Not Started |
| 10 | Review map legend and warning clarity | Designer | 0.5 | Jan 5 | Jan 5 | Jan 6 | ⚪ Not Started |
| 11 | Test MVP and report defects | Tester | 1 | Jan 5 | Jan 6 | Jan 6 | ⚪ Not Started |
| 12 | Deploy MVP on free hosting | SE | 0.5 | Jan 5 | Jan 6 | Jan 6 | ⚪ Not Started |
| 13 | Lead final review and demo | PM | 0.5 | Jan 6 | Jan 6 | Jan 6 | ⚪ Not Started |

**Estimated effort for 13 tasks** — 12 person-days including the optional mock-up, 11 without it.

## Demo checks

- **BA / PM** — Confirm which of the ten proposed core features fit the first draft. Record deferred items.
- **SE** — Check map and weather access, gauges and historical flood coverage from 2020 where available. Report gaps before choosing an AI horizon.
- **Developer / Designer** — Show a selected area, seven-day rainfall table, legend, source time and separate estimated and official warning states. Label sample data.
- **Tester** — Confirm missing risk inputs show Unknown, an offline warning feed shows Unavailable, and neither implies safety.

## Weekly Milestones

| Date | Milestone | Responsible |
|---|---|---|
| Dec 29 | Confirm task owners and estimates | PM |
| Dec 30 | Feature List, Tech Stack & Data Sources | BA, Developer, SE |
| Dec 31 | Test scenarios, optional mock-up and environment setup | Tester, Designer, Developer |
| Jan 4 | Core Feature Development | Developer, SE |
| Jan 5 | Integration, deployment preparation and testing | Developer, SE, Tester |
| Jan 6 | MVP First Draft & PO Review | All Members |

## Expected Deliverables

- [ ] [Feature list](../02-requirements/feature-list.md) reviewed with PO
- [ ] UI/UX Mock-up (Optional)
- [ ] Tech Stack Selection
- [ ] Public API & Data Source List
- [ ] MVP First Draft

**Internal checks** — Record test results and flag any simulated data. Use the BRD and PRD as working notes.

## Task Status

⚪ Not Started · 🔵 In Progress · 🟠 In Review · 🔴 Blocked · 🟢 Done
