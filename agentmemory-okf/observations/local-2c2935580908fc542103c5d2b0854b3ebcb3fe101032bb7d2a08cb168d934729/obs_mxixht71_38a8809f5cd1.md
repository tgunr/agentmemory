---
type: CommandRun
title: Merge conflict in desktop i18n key index
description: locales/_keys.desktop.json has unresolved HEAD vs incoming changes
resource: agentmemory://observation/obs_mxixht71_38a8809f5cd1
tags: ["merge conflict", "i18n key index", "desktop locale validation", "commandrun"]
timestamp: 2026-12-11T11:54:36.685917+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 6
confidence: 1
---
# Summary

The command inspected an unmerged desktop i18n key file and identified two conflict hunks. One side introduced prompt-cache statusbar keys while the other introduced projects statusbar keys; the committed artifact is generated and validated against the English catalog.

## Facts
- Conflict markers found at lines 5095 and 5126 in locales/_keys.desktop.json
- HEAD adds prompt cache statusbar keys: shell.statusbar.promptCacheCold, promptCacheColdTitle, promptCacheLive, promptCacheLiveTitle, togglePromptCache
- Incoming commit 8e39a235 adds projects statusbar keys: shell.statusbar.projects and shell.statusbar.toggleProjects
- apps/desktop/scripts/i18n-keys.mjs derives the committed locales/_keys.desktop.json artifact
- apps/desktop/scripts/i18n-keys.test.mjs pins the committed file to the English catalog
- hermes_cli/plugin_validate_locales.py references both _keys.tui.json and _keys.desktop.json exports

## Concepts
- merge conflict
- i18n key index
- desktop locale validation

## Files
- `locales/_keys.desktop.json`
- `apps/desktop/scripts/i18n-keys.mjs`
- `apps/desktop/scripts/i18n-keys.test.mjs`
- `hermes_cli/plugin_validate_locales.py`

_Importance: 6 · Confidence: 1_
