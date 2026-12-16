---
type: discovery
title: Inspection of iii-config and agentmemory state
description: Retrieving configuration and memory storage details
resource: agentmemory://observation/obs_mtaj5vqy_a46deb8b040a
tags: ["iii-engine architecture", "file-based KV store", "worker configuration", "file watcher failure", "agentmemory", "discovery"]
timestamp: 2026-08-26T20:12:26.743922+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 6
confidence: 1
---
# Summary

The user inspected the system configuration and memory state. The configuration reveals the worker architecture for the iii-engine, and the memory content highlights a known architectural issue where the iii-exec watcher fails because it looks for a 'src/' directory that doesn't exist in the distribution.

## Facts
- iii-config.yaml defines workers: iii-http (port 3111), iii-state (file-based KV), iii-queue, iii-pubsub, iii-cron, iii-stream (port 3112), iii-observability, and iii-exec.
- iii-state and iii-stream use file-based storage at /Users/davec/data/agentmemory/data/.
- iii-exec is configured to watch 'src/**/*.ts' and execute 'node dist/index.mjs'.
- standalone.json contains persistent agent memories, including architecture notes regarding a failure in the iii-exec file watcher.
- Kilo Code Gateway URL: https://api.kilo.ai/api/gateway

## Concepts
- iii-engine architecture
- file-based KV store
- worker configuration
- file watcher failure
- agentmemory

## Files
- `/Users/davec/.agentmemory/iii-config.yaml`
- `/Users/davec/.agentmemory/standalone.json`

_Importance: 6 · Confidence: 1_
