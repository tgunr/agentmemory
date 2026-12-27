---
type: CommandRun
title: Inspected agentmemory export JSON structure
description: Read exported memory database metadata from a temporary file
resource: agentmemory://observation/obs_mxvy262l_714daa1747e8
tags: ["agentmemory export", "JSON schema inspection", "Python terminal execution", "commandrun"]
timestamp: 2026-12-20T14:31:26.780124+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 3
confidence: 1
---
# Summary

The script loaded the agentmemory export and printed its schema and record counts. It shows a version 0.9.27 export with one session and one observation bucket but many memory, summary, semantic-memory, graph, insight, and access-log records. This establishes the data structure and scale for subsequent analysis or retrieval.

## Facts
- Executed Python via hermes_tools.terminal to inspect /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/agentmemory-export-mem-15880.json.
- Export version is 0.9.27 and exportedAt is 2026-12-20T14:31:08.707Z.
- Top-level keys: version, exportedAt, sessions, observations, memories, summaries, profiles, graphNodes, graphEdges, semanticMemories, actions, actionEdges, sentinels, facets, lessons, insights, accessLogs, pagination.
- Top-level counts: sessions=1, observations=1, memories=8370, summaries=10026, profiles=1, graphNodes=5000, graphEdges=5000, semanticMemories=6909, actions=13, actionEdges=1, sentinels=1, facets=147, lessons=10, insights=2277, accessLogs=4762, pagination=4.
- Session keys include cwd, endedAt, id, observationCount, project, startedAt, status, updatedAt; observations bucket key is cb731076e754.

## Concepts
- agentmemory export
- JSON schema inspection
- Python terminal execution

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/agentmemory-export-mem-15880.json`

_Importance: 3 · Confidence: 1_
