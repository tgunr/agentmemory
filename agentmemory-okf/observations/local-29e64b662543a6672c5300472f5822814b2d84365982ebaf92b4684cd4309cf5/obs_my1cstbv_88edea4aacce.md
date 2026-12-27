---
type: FileRead
title: Read am_to_basic_memory.py distillation script
description: Script that renders AgentMemory session summaries as Obsidian notes
resource: agentmemory://observation/obs_my1cstbv_88edea4aacce
tags: ["AgentMemory", "Obsidian vault", "session summary distillation", "idempotent note generation", "fileread"]
timestamp: 2026-12-24T09:22:55.483786+00:00
source: agentmemory
session_id: local-29e64b662543a6672c5300472f5822814b2d84365982ebaf92b4684cd4309cf5
importance: 3
confidence: 1
---
# Summary

Read the am_to_basic_memory.py script which distills AgentMemory session summaries into Obsidian markdown notes. It is idempotent, filters noise titles, and writes to the basic-memory vault summary directory. The file content was truncated before the end.

## Facts
- File path: /home/davec/.hermes/scripts/am_to_basic_memory.py
- Purpose: distill AgentMemory session summaries into human-readable Obsidian notes in the basic-memory vault
- Pipeline placement: runs AFTER okf_to_agentmemory.py nightly; AM is semantic index over OKF
- Notes land in ~/.startup/basic-memory/summary/agentmemory/<slug>.md (git repo, diff-able)
- Idempotent: skips notes whose frontmatter already carries same am_session id (use --force to rewrite)
- Usage: --dry-run --limit 5 (preview), --limit 5 (write first 5), no args (full run)
- AM_URL = http://localhost:3111; ENV_PATH = ~/.agentmemory/.env; VAULT_DIR = ~/.startup/basic-memory
- NOISE_TITLE filters: "Empty Session", "System Hook", "No Coding Activity", "None"
- load_secret reads last AGENTMEMORY_SECRET= line from env file (placeholder lives first)
- safe_summary returns summary dict if present else {}
- slugify converts title to lowercase hyphenated slug (max 60)
- pick_tags builds tags from concepts (up to 4) plus project basename
- Output was truncated mid-file at canonical_am_id function

## Concepts
- AgentMemory
- Obsidian vault
- session summary distillation
- idempotent note generation

## Files
- `/home/davec/.hermes/scripts/am_to_basic_memory.py`

_Importance: 3 · Confidence: 1_
