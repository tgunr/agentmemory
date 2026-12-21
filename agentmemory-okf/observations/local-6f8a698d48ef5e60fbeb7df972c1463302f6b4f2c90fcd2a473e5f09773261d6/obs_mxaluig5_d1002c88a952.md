---
type: FileRead
title: Read iii-config.yaml worker configuration
description: Configuration for the "iii" agentmemory service workers
resource: agentmemory://observation/obs_mxaluig5_d1002c88a952
tags: ["iii configuration", "YAML config", "HTTP worker port", "KV file-based adapter", "CORS allowed_origins", "observability service_name", "dev file watcher", "agentmemory service", "fileread"]
timestamp: 2026-12-05T16:06:24.485721+00:00
source: agentmemory
session_id: local-6f8a698d48ef5e60fbeb7df972c1463302f6b4f2c90fcd2a473e5f09773261d6
importance: 3
confidence: 1
---
# Summary

The agent read the iii-config.yaml file for the agentmemory MCP local project, revealing the service architecture: an HTTP worker on port 3111, a stream worker on port 3112, file-based KV state and stream stores under /Users/davec/data/agentmemory/data, plus queue, pubsub, cron, observability, and a dev exec watcher running node dist/index.mjs. This matters for understanding service ports, data locations, and how to run or modify the local agentmemory service.

## Facts
- Config defines 8 workers: iii-http, iii-state, iii-queue, iii-pubsub, iii-cron, iii-stream, iii-observability, iii-exec
- iii-http listens on 127.0.0.1:3111, default_timeout 180000, CORS allowed_origins localhost/127.0.0.1 on ports 3111 and 3113, allowed_methods GET/POST/PUT/DELETE/OPTIONS
- iii-state uses kv adapter with store_method file_based at /Users/davec/data/agentmemory/data/state_store.db
- iii-queue uses builtin adapter; iii-pubsub uses local adapter; iii-cron uses kv adapter
- iii-stream listens on 127.0.0.1:3112 with kv file_based adapter at /Users/davec/data/agentmemory/data/stream_store
- iii-observability is enabled with service_name agentmemory, exporter memory, sampling_ratio 0.1, metrics_enabled true, logs_enabled true, logs_console_output false
- iii-exec watches src/**/*.ts and runs node dist/index.mjs
- File is 52 lines, 1251 bytes, read completely without truncation

## Concepts
- iii configuration
- YAML config
- HTTP worker port
- KV file-based adapter
- CORS allowed_origins
- observability service_name
- dev file watcher
- agentmemory service

## Files
- `~/MCP_Local/agentmemory/iii-config.yaml`

_Importance: 3 · Confidence: 1_
