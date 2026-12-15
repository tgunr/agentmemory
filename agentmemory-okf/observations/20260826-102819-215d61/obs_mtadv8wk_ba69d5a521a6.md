---
type: Error
title: Skill creation failed due to description length
description: Attempting to register 'product-research' skill
resource: agentmemory://observation/obs_mtadv8wk_ba69d5a521a6
tags: ["skill management", "routing signal", "string truncation", "system prompt constraints", "error"]
timestamp: 2026-08-26T17:44:12.497138+00:00
source: agentmemory
session_id: 20260826_102819_215d61
importance: 5
confidence: 1
---
# Summary

The attempt to create the 'product-research' skill failed because the provided description exceeded the 60-character limit. The system requires concise, one-sentence descriptions to ensure effective routing without truncation.

## Facts
- Skill name: product-research
- Current description length: 71 characters
- System constraint: Descriptions must be <= 60 characters
- Consequence: Descriptions longer than 57 chars are truncated, losing routing utility

## Concepts
- skill management
- routing signal
- string truncation
- system prompt constraints

_Importance: 5 · Confidence: 1_
