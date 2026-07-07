---
name: idea-refine
description: >-
  Refine a rough idea for a CoralOS agent or multi-agent system into a concrete,
  well-scoped concept brief before any code is written. Use when a user says
  "I want to build an agent that..." but the idea is still fuzzy — unclear
  boundaries, unknown archetype, one-agent-vs-many undecided, or tools/inputs/
  outputs unspecified. Interrogates the idea, decomposes it into agents with
  clear contracts, pressure-tests feasibility, and produces a brief that feeds
  directly into the Agent Onboarding Wizard in the Coral Agent Builder skill.
---

# Idea Refine

This skill turns a vague agent idea into a build-ready **concept brief**. It runs
*before* scaffolding — its output is the input to the Agent Onboarding Wizard
(see the root `README.md`, "Agent Onboarding Wizard").

Refining first is worth it because most wasted agent effort comes from decisions
made implicitly: building one monolith when three specialists were cleaner,
picking the wrong archetype, or discovering mid-build that the agent needs a tool
nobody scoped. This skill surfaces those decisions while they're still cheap.

**Do not scaffold or generate `coral-agent.toml` here.** Stop at the brief and
hand off to the wizard.

---

## When to use

Use this skill when any of these are true:

- The user has an idea but hasn't decided **single agent vs. multi-agent system**.
- The **archetype** (Orchestrator / Specialist / Gateway / Interface) isn't obvious.
- Inputs, outputs, or success criteria are unstated.
- The idea mixes several responsibilities that might want separate agents.
- The user asks "would this work as a Coral agent?" or "how should I structure this?"

If the user already has a sharp, single-agent idea with known tools, skip straight
to the Agent Onboarding Wizard — don't force them through refinement.

---

## The refinement process

Work through these stages **conversationally, one focus at a time**. Don't dump the
whole questionnaire at once — ask, listen, reflect back, then move on. Skip stages
the user has already answered.

### Stage 1 — Sharpen the problem

Restate the idea back in one sentence and get agreement. Then pin down:

- **Trigger** — what starts the work? (a user request, an event, a schedule, another agent)
- **Outcome** — what does "done" look like? What artifact or answer is produced?
- **Consumer** — who or what receives the result? (a human, an orchestrator, an API)

If the user can't name the outcome concretely, the idea isn't ready — keep probing
until there's a testable definition of success.

### Stage 2 — Decide the shape: one agent or many

Default to **the fewest agents that keep each one's job coherent**. Split into
multiple agents only when a real boundary justifies it:

- **Different domains** — web search vs. code execution vs. writing are separate skills.
- **Different external systems** — each API/service that needs its own auth and error
  handling is a candidate **Gateway**.
- **Coordination vs. execution** — if something must plan, delegate, and aggregate,
  that's an **Orchestrator** sitting above **Specialists**.
- **Human in the loop** — if a person must be consulted mid-run, that's an **Interface**.

Anti-pattern to name explicitly: a single "do-everything" agent that searches,
codes, calls three APIs, and talks to the user. Propose splitting it and explain
the win (focused histories, independent reuse, clearer contracts).

Anti-pattern in the other direction: five agents for what is really one job.
Merging is also a valid recommendation.

### Stage 3 — Map each piece to an archetype

For every agent in the proposed shape, assign exactly one archetype and justify it:

| Archetype | Choose when |
|-----------|-------------|
| **Orchestrator** | It receives a goal, plans, delegates, aggregates, and owns the session lifecycle. |
| **Specialist** | It's a focused domain expert that does one job on request and reports back. |
| **Gateway** | It wraps one external system (API, DB, service) behind plain-language requests. |
| **Interface** | It represents a human — relays questions out and answers back in. |

(See "Agent Archetypes" in the root `README.md` for each pattern's message flow.)

### Stage 4 — Define each agent's contract

For every agent, nail down what other agents (and orchestrators) rely on. This is
what makes the agent composable:

- **Inputs** — what the agent expects in the message that mentions it.
- **Outputs** — the shape of the reply (prose, JSON, labelled key-values) — be specific.
- **Tools needed** — web search, code exec, a database, a REST API, file I/O, or an
  existing MCP server. Flag anything requiring credentials or rate-limit handling.
- **Boundaries** — what the agent explicitly does *not* do, so it hands off instead of guessing.

A vague contract ("returns results") is a smell. Push for "returns a JSON array of
{title, url, date, summary}" — the same specificity the root skill demands of
`description`.

### Stage 5 — Pressure-test

Before finalizing, challenge the design:

- **Missing tool?** Does any step need data or an action no listed tool provides?
- **Orphan result?** Does every produced result have a consumer, and every needed
  input a producer?
- **Who closes the session?** In a multi-agent system exactly one Orchestrator owns
  `coral_close_session`. If none does, the session never ends.
- **Loops or deadlocks?** Two agents each waiting on the other is a design bug —
  reshape the threads.
- **Overkill?** If it's actually one Specialist, say so and collapse the design.

Name the biggest risk in the design out loud, and how the structure mitigates it.

---

## Output — the concept brief

Once the stages converge, produce the brief in this exact form. Keep it tight — it's
a handoff document, not an essay.

```
# Concept Brief: <system name>

## Problem
<one-sentence problem statement>

## Trigger → Outcome → Consumer
- Trigger:  <what starts it>
- Outcome:  <what "done" produces>
- Consumer: <who receives the result>

## Shape
<single agent | N-agent system>, because <one-line justification>

## Agents
For each agent:
- name:      <domain>-<archetype>   (e.g. search-specialist)
- archetype: Orchestrator | Specialist | Gateway | Interface
- purpose:   <one or two sentences — becomes description/summary>
- inputs:    <what it receives>
- outputs:   <exact shape of its reply>
- tools:     <domain tools / external MCP servers, or "Coral messaging only">
- boundaries:<what it does NOT do>

## Session lifecycle
Owner of coral_close_session: <which agent>

## Biggest risk
<the main design risk and how the structure handles it>

## Next step
Run the Agent Onboarding Wizard (root README) once per agent above, using each
agent's brief entry as the answers to Questions 1–4.
```

Then tell the user: the brief is ready, and the next step is the Agent Onboarding
Wizard — for a multi-agent system, run the wizard once per agent listed, starting
with the Orchestrator.

---

## Guardrails

- **Don't generate `coral-agent.toml`, `SYSTEM_PROMPT`, or `Main.kt` here** — that's
  the wizard's job. Refinement stops at the brief.
- **One question at a time.** This is a dialogue, not a form. Reflect the user's
  answers back before advancing.
- **Recommend, don't just enumerate.** When a decision is open (split vs. merge,
  which archetype), state your recommendation and the reason, not a menu.
- **Fewest agents that stay coherent.** Bias toward simplicity; justify every split.
- **Every agent needs a specific contract** — inputs, outputs, tools, boundaries.
  A brief with a vague contract isn't done.
- **Keep names to the root skill's convention:** `<domain>-specialist`,
  `<domain>-orchestrator`, `<service>-gateway`, `<persona>-interface`, all matching
  `^[a-z0-9_-]*$`.
