---
type: CommandRun
title: Removed 34 absorbed submodule .git pointers and configured fuel
description: FactorWork repository submodule cleanup with rollback retained
resource: agentmemory://observation/obs_mwa6gim5_2063a59ad590
tags: ["git submodules", ".gitmodules configuration", "absorbed submodules", "gitdir pointers", "rollback", "commandrun"]
timestamp: 2026-11-10T04:15:54.938198+00:00
source: agentmemory
session_id: local-77c044f4c3782604d9dcf5e39dcc6af54e081f45da5588cfde967b1a980c170b
importance: 7
confidence: 1
---
# Summary

A terminal command normalized the FactorWork repository by configuring the fuel submodule and removing 34 absorbed submodule git pointers. The fuel repository and root .git/modules were preserved, leaving a rollback path available.

## Facts
- Command ran in /Volumes/alpha/sources/FactorWork with set -eu and exited 0.
- Set .gitmodules values submodule.fuel.path=fuel and submodule.fuel.url=https://github.com/factor/fuel.git.
- Removed 34 absorbed-submodule .git pointers in */.git entries whose gitdir pointed to ../.git/modules/.
- Verified fuel/.git directory was preserved (yes) and root .git/modules was retained for rollback (yes).
- git config --get-regexp ^submodule. showed submodule.fuel.path fuel and submodule.fuel.url https://github.com/factor/fuel.git.

## Concepts
- git submodules
- .gitmodules configuration
- absorbed submodules
- gitdir pointers
- rollback

## Files
- `/Volumes/alpha/sources/FactorWork/.gitmodules`

_Importance: 7 · Confidence: 1_
