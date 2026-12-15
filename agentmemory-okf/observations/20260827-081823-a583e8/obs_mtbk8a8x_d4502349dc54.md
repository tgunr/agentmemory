---
type: Search
title: Search for memory providers and health check logic
description: Scanning codebase for memory provider implementation and diagnostic tools
resource: agentmemory://observation/obs_mtbk8a8x_d4502349dc54
tags: ["memory provider", "health check", "lifecycle management", "CLI diagnostics", "hermes doctor", "search"]
timestamp: 2026-08-27T13:30:04.637676+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 6
confidence: 1
---
# Summary

The search identifies the architectural role of memory providers and the diagnostic capabilities of the `hermes doctor` command. It reveals how memory providers interface with the agent lifecycle (shutdown, session switches) and how health checks are integrated into the provider base class.

## Facts
- Honcho toolset was replaced by a memory provider plugin.
- `providers/base.py` defines `supports_health_check` which controls whether `doctor` skips certain probes.
- `hermes doctor` is the primary CLI command for system remediation and health checks.
- Memory providers support lifecycle hooks like `on_session_end`, `on_session_switch`, and `shutdown_all`.
- Memory provider shutdown is managed via weak references to the active `AIAgent` in `cli.py`.

## Concepts
- memory provider
- health check
- lifecycle management
- CLI diagnostics
- hermes doctor

## Files
- `/Users/davec/.hermes/hermes-agent/cron/lifecycle_guard.py`
- `/Users/davec/.hermes/hermes-agent/cron/monitor.py`
- `/Users/davec/.hermes/hermes-agent/toolsets.py`
- `/Users/davec/.hermes/hermes-agent/providers/base.py`
- `/Users/davec/.hermes/hermes-agent/run_agent.py`
- `/Users/davec/.hermes/hermes-agent/gateway/memory_monitor.py`
- `/Users/davec/.hermes/hermes-agent/agent/native_compaction.py`
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/agent/estop.py`

_Importance: 6 · Confidence: 1_
