---
type: discovery
title: No classify skill SKILL.md registered in hermes-agent
description: Searched hermes-agent/skills for a classify SKILL.md with slash_command
resource: agentmemory://observation/obs_mtf87qlz_33f690af8027
tags: ["skill registration", "slash command discovery", "SKILL.md manifest", "discovery"]
timestamp: 2026-08-30T03:04:48.500294+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 4
confidence: 1
---
# Summary

The search confirmed that while the word "classify" appears in a few unrelated skill files, there is no dedicated classify SKILL.md under hermes-agent/skills, so /classify is not registered as a skill command from source. This narrows the investigation to other registration mechanisms (e.g., built-in commands or config).

## Facts
- grep for "classify" in hermes-agent/skills/ matched 4 files: issue-taxonomy.md, hardware_check.py, merge-reconciler/SKILL.md, bulk-operations.md
- None of the matches are a dedicated classify skill SKILL.md
- find for SKILL.md paths containing "classify" returned no results
- Therefore /classify is not registered as a skill command via SKILL.md slash_command declaration

## Concepts
- skill registration
- slash command discovery
- SKILL.md manifest

## Files
- `hermes-agent/skills/software-development/dogfood/references/issue-taxonomy.md`
- `hermes-agent/skills/creative/comfyui/scripts/hardware_check.py`
- `hermes-agent/skills/autonomous-ai-agents/merge-reconciler/SKILL.md`
- `hermes-agent/skills/productivity/box/references/bulk-operations.md`

_Importance: 4 · Confidence: 1_
