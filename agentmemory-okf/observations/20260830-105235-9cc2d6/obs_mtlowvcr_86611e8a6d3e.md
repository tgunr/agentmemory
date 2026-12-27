---
type: FileRead
title: Viewed optimize.py saved-suggestion handling block
description: Lines 325-345 of classify skill optimize.py
resource: agentmemory://observation/obs_mtlowvcr_86611e8a6d3e
tags: ["CLI argument handling", "saved suggestion reuse", "fileread"]
timestamp: 2026-09-03T15:38:51.961018+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

Read a slice of optimize.py showing the control flow for reusing a previously saved classification suggestion. It covers --apply-last and --apply-without-prompt paths before falling through to processing a new prompt.

## Facts
- File path: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py
- Code handles loading and applying saved suggestions from STORE
- When --apply-last is set, calls apply() with servers, route, enable, model_actionable from last suggestion
- When --apply with no prompt, re-applies saved suggestion or prints usage error if none exists
- Otherwise joins args.prompt into a single prompt string

## Concepts
- CLI argument handling
- saved suggestion reuse

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 3 · Confidence: 1_
