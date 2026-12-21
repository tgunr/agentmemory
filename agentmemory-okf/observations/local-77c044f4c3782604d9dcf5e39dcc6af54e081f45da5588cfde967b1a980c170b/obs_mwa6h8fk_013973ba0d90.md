---
type: CommandRun
title: Checked git ignore configuration and repo status
description: FactorWork repository exclude config and status
resource: agentmemory://observation/obs_mwa6h8fk_013973ba0d90
tags: ["git ignore configuration", "core.excludesfile", "git submodules", "git status", "commandrun"]
timestamp: 2026-11-10T04:16:28.396510+00:00
source: agentmemory
session_id: local-77c044f4c3782604d9dcf5e39dcc6af54e081f45da5588cfde967b1a980c170b
importance: 2
confidence: 1
---
# Summary

Checked git exclusion configuration and repository status in /Volumes/alpha/sources/FactorWork. The global excludes file is /Users/davec/.startup/.gitignores, representative READMEs were not ignored, and fuel/README.md is inside the fuel submodule with a check-ignore pathspec error. The repository exclude file has no active patterns, and git status shows only a modified .gitmodules.

## Facts
- core.excludesfile is configured to /Users/davec/.startup/.gitignores via /Users/davec/.gitconfig.
- check-ignore reported acl/README.md, diff/README.md, dropbox/README.md, netflow/README.md, and FactorFinder/README.md as not ignored.
- fuel/README.md produced fatal: Pathspec 'fuel/README.md' is in submodule 'fuel', and the command then printed not ignored.
- /Volumes/alpha/sources/FactorWork/.git/info/exclude contains only default comment lines and no active ignore patterns.
- git status --short --untracked-files=all --ignore-submodules=all reported rows 1 and a single modified file: M .gitmodules.

## Concepts
- git ignore configuration
- core.excludesfile
- git submodules
- git status

## Files
- `/Users/davec/.gitconfig`
- `/Users/davec/.startup/.gitignores`
- `/Volumes/alpha/sources/FactorWork/.git/info/exclude`
- `/Volumes/alpha/sources/FactorWork/.gitmodules`

_Importance: 2 · Confidence: 1_
