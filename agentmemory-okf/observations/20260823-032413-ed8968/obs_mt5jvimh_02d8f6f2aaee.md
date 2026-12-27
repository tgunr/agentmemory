---
type: CommandRun
title: Blocked memory export probe command
description: Terminal attempt to call the agent memory export endpoint was blocked before execution.
resource: agentmemory://observation/obs_mt5jvimh_02d8f6f2aaee
tags: ["agent memory export", "terminal command blocklist", "Bearer authentication", "blocked script recovery", "commandrun"]
timestamp: 2026-08-23T08:33:31.909465+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 3
confidence: 1
---
# Summary

A probe was attempted to verify access to the local agent memory export endpoint, but the terminal blocked the inline command before it could run. This prevents confirming whether the export endpoint is reachable or whether the export response is valid. The saved blocked script provides the recommended recovery path if the operation is still needed.

## Facts
- The command attempted to read AGENTMEMORY_SECRET from ~/.agentmemory/.env and use it as a Bearer token for http://127.0.0.1:3111/agentmemory/export.
- The tool returned exit code -1 with status blocked and error BLOCKED (hardline).
- The error says the command is on an unconditional blocklist for oversized or unparseable inline payloads such as heredocs or giant one-liners, and cannot be run with --yolo, approvals.mode=off, or cron approve mode.
- The blocked command was saved to /Users/davec/.hermes/cache/blocked-scripts/blocked-1787474011-755db049.sh, with recovery guidance to run that script via bash and not retry inline.

## Concepts
- agent memory export
- terminal command blocklist
- Bearer authentication
- blocked script recovery

## Files
- `/Users/davec/.hermes/cache/blocked-scripts/blocked-1787474011-755db049.sh`

_Importance: 3 · Confidence: 1_
