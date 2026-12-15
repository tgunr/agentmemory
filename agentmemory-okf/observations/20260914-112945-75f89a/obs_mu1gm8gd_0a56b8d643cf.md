---
type: CommandRun
title: Inspect WebUI Watchdog Logs
description: Tail logs from webui-watchdog.log
resource: agentmemory://observation/obs_mu1gm8gd_0a56b8d643cf
tags: ["health check failure", "service watchdog", "port binding issue", "webui-watchdog", "commandrun"]
timestamp: 2026-09-14T16:30:57.604032+00:00
source: agentmemory
session_id: 20260914_112945_75f89a
importance: 5
confidence: 1
---
# Summary

The watchdog logs reveal a recurring failure cycle where the WebUI fails to pass health checks or fails to restart on port 8787. This suggests a potential port conflict, application crash, or misconfigured health check endpoint.

## Facts
- WebUI is failing to restart on port 8787 repeatedly.
- Logs indicate "port 8787 responding but health check failed" in some instances.
- Watchdog service is attempting automatic restarts of ai.hermes.webui due to unhealthy state.

## Concepts
- health check failure
- service watchdog
- port binding issue
- webui-watchdog

## Files
- `~/.hermes/logs/webui-watchdog.log`

_Importance: 5 · Confidence: 1_
