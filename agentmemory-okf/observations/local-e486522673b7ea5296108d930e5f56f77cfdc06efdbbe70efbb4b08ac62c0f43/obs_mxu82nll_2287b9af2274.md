---
type: CommandRun
title: Retired 8 Mac-only scripts from ~/.hermes/scripts/ on pve
description: Moved Mac-only scripts to _retired/mac-only-scripts-20261219; kept unfinished_session_audit.py on pve
resource: agentmemory://observation/obs_mxu82nll_2287b9af2274
tags: ["script retirement", "host-specific cleanup", "pve vs mini", "mac-only scripts", "commandrun"]
timestamp: 2026-12-19T09:36:13.305349+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

Retired eight Mac-only scripts from the pve host's ~/.hermes/scripts/ directory by moving them to a dated _retired subdirectory, while leaving unfinished_session_audit.py in place on pve. The comment "mini still has all" indicates these scripts are still needed on the Mac ("mini") host, so this is a host-specific cleanup rather than a deletion.

## Facts
- Created directory ~/.hermes/_retired/mac-only-scripts-20261219
- Moved 8 files: guish.sh, swap-llamacpp-model.sh, mini-suspend.sh, mini-restore.sh, webui-watchdog.sh, webui-launch.py, deck_reminders_sync.py, git-auto-commit.py
- Kept unfinished_session_audit.py in ~/.hermes/scripts/ on pve
- Noted "mini still has all" — these scripts remain on mini (Mac) host
- Command exited 0 with no errors

## Concepts
- script retirement
- host-specific cleanup
- pve vs mini
- mac-only scripts

## Files
- `~/.hermes/scripts/unfinished_session_audit.py`
- `~/.hermes/_retired/mac-only-scripts-20261219/`

_Importance: 5 · Confidence: 1_
