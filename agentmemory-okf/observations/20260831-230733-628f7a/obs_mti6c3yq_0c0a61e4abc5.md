---
type: Search
title: create_session usage across codebase
description: Searched *.py for def create_session or create_session( calls
resource: agentmemory://observation/obs_mti6c3yq_0c0a61e4abc5
tags: ["create_session", "get_or_create_session", "session management", "SQLite locking", "search"]
timestamp: 2026-09-01T04:35:31.726293+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 5
confidence: 1
---
# Summary

Search found create_session definitions and calls spread across session management, CLI, TUI gateway, browser plugins, and Slack adapter. The core definition is in hermes_state.py with noted SQLite locking concurrency concerns. get_or_create_session is the more commonly used wrapper across gateway and adapter code.

## Facts
- 10 files matched across /Users/davec/.hermes/hermes-agent/
- create_session defined in hermes_state.py line 6110, browser/base/firecrawl providers, and tui_gateway/methods_session.py line 3180
- create_session called in cli.py line 10016, tui_gateway/server.py line 3910, gateway/session.py lines 3004/3496
- get_or_create_session called extensively in gateway/session.py, gateway/slash_commands.py, cron/scheduler.py, plugins/platforms/slack/adapter.py
- hermes_state.py lines 8900 and 9190 reference create_session() failing under SQLite locking

## Concepts
- create_session
- get_or_create_session
- session management
- SQLite locking

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state.py`
- `/Users/davec/.hermes/hermes-agent/gateway/session.py`
- `/Users/davec/.hermes/hermes-agent/gateway/slash_commands.py`
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_session.py`
- `/Users/davec/.hermes/hermes-agent/cron/scheduler.py`
- `/Users/davec/.hermes/hermes-agent/plugins/platforms/slack/adapter.py`
- `/Users/davec/.hermes/hermes-agent/plugins/browser/browser_use/provider.py`
- `/Users/davec/.hermes/hermes-agent/plugins/browser/browserbase/provider.py`
- `/Users/davec/.hermes/hermes-agent/plugins/browser/firecrawl/provider.py`

_Importance: 5 · Confidence: 1_
