---
type: file_write
title: Created apply-show skill definition (SKILL.md)
description: Hermes agent skill for previewing last /optimize suggestion
resource: agentmemory://observation/obs_mtlmkbgg_1009a7e625f5
tags: ["Hermes agent skill definition", "read-only preview command", "/apply-show", "file_write"]
timestamp: 2026-09-03T14:33:07.058060+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A new Hermes skill file was created defining the /apply-show command. It provides a safe, read-only preview of the last /optimize suggestion by running optimize.py --last, letting users confirm changes before applying. The write was verified and required creating new directories.

## Facts
- Wrote SKILL.md to /Users/davec/.hermes/skills/autonomous-ai-agents/apply-show/SKILL.md
- 569 bytes written; parent directories created; file verified
- Skill name: apply-show; version: 1.0.0; author: Hermes Agent; license: MIT
- Skill runs optimize.py --last to preview the saved /optimize suggestion without writing config.yaml or changing state
- Lint status: skipped (no linter for .md files)

## Concepts
- Hermes agent skill definition
- read-only preview command
- /apply-show

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/apply-show/SKILL.md`

_Importance: 5 · Confidence: 1_
