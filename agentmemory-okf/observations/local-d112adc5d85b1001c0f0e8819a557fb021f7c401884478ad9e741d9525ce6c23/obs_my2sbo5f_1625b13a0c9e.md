---
type: FileRead
title: Read am_to_basic_memory.py migration script
description: Tool read_file returned lines 130-216 of the AgentMemory-to-basic-memory conversion script
resource: agentmemory://observation/obs_my2sbo5f_1625b13a0c9e
tags: ["AgentMemory to basic memory migration", "markdown frontmatter generation", "idempotency map", "session distillation", "fileread"]
timestamp: 2026-12-25T09:25:15.651860+00:00
source: agentmemory
session_id: local-d112adc5d85b1001c0f0e8819a557fb021f7c401884478ad9e741d9525ce6c23
importance: 4
confidence: 1
---
# Summary

Read a portion of the am_to_basic_memory.py script that distills AgentMemory sessions into markdown session-summary notes. The code builds YAML frontmatter, renders summary/decisions/concepts sections, and implements an idempotency map keyed by session id to prevent rewriting existing notes. This reveals the migration architecture used to move agent memory into basic memory format.

## Facts
- File path: /home/davec/.hermes/scripts/am_to_basic_memory.py
- Script generates markdown notes with YAML frontmatter: title, type: session-summary, source: agentmemory, am_session, project, started, observations, tags
- Markdown sections include Summary, Key decisions, Concepts, and a Source line referencing the AgentMemory session id
- main() uses argparse with --dry-run, --limit, and --force flags
- Flow: load_secret() -> fetch_sessions() -> filter is_noise() -> sort by startedAt descending -> write notes to OUT_DIR
- Idempotency map built from existing .md files in OUT_DIR keyed by am_session id to avoid duplicate notes
- Task id: cron:df2ba22a5941:8175fa38d44e4fd293a6e6778f647e64; duration 39 ms; status ok

## Concepts
- AgentMemory to basic memory migration
- markdown frontmatter generation
- idempotency map
- session distillation

## Files
- `/home/davec/.hermes/scripts/am_to_basic_memory.py`

_Importance: 4 · Confidence: 1_
