---
type: FileRead
title: Idle slash dispatch and bang shell handling in run_inbound.py
description: Reading gateway inbound command dispatch code around lines 1220-1279
resource: agentmemory://observation/obs_mufmtpz6_4cb086976f1a
tags: ["Python async gateway dispatch", "slash command resolution", "skill slash rewrite", "executor contextvars", "bang shell approval", "event loop watchdog", "fileread"]
timestamp: 2026-09-24T14:33:31.069433+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 2
confidence: 1
---
# Summary

The read shows the inbound gateway idle path routing slash commands through resolution, canonical/quick/plugin dispatch, and an executor offload for disk-bound skill-slash rewrites. It also shows local ! shell execution with approval checks and session CWD handling, relevant to command dispatch and event-loop responsiveness.

## Facts
- Read lines 1220-1279 of ~/.hermes/hermes-agent/gateway/run_inbound.py; the file has 2182 lines and 121241 bytes, with a continuation hint to use offset=1280.
- _hm_dispatch_idle_commands handles the idle slash-command path by checking ! shell execution, resolving the command, dispatching the canonical command if unresolved, then dispatching quick and plugin commands; unresolved skill-slash rewrites are offloaded via _run_in_executor_with_context to _hm_skill_slash_rewrite.
- The skill-slash rewrite path is disk-bound on a first hit because of cold skill scans, skill file loads, and an unavailable-skill rglob over every skills directory; this previously held the event loop past the liveness watchdog (#111091), and the executor hop carries profile contextvars scoped to the scan.
- _hm_dispatch_bang_shell executes !<command> submissions locally and returns the merged output; it rejects !!-prefixed text and returns False when input does not start with a single ! or is not recognized as a bang command.
- An empty ! command sets event.text to USAGE_HINT and returns True; it imports check_bang_approval, is_bang_command, and run_bang_command from gateway.bang_shell and returns False on import failure.
- Approval failure sets event.text to the approval message or "!: command not approved"; the working directory comes from get_session_env("HERMES_SESSION_CWD","") with import failures swallowed, then run_bang_command(command, cwd=cwd or None) is used.
- Command output replaces event.text after rstrip newline; when output is empty, event.text becomes "! exit {exit_code}".

## Concepts
- Python async gateway dispatch
- slash command resolution
- skill slash rewrite
- executor contextvars
- bang shell approval
- event loop watchdog

## Files
- `~/.hermes/hermes-agent/gateway/run_inbound.py`

_Importance: 2 · Confidence: 1_
