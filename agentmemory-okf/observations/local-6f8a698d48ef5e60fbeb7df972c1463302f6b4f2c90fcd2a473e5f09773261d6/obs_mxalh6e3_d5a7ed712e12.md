---
type: CommandRun
title: Inspect agentmemory logs
description: Examining startup logs from /tmp/agentmemory.stdout.log
resource: agentmemory://observation/obs_mxalh6e3_d5a7ed712e12
tags: ["OpenTelemetry", "REST API", "State management", "In-memory storage", "commandrun"]
timestamp: 2026-12-05T15:56:02.331374+00:00
source: agentmemory
session_id: local-6f8a698d48ef5e60fbeb7df972c1463302f6b4f2c90fcd2a473e5f09773261d6
importance: 3
confidence: 1
---
# Summary

The user ran 'head' to inspect the initialization process of the agentmemory service. The logs reveal the configuration loading, API port assignment, and the registration of various state functions and triggers.

## Facts
- Config file located at /Users/davec/MCP_Local/agentmemory/iii-config.yaml
- API listening on 127.0.0.1:3111
- OpenTelemetry is enabled with memory exporter (max_spans=1000)
- System uses 8 workers
- Warning: In-memory store method is being used, which is not production-safe

## Concepts
- OpenTelemetry
- REST API
- State management
- In-memory storage

## Files
- `/tmp/agentmemory.stdout.log`
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`

_Importance: 3 · Confidence: 1_
