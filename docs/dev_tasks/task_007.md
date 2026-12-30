# TASK-007 · Separate estimates and official notices

**Developer · P0 · Awaiting review**

[Plan](../05-development/dev_plan.md) · [US-006](../03-analysis/refined-user-stories.md#us-006) · [D02 D04](../04-design/architecture.md) · [TC-006](../07-verification/test-plan.md)

**Inputs** — FR-006 · F09 F10 · Prerequisite tasks 005.

Implement independent state fields and an issuer panel. Test active, empty and unavailable official responses against all four risk states.

## Verification

- [ ] Display a High simulation alongside a valid empty authority response. Label the estimate Simulation. Show No active warnings only for a current successful query covering the area. Do not issue an evacuation instruction.
- [ ] The issuer feed is stale or offline. Display Official status unavailable. A valid official warning remains visible even if model risk is Unknown.
- [ ] Attach the change or decision and supporting test evidence.

Review — reviewer / decision / date / evidence link: unassigned.
