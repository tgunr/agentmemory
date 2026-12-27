---
type: CommandRun
title: Skill command scanner diagnostic
description: Ran scan_skill_commands from /Users/davec to check registration status
resource: agentmemory://observation/obs_mt4bd8d0_a91b2d278a7b
tags: ["skill command registration", "slash command collision", "Hermes core commands", "commandrun"]
timestamp: 2026-08-22T11:47:35.695474+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 3
confidence: 1
---
# Summary

A Python one-liner invoked agent.skill_commands.scan_skill_commands() to inspect registered skill commands. It revealed a slash-command collision for kanban with a core Hermes command (auto-registration skipped), and confirmed that optimize, route, classify, action, and am are not registered in the scanner at all. This is diagnostic output indicating several expected skill commands are absent from the registry.

## Facts
- Skill 'kanban' slash command '/kanban' collides with a core Hermes command; auto-registration skipped, use '/skill kanban' instead
- Skills 'optimize', 'route', 'classify', 'action', 'am' are all MISSING from the scanner registry
- Command exited with code 0 and no error

## Concepts
- skill command registration
- slash command collision
- Hermes core commands

## Files
- `/Users/davec/agent/skill_commands.py`

_Importance: 3 · Confidence: 1_
