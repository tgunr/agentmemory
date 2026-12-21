---
type: FileRead
title: Read agentmemory iii-config.yaml worker configuration
description: post_tool_call hook captured successful read_file of /Users/davec/MCP_Local/agentmemory/iii-config.yaml
resource: agentmemory://observation/obs_mwuu53dj_b120ba9d5009
tags: ["YAML configuration", "worker configuration", "agentmemory", "file-based storage adapter", "fileread"]
timestamp: 2026-11-24T15:14:16.279387+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

The agent read the iii-config.yaml configuration file for the agentmemory system. The file defines eight workers including HTTP, state, queue, pubsub, cron, stream, observability, and exec services, with file-based KV adapters for state and stream storage. This is routine configuration inspection providing architectural context for the local agentmemory deployment.

## Facts
- File path: /Users/davec/MCP_Local/agentmemory/iii-config.yaml
- File size: 1251 bytes, 52 lines, not truncated, not binary
- Read completed in 59ms with status ok and no error
- Defines 8 workers: iii-http (port 3111, host 127.0.0.1, CORS configured), iii-state (kv file-based adapter at /Users/davec/data/agentmemory/data/state_store.db), iii-queue (builtin adapter), iii-pubsub (local adapter), iii-cron (kv adapter), iii-stream (port 3112, host 127.0.0.1, kv file-based adapter at /Users/davec/data/agentmemory/data/stream_store), iii-observability (enabled, service_name agentmemory, memory exporter, sampling_ratio 0.1), iii-exec (watch src/**/*.ts, exec node dist/index.mjs)

## Concepts
- YAML configuration
- worker configuration
- agentmemory
- file-based storage adapter

## Files
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`

_Importance: 4 · Confidence: 1_
