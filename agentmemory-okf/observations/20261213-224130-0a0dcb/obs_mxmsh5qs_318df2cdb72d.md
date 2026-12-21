---
type: CommandRun
title: Read iii-config.yaml worker configuration
description: cat /Users/davec/MCP_Local/agentmemory/iii-config.yaml returned agentmemory worker definitions
resource: agentmemory://observation/obs_mxmsh5qs_318df2cdb72d
tags: ["YAML configuration", "worker processes", "agentmemory", "kv adapter", "file-based storage", "commandrun"]
timestamp: 2026-12-14T04:45:12.916168+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 4
confidence: 1
---
# Summary

A terminal command read the iii-config.yaml file, revealing the full worker topology for the agentmemory system including HTTP server, state, queue, pubsub, cron, stream, observability, and exec workers with their respective adapters, ports, and storage paths.

## Facts
- Command: cat /Users/davec/MCP_Local/agentmemory/iii-config.yaml, exit code 0, status ok
- Workers defined: iii-http (port 3111, host 127.0.0.1, CORS for localhost:3111/3113), iii-state (kv adapter, file_based, state_store.db), iii-queue (builtin adapter), iii-pubsub (local adapter), iii-cron (kv adapter), iii-stream (port 3112, host 127.0.0.1, kv adapter, file_based stream_store), iii-observability (enabled, memory exporter, sampling_ratio 0.1), iii-exec (watches src/**/*.ts, runs node dist/index.mjs)
- State store path: /Users/davec/data/agentmemory/data/state_store.db
- Stream store path: /Users/davec/data/agentmemory/data/stream_store

## Concepts
- YAML configuration
- worker processes
- agentmemory
- kv adapter
- file-based storage

## Files
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`

_Importance: 4 · Confidence: 1_
