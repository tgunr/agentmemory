---
type: Error
title: Search failed: llama_cpp server app.py not found
description: Path does not exist at expected venv location
resource: agentmemory://observation/obs_mtg5sshn_f36ad8e2bd15
tags: ["llama_cpp server", "response_format", "json_schema", "error"]
timestamp: 2026-08-30T18:44:58.041474+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 2
confidence: 1
---
# Summary

A search for structured output / response format handling in the installed llama_cpp server module failed because the file path does not exist. The venv location or package version may differ from expected.

## Facts
- Searched /home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/server/app.py
- Pattern queried: response_format|class ResponseFormat|json_schema|json_object|Literal\[
- Result: Path not found

## Concepts
- llama_cpp server
- response_format
- json_schema

## Files
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/server/app.py`

_Importance: 2 · Confidence: 1_
