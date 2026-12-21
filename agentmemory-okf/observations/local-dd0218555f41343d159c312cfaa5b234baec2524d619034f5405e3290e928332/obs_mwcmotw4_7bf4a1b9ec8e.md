---
type: discovery
title: BetterTouchTool AI function library schema and embedded JS API discovered
description: Recon of local AI database and application binary strings
resource: agentmemory://observation/obs_mwcmotw4_7bf4a1b9ec8e
tags: ["SQLite FTS5", "BetterTouchTool AI API", "JavaScript ai.* functions", "function library", "discovery"]
timestamp: 2026-11-11T21:25:49.008414+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

Ran sqlite3 .tables and schema queries against BetterTouchTool's local AI database, then grepped the application binary for ai.* symbols. The result confirms a FTS5-backed function library with an execution log, plus an embedded JavaScript ai.* API surface for model switching, context updates, shell escaping, and community-library integration.

## Facts
- Working directory: /Users/davec/Library/Application Support/BetterTouchTool/AI
- SQLite database function_library.sqlite contains tables: execution_log, function_library, function_library_fts (FTS5), function_library_fts_data, _docsize, _idx, _config, and sqlite_sequence
- Strings from /Applications/Setapp/BetterTouchTool.app expose ai.* JavaScript functions: ai.addUserMessage, ai.ask, ai.backgroundTask, ai.com, ai.configuration, ai.escapeShellArg, ai.escapeShellScript, ai.folivora.BetterTouchTool.community-library, ai.folivora.logs.monitor, ai.perplexity.comet, ai.switchModel, ai.updateContextAndTools
- Evidence of ai_memory.json.bak and ai_memory.migrated files; docs URL docs.folivora.ai/docs/3001_hallo_ai_api_keys.html found in binary

## Concepts
- SQLite FTS5
- BetterTouchTool AI API
- JavaScript ai.* functions
- function library

## Files
- `~/Library/Application Support/BetterTouchTool/AI/function_library.sqlite`
- `/Applications/Setapp/BetterTouchTool.app/Contents/MacOS/BetterTouchTool`

_Importance: 5 · Confidence: 1_
