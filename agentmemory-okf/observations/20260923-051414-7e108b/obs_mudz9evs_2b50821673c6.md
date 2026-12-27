---
type: CommandRun
title: Kilo Code extension configuration discovered on macOS
description: Host mini.local, user davec, VS Code settings and extensions inspected
resource: agentmemory://observation/obs_mudz9evs_2b50821673c6
tags: ["VS Code extension configuration", "Kilo Code AI coding assistant", "settings.json", "GitLens AI endpoint", "commandrun"]
timestamp: 2026-09-23T10:46:06.230040+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the local environment for Kilo Code (kilo-code) extension artifacts on macOS. It found two installed VS Code extension versions (7.7.5 and 7.7.6), a globalStorage directory, and numerous settings.json entries configuring Kilo Code behavior and GitLens AI endpoints pointing to api.kilo.ai. This reveals the user's AI coding assistant setup and its integration with VS Code and GitLens.

## Facts
- Hostname: mini.local
- Kilo Code VS Code extensions installed: kilocode.kilo-code-7.7.5-darwin-arm64 and kilocode.kilo-code-7.7.6-darwin-arm64
- VS Code globalStorage contains kilocode.kilo-code directory
- settings.json configures kilo-code.allowedCommands, kilo-code.deniedCommands (empty), kilo-code.preventCompletionWithOpenTodos=true, kilo-code.newTaskRequireTodos=true, kilo-code.debug=false, kilo-code.new.autocomplete settings, kilo-code.new.browserAutomation.enabled=true
- GitLens AI URLs point to https://api.kilo.ai/api/gateway/v1/chat/completions
- kilo-code.new.fontSize set to 18, kilo-code.new.agentWorkStyle set to "skipped"

## Concepts
- VS Code extension configuration
- Kilo Code AI coding assistant
- settings.json
- GitLens AI endpoint

## Files
- `/Users/davec/.vscode/extensions/kilocode.kilo-code-7.7.5-darwin-arm64`
- `/Users/davec/.vscode/extensions/kilocode.kilo-code-7.7.6-darwin-arm64`
- `/Users/davec/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code`
- `/Users/davec/Library/Application Support/Code/User/settings.json`

_Importance: 5 · Confidence: 1_
