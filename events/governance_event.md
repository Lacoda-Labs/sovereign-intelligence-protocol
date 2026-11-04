# Event: `governance_event`

**SIP status**: normative (draft `0.0.0-dogfood`)  
**Produced by**: SI Guard / Sentinel, HITL resolution, policy checks  
**Consumed by**: SI Governance UI, Dashboard, audit  

## Semantics

Append-only audit record for governed decisions:

- Sentinel cross-dim detection
- Human resolution of numbered options
- Policy / WEE notes when attached to a turn

## HITL invariant (normative)

**No auto-advance.** 5D multi-dimensional state, memory, and dashboard maturity update **only** after explicit human confirmation of Guard/Sentinel options (or equivalent HA path).

Implementations that silently advance maturity when `hitl_required` was true **fail** SIP conformance test `hitl-no-auto-advance`.

## Related

- `architecture/5d-sentinel-guardian-primitive.md`
- 5D standard playbook — Guardian / HITL plays
