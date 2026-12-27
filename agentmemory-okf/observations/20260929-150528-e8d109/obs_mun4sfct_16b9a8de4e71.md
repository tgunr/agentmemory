---
type: Search
title: Search for projectSwitcher/toggleProject in i18n types
description: i18n type definitions in desktop app
resource: agentmemory://observation/obs_mun4sfct_16b9a8de4e71
tags: ["i18n type definitions", "project switcher localization", "search"]
timestamp: 2026-09-29T20:30:46.971280+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

A grep search in the desktop app's i18n type definitions found only "toggleProject" at line 3943, with no "projectSwitcher" key defined. This indicates the i18n key for project switching exists as toggleProject rather than projectSwitcher.

## Facts
- Command searched /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts for "projectSwitcher|toggleProject"
- Match found at line 3943: "toggleProject: string"
- Only toggleProject matched; projectSwitcher did not appear in the file

## Concepts
- i18n type definitions
- project switcher localization

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts`

_Importance: 3 · Confidence: 1_
