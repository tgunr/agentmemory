---
type: Search
title: Grep for respawn_guarded and blocker_auth in hermes_cli
description: Searched Python files under /home/davec/.hermes/hermes-agent/hermes_cli
resource: agentmemory://observation/obs_mxyk5ot8_1657548f7bca
tags: ["respawn guard", "blocker_auth", "kanban database dispatch", "search"]
timestamp: 2026-12-22T10:25:34.940854+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A grep search located all references to respawn_guarded and blocker_auth across the hermes_cli package. The results show blocker_auth is a guard reason used by the respawn guard mechanism in kanban_db_respawn_guard.py, while respawn_guarded results are recorded and dispatched across kanban_db_dispatch.py, kanban_ops.py, kanban_db.py, and plugins.py.

## Facts
- Command: grep -rn "respawn_guarded\|blocker_auth" --include=*.py hermes_cli/ | head -30
- Exit code: 0, status: ok, duration: 367ms
- Occurrences found in kanban_db_dispatch.py (lines 105, 106, 137, 1917, 1927)
- Occurrences found in kanban_ops.py (lines 85, 87, 125)
- Occurrences found in kanban_db.py (line 240) and plugins.py (line 200)
- kanban_db_respawn_guard.py contains guard logic including blocker_auth reason (lines 57, 59, 81, 85, 100, 106, 128)
- respawn_guarded is a list[tuple[str, str]] field storing (task_id, reason) skipped by the respawn guard

## Concepts
- respawn guard
- blocker_auth
- kanban database dispatch

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_ops.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/plugins.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db_respawn_guard.py`

_Importance: 4 · Confidence: 1_
