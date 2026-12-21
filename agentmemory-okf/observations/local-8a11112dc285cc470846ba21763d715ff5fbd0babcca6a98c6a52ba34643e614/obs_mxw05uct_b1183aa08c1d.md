---
type: CommandRun
title: Query Hermes UI preferences for sidebar and statusbar settings
description: Terminal command reading ~/.hermes/ui-preferences.json and filtering UI keys
resource: agentmemory://observation/obs_mxw05uct_b1183aa08c1d
tags: ["UI preferences configuration", "sidebar settings", "statusbar configuration", "commandrun"]
timestamp: 2026-12-20T15:30:17.453911+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to inspect the Hermes desktop application's UI preferences stored in ~/.hermes/ui-preferences.json. The command extracted and displayed all configuration keys related to the sidebar and statusbar, revealing user-configured values for grouping, sorting, visibility, and hidden statusbar items. The script execution was auto-approved under a previously saved 'always' approval policy despite being flagged.

## Facts
- Command read /Users/davec/.hermes/ui-preferences.json using python3 -c
- Filtered preference keys containing 'sidebar' or 'statusbar'
- Sidebar settings include sidebarRowMeta, sidebarAgentsGrouped.allProfiles, sidebarShowArchived, sidebarSortKey, sidebarGrouping, sidebarCardRows, sidebarShowAllSessions, sidebarHideMessaging
- Statusbar settings show hidden items: cron, session-timer, system-resources, webhooks, free-tier; statusbarVisible.v2 is true
- Command was flagged for script execution via -c flag and auto-approved by saved 'always' approval
- Exit code 0, no error, duration 973ms

## Concepts
- UI preferences configuration
- sidebar settings
- statusbar configuration

## Files
- `/Users/davec/.hermes/ui-preferences.json`

_Importance: 3 · Confidence: 1_
