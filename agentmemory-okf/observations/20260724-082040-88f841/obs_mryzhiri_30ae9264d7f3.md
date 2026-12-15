---
type: Error
title: Skill update failed: read before write required
description: Attempted to patch SKILL.md without prior view
resource: agentmemory://observation/obs_mryzhiri_30ae9264d7f3
tags: ["skill management", "read-before-write pattern", "workspace context", "error"]
timestamp: 2026-07-24T13:36:27.193780+00:00
source: agentmemory
session_id: 20260724_082040_88f841
importance: 3
confidence: 1
---
# Summary

An attempt was made to update the 'hermes-workspace-context' skill in SKILL.md by patching a string. The operation failed because the skill content must be explicitly viewed in the current turn to ensure consistency before modification.

## Facts
- Action: patch skill 'hermes-workspace-context'
- Target file: SKILL.md
- Error: Refusing background curator patch because content was not loaded in this turn
- Required action: Call skill_view(name) before attempting a write

## Concepts
- skill management
- read-before-write pattern
- workspace context

## Files
- `SKILL.md`

_Importance: 3 · Confidence: 1_
