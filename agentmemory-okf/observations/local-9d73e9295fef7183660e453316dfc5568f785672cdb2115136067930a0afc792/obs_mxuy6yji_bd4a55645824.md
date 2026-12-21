---
type: CommandRun
title: Grep search for 'always' string in confirmation logic
description: Ran grep across agent/ and gateway/ Python files for 'always' usage in slash command approval flows
resource: agentmemory://observation/obs_mxuy6yji_bd4a55645824
tags: ["slash command confirmation", "approval persistence", "always/once/session/deny choices", "confirmación de comandos slash", "persistencia de aprobación", "commandrun"]
timestamp: 2026-12-19T21:47:24.126748+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 5
confidence: 1
---
# Summary

A terminal grep command searched the hermes-agent codebase for occurrences of the string 'always' in Python files to map where permanent approval/persistence choices are handled. Results reveal 'always' is a first-class confirmation option across slash command dispatch, session pending controls, platform APIs, and exec approval flows, consistently paired with 'once', 'session', and 'deny'. This matters because it establishes the domain model for user-granted permanent permissions that the agent must respect.

## Facts
- Command searched for 'always' or "always" in *.py files under agent, tools, gateway, hermes_cli directories, excluding tests and comments
- Found 20+ matches across files including agent/coding_context.py, agent/transports/codex_app_server_session.py, agent/agent_runtime_helpers.py, agent/system_prompt.py, agent/managed_worker.py, tools/builtin/files/guards.py
- Gateway files with matches: gateway/run_busy.py, gateway/session_api_turn.py, gateway/slash_commands.py, gateway/platforms/base.py, gateway/platforms/api_server.py, gateway/platforms/api_server_runs.py, gateway/platforms/base_exec_approval.py, gateway/session_pending_controls.py, gateway/session_ancillary.py, gateway/relay/adapter.py
- Pattern shows 'always' is used as an approval/persistence choice alongside 'once', 'session', 'deny' for slash command confirmations
- Key logic: gateway/slash_commands.py:1457 sets choice='always' if present else 'session' else 'once'; gateway/platforms/api_server.py:87 returns choices including 'always' when allow_permanent is true
- Command duration was 460ms, status ok, no error

## Concepts
- slash command confirmation
- approval persistence
- always/once/session/deny choices
- confirmación de comandos slash
- persistencia de aprobación

## Files
- `agent/coding_context.py`
- `agent/transports/codex_app_server_session.py`
- `agent/agent_runtime_helpers.py`
- `agent/system_prompt.py`
- `agent/managed_worker.py`
- `tools/builtin/files/guards.py`
- `gateway/run_busy.py`
- `gateway/session_api_turn.py`
- `gateway/slash_commands.py`
- `gateway/platforms/base.py`
- `gateway/platforms/api_server.py`
- `gateway/platforms/api_server_runs.py`
- `gateway/platforms/base_exec_approval.py`
- `gateway/session_pending_controls.py`
- `gateway/session_ancillary.py`
- `gateway/relay/adapter.py`

_Importance: 5 · Confidence: 1_
