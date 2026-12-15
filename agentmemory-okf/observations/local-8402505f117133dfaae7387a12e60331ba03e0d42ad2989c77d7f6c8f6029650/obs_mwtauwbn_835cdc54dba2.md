---
type: CommandRun
title: Terminal Command Execution
description: Processing GGUF Models
resource: agentmemory://observation/obs_mwtauwbn_835cdc54dba2
tags: ["GGUF models", "commandrun"]
timestamp: 2026-11-23T13:26:41.697627+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 6
confidence: 0.9
---
# Summary

The terminal command retrieved a list of GGUF models (e.g., "phonon:latest", "qwen3-embedding:latest") from a local API, with no errors. The output includes 44 model versions, including large-scale models like "llama3.2:3b" and small ones like "qwen2.5-coder:1.5b". The command successfully parsed the JSON response and displayed the models.

## Facts
- Command executed: curl -s http://127.0.0.1:11434/api/tags | python3 -c "import sys,json; [print(m['name']) for m in json.load(sys.stdin).get('models',[])]"
- Exit code: 0

## Concepts
- GGUF models

## Files
- `http://127.0.0.1:11434/api/tags`

_Importance: 6 · Confidence: 0.9_
