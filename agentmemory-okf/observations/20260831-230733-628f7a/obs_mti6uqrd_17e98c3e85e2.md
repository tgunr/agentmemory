---
type: discovery
title: OKF → AgentMemory reverse index skill details
description: Skill for unifying Hermes+Kilo conversation history into searchable AgentMemory store
resource: agentmemory://observation/obs_mti6uqrd_17e98c3e85e2
tags: ["OKF reverse indexing", "AgentMemory secret loading", "better-sqlite3 ABI compatibility", "idempotent ingestion", "discovery"]
timestamp: 2026-09-01T04:50:01.078308+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 7
confidence: 1
---
# Summary

Retrieved the okf-agentmemory-index skill documenting the reverse-indexer that pushes consolidated OKF bundles into AgentMemory. Covers source detection from filename prefixes, idempotent mtime tracking, resilient retries, the tail-1 secret loading gotcha, and post-reorg Node/better-sqlite3 recovery steps with restart corruption warnings.

## Facts
- Reverse indexer script at ~/.hermes/scripts/okf_to_agentmemory.py reads ~/data/consolidated-okf/bundle/*.md and POSTs to /agentmemory/remember
- Source detection uses filename prefix (hermes__/kilo__), not frontmatter, since Hermes exporter writes tags but no source field
- Idempotent via mtime tracking in ~/data/consolidated-okf/indexed.json; retries 3x with 2s/4s/6s backoff on 404/5xx
- Secret loading must use LAST AGENTMEMORY_SECRET= line (placeholder comes first) via grep | tail -1 | cut -d= -f2-
- After Node bump, better-sqlite3 native binary needs rebuild (npm rebuild) in /Volumes/AI/agentmemory; fixing binary alone insufficient
- Bare launchctl restart races can trigger engine function-registry corruption (§11.9); must verify worker not just /livez

## Concepts
- OKF reverse indexing
- AgentMemory secret loading
- better-sqlite3 ABI compatibility
- idempotent ingestion

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/.agentmemory/.env`
- `~/data/consolidated-okf/indexed.json`

_Importance: 7 · Confidence: 1_
