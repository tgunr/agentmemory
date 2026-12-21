---
type: file_edit
title: Patched basic-memory skill SKILL.md frontmatter and usage docs
description: skill_manage patch added version, author, license, hermes tags, related_skills, and When to Use section
resource: agentmemory://observation/obs_mtg2nofq_0625f6decd9f
tags: ["skill metadata frontmatter", "knowledge management", "MCP knowledge server", "Obsidian", "file watcher re-indexing pitfall", "wikilinks", "markdown", "file_edit"]
timestamp: 2026-08-30T17:17:00.659969+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

The skill_manage tool patched the SKILL.md file for the basic-memory skill, replacing a minimal frontmatter and heading with an expanded metadata block and detailed usage guidance. The patch added structured hermes metadata (version, author, license, tags, related skills) and a "When to Use" section explaining when to invoke the skill for examining or editing basic-memory markdown vault files, including warnings about file-watcher re-indexing and setup tasks. This matters because it improves skill discoverability and clarifies operational boundaries for the knowledge-management MCP server.

## Facts
- Tool: skill_manage, action: patch, skill name: basic-memory
- Replaced frontmatter block with expanded version including version: 1, author: hermes-curator, license: MIT
- Added hermes section with tags [knowledge-management, obsidian, markdown, sqlite, mcp] and related_skills: [hermes-agent]
- Expanded heading with ## When to Use section covering vault graph, Obsidian/Notion viewers, wikilink backfilling, and file-watcher re-indexing pitfall
- Result: success true, "Patched SKILL.md in skill 'basic-memory' (1 replacement)"

## Concepts
- skill metadata frontmatter
- knowledge management
- MCP knowledge server
- Obsidian
- file watcher re-indexing pitfall
- wikilinks
- markdown

## Files
- `basic-memory/SKILL.md`

_Importance: 5 · Confidence: 1_
