---
type: file_write
title: Created am_to_basic_memory.py to distill AgentMemory summaries into Obsidian notes
description: New pipeline script converting AM session summaries into basic-memory vault markdown
resource: agentmemory://observation/obs_mtg0n4e7_4ccd735661fb
tags: ["AgentMemory", "basic-memory vault", "Obsidian notes", "session summary distillation", "idempotent script", "frontmatter", "slugify", "nightly pipeline", "file_write"]
timestamp: 2026-08-30T16:20:35.443239+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 6
confidence: 1
---
# Summary

Created a new script that reads AgentMemory session summaries via the local HTTP API and renders them as human-readable Obsidian markdown notes in the basic-memory vault. It is positioned after the nightly okf_to_agentmemory.py step, filters telemetry-noise sessions, and is idempotent via an am_session frontmatter key so re-runs skip already-written notes.

## Facts
- Script written to /Users/davec/.hermes/scripts/am_to_basic_memory.py (7016 bytes, dirs created, lint status ok)
- Pipeline placement: runs AFTER okf_to_agentmemory.py nightly; AM is the semantic index over OKF, this renders the distilled summary layer (not raw observations)
- Output notes land in ~/.startup/basic-memory/summary/agentmemory/<slug>.md; vault is a git repo so notes are diff-able/reviewable
- Idempotent: skips a note whose frontmatter already carries the same am_session id; --force rewrites
- CLI flags: --dry-run, --limit N, --force
- Endpoint AM_URL = http://localhost:3111; secret loaded from last AGENTMEMORY_SECRET= line in ~/.agentmemory/.env, falling back to env var
- Filters noise sessions by title: "Empty Session", "System Hook", "No Coding Activity", "None"
- Slugify helper lowercases, strips non-word chars, collapses spaces/hyphens, max length 60
- Tags: base ["agentmemory", "session-summary"] plus up to 4 slugified concepts (max 32 chars) plus project-<name> tag
- Frontmatter fields include title, type: session-summary, source: agentmemory, am_session, project, started, observations
- Sessions with neither narrative nor keyDecisions are skipped (returns None)
- Uses urllib.request with Bearer auth header and 60s timeout, 60s; parses ISO startedAt to YYYY-MM-DD

## Concepts
- AgentMemory
- basic-memory vault
- Obsidian notes
- session summary distillation
- idempotent script
- frontmatter
- slugify
- nightly pipeline
- OKF
- Bearer auth

## Files
- `/Users/davec/.hermes/scripts/am_to_basic_memory.py`
- `~/.agentmemory/.env`
- `~/.startup/basic-memory/summary/agentmemory/`

_Importance: 6 · Confidence: 1_
