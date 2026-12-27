---
type: CommandRun
title: Cleaned up verify launchd jobs; discovered real webui service down
description: Removed 4 local.hermes.verify.* jobs, but ai.hermes.webui not listening on 8787
resource: agentmemory://observation/obs_muuuofc0_0cc66af95e84
tags: ["launchd", "macOS service management", "service downtime", "Hermes webui", "commandrun"]
timestamp: 2026-10-05T06:09:53.564992+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 6
confidence: 1
---
# Summary

Removed temporary verification launchd jobs and their plists. However, the cleanup revealed the actual Hermes webui service (ai.hermes.webui) is not running—no process on port 8787 and the public endpoint returns 503. The watchdog job exists but has not restarted it. Next step is to investigate why ai.hermes.webui exited (status 1) and restart it.

## Facts
- Booted out 4 verify jobs: local.hermes.verify.hijack, .gate, .path, .confirm
- Removed /tmp/local.hermes.verify.*.plist files
- No remaining local.hermes.verify jobs in launchctl list
- Real webui jobs present: ai.hermes.webui-watchdog and ai.hermes.webui, but PID shows "-" (not running)
- Port 8787 has nothing listening
- Public URL https://hermes.polymicro.net/ returns HTTP 503

## Concepts
- launchd
- macOS service management
- service downtime
- Hermes webui

## Files
- `/tmp/local.hermes.verify.*.plist`

_Importance: 6 · Confidence: 1_
