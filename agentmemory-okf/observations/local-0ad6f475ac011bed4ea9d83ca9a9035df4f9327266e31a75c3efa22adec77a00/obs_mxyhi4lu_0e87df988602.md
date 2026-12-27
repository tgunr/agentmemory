---
type: CommandRun
title: Searched minified desktop bundle for folder UI strings
description: Python heredoc scan of assets/projects-BliWqPbm.js and assets/main-yoSafBKt.js for localization keys
resource: agentmemory://observation/obs_mxyhi4lu_0e87df988602
tags: ["minified JavaScript bundle", "desktop app frontend", "localization strings / i18n", "regex string search", "Python heredoc script", "commandrun"]
timestamp: 2026-12-22T09:11:16.434290+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 3
confidence: 1
---
# Summary

A Python heredoc script scanned two minified JavaScript bundles in the desktop app's dist/assets directory to locate folder-management localization strings. It confirmed that folder-related labels such as addFolderTitle and removeFolder live in main-yoSafBKt.js, which helps map where UI text and menu behavior are defined. This is useful for understanding the bundled frontend's i18n structure when editing or debugging the desktop app.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent/apps/desktop/dist/assets
- Searched for patterns: 'menuAddFolder:', 'addFolderTitle:', 'menuRename:', 'removeFolder:' in projects-BliWqPbm.js and main-yoSafBKt.js
- Found 'addFolderTitle:' in main-yoSafBKt.js, followed by t.createTitle and JSX title component code
- Found 'removeFolder:' in main-yoSafBKt.js with values 'Remove folder', 'Delete project', 'Delete “${e}”?', 'Attached folder to ${e}.', '${e} deleted.', and a createdToast string
- No matches for menuAddFolder or menuRename were reported in the output
- Command executed via heredoc and was auto-approved by a previously saved 'always' approval
- Exit code 0; duration 381ms; no error

## Concepts
- minified JavaScript bundle
- desktop app frontend
- localization strings / i18n
- regex string search
- Python heredoc script

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/assets/projects-BliWqPbm.js`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/assets/main-yoSafBKt.js`

_Importance: 3 · Confidence: 1_
