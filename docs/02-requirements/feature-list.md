# Feature list · Da Nang flood alerts

[Project overview](../../README.md) · [BRD](BRD.md) · [Week 1 plan](../05-development/weekly-plan.md)

**Scope** — The 15 numbered items below follow the Korean mockup in screen order. Related IDs refer to the earlier feature list and proposed additions. The mockup does not assign release priorities.

**Simulation only** — The mockup uses example risk levels, rainfall, times, shelters and routes. Its alerts are estimates, not official evacuation orders. Do not use this demo for real evacuation decisions.

## 1. First launch

| No. | Feature | What the user sees or does | Related IDs |
|---|---|---|---|
| 01 | Language selection | Start in the device language when supported. Choose Tiếng Việt, English, 한국어 or 中文. Change the language later from the top-right menu. | F21 |
| 02 | Choose a home area | Tap “Use current location” or choose a neighbourhood from a list. The intended flow remembers the selection and opens the home screen on the next visit. | F07, F16, F22 |
| 03 | Skip setup | Tap “Maybe later” to open the home screen without sharing a location. Choose an area later. | F22 |

## 2. Everyday overview

| No. | Feature | What the user sees or does | Related IDs |
|---|---|---|---|
| 04 | Current risk | See Low, Medium, High or Unknown in large text with a distinct colour and icon. The screen shows an update time and identifies the estimate as unofficial. | F03, F04, F10 |
| 05 | Three-day risk outlook | Compare one risk level per day for today and the following two days. | F12 |
| 06 | Seven-day rainfall chart | Compare forecast rainfall in millimetres using seven daily bars. | F05 |
| 07 | Area map and list | Select another area to update the overview. A question mark and a no-data message identify areas where risk is unknown. | F01, F08 |

## 3. Prepare for rising risk

| No. | Feature | What the user sees or does | Related IDs |
|---|---|---|---|
| 08 | Warning header | The top of the home screen turns yellow and the message changes to “Get ready” as risk rises. | F09 |
| 09 | One priority action | Read one prominent action for the current situation. | F17 |
| 10 | Route preview and offline access | Preview the walking route to a shelter before conditions worsen. A saved status indicates that the route is intended to remain available offline. | F23 |

## 4. High risk and evacuation

| No. | Feature | What the user sees or does | Related IDs |
|---|---|---|---|
| 11 | Automatic switch to the route | High risk opens the evacuation view. The design also links a tapped alert directly to this screen. Users can return to the overview. | F24 |
| 12 | Estimated flooding time | See when flooding may begin in the selected area. | F03 |
| 13 | Flood-aware walking directions | Compare the suggested route with a potentially flooded road. Blue hatching marks areas at risk. A grey dashed line and an X mark the road to avoid. Start or stop guidance and see the next turn, street and distance. | F02, F25, F26 |
| 14 | One nearby shelter | See one suggested shelter with walking time and distance. The screen also provides a 112 call button. | F17, F28 |
| 15 | “It’s flooded outside” mode | Switch from walking directions to the mockup’s stay-in-place guidance and emergency checklist. The screen offers a 112 call button and a way back to the route. | F27, F28 |

**Prototype limits** — Location detection, saved preferences, offline access, notification delivery, live routing and phone calls are illustrated or simulated. The three-day outlook and flooding time are examples. The shelter, route and emergency instructions have not been verified for operational use.
