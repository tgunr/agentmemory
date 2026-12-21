---
type: file_edit
title: Update mirror script path in samba-mount-access SKILL.md
description: /Users/davec/.hermes/skills/macos/samba-mount-access/SKILL.md
resource: agentmemory://observation/obs_mt5kusr0_0b2d99475d83
tags: ["shell script path update", "macOS GUI session execution", "guish.sh", "keychain SSH keys", "samba mount access", "file_edit"]
timestamp: 2026-08-23T09:00:57.993922+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 4
confidence: 1
---
# Summary

A path reference in the samba-mount-access skill documentation was updated to point to a relocated mirror script. The script executes through guish.sh so it runs in a GUI session where unlocked SSH keys from the keychain are available, which is required for git push operations.

## Facts
- Replaced path /Volumes/AI/Servers/agentmemory-kilo-hooks/okf_mirror.sh with /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Script is invoked via /Users/davec/.hermes/scripts/guish.sh to run in a GUI session
- Change applied at line 119 area of SKILL.md; patch succeeded, lint skipped for .md
- GUI session provides keychain-unlocked SSH keys for git-push-bearing scripts

## Concepts
- shell script path update
- macOS GUI session execution
- guish.sh
- keychain SSH keys
- samba mount access

## Files
- `/Users/davec/.hermes/skills/macos/samba-mount-access/SKILL.md`

_Importance: 4 · Confidence: 1_
