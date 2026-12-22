---
type: Error
title: File not found: SKILL.md
description: Attempted to read Hermes skill file at /Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md
resource: agentmemory://observation/obs_mtsvz2gg_ff217fe9ee6b
tags: ["file read error", "Hermes skill integration", "SKILL.md", "error"]
timestamp: 2026-09-08T16:30:55.019176+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 2
confidence: 1
---
# Summary

The agent attempted to read the SKILL.md file for the agentmemory-hermes-integration skill, but the file does not exist at the specified path. The read operation returned an empty result with zero lines and zero bytes, indicating the skill directory or file may be missing or not yet created.

## Facts
- Tool: read_file
- Path: /Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md
- Error: File not found
- Content: empty, total_lines: 0, file_size: 0

## Concepts
- file read error
- Hermes skill integration
- SKILL.md

## Files
- `/Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md`

_Importance: 2 · Confidence: 1_
