---
type: CommandRun
title: Check git submodule status
description: Auditing unpushed commits, dirty working directories, and remotes for submodules
resource: agentmemory://observation/obs_mwa6c8wm_2dcdf9c50da3
tags: ["git submodule", "git status --porcelain", "git remote", "commandrun"]
timestamp: 2026-11-10T04:12:35.730307+00:00
source: agentmemory
session_id: local-77c044f4c3782604d9dcf5e39dcc6af54e081f45da5588cfde967b1a980c170b
importance: 3
confidence: 1
---
# Summary

Ran a custom shell script to audit the state of git submodules within the FactorWork repository. All submodules have unpushed commits but all currently have uncommitted (dirty) changes in their working directories.

## Facts
- Submodules identified: acl, diff, dropbox
- acl status: 0 unpushed, 5 dirty files, remote: git@bitbucket.org:tgunr/facl.git
- diff status: 0 unpushed, 2 dirty files, remote: git@bitbucket.org:tgunr/fdiff.git
- dropbox status: 0 unpushed, 6 dirty files, remote: git@bitbucket.org:tgunr/fdropboxLinker.git
- Superproject tracks 585 files

## Concepts
- git submodule
- git status --porcelain
- git remote

## Files
- `/Volumes/alpha/sources/FactorWork`

_Importance: 3 · Confidence: 1_
