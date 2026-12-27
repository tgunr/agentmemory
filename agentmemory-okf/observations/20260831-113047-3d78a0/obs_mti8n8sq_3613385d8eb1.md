---
type: CommandRun
title: Inspected OKF-to-AgentMemory indexing script
description: Read first 80 lines of ~/.hermes/scripts/okf_to_agentmemory.py
resource: agentmemory://observation/obs_mti8n8sq_3613385d8eb1
tags: ["AgentMemory", "OKF conversation bundle", "memory ingestion API", "idempotent indexing", "frontmatter parsing", "commandrun"]
timestamp: 2026-09-01T05:40:10.439120+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 4
confidence: 1
---
# Summary

The inspection revealed a Python script that bulk-ingests consolidated OKF conversation Markdown into AgentMemory for cross-history search. Its idempotency, throttling, and source/project tagging design is important for reliable ingestion without duplicating or overloading the memory service.

## Facts
- Script indexes unified OKF bundle Markdown documents into a local AgentMemory instance at http://localhost:3111 via POST /agentmemory/remember.
- Memories are tagged with source hermes or kilo and project, and a later POST /agentmemory/search can span both Hermes and Kilo history.
- Each document uses a stable external id derived from its relative filename under okf for idempotency; reruns skip unchanged indexed docs by comparing mtime with local state at ~/data/consolidated-okf/indexed.json.
- Writes are throttled with sleeps to avoid AgentMemory's fragile consolidation layer; concepts include okf, okf-hermes or okf-kilo, and extractable project path for scoped searches.
- CLI options are --bundle, --url, --secret, --state, --limit, and --dry-run; defaults are bundle ~/data/consolidated-okf/bundle, state ~/data/consolidated-okf/indexed.json, and URL http://localhost:3111.
- Secret loading checks explicit flag, then the last AGENTMEMORY_SECRET= line in ~/.agentmemory/.env, then the AGENTMEMORY_SECRET environment variable; AgentMemory must be running via launchctl list and the secret must be available.
- Implementation includes frontmatter parsing and best-effort project extraction from CWD lines in conversation content; command exited 0.

## Concepts
- AgentMemory
- OKF conversation bundle
- memory ingestion API
- idempotent indexing
- frontmatter parsing

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 4 · Confidence: 1_
