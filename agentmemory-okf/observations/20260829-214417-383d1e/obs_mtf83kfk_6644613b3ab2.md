---
type: CommandRun
title: Hermes skill command registration check
description: Verified which slash commands are registered skill commands in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mtf83kfk_6644613b3ab2
tags: ["skill commands", "slash command registration", "autocomplete visibility", "Hermes agent", "commandrun"]
timestamp: 2026-08-30T03:01:33.868640+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 5
confidence: 1
---
# Summary

A Python snippet imported get_skill_commands from the Hermes agent and checked whether /classify, /route, and /optimize are registered skill commands. The results show /classify and /optimize are registered and visible in autocomplete, while /route is not. The kanban skill was excluded due to a slash-command collision with a core Hermes command. This matters for understanding which commands users can discover via autocomplete versus invoking through /skill.

## Facts
- Command ran in ~/.hermes using python3 with hermes-agent on sys.path
- /classify is a registered skill command (visible in autocomplete)
- /route is NOT registered (hidden from autocomplete)
- /optimize is a registered skill command (visible in autocomplete)
- Total skill commands registered: 173
- Skill 'kanban' was skipped because '/kanban' collides with a core Hermes command; use '/skill kanban' instead
- Exit code 0, no errors

## Concepts
- skill commands
- slash command registration
- autocomplete visibility
- Hermes agent

## Files
- `~/.hermes/hermes-agent/agent/skill_commands.py`

_Importance: 5 · Confidence: 1_
