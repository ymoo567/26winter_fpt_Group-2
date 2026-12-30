# Architecture review · 4+1

[Mobile scope](../02-requirements/feature-list.md) · [Story mapping](../03-analysis/traceability-matrix.md) · [Development plan](../05-development/dev_plan.md)

The diagrams describe a proposed implementation. The HTML prototype uses local fixtures. External integrations, hosting and models remain unverified. D01 adds context to the four views and their shared scenarios.

## D01 · System context

```mermaid
flowchart TB
  U["Local Vietnamese and foreign residents"] -->|Choose area and language| S["Da Nang flood information web app"]
  S -->|Forecast and source status| U
  M["Map and hazard providers"] -->|Boundaries and hazard layers| S
  W["Weather and gauge providers"] -->|Observations and forecast| S
  A["Official warning publisher"] -->|Issued notices| S
```

## D02 · Scenarios (+1)

Use case overview in Mermaid flowchart notation. Both resident groups share the main flow. The demonstration controls belong to the reviewer.

```mermaid
flowchart LR
  R["Resident"] --> L(["Choose language"])
  R --> A(["Select or switch area"])
  R --> C(["Compare rain and risk"])
  R --> W(["Check official status"])
  P["Reviewer"] --> D(["Preview simulated route"])
```

### Activity · Area selection and escalation

```mermaid
flowchart TD
  A["M01 Language"] --> B{"M02 Area choice"}
  B -->|List or simulated location| C["M07 Confirm area"]
  B -->|Skip| D["M03 Labeled default"]
  D --> C
  C --> E["M04 Estimate or Unknown"]
  E --> F["M05 Three daily levels"]
  F --> G["M06 Seven rainfall bars"]
  G -->|Switch area| C
  G --> H{"Demo scenario"}
  H -->|Medium| I["M08 Header and M09 one action"]
  I -->|Preview| J["M10 Sample route and offline state"]
  H -->|High fixture only| K["M11 Open sample view"]
  H -->|Low or Unknown| P["Remain on overview"]
  K --> L["M12 Illustrative time"]
  L --> J
  J --> M["M13 Sample directions and M14 shelter"]
  M -->|Stop or back| G
  M -->|Already flooded| N["M15 Stop cues and show sample checklist"]
  N -->|Return| J
```

Only explicit demo controls can initiate this scenario. Issuer status is independent of M04 and M08. The preview never triggers calls, GPS requests or actual directions.

## D03 · Logical view and code detail

UML class sketch for the selected-area snapshot. The UI reads these records independently. An absent warning feed cannot be represented by an empty list alone.

```mermaid
classDiagram
  class AreaSnapshot {
    +String areaId
    +String requestId
  }
  class RainDay {
    +Date localDate
    +Number mm
  }
  class RiskEstimate {
    +String level
    +String horizon
  }
  class WarningFeed {
    +String status
    +String issuer
  }
  class Evidence {
    +String source
    +String updatedAt
    +String coverage
    +String mode
  }
  AreaSnapshot "1" --> "0..7" RainDay
  AreaSnapshot "1" --> "0..*" RiskEstimate
  AreaSnapshot "1" --> "1" WarningFeed
  RainDay --> Evidence
  RiskEstimate --> Evidence
  WarningFeed --> Evidence
```

## D04 · Process view

```mermaid
sequenceDiagram
  actor R as Resident
  participant UI as Dashboard
  participant S as Snapshot service
  participant P as Source adapters
  R->>UI: Select area
  UI->>S: Area ID and request ID
  par Rain
    S->>P: Get daily forecast
    P-->>S: Dated values or gaps
  and Risk
    S->>P: Get estimate
    P-->>S: Valid interval or Unknown
  and Notices
    S->>P: Check official feed
    P-->>S: Active, none or unavailable
  end
  S-->>UI: Snapshot with source metadata
  alt Current request
    UI-->>R: Render independently available panels
  else Superseded request
    UI->>UI: Discard late snapshot
  end
```

Each adapter has a finite deadline. A timeout affects only its own data. In sample mode no external calls are needed.

## D05 · Development view

```mermaid
flowchart TB
  UI["Dashboard"] --> A["M01–M03 language and area state"]
  UI --> V["M04–M09 overview and warning header"]
  V --> S["Snapshot service"]
  S --> P["Source adapters"]
  S --> F["Scenario fixtures"]
  D["M10–M15 isolated preview"] --> F
  P --> C["Coverage and freshness checks"]
```

## D06 · Physical view

```mermaid
flowchart LR
  B["Phone or desktop browser"] -->|HTTPS| H["Free static host"]
  H -->|Web bundle and sample data| B
  B -.->|Optional HTTPS| S["Server adapter"]
  S -.->|Read only| A["Approved data providers"]
  M["Offline model experiment"] -.->|Reviewed outputs only| S
```

Solid lines show the proposed demo. Dashed paths require provider, resource and deployment checks. A static demo must never depend on a developer laptop.
