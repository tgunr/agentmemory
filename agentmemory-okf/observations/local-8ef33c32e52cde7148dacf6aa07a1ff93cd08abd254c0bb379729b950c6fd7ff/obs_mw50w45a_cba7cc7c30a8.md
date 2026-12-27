---
type: CommandRun
title: Qdrant podman container health check via SSH
description: SSH to pve.local, checked qdrant logs and restart/uptime info
resource: agentmemory://observation/obs_mw50w45a_cba7cc7c30a8
tags: ["podman", "qdrant", "container logs", "health check", "vector database", "commandrun"]
timestamp: 2026-11-06T13:41:14.106894+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 4
confidence: 1
---
# Summary

A health check on the qdrant vector database container running under podman on pve.local showed successful recovery of multiple collections on startup with zero restarts, indicating stable operation since 07:36 CST. The tail of the logs confirmed all listed collections reached 100% recovery.

## Facts
- Ran ssh pve.local with sudo podman logs --tail 12 qdrant and sudo podman inspect qdrant for restart count and start time
- Collections recovered: ws-2917c28b97fa7166, ws-62be517e46e1bfb7, kilo_codebase, darwin_minipolymicronet_collection; ws-af2f1280b18af31f was loading at output cutoff
- restarts=0, started=2026-11-06 07:36:28.924974293 -0600 CST
- Command exit code was 0 with no error

## Concepts
- podman
- qdrant
- container logs
- health check
- vector database

_Importance: 4 · Confidence: 1_
