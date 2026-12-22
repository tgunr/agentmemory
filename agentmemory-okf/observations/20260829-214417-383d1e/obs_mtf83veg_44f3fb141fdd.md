---
type: discovery
title: /classify and /optimize registered with source None
description: Investigating slash command registration in hermes agent
resource: agentmemory://observation/obs_mtf83veg_44f3fb141fdd
tags: ["slash command registration", "skill_commands registry", "SKILL.md skill declaration", "discovery"]
timestamp: 2026-08-30T03:01:48.084397+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the hermes-agent skill command registry to find where /classify and /optimize are registered. Both commands exist but report source None, and no SKILL.md file was found in the classify skill directory or any grep match for slash command registration, suggesting these commands may be registered programmatically rather than through SKILL.md declarations.

## Facts
- /classify and /optimize are registered as slash commands via get_skill_commands()
- Both commands report source: None, meaning no SKILL.md file backs them
- Command names are classify and optimize respectively
- No SKILL.md exists at hermes-agent/skills/autonomous-ai-agents/classify/
- No grep matches for slash_command, /optimize, or /classify in any SKILL.md

## Concepts
- slash command registration
- skill_commands registry
- SKILL.md skill declaration

## Files
- `hermes-agent/agent/skill_commands.py`
- `hermes-agent/skills/autonomous-ai-agents/classify/SKILL.md`

_Importance: 5 · Confidence: 1_
