---
type: Error
title: Skill creation failed due to description length
description: Attempted to create 'faa-tfr-lookup' skill
resource: agentmemory://observation/obs_mta06vnu_6165861cfc55
tags: ["skill management", "token budget constraints", "routing signal optimization", "error"]
timestamp: 2026-08-26T11:21:20.584513+00:00
source: agentmemory
session_id: 20260826_060429_038cf5
importance: 5
confidence: 1
---
# Summary

The user attempted to register a new aviation-themed skill for FAA TFR lookups. The operation failed because the description exceeded the strict character limit required for effective routing.

## Facts
- The 'skill_manage' action failed because the provided description was 146 characters.
- System constraints require descriptions to be within a 60-character budget.
- Long descriptions are truncated to 57 characters plus an ellipsis, which destroys the routing signal for the AI agent.

## Concepts
- skill management
- token budget constraints
- routing signal optimization

_Importance: 5 · Confidence: 1_
