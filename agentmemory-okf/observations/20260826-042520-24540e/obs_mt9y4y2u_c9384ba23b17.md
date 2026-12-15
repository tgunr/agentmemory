---
type: Error
title: Skill creation failed: description too long
description: Attempted to register 'codebase-workspace' skill
resource: agentmemory://observation/obs_mt9y4y2u_c9384ba23b17
tags: ["skill registry", "description truncation", "routing signal", "error"]
timestamp: 2026-08-26T10:23:51.172559+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 5
confidence: 1
---
# Summary

An attempt to create a new skill for managing codebase workspaces failed because the provided description was too long. The skill registry enforces a 60-character limit for descriptions to ensure reliable routing by the AI agent.

## Facts
- Skill name: codebase-workspace
- Skill category: productivity
- The description (94 chars) exceeded the 60-character system limit.
- System behavior: descriptions > 60 chars are truncated to 57 chars + '...', breaking routing signal.

## Concepts
- skill registry
- description truncation
- routing signal

_Importance: 5 · Confidence: 1_
