---
type: Error
title: Skill creation failed: description too long
description: Attempted to create 'product-research' skill
resource: agentmemory://observation/obs_mtadv028_c05080bb6b48
tags: ["skill management", "system prompt constraints", "routing signal", "skill schema", "error"]
timestamp: 2026-08-26T17:44:01.037948+00:00
source: agentmemory
session_id: 20260826_102819_215d61
importance: 5
confidence: 1
---
# Summary

The attempt to create the 'product-research' skill failed because the description was too long. To ensure the routing signal is not lost through truncation, the description must be shortened to under 60 characters, with detailed information moved into the skill body.

## Facts
- Skill name: product-research
- Category: productivity
- Error: Description (99 chars) exceeds the 60-character system-prompt budget
- Requirement: Descriptions must be one sentence, trigger first, and end with a period
- System behavior: Descriptions longer than 57 chars are truncated with '...'

## Concepts
- skill management
- system prompt constraints
- routing signal
- skill schema

_Importance: 5 · Confidence: 1_
