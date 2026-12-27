---
type: discovery
title: okf-agentmemory-index skill documentation retrieved
description: Skill view for okf-agentmemory-index v1.0.0 by davec
resource: agentmemory://observation/obs_mthif8j6_06c1ac4a1125
tags: ["okf-agentmemory-index", "Hermes-Kilo consolidation", "AgentMemory reverse index", "better-sqlite3 ABI compatibility", "AGENTMEMORY_SECRET loading", "discovery"]
timestamp: 2026-08-31T17:26:06.830873+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 6
confidence: 1
---
# Summary

Viewed the okf-agentmemory-index skill, which documents a reverse indexer unifying Hermes and Kilo conversation history into AgentMemory. The observation includes the indexer script location, usage, secret-loading pitfalls, and AM worker recovery steps after Node/binary ABI breaks.

## Facts
- Skill name: okf-agentmemory-index, description: Unify Hermes+Kilo history into AgentMemory via OKF index, version 1.0.0, author davec
- Tags: agentmemory, okf, hermes, kilo, search, consolidation, indexing
- Authoritative indexer script: ~/.hermes/scripts/okf_to_agentmemory.py (idempotent)
- Reads ~/data/consolidated-okf/bundle/*.md and POSTs to POST /agentmemory/remember with type: conversation
- Source detection uses filename prefix hermes__ / kilo__, not frontmatter source field
- Idempotency tracked via mtime in ~/data/consolidated-okf/indexed.json; skips unchanged docs
- post_remember() retries 3x with 2s/4s/6s backoff on 404/5xx
- AGENTMEMORY_SECRET loaded from last matching line in ~/.agentmemory/.env (placeholder is first line; head -1 causes silent 401s)
- Node bump breaks better-sqlite3 native ABI (NODE_MODULE_VERSION mismatch); fix via npm rebuild better-sqlite3 in /Volumes/AI/agentmemory
- Restart races can cause agentmemory-hermes-integration §11.9 engine function-registry corruption

## Concepts
- okf-agentmemory-index
- Hermes-Kilo consolidation
- AgentMemory reverse index
- better-sqlite3 ABI compatibility
- AGENTMEMORY_SECRET loading

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/.agentmemory/.env`
- `/Volumes/AI/agentmemory`
- `~/data/consolidated-okf/bundle/*.md`
- `~/data/consolidated-okf/indexed.json`

_Importance: 6 · Confidence: 1_
