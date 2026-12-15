---
type: CommandRun
title: Inspect WebUI error logs
description: Reading tail of ~/.hermes/logs/webui.error.log
resource: agentmemory://observation/obs_mu1gmn7h_f5137d34b2f0
tags: ["token exchange degradation", "provider-catalog rebuild", "MallocStackLogging", "process exit", "commandrun"]
timestamp: 2026-09-14T16:31:16.726894+00:00
source: agentmemory
session_id: 20260914_112945_75f89a
importance: 4
confidence: 1
---
# Summary

The user inspected the WebUI error logs to diagnose system health. The logs reveal several issues including memory logging warnings, Copilot token exchange degradation, and performance bottlenecks in provider-catalog rebuilds.

## Facts
- Multiple Python processes reporting MallocStackLogging warnings.
- Copilot token exchange is degraded to RAW token due to exchange unavailability.
- live provider-catalog rebuilds are exceeding the 4.0s budget, triggering fallback mechanisms.
- A process exit was recorded for pid=17618.

## Concepts
- token exchange degradation
- provider-catalog rebuild
- MallocStackLogging
- process exit

## Files
- `~/.hermes/logs/webui.error.log`

_Importance: 4 · Confidence: 1_
