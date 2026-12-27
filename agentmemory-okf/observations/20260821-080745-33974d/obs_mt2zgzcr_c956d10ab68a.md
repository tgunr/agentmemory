---
type: FileRead
title: Shared /loop dispatch in loops.py (dispatch_loop_command)
description: Inspection of ~/.hermes/hermes-agent/hermes_cli/loops.py lines 847-1000 to understand how /loop commands are routed across CLI, gateway, and TUI
resource: agentmemory://observation/obs_mt2zgzcr_c956d10ab68a
tags: ["slash-command dispatch", "LoopManager loop scheduling", "surface-agnostic handler (CLI/gateway/TUI)", "gateway idle watcher wakeup routing", "cadence and interval minimum clamping", "fileread"]
timestamp: 2026-08-21T13:26:49.075965+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 3
confidence: 1
---
# Summary

The agent inspected the shared dispatch layer in the Hermes agent CLI to understand how /loop commands are parsed and routed across surfaces. This confirms that loop creation, status, and pause logic is centralized in one function, with per-surface behavior limited to output formatting and optional wakeup routing. It matters because changes to loop semantics should be made in this single handler rather than duplicated in CLI, gateway, or TUI.

## Facts
- dispatch_loop_command(mgr: LoopManager, args: str, *, route: Optional[Dict[str, str]] = None) is a surface-agnostic handler for "/loop <args>" used identically by CLI, gateway, and TUI.
- It returns {"output": str, "created": bool}; output is pre-formatted and surfaces only decorate it (dim colors on CLI, plain text on messaging platforms).
- The route argument is stored on newly created loops so the gateway's idle watcher can inject wakeups back into the correct chat; CLI/TUI pass None.
- Command handling includes bare input or "status" returning mgr.status_line() with created False, and "pause"; loop creation parses times/until and raises interval to the loops.min_interval_seconds minimum when a smaller value is given (noted in output via format_interval(state.interval_seconds)).
- Module exports include list_active_loops, migrate_loop_to_session, dispatch_loop_command, LOOP_COMPLETE_MARKER, WAKEUP_PROMPT_TEMPLATE, WAKEUP_PROMPT_WITH_UNTIL_TEMPLATE, DEFAULT_MIN_INTERVAL_SECONDS, and DEFAULT_MAX_TICKS.

## Concepts
- slash-command dispatch
- LoopManager loop scheduling
- surface-agnostic handler (CLI/gateway/TUI)
- gateway idle watcher wakeup routing
- cadence and interval minimum clamping

## Files
- `~/.hermes/hermes-agent/hermes_cli/loops.py`

_Importance: 3 · Confidence: 1_
