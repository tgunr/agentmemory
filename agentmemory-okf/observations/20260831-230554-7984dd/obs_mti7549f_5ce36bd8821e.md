---
type: discovery
title: Skill Discovery: session-librarian
description: Exploring session management capabilities
resource: agentmemory://observation/obs_mti7549f_5ce36bd8821e
tags: ["session management", "FTS5 search", "session archiving", "metadata filtering", "parallel workstreams", "discovery"]
timestamp: 2026-09-01T04:58:05.137533+00:00
source: agentmemory
session_id: 20260831_230554_7984dd
importance: 5
confidence: 1
---
# Summary

The agent retrieved the definition of the 'session-librarian' skill. This skill provides a structured way to manage conversation history, allowing for complex tasks like cleaning up duplicates, summarizing past decisions, and splitting workstreams.

## Facts
- The 'session-librarian' skill is designed to organize, find, rename, archive, and prune user sessions.
- It uses 'session_search' (FTS5) for topic discovery and 'hermes sessions' CLI for metadata operations.
- Mandatory procedure requires presenting a plan table before any mutating actions (rename, archive, delete).
- Supports branching/forking sessions via '/branch' and exporting to markdown.

## Concepts
- session management
- FTS5 search
- session archiving
- metadata filtering
- parallel workstreams

## Files
- `session-librarian`

_Importance: 5 · Confidence: 1_
