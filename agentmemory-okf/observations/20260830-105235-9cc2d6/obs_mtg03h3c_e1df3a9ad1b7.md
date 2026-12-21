---
type: FileRead
title: Read classify SKILL.md content optimization notes
description: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/SKILL.md, lines 112-125
resource: agentmemory://observation/obs_mtg03h3c_e1df3a9ad1b7
tags: ["YAML config editing pitfalls", "targeted text editing vs safe_dump", "hermes config set", "classify scripts optimization", "fileread"]
timestamp: 2026-08-30T16:05:18.786512+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

Read lines 112-125 of the classify SKILL.md documenting model switch behavior and config-edit best practices. Key warning: avoid full YAML re-dumps as they destroy comments and key order; use targeted text edits or hermes config set instead. The optimize script is shared across skills at classify/scripts/optimize.py.

## Facts
- File path: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/SKILL.md
- File size: 5934 bytes, total lines: 124, offset: 112, limit: 25
- optimize skill's SKILL.md is the canonical reference; script lives in classify/scripts/optimize.py shared between both skills
- Config-edit pitfall: never rewrite config.yaml with yaml.safe_dump — strips comments and reorders keys producing catastrophic diff
- apply_classify.py flips specific enabled: lines via targeted text editing; use hermes config set for scalar keys

## Concepts
- YAML config editing pitfalls
- targeted text editing vs safe_dump
- hermes config set
- classify scripts optimization

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/SKILL.md`

_Importance: 4 · Confidence: 1_
