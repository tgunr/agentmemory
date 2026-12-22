---
type: Search
title: Status bar references across tui_gateway and ui-tui
description: Terminal grep for status_bar/statusBar/StatusSegment/segments in Hermes agent codebase
resource: agentmemory://observation/obs_munyh3lt_c07b1d22f6fc
tags: ["status bar", "status segment", "tui_gateway", "ui-tui", "code search", "search"]
timestamp: 2026-09-30T10:21:47.004922+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 3
confidence: 1
---
# Summary

Searched the Hermes agent codebase for status bar / status segment implementation traces. No dedicated status/usage files exist in tui_gateway, but project_tree.py, prompt_turn.py, and server.py reference status-related terms. Multiple ui-tui TypeScript files reference statusBar, including overlayStore.ts, uiStore.ts, interfaces.ts, and appLayout.tsx, indicating the status bar is implemented across state, config sync, and UI layout layers.

## Facts
- Command ran in ~/.hermes/hermes-agent with exit code 0
- ls tui_gateway/ | grep -i -E "status|usage" returned no matches
- Files matching status_bar|statusBar|StatusSegment|segments in tui_gateway/*.py: project_tree.py, prompt_turn.py, server.py
- tui_gateway/contracts/ contains __init__.py, base.py, common.py, config_free_tier_control.py, connectors.py, connectors_operation.py, display.py, events.py, groups_bot_relay.py, liveness.py, profiles_vault_complete_foreign_subagents.py, projects_pets.py, prompt_voice.py, registry.py, server_requests.py, sessions.py, tools_commands.py, tools_mcp_plugins.py, billing_delegation_pets.py
- ui-tui/src files matching statusBar|status-bar|StatusSegment: createGatewayEventHandler.ts, useBatteryPoll.ts, overlayStore.ts, slash/commands/core.ts, uiStore.ts, useConfigSync.ts, useMainApp.ts, interfaces.ts, petFlashStore.ts, appLayout.tsx

## Concepts
- status bar
- status segment
- tui_gateway
- ui-tui
- code search

## Files
- `tui_gateway/project_tree.py`
- `tui_gateway/prompt_turn.py`
- `tui_gateway/server.py`
- `tui_gateway/contracts/base.py`
- `tui_gateway/contracts/display.py`
- `tui_gateway/contracts/common.py`
- `ui-tui/src/app/overlayStore.ts`
- `ui-tui/src/app/uiStore.ts`
- `ui-tui/src/app/interfaces.ts`
- `ui-tui/src/components/appLayout.tsx`

_Importance: 3 · Confidence: 1_
