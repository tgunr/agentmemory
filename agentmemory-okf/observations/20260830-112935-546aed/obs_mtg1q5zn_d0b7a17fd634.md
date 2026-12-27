---
type: CommandRun
title: Checked frontmatter relations/permalink usage in basic-memory notes
description: Inspection of /Users/davec/basic-memory Markdown files for relation-style frontmatter and wikilinks
resource: agentmemory://observation/obs_mtg1q5zn_d0b7a17fd634
tags: ["frontmatter YAML keys", "permalink frontmatter", "wikilinks [[ ]]", "Obsidian-style relations", "Markdown note linking", "commandrun"]
timestamp: 2026-08-30T16:50:57.102728+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 2
confidence: 1
---
# Summary

A terminal inspection of the basic-memory vault checked whether note files use relation-style frontmatter and wikilinks. It found zero 'relations:' keys but 183 'permalink:' entries, and several files containing '[[ wikilinks, indicating link conventions are used via permalinks and wikilinks rather than explicit relations. This matters for understanding how the knowledge graph/link model is represented in the notes.

## Facts
- grep for '^relations:' across *.md returned 0 matches (no relation-style frontmatter keys exist).
- grep for '^permalink:' across *.md returned 183 matches, so permalink frontmatter is present in 183 files.
- Files containing '[[ wikilinks include: config/keys/API Keys and Tokens Index.md, system-updates/qdrant-persistence-fix-2025-12-29.md, system-updates/qdrant-hybrid-architecture-implementation-2025-12-29.md, prompts/AI System Prompts/Cursor/Agent Prompt.md, buildbotics/link_subroutines.sh - Buildbotics Subroutine Linking Script.md, systems/darwin/README_wget_shortcut.md, systems/darwin/mini/underscore_cleanup_alternatives.md.
- The attempted sample dump of a file with '^relations:' produced no output because no such file exists.

## Concepts
- frontmatter YAML keys
- permalink frontmatter
- wikilinks [[ ]]
- Obsidian-style relations
- Markdown note linking

## Files
- `/Users/davec/basic-memory/config/keys/API Keys and Tokens Index.md`
- `/Users/davec/basic-memory/system-updates/qdrant-persistence-fix-2025-12-29.md`
- `/Users/davec/basic-memory/system-updates/qdrant-hybrid-architecture-implementation-2025-12-29.md`
- `/Users/davec/basic-memory/prompts/AI System Prompts/Cursor/Agent Prompt.md`
- `/Users/davec/basic-memory/buildbotics/link_subroutines.sh - Buildbotics Subroutine Linking Script.md`
- `/Users/davec/basic-memory/systems/darwin/README_wget_shortcut.md`
- `/Users/davec/basic-memory/systems/darwin/mini/underscore_cleanup_alternatives.md`

_Importance: 2 · Confidence: 1_
