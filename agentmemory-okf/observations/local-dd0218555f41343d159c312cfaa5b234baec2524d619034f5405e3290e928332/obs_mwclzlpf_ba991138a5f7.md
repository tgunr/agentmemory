---
type: CommandRun
title: Inspected BetterTouchTool AI conversation workspace JSON files
description: Listed and pretty-printed *.json in the BTT AI Workspaces directory with secrets redacted
resource: agentmemory://observation/obs_mwclzlpf_ba991138a5f7
tags: ["BetterTouchTool AI", "conversation workspaces", "JSON config", "kilo.ai API", "openai-completion", "skill IDs", "commandrun"]
timestamp: 2026-11-11T21:06:12.000538+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 3
confidence: 1
---
# Summary

Ran a terminal loop to inspect BetterTouchTool AI conversation workspace JSON files, pretty-printing their contents while redacting potential secrets. The files store conversation metadata, model configuration (kilo-auto/efficient via openai-completion at api.kilo.ai), skill assignments, and selection state, revealing how BTT persists AI workspace configs on disk.

## Facts
- Working directory: /Users/davec/Library/Application Support/BetterTouchTool/AI/Conversations/Workspaces
- Command iterated over all *.json files, printed filename and first 1800 chars of indented JSON, redacting values for keys matching key/token/secret
- File 750c1a8bfbf74c1d79650be8526c138520536104fac6e8a185468fc338ab5565.json: version 1, two conversations, modelAPIType openai-completion, modelName kilo-auto/efficient, modelAPIURL https://api.kilo.ai/api/gateway, selectedConversationID 9606D25E-04A2-4F2C-AC6C-24B11E00F970
- File fb9cd3c57df9f5ed346d8ec28ce5b4958f1e65f553d7704bc09e7f92be795159.json: version 1, one conversation, selectedConversationID A498D9E1-3C7D-4DD3-9ED4-C6D1966D4E07
- First workspace references activeSkillIDs ["btt-config"] and optionalSkillIDs ["floating-menu-creator", "plugin-editor", "plugin-creator"]
- Command exited with code 0, no errors

## Concepts
- BetterTouchTool AI
- conversation workspaces
- JSON config
- kilo.ai API
- openai-completion
- skill IDs

## Files
- `~/Library/Application Support/BetterTouchTool/AI/Conversations/Workspaces/750c1a8bfbf74c1d79650be8526c138520536104fac6e8a185468fc338ab5565.json`
- `~/Library/Application Support/BetterTouchTool/AI/Conversations/Workspaces/fb9cd3c57df9f5ed346d8ec28ce5b4958f1e65f553d7704bc09e7f92be795159.json`

_Importance: 3 · Confidence: 1_
