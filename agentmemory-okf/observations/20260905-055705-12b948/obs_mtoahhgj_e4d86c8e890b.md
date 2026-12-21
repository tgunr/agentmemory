---
type: Error
title: Skill creation failed: description exceeds 60-char budget
description: skill_manage create on 'hermes-preview-widgets' rejected and rolled back
resource: agentmemory://observation/obs_mtoahhgj_e4d86c8e890b
tags: ["skill management", "skill creation validation", "system prompt budget", "skill description length constraint", "error"]
timestamp: 2026-09-05T11:18:18.016364+00:00
source: agentmemory
session_id: 20260905_055705_12b948
importance: 5
confidence: 1
---
# Summary

An attempt to register the hermes-preview-widgets skill via skill_manage failed because its 66-character description exceeded the 60-character system-prompt budget. The error mandates descriptions be a single sentence beginning with the trigger and ending with a period, with detail moved into the skill body. The entire batch was rolled back, so no skill changes persisted.

## Facts
- Skill name: hermes-preview-widgets, category: creative, action: create
- Description was 66 characters; system-prompt budget is 60 characters
- Requirement: description must be one sentence, trigger phrase first, end with a period
- Index truncates over-length descriptions to 57 chars + "...", destroying routing signal
- Batch aborted; all touched skills rolled back; completed_before_failure: 0

## Concepts
- skill management
- skill creation validation
- system prompt budget
- skill description length constraint

_Importance: 5 · Confidence: 1_
