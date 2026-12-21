---
type: file_edit
title: Patched hermes-multi-machine-sync skill documentation
description: skill_manage patch operation replaced mount-sync guidance text
resource: agentmemory://observation/obs_mu75dnd7_2beda29608c7
tags: ["skill patch", "macOS mount synchronization", "launchd authorization dialog", "samba-mount", "hermes CLI", "file_edit"]
timestamp: 2026-09-18T16:02:58.312484+00:00
source: agentmemory
session_id: 20260918_095309_b0b531
importance: 4
confidence: 1
---
# Summary

A patch was applied to the hermes-multi-machine-sync skill, replacing a brief Samba mount reference with expanded macOS mount-sync troubleshooting guidance. The update covers keychain-fed mount authorization dialogs, proper mount verification via mount | grep smbfs, the ls /Volumes/ empty-directory caveat, and avoiding bash -lc over SSH for hermes invocation. This matters because it clarifies replication steps and prevents false negatives when checking skill visibility or mount state.

## Facts
- Skill name: hermes-multi-machine-sync
- Action: patch (old_string replaced by new_string)
- Operation applied successfully; operations_applied: 1
- New content adds launchd authorization dialog guidance, samba-mount-access references/auto-mount.md, mount | grep smbfs verification, ls /Volumes/ caveat, and SSH bash -lc warning
- file_path was null in the result

## Concepts
- skill patch
- macOS mount synchronization
- launchd authorization dialog
- samba-mount
- hermes CLI

## Files
- `hermes-multi-machine-sync`

_Importance: 4 · Confidence: 1_
