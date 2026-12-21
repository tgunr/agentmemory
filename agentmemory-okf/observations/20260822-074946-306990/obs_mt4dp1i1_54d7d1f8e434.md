---
type: FileRead
title: Read ~/.hermes/AGENTS.md for agent instructions
description: Terminal command piped AGENTS.md through head -60
resource: agentmemory://observation/obs_mt4dp1i1_54d7d1f8e434
tags: ["AGENTS.md", "agent instructions", "configuration file", "fileread"]
timestamp: 2026-08-22T12:52:45.909342+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 1
confidence: 1
---
# Summary

The agent checked for repository-specific agent instructions in ~/.hermes/AGENTS.md before working. Because the output was empty with exit code 0, no project guidelines were loaded and the agent proceeded with defaults.

## Facts
- Command executed: cat ~/.hermes/AGENTS.md 2>/dev/null | head -60
- Output was empty string; exit code 0
- No content returned, so the file either does not exist or is empty (stderr suppressed)

## Concepts
- AGENTS.md
- agent instructions
- configuration file

## Files
- `~/.hermes/AGENTS.md`

_Importance: 1 · Confidence: 1_
