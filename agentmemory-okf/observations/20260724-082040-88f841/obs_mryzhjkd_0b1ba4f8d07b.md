---
type: Error
title: Skill patch failed: missing file content
description: Attempted to update hermes-workspace-context in SKILL.md
resource: agentmemory://observation/obs_mryzhjkd_0b1ba4f8d07b
tags: ["skill management", "read-before-write", "symlink mismatch", "cwd persistence", "error"]
timestamp: 2026-07-24T13:36:28.232635+00:00
source: agentmemory
session_id: 20260724_082040_88f841
importance: 4
confidence: 1
---
# Summary

An attempt was made to update the documentation for the 'hermes-workspace-context' skill. The operation failed because the agent did not first read the existing content of `SKILL.md`, violating the safety requirement for patch operations.

## Facts
- The tool `skill_manage` rejected the `patch` action for 'hermes-workspace-context'.
- Error: The current content of `SKILL.md` must be loaded via `skill_view` before performing a patch.
- The intended update contained technical troubleshooting for symlink mismatches and sidebar session `cwd` persistence issues.

## Concepts
- skill management
- read-before-write
- symlink mismatch
- cwd persistence

## Files
- `SKILL.md`

_Importance: 4 · Confidence: 1_
