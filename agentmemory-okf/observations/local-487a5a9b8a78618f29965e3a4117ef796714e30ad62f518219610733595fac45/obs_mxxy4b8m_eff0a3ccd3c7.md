---
type: CommandRun
title: List Hermes state snapshots and retired profile databases
description: Inspect pre-update snapshot and retired agent state.db files
resource: agentmemory://observation/obs_mxxy4b8m_eff0a3ccd3c7
tags: ["filesystem inspection", "Hermes state database", "state snapshot", "commandrun"]
timestamp: 2026-12-22T00:08:39.142907+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 3
confidence: 1
---
# Summary

Inspected the pre-update Hermes snapshot and all retired profile state databases. The snapshot contains a 45 MB state.db, while retired profiles retain much larger historical databases, especially ai, cc, and ollama.

## Facts
- Pre-update snapshot directory /Users/davec/.hermes/state-snapshots/20260616-162211-pre-update contains state.db (45,105,152 bytes) plus config, auth, process, and manifest files
- Retired profile state.db paths include ai, ai-skeleton, cc, cc-skeleton, designer, designer-skeleton, ollama, ollama-skeleton, worker, and worker-skeleton variants
- Largest retired databases are ai (290,816,000 bytes), ollama (58,490,880 bytes), cc (79,106,048 bytes), designer (8,318,976 bytes), and worker (8,654,848 bytes)
- Command completed successfully with exit code 0

## Concepts
- filesystem inspection
- Hermes state database
- state snapshot

## Files
- `/Users/davec/.hermes/state-snapshots/20260616-162211-pre-update/state.db`
- `/Users/davec/.hermes/_retired/ai-20261214_003945/state.db`
- `/Users/davec/.hermes/_retired/ai-skeleton-20261214_004022/state.db`
- `/Users/davec/.hermes/_retired/cc-20261214_003945/state.db`
- `/Users/davec/.hermes/_retired/cc-skeleton-20261214_004022/state.db`
- `/Users/davec/.hermes/_retired/designer-20261214_003945/state.db`
- `/Users/davec/.hermes/_retired/designer-skeleton-20261214_004022/state.db`
- `/Users/davec/.hermes/_retired/ollama-20261214_003800/state.db`
- `/Users/davec/.hermes/_retired/ollama-skeleton-20261214_004004/state.db`
- `/Users/davec/.hermes/_retired/ollama-skeleton-20261214_004027/state.db`
- `/Users/davec/.hermes/_retired/worker-20261214_003800/state.db`
- `/Users/davec/.hermes/_retired/worker-skeleton-20261214_004004/state.db`

_Importance: 3 · Confidence: 1_
