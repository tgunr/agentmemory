---
type: CommandRun
title: Diff of SKILL.md versions shows added Kilo aux_models reference
description: post_tool_call terminal comparing source vs Hermes skill docs
resource: agentmemory://observation/obs_muuwyp4b_1127f65b2c02
tags: ["documentation diff", "skill versioning", "Kilo aux_models mirroring", "kiló aux_models 同步", "commandrun"]
timestamp: 2026-10-05T07:13:52.040286+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

A terminal diff compared two copies of the model-selection-routing SKILL.md documentation file. The Hermes-installed version has one extra line referencing kilo-aux-models.md for mirroring Hermes aux_models into Kilo editor configuration, which is absent from the source version.

## Facts
- KEEP file: ~/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md, 298 lines
- DROP file: ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md, 299 lines
- Diff shows one added line in DROP file: `- references/kilo-aux-models.md — mirroring Hermes aux_models into Kilo (VS Code/CLI) kilo.jsonc`
- Command exit code: 0

## Concepts
- documentation diff
- skill versioning
- Kilo aux_models mirroring
- kiló aux_models 同步

## Files
- `~/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 5 · Confidence: 1_
