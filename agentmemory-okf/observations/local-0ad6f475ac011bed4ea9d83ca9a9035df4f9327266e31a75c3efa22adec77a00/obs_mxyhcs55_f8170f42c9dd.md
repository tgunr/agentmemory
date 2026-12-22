---
type: CommandRun
title: Grep search for folder menu translation keys in i18n/en.ts
description: Searched English locale file for folder/manage menu i18n keys
resource: agentmemory://observation/obs_mxyhcs55_f8170f42c9dd
tags: ["i18n", "translation keys", "grep", "desktop app localization", "commandrun"]
timestamp: 2026-12-22T09:07:07.001977+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 3
confidence: 1
---
# Summary

A terminal grep was run to locate folder and menu-related translation keys in the English i18n file of the desktop app source. The search returned no matches, suggesting these keys may not yet exist or are named differently, relevant to internationalization work on folder management features.

## Facts
- Command: grep -n "menuAddFolder\|menuRename\|addFolder\b\|removeFolder\|foldersLabel\|primaryBadge\|menuSetActive\|menuClearActive\|menuDelete" i18n/en.ts | head -30
- Working directory: ~/.hermes/hermes-agent/apps/desktop/src
- Tool output was empty; exit code 0 (no matches found)
- Command duration: 149ms; status: ok; no error

## Concepts
- i18n
- translation keys
- grep
- desktop app localization

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 3 · Confidence: 1_
