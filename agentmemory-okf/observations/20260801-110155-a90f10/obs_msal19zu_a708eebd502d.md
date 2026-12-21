---
type: CommandRun
title: Router autoload returns 400; app starts with 0 model presets
description: Testing autoload endpoint and capturing llama-server startup log
resource: agentmemory://observation/obs_msal19zu_a708eebd502d
tags: ["llama-server router mode", "model preset loading", "models.ini parsing", "autoload 自动加载", "OpenAI-compatible /v1/chat/completions endpoint", "commandrun"]
timestamp: 2026-08-01T16:25:08.823521+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 6
confidence: 1
---
# Summary

Attempted to trigger model autoload through a query parameter on the chat completions endpoint, but the request failed with HTTP 400. Restarting the app server revealed the server enters router mode with zero cached and zero custom presets parsed from models.ini, suggesting a preset parsing/loading problem rather than a router issue.

## Facts
- POST to http://127.0.0.1:8080/v1/chat/completions?autoload=true with model llama3.2:3b returned HTTP 400
- App "Llama" was quit and relaunched via osascript/open -a
- Startup log line: "load_models: Loaded 0 cached model presets"
- Startup log line: "Loaded 0 custom model presets from /Users/davec/Library/Application Support/Llama/models.ini"
- Log shows "Available models (0) (*: custom preset)"
- Log shows "llama_server: starting server in router mode. models will be automatically loaded on-demand"
- Exit code 0; log captured at /tmp/llama-server.log

## Concepts
- llama-server router mode
- model preset loading
- models.ini parsing
- autoload 自动加载
- OpenAI-compatible /v1/chat/completions endpoint

## Files
- `/tmp/llama-server.log`
- `/Users/davec/Library/Application Support/Llama/models.ini`

_Importance: 6 · Confidence: 1_
