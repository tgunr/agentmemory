---
type: Error
title: Skill patch failed: skill_manage
description: Failed to update 'secret-hygiene' skill due to missing context
resource: agentmemory://observation/obs_mxnigstk_3ae76ef00d66
tags: ["skill management", "atomic patches", "read-before-write", "error"]
timestamp: 2026-12-14T16:52:46.184980+00:00
source: agentmemory
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
importance: 5
confidence: 1
---
# Summary

The attempt to update the 'secret-hygiene' skill via skill_manage was aborted. The curator mechanism refuses background patches if the existing content hasn't been explicitly read in the current turn to prevent race conditions or data loss.

## Facts
- Attempted to patch the 'secret-hygiene' skill with updated metadata and documentation.
- The operation failed because the current SKILL.md content was not loaded in the current turn.
- The system requires a call to skill_view(name) before performing a patch to ensure state consistency.

## Concepts
- skill management
- atomic patches
- read-before-write

## Files
- `secret-hygiene/SKILL.md`

_Importance: 5 · Confidence: 1_
