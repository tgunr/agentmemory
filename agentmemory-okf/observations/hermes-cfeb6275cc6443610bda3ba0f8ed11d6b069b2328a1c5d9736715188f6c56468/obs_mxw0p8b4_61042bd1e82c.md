---
type: conversation
title: Repo clean: nothing to commit
description: post_tool_use hook: save request found no changes
resource: agentmemory://observation/obs_mxw0p8b4_61042bd1e82c
tags: ["git status", "git diff", ".gitignore", "PYLON/PYTHONPATH pitfall", "conversation"]
timestamp: 2026-12-20T15:45:22Z
source: agentmemory
session_id: hermes-cfeb6275cc6443610bda3ba0f8ed11d6b069b2328a1c5d9736715188f6c56468
importance: 3
confidence: 1
---
# Summary

The post_tool_use conversation hook reported that the repository is completely clean with no changes to commit. All build artifacts are either gitignored or outside the repo, so HEAD remains at 67d3757 on main. The assistant suggested optionally committing a launch script or documentation note about the PYLON/PYTHONPATH pitfall.

## Facts
- git status shows no tracked or untracked changes
- git diff HEAD is empty
- HEAD is commit 67d3757 on main, tracking origin/main
- Build outputs under ~/Work/freefall are gitignored: .venv/, app/.build/, app/build/, src/freefall.egg-info/, __pycache__/
- Scratch scripts and crops in Hermes scratch dir; self-test artifacts in /tmp/ff-selftest/
- No repo changes to persist; commit would be empty
- Optional: commit scripts/launch.sh or README/Makefile note about PYLON/PYTHONPATH pitfall

## Concepts
- git status
- git diff
- .gitignore
- PYLON/PYTHONPATH pitfall

## Files
- `.gitignore`

_Importance: 3 · Confidence: 1_
