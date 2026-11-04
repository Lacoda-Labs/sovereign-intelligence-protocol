# SIP agent profile

**SIP status**: normative (draft `0.0.0-dogfood`)  
**Schema**: `schemas/agent-profile.schema.json`  
**Product taxonomy**: `architecture/09-si-agents-taxonomy-registry.md`  
**Runtime boundary**: `architecture/20-adk-geap-interop-and-agent-runtime-boundary.md`

A conformant stack treats an agent as a **registry profile** plus a **turn harness**. The profile is the standing definition. The harness decides when that profile runs, which tools it may call, and where a human must decide. A persona document by itself is not an implementation.

## Profile

The registry profile is the source of the agent's voice and standing context.

| Field | Meaning |
|-------|---------|
| `id` | Stable routing slug (`si-guide`). Not the cryptographic uid. |
| `public_id` | Public identity. Empty until the vault issues it. |
| `name`, `title` | Display name and role title. |
| `specialization` | What the agent is for. |
| `description` | Directory summary. |
| `persona` | Standing instructions given to the model when this profile generates text. Purpose, specialization, and the rules that must hold on every turn live here. |
| `deployment` | `sovereign`, `hybrid`, or `frontier`. |

**Persona rule.** When a role generates text, the implementation MUST use that profile's `persona` as the system instructions. Room history, retrieval, tool results, and the current prompt are turn inputs. They are not copied into the persona. If the profile has no persona, a conformant stack MAY use a named fallback for that role and MUST treat the fallback as missing profile data, not as a second source of truth.

**Identity.** The public id is the uid. The private key stays in the customer vault and is never placed in the profile, the prompt, or a client. A wallet key, when enabled, is derived in that same custody. Spend is a separate policy. The model does not receive secret key material.

## Model stack

Each generating profile has one **default** model and an ordered list of **backups**.

A backup is eligible when the default is slow, not responding, misconfigured, or returns an error. A model with no remaining budget, or a model the turn's policy does not allow, is not available.

Each model binding carries a budget (dollar, token, or both). When the customer has not set a budget, the profile uses the recommended budget. Actual use is recorded against that budget for the window. Objective effectiveness is a score of that model against this profile's rubric. Accuracy rank orders the stack by that score.

**Recursive improvement.** A turn that uses the stack sends the prompt to every applicable, available model, blends the results, and sends the blend back with the original prompt. Applicable means the prompt passes that model's policy. The loop stops when a round's gain falls under the profile's threshold, or when the round cap is reached. A model that drops out does not stop the others. The user-visible reply is still one signed output of the profile that owns the turn.

## Approval and the human gate

Each profile declares how its outcomes finish:

| Mode | Meaning |
|------|---------|
| `yolo` | Every outcome of the named task classes auto-approves. |
| `hitl` | Every outcome stops at the human gate. |
| `mixed` | Only the named task classes auto-approve. Every other outcome stops at the gate. |

`auto_approve_pct` and `hitl_pct` are the measured shares of outcomes in the window and sum to 100.

`human_gate_id` names the sovereign seat that must decide. A profile with no gate (a pure classifier) leaves it empty.

**No auto-advance.** When the gate is required, 5D maturity, memory, and dashboard state change only after the human on that seat confirms. This is the same invariant as `hitl-no-auto-advance`.

## HIP notification

The **HIP** is the human on a sovereign seat together with that seat's **role agent**. The role agent holds the knowledge of the role and assists the human. The human decides.

When a profile needs a HITL action, it notifies the role agent of its `human_gate_id`. A YOLO outcome does not notify a HIP.

The notice carries the flagged span and a severity:

| Severity | Obligation |
|----------|------------|
| `watch` | The turn may continue. The mark stays visible. |
| `urgent` | The HIP answers in the session. |
| `block` | The turn waits until the seat decides. |

A conformant client shows the span in context and a badge for the HIP role agent, colored by severity. The badge opens the resolution the role agent is managing: the flag, the options, and the reply. The human on the seat still decides.

## Turn harness

One control-plane turn runs the lifecycle for a user message: classify, apply guard and values checks, select the dimension role, generate with the owning profile, persist. Roles are profiles the harness selects. They are not separate control planes.

Deterministic checks (classification, a values rule, a draft write) are harness steps. They do not depend on the persona.

## Boundary kits

An external agent kit or coding harness MAY call the control plane (tools, sync, a proxy for a dimension role). It MUST NOT be the system of record for rooms, identity, HITL, or the registry. A kit-hosted agent that generates a second completion for the same turn is dual inference and is out of conformance.
