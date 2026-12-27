---
type: FileRead
title: Read kanban_db_respawn_guard.py source code
description: hermes_cli/kanban_db_respawn_guard.py respawn guard logic
resource: agentmemory://observation/obs_mxyk5u33_b206dba6a4b7
tags: ["kanban respawn guard", "task scheduling", "import cycle breaking", "fileread"]
timestamp: 2026-12-22T10:25:41.775615+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

Read the source of kanban_db_respawn_guard.py, which implements per-card re-spawn guard logic for ready/review tasks. The module defines check_respawn_guard() with priority-ordered guard reasons and curated regex patterns for quota/auth blockers, plus time windows for recent success and active GitHub PR detection.

## Facts
- File path: /home/davec/.hermes/hermes-agent/hermes_cli/kanban_db_respawn_guard.py
- Module hermes_cli.kanban_db_respawn_guard split from hermes_cli.kanban_db_dispatch to break import cycle
- Function check_respawn_guard(conn, task_id, lane="ready") returns Optional[str] guard reason or None
- Guard priority: infrastructure_cooldown, rate_limit_cooldown, blocker_auth, then ready-lane only recent_success and active_pr
- _RESPAWN_BLOCKER_RE matches quota, rate limit, 429, 403, auth/authorization/unauthorized/forbidden/billing/subscription/access_denied/permission_denied/invalid_api_key patterns
- _RESPAWN_GUARD_SUCCESS_WINDOW = 3600 seconds (1 hour)
- _RESPAWN_GUARD_PR_WINDOW = 86400 seconds (24 hours)
- Review lane skips recent_success and active_pr guards as they are inputs to review handoff

## Concepts
- kanban respawn guard
- task scheduling
- import cycle breaking

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db_respawn_guard.py`

_Importance: 5 · Confidence: 1_
