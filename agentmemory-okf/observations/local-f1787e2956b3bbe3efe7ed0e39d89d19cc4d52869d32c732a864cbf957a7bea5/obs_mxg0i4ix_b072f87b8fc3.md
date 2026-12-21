---
type: file_edit
title: Patched time-machine.md with SMB sparsebundle troubleshooting
description: post_tool_call hook for patch operation on references/time-machine.md
resource: agentmemory://observation/obs_mxg0i4ix_b072f87b8fc3
tags: ["Time Machine SMB sparsebundle", "Samba VFS recycle bin", "tmutil exclusions", "backupd log filtering", "network backup destination troubleshooting", "file_edit"]
timestamp: 2026-12-09T10:55:31.689457+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

A patch operation successfully updated references/time-machine.md with extensive troubleshooting guidance for Time Machine over SMB. The edit replaced the Network vs Local Destinations section with detailed instructions on checking server-side sparsebundle space, handling Samba share caps and recycle bins, excluding bloat folders via tmutil, and filtering backupd logs to decision-relevant lines.

## Facts
- Tool call ID: call_a6fde29ef6bc2c6b0edbc62c, task ID: 860e9088-13ba-43ff-9ea1-1544f8961a98
- Patch action applied to references/time-machine.md, section name: macos-integrations
- Operation completed successfully in 500ms with no error
- New content covers SMB sparsebundle destinations, Samba share caps, recycle bin trap, tmutil exclusions, and backupd log filtering
- Key guidance: check server-side pool space, not mounted image free space; disable Samba recycle for TM shares; use tmutil listbackups for network destinations

## Concepts
- Time Machine SMB sparsebundle
- Samba VFS recycle bin
- tmutil exclusions
- backupd log filtering
- network backup destination troubleshooting

## Files
- `references/time-machine.md`

_Importance: 5 · Confidence: 1_
