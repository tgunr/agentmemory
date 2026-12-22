---
type: CommandRun
title: Ollama qwen3:14b model health check via curl
description: Terminal command to verify local LLM endpoint responds correctly
resource: agentmemory://observation/obs_mwuqbi9g_234ce20d0cd0
tags: ["Ollama", "LLM inference", "API health check", "qwen3:14b", "本地大语言模型", "commandrun"]
timestamp: 2026-11-24T13:27:17.044629+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to test the locally running Ollama instance at port 11434. The qwen3:14b model was prompted to reply with only "OK" and successfully returned that exact response, confirming the LLM endpoint is functional and responsive.

## Facts
- Command: curl to http://127.0.0.1:11434/api/generate with model qwen3:14b, prompt "Reply with only the word: OK", stream disabled
- Duration: 139698 ms (approximately 140 seconds)
- Exit code: 0, no error
- Model response: "OK"
- Tool call ID: toolu_vrtx_018cZVLsMB53n1RE9dEQgyVY
- Task ID: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650

## Concepts
- Ollama
- LLM inference
- API health check
- qwen3:14b
- 本地大语言模型

## Files
- `none`

_Importance: 3 · Confidence: 1_
