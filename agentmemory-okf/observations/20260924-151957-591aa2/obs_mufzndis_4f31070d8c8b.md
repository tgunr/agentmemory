---
type: Error
title: Skill creation failed due to description length
description: skill_manage tool operation aborted
resource: agentmemory://observation/obs_mufzndis_4f31070d8c8b
tags: ["skill management", "system prompt constraints", "macOS TCC permissions", "sshd permissions", "error"]
timestamp: 2026-09-24T20:32:30.001957+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 5
confidence: 1
---
# Summary

An attempt to add macOS TCC permission troubleshooting skills failed because the skill description was too long. The system requires descriptions to be under 60 characters to prevent truncation issues during routing.

## Facts
- The attempt to create a new skill 'macos-tcc-permissions' failed.
- The error was caused by the description (76 chars) exceeding the 60-character budget.
- Long descriptions cause truncation that destroys routing signals.
- The entire batch of operations (including file writes) was rolled back.

## Concepts
- skill management
- system prompt constraints
- macOS TCC permissions
- sshd permissions

## Files
- `references/tcc-protected-paths.md`

_Importance: 5 · Confidence: 1_
