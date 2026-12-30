# Feature list · Da Nang flood alerts

[Project overview](../../README.md) · [BRD](BRD.md) · [Week 1 plan](../05-development/weekly-plan.md)

**Scope** — The 15 numbered items below follow the Korean mockup in screen order. Related IDs refer to the [earlier feature list and benchmarks](https://github.com/ymoo567/26winter_fpt_Group-2/blob/8d60e7b247d6d35017d085b9d14fd993151c492d/docs/02-requirements/feature-list.md) (F01–F20) and proposed additions (F21–F28). The mockup does not assign release priorities.

**BRD references** — The last column links each screen to [BRD §7](BRD.md#7-business-requirements-and-acceptance-checks). BR-007 to BR-013 are proposals for PO review. A dash (—) means there is no direct BR requirement. A reference shows relevance, not acceptance or release approval.

**Simulation only** — The mockup uses example risk levels, rainfall, times, shelters and routes. Its alerts are estimates, not official evacuation orders. Do not use this demo for real evacuation decisions.

## 1. First launch

| No. | Feature | What the user sees or does | Related IDs | BRD |
|---|---|---|---|---|
| 01 | Language selection | Start in the device language when supported. Choose Tiếng Việt, English, 한국어 or 中文. Change the language later from the top-right menu. | F21 | — |
| 02 | Choose a home area | Tap “Use current location” or choose a neighbourhood from a list. The intended flow remembers the selection and opens the home screen on the next visit. | F07, F16, F22 | BR-006, BR-010 (area selection only) |
| 03 | Skip setup | Tap “Maybe later” to open the home screen without sharing a location. Choose an area later. | F22 | — |

## 2. Everyday overview

| No. | Feature | What the user sees or does | Related IDs | BRD |
|---|---|---|---|---|
| 04 | Current risk | See Low, Medium, High or Unknown in large text with a distinct colour and icon. The screen shows an update time and identifies the estimate as unofficial. | F03, F04, F10 | BR-008, BR-012, BR-013 (labels, disclaimer and time) |
| 05 | Three-day risk outlook | Compare one risk level per day for today and the following two days. | F12 | BR-007 (forecast window unspecified) |
| 06 | Seven-day rainfall chart | Compare forecast rainfall in millimetres using seven daily bars. | F05 | BR-001 |
| 07 | Area map and list | Select another area to update the overview. A question mark and a no-data message identify areas where risk is unknown. | F01, F08 | BR-006, BR-011, BR-008 |

## 3. Prepare for rising risk

| No. | Feature | What the user sees or does | Related IDs | BRD |
|---|---|---|---|---|
| 08 | Warning header | The top of the home screen turns yellow and the message changes to “Get ready” as risk rises. | F09 | BR-005, BR-012 (warning context only) |
| 09 | One priority action | Read one prominent action for the current situation. | F17 | — |
| 10 | Route preview and offline access | Preview the walking route to a shelter before conditions worsen. A saved status indicates that the route is intended to remain available offline. | F23 | — |

## 4. High risk and evacuation

| No. | Feature | What the user sees or does | Related IDs | BRD |
|---|---|---|---|---|
| 11 | Automatic switch to the route | High risk opens the evacuation view. The design also links a tapped alert directly to this screen. Users can return to the overview. | F24 | — |
| 12 | Estimated flooding time | See when flooding may begin in the selected area. | F03 | BR-007 (future risk only) |
| 13 | Flood-aware walking directions | Compare the suggested route with a potentially flooded road. Blue hatching marks areas at risk. A grey dashed line and an X mark the road to avoid. Start or stop guidance and see the next turn, street and distance. | F02, F25, F26 | BR-002 (hazard display only) |
| 14 | One nearby shelter | See one suggested shelter with walking time and distance. The screen also provides a 112 call button. | F17, F28 | — |
| 15 | “It’s flooded outside” mode | Switch from walking directions to the mockup’s stay-in-place guidance and emergency checklist. The screen offers a 112 call button and a way back to the route. | F27, F28 | — |

**Review gaps** — The seven-day chart (06) still needs the accessible table for the PO walkthrough. The risk label and header (04, 08) do not provide an independent official warning status. The update time alone does not identify the data provider. The three-day window (05) and onset time (12) are illustrative. Automated evacuation advice and public alert delivery are outside the proposed demo scope in [BRD §5](BRD.md#5-scope).

**Prototype limits** — Location detection, saved preferences, offline access, notification delivery, live routing and phone calls are illustrated or simulated. The three-day outlook and flooding time are examples. The shelter, route and emergency instructions have not been verified for operational use.
