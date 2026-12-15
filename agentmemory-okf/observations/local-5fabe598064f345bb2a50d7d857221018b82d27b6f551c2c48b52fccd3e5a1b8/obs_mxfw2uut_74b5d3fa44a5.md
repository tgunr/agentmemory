---
type: FileRead
title: Read iii-config.yaml
description: Examine system configuration for agentmemory
resource: agentmemory://observation/obs_mxfw2uut_74b5d3fa44a5
tags: ["microservices architecture", "KV adapter", "CORS configuration", "observability exporter", "file-based storage", "fileread"]
timestamp: 2026-12-09T08:51:40.853367+00:00
source: agentmemory
session_id: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8
importance: 6
confidence: 1
---
# Summary

The configuration file for the agentmemory system was read to understand its architecture. It reveals a multi-worker setup using various adapters for state, queue, pubsub, and streaming.

## Facts
- The system uses multiple workers: iii-http, iii-state, iii-queue, iii-pubsub, iii-cron, iii-stream, iii-observability, and iii-exec.
- iii-http runs on 127.0.0.1:3111 with specific CORS allowed origins.
- State and Stream workers use file_based KV adapters located in /Users/davec/data/agentmemory/data/.
- Observability is enabled with a 0.1 sampling ratio and memory exporter.
- iii-exec watches src/**/*.ts and executes node dist/index.mjs.

## Concepts
- microservices architecture
- KV adapter
- CORS configuration
- observability exporter
- file-based storage

## Files
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`

_Importance: 6 · Confidence: 1_
