---
type: CommandRun
title: Inspected live Hermes sessions and database state
description: Ran Python script against ~/.hermes/runtime/active_sessions.json and ~/.hermes/state.db
resource: agentmemory://observation/obs_mu9o3eet_d05076d350e8
tags: ["session state inspection", "SQLite state database", "Hermes runtime active sessions", "会话状态检查", "commandrun"]
timestamp: 2026-09-20T10:22:25.200581+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 5
confidence: 1
---
# Summary

A diagnostic Python script inspected active Hermes sessions from the runtime JSON file and queried the SQLite state database for session models and billing providers. It confirmed two live sessions sharing the same process ID and revealed their current and recent model usage, useful for debugging session state and model routing.

## Facts
- Two live sessions found: 20260912_071642_47f640 and 20260920_051335_c648af, both pid=23430
- Session 20260912_071642_47f640: model=kilo-auto/efficient, billing_provider=kilocode
- Session 20260920_051335_c648af: model=kilo-auto/free, billing_provider=kilocode
- model_usage history includes kilo-auto/efficient, zai/glm-5.3-flash, stepfun/step-3.7-flash:free, kilo-auto/free
- Script executed with PYENV_VERSION=3.13.2 via pyenv exec python3

## Concepts
- session state inspection
- SQLite state database
- Hermes runtime active sessions
- 会话状态检查

## Files
- `~/.hermes/runtime/active_sessions.json`
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
