---
type: FileRead
title: Read agentmemory entry point
description: Examining src/index.ts for system architecture
resource: agentmemory://observation/obs_mxalymuo_415790d309b7
tags: ["modular architecture", "vector search", "state management", "worker registration", "hybrid search", "session maintenance", "fileread"]
timestamp: 2026-12-05T16:09:36.816391+00:00
source: agentmemory
session_id: local-6f8a698d48ef5e60fbeb7df972c1463302f6b4f2c90fcd2a473e5f09773261d6
importance: 5
confidence: 1
---
# Summary

The user read the main entry point of the agent memory service to understand its architectural structure. The file reveals a modular design with distinct layers for state (KV/Vector), function registration (Search/Summarize/Consolidate), and runtime management.

## Facts
- The file src/index.ts serves as the central orchestration point for the agent memory system.
- It imports a wide array of specialized modules for state management (KV, VectorIndex, HybridSearch), functions (privacy, capture, summarize, consolidate), and configuration.
- The system uses an "iii-sdk" for worker registration and trigger actions.
- Key functionalities include vector backfilling, session maintenance, disk size management, and privacy scrubbing.

## Concepts
- modular architecture
- vector search
- state management
- worker registration
- hybrid search
- session maintenance

## Files
- `~/MCP_Local/agentmemory/src/index.ts`

_Importance: 5 · Confidence: 1_
