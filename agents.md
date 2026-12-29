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

**Scoreboard and stack acceptance.** Every served turn MUST record the model that answered and that turn's outcome signals: latency, errors, cost, human acceptance, and Guard or WEE stops. A sample of turns, or a fixed prompt set drawn from the profile's specialization, description, and playbook, SHOULD run asynchronously against the rest of the stack. Those runs MUST stay off the user-visible turn, MUST stay unsigned, and MUST stay inside the same governance boundary as the original prompt. A judge MUST score them against this profile's rubric. Model Agent reads the scoreboard to re-rank the default and the backups. Governance MUST accept the new stack before it is bound. Source: the 23 September 2026 agent-specialization discussion (`knowledge/chats/archive/agent-specialization-2026-09-23_01a0cd19-d62c-7083-9b6d-decedfbda806.md`).

## Two-loop recursive improvement (evolution of recursive improvement)

The recursive-improvement rule above is the standing loop: route to every applicable, available model, blend, resend with the original prompt, and stop when a round's gain falls under the profile's threshold or the round cap is reached. The design in this section is the evolution of that rule. It keeps the same applicability test, the same per-model-binding budgets, the same objective-effectiveness score and accuracy rank, and the same signed user-visible reply. It splits the work into a context-building loop and a heavy-mode response loop. A prompt-nature classifier decides, before any model call, whether those loops run.

**Prompt-nature classifier (loop gating).** Before any model call fires, the harness MUST decide whether the recursive loops are warranted. The loops run when they make sense. The default path MUST be fast, for performance and cost. A routine prompt (a quick question, a simple lookup, casual chat) MUST take a fast single-model path with no looping. A high-stakes prompt (a new project proposal, a governance review, a strategic decision, or any prompt that touches vision, mission, or values alignment) MUST trigger Loop 1 context-building recursion and MAY trigger Loop 2 heavy-mode refinement. The classifier MUST consider prompt type, project linkage, and whether governance-relevant entities are involved: goals, policies, values, roles, and projects. When the profile sets `rsi.gating`, `default_path` is `fast` or `loop` and defaults to `fast`, and `loop_triggers` names the prompt classes that take the loop path.

**Loop 1, context-building recursion.** Each pass MUST reshape the context assembled for the next pass. The pass pulls in the goals, roles, playbook sections, and prior decisions that belong to this turn. The context loop MUST stop when the context pack itself stops improving: a round's gain falls under the profile's context threshold, or the context round cap is reached. Only then MUST the final model call fire. When the profile sets `rsi.context_loop`, `min_improvement_points` is that context threshold and `max_rounds` is that context round cap. When those fields are absent, the profile's `rsi.min_improvement_points` and `rsi.max_rounds` apply.

**Loop 2, heavy-mode response loop.** The stabilized context pack MUST be sent to at least two applicable, available models in parallel. Responses MUST be evaluated and refined. The loop MUST continue until there is no recognizable improvement in quality. Cross-model self-rating of the responses is the stopping signal. User input MAY be offered. User input is never required to stop the loop. When the profile sets `rsi.response_loop`, `min_parallel_models` is the parallel floor and MUST be at least 2, and `min_improvement_points` and `max_rounds` are the response-loop threshold and cap.

**Cost backstop.** The user MAY configure a per-prompt cost budget: a token cap, a dollar cap, or both. That budget is the hard backstop for the turn. When it is reached, the loop MUST stop and MUST return the best-rated response so far. This per-prompt budget sits alongside the existing per-model-binding budgets. A model with no remaining binding budget, or a model the turn's policy does not allow, remains unavailable. When the profile sets `rsi.prompt_budget`, `max_tokens` and `max_usd` are those caps.

**Self-rating and routing.** The agent MUST self-rate response quality across models. User input is optional. The next context window SHOULD be routed to the most relevant model, and the loop is recursively self-improving. The loop MAY span providers, subject to tenant BYOK, credentials, and policy applicability. The stack SHOULD learn, per tenant and over time, which model fits which context type. Learned ratings MUST stay within the tenant. A change to a profile's default or backups MUST still go through a Model Agent recommendation and Governance acceptance. The user-visible reply MUST still be one signed output of the profile that owns the turn. Guard and WEE apply to that reply.

### UX note: communicating loop activity (open design question)

**NON-NORMATIVE.** This subsection is an open design question. It needs further exploration. It states the problem and candidate directions. It does not prescribe a solution.

**Problem.** When Loop 1 context-building recursion or Loop 2 heavy-mode refinement is running, the user in the SI Studio chat window needs to know that the work is underway, without cluttering the minimal drill-down UX. The indicator needs to convey three things: that enhanced processing is active, as distinct from a normal fast answer; roughly how far along the work is; and an option to cancel or downgrade to fast mode mid-flight. The treatment stays minimal and drill-down friendly. It uses no modal dialogs and no blocking overlays.

**Candidate directions.** These are directions to explore.

- **(a) Persistent subtle status glyph near the composer.** For example, a small pulsing or animated mark the user learns to recognize. Trade-off: the mark stays out of the transcript and is easy to miss, and it carries little progress detail unless the user already knows it.
- **(b) Inline progress chip.** A chip showing loop count or improvement delta. Trade-off: progress is visible on the turn, and the chip adds a standing element to a minimal chat surface.
- **(c) Collapsible thinking trace.** A trace the user can expand. Trade-off: drill-down is available on demand, and the control remains even when unused, while an expanded trace can crowd the reply.

**Protocol hook.** So any client can render loop activity, the loops SHOULD emit progress events that carry loop phase, round, improvement delta, and budget used, and SHOULD accept a cancel or downgrade-to-fast signal. This note does not define a new event schema. `events/prompt_impact.md` records 5D classification of the prompt after the turn is classified; its schema allows additional properties, and it is not a mid-flight progress stream. `events/governance_event.md` records governed decisions. Neither event, as currently specified, is a fit for loop-activity progress.

> **Implementation status (2026-12-28).** None of this two-loop design runs yet, including the prompt-nature classifier that would gate the loops. Live turns still use one bound model per agent: the orchestrator fetches a single inference binding. The Studio Agents page figures are illustrative seed data until metering is connected.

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
