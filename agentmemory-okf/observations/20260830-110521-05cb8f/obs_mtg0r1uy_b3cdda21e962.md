---
type: CommandRun
title: Inspected agentmemory session-summary frontmatter and file signatures
description: Ran terminal commands in ~/.startup/basic-memory/summary/agentmemory to verify markdown frontmatter and file metadata
resource: agentmemory://observation/obs_mtg0r1uy_b3cdda21e962
tags: ["markdown frontmatter", "session-summary", "stat birth time", "grep signature detection", "commandrun"]
timestamp: 2026-08-30T16:23:38.790203+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 4
confidence: 1
---
# Summary

The agent ran a terminal command to inspect a session-summary markdown file's full frontmatter, confirming fields like title, type, source, am_session, project path, started date, observation count, tags, and permalink. It then checked all markdown files for a specific signature pattern (2-space indented tags, no permalink) and found zero matches. Finally, it listed the three oldest files by birth time, all sharing timestamp 1788106899.

## Facts
- Directory: ~/.startup/basic-memory/summary/agentmemory
- Inspected file: web-search-for-slow-roasted-duck-recipes-with-cooking-techni.md
- Frontmatter type: session-summary, source: agentmemory, am_session: 2026061309072923008600, project: /Users/davec/.hermes, started: 2026-08-13, observations: 2
- Tags in file: agentmemory, session-summary, slow-roasted-duck, low-temperature-roasting, skin-piercing-technique, fat-rendering, project-hermes
- Permalink: main/summary/agentmemory/web-search-for-slow-roasted-duck-recipes-with-cooking-techni
- Grep for signature pattern "^  - " across *.md returned 0 matching files
- Oldest 3 files by birth time (stat %B): added-metrics-reset-functionality-and-comprehensive-tests-to.md, agent-session-initialization.md, ai-agent-session-initialization.md — all at timestamp 1788106899

## Concepts
- markdown frontmatter
- session-summary
- stat birth time
- grep signature detection

## Files
- `~/.startup/basic-memory/summary/agentmemory/web-search-for-slow-roasted-duck-recipes-with-cooking-techni.md`

_Importance: 4 · Confidence: 1_
