---
type: CommandRun
title: Queried BTT AI function library for key/keychain/api functions
description: Searched function_library.sqlite for keychain/api_key references and ai.* prefixed functions
resource: agentmemory://observation/obs_mwcmrw2p_f00967bc3fda
tags: ["SQLite database query", "BetterTouchTool AI function library", "ai.* function delegation", "API key authentication header comparison", "commandrun"]
timestamp: 2026-11-11T21:28:11.803663+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 3
confidence: 1
---
# Summary

Ran sqlite3 queries against the BetterTouchTool AI function library to find functions referencing keys, keychains, or API keys. Found three matching functions that delegate to ai.* capabilities, including a web_search about API authentication header patterns (x-api-key vs Authorization Bearer) for Xcode Intelligence. A separate search for functions literally named ai.* returned no rows.

## Facts
- Database path: ~/Library/Application Support/BetterTouchTool/AI/function_library.sqlite
- First query matched 3 functions: getKeyboardTriggerDetails, getModifierKeys, web_search
- getKeyboardTriggerDetails calls ai.lookup_btt_trigger_definition({line_number: 918, num_lines: 80})
- getModifierKeys calls ai.lookup_btt_trigger_definition({line_number: 1575, num_lines: 30})
- web_search calls ai.web_search with query about kilo code API x-api-key header vs Authorization Bearer Xcode Intelligence
- Second query for name like 'ai.%' returned no results
- Command exit code: 0, no error
- Execution chat identifier embedded in scripts: EB5EA997-4C75-4219-A8DE-669B929019E4

## Concepts
- SQLite database query
- BetterTouchTool AI function library
- ai.* function delegation
- API key authentication header comparison

## Files
- `/Users/davec/Library/Application Support/BetterTouchTool/AI/function_library.sqlite`

_Importance: 3 · Confidence: 1_
