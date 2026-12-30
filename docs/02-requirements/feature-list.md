# Feature list · Da Nang

[Project overview](../../README.md) · [BRD](BRD.md) · [Week 1 plan](../05-development/weekly-plan.md)

**Team proposal** — The Product Owner will review the seven core features and five additional features before confirming the release scope.

**6 January walkthrough** — Choose a language and an area, check flood risk on the map, compare seven days of rainfall and check the official warning status.

## Must Have · Proposed one-month MVP

| ID | Feature | What the user can check | BRD |
|---|---|---|---|
| F01 | Language Picker | Choose Tiếng Việt, English, 한국어 or 中文. Switch languages without losing the selected area. | BR-014 |
| F02 | Location Selection | Choose an area from a list or skip setup and select it later without sharing a location. | BR-006, BR-014 |
| F03 | Interactive Flood Map | Zoom, pan and select a 9 km grid cell. Use the legend to interpret risk colours and symbols. | BR-006, BR-008, BR-011 |
| F04 | Current Flood Risk | Check the selected cell’s estimated level (Low, Medium, High or Unknown), source and update time. | BR-008, BR-012, BR-013 |
| F05 | Three-Day Risk Outlook | Compare estimated risk for today and the next two days. The demo uses illustrative values. | BR-007 |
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

## Interpretation and data checks

- The proposed 9 km grid describes flood risk at cell level. Confirm boundaries with the dataset. Keep rainfall and official notices at their published coverage.
- Show **Unknown** when risk data is missing or stale. Show **Unavailable** when an official warning check fails. Only a fresh, successful check can establish that no warning is active.
- Label sample data **Simulation**. Validate the three-day outlook before operational use. Disable phone calls, device location access and public submissions in the demo.
- Credit historical photos and link to the source when reuse is restricted. Protect personal details and exact locations in community reports.

[Detailed feature checks](https://github.com/ymoo567/26winter_fpt_Group-2/blob/ebd12cf7efedb0f7391996517873b21994eeb96c/docs/02-requirements/feature-list.md#detailed-feature-checks) · [Previous IDs and BRD references](https://github.com/ymoo567/26winter_fpt_Group-2/blob/ebd12cf7efedb0f7391996517873b21994eeb96c/docs/02-requirements/feature-list.md#previous-ids-and-brd-references) · [Benchmark notes · SRC-004](https://github.com/ymoo567/26winter_fpt_Group-2/blob/8d60e7b247d6d35017d085b9d14fd993151c492d/docs/02-requirements/feature-list.md#benchmark-notes--src-004-pp-13)
