---
type: CommandRun
title: Verify skill command registration
description: Checking availability of core skill commands via python script
resource: agentmemory://observation/obs_mt31zqoz_c125af58bd82
tags: ["command collision", "auto-registration", "skill commands", "Hermes core commands", "commandrun"]
timestamp: 2026-08-21T14:37:23.552626+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A diagnostic command was run to verify if specific skill commands are registered. The results show that the expected commands are missing and a naming collision with the 'kanban' skill is preventing automatic registration.

## Facts
- The commands 'route', 'optimize', and 'classify' are currently not present in the skill commands registry.
- The 'kanban' skill causes a collision with a core Hermes command '/kanban'.
- Due to the collision, the 'kanban' skill auto-registration is skipped.

## Concepts
- command collision
- auto-registration
- skill commands
- Hermes core commands

_Importance: 5 · Confidence: 1_
