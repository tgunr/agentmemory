---
type: FileRead
title: Read slash_worker.py command processing logic
description: Viewed lines 80-200 of tui_gateway/slash_worker.py via sed
resource: agentmemory://observation/obs_mt4imz6e_4eaeebc10b0f
tags: ["parent death watchdog", "stdin JSON command protocol", "Rich Console output capture", "ANSI stripping", "memory trimming", "fileread"]
timestamp: 2026-08-22T15:11:07.668424+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

Inspected the slash worker implementation that powers TUI-served slash commands. It reveals a parent-death watchdog pattern for orphan cleanup, a JSON-over-stdin request/response protocol, Rich Console output capture with ANSI stripping for desktop chat bubbles, and per-command memory trimming. These are the core mechanisms through which the gateway executes and returns slash command results.

## Facts
- File path: ~/.hermes/hermes-agent/tui_gateway/slash_worker.py
- _start_parent_death_watchdog spawns a daemon thread that polls parent PPID; on orphan detection it waits for in-flight commands up to _ORPHAN_GRACE_S then calls os._exit(0)
- _run normalizes commands by prepending '/', captures Rich Console and stdout/stderr into an io.StringIO buffer, then strips ANSI escapes via tools.ansi_strip.strip_ansi before returning
- main() sets HERMES_SESSION_KEY and HERMES_INTERACTIVE=1 env vars, starts the watchdog before HermesCLI construction, then loops reading JSON lines from stdin and writing JSON responses {id, ok, output/error}
- After each command, main() trims allocator memory via hermes_cli.mem_trim.trim_memory to coalesce with nearby activity
- Spurious stdin EOF is handled by handle_spurious_eof with a recovery times list, addressing an O_NONBLOCK shared file-descriptor issue inherited from the gateway entry point

## Concepts
- parent death watchdog
- stdin JSON command protocol
- Rich Console output capture
- ANSI stripping
- memory trimming

## Files
- `~/.hermes/hermes-agent/tui_gateway/slash_worker.py`
- `~/.hermes/hermes-agent/tools/ansi_strip.py`
- `~/.hermes/hermes-agent/hermes_cli/mem_trim.py`

_Importance: 5 · Confidence: 1_
