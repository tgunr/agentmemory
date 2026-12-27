---
type: Error
title: skill_manage patch failed: old_string must match file exactly
description: Attempted patch on sanoid-syncoid-operations skill document
resource: agentmemory://observation/obs_mve10jl4_e76c436d74ee
tags: ["skill_manage patch", "exact string matching", "sanoid-syncoid-operations", "ZFS replication", "systemd service states", "error"]
timestamp: 2026-10-18T16:14:53.988586+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

A patch operation targeting the sanoid-syncoid-operations skill failed because the provided old_string did not exactly match the file contents. The system requires reading the target file first and copying the snippet verbatim before retrying the patch, and explicitly prohibits using write_file as a fallback to prevent destroying unrelated content.

## Facts
- skill_manage patch operation on 'sanoid-syncoid-operations' returned success: false
- Error requires old_string to be EXACT text currently in the file before patching
- Must read target file (SKILL.md or file_path) first and copy snippet verbatim
- Falling back to write_file is forbidden as it rewrites entire file and destroys unrelated content
- Patch content concerned syncoid-runner.service activating state and syncoid.timer dead replication stall

## Concepts
- skill_manage patch
- exact string matching
- sanoid-syncoid-operations
- ZFS replication
- systemd service states

## Files
- `sanoid-syncoid-operations`

_Importance: 5 · Confidence: 1_
