---
type: Error
title: Skill creation failed due to description length
description: Attempted to create 'macos-tcc-permissions' skill
resource: agentmemory://observation/obs_mufzn4c5_ed0b01fa8c48
tags: ["skill management", "macOS TCC permissions", "sshd full disk access", "metadata constraints", "error"]
timestamp: 2026-09-24T20:32:18.099476+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 5
confidence: 1
---
# Summary

The agent attempted to create a new skill for managing macOS TCC permissions along with reference documentation. The operation failed because the skill description violated the system-prompt constraints for skill indexing.

## Facts
- The 'macos-tcc-permissions' skill creation failed because the description (87 chars) exceeded the 60-character limit.
- Long descriptions are truncated to 57 characters plus '...', which degrades routing performance.
- The batch operation was aborted and rolled back.

## Concepts
- skill management
- macOS TCC permissions
- sshd full disk access
- metadata constraints

## Files
- `references/tcc-protected-paths.md`
- `references/grant-sshd.md`

_Importance: 5 · Confidence: 1_
