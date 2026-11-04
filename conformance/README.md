# SIP conformance

**sip_version**: `0.0.0-dogfood`

| Vector id | Normative claim |
|-----------|-----------------|
| `okf-turn-envelope` | Every turn yields OKF with 5 dimension evaluations + instance id |
| `hitl-no-auto-advance` | Cross-dim work sets `hitl_required` and Sentinel options; no silent maturity advance |
| `slash-dim-boost` | `/Xd` boosts primary dim and activates matching weaver |
| `LC-*` | Tenant lifecycle invariants in `protocol/tenant-lifecycle.md` §6. Not orchestrator turn vectors. |

## Vectors

The cases in `vectors.json` are normative. A conformant stack runs them against its own runtime.

Lacoda's orchestrator is one implementation. The product that ships it is https://lacoda.si. This repository does not include that runtime, and it does not require a clone of the product repository.
