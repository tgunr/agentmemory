---
type: Error
title: Skill creation failed: description too long
description: Attempted to create 'macos-tcc-permissions' skill
resource: agentmemory://observation/obs_mufzmge3_1622ada090f8
tags: ["skill management", "macOS TCC permissions", "sshd Full Disk Access", "system prompt constraints", "error"]
timestamp: 2026-09-24T20:31:47.064826+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 5
confidence: 1
---
# Summary

An attempt was made to create a new skill for managing macOS TCC permissions along with supporting reference files. The operation failed due to a validation error regarding the skill description length, preventing the creation of the skill and its associated documentation.

## Facts
- The skill creation operation failed because the description exceeded the 60-character system-prompt budget.
- The error message specifies that long descriptions are truncated to 57 characters, which destroys routing signals.
- The batch operation was aborted and all changes were rolled back.

## Concepts
- skill management
- macOS TCC permissions
- sshd Full Disk Access
- system prompt constraints

## Files
- `references/tcc-protected-paths.md`
- `references/grant-sshd.md`

_Importance: 5 · Confidence: 1_
