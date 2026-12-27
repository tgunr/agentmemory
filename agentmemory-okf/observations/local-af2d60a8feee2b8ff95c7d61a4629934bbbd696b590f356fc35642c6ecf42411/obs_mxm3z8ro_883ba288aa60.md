---
type: CommandRun
title: Git status shows unresolved merge conflicts
description: Two files remain unmerged after a merge operation
resource: agentmemory://observation/obs_mxm3z8ro_883ba288aa60
tags: ["git merge conflict", "session controls", "profile move", "display projection", "commandrun"]
timestamp: 2026-12-13T17:19:26.244572+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 5
confidence: 1
---
# Summary

A git diff command identified unresolved merge conflicts in two files. The main conflict is in `gateway/session_controls.py`, where profile-move helpers and a changed `display_projection` signature conflict with the current HEAD version. The output was truncated, so only the beginning of the conflict was shown.

## Facts
- Unmerged files are `gateway/session_controls.py` and `locales/_keys.desktop.json`.
- `gateway/session_controls.py` conflicts between HEAD's `display_projection(history, profile_home, image_urls=True)` and a branch version adding `_profile_home_for` and `move_session_rows`.
- The branch version changes `display_projection` to `display_projection(history, profile_home)`.
- The displayed diff includes merge conflict markers `<<<<<<< HEAD` and `>>>>>>> 97b71`.

## Concepts
- git merge conflict
- session controls
- profile move
- display projection

## Files
- `gateway/session_controls.py`
- `locales/_keys.desktop.json`

_Importance: 5 · Confidence: 1_
