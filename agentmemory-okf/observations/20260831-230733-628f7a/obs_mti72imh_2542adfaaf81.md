---
type: Observation
title: OKF to AgentMemory reverse-index skill loaded
description: Skill okf-agentmemory-index documents unifying Hermes and Kilo history in AgentMemory.
resource: agentmemory://observation/obs_mti72imh_2542adfaaf81
tags: ["AgentMemory", "OKF index", "Hermes and Kilo history consolidation", "idempotent indexing with mtime state", "AgentMemory API retries", "better-sqlite3 native ABI compatibility", "Node module version mismatch", "engine function-registry corruption", "observation"]
timestamp: 2026-09-01T04:56:03.782011+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 7
confidence: 1
---
# Summary

The loaded skill explains how to push consolidated Hermes and Kilo OKF conversation bundles into AgentMemory so both histories are searchable together. It also documents a fragile recovery path for AgentMemory after environment changes, including native module ABI mismatches and restart risks.

## Facts
- AgentMemory normally exports AM to OKF via okf_mirror.sh and does not read OKF bundles back in; the skill defines a reverse indexer to push consolidated OKF into AgentMemory for one-query search across both tools.
- The authoritative reverse indexer is ~/.hermes/scripts/okf_to_agentmemory.py; it reads ~/data/consolidated-okf/bundle/*.md and posts each document to POST /agentmemory/remember with type conversation and concepts including okf, okf-source, source, and optional project.
- Source is detected reliably from filename prefixes hermes__ or kilo__, not from frontmatter, because the Hermes OKF exporter writes tags including hermes but no source field.
- The indexer is idempotent using mtime state in ~/data/consolidated-okf/indexed.json, rerunning skips unchanged docs and repushes only new or changed docs.
- post_remember retries 3 times with 2s, 4s, and 6s backoff on 404 or 5xx to survive transient AgentMemory flaps.
- The AgentMemory secret must be loaded from the last AGENTMEMORY_SECRET line in ~/.agentmemory/.env with tail -1 or equivalent, because the file has a placeholder line first and the real value second; using head -1 causes Bearer calls to fail.
- Usage: python3 ~/.hermes/scripts/okf_to_agentmemory.py --dry-run --limit 5 for parsing only, and without flags for a full idempotent run; verify writes with POST /agentmemory/search using a term from an indexed doc.
- After a reorg or brew upgrade, verify the AgentMemory worker, not only /livez; a Node bump such as to v26 can leave better-sqlite3 ABI-incompatible with NODE_MODULE_VERSION 127 versus 147, so the REST worker node dist/index.mjs fails to register DB-backed routes and /agentmemory/* 404 even when the iii engine is up.
- Repair steps in Terminal.app because the harness blocks launchctl and pkill: cd /Volumes/AI/agentmemory, export PATH=/opt/homebrew/bin:/opt/homebrew/sbin:/usr/local/bin:/usr/bin:/bin, run npm rebuild better-sqlite3, and smoke test with node -e using better-sqlite3 in-memory prepare select 1.
- Fixing the binary is necessary but not sufficient; restarting AgentMemory can trigger agentmemory-hermes-integration section 11.9 engine function-registry corruption when the engine briefly sees two live workers for the same api namespace and in-memory function-to-worker ownership conflicts.

## Concepts
- AgentMemory
- OKF index
- Hermes and Kilo history consolidation
- idempotent indexing with mtime state
- AgentMemory API retries
- better-sqlite3 native ABI compatibility
- Node module version mismatch
- engine function-registry corruption

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/data/consolidated-okf/bundle/*.md`
- `~/data/consolidated-okf/indexed.json`
- `~/.agentmemory/.env`
- `/Volumes/AI/agentmemory`

_Importance: 7 · Confidence: 1_
