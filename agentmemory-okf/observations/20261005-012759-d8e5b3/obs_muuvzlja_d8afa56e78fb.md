---
type: CommandRun
title: Listed available LLM models and their specifications
description: Python code queried /tmp/tags.json and printed model metadata for a target set
resource: agentmemory://observation/obs_muuvzlja_d8afa56e78fb
tags: ["model inventory", "LLM capabilities", "Ollama model tags", "parameter size", "context length", "tool calling", "commandrun"]
timestamp: 2026-10-05T06:46:34.434367+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

Python code executed via hermes_tools terminal loaded model tags from /tmp/tags.json and filtered against a target set of 11 models. It printed a formatted table with model name, parameter size, context length, and tool-calling capability for 9 available models, providing an inventory of local LLMs suitable for coding and general tasks.

## Facts
- 9 models matched the filter from /tmp/tags.json; ornith:9b and qwen3.5:latest were requested but not found
- gpt-oss:latest: 20.9B params, 131072 ctx, tools=True
- devstral:latest: 23.6B params, 131072 ctx, tools=True
- codestral:latest: 22.2B params, 32768 ctx, tools=False
- qwen3:latest: 8.2B params, 40960 ctx, tools=True
- qwen3:4B: 4.0B params, 262144 ctx, tools=True
- qwen3:1.7b: 2.0B params, 40960 ctx, tools=True
- qwen3-coder:latest: 30.5B params, 262144 ctx, tools=True
- qwen2.5-coder:3b: 3.1B params, 32768 ctx, tools=True
- qwen2.5-coder:1.5b: 1.5B params, 32768 ctx, tools=True
- Script exited with code 0, output 552 bytes

## Concepts
- model inventory
- LLM capabilities
- Ollama model tags
- parameter size
- context length
- tool calling

## Files
- `/tmp/tags.json`

_Importance: 4 · Confidence: 1_
