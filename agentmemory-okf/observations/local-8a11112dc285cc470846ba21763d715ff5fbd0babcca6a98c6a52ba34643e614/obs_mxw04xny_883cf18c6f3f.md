---
type: CommandRun
title: i18n key lookup in English localization file
description: Searched Hermes desktop app i18n/en.ts for command center and session control labels
resource: agentmemory://observation/obs_mxw04xny_883cf18c6f3f
tags: ["i18n localization", "Hermes desktop app", "English string table", "commandrun"]
timestamp: 2026-12-20T15:29:35.086196+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 3
confidence: 1
---
# Summary

A terminal command searched the Hermes desktop app's English i18n file for specific localization keys related to command center, sessions, and project navigation. The command located key definitions including commandCenter entries, newSessionIn template, and sessionControls label, confirming their presence and line locations in i18n/en.ts.

## Facts
- Command executed in ~/.hermes/hermes-agent/apps/desktop/src
- Searched i18n/en.ts for keys: menuSetActive, menuClearActive, newSessionIn, enter, home, newButton, autoDiscovered, sessionControls, projects
- Found commandCenter block at line 2478 with sub-keys at lines 2492, 4518-4519, 4546
- Found newSessionIn at line 3475: label => `New session in ${label}`
- Found sessionControls: 'Session controls' at line 3614
- Command completed successfully with exit code 0 and no errors

## Concepts
- i18n localization
- Hermes desktop app
- English string table

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 3 · Confidence: 1_
