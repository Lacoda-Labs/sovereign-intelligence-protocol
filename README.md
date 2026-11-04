# Sovereign Intelligence Protocol

Specification for a sovereign, human-in-the-loop intelligence stack. This repository is the protocol. It is not a product and it does not deploy anything.

| Surface | What it is |
|---------|------------|
| https://github.com/Lacoda-Labs/sovereign-intelligence-protocol | This specification |
| https://lacoda.si | The Lacoda SI product, one implementation |
| https://lacoda.ai | The public marketing site |

**sip_version:** `0.0.0-dogfood`

Lacoda Labs is the steward. The license is Apache-2.0.

## What is normative

| Path | Content |
|------|---------|
| `agents.md` | Agent profile, persona, model stack, approval, HIP notice |
| `events/` | `prompt_impact` and `governance_event` envelopes |
| `schemas/` | JSON Schema for the agent profile, prompt impact, and OKF envelope |
| `tenant-lifecycle.md` | Signup, onboarding, and account deletion |
| `conformance/` | Vectors and the claims they lock |

Schema `$id` values use `https://sip.lacoda.ai/schemas/…`. Those are identifiers.

A conformant stack implements the states, envelopes, and vectors here. Field names may differ where the document says so. Lacoda's orchestrator is one implementation. This repository does not include that runtime.

Later modules (full 5D state, an MCP surface, deployment profiles, reference runtimes) are follow-on work. This publish does not freeze SIP v0.
