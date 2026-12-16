---
type: Error
title: Skill creation failed due to description length
description: skill_manage tool error
resource: agentmemory://observation/obs_mtajazac_3a83d36bbf82
tags: ["skill management", "description truncation", "routing signal", "system prompt constraints", "error"]
timestamp: 2026-08-26T20:16:24.608332+00:00
source: agentmemory
session_id: 20260826_150154_1f78d2
importance: 5
confidence: 1
---
# Summary

Attempted to create a new skill for organizing Hermes sessions, but the operation failed because the description exceeded the 60-character limit. The system requires a single-sentence description that starts with a trigger and ends with a period.

## Facts
- The requested 'session-organization' skill was rejected.
- The error is caused by a description length violation: 173 characters provided, but the system budget is 60 characters.
- Descriptions longer than 60 characters are truncated by the skill index, losing routing signals.

## Concepts
- skill management
- description truncation
- routing signal
- system prompt constraints

_Importance: 5 · Confidence: 1_
