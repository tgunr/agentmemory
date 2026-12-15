---
type: Error
title: Skill creation failed: description too long
description: skill_manage action 'create' rejected
resource: agentmemory://observation/obs_mtbdxhs6_45542d8f158b
tags: ["skill management", "system prompt constraints", "routing signal", "error"]
timestamp: 2026-08-27T10:33:43.492107+00:00
source: agentmemory
session_id: 20260826_073709_cfde20
importance: 5
confidence: 1
---
# Summary

An attempt to create a new macOS Python process examination skill failed because the description exceeded the strict 60-character limit required for the skill index. The error highlights a need to move detailed procedural information into the skill body and keep the description concise for routing purposes.

## Facts
- The description provided was 241 characters.
- System constraint: skill descriptions must be <60 characters.
- Longer descriptions are truncated to 57 characters plus '...', losing semantic value for routing.
- Technical requirement: description must be one sentence, lead with the trigger, and end with a period.

## Concepts
- skill management
- system prompt constraints
- routing signal

_Importance: 5 · Confidence: 1_
