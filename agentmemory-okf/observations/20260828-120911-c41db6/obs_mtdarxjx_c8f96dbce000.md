---
type: CommandRun
title: Terminal network diagnostic command blocked by agent blocklist
description: post_tool_call hook, exit_code -1
resource: agentmemory://observation/obs_mtdarxjx_c8f96dbce000
tags: ["command blocklist", "network diagnostics", "inline command restriction", "commandrun"]
timestamp: 2026-08-28T18:40:57.498492+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A terminal command to inspect network interfaces, routes to 192.168.88.128 and 10.1.2.1, and ping those hosts was rejected by the agent's command parser. The inline payload was flagged as oversized/malformed and persisted to a blocked script file; the user must execute it manually outside the agent.

## Facts
- Command attempted to list interfaces via ifconfig -l, check routes to 192.168.88.128 and 10.1.2.1, and ping both hosts
- Block reason: oversized/unparseable inline command payload on unconditional blocklist
- Block applies regardless of --yolo, /yolo, approvals.mode=off, or cron approve mode
- Blocked script saved to /Users/davec/.hermes/cache/blocked-scripts/blocked-1787942457-882fcf56.sh
- Recovery: run terminal(command="bash /Users/davec/.hermes/cache/blocked-scripts/blocked-1787942457-882fcf56.sh") outside the agent

## Concepts
- command blocklist
- network diagnostics
- inline command restriction

## Files
- `/Users/davec/.hermes/cache/blocked-scripts/blocked-1787942457-882fcf56.sh`

_Importance: 5 · Confidence: 1_
