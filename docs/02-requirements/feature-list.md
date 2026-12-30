# Feature list · Da Nang flood alerts

[Project overview](../../README.md) · [BRD](BRD.md) · [Week 1 plan](../05-development/weekly-plan.md) · [Previous mapping](#previous-ids-and-brd-references)

**Team review draft** · 12 features · 90 checks · 40 Must Have and 50 Plus

Use the feature list to design the mobile mockup. A resident can select an area, compare flood risk with rainfall and check official warnings. Keep language and location in shared settings. Use **Home** and **Map** for the core flow. Add **Safety** and **News** as their content becomes available.

## Must Have · 7 core features

Build the rows marked **Must Have** for the proposed first demo. The two count columns show how many checks belong to each priority. Some core features include optional extensions.

| ID | Feature | What residents can do | Must Have | Plus |
|---|---|---|---|---|
| F01 | Language selection | Switch between Vietnamese, English, Korean and Chinese without losing the selected area. | 4 | 1 |
| F02 | Location selection | Choose an area manually, skip setup or select a grid cell. | 3 | 4 |
| F03 | Interactive flood map | Explore the 9 km grid, zoom, read the legend and select a cell for details. | 11 | 1 |
| F04 | Current flood risk | Read the selected cell’s level, source and update time, including any gaps. | 6 | 1 |
| F05 | Flood risk outlook | Compare three illustrative daily levels for the selected cell. | 3 | 3 |
| F06 | Seven-day rainfall forecast | Compare seven local dates in a bar chart and an accessible table. | 6 | 3 |
| F07 | Flood alerts and warnings | Check estimated risk and official warning status independently. | 7 | 0 |

## Plus · 5 additional features

Add these after the core flow works and the relevant sources, rights and safeguards are ready. Include the privacy, attribution and moderation checks whenever the corresponding feature ships.

| ID | Feature | What residents can do | Must Have | Plus |
|---|---|---|---|---|
| F08 | Safety guidelines | Find reviewed guidance and checklists for a specific situation. | 0 | 5 |
| F09 | Nearby shelters | View designated sites, distance and confirmed operating status. | 0 | 6 |
| F10 | Historical flood records and photos | Look up past events, photographs and source articles by place and date. | 0 | 9 |
| F11 | Local flood news summaries | Scan local reporting with dates, source links and clear labels. | 0 | 7 |
| F12 | Community flood reporting | Submit and browse moderated observations with privacy controls. | 0 | 10 |

## How the 9 km grid works

The proposed risk layer uses a **nominal 9 km grid**. Confirm cell boundaries and IDs against the team dataset before connecting live data. Map zoom changes the view only. The grid does not establish street-level accuracy.

| When a resident… | Expected result | Checks |
|---|---|---|
| Selects a point or a place spanning multiple cells | Highlight one cell. Offer a choice for a shared boundary or a place that spans cells. | F02.7, F03.9–F03.11 |
| Moves within a cell or selects another one | Keep the same estimate within a cell for the same data version. Refresh the outlook on a cell change. | F04.6, F05.6 |
| Selects an unsupported area or a cell with missing data | Distinguish **Outside coverage** from **Unknown**. Never borrow an adjacent value. | F03.12, F04.7 |
| Compares different sources | Keep rainfall at provider coverage and warnings at the issuing authority’s coverage. | F06.9, F07.7 |
| Explores history or shares a report | Separate past events and community reports from forecasts. Limit the public report location to a cell. | F10.9, F12.10 |

**Demo limits** — Label sample data clearly. Use Da Nang local time. A three-day risk outlook is illustrative until validated. Do not collect actual device coordinates, send notifications, submit public reports, start navigation or place calls during the demo. Missing data cannot establish safety.

## Detailed feature checks

Expand a feature to see the individual actions and expected results. The numbers identify functions. Priority is set per row.

<details>
<summary><strong>F01 · Language selection</strong> — 5 checks</summary>

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F01.1 | Default language | Must Have | Start in a supported device language. Otherwise open the language picker. |
| F01.2 | Language picker | Must Have | Offer Tiếng Việt, English, 한국어 and 中文 using their native names. |
| F01.3 | In-session switching | Must Have | Switching language from any menu updates navigation, legends, risk labels and status messages. |
| F01.4 | Preserve context | Must Have | Keep the selected area, date, forecast values and map view after a language change. |
| F01.5 | Remember language | Plus | Restore the preferred language when storage is available. Keep the current session usable if storage is blocked. |

</details>

<details>
<summary><strong>F02 · Location selection</strong> — 7 checks</summary>

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F02.1 | Place search | Plus | Match supported names with or without Vietnamese diacritics. Offer the list if no match is found. |
| F02.2 | Manual area selection | Must Have | Display the same selected name on the home screen and map. |
| F02.3 | Use current location | Plus | Check permission only on request. The demo uses a labelled sample without reading coordinates. |
| F02.4 | Fallback selection | Plus | Offer manual selection after a denial, failed lookup or out-of-coverage result. |
| F02.5 | Skip setup | Must Have | Open the overview without location access. Clearly identify any default area. |
| F02.6 | Manage home area | Plus | Remember the area only with consent. Let users replace or clear it without storing exact coordinates. |
| F02.7 | Match a point to a cell | Must Have | Resolve a point to its 9 km grid ID. If a named area spans several cells, offer those cells for selection rather than choosing an arbitrary point. |

</details>

<details>
<summary><strong>F03 · Interactive flood map</strong> — 12 checks</summary>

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
<summary><strong>F04 · Current flood risk</strong> — 7 checks</summary>

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F04.1 | Current level | Must Have | Display Low, Medium, High or Unknown with text and an icon for the selected cell. |
| F04.2 | Explain the level | Plus | Open an explanation of the level and the inputs actually used. Identify missing evidence. |
| F04.3 | Data mode | Must Have | Distinguish observations, model estimates and samples. Keep estimates separate from official alerts. |
| F04.4 | Source and freshness | Must Have | Show provider, coverage, local timestamp and validity when available. Mark missing metadata. |
| F04.5 | Missing or stale inputs | Must Have | Show Unknown when required inputs are missing or expired. Never substitute Low or the previous level. |
| F04.6 | Current risk by cell | Must Have | Two points in one cell show the same level and timestamp for the same data version. Label the estimate as cell-wide. |
| F04.7 | Missing cell data | Must Have | A covered cell without a valid estimate shows Unknown. Never borrow a neighbour’s value or retain the previous selection. |

</details>

<details>
<summary><strong>F05 · Flood risk outlook</strong> — 6 checks</summary>

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F05.1 | Three-day outlook | Must Have | Show illustrative levels for today and the next two days in Da Nang local time. Use only validated horizons for operational forecasts. |
| F05.2 | Daily details | Plus | Selecting a date reveals the area, predicted level, issue time and valid period. |
| F05.3 | Change between days | Plus | Compare adjacent valid levels as rising, steady or falling. Do not bridge missing days. |
| F05.4 | Forecast uncertainty | Plus | Show only supported uncertainty information. Do not invent confidence percentages. |
| F05.5 | Missing forecast days | Must Have | Keep unavailable days Unknown. Never derive missing flood estimates from rainfall alone. |
| F05.6 | Refresh the three-day outlook by cell | Must Have | On a cell change, load that cell’s daily outlook. Ignore late responses from previously selected cells. |

</details>

<details>
<summary><strong>F06 · Seven-day rainfall forecast</strong> — 9 checks</summary>

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F06.1 | Daily amounts | Must Have | Show seven consecutive local dates starting today with daily amounts in mm. |
| F06.2 | Precipitation probability | Plus | Show percentages and their aggregation only when available. Distinguish them from flood probabilities. |
| F06.3 | Bar chart | Must Have | Reveal date and amount on tap or keyboard focus for every daily bar. |
| F06.4 | Accessible table | Must Have | Display the same dates and amounts in a table with accessible column headers. |
| F06.5 | Hourly breakdown | Plus | Expand hourly values only for dates with hourly data. Never divide a daily total into artificial values. |
| F06.6 | Forecast total | Plus | Show the period and sum for selected consecutive dates. Flag incomplete periods instead of reporting a full total. |
| F06.7 | Zero versus missing | Must Have | Distinguish 0 mm from missing data in both views. |
| F06.8 | Coverage and independent loading | Must Have | Display forecast source, coverage and time. A failed forecast must leave valid risk and warning panels intact. |
| F06.9 | Preserve rainfall coverage | Must Have | Label the risk grid and actual rainfall coverage separately. A city forecast keeps its city label when a 9 km cell is selected. |

</details>

<details>
<summary><strong>F07 · Flood alerts and warnings</strong> — 7 checks</summary>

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
<summary><strong>F08 · Safety guidelines</strong> — 5 checks</summary>

| ID | Subfeature | Priority | Acceptance check |
|---|---|---|---|
| F08.1 | Priority message | Plus | Show one reviewed priority message for the selected situation. |
| F08.2 | Browse by situation | Plus | Group available authority guidance by before, during and after flooding. |
| F08.3 | Flooded-street scenario | Plus | Selecting “Already flooded outside” opens reviewed information for that scenario without starting navigation. |
| F08.4 | Checklist | Plus | Include only approved items. Allow individual checks and a reset. |
| F08.5 | Source and review date | Plus | Show publisher, source and last review date. Mark unavailable guidance explicitly. |

</details>

<details>
<summary><strong>F09 · Nearby shelters</strong> — 6 checks</summary>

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
<summary><strong>F10 · Historical flood records and photos</strong> — 9 checks</summary>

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
<summary><strong>F11 · Local flood news summaries</strong> — 7 checks</summary>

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
<summary><strong>F12 · Community flood reporting</strong> — 10 checks</summary>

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

## Previous IDs and BRD references

This draft uses **F01–F12**. The [previous 15-feature list](https://github.com/ymoo567/26winter_fpt_Group-2/blob/e11490bae86d946aa41fc84eebc581b82fd095e1/docs/02-requirements/feature-list.md), [screen-to-test matrix](../03-analysis/traceability-matrix.md) and [backlog](backlog.md) use earlier IDs. Match by function using this table. For example, the seven-day forecast is still F06 / M06, but the current F07 warning banner corresponds to the earlier M08.

| Current ID | Previous feature / mockup | Related BRD scope |
|---|---|---|
| F01 | F01 / M01 | BR-014 |
| F02 | F02 / M02, F03 / M03 | BR-006, BR-014. Search relates to deferred BR-010. |
| F03 | F07 / M07 | BR-006, BR-008, BR-011 |
| F04 | F04 / M04 | BR-008, BR-012, BR-013 |
| F05 | F05 / M05 | BR-007. Three days is illustrative. |
| F06 | F06 / M06 | BR-001, BR-013 |
| F07 | F08 / M08 | BR-005, BR-012, BR-015 |
| F08 | F09 / M09, F15 / M15 | BR-015 covers the priority message only. |
| F09 | F14 / M14 | BR-016 covers sample previews only. |
| F10 | — | New proposal. Historical evidence is distinct from BR-002. |
| F11 | — | New proposal. No direct BR. |
| F12 | — | New proposal. No direct BR. |

The previous F10–F13 route preview, automatic switching, flood onset time and walking directions are outside this proposal. F08 retains the flooded-street situation from the earlier F15 as a guidance topic only. Historical photos link to evidence without reconstructing flood scenes.

**Review status** — The [BRD requirements](BRD.md#7-business-requirements-and-acceptance-checks) provide context. The team and Product Owner still need to confirm priorities, grid coverage, forecast horizon and new features. The [original monthly proposal](https://github.com/ymoo567/26winter_fpt_Group-2/blob/8d60e7b247d6d35017d085b9d14fd993151c492d/docs/02-requirements/feature-list.md) retains its own numbering and benchmarks.
