---
type: CommandRun
title: Inspect agentmemory processes and symlinks
description: Verifying service health and data directory structure
resource: agentmemory://observation/obs_mwtz258q_fc62de3cb4d3
tags: ["process monitoring", "symlinks", "health check", "agentmemory", "commandrun"]
timestamp: 2026-11-24T00:44:10.634355+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

The user executed a diagnostic command to check the running processes of the agentmemory service, its API health, and the integrity of its data storage symlinks. The service is healthy (HTTP 200), but there are backup directories indicating a previous directory structure change.

## Facts
- Processes running: 'iii' (PID 61693) with config at /Users/davec/MCP_Local/agentmemory/iii-config.yaml and 'node dist/index.mjs' (PID 61818)
- Health check at http://127.0.0.1:3111/agentmemory/health returned HTTP 200
- state_store.db and stream_store are symlinks pointing to /Users/davec/data/agentmemory/data/
- Backup directories 'state_store.db.wrong-dir-backup' and 'stream_store.wrong-dir-backup' exist in the local data directory

## Concepts
- process monitoring
- symlinks
- health check
- agentmemory

## Files
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`
- `/Users/davec/MCP_Local/agentmemory/data/state_store.db`
- `/Users/davec/MCP_Local/agentmemory/data/stream_store`
- `/Users/davec/data/agentmemory/data/state_store.db`
- `/Users/davec/data/agentmemory/data/stream_store`

_Importance: 5 · Confidence: 1_
