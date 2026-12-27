---
type: FileRead
title: Read am_to_basic_memory.py (first 60 of 229 lines)
description: Distills AgentMemory session summaries into Obsidian notes
resource: agentmemory://observation/obs_mtg0vgeq_655723eb2a9e
tags: ["AgentMemory", "Obsidian vault", "nightly pipeline", "idempotent notes", "distilled summary layer", "fileread"]
timestamp: 2026-08-30T16:27:04.269930+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 3
confidence: 1
---
# Summary

Read the first 60 lines of the am_to_basic_memory.py script. It defines the nightly pipeline step that distills AgentMemory session summaries into reviewable Obsidian markdown notes, including its configuration constants, secret loading, HTTP helper, and noise-title filtering. The remainder of the file (lines 61-229) was not yet read.

## Facts
- File: /Users/davec/.hermes/scripts/am_to_basic_memory.py (7619 bytes, 229 lines)
- Purpose: render distilled AgentMemory session *summary* layer as markdown notes in basic-memory vault, not raw observations
- Pipeline placement: runs AFTER okf_to_agentmemory.py nightly; AM is semantic index over OKF
- Output path: ~/.startup/basic-memory/summary/agentmemory/<slug>.md (git repo, diff-able)
- Idempotent: skip notes whose frontmatter already carries same am_session id; --force rewrites
- CLI: --dry-run --limit 5 (preview), --limit 5 (write first 5), no args (full run)
- Constants: AM_URL=http://localhost:3111; ENV_PATH=~/.agentmemory/.env; VAULT_DIR=~/.startup/basic-memory
- NOISE_TITLE filters telemetry noise: "Empty Session", "System Hook", "No Coding Activity", "None"
- load_secret() reads last AGENTMEMORY_SECRET= line from .env, falls back to env var
- _get(path, secret): authenticated HTTP GET with 60s timeout, JSON-decodes response
- safe_summary(): summary is dict for distilled sessions, else string 'None' or null

## Concepts
- AgentMemory
- Obsidian vault
- nightly pipeline
- idempotent notes
- distilled summary layer

## Files
- `/Users/davec/.hermes/scripts/am_to_basic_memory.py`

_Importance: 3 · Confidence: 1_
