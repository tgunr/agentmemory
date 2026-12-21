---
type: FileRead
title: Read Hermes memory documentation (lines 220-278)
description: website/docs/user-guide/features/memory.md
resource: agentmemory://observation/obs_muurdeym_0c71e351fe33
tags: ["session search", "FTS5 full-text search", "Learning Journey", "memory configuration", "fileread"]
timestamp: 2026-10-05T04:37:21.016995+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 5
confidence: 1
---
# Summary

Read the memory features documentation covering session_search capabilities, the comparison between persistent memory and session search, the Learning Journey timeline system for pruning/correcting learned content, and the memory configuration options in ~/.hermes/config.yaml.

## Facts
- Session search uses SQLite at ~/.hermes/state.db with FTS5 full-text search
- Session search returns actual messages from the DB with no LLM summarization or truncation
- Persistent Memory: ~1,300 tokens, instant, token cost every prompt; Session Search: unlimited, ~20ms FTS5 query, free
- Learning Journey (/journey) is a timeline of learned skills and memory entries, driven by graph data across CLI, TUI, and desktop app
- Journey commands: list (node ids), delete (archive skills, remove memory chunks), edit (open in $EDITOR)
- Config in ~/.hermes/config.yaml: memory_enabled, user_profile_enabled, memory_char_limit (2200), user_char_limit (1375), write_approval

## Concepts
- session search
- FTS5 full-text search
- Learning Journey
- memory configuration

## Files
- `/Users/davec/.hermes/hermes-agent/website/docs/user-guide/features/memory.md`

_Importance: 5 · Confidence: 1_
