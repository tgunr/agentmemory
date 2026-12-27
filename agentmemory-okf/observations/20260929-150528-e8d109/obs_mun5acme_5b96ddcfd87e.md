---
type: FileRead
title: Viewed English i18n strings in en.ts lines 3195-3320
description: Git show HEAD:apps/desktop/src/i18n/en.ts via terminal
resource: agentmemory://observation/obs_mun5acme_5b96ddcfd87e
tags: ["i18n localization strings", "remote host connection", "profile management", "SOUL.md persona editing", "fileread"]
timestamp: 2026-09-29T20:44:43.232789+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

Read a slice of the English localization file showing UI copy for remote host connections and profile management. The strings include interpolated functions for profile names, hosts, colors, and counts, and cover connection confirmation dialogs, token handling warnings, default profile behavior, and SOUL.md persona editing.

## Facts
- Command: git -C /Users/davec/.hermes/hermes-agent show HEAD:apps/desktop/src/i18n/en.ts | sed -n '3195,3320p'
- Strings cover remote host profile connection UI: connect/disconnect, token input, connection warnings, auth failure, saved/removed messages
- Strings cover profile management: actions, color, open in new window, set as default, default profile description, rename, export, edit SOUL.md, copy setup
- Strings cover SOUL.md editing: missing/optional/placeholder/unsaved changes/loading/saving/delete confirmation
- File path: apps/desktop/src/i18n/en.ts in repo /Users/davec/.hermes/hermes-agent

## Concepts
- i18n localization strings
- remote host connection
- profile management
- SOUL.md persona editing

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 3 · Confidence: 1_
