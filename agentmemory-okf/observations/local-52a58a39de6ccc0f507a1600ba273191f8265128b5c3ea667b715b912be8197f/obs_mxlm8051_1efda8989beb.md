---
type: discovery
title: Skill Discovery: okf-agentmemory-index
description: Documentation for unifying Hermes and Kilo history into AgentMemory
resource: agentmemory://observation/obs_mxlm8051_1efda8989beb
tags: ["reverse indexing", "idempotent scripts", "ABI incompatibility", "AgentMemory", "OKF", "Hermes", "Kilo", "discovery"]
timestamp: 2026-12-13T09:02:21.877720+00:00
source: agentmemory
session_id: local-52a58a39de6ccc0f507a1600ba273191f8265128b5c3ea667b715b912be8197f
importance: 7
confidence: 1
---
# Summary

The user discovered the `okf-agentmemory-index` skill, which details how to push consolidated Hermes and Kilo history into AgentMemory. It provides critical troubleshooting for secret loading, source detection, and fixing SQLite binary incompatibilities after environment changes.

## Facts
- The tool `okf_to_agentmemory.py` performs a reverse index from OKF bundles to AgentMemory (AM).
- AgentMemory's normal flow is unidirectional (AM → OKF); this skill enables the reverse (OKF → AM).
- Source detection (hermes vs kilo) relies on filename prefixes (`hermes__` / `kilo__`) because frontmatter is unreliable.
- The indexer is idempotent, tracking state in `~/data/consolidated-okf/indexed.json` via `mtime`.
- Critical trap: `~/.agentmemory/.env` contains a placeholder secret on the first line; the real secret is on the last line.
- Node.js upgrades (e.g., to v26) cause `better-sqlite3` ABI incompatibility, breaking AM REST routes.

## Concepts
- reverse indexing
- idempotent scripts
- ABI incompatibility
- AgentMemory
- OKF
- Hermes
- Kilo

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/data/consolidated-okf/indexed.json`
- `~/.agentmemory/.env`
- `/Volumes/AI/agentmemory`

_Importance: 7 · Confidence: 1_
