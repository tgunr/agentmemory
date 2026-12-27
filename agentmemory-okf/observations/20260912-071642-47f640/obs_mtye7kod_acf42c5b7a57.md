---
type: Error
title: Terminal command blocked by agent safety system
description: post_tool_call hook, timestamp 2026-09-12T13:00:15.845518+00:00
resource: agentmemory://observation/obs_mtye7kod_acf42c5b7a57
tags: ["command blocking", "shell command execution", "agent safety restrictions", "LevelDB log parsing", "error"]
timestamp: 2026-09-12T13:00:15.845518+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A terminal command searching LevelDB/log files for Hermes session IDs was blocked by the agent's safety system before execution. The command payload exceeded parser limits and cannot be run inline, even with approval overrides. The script was persisted to disk for manual execution outside the agent environment.

## Facts
- Command attempted to grep *.ldb and *.log files in /tmp/hermes-ls-snapshot for "lastSessionId" and "hermes.desktop.lastSessionId" patterns
- Exit code -1, status: blocked, output empty
- Block reason: unconditional blocklist / command parser limit on oversized inline payload
- Blocked script saved to /Users/davec/.hermes/cache/blocked-scripts/blocked-1789218015-2911e174.sh
- Recovery: run bash on saved script outside the agent; do not retry inline

## Concepts
- command blocking
- shell command execution
- agent safety restrictions
- LevelDB log parsing

## Files
- `/Users/davec/.hermes/cache/blocked-scripts/blocked-1789218015-2911e174.sh`
- `/tmp/hermes-ls-snapshot`

_Importance: 5 · Confidence: 1_
