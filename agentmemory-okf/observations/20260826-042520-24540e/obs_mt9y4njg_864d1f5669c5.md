---
type: Error
title: Skill creation failed: Description too long
description: Attempted to create 'codebase-workspace' skill via skill_manage
resource: agentmemory://observation/obs_mt9y4njg_864d1f5669c5
tags: ["skill management", "metadata constraints", "workspace scaffolding", "error"]
timestamp: 2026-08-26T10:23:37.514482+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 5
confidence: 1
---
# Summary

An attempt to create a new 'codebase-workspace' skill failed because the description field exceeded the 60-character budget. The skill content itself contains detailed logic for workspace scaffolding, but the metadata must be condensed for the indexer.

## Facts
- The 'codebase-workspace' skill description was 584 characters.
- System constraints require skill descriptions to be <60 characters to prevent truncation in the skill index.
- The index truncates at 57 characters followed by '...', which destroys routing signals.

## Concepts
- skill management
- metadata constraints
- workspace scaffolding

_Importance: 5 · Confidence: 1_
