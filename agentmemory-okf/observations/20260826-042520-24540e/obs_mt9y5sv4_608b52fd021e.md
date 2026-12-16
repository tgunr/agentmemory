---
type: Error
title: Skill patch failed: read before write required
description: Attempted to update codebase-workspace skill via patch
resource: agentmemory://observation/obs_mt9y5sv4_608b52fd021e
tags: ["skill management", "patch safety", "read-before-write pattern", "error"]
timestamp: 2026-08-26T10:24:31.070537+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 4
confidence: 1
---
# Summary

An attempt was made to update the metadata and author information for the 'codebase-workspace' skill using a patch. The operation was rejected because the system requires the current file content to be explicitly loaded into the context during the current turn to prevent incorrect patches.

## Facts
- The skill_manage patch operation for 'codebase-workspace' failed.
- Error message: the current SKILL.md content must be loaded before a patch can be applied.
- Required action: call skill_view(name) to retrieve current content before retrying the write.

## Concepts
- skill management
- patch safety
- read-before-write pattern

## Files
- `codebase-workspace`

_Importance: 4 · Confidence: 1_
