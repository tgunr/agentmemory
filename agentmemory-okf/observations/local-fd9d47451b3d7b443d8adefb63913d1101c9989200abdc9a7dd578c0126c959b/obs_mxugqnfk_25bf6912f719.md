---
type: CommandRun
title: agentmemory module inspection failed with state worker timeout
description: Node import of /opt/mcp/agentmemory/dist/index.mjs timed out waiting for state worker
resource: agentmemory://observation/obs_mxugqnfk_25bf6912f719
tags: ["agentmemory", "state worker", "namespace routing", "OpenTelemetry", "Estado del trabajador", "commandrun"]
timestamp: 2026-12-19T13:38:49.760260+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

An inspection command imported the agentmemory dist bundle to list its exports and check for parse/compress/prompt functions. The process failed after ~120 seconds because the state worker never became ready, with a namespace mismatch warning indicating state::list exists only in namespace agentmemory-3111, not default. This reveals a namespace routing issue in the agentmemory state worker subsystem.

## Facts
- Command: node -e import of /opt/mcp/agentmemory/dist/index.mjs, duration 120835ms
- Module exports 4 keys; none matched /parse|compress|prompt/i pattern
- Fatal error: State worker did not become ready within 120003ms (assertStateReady at dist/index.mjs:3090)
- Warning: state::list not found in namespace default; registered in namespace agentmemory-3111
- Worker registered ID: 35b85e81-9651-4870-bb3b-fbdf8311019f; OTel engine ws://localhost:49134
- Exit code 1, status error

## Concepts
- agentmemory
- state worker
- namespace routing
- OpenTelemetry
- Estado del trabajador

## Files
- `/opt/mcp/agentmemory/dist/index.mjs`

_Importance: 5 · Confidence: 1_
