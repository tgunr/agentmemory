---
type: CommandRun
title: Checked Ollama API tags and local model list
description: Diagnostics on localhost and mini.local Ollama endpoints with model inventory output
resource: agentmemory://observation/obs_muuvqmiv_ea102766d176
tags: ["Ollama", "/api/tags endpoint", "local model registry", "plain HTTP security flag", "terminal diagnostics", "commandrun"]
timestamp: 2026-10-05T06:39:35.812110+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 3
confidence: 1
---
# Summary

Diagnostics checked two local Ollama /api/tags endpoints and listed installed models. The tag endpoints returned no output while ollama list succeeded, suggesting the endpoints may not be responding or returned empty data, but the local model inventory is available.

## Facts
- Terminal command exited with code 0.
- curl -s -m 5 http://localhost:11434/api/tags produced no visible output before the first separator.
- curl -s -m 5 http://mini.local:11434/api/tags produced no visible output before the second separator.
- ollama list succeeded and displayed 14 local models, output limited by head -15, including nimble:latest 9.5 GB, hhao/qwen2.5-coder-tools:0.5b 994 MB, Qwen3-30B-A3B Q4_K_M 18 GB, Qwen3.8-27B Q4_K_M 17 GB, HammerAI/mn-mag-mell-r1 7.5 GB, gpt-oss:latest 13 GB, goonsai/qwen2.5-3B 6.2 GB, gemma3:latest 3.3 GB, gemma3:4B 3.3 GB, gemma3:270m 291 MB, gemma2:latest 5.4 GB, gemma:latest 5.0 GB, gemma:2b-instruct-q4_K_S 1.7 GB, and fluffy/llama-3.1-8b-stheno-v3.4:q5_K_M 5.7 GB.
- Security scan flagged the plain HTTP internal URLs as HIGH risk and the command was auto-approved by smart approval.

## Concepts
- Ollama
- /api/tags endpoint
- local model registry
- plain HTTP security flag
- terminal diagnostics

_Importance: 3 · Confidence: 1_
