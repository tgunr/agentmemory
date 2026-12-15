---
type: Error
title: Skill creation failed: description too long
description: Attempting to create 'apple-music-api' skill
resource: agentmemory://observation/obs_mtr34okf_97d8695dd666
tags: ["skill management", "metadata constraints", "Apple Music API", "error"]
timestamp: 2026-09-07T10:15:41.915731+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

An attempt was made to register a comprehensive skill for the Apple Music API. The operation failed because the metadata description was too long for the system's routing mechanism.

## Facts
- The 'skill_manage' tool rejected the creation of the 'apple-music-api' skill.
- The provided description (123 chars) exceeded the 60-character system-prompt budget.
- Skill descriptions must be one sentence, trigger-first, and end with a period to prevent truncation.

## Concepts
- skill management
- metadata constraints
- Apple Music API

_Importance: 5 · Confidence: 1_
