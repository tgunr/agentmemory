---
type: FileRead
title: Read validate-config.py schema checker
description: Offline PopClip Config.plist validator for Hermes extension
resource: agentmemory://observation/obs_mxuckpfp_7307719b8876
tags: ["PopClip extension", "plist schema validation", "Python plistlib", "fileread"]
timestamp: 2026-12-19T11:42:13.957629+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 2
confidence: 1
---
# Summary

Read the offline schema validation script for the Hermes PopClip extension. It parses Config.plist with plistlib and asserts the extension's relied-upon fields, including endpoint/apiKey/clipboardFallback options and the action's JavaScript file. Useful for verifying config changes without PopClip installed.

## Facts
- File at /home/davec/.hermes/kanban/workspaces/t_910c8483/tools/validate-config.py
- Validates Hermes.popclipext/Config.plist using plistlib against expected schema
- Checks top-level fields: name=Hermes, identifier=com.davec.popclip.hermes, description, icon (file: path), popclipVersion int, network entitlement
- Checks options endpoint (string, default http://127.0.0.1:8642), apiKey (secret, local keychain, no default), clipboardFallback (boolean, default true)
- Checks action title=Hermes, requirements=[] (clipboard fallback), javaScriptFile exists in bundle
- Prints PASS/FAIL with failure list and exits 1 on failures

## Concepts
- PopClip extension
- plist schema validation
- Python plistlib

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/tools/validate-config.py`

_Importance: 2 · Confidence: 1_
