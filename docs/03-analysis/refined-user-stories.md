# Refined stories · Design-informed draft

[Initial stories](user-stories.md) · [Mock-up decisions](../04-design/SAP.md) · [Traceability](traceability-matrix.md)

Proposed acceptance criteria for team review. Start each case on the named screen with test fixtures only.

## US-001

**Language and first visit · P1** — First visit and header menu. [TASK-002](../dev_tasks/task_002.md)

- AC-001A — Switch from Vietnamese to English after selecting an area. Labels and dates change together. The area, risk and data source stay unchanged.
- AC-001B — The device language is unsupported. Offer the language picker and a documented fallback. No setup step blocks entry.

## US-002

**Area selection · P0** — First visit → area list → home. [TASK-003](../dev_tasks/task_003.md)

- AC-002A — Choose Hải Châu manually and then change the area from the map. Both controls update the same area ID, heading and detail panel. Keyboard selection works.
- AC-002B — Skip setup or decline location access. Offer manual choice. Label any default area as a demo selection. Never claim it is the user’s location.

## US-003

**Local data · P0** — Area detail and source footer. [TASK-004](../dev_tasks/task_004.md)

- AC-003A — Load two areas with different update times and one city-wide observation. Each value has a source, time, unit and coverage. A city reading keeps its city label. Measured and estimated rainfall are distinct.
- AC-003B — A late response for the previous area arrives after a new selection. Discard the previous response. Missing fields show Unavailable rather than a fabricated value.

## US-004

**Risk overview · P0** — Home → status header and three daily cards. [TASK-005](../dev_tasks/task_005.md)

- AC-004A — Load a Medium fixture with daily values Medium, High, Medium. Show the current estimate and three individually dated sample cards with words, icons and colors. Label the outlook as simulated.
- AC-004B — Risk inputs are missing for Tam Ky. Show Unknown and suppress any unsupported forecast. Never infer Low or a route from missing inputs.

## US-005

**Rainfall · P0** — Home → seven rainfall bars. [TASK-006](../dev_tasks/task_006.md)

- AC-005A — Open a forecast containing seven local dates and a verified zero. Show seven ordered dates in Da Nang time with millimeters and an accessible table. Preserve zero as 0 mm.
- AC-005B — One rainfall date is missing while risk is unavailable. Mark that date Unavailable. Keep independently sourced rainfall visible. Never derive rainfall from a risk label.

## US-006

**Warnings · P0** — Medium and High header → warning details. [TASK-007](../dev_tasks/task_007.md)

- AC-006A — Display a High simulation alongside a valid empty authority response. Label the estimate Simulation. Show No active warnings only for a current successful query covering the area. Do not issue an evacuation instruction.
- AC-006B — The issuer feed is stale or offline. Display Official status unavailable. A valid official warning remains visible even if model risk is Unknown.

## US-007

**Hazard layers · P1** — Map → layer legend. [TASK-008](../dev_tasks/task_008.md)

- AC-007A — Compare a historical hazard polygon with a dated observation. Source, time and type are readable for each. Hatching alone never indicates a currently closed road.
- AC-007B — No verified extent, elevation or landslide source exists. Hide unsupported overlays or label them as samples. Record the coverage gap.

## US-008

**Shelter preview · Review only** — Medium preview → High scenario → stop / already flooded / back. [TASK-009](../dev_tasks/task_009.md)

- AC-008A — Enter the preview explicitly and test back, stop and the flooded-road branch. All sample screens retain a simulation label. The user can leave the preview. A simulated high state cannot initiate real navigation or a call.
- AC-008B — The cached route is stale or unavailable. Show no live route or safety claim. Never promote an offline sample to verified guidance.

## US-009

**Prediction feasibility · P1** — Risk details → model evidence. [TASK-010](../dev_tasks/task_010.md)

- AC-009A — Review a proposed forecast against dated observations. Document target, horizon, input availability at issue time, chronological split, baseline and evaluation measures.
- AC-009B — No reliable event labels or aligned observations exist. Record a no-go decision for live estimates. Retain a labeled demonstration only.

## US-010

**Demo review · P0** — First visit → area → dashboard → failure recovery. [TASK-011](../dev_tasks/task_011.md)

- AC-010A — Select an area on a phone-sized display, read the rain table and inspect warning status. All core steps work in the reviewed language. Record build, fixture IDs, results and screenshot evidence.
- AC-010B — Reload with all external feeds unavailable. Explicit gaps remain visible. Simulation is labeled throughout. No sample is promoted to a live result.
