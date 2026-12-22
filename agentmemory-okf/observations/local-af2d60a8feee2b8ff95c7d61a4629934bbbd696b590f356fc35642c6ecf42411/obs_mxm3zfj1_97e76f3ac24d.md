---
type: CommandRun
title: Found unresolved git merge conflict markers in two files
description: Terminal search for conflict markers in locales/_keys.desktop.json and gateway/session_controls.py
resource: agentmemory://observation/obs_mxm3zfj1_97e76f3ac24d
tags: ["git merge conflict", "conflict markers", "i18n localization keys", "commandrun"]
timestamp: 2026-12-13T17:19:35.005338+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 5
confidence: 1
---
# Summary

A terminal command scanned for git merge conflict markers and found unresolved conflicts in locales/_keys.desktop.json (three blocks around shell.statusbar and sidebar.projects i18n keys) and a dangling conflict marker at line 184 of gateway/session_controls.py. Both conflicts trace to commit 97b7187a78, indicating an incomplete merge that needs resolution before the codebase is clean.

## Facts
- Command searched locales/_keys.desktop.json for conflict blocks and gateway/session_controls.py for ">>>>>>>" markers
- locales/_keys.desktop.json contains three unresolved merge conflicts involving shell.statusbar.promptCacheCold, shell.statusbar.togglePromptCache, and sidebar.projects.menuClearActive keys versus HEAD versions
- All conflicts reference commit 97b7187a78 "chore: land stashed lint and desktop i18n index fixes"
- gateway/session_controls.py has a merge conflict marker ">>>>>>> 97b7187a78" at line 184
- Command completed with exit code 0 in 854ms, no error

## Concepts
- git merge conflict
- conflict markers
- i18n localization keys

## Files
- `locales/_keys.desktop.json`
- `gateway/session_controls.py`

_Importance: 5 · Confidence: 1_
