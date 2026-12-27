---
type: file_write
title: Wrote restart-and-probe.sh for AgentMemory service
description: Created /tmp/restart-and-probe.sh to restart the service and probe export at page sizes 1, 50, 200, 500
resource: agentmemory://observation/obs_mt5kyih2_20e4baf3fc56
tags: ["bash script", "launchctl service restart", "HTTP export endpoint probing", "bearer token authentication", "file_write"]
timestamp: 2026-08-23T09:03:51.297423+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 5
confidence: 1
---
# Summary

A bash script was written to cleanly restart the AgentMemory service via launchctl, wait for it to answer on localhost:3111, then probe the export endpoint at multiple page sizes using a secret read from ~/.agentmemory/.env. This is a diagnostic/restart utility for validating export behavior after service restart.

## Facts
- Tool: write_file; path: /tmp/restart-and-probe.sh (resolved: /private/tmp/restart-and-probe.sh)
- Bytes written: 948; directories created: true; verified: true
- Script unloads/loads launchctl plist com.github.agentmemory.plist, waits for port 3111, then curls /agentmemory/export?maxSessions=N&offset=0 with Bearer auth from ~/.agentmemory/.env AGENTMEMORY_SECRET
- Probed page sizes: 1, 50, 200, 500; max-time 90s per request

## Concepts
- bash script
- launchctl service restart
- HTTP export endpoint probing
- bearer token authentication

## Files
- `/tmp/restart-and-probe.sh`

_Importance: 5 · Confidence: 1_
