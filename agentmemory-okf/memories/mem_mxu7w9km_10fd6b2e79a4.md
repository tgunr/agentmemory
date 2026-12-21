---
type: Fact
title: # Compare Kanban goals and sessions

source: hermes
session_id: 20261001_160452_
description: # Compare Kanban goals and sessions

source: hermes
session_id: 20261001_160452_8d9aec
resource: hermes://session/20261001_160452_8d9aec

# Conversation

- **Session ID:** `20261001_160452_8d9aec`
- *
resource: agentmemory://memory/mem_mxu7w9km_10fd6b2e79a4
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-19T09:55:08.670Z
source: agentmemory
strength: 7
---
# Content

# Compare Kanban goals and sessions

source: hermes
session_id: 20261001_160452_8d9aec
resource: hermes://session/20261001_160452_8d9aec

# Conversation

- **Session ID:** `20261001_160452_8d9aec`
- **Source:** desktop
- **Model:** kilo-auto/efficient
- **Started:** 2026-10-01T21:04:52Z
- **Ended:** 2026-10-02T07:50:57Z
- **Messages:** 5
- **CWD:** `/Volumes/davec`
- **Tokens:** 34699 in / 1234 out
- **Est. cost:** $-27068.0000

---

### 👤 User — 2026-10-01T21:04:52Z

More appropriate for developing code using the Kanban to specify the goal or using a session

### 🤖 Assistant — 2026-10-01T21:05:00Z

<details><summary>Reasoning</summary>

The user is asking a question about workflow: "More appropriate for developing code using the Kanban to specify the goal or using a session"

This is a somewhat ambiguous/fragmented question. Let me interpret: They're asking whether it's more appropriate to use the Kanban system (specifying a goal) for developing code, or to use a (regular chat) session.

Context: This is Hermes, which has a Kanban multi-agent workflow. There are skills available: `kanban-orchestrator`, `kanban-worker`, `kanban` (in rare category). The user is asking a conceptual question about when to use Kanban vs a regular session for code development.

I should probably load relevant skills to give an informed answer. The question is about Kanban workflow vs sessions. Let me check the kanban skill or kanban-orchestrator skill for guidance on when to use Kanban.

Actually, this is a question about Hermes itself — "when the user needs help with Hermes itself — configuring, setting up, using, extending, or troubleshooting it" — the hermes-agent skill is authoritative. But this is more of a workflow-advice question. The kanban-orchestrator skill might have decomposition playbook and anti-temptation rules, which would help answer when Kanban is appropriate.

Let me load the kanban skill (rare: kanban) and kanban-orchestrator to see the guidance. Actually the user's question is short and conversational — they want advice: for developing code, is it better to use Kanban (with a goal specified) or a session?

Let me read the kanban skills to give an accurate answer based on what's documented. I'll load skill_view for 'kanban-orchestrator' and maybe 'kanban' and 'kanban-worker'. The kanban-orchestrator is under devops category: "Decomposition playbook + anti-temptation rules for an orc..." — that seems most relevant.

I could batch multiple skill_view calls in parallel. Let me do that: skill_view('kanban-orchestrator') and skill_view('kanban').

Actually, keep it light — the user asked a simple advisory question. But skills instructions say to err on loading. I'll load both kanban skills in one batch.

Then give a concise answer: 
- Use a regular session for interactive, iterative code development where you want back-and-forth, quick feedback, small changes.
- Use Kanban for well-defined, self-contained tasks/goals that can be executed by a worker — especially multi-step, parallelizable work, or when you want durable task tracking, handoffs, and the work to survive session lifecycle.

The answer should be concise per the system prompt ("You are a concise assistant"). Let me load skills first.

</details>

**Tool call: skill_view**

```json
{
  "name": "kanban-orchestrator"
}
```

**Tool call: skill_view**

```json
{
  "name": "kanban"
}
```

### 🤖 Assistant — 2026-10-01T21:05:08Z

<details><summary>Reasoning</summary>

The user is asking: "More appropriate for developing code using the Kanban to specify the goal or using a session" — i.e., when developing code, is it more appropriate to use Kanban (specify the goal as a card) or use a session (direct session / delegate)?

Let me give a concise answer based on the skill guidance. The orchestrator skill says when to use the board vs just doing the work:

Use Kanban when:
1. Multiple specialists needed
2. Work should survive crash/restart
3. Human-in-the-loop / user interjection
4. Parallel subtasks
5. Review/iteration expected
6. Audit trail matters

Otherwise — small one-shot task — use delegate_task or direct session
