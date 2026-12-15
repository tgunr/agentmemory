---
type: discovery
title: Skill View: okf-agentmemory-index
description: Documentation for the OKF to AgentMemory consolidation process
resource: agentmemory://observation/obs_mxolyo2q_16a14c8201f9
tags: ["reverse index", "idempotent synchronization", "ABI incompatibility", "AgentMemory", "OKF index", "discovery"]
timestamp: 2026-12-15T11:18:24.866355+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 7
confidence: 1
---
# Summary

Discovered the technical specification for the `okf-agentmemory-index` skill. This explains how to unify Hermes and Kilo history into AgentMemory using a reverse-indexing Python script and details critical troubleshooting steps for authentication and environment breaks.

## Facts
- AgentMemory (AM) is write-only from OKF; it does not read OKF bundles back in.
- The `okf_to_agentmemory.py` script performs idempotent synchronization from `~/data/consolidated-okf/bundle/*.md` to AM.
- Source detection (Hermes vs Kilo) relies on filename prefixes (`hermes__` / `kilo__`) rather than frontmatter.
- The script uses `~/data/consolidated-okf/indexed.json` to track `mtime` for idempotency.
- `AGENTMEMORY_SECRET` must be extracted using `tail -1` because the `.env` file contains a placeholder on the first line.
- Node.js version upgrades (e.g., to v26) cause `better-sqlite3` ABI incompatibility, leading to 404s on REST routes.

## Concepts
- reverse index
- idempotent synchronization
- ABI incompatibility
- AgentMemory
- OKF index

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/data/consolidated-okf/indexed.json`
- `~/.agentmemory/.env`

_Importance: 7 · Confidence: 1_
