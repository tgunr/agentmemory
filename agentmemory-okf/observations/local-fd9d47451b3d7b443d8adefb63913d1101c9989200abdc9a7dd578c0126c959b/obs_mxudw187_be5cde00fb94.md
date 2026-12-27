---
type: CommandRun
title: Benchmark qwen3:1.7b with memory compression prompt
description: Local Ollama generation metrics
resource: agentmemory://observation/obs_mxudw187_be5cde00fb94
tags: ["Ollama", "local LLM inference", "token generation benchmark", "commandrun"]
timestamp: 2026-12-19T12:19:02.071948+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A local Ollama benchmark ran successfully for qwen3:1.7b using a short memory-compression prompt. It completed without error and reported low throughput of 0.95 tokens per second, with 23 prompt evaluation tokens and a 0.1 second model load time.

## Facts
- Command queried http://localhost:11434/api/generate with model qwen3:1.7b
- Prompt was "Write two sentences about memory compression."
- Generation used stream=false, think=false, and num_predict=80
- Result was 0.95 tok/s with 23 prompt eval tokens and 0.1s load time
- Tool execution took 47988 ms and exited with code 0

## Concepts
- Ollama
- local LLM inference
- token generation benchmark

_Importance: 4 · Confidence: 1_
