---
type: CommandRun
title: Searched JS bundles for Arabic menuAddFolder strings
description: Ran python3 script over ~/.hermes/hermes-agent/apps/desktop/dist/assets/*.js
resource: agentmemory://observation/obs_mxyhi7ah_23d584de8041
tags: ["Arabic localization (تعريب واجهة المستخدم)", "JavaScript bundle inspection", "Hermes desktop app i18n", "commandrun"]
timestamp: 2026-12-22T09:11:19.913037+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 5
confidence: 1
---
# Summary

The agent executed a read-only Python search across minified JS assets to locate the menuAddFolder: localization key. It found Arabic translations in browser-transport-BcNvIwKT.js, confirming the Hermes desktop app includes Arabic i18n strings for project folder and worktree management features. No files were modified.

## Facts
- Command used python3 with glob/re to find "menuAddFolder:" in all .js files under ~/.hermes/hermes-agent/apps/desktop/dist/assets/
- Match found in browser-transport-BcNvIwKT.js
- File contains Arabic UI localization strings including "إضافة مجلد" (add folder), "المجلدات" (folders), "الفكرة" (idea), "شجرة عمل جديدة" (new worktree), and related project/worktree management labels
- Exit code 0, no error; command was auto-approved via a previously saved 'always' approval for heredoc script execution

## Concepts
- Arabic localization (تعريب واجهة المستخدم)
- JavaScript bundle inspection
- Hermes desktop app i18n

## Files
- `~/.hermes/hermes-agent/apps/desktop/dist/assets/browser-transport-BcNvIwKT.js`

_Importance: 5 · Confidence: 1_
