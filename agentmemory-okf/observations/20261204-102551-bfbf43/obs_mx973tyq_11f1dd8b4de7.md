---
type: discovery
title: Skill discovery: shell-command-patterns
description: Guidelines for handling terminal limitations and environment safety
resource: agentmemory://observation/obs_mx973tyq_11f1dd8b4de7
tags: ["shell hardline blocklist", "non-interactive shell", "shell environment isolation", "terminal payload recovery", "discovery"]
timestamp: 2026-12-04T16:25:58.898365+00:00
source: agentmemory
session_id: 20261204_102551_bfbf43
importance: 7
confidence: 1
---
# Summary

The agent retrieved the 'shell-command-patterns' skill, which outlines critical procedures for bypassing terminal parser limits and preventing accidental execution of user aliases or environment-specific commands during diagnostics.

## Facts
- The terminal tool has a "hardline" blocklist for oversized or malformed inline payloads (e.g., heredocs, large pipelines).
- Recovery for blocked commands: Write the script to a file via `write_file` and run it using `bash /path/to/file`.
- Diagnostic scripts inherit the user's interactive rc files (e.g., .zshrc), which can cause side effects if aliases or eval are used.
- To ensure isolation, run scripts in non-interactive shells (`sh script.sh`) and avoid sourcing rc files.
- Each `terminal` call is a fresh shell; variables do not persist between calls unless they are part of the session environment.

## Concepts
- shell hardline blocklist
- non-interactive shell
- shell environment isolation
- terminal payload recovery

## Files
- `/Users/davec/.hermes/cache/blocked-scripts/`

_Importance: 7 · Confidence: 1_
