---
type: Error
title: Skill creation failed: Description too long
description: skill_manage tool error
resource: agentmemory://observation/obs_mtdavl5i_5c919a26dec5
tags: ["skill management", "string truncation", "routing signal", "error"]
timestamp: 2026-08-28T18:43:48.051279+00:00
source: agentmemory
session_id: 20260828_133859_fce7d4
importance: 4
confidence: 1
---
# Summary

The attempt to create a new DIY skill for epoxy repair failed because the description was too long. The system requires descriptions to be under 60 characters to ensure the skill index maintains a valid routing signal.

## Facts
- Attempted to create skill 'epoxy-dust-rescue'
- Description length (89 chars) exceeded the 60-character system budget
- System truncates descriptions to 57 chars + '...', which destroys routing signal

## Concepts
- skill management
- string truncation
- routing signal

_Importance: 4 · Confidence: 1_
