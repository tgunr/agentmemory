---
type: FileRead
title: Read interfaces.ts
description: /Users/davec/.hermes/hermes-agent/ui-tui/src/app/interfaces.ts
resource: agentmemory://observation/obs_mvwcn0rk_38a78da17f64
tags: ["TypeScript interfaces", "TUI (Terminal User Interface)", "RPC (Remote Procedure Call)", "WebSocket protocol", "fileread"]
timestamp: 2026-10-31T12:00:09.628478+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 4
confidence: 1
---
# Summary

The file contains the central type definitions for the TUI, acting as the contract between the frontend and the Python gateway. It covers UI state, RPC interfaces, and system notifications.

## Facts
- Defines core TypeScript interfaces for the Hermes TUI application.
- Includes types for BatteryInfo, Notice, SelectionApi, and CompletionItem.
- Contains INDICATOR_STYLES: 'ascii', 'emoji', 'kaomoji', 'unicode'.
- Defines BusyInputMode: 'interrupt', 'queue', 'steer'.
- Defines NoticeLevel: 'error', 'info', 'success', 'warn'.
- Notices are designed to match the Python gateway WS wire format (snake_case).

## Concepts
- TypeScript interfaces
- TUI (Terminal User Interface)
- RPC (Remote Procedure Call)
- WebSocket protocol

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/interfaces.ts`

_Importance: 4 · Confidence: 1_
