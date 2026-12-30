# Feature List · Da Nang Flood Prediction and Early Warning System

[Project overview](../../README.md) · [BRD](BRD.md) · [Week 1 plan](../05-development/weekly-plan.md) · [Detailed feature checks](#detailed-feature-checks)

**Team proposal** — The Product Owner will review seven core features (F01–F07) and six additions (F08–F13). Priorities apply to the one-month proposal. [Feature traceability](../03-analysis/traceability-matrix.md) connects stories, design, tasks and tests. Use F01–F13 across the project documents.

**6 January walkthrough** — Select a location or date and verify a real rainfall value against the source. Label any simulated risk or warning. The [Week 1 checklist](../05-development/weekly-plan.md) also requires cleaned rainfall data, an event list with sources and a one-page analysis.

## Must Have · Proposed one-month MVP

| ID | Feature | What the user can check | BRD |
|---|---|---|---|
| F01 | Language Picker | Choose Tiếng Việt, English, 한국어 or 中文. Switch languages without losing the selected area. | BR-014 |
| F02 | Location Selection | Choose an area manually, including when location access fails. Skip setup without sharing a location. | BR-006, BR-014 |
| F03 | Interactive Flood Map | Zoom, pan and select a 9 km grid cell. Use the legend to interpret risk colours and symbols. | BR-006, BR-008, BR-011 |
| F04 | Current Flood Risk | Check the cell’s level (Low, Medium, High or Unknown), its basis, source and update time. | BR-008, BR-012, BR-013 |
| F05 | Three-Day Risk Outlook | Compare today and the next two days. Check when each estimate applies and what uncertainty is known. Demo values are illustrative. | BR-007 |
| F06 | Seven-Day Rainfall Forecast | Compare daily totals (mm) in a table and chart. Distinguish zero rainfall from missing data. | BR-001, BR-013 |
| F07 | Flood Alerts and Warnings | See a banner when estimated risk rises. Check official alerts separately, including the issuer, affected area and validity period. | BR-005, BR-012, BR-015 |

## Plus · Additional features

| ID | Feature | User outcome |
|---|---|---|
| F08 | Safety Guidelines | Find reviewed guidance and checklists for the current situation, including flooded streets. |
| F09 | Nearby Shelters | Find designated shelters on the map and check distance, contact details and confirmed operating status. |
| F10 | Historical Flood Photos | Search by area and date. View photos taken during past floods or open the original reports to see the documented impact. |
| F11 | Local Flood News Summaries | Catch up on local flooding through short summaries with dates, publishers and links to the original articles. |
| F12 | Community Flood Reports | Share local observations, photos and updates. View moderated reports in a community feed separate from official warnings. |
| F13 | Terrain & Landslide Risk Map | Toggle low-lying areas and landslide-prone zones separately. Check the source and coverage of each layer. |

## Detailed feature checks

Expand a feature for its acceptance checks. Of the 93 checks, **44 are Must Have** and **49 are Plus**. Nine Plus options extend the core features. The remaining 40 belong to F08–F13.

<details>
<summary><strong>F01 · Language Picker</strong> — 4 Must Have · 1 Plus</summary>

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F01.1 | Default language | Must Have | Start in a supported device language. Otherwise open the language picker. |
| F01.2 | Language picker | Must Have | Offer Tiếng Việt, English, 한국어 and 中文 using their native names. |
| F01.3 | In-session switching | Must Have | Switching language from any menu updates navigation, legends, risk labels and status messages. |
| F01.4 | Preserve context | Must Have | Keep the selected area, date, forecast values and map view after a language change. |
| F01.5 | Remember language | Plus | Restore the preferred language when storage is available. Keep the current session usable if storage is blocked. |

</details>

<details>
<summary><strong>F02 · Location Selection</strong> — 4 Must Have · 3 Plus</summary>

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F02.1 | Place search | Plus | Match supported names with or without Vietnamese diacritics. Offer the list if no match is found. |
| F02.2 | Manual area selection | Must Have | Display the same selected name on the home screen and map. |
| F02.3 | Use current location | Plus | Check permission only on request. The demo uses a labelled sample without reading coordinates. |
| F02.4 | Fallback selection | Must Have | Offer manual selection after a denial, failed lookup or out-of-coverage result. |
| F02.5 | Skip setup | Must Have | Open the overview without location access. Clearly identify any default area. |
| F02.6 | Manage home area | Plus | Remember the area only with consent. Let users replace or clear it without storing exact coordinates. |
| F02.7 | Match a point to a cell | Must Have | Resolve a point to its 9 km grid ID. If a named area spans several cells, offer those cells for selection rather than choosing an arbitrary point. |

</details>

<details>
<summary><strong>F03 · Interactive Flood Map</strong> — 11 Must Have · 1 Plus</summary>

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F03.1 | Pan and zoom | Must Have | Support zoom, pan and reset. Zooming in does not increase forecast precision. |
| F03.2 | Select on the map | Must Have | Selecting an area highlights the corresponding boundary or point and name. |
| F03.3 | Synchronize list and map | Must Have | Keep both selections synchronized and provide a keyboard-accessible list. |
| F03.4 | Risk overlay | Must Have | Colour only cells with supported estimates. Mark sample areas as simulations. |
| F03.5 | Legend and symbols | Must Have | Explain Low, Medium, High and Unknown using words and symbols as well as colour. |
| F03.6 | Area details | Must Have | Open risk, seven-day rainfall, warning status and sources from the selected area. |
| F03.7 | Layer controls | Plus | Separate current risk, past events, shelters and reports. Offer only available layers. |
| F03.8 | Selection and coverage gaps | Must Have | Ignore late responses for earlier selections and mark areas without coverage with a distinct symbol. |
| F03.9 | Show the 9 km grid | Must Have | Draw the defined cell boundaries with an “Approx. 9 km grid” legend. Zooming preserves boundaries and IDs. |
| F03.10 | Select and highlight a cell | Must Have | Highlight only the selected cell and show the same ID on the map and in the list. Clear the previous selection. |
| F03.11 | Resolve boundary selections | Must Have | At a shared edge or corner, offer the adjacent cells and allow exactly one active selection. |
| F03.12 | Handle out-of-coverage points | Must Have | Show “Outside coverage” for an unsupported point. Do not copy the nearest cell’s estimate. |

</details>

<details>
<summary><strong>F04 · Current Flood Risk</strong> — 7 Must Have</summary>

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F04.1 | Current level | Must Have | Display Low, Medium, High or Unknown with text and an icon for the selected cell. |
| F04.2 | Explain the level | Must Have | Open an explanation of the level and the inputs actually used. Identify missing evidence. |
| F04.3 | Data mode | Must Have | Distinguish observations, model estimates and samples. Keep estimates separate from official alerts. |
| F04.4 | Source and freshness | Must Have | Show provider, coverage, local timestamp and validity when available. Mark missing metadata. |
| F04.5 | Missing or stale inputs | Must Have | Show Unknown when required inputs are missing or expired. Never substitute Low or the previous level. |
| F04.6 | Current risk by cell | Must Have | Two points in one cell show the same level and timestamp for the same data version. Label the estimate as cell-wide. |
| F04.7 | Missing cell data | Must Have | A covered cell without a valid estimate shows Unknown. Never borrow a neighbour’s value or retain the previous selection. |

</details>

<details>
<summary><strong>F05 · Three-Day Risk Outlook</strong> — 5 Must Have · 1 Plus</summary>

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F05.1 | Three-day outlook | Must Have | Show illustrative levels for today and the next two days in Da Nang local time. Use only validated horizons for operational forecasts. |
| F05.2 | Daily details | Must Have | Selecting a date reveals the area, predicted level, issue time and valid period. |
| F05.3 | Change between days | Plus | Compare adjacent valid levels as rising, steady or falling. Do not bridge missing days. |
| F05.4 | Forecast uncertainty | Must Have | Mark unvalidated outlooks as illustrative. If uncertainty is unknown, say so. Display confidence figures only when validated. |
| F05.5 | Missing forecast days | Must Have | Keep unavailable days Unknown. Never derive missing flood estimates from rainfall alone. |
| F05.6 | Refresh the three-day outlook by cell | Must Have | On a cell change, load that cell’s daily outlook. Ignore late responses from previously selected cells. |

</details>

<details>
<summary><strong>F06 · Seven-Day Rainfall Forecast</strong> — 6 Must Have · 3 Plus</summary>

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F06.1 | Daily amounts | Must Have | Show seven consecutive local dates starting today with daily amounts in mm. |
| F06.2 | Precipitation probability | Plus | Show percentages and their aggregation only when available. Distinguish them from flood probabilities. |
| F06.3 | Bar chart | Must Have | Reveal date and amount on tap or keyboard focus for every daily bar. |
| F06.4 | Accessible table | Must Have | Display the same dates and amounts in a table with accessible column headers. |
| F06.5 | Hourly breakdown | Plus | Expand hourly values only for dates with hourly data. Never divide a daily total into artificial values. |
| F06.6 | Forecast total | Plus | Show the period and sum for selected consecutive dates. Flag incomplete periods instead of reporting a full total. |
| F06.7 | Zero versus missing | Must Have | Distinguish 0 mm from missing data in both views. |
| F06.8 | Coverage and independent loading | Must Have | Verify a real value against its source by place, local date and unit. Show coverage, time and whether it is observed or forecast. Keep other valid panels visible on failure. |
| F06.9 | Preserve rainfall coverage | Must Have | Label the risk grid and actual rainfall coverage separately. A city forecast keeps its city label when a 9 km cell is selected. |

</details>

<details>
<summary><strong>F07 · Flood Alerts and Warnings</strong> — 7 Must Have</summary>

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F07.1 | Risk banner | Must Have | When demo risk rises to Medium, show a yellow “Get ready” header with text and a symbol. Label the estimate as unofficial. |
| F07.2 | Official warning status | Must Have | Distinguish Active, None and Unavailable. Show None only after a fresh successful check. |
| F07.3 | Issuer and affected area | Must Have | Show issuer, affected area and original notice. Do not infer neighbourhood coverage. |
| F07.4 | Warning lifecycle | Must Have | Distinguish issue time, expiry and explicit cancellation. A failed feed does not cancel an alert. |
| F07.5 | Alert details | Must Have | Open the issuer’s notice and any guidance it includes. Keep summaries visually separate from the original wording. |
| F07.6 | Independent states | Must Have | Test all twelve combinations of four risk levels and three official states. Both remain visible. |
| F07.7 | Official warning coverage | Must Have | If a warning intersects only part of a cell, show the issued area without extending the warning to the whole cell. |

</details>

<details>
<summary><strong>F08 · Safety Guidelines</strong> — 5 Plus</summary>

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F08.1 | Priority message | Plus | Show one reviewed priority message for the selected situation. |
| F08.2 | Browse by situation | Plus | Group available authority guidance by before, during and after flooding. |
| F08.3 | Flooded-street scenario | Plus | Selecting “Already flooded outside” opens reviewed information for that scenario without starting navigation. |
| F08.4 | Checklist | Plus | Include only approved items. Allow individual checks and a reset. |
| F08.5 | Source and review date | Plus | Show publisher, source and last review date. Mark unavailable guidance explicitly. |

</details>

<details>
<summary><strong>F09 · Nearby Shelters</strong> — 6 Plus</summary>

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F09.1 | Shelter list | Plus | List verified designated sites for the area. Identify when records are unavailable. |
| F09.2 | Shelter markers | Plus | Highlight the same facility in both views and omit unverified coordinates. |
| F09.3 | Shelter details | Plus | Show name, address, provider, verification time and available facility details. |
| F09.4 | Distance comparison | Plus | Label straight-line distance and its reference point when coordinates are known. Make no travel-time or access claims. |
| F09.5 | Operating status | Plus | Distinguish open, closed and unconfirmed. Stale data cannot establish that a site is open. |
| F09.6 | Contact information | Plus | Cite verified official contacts. Disable actual calls in the demo. |

</details>

<details>
<summary><strong>F10 · Historical Flood Photos</strong> — 9 Plus</summary>

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F10.1 | Area and date filters | Plus | Filter by area and period. If nothing matches, state that no records were found. Floods may still have occurred. |
| F10.2 | Event timeline | Plus | Order reviewed events by date and group multiple reports on the same event. |
| F10.3 | Event details | Plus | Separate event and publication dates. Summarize only documented locations and impacts. |
| F10.4 | Historical map view | Plus | Distinguish verified points from approximate reporting areas and use symbols distinct from current risk. |
| F10.5 | Photo viewer | Plus | Show photos only with reuse permission. Display capture date, location and source. Label missing details as unknown. |
| F10.6 | Archive and article links | Plus | Open public archives and original articles. Link out when image reuse is not permitted. |
| F10.7 | External image search | Plus | Preview a query using a public place name, event date and flood term. Mark external results as unverified. |
| F10.8 | Compare historical evidence | Plus | Compare dated sources side by side. Never infer water depth or present safety from photographs alone. |
| F10.9 | Past reports in a selected cell | Plus | List confirmed events in this cell separately from reports whose approximate area overlaps it. A point report cannot establish cell-wide flooding. |

</details>

<details>
<summary><strong>F11 · Local Flood News Summaries</strong> — 7 Plus</summary>

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F11.1 | Local news feed | Plus | Show relevant articles from permitted sources in reverse publication order. |
| F11.2 | Date and topic filters | Plus | Filter by period or topic such as flooding, transport and recovery. Allow reset. |
| F11.3 | Group duplicate stories | Plus | Group similar reports on one event and retain each original link. |
| F11.4 | Concise summaries | Plus | Summarize reported time, place and impact. Keep conflicting accounts separate and link every summary to its source. |
| F11.5 | Source and timestamps | Plus | Show outlet, publication and update dates, original link and any separate event time. |
| F11.6 | News labels | Plus | Label articles and summaries. News cannot change official alert status. |
| F11.7 | Update failure | Plus | Distinguish no recent news, failed retrieval and stale content. Show the last successful check. |

</details>

<details>
<summary><strong>F12 · Community Flood Reports</strong> — 10 Plus</summary>

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F12.1 | Create a report | Plus | Collect area, observation time and description. Keep submission time separate. |
| F12.2 | Location privacy | Plus | Preview public area precision. Keep home addresses and exact device coordinates private by default. |
| F12.3 | Photo privacy | Plus | Make photos optional. Strip location metadata and allow masking faces and plates or removing the image. |
| F12.4 | Preview and consent | Plus | Preview the public report and confirm consent before submission. The demo sends nothing externally. |
| F12.5 | Browse local reports | Plus | Filter observations by area and time and open their descriptions and photos. |
| F12.6 | Moderation labels | Plus | Identify all posts as community reports. Distinguish unreviewed, reviewed and expired without turning them into official alerts. |
| F12.7 | Manage own reports | Plus | Allow authors to edit or withdraw their reports. Recheck edited submissions. |
| F12.8 | Flag a post | Plus | Allow flags for errors, duplicates and exposed personal information. |
| F12.9 | Review and expiry | Plus | Let moderators review flags and hide posts. Remove expired observations from current views. |
| F12.10 | Show a report at cell level | Plus | Limit public map markers to the reporting cell. A community report cannot change the risk level or official warning status. |

</details>

<details>
<summary><strong>F13 · Terrain & Landslide Risk Map</strong> — 3 Plus</summary>

Proposed for review after data collection. Check Da Nang coverage, reliability, resolution and development effort before scheduling. Optional for the Jan 6 demo.

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F13.1 | Low-lying areas | Plus | Toggle the elevation layer and read the elevation units and criterion used to highlight low ground. Keep it separate from observed flooding. |
| F13.2 | Landslide susceptibility | Plus | Toggle a sourced susceptibility map independently. Explain its classes in the legend. Do not infer landslide risk from elevation alone or present it as a live warning. |
| F13.3 | Coverage and gaps | Plus | Show the source, date and spatial resolution for each layer. Mark areas without data as Unknown and unavailable layers as Unavailable. |

</details>

## Interpretation and data checks

- The proposed 9 km grid describes flood risk at cell level. Confirm boundaries with the dataset. Keep rainfall and official notices at their published coverage.
- Show **Unknown** when risk data is missing or stale. Show **Unavailable** when an official warning check fails. Only a fresh, successful check can establish that no warning is active.
- Label sample data **Simulation**. Validate the three-day outlook before operational use. Disable phone calls, device location access and public submissions in the demo.
- The Week 1 event list is a research deliverable. The F10 photo browser remains Plus. Credit historical photos and link to the source when reuse is restricted. Protect personal details and exact locations in community reports.

[Current mapping and BRD references](../03-analysis/traceability-matrix.md) · [Benchmark notes · SRC-004](https://github.com/ymoo567/26winter_fpt_Group-2/blob/8d60e7b247d6d35017d085b9d14fd993151c492d/docs/02-requirements/feature-list.md#benchmark-notes--src-004-pp-13)
