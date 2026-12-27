---
type: discovery
title: Kilo configuration and local server status inspection
description: Post-tool-call check of ~/.config/kilo, VS Code settings, global storage, and fm serve on port 8001
resource: agentmemory://observation/obs_mujsys5f_5a50bd3a6e8f
tags: ["Kilo AI coding agent configuration", "VS Code settings (kilo-code)", "local LLM server (fm serve)", "discovery"]
timestamp: 2026-09-27T12:36:29.566690+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 4
confidence: 1
---
# Summary

The command inspected the local Kilo AI coding agent configuration, revealing the config directory structure, VS Code integration settings with GitLens pointing to api.kilo.ai, and confirmed that a local model server (fm serve) is running on port 8001 serving an Apple-owned "system" model. This establishes the runtime environment for Kilo-based development.

## Facts
- ~/.config/kilo contains kilo.json, kilo.jsonc, command/, plugins/, agents/, and node_modules/ directories
- VS Code settings include kilo-code entries: allowedCommands, deniedCommands (empty), preventCompletionWithOpenTodos=true, newTaskRequireTodos=true, debug=false, autocomplete autoTrigger/smartInline/chat enabled, browserAutomation.enabled=true, fontSize=18, agentWorkStyle="skipped"
- GitLens AI URLs point to https://api.kilo.ai/api/gateway/v1/chat/completions
- VS Code globalStorage contains kilocode.kilo-code
- fm serve on localhost:8001 is running and returns a model list with one model "system" owned by "Apple"

## Concepts
- Kilo AI coding agent configuration
- VS Code settings (kilo-code)
- local LLM server (fm serve)

## Files
- `~/.config/kilo/kilo.json`
- `~/.config/kilo/kilo.jsonc`
- `$HOME/Library/Application Support/Code/User/settings.json`
- `$HOME/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code`

_Importance: 4 · Confidence: 1_
