---
type: discovery
title: OKF → AgentMemory reverse index skill overview
description: Skill for unifying Hermes+Kilo conversation history into AgentMemory
resource: agentmemory://observation/obs_mthm6dyh_a153962d07c5
tags: ["OKF reverse indexing", "AgentMemory", "Hermes Kilo consolidation", "better-sqlite3 ABI compatibility", "idempotent indexing", "secret loading tail -1", "discovery"]
timestamp: 2026-08-31T19:11:12.421778+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 7
confidence: 1
---
# Summary

The skill documents how to consolidate Hermes and Kilo Code history into AgentMemory. Its reverse-indexer script is idempotent and resilient, detects source by filename prefix, and loads the secret from the last matching env line. It also warns that after environment upgrades, fixing the better-sqlite3 binary is necessary but not sufficient, and restarts can corrupt the engine function registry.

## Facts
- Skill "okf-agentmemory-index" (v1.0.0, author davec) unifies Hermes and Kilo Code conversation history into one searchable AgentMemory store.
- AM's normal flow is AM → OKF only (okf_mirror.sh export); it does NOT read OKF bundles back, so reverse indexing must be done actively.
- Reverse-indexer lives at ~/.hermes/scripts/okf_to_agentmemory.py and reads ~/data/consolidated-okf/bundle/*.md.
- For each doc it parses YAML frontmatter and POSTs to POST /agentmemory/remember with concepts [okf, okf-<source>, <source>, <project?>], type: conversation.
- Source detection uses filename prefix hermes__/kilo__ (reliable), NOT frontmatter, because Hermes OKF exporter writes tags but no source field.
- Idempotent: tracks mtime in ~/data/consolidated-okf/indexed.json; re-run skips unchanged docs and re-pushes only new/changed.
- Resilient: post_remember() retries 3x with 2s/4s/6s backoff on 404/5xx.
- Secret: load_secret() takes the LAST AGENTMEMORY_SECRET= line because the .env has a placeholder first and the real 64-char value second.
- AM secret from ~/.agentmemory/.env: always use tail -1, never head -1, to avoid grabbing the placeholder and silently 401/404ing.
- After a /Volumes/AI reorg or brew upgrade, verify the WORKER, not just /livez, because a Node bump leaves better-sqlite3 native binary ABI-incompatible.
- Fix binary in /Volumes/AI/agentmemory: npm rebuild better-sqlite3, then verify with node require('better-sqlite3').
- Restarting AM can trigger agentmemory-hermes-integration §11.9 engine function-registry corruption when two live workers race for the same api::* namespace.

## Concepts
- OKF reverse indexing
- AgentMemory
- Hermes Kilo consolidation
- better-sqlite3 ABI compatibility
- idempotent indexing
- secret loading tail -1

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/data/consolidated-okf/bundle/*.md`
- `~/data/consolidated-okf/indexed.json`
- `~/.agentmemory/.env`
- `/Volumes/AI/agentmemory`

_Importance: 7 · Confidence: 1_
