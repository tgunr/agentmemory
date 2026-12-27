---
type: Search
title: Found _keys.desktop.json reference in plugin_validate_locales.py
description: Search for "_keys.desktop.json" pattern in *.py files under /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_muo7row3_a81f2e487bc5
tags: ["locale key validation", "_KEY_EXPORTS", "plugin validation", "search"]
timestamp: 2026-09-30T14:41:57.696852+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

A file search for "_keys.desktop.json" in Python files located its definition in hermes_cli/plugin_validate_locales.py, where it appears in the _KEY_EXPORTS dictionary mapping surface names to key export filenames. This mapping drives locale key validation against exported key catalogs from the TypeScript packages' build scripts.

## Facts
- Pattern "_keys.desktop.json" matched in /Users/davec/.hermes/hermes-agent/hermes_cli/plugin_validate_locales.py
- File defines _KEY_EXPORTS = {"tui": "_keys.tui.json", "desktop": "_keys.desktop.json"} at line 22
- Core keys come from bundled locales/en.yaml; TUI/Desktop keys from _keys.tui.json / _keys.desktop.json exported by TS packages' build scripts
- When an export is absent, the key check for that surface is skipped, never failed

## Concepts
- locale key validation
- _KEY_EXPORTS
- plugin validation

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/plugin_validate_locales.py`

_Importance: 3 · Confidence: 1_
