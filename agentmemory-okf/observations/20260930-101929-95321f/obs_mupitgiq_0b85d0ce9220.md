---
type: Error
title: Skill creation failed due to description length
description: Attempt to create 'gcode-stacked-prints' skill
resource: agentmemory://observation/obs_mupitgiq_0b85d0ce9220
tags: ["skill management", "system prompt constraints", "description truncation", "error"]
timestamp: 2026-10-01T12:39:02.110365+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

An attempt to register a new skill 'gcode-stacked-prints' failed because the description was too long. The operation was rolled back to maintain system integrity.

## Facts
- The description provided (81 chars) exceeded the 60-character limit.
- Descriptions longer than 60 characters are truncated to 57 chars plus '...', which ruins the routing signal for the agent.
- The system requires a one-sentence description that starts with a trigger and ends with a period.

## Concepts
- skill management
- system prompt constraints
- description truncation

_Importance: 3 · Confidence: 1_
