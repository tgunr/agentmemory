---
type: CommandRun
title: Ollama port 11434 listener present but loopback API request timed out
description: Diagnostic terminal command checking lsof/ps and curling http://127.0.0.1:11434/api/tags; exited 28 after timeout
resource: agentmemory://observation/obs_mxk1578e_ec8e4dcf02a7
tags: ["Ollama server", "llama-server", "HTTP API timeout", "port 11434", "process inspection", "commandrun"]
timestamp: 2026-12-12T06:24:32.990554+00:00
source: agentmemory
session_id: local-bfcf2f1306cbc65a0b5400b45e32b6b84fab5a90dcbf640a80db9681cb7db9f4
importance: 4
confidence: 1
---
# Summary

A diagnostic command confirmed that an Ollama/llama-server process was listening on port 11434 but the local HTTP API endpoint hung until the client timeout. This suggests the server process is alive but unresponsive or overloaded, which would break local model inference and API calls.

## Facts
- lsof shows ollama PID 1952 listening on TCP *:11434 (IPv6), with an smbfs warning about /Volumes/.timemachine mount.
- ps shows llama-server PID 14285 running model blob /Volumes/AI/ollama/.ollama/models/blobs/sha256-c17d4cc43cbb8e5a46659036c59fcfbf2474e6b6302bdeb1809c1bf2cc41b21e with a port argument, and an ollama run process PID 14279 for model satgeze/gemma4-12b-uncensored-1.5m:latest.
- curl to http://127.0.0.1:11434/api/tags returned HTTP code 000 after 20.074064s with 0 bytes downloaded, indicating the API did not respond.
- Command exit code was 28 (Operation timed out) after the 20s curl timeout.

## Concepts
- Ollama server
- llama-server
- HTTP API timeout
- port 11434
- process inspection

## Files
- `/usr/local/bin/ollama`
- `/Applications/Ollama.app/Contents/Resources/llama-server`
- `/Volumes/AI/ollama/.ollama/models/blobs/sha256-c17d4cc43cbb8e5a46659036c59fcfbf2474e6b6302bdeb1809c1bf2cc41b21e`

_Importance: 4 · Confidence: 1_
