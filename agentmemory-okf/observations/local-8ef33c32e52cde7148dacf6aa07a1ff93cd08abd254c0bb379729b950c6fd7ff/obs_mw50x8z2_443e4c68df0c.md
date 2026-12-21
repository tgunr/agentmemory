---
type: CommandRun
title: Qdrant readiness check on pve.local
description: SSH polled localhost:6333 until Qdrant responded HTTP 200, then counted collections
resource: agentmemory://observation/obs_mw50x8z2_443e4c68df0c
tags: ["Qdrant vector database", "health check polling", "collection count", "SSH remote execution", "commandrun"]
timestamp: 2026-11-06T13:42:07.018770+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local waited for Qdrant to start by polling its HTTP endpoint every 10 seconds for up to 400 seconds. Qdrant responded successfully after approximately 50 seconds, and the instance currently hosts 56 collections. This confirms the vector database is running and accessible.

## Facts
- SSH target: pve.local
- Qdrant endpoint: http://127.0.0.1:6333
- Qdrant became available after ~50 seconds (HTTP 200)
- Collection count: 56 collections
- Command exit code: 0, no error

## Concepts
- Qdrant vector database
- health check polling
- collection count
- SSH remote execution

## Files
- `pve.local`

_Importance: 5 · Confidence: 1_
