---
type: file_write
title: Created AgentMemory Hermes Integration skill file
description: write_file to /Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md
resource: agentmemory://observation/obs_mtsvzu2z_df6e49d464d7
tags: ["AgentMemory Hermes integration", "Session registration", "Secret resolution", "OKF index", "Memory consolidation", "file_write"]
timestamp: 2026-09-08T16:31:30.822608+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 5
confidence: 1
---
# Summary

A new skill markdown file was written documenting AgentMemory Hermes Agent integration rules. It specifies required behaviors like loading AGENTMEMORY_SECRET from ~/.agentmemory/.env as a fallback, explicitly registering Hermes TUI session IDs via POST /agentmemory/session/start before sending observations, and various hermes CLI commands for health checks, session transfer, memory consolidation, and OKF index recovery. The file was written successfully with parent directories created and content verified.

## Facts
- Path: /Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md
- Bytes written: 3187
- Directories created: true
- Verified: true
- Lint status: skipped (no linter for .md files)
- Documentation covers secret resolution fallback, session registration, title sync, health diagnostics, session migration, memory consolidation, OKF index creation, and 404 handling

## Concepts
- AgentMemory Hermes integration
- Session registration
- Secret resolution
- OKF index
- Memory consolidation

## Files
- `/Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md`

_Importance: 5 · Confidence: 1_
