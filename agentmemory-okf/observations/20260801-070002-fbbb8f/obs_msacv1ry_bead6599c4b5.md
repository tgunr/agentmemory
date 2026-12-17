---
type: Error
title: Skill creation failed: Description too long
description: Attempting to register hermes-sidebar-project-scoping skill
resource: agentmemory://observation/obs_msacv1ry_bead6599c4b5
tags: ["skill management", "metadata constraints", "routing signal", "error"]
timestamp: 2026-08-01T12:36:21.269344+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 3
confidence: 1
---
# Summary

An attempt was made to create a new skill for debugging sidebar project scope mismatches. The operation failed because the description was too long for the system's indexing requirements.

## Facts
- The `skill_manage` action to create a new skill failed.
- The error reason is that the description (116 chars) exceeds the 60-character system-prompt budget.
- Longer descriptions are truncated to 57 chars + '...', which destroys the routing signal for the AI agent.

## Concepts
- skill management
- metadata constraints
- routing signal

_Importance: 3 · Confidence: 1_
