---
type: CommandRun
title: Inspected kilo-code extension config and app.kilo.ai schema
description: Terminal command probing local schema files, remote config, VS Code globalStorage, and settings
resource: agentmemory://observation/obs_mujszrd8_ea6446568bd3
tags: ["kilo-code VS Code extension configuration", "JSON Schema", "VS Code settings", "app.kilo.ai config schema", "commandrun"]
timestamp: 2026-09-27T12:37:15.209462+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 4
confidence: 1
---
# Summary

Ran a composite terminal command to investigate kilo-code configuration: checked a local schema file (found HTML instead), fetched the remote config schema from app.kilo.ai, listed the extension's globalStorage directory, and extracted all kilo-code keys from VS Code settings. This reveals how the kilo-code extension is configured both locally and via remote schema.

## Facts
- /tmp/kilo-schema.json contains HTML, not JSON schema
- https://app.kilo.ai/config.json returns a JSON Schema with $defs including LogLevel and ServerConfig
- VS Code globalStorage at ~/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code/ contains roo-index-cache files, cache/, and puppeteer/ directories
- VS Code settings.json contains kilo-code.* keys: allowedCommands, deniedCommands, preventCompletionWithOpenTodos, newTaskRequireTodos, vsCodeLmModelSelector, debug, new.autocomplete.*, new.browserAutomation.enabled, new.showTaskTimeline, new.fontSize, new.agentWorkStyle
- User account is "davec" on macOS

## Concepts
- kilo-code VS Code extension configuration
- JSON Schema
- VS Code settings
- app.kilo.ai config schema

## Files
- `/tmp/kilo-schema.json`
- `/tmp/kilo-schema2.json`
- `/Users/davec/Library/Application Support/Code/User/settings.json`
- `/Users/davec/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code/`

_Importance: 4 · Confidence: 1_
