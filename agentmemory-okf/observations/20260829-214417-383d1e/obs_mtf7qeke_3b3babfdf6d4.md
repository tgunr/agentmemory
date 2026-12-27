---
type: CommandRun
title: Inspect Hermes quick_commands config for ai and default profiles
description: Verified /optimize command consistency and tq08/tq14 key presence across profiles
resource: agentmemory://observation/obs_mtf7qeke_3b3babfdf6d4
tags: ["YAML configuration inspection", "quick_commands autocomplete", "profile configuration comparison", "commandrun"]
timestamp: 2026-08-30T02:51:19.738049+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 3
confidence: 1
---
# Summary

A Python script inspected ~/.hermes config.yaml quick_commands for ai and default profiles to verify autocomplete compatibility around tq08/tq14. Both profiles define identical /optimize exec commands, and no keys are exclusive to ai, confirming the referenced keys exist across profiles.

## Facts
- ai profile quick_commands keys: route, classify, optimize, session-transfer, session-merge, session-move, project-list, project-stats, project-detect, action, am, llamacpp-swap, tq08, tq14, tq27, tq-stop
- default profile quick_commands keys: all ai keys plus reset, suspend-mini, resume-mini, topmem
- /optimize command identical in both profiles: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1", type: exec
- No ai-only keys exist; tq08 and tq14 are present in both ai and default profiles

## Concepts
- YAML configuration inspection
- quick_commands autocomplete
- profile configuration comparison

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/default/config.yaml`

_Importance: 3 · Confidence: 1_
