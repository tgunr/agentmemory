---
type: CommandRun
title: Resolved ~/basic-memory symlink and counted markdown files
description: Inspecting basic-memory vault at /Users/davec/basic-memory and its real target /Users/davec/.startup/basic-memory
resource: agentmemory://observation/obs_mtg1p2zc_64edc35664a8
tags: ["symlink resolution", "Obsidian vault", "markdown notes storage", "basic-memory filesystem layout", "commandrun"]
timestamp: 2026-08-30T16:50:06.547941+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 3
confidence: 1
---
# Summary

A terminal command resolved the ~/basic-memory symlink to the real vault under ~/.startup/basic-memory and inventoried its structure. The 183 markdown count and the directory layout establish where the agent's notes and project files actually live, which matters for subsequent file access since the symlink path is what the agent normally references.

## Facts
- ~/basic-memory resolves via readlink to the relative path .startup/basic-memory, i.e. /Users/davec/.startup/basic-memory
- The vault contains 183 markdown files when following symlinks, excluding any path under .obsidian
- Top-level entries include buildbotics, config, containers, G-code, gcode, ideas, MCP, networking, notes, project-notes, project-overview, project-updates, projects, prompts, reference, rules, scripts, selfhost, servers, summary, system-fixes, system-tests, system-updates, systems, technical-notes
- Additional top-level entries found by find were unsub-mail and tests, plus .obsidian and .DS_Store (head listing truncated)
- Command exited with code 0

## Concepts
- symlink resolution
- Obsidian vault
- markdown notes storage
- basic-memory filesystem layout

## Files
- `/Users/davec/basic-memory`
- `/Users/davec/.startup/basic-memory`

_Importance: 3 · Confidence: 1_
