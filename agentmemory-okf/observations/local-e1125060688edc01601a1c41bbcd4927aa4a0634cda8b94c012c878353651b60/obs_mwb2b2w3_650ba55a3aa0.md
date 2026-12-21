---
type: CommandRun
title: SSH probe of davec@pve.local for repos and WW2 artifacts
description: Remote inventory of /home/davec/usr and targeted filesystem search
resource: agentmemory://observation/obs_mwb2b2w3_650ba55a3aa0
tags: ["SSH command execution", "filesystem reconnaissance", "git repository discovery", "dotfiles repository", "commandrun"]
timestamp: 2026-11-10T19:07:28.987206+00:00
source: agentmemory
session_id: local-e1125060688edc01601a1c41bbcd4927aa4a0634cda8b94c012c878353651b60
importance: 4
confidence: 1
---
# Summary

The SSH command inventoried /home/davec/usr and scanned /home/davec for git repositories plus WW2.sdf, _patchtest, xmacvpl*, and wwiionline* paths. It found /home/davec/usr is a 936M git worktree and listed 20 other git directories, while the targeted artifact search returned no matches.

## Facts
- The command ran over SSH as davec@pve.local and exited 0.
- /home/davec/usr exists, is 936M, and git rev-parse --is-inside-work-tree returned true.
- /home/davec/usr contains bin, .claude, doc, etc, .git, .gitignore, .gitmodules, and help.
- A maxdepth-3 search for *.git directories returned these repository locations: /home/davec/.oh-my-zsh/.git, /home/davec/factor/.git, /home/davec/usr/.git, /home/davec/src/unison/.git, /home/davec/src/diff-so-fancy/.git, /home/davec/src/OSX-KVM/.git, /home/davec/src/pyenv/.git, /home/davec/src/opentrack/.git, /home/davec/src/basic-memory.git, /home/davec/factorcontributed/qr-codes/.git, /home/davec/factorcontributed/packages/.git, /home/davec/mcp/.git, /home/davec/.pyenv/.git, /home/davec/Sync/Factor/.git, /home/davec/.openclaw/workspace/.git, /home/davec/ustreamer/.git, /home/davec/Work/tiltpal/.git, /home/davec/Work/warp/.git, /home/davec/Desktop/XTExtension/.git, and /home/davec/Desktop/itsCharged/.git.
- A maxdepth-6 search for WW2.sdf, _patchtest, xmacvpl*, and wwiionline* under /home/davec produced no matching paths.

## Concepts
- SSH command execution
- filesystem reconnaissance
- git repository discovery
- dotfiles repository

## Files
- `/home/davec/usr`

_Importance: 4 · Confidence: 1_
