---
type: Search
title: Search for tool calling and function calling patterns
description: Scanning codebase for tool schema, function call, and tool choice implementations
resource: agentmemory://observation/obs_mto5prhw_791ab641508c
tags: ["tool calling", "function calling", "tool choice", "regex tag cleaning", "Gemini functionCallingConfig", "search"]
timestamp: 2026-09-05T09:04:46.193678+00:00
source: agentmemory
session_id: 20260905_040150_d90bfb
importance: 5
confidence: 1
---
# Summary

Searched the repository for references to tool and function calling logic to understand how the agent handles model tool interactions. The search identified regex patterns for tag cleaning in the CLI, the core dispatching logic in model_tools.py, and specific Gemini adapter logic for tool choices.

## Facts
- cli.py uses specific tags for parsing: tool_call, tool_calls, tool_result, function_call, function_calls
- model_tools.py contains the handle_function_call dispatcher and regex-based tag cleaning
- gemini_native_adapter.py implements tool choice translation to Gemini's functionCallingConfig mode
- tui_gateway/methods_tools.py manages toolset listing and command resolution

## Concepts
- tool calling
- function calling
- tool choice
- regex tag cleaning
- Gemini functionCallingConfig

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/model_tools.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/agent/native_compaction.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_profiles.py`
- `/Users/davec/.hermes/hermes-agent/agent/gemini_native_adapter.py`

_Importance: 5 · Confidence: 1_
