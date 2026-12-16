---
type: discovery
title: Skill Discovery: okf-agentmemory-index
description: Documentation for unifying Hermes and Kilo history into AgentMemory
resource: agentmemory://observation/obs_mu6yjea6_d22c1175daba
tags: ["reverse indexing", "idempotent synchronization", "ABI incompatibility", "AgentMemory", "OKF (Open Knowledge Format)", "Hermes", "Kilo", "discovery"]
timestamp: 2026-09-18T12:51:29.161859+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 7
confidence: 1
---
# Summary

Discovered the documentation for the `okf-agentmemory-index` skill, which outlines the process for consolidating Hermes and Kilo conversation histories into AgentMemory. It provides critical troubleshooting steps for secret loading, binary compatibility issues with SQLite, and correct search result verification.

## Facts
- AgentMemory (AM) is a one-way data flow (AM -> OKF) and does not natively read OKF bundles back in.
- The `okf_to_agentmemory.py` script performs idempotent synchronization of consolidated OKF markdown files into AM via `POST /agentmemory/remember`.
- Source detection relies on filename prefixes (`hermes__` or `kilo__`) rather than YAML frontmatter.
- The `AGENTMEMORY_SECRET` must be extracted using `tail -1` from `~/.agentmemory/.env` because the first line is a placeholder.
- AM failures after Node.js updates often stem from `better-sqlite3` ABI incompatibility, requiring `npm rebuild better-sqlite3`.
- Search results store hit text in `results[].observation.facts[]`, not `content` or `text`.

## Concepts
- reverse indexing
- idempotent synchronization
- ABI incompatibility
- AgentMemory
- OKF (Open Knowledge Format)
- Hermes
- Kilo

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/.agentmemory/.env`
- `~/data/consolidated-okf/bundle/*.md`
- `~/data/consolidated-okf/indexed.json`
- `/Volumes/AI/agentmemory`

_Importance: 7 · Confidence: 1_
