---
type: Search
title: Search for selection functions in tool_backend_helpers.py
description: Searched pattern def read_selection|def selection_error|NOUS_MANAGED_PROVIDER in tool_backend_helpers.py
resource: agentmemory://observation/obs_mudtp8bu_9165d68dad53
tags: ["secret resolution", "credential pool fallback", "scope-aware API key", "file search", "search"]
timestamp: 2026-09-23T08:10:26.534784+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 3
confidence: 1
---
# Summary

A search_files call was made to locate definitions of read_selection, selection_error, or NOUS_MANAGED_PROVIDER in tool_backend_helpers.py. The search returned 109 total matches but results were truncated, showing unrelated functions resolve_openai_audio_api_key and prefers_gateway instead of the targeted pattern. The API key resolution logic involves scope-aware secret resolution with credential pool fallback for multiplexed turns.

## Facts
- Tool used: search_files
- Searched path: /Users/davec/.hermes/hermes-agent/tools/tool_backend_helpers.py
- Search pattern: def read_selection|def selection_error|NOUS_MANAGED_PROVIDER
- Total match count: 109 (lower bound, results truncated)
- Match format: path-grouped with indented line:content rows
- Displayed matches include resolve_openai_audio_api_key (line 169) and prefers_gateway (line 182), not the searched pattern
- Results truncated; hint suggests using offset=20 or narrowing with file_glob
- resolve_openai_audio_api_key reads VOICE_TOOLS_OPENAI_KEY then OPENAI_API_KEY via resolve_provider_secret with scope-aware credential pool fallback

## Concepts
- secret resolution
- credential pool fallback
- scope-aware API key
- file search

## Files
- `/Users/davec/.hermes/hermes-agent/tools/tool_backend_helpers.py`

_Importance: 3 · Confidence: 1_
