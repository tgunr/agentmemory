---
type: CommandRun
title: Investigate AgentMemory export failures
description: Analyzing cron logs and testing REST endpoint response
resource: agentmemory://observation/obs_mxomi5uo_59153fb1d66b
tags: ["HTTP 405 Method Not Allowed", "REST API export", "cron job failure", "launchctl service management", "commandrun"]
timestamp: 2026-12-15T11:33:34.368929+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 6
confidence: 1
---
# Summary

The user executed a shell command to inspect recent Hermes cron outputs and benchmark curl requests to the AgentMemory export endpoint. The logs reveal a persistent HTTP 405 error during chunked exports, suggesting the service is misconfigured or the endpoint does not support the requested method.

## Facts
- Cron logs from ~/.hermes/cron/output/9dfd463ca7d0/ consistently show EXPORT_FAILED errors.
- Error details: HTTP 405 Method Not Allowed for http://127.0.0.1:3111/agentmemory/export.
- The AgentMemory REST service is running on port 3111.
- Suggested recovery: restart via `launchctl unload/load ~/Library/LaunchAgents/com.github.agentmemory.plist`.

## Concepts
- HTTP 405 Method Not Allowed
- REST API export
- cron job failure
- launchctl service management

## Files
- `~/.hermes/cron/output/9dfd463ca7d0/2026-12-10_03-03-29.md`
- `~/.hermes/cron/output/9dfd463ca7d0/2026-12-11_03-01-46.md`
- `~/.hermes/cron/output/9dfd463ca7d0/2026-12-12_03-03-03.md`

_Importance: 6 · Confidence: 1_
