---
type: CommandRun
title: Count markdown notes containing [[ links in basic-memory
description: Terminal grep counted wiki-style double-bracket links across the basic-memory notes store
resource: agentmemory://observation/obs_mtg2i5da_bd72f4a93267
tags: ["basic-memory notes store", "wikilinks / double-bracket links", "markdown knowledge graph", "grep -rl recursive file search", "commandrun"]
timestamp: 2026-08-30T17:12:42.663898+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 2
confidence: 1
---
# Summary

The agent verified how many notes in the basic-memory knowledge base use wiki-style double-bracket links, finding 63 matching markdown files. This count matters for understanding link density or graph structure within the notes store, and the sample shows links spanning config, system-updates, prompts, and summary directories.

## Facts
- Command ran: grep -rl '[[' /Users/davec/.startup/basic-memory --include='*.md' | wc -l
- Result: 63 markdown notes contain [[ double-bracket link syntax when resolved via the real/dereferenced path
- First 10 matching notes listed: config/keys/API Keys and Tokens Index.md; system-updates/qdrant-persistence-fix-2025-12-29.md; system-updates/qdrant-hybrid-architecture-implementation-2025-12-29.md; prompts/AI System Prompts/Cursor/Agent Prompt.md; buildbotics/link_subroutines.sh - Buildbotics Subroutine Linking Script.md; systems/darwin/README_wget_shortcut.md; systems/darwin/mini/underscore_cleanup_alternatives.md; summary/agentmemory/evt_f74e4cc12001nW0inhAXvDtY27.md; summary/agentmemory/stabilized-bluebubbleshermes-imessage-gateway-on-macos-tahoe.md; summary/agentmemory/evt_f74e6798b001KkD05Geks3ZjoT.md
- Command exited 0 with no error output

## Concepts
- basic-memory notes store
- wikilinks / double-bracket links
- markdown knowledge graph
- grep -rl recursive file search

## Files
- `/Users/davec/.startup/basic-memory`
- `/Users/davec/.startup/basic-memory/config/keys/API Keys and Tokens Index.md`
- `/Users/davec/.startup/basic-memory/system-updates/qdrant-persistence-fix-2025-12-29.md`
- `/Users/davec/.startup/basic-memory/system-updates/qdrant-hybrid-architecture-implementation-2025-12-29.md`
- `/Users/davec/.startup/basic-memory/prompts/AI System Prompts/Cursor/Agent Prompt.md`
- `/Users/davec/.startup/basic-memory/buildbotics/link_subroutines.sh - Buildbotics Subroutine Linking Script.md`
- `/Users/davec/.startup/basic-memory/systems/darwin/README_wget_shortcut.md`
- `/Users/davec/.startup/basic-memory/systems/darwin/mini/underscore_cleanup_alternatives.md`
- `/Users/davec/.startup/basic-memory/summary/agentmemory/evt_f74e4cc12001nW0inhAXvDtY27.md`
- `/Users/davec/.startup/basic-memory/summary/agentmemory/stabilized-bluebubbleshermes-imessage-gateway-on-macos-tahoe.md`
- `/Users/davec/.startup/basic-memory/summary/agentmemory/evt_f74e6798b001KkD05Geks3ZjoT.md`

_Importance: 2 · Confidence: 1_
