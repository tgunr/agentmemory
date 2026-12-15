---
type: Error
title: Skill patch failed: missing content in review turn
description: Attempted to update hermes-session-recovery skill documentation
resource: agentmemory://observation/obs_mryzhkfn_64bba7f57c91
tags: ["skill management", "session recovery", "workspace context", "cwd mismatch", "error"]
timestamp: 2026-07-24T13:36:29.268708+00:00
source: agentmemory
session_id: 20260724_082040_88f841
importance: 3
confidence: 1
---
# Summary

An attempt was made to update the documentation for the 'hermes-session-recovery' skill to include details about session grouping and workspace context. The operation failed because the tool requires the existing file content to be explicitly loaded into the current context before allowing a patch.

## Facts
- The tool skill_manage reported a failure for action 'patch' on 'hermes-session-recovery'
- The error indicates that the current SKILL.md content must be loaded via skill_view before a patch can be applied
- The intended update adds troubleshooting steps regarding project sidebar empty states and cwd/scope mismatches

## Concepts
- skill management
- session recovery
- workspace context
- cwd mismatch

## Files
- `SKILL.md`

_Importance: 3 · Confidence: 1_
