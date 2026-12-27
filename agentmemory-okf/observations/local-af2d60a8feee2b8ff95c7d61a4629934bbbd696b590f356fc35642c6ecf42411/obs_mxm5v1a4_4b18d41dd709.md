---
type: file_edit
title: Patched hermes-desktop memory note with updated release-tag upgrade procedure
description: Replaced reset-based flow with rebase-based flow preserving personal patch stack
resource: agentmemory://observation/obs_mxm5v1a4_4b18d41dd709
tags: ["git rebase upstream release tag", "conflict marker scanning", "lefthook pre-commit hook", "file_edit"]
timestamp: 2026-12-13T18:12:09.148134+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 6
confidence: 1
---
# Summary

The hermes-desktop memory note was updated to reflect a safer upgrade procedure. The old destructive reset --hard flow was replaced with a rebase-based approach that preserves the personal patch stack, including conflict resolution policy, conflict-marker scanning, build and verification steps, and a dev-environment activation requirement for commits.

## Facts
- Memory note "hermes-desktop" patched with revised 8-step upgrade procedure
- New flow uses git rebase vX.Y.Z instead of git reset --hard, preserving local patch stack on main
- Conflict policy: union both sides; for collisions with big upstream rewrites, create wip branch and rebase --skip rather than hand-porting
- Added mandatory post-resolution grep for committed conflict markers across whole tree
- Build command: CSC_IDENTITY_AUTO_DISCOVERY=false npm run pack; /Applications/Hermes.app symlinks to release/mac-arm64 so no copy needed
- lefthook pre-commit hook requires sourcing ./activate or fails with "git hook needs the Hermes dev environment"
- Second patch operation output was truncated

## Concepts
- git rebase upstream release tag
- conflict marker scanning
- lefthook pre-commit hook

## Files
- `hermes-desktop`

_Importance: 6 · Confidence: 1_
