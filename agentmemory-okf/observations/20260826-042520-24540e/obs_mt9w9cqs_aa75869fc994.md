---
type: CommandRun
title: Checked hermes-agent git repo state, symlink status, and assets directory
description: Diagnostic shell command inspecting repository location, branch, cleanliness, gitignore coverage, and paths
resource: agentmemory://observation/obs_mt9w9cqs_aa75869fc994
tags: ["git repository", "working tree clean", "gitignore", "symlink check", "commandrun"]
timestamp: 2026-08-26T09:31:17.570619+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 2
confidence: 1
---
# Summary

A shell diagnostic inspected the hermes-agent repository to confirm its location, branch, and cleanliness before further workspace operations. The repo is a clean tg-main checkout with a real (non-symlink) assets folder containing only banner.png. These checks matter because any planned write operations must account for the missing /Volumes/AI path and the currently unignored workspace directories.

## Facts
- Git toplevel is /Users/davec/.hermes/hermes-agent
- Current branch is tg-main
- Working tree is clean: git status --short reported 0 entries
- .gitignore does not explicitly ignore the workspace-ish dirs work/, deliverables/, notes/, archive/, or assets/
- /Users/davec/.hermes/hermes-agent is a real directory (drwxr-xr-x, not a symlink)
- /Volumes/AI/hermes-agent does not exist
- Existing assets/ directory contains a single file, banner.png (12333 bytes, dated Jul 6 09:25)

## Concepts
- git repository
- working tree clean
- gitignore
- symlink check

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes/hermes-agent/assets/banner.png`

_Importance: 2 · Confidence: 1_
