---
type: CommandRun
title: Dispatch file discovery in hermes-agent project
description: Searched project root for files matching *dispatch* pattern
resource: agentmemory://observation/obs_muo01wcf_9fdffb574ec6
tags: ["dispatch pattern", "tool delegation dispatch", "plugin dispatch", "kanban dispatch", "commandrun"]
timestamp: 2026-09-30T11:05:56.988601+00:00
source: agentmemory
session_id: 20260930_060532_5f863d
importance: 5
confidence: 1
---
# Summary

The agent ran a terminal command to locate all dispatch-related files across the hermes-agent repository. The search returned 19 files spanning core tool delegation, plugin systems, CLI commands, Docker entrypoints, and comprehensive test coverage across multiple dispatch domains. This reveals a widely distributed dispatch architecture used throughout the codebase.

## Facts
- Project root: /Users/davec/.hermes/hermes-agent
- Command searched max depth 3 excluding node_modules, limited to 20 results
- Found dispatch files in evals/, tools/, docker/, hermes_cli/, and tests/ directories
- Key dispatch files: tools/delegate_tool_dispatch.py, tools/connectors/dispatch.py, hermes_cli/plugins_dispatch.py, hermes_cli/kanban_db_dispatch.py, docker/entrypoint-dispatch.sh
- Test coverage exists for video generation, terminal sandbox builder, connector policy, image generation, transcription, TTS, goal, slash dispatch table, kanban, and gateway S6 dispatch
- Exit code was 0 with no errors
- kanban/ directory listing attempt produced no visible output

## Concepts
- dispatch pattern
- tool delegation dispatch
- plugin dispatch
- kanban dispatch

## Files
- `/Users/davec/.hermes/hermes-agent/tools/delegate_tool_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/tools/connectors/dispatch.py`
- `/Users/davec/.hermes/hermes-agent/docker/entrypoint-dispatch.sh`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/plugins_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/evals/approval_deny_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/tests/tools/test_video_generation_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/tests/tools/test_terminal_sandbox_builder_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/tests/tools/test_connector_dispatch_policy.py`
- `/Users/davec/.hermes/hermes-agent/tests/tools/test_image_generation_plugin_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/tests/tools/test_transcription_plugin_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/tests/tools/test_tts_plugin_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_kanban_dispatch_unknown_assignee_event.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_gateway_s6_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_goal_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_slash_dispatch_table.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_kanban_dispatch_claim_allowlist.py`

_Importance: 5 · Confidence: 1_
