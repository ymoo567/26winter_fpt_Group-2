# Architecture review · 4+1

[Design inputs](SAP.md) · [Story mapping](../03-analysis/traceability-matrix.md) · [Development plan](../05-development/dev_plan.md)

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

Use case overview in Mermaid flowchart notation. Both resident groups can perform every action. The demonstration controls belong to the reviewer.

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
  A["Choose language"] --> B{"Area selection"}
  B -->|Manual| C["Select on map or list"]
  B -->|Skip| D["Show labeled demo area"]
  B -->|Location requested| E{"Permitted and supported?"}
  E -->|No| C
  E -->|Yes| F["Confirm matched area"]
  C --> G["Read area snapshot"]
  F --> G
  D --> G
  G --> H{"Estimate valid?"}
  H -->|No| I["Unknown"]
  H -->|Yes| J["Show level and horizon"]
  I --> K["Show rainfall and independent official status"]
  J --> K
  K --> L{"Explicit demo preview?"}
  L -->|No| M["Stay on overview"]
  L -->|Yes| N["Sample route only"]
  N -->|Stop or back| M
  N -->|Already flooded| O["End preview and show source status"]
```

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
  UI["Dashboard"] --> A["Language and area state"]
  UI --> V["Rain, risk and notice panels"]
  V --> S["Snapshot service"]
  S --> P["Source adapters"]
  S --> F["Scenario fixtures"]
  D["Preview controls"] --> F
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
