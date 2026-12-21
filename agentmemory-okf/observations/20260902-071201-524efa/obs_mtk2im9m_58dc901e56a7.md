---
type: FileRead
title: Read prompt_builder.py AGENTS.md chain loader (lines 2236-2312)
description: Hermes agent prompt builder: AGENTS.md directory chain, dedup, and section assembly
resource: agentmemory://observation/obs_mtk2im9m_58dc901e56a7
tags: ["AGENTS.md directory chain loading", "prompt construction", "content deduplication", "AGENTS.override.md", "fileread"]
timestamp: 2026-09-02T12:24:09.267775+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 5
confidence: 1
---
# Summary

Read the AGENTS.md loading logic in prompt_builder.py, which builds a directory chain from git root to cwd, loads the first matching AGENTS file per directory (override preferred), deduplicates identical content, and assembles provenance-labeled sections with context truncation. This matters because it controls how project and personal instruction files are merged into the agent prompt.

## Facts
- _agents_md_directory_chain(cwd_path) returns git root down to cwd, deeper directories take precedence; returns [cwd] when no git root or cwd is root
- _load_agents_md merges AGENTS.override.md / AGENTS.md / agents.md per directory, first name wins, override beats tracked
- Identical content encountered again down the chain is deduplicated via seen_content set
- Each section labeled with filename or relative path, then scanned and truncated via _scan_context_content and _truncate_content
- Single section returned as-is; multiple sections merged with per-file budgets already applied
- Ported from superagent-ai/grok-cli src/utils/instructions.ts directoryChain
- Read offset 2230, limit 150; output truncated after line ~2312

## Concepts
- AGENTS.md directory chain loading
- prompt construction
- content deduplication
- AGENTS.override.md

## Files
- `/Users/davec/.hermes/hermes-agent/agent/prompt_builder.py`

_Importance: 5 · Confidence: 1_
