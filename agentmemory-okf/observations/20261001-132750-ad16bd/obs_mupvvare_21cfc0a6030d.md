---
type: CommandRun
title: Inspect _resolve_profile_from_cfg and task lineage assignees
description: hermes kanban show returned no Assignee line for all six task IDs
resource: agentmemory://observation/obs_mupvvare_21cfc0a6030d
tags: ["kanban decomposition", "profile resolution fallback", "task assignee lineage", "commandrun"]
timestamp: 2026-10-01T18:44:22.965959+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

The inspect command confirmed the profile-resolution precedence logic and that the six tracked task IDs do not currently surface an Assignee field via `hermes kanban show` (or the tasks aren't found). This matters for verifying whether decomposed children retained their intended owner or fell back to the dispatcher profile.

## Facts
- _resolve_profile_from_cfg(cfg, key, fallback) checks kanban.<key> explicit profile first, then fallback (root task assignee) if profile_exists, then active profile name or "default"
- Root assignee is preferred over active profile to avoid dispatcher profile silently owning reassigned work (#114294)
- orchestrator_profile owns root after fan-out; default_assignee catches unroutable children
- All six task IDs (t_f8d7ce26, t_9f55ed61, t_d99dd92e, t_5054147f, t_5dcb6595, t_c971f783) returned "?" — no Assignee line parsed from `hermes kanban show`
- Command ran in /Users/davec/.hermes/hermes-agent; required user approval due to nested shell analysis

## Concepts
- kanban decomposition
- profile resolution fallback
- task assignee lineage

## Files
- `hermes_cli/kanban_decompose.py`

_Importance: 5 · Confidence: 1_
