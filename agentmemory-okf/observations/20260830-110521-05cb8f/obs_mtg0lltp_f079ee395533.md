---
type: discovery
title: Skill Definition: okf-agentmemory-index
description: Documentation for unifying Hermes and Kilo history into AgentMemory
resource: agentmemory://observation/obs_mtg0lltp_f079ee395533
tags: ["reverse indexing", "idempotent scripts", "ABI incompatibility", "AgentMemory", "OKF consolidation", "hermes-okf", "kilo-okf", "discovery"]
timestamp: 2026-08-30T16:19:24.730163+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 7
confidence: 1
---
# Summary

Discovered the technical specification for the `okf-agentmemory-index` skill. This skill manages the synchronization of consolidated OKF data (from Hermes and Kilo) into the AgentMemory system, including critical troubleshooting steps for environment configuration and database binary compatibility.

## Facts
- The `okf_to_agentmemory.py` script provides an idempotent reverse-index from OKF bundles to AgentMemory.
- Source detection relies on filename prefixes (`hermes__` or `kilo__`) rather than YAML frontmatter.
- The AgentMemory secret must be extracted using `tail -1` from `~/.agentmemory/.env` because the first line is a placeholder.
- Node.js upgrades (e.g., to v26) cause `better-sqlite3` ABI incompatibility, requiring `npm rebuild`.
- Improper restarts of AgentMemory can cause function-registry corruption in the `agentmemory-hermes-integration` engine.

## Concepts
- reverse indexing
- idempotent scripts
- ABI incompatibility
- AgentMemory
- OKF consolidation
- hermes-okf
- kilo-okf

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/data/consolidated-okf/bundle/*.md`
- `~/data/consolidated-okf/indexed.json`
- `~/.agentmemory/.env`
- `/Volumes/AI/agentmemory`

_Importance: 7 · Confidence: 1_
