---
type: Search
title: Search for "dispatcher stuck" pattern found kanban health warning code
description: pattern search across hermes-agent codebase
resource: agentmemory://observation/obs_mxud22yi_d71d3d0dd5d0
tags: ["kanban dispatcher health check", "respawn guard", "bad_ticks health window", "spawn guard suppression", "search"]
timestamp: 2026-12-19T11:55:44.634043+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

A pattern search for "dispatcher stuck" across the hermes-agent codebase returned 52 matches, primarily surfacing kanban dispatcher health-check logic that warns when the ready queue stays non-empty for consecutive ticks with zero workers spawned. The matches span gateway watchers, CLI daemon operations, dispatch database code, and user documentation, all revolving around the bad_ticks health window and respawn-guard suppression reasons.

## Facts
- search_files tool ran for 19406ms with status ok and 52 total matches
- Pattern "dispatcher stuck" matched gateway/kanban_watchers.py lines 314-325 (warning log when bad_ticks >= _HEALTH_WINDOW and 0 workers spawned)
- Pattern matched hermes_cli/kanban_ops.py lines 199-211 (CLI daemon warning to stderr when health_state bad_ticks >= HEALTH_WINDOW)
- Pattern matched hermes_cli/kanban_db_dispatch.py lines 121-133 (describe_suppression function documenting respawn-guard reasons)
- Pattern matched apps/docs/content/en/user-guide/features/kanban.md line 1077 (Respawn guard documentation section)
- Health window threshold uses bad_ticks counter with 300-second warning cooldown
- Respawn guard blocks re-spawn when latest run recorded quota/auth/429 error (blocker_auth)

## Concepts
- kanban dispatcher health check
- respawn guard
- bad_ticks health window
- spawn guard suppression

## Files
- `/home/davec/.hermes/hermes-agent/gateway/kanban_watchers.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_ops.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`
- `/home/davec/.hermes/hermes-agent/apps/docs/content/en/user-guide/features/kanban.md`

_Importance: 5 · Confidence: 1_
