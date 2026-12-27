---
type: CommandRun
title: Hermes log health check since 14:39 relaunch
description: Terminal command scanned ~/.hermes/logs/desktop.log for errors and process status
resource: agentmemory://observation/obs_mxmb4rtl_d0f2108e9485
tags: ["log health check", "passive reads", "gateway process monitoring", "hermes desktop log", "commandrun"]
timestamp: 2026-12-13T20:39:41.529105+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command was executed to verify Hermes system health after a 14:39 relaunch. It counted passive reads, handler errors, and cold envelopes in the desktop log since relaunch, all returning zero, and checked whether the gateway process was alive. The clean results suggest no errors or passive-read activity occurred since the relaunch, though no gateway process match was visible in the output.

## Facts
- Tool: terminal, call ID call_function_plrx89zes5nh_1, task ID local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
- Log file scanned: ~/.hermes/logs/desktop.log, filtered from timestamp 2026-12-13 14:39:00
- Passive read stacks since relaunch: 0
- "Error occurred in handler" occurrences since relaunch: 0
- "cold" envelope occurrences (renderer side): 0
- Gateway process check (pgrep gateway.run/hermes gateway run): no matching process shown in output
- Exit code 0, no error, duration 327ms, status ok

## Concepts
- log health check
- passive reads
- gateway process monitoring
- hermes desktop log

## Files
- `~/.hermes/logs/desktop.log`

_Importance: 5 · Confidence: 1_
