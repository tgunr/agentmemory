---
type: CommandRun
title: Listed /Users/davec/projects/Develop and checked running processes
description: Environment inspection on macOS (user davec)
resource: agentmemory://observation/obs_mxyjytky_cfdbc1f8e658
tags: ["Hermes agent", "macOS process inspection", "commandrun"]
timestamp: 2026-12-22T10:20:14.530331+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 2
confidence: 1
---
# Summary

Inspected the Develop projects directory and running processes. Only CameraGrid and Factor projects present; Hermes desktop and webui are active on the system.

## Facts
- Command ran as user davec (uid 501, admin group) on macOS
- /Users/davec/projects/Develop contains CameraGrid and Factor subdirectories
- Hermes desktop app (Renderer + GPU process) running from ~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- Hermes webui-launch.py process running via python 3.14.9 at ~/.hermes/hermes-agent
- Command exited 0

## Concepts
- Hermes agent
- macOS process inspection

## Files
- `/Users/davec/projects/Develop`

_Importance: 2 · Confidence: 1_
