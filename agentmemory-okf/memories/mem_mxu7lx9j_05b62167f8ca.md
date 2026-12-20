---
type: Fact
title: # Explain Kanban goal mode usage

source: hermes
session_id: local-c176d08b96b02
description: # Explain Kanban goal mode usage

source: hermes
session_id: local-c176d08b96b027bddea0b7dd4b38219b6e0247739c983e13ff1bd98fd3666b26
resource: hermes://session/local-c176d08b96b027bddea0b7dd4b38219b6e0
resource: agentmemory://memory/mem_mxu7lx9j_05b62167f8ca
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Documents/Hermes"]
timestamp: 2026-12-19T09:23:11.868Z
source: agentmemory
strength: 7
---
# Content

# Explain Kanban goal mode usage

source: hermes
session_id: local-c176d08b96b027bddea0b7dd4b38219b6e0247739c983e13ff1bd98fd3666b26
resource: hermes://session/local-c176d08b96b027bddea0b7dd4b38219b6e0247739c983e13ff1bd98fd3666b26

# Conversation

- **Session ID:** `local-c176d08b96b027bddea0b7dd4b38219b6e0247739c983e13ff1bd98fd3666b26`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-15T13:13:44Z
- **Ended:** 2026-12-16T11:54:33Z
- **Messages:** 7
- **CWD:** `/Users/davec/Documents/Hermes`
- **Tokens:** 32428 in / 809 out

---

### 👤 User — 2026-12-15T13:13:46Z

Explain how to use goal mode in a Kanban task

### 🤖 Assistant — 2026-12-15T13:13:53Z

<details><summary>Reasoning</summary>

The user asks how to use goal mode in a Kanban task. There's a kanban skill and kanban-orchestrator/kanban-worker skills. Also the kanban_create tool has goal_mode and goal_max_turns parameters. Let me load the kanban skill to give accurate detail.

Let me check the kanban skill (rare:kanban) and maybe kanban-orchestrator. Load one or two in parallel.

</details>

**Tool call: skill_view**

```json
{
  "name": "kanban"
}
```

**Tool call: skill_view**

```json
{
  "name": "kanban-orchestrator"
}
```

### 🤖 Assistant — 2026-12-15T13:14:03Z

<details><summary>Reasoning</summary>

The user asks a conceptual question. Answer from the skill + tool schema. No need for more tools.

</details>

## Goal mode on a Kanban card

A dispatched worker is normally **one-shot**: it gets the card, does a turn of work, calls `kanban_complete` or `kanban_block`, and exits. Goal mode wraps that worker in a Ralph-style loop (the same engine behind `/goal`) so it keeps going until the card is actually satisfied.

**Enabling it** — two fields on `kanban_create` (or `kanban_schedule`):

```python
kanban_create(
    title="Translate the full docs site to French",
    body="Acceptance: every page translated, no English left, links intact.",
    assignee="translator",
    goal_mode=True,      # default False
    goal_max_turns=15,   # default 20
)
```

**How the loop behaves**

1. The worker takes a turn.
2. An auxiliary judge compares the worker's response against the card's **title + body**, treated as the acceptance criteria.
3. Not done and budget left → the worker continues **in the same session**, keeping full context (it's not a fresh respawn, so no re-discovery cost).
4. The worker calls `kanban_complete` / `kanban_block` itself → loop ends, normal lifecycle.
5. Budget exhausted without completion → the card is **blocked** for human review (sticky, never a silent exit). Unblock it after fixing the cause, or reclaim/reassign.

**When it's worth it:** long, multi-step, or "keep going until X is true" cards where one turn rarely finishes the job.

**When it isn't:** cheap one-shots (a lookup, one string translated). The judge call per turn is overhead, and the dispatcher's retry/circuit-breaker already covers transient crashes.

**The part that actually determines success:** the body. The judge is only as good as the goal text, so write falsifiable acceptance criteria, not a task description.

- Weak: `"Translate the README"`
- Strong: `"Translate every section of the README to French; no English sentences remain; code blocks untouched."`

Naming the observable surface (files, commands, endpoints) and the expected output keeps the judge from accepting a green-looking partial.

### 👤 User — 2026-12-15T13:15:23Z

But where do I state the goal?

### 🤖 Assistant — 2026-12-15T13:15:30Z

<details><summary>Reasoning</summary>

The goal is the card's title + body. Answer concisely.

</details>

In the card itself — the judge reads the **title + body** of the task as the goal. There's no separate goal field.

So when you create the card:

- **title** = the objective in one line (`"Translate the full docs site to French"`)
- **body** = the acceptance criteria that decide "done" (`"Every page translated, no English left, links intact, code blocks untouched"`)

`goal_mode=True` just tells the dispatcher to loop on that text; `goal_max_turns` caps the budget. Write the body as criteria the judge can check, since it's literally the only thing it evaluates against.
