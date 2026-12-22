---
type: CommandRun
title: Inspecting restart command definition and references
description: Sed view of commands.py lines 295-320 plus grep for "restart" across codebase
resource: agentmemory://observation/obs_mxyf5kpb_ced1f0b4babe
tags: ["CLI command definition", "graceful restart", "gateway session management", "commandrun"]
timestamp: 2026-12-22T08:05:31.535502+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the restart command definition in commands.py and searched for all "restart" references across the Hermes agent codebase. The restart command is a Session-category, gateway-only command that gracefully restarts the gateway after draining active runs. Multiple other modules reference restart for onboarding steps, platform commands, error handling, launchd service management, and backend migration.

## Facts
- Command "restart" defined at /home/davec/.hermes/hermes-agent/hermes_cli/commands.py line 307 with description "Gracefully restart the gateway after draining active runs"
- restart CommandDef attributes: category="Session", gateway_only=True, busy_policy="dispatch", desktop="messaging"
- "restart" references found in tui_gateway/methods_onboarding.py:25, hermes_cli/commands_platforms.py:116, hermes_cli/commands.py:307, hermes_cli/gateway_command_errors.py:37, hermes_cli/gateway_launchd.py:905, hermes_cli/gateway_migrate_backends_apply.py:341 and :465
- Command executed successfully (status ok, duration 594ms)

## Concepts
- CLI command definition
- graceful restart
- gateway session management

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/commands.py`
- `/home/davec/.hermes/hermes-agent/tui_gateway/methods_onboarding.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/commands_platforms.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/gateway_command_errors.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/gateway_launchd.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/gateway_migrate_backends_apply.py`

_Importance: 5 · Confidence: 1_
