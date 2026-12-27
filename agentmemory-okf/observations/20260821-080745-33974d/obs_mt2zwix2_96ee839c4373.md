---
type: file_edit
title: Condensed /optimize docs in classify SKILL.md
description: Removed usage examples and bullet cautions; pointed to separate optimize skill SKILL.md as canonical
resource: agentmemory://observation/obs_mt2zwix2_96ee839c4373
tags: ["documentation edit", "MCP classification", "model routing", "config.yaml stateful write", "autonomous-ai-agents", "file_edit"]
timestamp: 2026-08-21T13:38:54.272032+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

A documentation patch streamlined the /optimize command section in the classify SKILL.md, removing concrete CLI examples and operational cautions while redirecting readers to the dedicated optimize skill's SKILL.md as the canonical reference. The change clarifies /optimize as a separate skill that still shares the classify/scripts/optimize.py script. This matters because removed content included warnings about stateful config.yaml writes and YAML re-dump pitfalls.

## Facts
- Edited /Users/davec/.hermes/skills/autonomous-ai-agents/classify/SKILL.md via patch replace mode
- Replaced /optimize section intro to describe it as a separate skill (autonomous-ai-agents/optimize/) running router.py and classify.py
- Removed bash usage examples, --apply/--enable/SUGGEST-only bullets, subprocess note, and yaml.safe_dump config-edit pitfall
- Noted that optimize SKILL.md is canonical and script remains at classify/scripts/optimize.py shared between skills
- Patch succeeded; lint skipped for .md files

## Concepts
- documentation edit
- MCP classification
- model routing
- config.yaml stateful write
- autonomous-ai-agents

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/SKILL.md`

_Importance: 4 · Confidence: 1_
