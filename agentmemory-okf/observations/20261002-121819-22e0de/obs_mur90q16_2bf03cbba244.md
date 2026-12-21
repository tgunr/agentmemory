---
type: Error
title: Curator write_file refused for user-owned skill kanban-orchestrator
description: Attempt to write references/iteration-caps.md into skill kanban-orchestrator blocked
resource: agentmemory://observation/obs_mur90q16_2bf03cbba244
tags: ["curator-managed skills", "skill_manage write_file refusal", "iteration caps", "agent.max_turns", "goals.max_turns / goal_mode", "resolve_turn_limit", "HERMES_MAX_ITERATIONS override", "profile-specific config.yaml", "error"]
timestamp: 2026-10-02T17:40:17.222670+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 5
confidence: 1
---
# Summary

The post_tool_call hook recorded an autonomous curator attempt to write references/iteration-caps.md into the kanban-orchestrator skill, which was rejected because the skill is user-owned (created_by=None) rather than curator-managed. No file was written. The intended content is a diagnostic guide for determining which iteration cap (agent.max_turns versus goal-mode goals.max_turns) governs a dispatched kanban run; the knowledge must be re-applied manually or after adopting the skill into curator management.

## Facts
- skill_manage write_file operation targeted skill 'kanban-orchestrator', file 'references/iteration-caps.md'.
- Call returned success=false: "Refusing background curator write_file for skill 'kanban-orchestrator': the skill is not curator-managed (created_by=None). User-owned skills are off-limits to autonomous curation."
- Remediation suggested by the error: run `hermes curator adopt kanban-orchestrator` to opt the skill into curation.
- Blocked content documented the two independent iteration caps: per-profile `agent.max_turns` (null/0/-1/"none"/"unlimited"/"inf" all mean unlimited via `resolve_turn_limit`; absent `agent:` block inherits built-in null = unlimited; `HERMES_MAX_ITERATIONS` env var is the highest-precedence override) and `goals.max_turns`, which only applies when the card has `goal_mode=1`.
- Content described inspecting effective config with `hermes --profile <assignee> config path` and `hermes --profile <assignee> config get agent.max_turns`, and checking card state via sqlite3 on `~/.hermes/kanban.db` (columns id, goal_mode, goal_max_turns, status, assignee).
- Exit-code triage table: rc=1 alone is inconclusive — credential/provider errors are environment issues, "turn budget exhausted" maps to agent.max_turns or goal_max_turns, immediate no-output exit indicates a process/entrypoint failure.
- Referenced code paths: hermes_cli/config.py (`resolve_turn_limit()`, `TURN_LIMIT_UNLIMITED`, root max_turns migration), hermes_cli/config_defaults.py, hermes_cli/goals.py, hermes_cli/kanban_db_dispatch.py (goal-mode gate).

## Concepts
- curator-managed skills
- skill_manage write_file refusal
- iteration caps
- agent.max_turns
- goals.max_turns / goal_mode
- resolve_turn_limit
- HERMES_MAX_ITERATIONS override
- profile-specific config.yaml
- kanban dispatcher
- exit code triage

## Files
- `references/iteration-caps.md`
- `~/.hermes/config.yaml`
- `~/.hermes/kanban.db`
- `hermes_cli/config.py`
- `hermes_cli/config_defaults.py`
- `hermes_cli/goals.py`
- `hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
