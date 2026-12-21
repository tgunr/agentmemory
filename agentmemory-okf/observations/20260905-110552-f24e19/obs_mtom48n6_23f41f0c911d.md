---
type: CommandRun
title: skill_manage batch rejected: write_file after patch on same file
description: Tool: skill_manage, skill: samba-mount-access, file: SKILL.md
resource: agentmemory://observation/obs_mtom48n6_23f41f0c911d
tags: ["skill_manage", "batch operations", "destructive file write", "patch chain", "commandrun"]
timestamp: 2026-09-05T16:43:55.452016+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

The skill_manage tool rejected a batch of operations for skill 'samba-mount-access' because a write_file operation followed a patch on SKILL.md in the same batch. The system prevents destructive writes from silently discarding prior patch work, requiring destructive ops to come first or changes to be folded together. Patch chains remain permitted.

## Facts
- Batch contained 3 operations: patch on SKILL.md, then two write_file operations for skill 'samba-mount-access'
- Error on operations[1]: write_file would silently discard earlier patch work on SKILL.md
- Rule enforced: one destructive op (write_file/remove_file/full rewrite) per file per batch
- Destructive op must come first, or changes must be folded into a single op
- Patch chains on the same file are allowed

## Concepts
- skill_manage
- batch operations
- destructive file write
- patch chain

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
