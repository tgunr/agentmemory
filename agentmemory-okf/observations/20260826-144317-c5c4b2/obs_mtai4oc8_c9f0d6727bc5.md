---
type: task
title: Project list retrieved; active project is TurboQuant
description: project_list hook returned 8 projects with turboquant active
resource: agentmemory://observation/obs_mtai4oc8_c9f0d6727bc5
tags: ["project registry", "active workspace", "workspace paths", "task"]
timestamp: 2026-08-26T19:43:30.869864+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 3
confidence: 1
---
# Summary

The project_list tool enumerated all registered projects and identified TurboQuant as the currently active workspace. This reveals the overall project layout across /Volumes/AI and /Users/davec, including a duplicate agentmemory registration with two different ID styles.

## Facts
- Active project: id "p_daee2db0", slug "turboquant", name "TurboQuant", primary_path /Users/davec/MCP_Local/turboquant-mlx
- Projects registered: comfy (/Volumes/AI/Comfy), agentmemory (/Volumes/AI/agentmemory), exo (/Volumes/AI/exo), hermes (/Users/davec/.hermes), mcp (/Users/davec/.hermes/profiles/ai/workspace/mcp), ollama (/Volumes/AI/ollama)
- Two distinct agentmemory entries exist: id "ec1fdb9f-cab9-4471-8d89-33797906d1ca" (slug agentmemory) and id "p_40415cbd" (slug agentmemory-2), both pointing to /Volumes/AI/agentmemory
- All projects except turboquant have active: false

## Concepts
- project registry
- active workspace
- workspace paths

## Files
- `/Users/davec/MCP_Local/turboquant-mlx`
- `/Volumes/AI/Comfy`
- `/Volumes/AI/agentmemory`
- `/Volumes/AI/exo`
- `/Users/davec/.hermes`
- `/Users/davec/.hermes/profiles/ai/workspace/mcp`
- `/Volumes/AI/ollama`

_Importance: 3 · Confidence: 1_
