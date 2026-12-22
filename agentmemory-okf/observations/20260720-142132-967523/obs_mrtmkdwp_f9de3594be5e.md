---
type: CommandRun
title: Restart agentmemory launchd service and verify health
description: Terminal command execution
resource: agentmemory://observation/obs_mrtmkdwp_f9de3594be5e
tags: ["launchd", "launchctl", "agentmemory", "health check", "sessions API", "port listening", "commandrun"]
timestamp: 2026-07-20T19:35:54.981457+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 5
confidence: 1
---
# Summary

Attempted to restart the agentmemory launchd service via launchctl kickstart, but the command failed due to an incorrect service target specifier. Despite the launchctl error, the service ports (3111, 3112, 3113, 49134) were already listening, and the sessions health endpoint returned HTTP 200 with 113 sessions in 88397 bytes, indicating the service was operational.

## Facts
- launchctl kickstart failed with "Unrecognized target specifier"; suggested correct target is gui/501/com.github.agentmemory
- Ports listening after restart: 127.0.0.1:3111 (iii), 127.0.0.1:3112 (iii), *:49134 (iii), 127.0.0.1:3113 (node)
- Sessions endpoint returned HTTP 200 with 88397 bytes in 0.016040s
- 113 sessions returned from /agentmemory/sessions
- Command exit code was 0

## Concepts
- launchd
- launchctl
- agentmemory
- health check
- sessions API
- port listening

## Files
- `/tmp/after.json`

_Importance: 5 · Confidence: 1_
