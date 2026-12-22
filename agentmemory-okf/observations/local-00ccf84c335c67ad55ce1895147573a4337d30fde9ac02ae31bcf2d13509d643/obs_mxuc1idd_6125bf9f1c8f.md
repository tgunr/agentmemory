---
type: file_write
title: Created offline Config.plist schema validator for Hermes PopClip extension
description: Tool: write_file at /home/davec/.hermes/kanban/workspaces/t_68d87b6d/tools/validate-config.py
resource: agentmemory://observation/obs_mxuc1idd_6125bf9f1c8f
tags: ["PopClip extension Config.plist validation", "plistlib schema checking", "PopClip extensão validação Config.plist", "file_write"]
timestamp: 2026-12-19T11:27:18.337084+00:00
source: agentmemory
session_id: local-00ccf84c335c67ad55ce1895147573a4337d30fde9ac02ae31bcf2d13509d643
importance: 5
confidence: 1
---
# Summary

A Python validation script was written to offline-check the Hermes PopClip extension's Config.plist schema. It asserts required top-level fields, option types/defaults (endpoint, apiKey secret, clipboardFallback), and action script presence, enabling CI-style validation without PopClip installed.

## Facts
- Wrote 2994 bytes to /home/davec/.hermes/kanban/workspaces/t_68d87b6d/tools/validate-config.py
- Script uses plistlib to parse Config.plist without requiring PopClip
- Validates top-level fields: name=Hermes, identifier=com.davec.popclip.hermes, description, icon, popclipVersion int, network entitlement
- Validates options: endpoint string default http://127.0.0.1:8642, apiKey secret with local keychain no default, clipboardFallback boolean default true
- Validates action: title Hermes, empty requirements, javaScriptFile exists in bundle
- Prints PASS/FAIL summary and returns exit code 0 or 1

## Concepts
- PopClip extension Config.plist validation
- plistlib schema checking
- PopClip extensão validação Config.plist

## Files
- `/home/davec/.hermes/kanban/workspaces/t_68d87b6d/tools/validate-config.py`

_Importance: 5 · Confidence: 1_
