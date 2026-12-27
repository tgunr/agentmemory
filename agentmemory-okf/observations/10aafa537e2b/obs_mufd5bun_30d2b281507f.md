---
type: CommandRun
title: Search session env var usage in hermes_cli
description: Found references to HERMES_* session environment variables outside tests
resource: agentmemory://observation/obs_mufd5bun_30d2b281507f
tags: ["session environment variables", "gateway session", "cron session", "commandrun"]
timestamp: 2026-09-24T10:02:36.473814+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

A grep across non-test Python files in hermes_cli found the primary session environment variable references. They are used to identify session context, derive blueprint platform, configure cron session database timeout, and gate shell bang behavior.

## Facts
- hermes_cli/config.py lines 198-200 reference HERMES_INTERACTIVE, HERMES_EXEC_ASK, HERMES_GATEWAY_SESSION, HERMES_CRON_SESSION, HERMES_SINGLE_QUERY_SESSION, HERMES_SESSION_KEY, and HERMES_SESSION_PLATFORM
- hermes_cli/blueprint_cmd.py line 32 obtains platform via get_session_env("HERMES_SESSION_PLATFORM")
- hermes_cli/config_defaults.py line 1827 documents HERMES_CRON_SESSION_DB_TIMEOUT
- hermes_cli/bang_shell.py lines 54-55 disables behavior when HERMES_GATEWAY_SESSION, HERMES_CRON_SESSION, or HERMES_SESSION_PLATFORM is set

## Concepts
- session environment variables
- gateway session
- cron session

## Files
- `hermes_cli/config.py`
- `hermes_cli/blueprint_cmd.py`
- `hermes_cli/config_defaults.py`
- `hermes_cli/bang_shell.py`

_Importance: 4 · Confidence: 1_
