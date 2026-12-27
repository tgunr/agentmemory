---
type: file_edit
title: Add llamacpp provider to Hermes config
description: Patch applied to /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_msaklstk_28b1a3643f4f
tags: ["YAML configuration", "LLM provider", "llama.cpp", "file_edit"]
timestamp: 2026-08-01T16:13:06.716174+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

A patch inserted a llamacpp LLM provider block into the Hermes configuration, registering a local llama.cpp API endpoint at http://127.0.0.1:8080/v1 with the llama3.2:3b model alongside the existing Apple FM provider. The change passed linting successfully.

## Facts
- Added a new "llamacpp" provider section after the existing "apple-fm" provider in the YAML config
- llamacpp config: api=http://127.0.0.1:8080/v1, api_key=not-needed, default_model=llama3.2:3b, discover_models=false, name=llama.cpp, models=[llama3.2:3b]
- lint status: ok
- Warning: config.yaml was previously read with offset/limit pagination (partial view); full file re-read recommended before overwriting

## Concepts
- YAML configuration
- LLM provider
- llama.cpp

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
