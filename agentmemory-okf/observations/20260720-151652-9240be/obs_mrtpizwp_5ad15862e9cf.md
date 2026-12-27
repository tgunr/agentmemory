---
type: CommandRun
title: Benchmark llama3.2:3b full-prompt fact extraction latency
description: Realistic ~2800-token semantic-tier prompt via Ollama chat completions
resource: agentmemory://observation/obs_mrtpizwp_5ad15862e9cf
tags: ["LLM benchmarking", "Ollama local inference", "semantic tier latency", "commandrun"]
timestamp: 2026-07-20T20:58:49.027135+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

Ran a realistic end-to-end benchmark of the semantic tier's fact-extraction prompt against llama3.2:3b. The model completed in 34.9s producing 3776 chars of fact output, establishing baseline latency for full prompts.

## Facts
- Model: llama3.2:3b on local Ollama (127.0.0.1:11434)
- Elapsed: 34.9s for full prompt
- Output size: 3776 chars
- Prompt includes system instruction "Extract facts as <fact confidence=\"0.8\">X</fact>."
- max_tokens=800, stream=False, timeout 200s

## Concepts
- LLM benchmarking
- Ollama local inference
- semantic tier latency

## Files
- `/tmp/sem_prompt.txt`

_Importance: 4 · Confidence: 1_
