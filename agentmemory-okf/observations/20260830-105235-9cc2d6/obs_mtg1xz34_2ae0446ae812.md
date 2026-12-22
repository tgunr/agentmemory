---
type: CommandRun
title: Terminal command blocked: HERMES_SESSION_ID inspection
description: post_tool_call hook, terminal tool
resource: agentmemory://observation/obs_mtg1xz34_2ae0446ae812
tags: ["terminal command blocking", "environment variable inspection", "command allowlist/blocklist", "commandrun"]
timestamp: 2026-08-30T16:57:01.405969+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

The agent tried to run a shell command to print the HERMES_SESSION_ID environment variable and read it from /proc. The terminal parser blocked the command as an unparseable inline payload on the unconditional blocklist. The script was persisted to a cache file for manual execution outside the agent instead of being retried inline.

## Facts
- Command attempted: echo HERMES_SESSION_ID and inspect /proc/$$/environ
- Exit code: -1; status: blocked
- Block reason: unconditional blocklist on oversized/unparseable inline command payload
- Blocked script saved to: /Users/davec/.hermes/cache/blocked-scripts/blocked-1788109021-447e54f7.sh
- Recovery: run bash on the saved script file outside the agent
- Block cannot be bypassed via --yolo, /yolo, approvals.mode=off, or cron approve mode

## Concepts
- terminal command blocking
- environment variable inspection
- command allowlist/blocklist

## Files
- `/Users/davec/.hermes/cache/blocked-scripts/blocked-1788109021-447e54f7.sh`

_Importance: 4 · Confidence: 1_
