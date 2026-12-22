---
type: FileRead
title: Read createSlashHandler.ts slash command logic
description: UI TUI slash command dispatch handler for Hermes agent
resource: agentmemory://observation/obs_mvwcjy8t_eb56b5da3fc1
tags: ["slash command dispatch", "Ink TUI", "gateway RPC", "shared metrics", "stale request guard", "command observation", "TypeScript", "fileread"]
timestamp: 2026-10-31T11:57:46.392431+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 2
confidence: 1
---
# Summary

The file read exposes the TUI-side slash command handling logic, including metrics reporting and command observation for gateway-backed commands. The key design is avoiding duplicate or stale command execution through flight counters, destination checks, and one-time observer sends. The output was truncated before the full handler body could be captured.

## Facts
- Read /Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts via read_file; output was truncated after the guarded helper began.
- Imports slash parsing and dispatch from @hermes/shared/slash, gateway client and response types, RPC error helper, widget launch/registry helpers, slash handler interfaces, fuzzy scoring, slash registry, run context, submission destination helpers, UI state, and user-message helpers.
- Defines reportSlashCommand to fire-and-forget a shared_metrics.slash_command request with command name and optional session_id when a name is present.
- Defines an observer that sends command.observe once per typed command when gateway is canonical and a session id exists, tracking unsupported gateways in a WeakSet after RPC_UNKNOWN_METHOD or unknown_method errors.
- Defines createSlashHandler with a slashFlightRef counter, current UI session id, captured submission destination, parsed slash command, argument tail, and a stale check based on flight generation and destination.
- Includes a guarded response wrapper that ignores stale or empty responses before invoking the callback, and counts typed commands via reportSlashCommand only when typed is true.

## Concepts
- slash command dispatch
- Ink TUI
- gateway RPC
- shared metrics
- stale request guard
- command observation
- TypeScript

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts`

_Importance: 2 · Confidence: 1_
