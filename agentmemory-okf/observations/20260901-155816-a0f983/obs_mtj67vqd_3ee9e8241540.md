---
type: CommandRun
title: Blocked archive listing shell command
description: Terminal command blocked by hardline parser limit
resource: agentmemory://observation/obs_mtj67vqd_3ee9e8241540
tags: ["terminal command blocking", "hardline blocklist", "shell one-liner parsing", "blocked script recovery", "commandrun"]
timestamp: 2026-09-01T21:20:00.608348+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 2
confidence: 1
---
# Summary

A terminal command intended to inspect a Grok archive directory structure and per-directory grok__ file counts was blocked before execution. The agent should review and run the saved blocked script outside the inline command path if the archive inspection is still needed.

## Facts
- Attempted to list the count in ~/data/grok-archive/misc/ and count grok__ files in each ~/data/grok-archive/*/ subdirectory.
- The command was blocked with exit_code -1 and status blocked by an unconditional hardline blocklist.
- Error attributed the block to oversized or unparseable inline command payloads such as heredocs or giant one-liners, not the underlying operation.
- The block applies even with --yolo, /yolo, approvals.mode=off, or cron approve mode.
- The command was saved to /Users/davec/.hermes/cache/blocked-scripts/blocked-1788297600-eba63bd5.sh.
- Recovery instruction: run the saved script via terminal(command="bash /Users/davec/.hermes/cache/blocked-scripts/blocked-1788297600-eba63bd5.sh"); do not retry inline.

## Concepts
- terminal command blocking
- hardline blocklist
- shell one-liner parsing
- blocked script recovery

## Files
- `/Users/davec/.hermes/cache/blocked-scripts/blocked-1788297600-eba63bd5.sh`

_Importance: 2 · Confidence: 1_
