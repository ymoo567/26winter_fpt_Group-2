# Feature list · Da Nang flood alerts

[Project overview](../../README.md) · [BRD](BRD.md) · [Week 1 plan](../05-development/weekly-plan.md)

[Traceability](../03-analysis/traceability-matrix.md) · [Deferred work](backlog.md)

**Scope** — These 15 proposed features define what residents should be able to do in the Da Nang flood alert demo. Use them to design and review the mobile mockup. Feature numbers identify functions and do not set release priority.

**BRD references** — The last column identifies the relevant [business requirements](BRD.md#7-business-requirements-and-acceptance-checks). BR-007 through BR-016 await Product Owner (PO) review. Notes in parentheses clarify coverage and simulation limits.

**Demo limits** — Use sample data for risk, rainfall, times, shelters and routes. Keep emergency scenarios behind demo controls. Estimates are unofficial, and the demo must never initiate real emergency calls or issue evacuation orders.

## 1. Language and location preferences

| Feature ID | Feature | Functional description | BRD |
|---|---|---|---|
| F01 | Language selection | Use the device language when supported. Let users switch between Vietnamese, English, Korean and Chinese during setup or later from the language menu. | BR-014 |
| F02 | Home area selection | Let users choose a neighbourhood from a list or opt in to location detection. Remember their selection for the next visit. | BR-006, BR-010 (area selection only), BR-014 |
| F03 | Optional setup | Let users skip setup without sharing their location, open the overview and select an area later. | BR-014 |

## 2. Flood risk and rainfall forecasts

| Feature ID | Feature | Functional description | BRD |
|---|---|---|---|
| F04 | Current flood risk | Show Low, Medium, High or Unknown with text, colour and an icon. Include the update time and label the estimate as unofficial. | BR-008, BR-012, BR-013 (labels, disclaimer and time) |
| F05 | Three-day risk outlook | Show one risk level per day for today and the next two days so users can compare how conditions may change. | BR-007 (forecast window unspecified) |
| F06 | Seven-day rainfall forecast | Show daily forecast rainfall in millimetres for seven days as a bar chart. Provide the same dates and values in an accessible table for the PO review. | BR-001 |
| F07 | Area map and list | Let users select another area from a map or list and refresh the overview for that area. Mark missing risk data with a question mark and a no-data message. | BR-006, BR-011, BR-008 |

## 3. Risk warnings and preparation

| Feature ID | Feature | Functional description | BRD |
|---|---|---|---|
| F08 | Risk warning header | Change the overview header to yellow and display “Get ready” when the estimated risk rises. | BR-005, BR-012 (warning context only), BR-015 |
| F09 | Priority action | Highlight one action for the current risk level so users can identify the next step at a glance. | BR-015 |
| F10 | Route preview and offline access | Let users preview a walking route to a shelter and see whether it is saved for offline use. Simulate the saved status in the demo. | BR-016 (simulation only) |

## 4. Evacuation and shelter guidance

| Feature ID | Feature | Functional description | BRD |
|---|---|---|---|
| F11 | Automatic route display | Open the route view when simulated risk reaches High or the user taps a sample alert. Let users return to the overview. | BR-016 (simulation only) |
| F12 | Estimated flood onset | Show an illustrative time when flooding could begin in the selected area. Label the time as a simulation. | BR-007 (future risk only), BR-016 (simulation only) |
| F13 | Flood-aware walking directions | Show a sample walking route, mark flood-prone areas with blue hatching and flag a road to avoid with a grey dashed line and an X. Let users start or stop simulated guidance and see the next turn, street and distance. | BR-002 (hazard display only), BR-016 (simulation only) |
| F14 | Nearby shelter details | Show one example shelter with walking time and distance. Include a simulated 112 call button. | BR-016 (simulation only) |
| F15 | Guidance when streets are flooded | Let users select “It’s flooded outside” to switch from walking directions to sample stay-in-place guidance and an emergency checklist. Include a simulated 112 button and a way back to the route. | BR-016 (simulation only) |

## Design review

- **F04, F08** — The mockup shows an estimate and a changing header. It still needs the data provider and a separate official warning status.
- **F06** — The mockup shows the bars. The accessible table remains to be added for the PO walkthrough.
- **F05, F12** — The three-day outlook and flood onset time are illustrative. The forecast horizon still needs validation.
- **F10–F15** — Simulate offline access, route guidance, shelter details and emergency actions. Automated evacuation advice and public alert delivery remain outside [the proposed demo scope](BRD.md#5-scope).

Location detection, saved preferences and notifications are also simulated. Do not use the demo for real evacuation decisions.

**ID reference** — F01–F15 identify features in this revision. The mockup references in the [traceability matrix](../03-analysis/traceability-matrix.md) use the same two digits with an M prefix. The [original proposal](https://github.com/ymoo567/26winter_fpt_Group-2/blob/8d60e7b247d6d35017d085b9d14fd993151c492d/docs/02-requirements/feature-list.md) used a different numbering scheme. See the [previous mapping](https://github.com/ymoo567/26winter_fpt_Group-2/blob/fd137c97ae57d34165fd39f9dcea8785b40d9670/docs/02-requirements/feature-list.md) for the original and proposed IDs associated with each item.
