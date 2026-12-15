---
type: CommandRun
title: Analyze locale keys structure
description: Inspecting locales/_keys.desktop.json for key mapping and duplication
resource: agentmemory://observation/obs_mwhvk2b3_bf694877cd5b
tags: ["localization keys", "JSON schema analysis", "i18n", "commandrun"]
timestamp: 2026-11-15T13:32:54.058053+00:00
source: agentmemory
session_id: local-636bc6af6dc730e6c8b010af53006adcbdb7354f33c3f775d2d8a59158ddfbe0
importance: 3
confidence: 1
---
# Summary

A Python script was executed to traverse the desktop locale JSON file. This was done to map the hierarchy of keys and verify the presence of specific UI component keys.

## Facts
- The file `locales/_keys.desktop.json` contains a dictionary of localization keys.
- The key `keys` is a list with 5528 elements.
- Target keys `shell.statusbar.projects` and `sidebar.projects.menuArchive` were successfully identified in the structure.
- No duplicate entries were found in the top-level keys list.

## Concepts
- localization keys
- JSON schema analysis
- i18n

## Files
- `/Users/davec/.hermes/hermes-agent/locales/_keys.desktop.json`

_Importance: 3 · Confidence: 1_
