---
type: Error
title: Read failed: agentmemory SKILL.md not found
description: Attempted to read skill definition file at expected path; file does not exist
resource: agentmemory://observation/obs_msaj4n5s_815c9679dbb7
tags: ["agentmemory skill", "missing skill file", "skill path layout", "hermes profile", "error"]
timestamp: 2026-08-01T15:31:46.621028+00:00
source: agentmemory
session_id: 20260801_075936_c47c4c
importance: 3
confidence: 1
---
# Summary

A read_file call targeted the agentmemory skill definition at /root/.hermes/profiles/cc/skills/agentmemory/SKILL.md, but the file does not exist at that location. This indicates either the skill is not installed under the cc profile, the path differs, or the skill directory structure uses a different filename convention.

## Facts
- Path attempted: /root/.hermes/profiles/cc/skills/agentmemory/SKILL.md
- Error: "File not found: /root/.hermes/profiles/cc/skills/agentmemory/SKILL.md"
- Returned content empty, total_lines 0, file_size 0, truncated false, is_binary false, is_image false

## Concepts
- agentmemory skill
- missing skill file
- skill path layout
- hermes profile

## Files
- `/root/.hermes/profiles/cc/skills/agentmemory/SKILL.md`

_Importance: 3 · Confidence: 1_
