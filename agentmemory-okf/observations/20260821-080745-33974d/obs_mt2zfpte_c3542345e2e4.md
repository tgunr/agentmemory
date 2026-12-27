---
type: FileRead
title: Read loops.py shared /loop dispatch logic
description: Viewing lines 847-950 of hermes_cli/loops.py to understand /loop slash-command handling
resource: agentmemory://observation/obs_mt2zfpte_c3542345e2e4
tags: ["slash command dispatch", "LoopManager scheduling", "self-paced loop with backoff", "idle watcher wakeup routing", "fileread"]
timestamp: 2026-08-21T13:25:50.061617+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 3
confidence: 1
---
# Summary

Read the shared slash-command dispatch implementation to understand how /loop is parsed and executed consistently across CLI, gateway, and TUI. This matters because all surfaces must produce identical output and behavior, with only surface-specific decoration like colors.

## Facts
- Function dispatch_loop_command(mgr, args, *, route=None) in ~/.hermes/hermes-agent/hermes_cli/loops.py is a surface-agnostic handler for /loop commands, returning {"output": str, "created": bool} ready to print/send verbatim.
- It handles status, pause, resume, stop/clear/cancel, and help, then otherwise parses args with parse_loop_args and creates/updates a loop via mgr.set(prompt, interval_seconds, times, until, route), catching ValueError.
- route is stored on newly created loops so the gateway idle watcher can inject wakeups back into the right chat; CLI/TUI pass None.
- Loop syntax: /loop [interval] <prompt> [--times N] [--until <condition>]; the loop also self-terminates when the agent replies with LOOP_COMPLETE_MARKER.
- Self-paced mode backs off up to self_paced_ceiling_seconds() while output is unchanged; minimum interval is enforced via loops.min_interval_seconds.

## Concepts
- slash command dispatch
- LoopManager scheduling
- self-paced loop with backoff
- idle watcher wakeup routing

## Files
- `~/.hermes/hermes-agent/hermes_cli/loops.py`

_Importance: 3 · Confidence: 1_
