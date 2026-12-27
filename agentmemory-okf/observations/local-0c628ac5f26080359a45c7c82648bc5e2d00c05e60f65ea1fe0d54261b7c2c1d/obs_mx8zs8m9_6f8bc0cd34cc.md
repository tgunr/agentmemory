---
type: CommandRun
title: Checked Hermes launchd jobs and gateway process status
description: Terminal command listing hermes-related launchctl entries and running gateway processes
resource: agentmemory://observation/obs_mx8zs8m9_6f8bc0cd34cc
tags: ["launchd / launchctl service management", "hermes gateway process", "macOS process inspection", "commandrun"]
timestamp: 2026-12-04T13:01:00.705671+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to inspect launchctl hermes jobs and running gateway processes. Discovered multiple hermes services running under launchd, including an active gateway process (PID 21521) supervised externally, plus a child Python worker. This confirms the Hermes agent infrastructure is operational on this macOS system.

## Facts
- launchctl list shows 6 hermes-related jobs: ai.hermes.webui-watchdog, application.com.nousresearch.hermes.939170690.939172574, ai.hermes.webui, com.davec.hermes.gitautocommit, ai.hermes.gateway, ai.hermes.basic-memory-obsidian-backfill
- Gateway process PID 21521 running via osascript JavaScript with hermes gateway run --external-supervisor, started Thu Dec 3 12:12:49 2026
- Child Python process PID 21624 spawned by gateway, using Python 3.14.9 at /Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/bin/python3
- Hermes installation located at /Users/davec/.hermes/hermes-agent/, logs at /Users/davec/.hermes/logs/gateway.log and gateway.error.log
- Command completed successfully (status: ok, duration 422ms, no error)

## Concepts
- launchd / launchctl service management
- hermes gateway process
- macOS process inspection

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes/logs/gateway.log`
- `/Users/davec/.hermes/logs/gateway.error.log`

_Importance: 5 · Confidence: 1_
