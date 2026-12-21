---
type: CommandRun
title: Inspected agentmemory config files, env, preferences, and iii process
description: Diagnostic terminal command in ~/.agentmemory to locate OpenAI/summar references and runtime config
resource: agentmemory://observation/obs_mxmsheel_96fbc17827ff
tags: ["agentmemory configuration", "preferences.json", "environment variables", "iii process config", "provider routing (OpenRouter)", "commandrun"]
timestamp: 2026-12-14T04:45:24.141980+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 2
confidence: 1
---
# Summary

The command inspected agentmemory configuration to trace where OpenAI/summar references appear and confirm runtime settings. It revealed the active provider is OpenRouter, the last agent was Claude Code, and a backup set exists in the backups directory. The iii server is running with an explicit config path under MCP_Local/agentmemory.

## Facts
- grep for 'openai|summar' across *.json/*.yaml/*.env in ~/.agentmemory matched ./standalone.json, ./.env, ./backups/kilo-2026-05-24T12-15-30-536Z.json, and ./backups/claude-code-2026-05-18T18-07-24-889Z.json
- Only env file present: /Users/davec/.agentmemory/.env, 12001 bytes, dated Nov 24 08:16
- preferences.json has schemaVersion 1, lastAgent "claude-code", lastProvider "openrouter", skipSplash true, skipNpxHint false, skipGlobalInstall true, skipConsoleInstall false, firstRunAt 2026-05-18T18:07:17.930Z, injectContextChosen false
- Running iii process is PID 5169: /Users/davec/.local/bin/iii --config /Users/davec/MCP_Local/agentmemory/iii-config.yaml

## Concepts
- agentmemory configuration
- preferences.json
- environment variables
- iii process config
- provider routing (OpenRouter)

## Files
- `/Users/davec/.agentmemory/standalone.json`
- `/Users/davec/.agentmemory/.env`
- `/Users/davec/.agentmemory/preferences.json`
- `/Users/davec/.agentmemory/backups/kilo-2026-05-24T12-15-30-536Z.json`
- `/Users/davec/.agentmemory/backups/claude-code-2026-05-18T18-07-24-889Z.json`
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`

_Importance: 2 · Confidence: 1_
