---
type: Search
title: i18n search for project switcher and toggleProject keys
description: Searched en.ts locale file for projectSwitcher and toggleProject string keys
resource: agentmemory://observation/obs_muo7rlst_2bb6019bdb8c
tags: ["i18n localization", "string keys", "project switcher", "search"]
timestamp: 2026-09-30T14:41:53.690346+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 2
confidence: 1
---
# Summary

A search was performed on the English i18n locale file to locate localization keys related to the project switcher feature and the toggleProject setting. The search returned matches in en.ts, identifying the projectSwitcher object block around line 3348 and the toggleProject key at line 4749 within a larger toggle settings group. This helps locate where project-related UI strings are defined for translation or modification.

## Facts
- Searched file: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- Pattern used: toggleProject|^  projectSwitcher:
- Total matches found: 26
- projectSwitcher block found at lines 3348-3352 with keys: title, allProjects, newProject
- toggleProject found at line 4749 under toggleWorkspace, value: 'Project'
- Output mode was content with context 6

## Concepts
- i18n localization
- string keys
- project switcher

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 2 · Confidence: 1_
