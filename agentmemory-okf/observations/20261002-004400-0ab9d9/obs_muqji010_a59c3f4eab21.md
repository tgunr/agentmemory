---
type: Search
title: Found crash grace constant in kanban_db.py
description: Search for default constants in kanban_db.py
resource: agentmemory://observation/obs_muqji010_a59c3f4eab21
tags: ["DEFAULT_CRASH_GRACE_SECONDS", "DEFAULT_RATE_LIMIT_COOLDOWN_SECONDS", "kanban_db.py", "configuration constants", "search"]
timestamp: 2026-10-02T05:45:53.313992+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 2
confidence: 1
---
# Summary

A content search of kanban_db.py looked for two default timeout/cooldown constants. It found only the crash grace constant set to 30 seconds, with no matching rate-limit cooldown assignment in the results.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py for DEFAULT_CRASH_GRACE_SECONDS\s*= and DEFAULT_RATE_LIMIT_COOLDOWN_SECONDS\s*=.
- Search returned total_count 1.
- Line 302 contains DEFAULT_CRASH_GRACE_SECONDS = 30.
- No assignment for DEFAULT_RATE_LIMIT_COOLDOWN_SECONDS was reported.

## Concepts
- DEFAULT_CRASH_GRACE_SECONDS
- DEFAULT_RATE_LIMIT_COOLDOWN_SECONDS
- kanban_db.py
- configuration constants

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`

_Importance: 2 · Confidence: 1_
