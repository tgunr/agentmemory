---
type: CommandRun
title: Restore agentmemory service
description: Executing restore-am2.sh to restart local engine and viewer
resource: agentmemory://observation/obs_mxlwfsg9_bf53081ab554
tags: ["service restoration", "launchd", "REST API", "stream API", "agentmemory", "commandrun"]
timestamp: 2026-12-13T13:48:21.321954+00:00
source: agentmemory
session_id: 20261213_073925_1146c6
importance: 6
confidence: 1
---
# Summary

The user ran a restoration script to bring the agentmemory system back online after a failed launchctl attempt. The engine and its associated APIs (REST, Stream, Worker) and the viewer were successfully started and verified via probes.

## Facts
- Legacy load via launchctl failed with exit code 134
- Service started manually via wrapper; pid 30461 is /Users/davec/.local/bin/iii
- Engine config located at /Users/davec/MCP_Local/agentmemory/iii-config.yaml
- REST API listening on 127.0.0.1:3111
- Stream API listening on 127.0.0.1:3112
- Worker Engine listening on 0.0.0.0:49134
- Viewer UI available at http://localhost:3113
- Current active sessions: 10395

## Concepts
- service restoration
- launchd
- REST API
- stream API
- agentmemory

## Files
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`
- `/Users/davec/.local/bin/iii`

_Importance: 6 · Confidence: 1_
