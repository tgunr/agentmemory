---
type: Error
title: Skill patch failed: skill not found in active profile
description: skill_manage patch on autonomous-ai-agents/local-model-providers
resource: agentmemory://observation/obs_mt92qekf_f5d691f8cf05
tags: ["skill management", "profile-scoped skills", "Hermes skills", "skill_manage", "error"]
timestamp: 2026-08-25T19:44:44.604882+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 3
confidence: 1
---
# Summary

A skill_manage patch to update the local-model-providers SKILL.md failed because the skill is not installed in the active 'default' profile. The proposed documentation would have covered port selection, coordination across 6+ files when changing provider ports, and workarounds for the write-protected Hermes config. No file changes were made.

## Facts
- Patch action targeted skill 'autonomous-ai-agents/local-model-providers' at /Users/davec/.hermes/skills/autonomous-ai-agents/local-model-providers/SKILL.md
- Error: skill not found in active profile 'default'; suggested using skills_list() to see available skills
- Patch intended to add port selection heuristic, 6+ location port-change pitfall, and ~/.hermes/config.yaml write-protection workarounds
- Existing /health completions-stall pitfall was to be retained in the patch

## Concepts
- skill management
- profile-scoped skills
- Hermes skills
- skill_manage

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/local-model-providers/SKILL.md`

_Importance: 3 · Confidence: 1_
