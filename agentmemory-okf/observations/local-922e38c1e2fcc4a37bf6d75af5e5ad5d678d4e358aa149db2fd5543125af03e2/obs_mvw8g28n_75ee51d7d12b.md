---
type: CommandRun
title: Ollama context window config found
description: Grep of ~/.hermes/config.yaml returned a single matching line
resource: agentmemory://observation/obs_mvw8g28n_75ee51d7d12b
tags: ["Ollama", "ollama_num_ctx", "Hermes configuration", "context window", "commandrun"]
timestamp: 2026-10-31T10:02:46.484344+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 1
confidence: 1
---
# Summary

A terminal search located the Ollama context setting in the Hermes configuration. The value is set to 65536, which likely defines the model context window size. This is a routine configuration check.

## Facts
- Command: cd /Users/davec && grep -n "ollama_num_ctx" ~/.hermes/config.yaml
- Match at line 659: ollama_num_ctx: 65536
- Exit code 0, no error output

## Concepts
- Ollama
- ollama_num_ctx
- Hermes configuration
- context window

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 1 · Confidence: 1_
