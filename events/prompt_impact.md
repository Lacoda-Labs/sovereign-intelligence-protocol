# Event: `prompt_impact`

**SIP status**: normative (draft `0.0.0-dogfood`)  
**Schema**: `../schemas/prompt-impact.schema.json`  
**Produced by**: `si-orchestrator` on every Guide turn  
**Consumed by**: Studio 5D UI, Platform, sovereign-store event bus  

## Semantics

After universal 5D classification of a user prompt:

1. **All five** dimensions are evaluated (`evaluations.length === 5`).
2. `source_dimensions` = primary focus (slash `/Xd` boosts matching dim).
3. `affected_dimensions` = dims with `active: true`.
4. `hitl_required` = true when cross-dimension coordination needs **explicit human approval**.

## HITL invariant

If `hitl_required` is true, implementers **must not** auto-advance 5D instance maturity. Emit Sentinel / Guard numbered options; update state only after human selection.

## Related

- OKF turn envelope: `../schemas/okf-envelope.schema.json`
- Architecture: `architecture/11-guide-chat-activity-orchestration-shell.md`
