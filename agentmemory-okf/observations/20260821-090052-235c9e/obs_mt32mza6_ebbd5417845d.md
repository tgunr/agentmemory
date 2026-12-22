---
type: CommandRun
title: Checked slash command auto-registration for kanban skill
description: Ran scan_skill_commands() in ~/.hermes to list registered slash commands
resource: agentmemory://observation/obs_mt32mza6_ebbd5417845d
tags: ["skill command auto-registration", "slash command collision", "Hermes agent skills", "commandrun"]
timestamp: 2026-08-21T14:55:27.768849+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 2
confidence: 1
---
# Summary

A diagnostic check of Hermes skill command registration revealed that the kanban skill cannot auto-register its '/kanban' slash command because it conflicts with a built-in command. Users must invoke it via '/skill kanban', and there is currently no 'optimize' command registered.

## Facts
- Skill 'kanban' would generate slash command '/kanban', which collides with a core Hermes command, so auto-registration was skipped.
- Correct invocation is '/skill kanban' instead of '/kanban'.
- Command printed 'False' and empty dict {} for the 'optimize' entry, meaning no 'optimize' slash command is registered.
- Exit code 0; cwd /Users/davec/.hermes; execution used python3 importing agent.skill_commands.scan_skill_commands.

## Concepts
- skill command auto-registration
- slash command collision
- Hermes agent skills

## Files
- `/Users/davec/.hermes/agent/skill_commands.py`

_Importance: 2 · Confidence: 1_
