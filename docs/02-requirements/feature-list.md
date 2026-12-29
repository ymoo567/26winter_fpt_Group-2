# Feature list · Da Nang

[Project overview](../../README.md) · [BRD](BRD.md) · [Week 1 plan](../05-development/weekly-plan.md)

**Team proposal · 29 Dec 2026 · SRC-004** — The team proposed these priorities for review against mentor requests, user value, public data availability and one-month feasibility. The PO still needs to confirm the release scope.

**6 January walkthrough** — Choose an area on the map, read the seven-day rainfall table and check warning status. Show source and freshness. Use clearly marked simulations for missing demo inputs. A working walkthrough does not validate a flood model.

## Must Have · Proposed one-month MVP

| ID | Feature | What the user can check | BRD |
|---|---|---|---|
| F01 | Interactive Map of Da Nang | Zoom and pan across the city. | BR-006 |
| F02 | Flood-Prone Area Visualization | Identify areas susceptible to flooding using available hazard data. | BR-002 |
| F03 | Flood Risk Prediction | See estimated future risk for a selected area and a stated time window. | BR-007 |
| F04 | Color-Coded Risk Levels and Legend | Read Low, Medium, High or Unknown alongside the colors. | BR-008 |
| F05 | 7-Day Rainfall Forecast | Compare daily rainfall for seven days. Use a table for the PO demo. A chart can supplement it. | BR-001 |
| F06 | Latest Rainfall Monitoring | Check the latest rainfall value and whether it is measured or estimated. | BR-009 |
| F07 | Location Search | Find a named place within Da Nang. | BR-010 |
| F08 | Location-Based Detailed Information | Inspect rainfall, risk and forecast details for the selected area. | BR-011 |
| F09 | Flood Early Warning Banner | See elevated estimated risk separately from official warning status. | BR-005, BR-012 |
| F10 | Data Source and Update Time Display | See the provider, update time and any missing data. | BR-013 |

## Should Have · Recommended

| ID | Feature | User outcome |
|---|---|---|
| F11 | Cumulative Rainfall Monitoring | Compare totals over the previous 24, 48 and 72 hours. |
| F12 | Flood Risk Timeline | Explore predicted risk by date or time. |
| F13 | River Water Level and Discharge Monitoring | Compare available river level and flow trends. |
| F14 | Flood Risk Factor Explanation | See the main factors behind an estimate. |
| F15 | Map Layer Selection | Toggle rainfall, rivers, susceptibility and predicted risk independently. |
| F16 | Current Location Detection | Opt in to location access or continue with manual selection. |
| F17 | Emergency Shelter and Safety Information | Find verified shelters, official notices and guidance. |

## Could Have · Optional

| ID | Feature | User outcome |
|---|---|---|
| F18 | Historical Flood Records | Explore events by date and place. |
| F19 | Observed Flood Extent Map | Check observed flooding from available official or satellite data. |
| F20 | Favorite Locations and Alert Notifications | Save places and opt in to relevant alerts. |

## Interpretation and data checks

- **Low, Medium, High** are estimated levels. **Unknown (No data)** means the risk cannot be assessed. Never substitute Low. Keep the text visible alongside color.
- Distinguish long-term susceptibility (F02), future estimates (F03), official warnings (F09) and observed flooding (F19). The seven-day rainfall window does not determine the flood prediction horizon.
- Check OpenStreetMap coverage and tile usage terms, weather APIs, historical rainfall, local gauges, discharge, elevation and inundation records. Investigate access back to 2020 and record actual coverage and gaps.
- Choose the in-house AI scope, horizon and thresholds only after validating data. Label experimental results **Estimated** and sample data **Simulation**.
- Retain low-lying terrain (BR-003) and landslides (BR-004) as separate team requests outside this ranking. Elevation as a model input does not automatically deliver a terrain layer.

## Benchmark notes · SRC-004, pp. 1–3

The first four are the team's priority references. Links are from the team PDF. These are design examples, not confirmed data feeds.

| Reference | Design idea |
|---|---|
| [Google Flood Hub](https://cities.google/flood-hub) | Local forecasts, river charts and advance alerts |
| [JMA KIKIKURU](https://www.jma.go.jp/jma/kishou/know/bosai/riskmap_flood.html) | Color legend and changes in short-term risk |
| [South Korea Flood Hazard Map](https://www.floodmap.go.kr/nation/) | Depth layers, area search and details |
| [Da Nang Smart City](https://muangap.danang.gov.vn/) | Local observations, reports and shelters |
| [Copernicus GloFAS](https://global-flood.emergency.copernicus.eu/) | Compare observed and forecast river conditions |
| [NOAA National Water Prediction Service](https://water.noaa.gov/) | Gauge charts, thresholds and flood history |
| [UK Check for Flooding](https://check-for-flooding.service.gov.uk/) | Separate current warnings from longer-term exposure |
