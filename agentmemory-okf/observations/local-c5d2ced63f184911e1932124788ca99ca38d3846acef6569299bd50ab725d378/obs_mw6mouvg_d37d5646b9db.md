---
type: discovery
title: macOS auto-regenerates .DS_Store after directory listing
description: rm .DS_Store failed initially but file reappeared by end of command
resource: agentmemory://observation/obs_mw6mouvg_d37d5646b9db
tags: [".DS_Store auto-regeneration", "macOS Finder metadata", "gitignore .DS_Store", "discovery"]
timestamp: 2026-11-07T16:39:13.224336+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 4
confidence: 1
---
# Summary

A command in /Volumes/design/Furniture attempted to remove .DS_Store but it did not exist at that moment. By the end of the same command sequence, after multiple `ls -a` invocations, .DS_Store reappeared, indicating macOS Finder regenerated it. This explains why .DS_Store keeps reappearing in git status despite removal.

## Facts
- Initial `rm .DS_Store` failed with "No such file or directory" (exit 1)
- Dotfiles and plain files both remove normally with `rm`
- Final `ls -a` showed `.DS_Store` present despite initial absence
- Finder recreates .DS_Store automatically when directory is browsed/listed

## Concepts
- .DS_Store auto-regeneration
- macOS Finder metadata
- gitignore .DS_Store

## Files
- `/Volumes/design/Furniture/.DS_Store`

_Importance: 4 · Confidence: 1_
