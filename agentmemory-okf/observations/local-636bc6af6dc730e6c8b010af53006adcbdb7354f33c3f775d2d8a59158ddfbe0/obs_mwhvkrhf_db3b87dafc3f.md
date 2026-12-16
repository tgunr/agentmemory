---
type: CommandRun
title: Search for allProjects and _keys.desktop references
description: Investigating i18n key management and project structures
resource: agentmemory://observation/obs_mwhvkrhf_db3b87dafc3f
tags: ["i18n key management", "locale validation", "committed build artifacts", "internationalization", "commandrun"]
timestamp: 2026-11-15T13:33:26.618853+00:00
source: agentmemory
session_id: local-636bc6af6dc730e6c8b010af53006adcbdb7354f33c3f775d2d8a59158ddfbe0
importance: 5
confidence: 1
---
# Summary

The user searched for occurrences of "allProjects" and "_keys.desktop" to understand the internationalization (i18n) workflow. The results reveal that locale keys are managed via specific JSON files and validated through a Python plugin, with desktop-specific keys being a committed artifact.

## Facts
- allProjects is referenced in apps/desktop/src/app/shell/hooks/ and several i18n files (de.ts, es.ts, en.ts, etc.)
- locales/_keys.desktop.json is a committed artifact in the repository root
- plugin_validate_locales.py manages key exports for both 'tui' and 'desktop' targets
- i18n-keys.mjs and build.mjs reference the committed _keys.desktop.json file

## Concepts
- i18n key management
- locale validation
- committed build artifacts
- internationalization

## Files
- `locales/_keys.desktop.json`
- `hermes_cli/plugin_validate_locales.py`
- `apps/desktop/scripts/i18n-keys.mjs`
- `apps/desktop/src/i18n/en.ts`

_Importance: 5 · Confidence: 1_
