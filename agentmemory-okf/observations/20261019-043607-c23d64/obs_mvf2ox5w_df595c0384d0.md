---
type: CommandRun
title: Check running Ollama servers and listening ports
description: Listed ollama serve and llama-server processes, plus listening TCP ports
resource: agentmemory://observation/obs_mvf2ox5w_df595c0384d0
tags: ["Ollama local inference server", "llama-server process inspection", "port listening check (lsof)", "multimodal model (mmproj)", "context window / context-shift", "commandrun"]
timestamp: 2026-10-19T09:49:37.122654+00:00
source: agentmemory
session_id: 20261019_043607_c23d64
importance: 4
confidence: 1
---
# Summary

Investigated the local machine to identify which Ollama-related servers are running, excluding the Hermes gateway integration. Found the main ollama serve daemon bound to port 11434 and a spawned llama-server worker on a private port 60835, serving a local model from /Volumes/AI/ollama with multimodal support and a 262144-token context. This clarifies the local inference architecture and confirms no other services occupy ports 8000/8080.

## Facts
- ollama serve is running as PID 78187 (PPID 1), binary /usr/local/bin/ollama serve
- Child process PID 78197 (PPID 78187) runs /Applications/Ollama.app/Contents/Resources/llama-server
- llama-server model blob: /Volumes/AI/ollama/.ollama/models/blobs/sha256-c17d4cc43cbb8e5a46659036c59fcfbf2474e6b6302bdeb1809c1bf2cc41b21e
- llama-server listening on 127.0.0.1 port 60835 with --no-webui --offline -c 262144 -np 1, chat template chatml, flash-attn auto, batch/ubatch 512, --context-shift --keep 4
- Multimodal projection file (--mmproj): /Volumes/AI/ollama/.ollama/models/blobs/sha256-b59e815479b7e5f0665bd29e6784c104a368092bcbc63120148c606f9276ab8e
- ollama listening on IPv6 TCP *:11434 (LISTEN), user davec, PID 78187
- No processes or listeners matched ports 8000 or 8080
- Command exit code 0, no error

## Concepts
- Ollama local inference server
- llama-server process inspection
- port listening check (lsof)
- multimodal model (mmproj)
- context window / context-shift

## Files
- `/usr/local/bin/ollama`
- `/Applications/Ollama.app/Contents/Resources/llama-server`
- `/Volumes/AI/ollama/.ollama/models/blobs/sha256-c17d4cc43cbb8e5a46659036c59fcfbf2474e6b6302bdeb1809c1bf2cc41b21e`
- `/Volumes/AI/ollama/.ollama/models/blobs/sha256-b59e815479b7e5f0665bd29e6784c104a368092bcbc63120148c606f9276ab8e`

_Importance: 4 · Confidence: 1_
