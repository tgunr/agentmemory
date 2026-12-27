---
type: FileRead
title: Read am_to_basic_memory.py AgentMemory-to-Obsidian pipeline script
description: Tool: read_file on /home/davec/.hermes/scripts/am_to_basic_memory.py (261 lines, 8791 bytes, truncated at line 30)
resource: agentmemory://observation/obs_my2sde94_b48ae8b3e58c
tags: ["AgentMemory to basic-memory pipeline", "Obsidian markdown notes", "idempotent script", "am_session id frontmatter", "Python script", "fileread"]
timestamp: 2026-12-25T09:26:36.136681+00:00
source: agentmemory
session_id: local-d112adc5d85b1001c0f0e8819a557fb021f7c401884478ad9e741d9525ce6c23
importance: 4
confidence: 1
---
# Summary

The agent read the first 30 lines of am_to_basic_memory.py, a Python script that converts AgentMemory session summaries into markdown notes for the basic-memory Obsidian vault. It runs nightly after okf_to_agentmemory.py, writes idempotent notes keyed by am_session id in frontmatter, and stores them in a git-tracked vault directory.

## Facts
- Script path: /home/davec/.hermes/scripts/am_to_basic_memory.py
- Total lines: 261; file size: 8791 bytes; output truncated showing lines 1-30
- Script purpose: distills AgentMemory session summaries into human-readable Obsidian notes in basic-memory vault
- Pipeline placement: runs AFTER okf_to_agentmemory.py (nightly); renders distilled summary layer, not raw observations
- Notes output path: ~/.startup/basic-memory/summary/agentmemory/<slug>.md (vault is a git repo)
- Idempotent: skips notes whose frontmatter already carries the same am_session id; --force to rewrite
- CLI usage: --dry-run --limit N (preview), --limit N (write first N), no args (full run)
- Read completed successfully in 28ms, status ok

## Concepts
- AgentMemory to basic-memory pipeline
- Obsidian markdown notes
- idempotent script
- am_session id frontmatter
- Python script

## Files
- `/home/davec/.hermes/scripts/am_to_basic_memory.py`

_Importance: 4 · Confidence: 1_
