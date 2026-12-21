---
type: CommandRun
title: Inspect Hermes bash process and cwd
description: Ran ps on the current shell to identify execution context
resource: agentmemory://observation/obs_mufzxxk9_4c7ba2361efd
tags: ["shell process inspection", "environment snapshot", "Hermes agent", "bash -c wrapper", "umask and cwd tracking", "commandrun"]
timestamp: 2026-09-24T20:40:42.533895+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 2
confidence: 1
---
# Summary

The terminal command inspected its own shell process and revealed a bash -c wrapper used by the Hermes agent. The wrapper sources a temporary environment snapshot, sets agent/pager defaults, changes to /Users/davec, and updates the snapshot before printing the resolved cwd. This helps explain the execution context for subsequent terminal commands.

## Facts
- Command was ps -p $$ -o pid,ppid,comm,args in a bash -c wrapper.
- Output showed PID 16185, PPID 12399, COMM bash, and ARGS starting with bash -c source /tmp/hermes-snap-825237147919.sh with stdout/stderr redirected to /dev/null.
- The wrapper exports AI_AGENT=hermes-agent and HERMES_AGENT=true by default, and defaults GIT_PAGER and PAGER to cat.
- It changes to /Users/davec, sets umask 077, writes a snapshot to /tmp/hermes-snap-825237147919.sh, and unsets HERMES_SESSION_* and related Hermes browser/cron/delegated-child variables.
- The command prints a resolved CWD marker and exits with code 0.

## Concepts
- shell process inspection
- environment snapshot
- Hermes agent
- bash -c wrapper
- umask and cwd tracking

## Files
- `/tmp/hermes-snap-825237147919.sh`

_Importance: 2 · Confidence: 1_
