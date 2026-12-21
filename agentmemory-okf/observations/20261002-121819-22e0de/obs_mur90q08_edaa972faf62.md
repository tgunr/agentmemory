---
type: Error
title: Curator patch rejected: kanban-orchestrator skill not curator-managed
description: Autonomous curation blocked on user-owned skill
resource: agentmemory://observation/obs_mur90q08_edaa972faf62
tags: ["skill curation permissions", "user-owned skill protection", "kanban orchestrator", "iteration cap resolution", "agent.max_turns", "goals.max_turns", "hermes profile config", "kanban_unblock", "error"]
timestamp: 2026-10-02T17:40:17.189896+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 6
confidence: 1
---
# Summary

A background curator hook attempted to patch the kanban-orchestrator skill with new guidance on iteration-cap resolution, rc=1 diagnosis, direct unblock sequencing, and avoiding redundant re-diagnosis. The write was refused because the skill is user-owned (created_by=None) and only curator-managed skills may be edited autonomously. None of the intended documentation changes were persisted; the user must run `hermes curator adopt kanban-orchestrator` to opt it in before such patches can land.

## Facts
- skill_manage patch on skill "kanban-orchestrator" failed with: "Refusing background curator patch ... the skill is not curator-managed (created_by=None). User-owned skills are off-limits to autonomous curation."
- Remediation offered by the error: run `hermes curator adopt kanban-orchestrator` to opt the skill in.
- First attempted patch appended docs to the "Raise the budget only after the cause is fixed" bullet about resolving iteration caps against the assignee's profile.
- Intended content: `agent.max_turns` is read from the assignee's own profile config, queried with `hermes --profile <name> config get agent.max_turns`; a profile without an `agent:` block inherits the built-in default `null` = unlimited.
- Intended content: `goals.max_turns` applies only when the card has `goal_mode` enabled; check with `sqlite3 kanban.db "select goal_mode,goal_max_turns from tasks where id='<id>'"`.
- Intended content: an `rc=1` exit is not a diagnosis — credential/provider errors, exhausted turn caps, goal-loop budgets, and crashes all surface as nonzero exits; read run log tail lines to distinguish.
- Second attempted patch added a "Direct unblock requests" section: call `kanban_unblock(task_id=...)` first, then `kanban_list(assignee=...)` / `kanban_show` to verify state, then `tail -40 ~/.hermes/kanban/logs/<task_id>.log`.
- Note: a successful unblock can promote a card directly to `running` with a new `current_run_id` rather than `ready`.
- Second patch also added guidance not to re-diagnose a card whose two or more prior runs already reached the same conclusion; check whether the live run has moved from diagnosis to implementation.
- Referenced doc file: `references/iteration-caps.md` (resolution recipe and code paths reading each cap value).

## Concepts
- skill curation permissions
- user-owned skill protection
- kanban orchestrator
- iteration cap resolution
- agent.max_turns
- goals.max_turns
- hermes profile config
- kanban_unblock
- run log diagnosis
- curator adopt

## Files
- `~/.hermes/kanban/logs/<task_id>.log`
- `kanban.db`
- `references/iteration-caps.md`

_Importance: 6 · Confidence: 1_
