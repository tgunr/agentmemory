---
type: discovery
title: OKF → AgentMemory reverse index skill (okf-agentmemory-index)
description: Viewed skill definition for unifying Hermes+Kilo history into AgentMemory
resource: agentmemory://observation/obs_mu70pvjk_f85a07e38596
tags: ["OKF → AgentMemory reverse index", "Hermes/Kilo conversation history consolidation", "AgentMemory API (POST /agentmemory/remember, POST /agentmemory/search)", "Idempotent indexing with mtime tracking", "better-sqlite3 native binary ABI compatibility", "discovery"]
timestamp: 2026-09-18T13:52:30.700994+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 6
confidence: 1
---
# Summary

Viewed the okf-agentmemory-index skill, which documents a reverse-indexer that consolidates Hermes and Kilo conversation history into a searchable AgentMemory store. The indexer parses YAML frontmatter from consolidated OKF bundle markdown files and pushes them to AM with idempotent mtime tracking and retry logic. Critical operational details include taking the last AGENTMEMORY_SECRET line from .env, verifying via results[].observation.facts rather than .content, and rebuilding better-sqlite3 after Node version bumps.

## Facts
- Skill name: okf-agentmemory-index, version 1.0.0, author davec; tags: agentmemory, okf, hermes, kilo, search, consolidation, indexing
- Authoritative indexer script: ~/.hermes/scripts/okf_to_agentmemory.py (idempotent)
- Reads ~/data/consolidated-okf/bundle/*.md; POSTs each to POST /agentmemory/remember with type: conversation
- Source detection from filename prefix hermes__ / kilo__ (NOT frontmatter source field)
- Idempotency via mtime tracking in ~/data/consolidated-okf/indexed.json; retries 3× with 2s/4s/6s backoff on 404/5xx
- AM secret: use LAST AGENTMEMORY_SECRET= line in ~/.agentmemory/.env (placeholder is first); head -1 causes silent 401/404
- Verify writes via POST /agentmemory/search; read results[].observation.facts[], NOT .content/.text
- AM recovery after Node bump: npm rebuild better-sqlite3 in /Volumes/AI/agentmemory; bare launchctl reload is insufficient

## Concepts
- OKF → AgentMemory reverse index
- Hermes/Kilo conversation history consolidation
- AgentMemory API (POST /agentmemory/remember, POST /agentmemory/search)
- Idempotent indexing with mtime tracking
- better-sqlite3 native binary ABI compatibility

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/data/consolidated-okf/bundle/*.md`
- `~/data/consolidated-okf/indexed.json`
- `~/.agentmemory/.env`
- `/Volumes/AI/agentmemory`
- `references/am-search-response-shape.md`

_Importance: 6 · Confidence: 1_
