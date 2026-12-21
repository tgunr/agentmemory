---
type: CommandRun
title: Ollama server status check via terminal
description: Ran tail on /tmp/ollama.log and checked listening ports
resource: agentmemory://observation/obs_mwupplqa_cad0d87392db
tags: ["Ollama LLM server", "GPU acceleration", "Apple M4", "servidor Ollama", "commandrun"]
timestamp: 2026-11-24T13:10:15.106237+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic command to inspect Ollama server logs and listening ports. The output confirms the Ollama server is running on 192.168.88.7:11434 with Apple M4 GPU acceleration, 25 GiB VRAM, and a default context length of 32768. Cloud mode is disabled and 422 model blobs are present.

## Facts
- Ollama server version 0.40.10 listening on 192.168.88.7:11434
- Apple M4 GPU detected with 25.0 GiB total/available VRAM, Metal compute library
- VRAM-based default context length set to 32768
- Ollama cloud disabled (OLLAMA_NO_CLOUD: true)
- 422 total model blobs, 0 unused blobs removed
- Command exit code 0, no error

## Concepts
- Ollama LLM server
- GPU acceleration
- Apple M4
- servidor Ollama

## Files
- `/tmp/ollama.log`

_Importance: 5 · Confidence: 1_
