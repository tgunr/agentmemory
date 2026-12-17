---
type: CommandRun
title: Remote repository restoration via git bundle
description: Resetting FactorWork-h directory on pve.local
resource: agentmemory://observation/obs_mwal2ntb_72900fe8c746
tags: ["git bundle", "remote repository restoration", "SSH command execution", "commandrun"]
timestamp: 2026-11-10T11:05:02.730618+00:00
source: agentmemory
session_id: local-e1125060688edc01601a1c41bbcd4927aa4a0634cda8b94c012c878353651b60
importance: 5
confidence: 1
---
# Summary

The environment was reset by deleting the current workspace and restoring it from a git bundle on the remote PVE host. This ensures a clean state based on the most recent backup and confirms remote repository access.

## Facts
- Deleted existing FactorWork-h directory on remote host davec@pve.local
- Cloned repository from local bundle: FactorWork-backup.bundle
- Latest commit: b677a47 "Add ui.gadgets.packs ui.gadgets.worlds color-picker"
- Branches identified: master, remotes/origin/master, remotes/origin/mbp
- Verified connectivity to bitbucket.org (HTTP 200)

## Concepts
- git bundle
- remote repository restoration
- SSH command execution

## Files
- `~/FactorWork-h`
- `~/FactorWork-backup.bundle`

_Importance: 5 · Confidence: 1_
