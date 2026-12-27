---
type: Search
title: Search for tools= usage in freefall source
description: Grep across src/freefall for tool parameter wiring in Python providers and CLI
resource: agentmemory://observation/obs_mxw0unjh_84324d412e83
tags: ["tool passing in LLM providers", "grep search", "Python codebase exploration", "Gemini Live provider", "OpenRouter provider", "computer use tools", "CLI model filtering", "search"]
timestamp: 2026-12-20T15:49:35.021248+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 2
confidence: 1
---
# Summary

A search of the freefall codebase located multiple places where tool definitions are passed into model providers and filtered at the CLI level. This maps where tool support is plumbed through catalog filtering and individual provider streaming paths.

## Facts
- Command run in /Users/davec/Work/freefall: grep -rn "tools=" src/freefall --include=*.py, filtering out def/tool_specs/comment lines and limiting to head -20
- src/freefall/catalog.py:84 checks for "tools" in params; catalog.py:100 checks for "tool-use" in tags or "tools" in supported_parameters
- src/freefall/providers/gemini_live.py:272, 673, and 710 pass tools= values
- src/freefall/providers/openrouter.py:65 and 73 forward tools= to the parent stream method
- src/freefall/providers/gemini_computer_use.py:471 passes tools=tools
- src/freefall/cli.py:1411 uses cat.filtered(vision=args.vision, tools=args.tools)
- src/freefall/live/gemini.py:94 passes tools=tools
- Command exited with code 0, no error, duration 164ms

## Concepts
- tool passing in LLM providers
- grep search
- Python codebase exploration
- Gemini Live provider
- OpenRouter provider
- computer use tools
- CLI model filtering

## Files
- `src/freefall/catalog.py`
- `src/freefall/providers/gemini_live.py`
- `src/freefall/providers/openrouter.py`
- `src/freefall/providers/gemini_computer_use.py`
- `src/freefall/cli.py`
- `src/freefall/live/gemini.py`

_Importance: 2 · Confidence: 1_
