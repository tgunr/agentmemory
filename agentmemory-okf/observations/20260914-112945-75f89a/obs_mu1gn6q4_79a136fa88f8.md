---
type: CommandRun
title: Inspect WebUI watchdog logs
description: Checking ~/.hermes/logs/webui-watchdog.log for service stability issues
resource: agentmemory://observation/obs_mu1gn6q4_79a136fa88f8
tags: ["service health check", "watchdog monitoring", "service restart loop", "port 8787", "commandrun"]
timestamp: 2026-09-14T16:31:42.025050+00:00
source: agentmemory
session_id: 20260914_112945_75f89a
importance: 5
confidence: 1
---
# Summary

The watchdog log reveals persistent instability in the WebUI service. Even when the port is responding, the service fails its internal health checks, triggering repeated restart attempts that often fail.

## Facts
- WebUI service (ai.hermes.webui) frequently fails health checks.
- Port 8787 is reported as responding, but health checks fail subsequently.
- Multiple restart attempts have failed to resolve the health check issue.
- Log entries show a pattern of "RESTART" followed by "FAIL" or "WARN: health check failed".

## Concepts
- service health check
- watchdog monitoring
- service restart loop
- port 8787

## Files
- `~/.hermes/logs/webui-watchdog.log`

_Importance: 5 · Confidence: 1_
