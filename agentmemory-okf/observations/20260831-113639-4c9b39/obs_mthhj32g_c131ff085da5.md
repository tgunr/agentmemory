---
type: discovery
title: OKF → AgentMemory reverse index skill details
description: Unify Hermes+Kilo history into AgentMemory
resource: agentmemory://observation/obs_mthhj32g_c131ff085da5
tags: ["OKF index", "AgentMemory", "reverse indexer", "better-sqlite3 ABI incompatibility", "function-registry corruption", "idempotent indexing", "discovery"]
timestamp: 2026-08-31T17:01:06.757125+00:00
source: agentmemory
session_id: 20260831_113639_4c9b39
importance: 7
confidence: 1
---
# Summary

The observation documents the okf-agentmemory-index skill, which describes a reverse-indexer that consolidates Hermes and Kilo conversation history into AgentMemory via OKF bundles. It covers the indexer script's behavior, secret handling requirements, idempotency mechanism, and troubleshooting steps for AM worker failures after Node upgrades or directory reorganizations.

## Facts
- Skill name: okf-agentmemory-index, version 1.0.0, author: davec
- Reverse-indexer script: ~/.hermes/scripts/okf_to_agentmemory.py (authoritative, idempotent)
- Reads ~/data/consolidated-okf/bundle/*.md; POSTs to /agentmemory/remember with type: conversation
- Source detection from filename prefix hermes__/kilo__, not frontmatter
- Idempotent via mtime tracking in ~/data/consolidated-okf/indexed.json
- post_remember() retries 3× with 2s/4s/6s backoff on 404/5xx
- load_secret() must take LAST AGENTMEMORY_SECRET= line from ~/.agentmemory/.env (placeholder first, real 64-char value second)
- Node bump breaks better-sqlite3 native binary ABI (NODE_MODULE_VERSION mismatch) causing /agentmemory/* 404s
- Restart races can cause agentmemory-hermes-integration §11.9 engine function-registry corruption

## Concepts
- OKF index
- AgentMemory
- reverse indexer
- better-sqlite3 ABI incompatibility
- function-registry corruption
- idempotent indexing

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/data/consolidated-okf/bundle/*.md`
- `~/data/consolidated-okf/indexed.json`
- `~/.agentmemory/.env`
- `/Volumes/AI/agentmemory`

_Importance: 7 · Confidence: 1_
