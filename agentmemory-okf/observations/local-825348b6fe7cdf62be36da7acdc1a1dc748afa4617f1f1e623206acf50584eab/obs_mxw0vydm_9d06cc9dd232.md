---
type: CommandRun
title: Read dispatch.py lines 240-300 in Freefall repo
description: Inspected error messages, scripted vendor handling, and WireSink execute logic
resource: agentmemory://observation/obs_mxw0vydm_9d06cc9dd232
tags: ["Python dispatch logic", "scripted provider", "dry-run execution", "guide mode command validation", "executor sink", "commandrun"]
timestamp: 2026-12-20T15:50:35.722468+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 2
confidence: 1
---
# Summary

The agent inspected the dispatch layer to understand scripted providers and how WireSink executes commands in local versus non-local modes. This clarifies dry-run enforcement, guide-mode restrictions, and command metadata flow.

## Facts
- Command ran from /Users/davec/Work/freefall and displayed lines 240-300 of src/freefall/server/dispatch.py.
- Missing-key error text references cli.APP_KEYS_ENV and platform-specific setup: Windows setx, Linux export, or the Freefall app Settings Models screen.
- SCRIPTED_VENDORS contains only "fake"; scripted(spec) returns true when the vendor portion before the first colon equals fake after trimming and lowercasing.
- WireSink extends Executor, initializes with DryRunBackend and session.clock, stores the session, scripted flag, clipboard_said, and stopping/releasing predicates.
- WireSink.scripted indicates a scripted planner drives the sink and keeps its lines in dry-run.
- WireSink.execute returns ExecResult with error "dry_run_only" when scripted is true and session.scripted_ok(s.mode) is false.
- It returns ExecResult with error "guide_mode: Guide never acts" when mode is guide and cmd.verb is not in GUIDE_VERBS.
- For cmd.verb "say" it awaits s.emit with text; for cmd.verb "task" it awaits s.publish_tasks.
- When s.local is true it sets s.sent_cmd_id = s.cmd_id, executes via super(), records last_scroll on successful scroll using clock now plus dx/dy, and returns the result.
- For non-local execution it validates mode, rejects stale commands with "stale_target", emits an ink.draw rect for inspect, and builds a command payload with cmd_id, line, seq, frame_seq, and mode.

## Concepts
- Python dispatch logic
- scripted provider
- dry-run execution
- guide mode command validation
- executor sink

## Files
- `/Users/davec/Work/freefall/src/freefall/server/dispatch.py`

_Importance: 2 · Confidence: 1_
