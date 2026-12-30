> Optional prototype notes. Use the [current matrix](../03-analysis/traceability-matrix.md) for scope. Device location, persistent storage and route previews are simulated.

# Design assumptions and decisions · SAP working draft

SAP is the course label. Its expansion and required template still need confirmation. [4+1 diagrams](architecture.md) · [Software requirements](../02-requirements/SRS.md)

## Prototype evidence

Reviewed **userfriendly(english)(1).html** (SRC-005) on 30 Dec 2026. The file is a design reference, not a production build. Its board annotates 15 decisions and its interactive mode uses sample scenarios.

| Screen | Observed implementation | Decision for review |
|---|---|---|
| First visit | VI, EN, KO, ZH. Starts in English. Location selects Hoi An and skip selects Hai Chau. | Review Vietnamese and English first with both resident groups. Do not imply GPS, automatic locale or saved preferences. |
| Home | Ten named sample areas, three daily risk labels, seven rain bars and a map. Tam Ky shows Unknown. | Check map scope. Keep the seven-day table requested by the PO as an accessible equivalent. |
| Medium | Header changes and Hoi An offers a route preview. | Treat header as F09 presentation. Keep official notices independent. |
| High | Scenario opens a route with sample shelter, navigation state and a flooded-outside branch. | Keep previews behind an explicit simulation action. No automatic live routing, phone calls or unverified instructions. |

## Data contract

Use a stable area ID and request ID. Each series includes provider, coverage, update timestamp with offset, validity period and mode (sample, observed or estimated). Use Asia/Ho_Chi_Minh for display. Preserve a missing value as null and a measured zero as 0.

The prototype selects rain arrays by risk scenario, including for unknown areas. Replace that coupling with independent local-date rainfall records. Distinguish estimate level (Low, Medium, High, Unknown) from issuer feed state (active, none, unavailable). Missing or stale evidence cannot establish safety.

## Open decisions

- BA and PO — Confirm geographic coverage, languages, timeline and chart/table presentation. The three-day outlook is illustrative.
- SE — Verify provider access, coverage, freshness policy and free-host limits before live integration.
- Designer and tester — Review translated copy, accessibility and whether route concepts should remain entirely outside the demo. Claims about offline availability, shelter safety and notifications need independent evidence.

**Review evidence** — Source SHA-256 `4b3af367c9e3609ed97408908b3125aa9a82f19bb35d62a3371adf9df56496c3`. Rendering functions generated markup for eight screen states across four locales. Browser interaction, actual layout, GPS, persistence and offline routing remain unverified.
