---
type: CommandRun
title: Verified 5 wiki-linked Basic Memory files exist
description: Terminal check of originally-wikilinked files and git-tracked status
resource: agentmemory://observation/obs_mtg2hghd_faf7a6dacc33
tags: ["wikilinks", "Basic Memory", "recursive grep search", "git ls-files", "file existence check", "commandrun"]
timestamp: 2026-08-30T17:12:10.414854+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 3
confidence: 1
---
# Summary

A diagnostic command confirmed that the checked wikilinked Basic Memory files are present and contain [[ links, and that they remain tracked in git. However, a broad recursive recheck returned 0 matching files despite per-file counts, indicating a path, quoting, or invocation discrepancy worth investigating.

## Facts
- config/keys/API Keys and Tokens Index.md exists with 6 [[ occurrences
- system-updates/qdrant-persistence-fix-2025-12-29.md exists with 2 [[ occurrences
- prompts/AI System Prompts/Cursor/Agent Prompt.md exists with 2 [[ occurrences
- buildbotics/link_subroutines.sh - Buildbotics Subroutine Linking Script.md exists with 2 [[ occurrences
- systems/darwin/README_wget_shortcut.md exists with 3 [[ occurrences
- Broad recheck grep -rl '\[\[' /Users/davec/basic-memory --include='*.md' returned 0 files, contradicting the per-file counts
- git ls-files in /Users/davec/.startup shows all 5 checked files tracked under basic-memory/, none deleted vs HEAD

## Concepts
- wikilinks
- Basic Memory
- recursive grep search
- git ls-files
- file existence check

## Files
- `/Users/davec/basic-memory/config/keys/API Keys and Tokens Index.md`
- `/Users/davec/basic-memory/system-updates/qdrant-persistence-fix-2025-12-29.md`
- `/Users/davec/basic-memory/prompts/AI System Prompts/Cursor/Agent Prompt.md`
- `/Users/davec/basic-memory/buildbotics/link_subroutines.sh - Buildbotics Subroutine Linking Script.md`
- `/Users/davec/basic-memory/systems/darwin/README_wget_shortcut.md`

_Importance: 3 · Confidence: 1_
