# TASK-004 · Normalize area data and provenance

**SE · P0 · Awaiting review**

[Plan](../05-development/dev_plan.md) · [US-003](../03-analysis/refined-user-stories.md#us-003) · [D03 D04 D05](../04-design/architecture.md) · [TC-003](../07-verification/test-plan.md)

**Inputs** — FR-003 · F06 F08 F10 · Prerequisite tasks 001.

Define the snapshot contract in SAP. Build labeled fixtures plus adapters only for approved sources. Test request order, coverage and missing timestamps.

## Verification

- [ ] Load two areas with different update times and one city-wide observation. Each value has a source, time, unit and coverage. A city reading keeps its city label. Measured and estimated rainfall are distinct.
- [ ] A late response for the previous area arrives after a new selection. Discard the previous response. Missing fields show Unavailable rather than a fabricated value.
- [ ] Attach the change or decision and supporting test evidence.

Review — reviewer / decision / date / evidence link: unassigned.
