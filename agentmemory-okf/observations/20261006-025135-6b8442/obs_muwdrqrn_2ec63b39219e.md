---
type: FileRead
title: AGENTS.md and .hermes.md context loading logic in prompt_builder.py
description: Lines 1660-1830 of agent/prompt_builder.py in hermes-agent repo
resource: agentmemory://observation/obs_muwdrqrn_2ec63b39219e
tags: ["AGENTS.md chain loading", ".hermes.md discovery", "git root traversal", "provenance-labelled context sections", "install tree context suppression", "fileread"]
timestamp: 2026-10-06T07:52:07.232479+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

Observed source code showing how the Hermes agent discovers and loads context instruction files (.hermes.md/HERMES.md and AGENTS.md variants). The logic walks up from cwd to the git root for .hermes.md, and walks down from git root to cwd for AGENTS.md, with per-directory filename priority (AGENTS.override.md > AGENTS.md > agents.md). A suppression guard prevents the Hermes install tree from being treated as authoritative project context unless the user explicitly points at it.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent viewing agent/prompt_builder.py lines 1660-1700 and 1740-1830
- _hermes_md_candidates finds nearest .hermes.md / HERMES.md walking up to git root
- _agents_md_directory_chain returns directories from git root down to cwd, with deeper paths taking precedence
- _agents_md_candidates checks AGENTS.override.md, AGENTS.md, then agents.md per directory; first non-empty content wins per directory
- _project_context_suppressed blocks FALLBACK-picked cwd inside Hermes install tree from gaining system-prompt authority unless explicitly configured
- _load_hermes_md returns the first non-empty .hermes.md / HERMES.md as a provenance-labelled section
- _load_agents_md merges AGENTS.md chain from git root down to cwd, each directory contributing its own labelled section

## Concepts
- AGENTS.md chain loading
- .hermes.md discovery
- git root traversal
- provenance-labelled context sections
- install tree context suppression

## Files
- `/Users/davec/.hermes/hermes-agent/agent/prompt_builder.py`

_Importance: 5 · Confidence: 1_
