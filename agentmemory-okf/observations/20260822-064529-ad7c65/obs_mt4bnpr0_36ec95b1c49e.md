---
type: CommandRun
title: Read slash_worker.py MCP startup and child command handling
description: Inspected lines 60-115 of tui_gateway/slash_worker.py in the Hermes agent repo
resource: agentmemory://observation/obs_mt4bnpr0_36ec95b1c49e
tags: ["MCP background discovery", "slash worker subprocess isolation", "parent death watchdog and orphan handling", "stdout capture with Rich Console", "HermesCLI.process_command", "commandrun"]
timestamp: 2026-08-22T11:55:44.793032+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 4
confidence: 1
---
# Summary

The inspected code shows how a slash worker child initializes MCP discovery independently from the parent server and handles orphan shutdown while preserving in-flight commands. It also documents the stdout capture mechanism needed for slash command output, including a Rich Console file-handle workaround.

## Facts
- _prepare_slash_worker_runtime() imports start_background_mcp_discovery and wait_for_mcp_discovery from hermes_cli.mcp_startup, starts a background MCP discovery thread named slash-worker-mcp-discovery, then waits for discovery to complete.
- The docstring explains each slash_worker child is its own process and the parent hermes serve discovery thread does not populate this registry, citing issue #61891.
- _start_parent_death_watchdog(original_ppid) starts a daemon thread that waits until _is_orphaned(original_ppid) is true, then allows up to _ORPHAN_GRACE_S for _in_flight work to finish by sleeping 0.05s, and finally calls os._exit(0).
- _run(cli, command) strips the command and prefixes "/" if missing, captures output in io.StringIO, and replaces cli.console with Console(file=buf, force_terminal=True, width=120).
- The comment states Rich Console captures its file handle at construction time, so contextlib.redirect_stdout will not affect it; swapping the console file is required to capture cli.console.print().
- _run temporarily patches cli_mod._cprint to lambda text: print(text), executes cli.process_command(cmd) inside contextlib.redirect_stdout(buf) and contextlib.redirect_stderr(buf), and restores the original _cprint in a finally block.

## Concepts
- MCP background discovery
- slash worker subprocess isolation
- parent death watchdog and orphan handling
- stdout capture with Rich Console
- HermesCLI.process_command

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/slash_worker.py`

_Importance: 4 · Confidence: 1_
