---
type: CommandRun
title: Verified GGUF blob header and llama-server version
description: post_tool_call diagnostic of an Ollama model blob and local llama-server build
resource: agentmemory://observation/obs_msakkbou_270b328996be
tags: ["GGUF format", "llama-server", "Ollama model blobs", "binary header inspection", "commandrun"]
timestamp: 2026-08-01T16:11:57.864325+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 2
confidence: 1
---
# Summary

Ran a terminal diagnostic on an Ollama model blob, confirming it begins with a GGUF header and checking the local llama-server build. The blob shows GGUF magic/version 3 and a tensor-count prefix of 255 in the first 16 bytes, while llama-server is v10050 built for Darwin arm64. Exit code 0 indicates the checks completed successfully.

## Facts
- Inspected ~/.ollama/models/blobs/sha256-dde5aa3fc5ffc17176b5e8bdc82f587b24b2678c6c66101bf7da77af9f7ccdff with xxd -l 16; first bytes are 4747 5546 (GGUF), followed by 03000000 (GGUF version 3) and ff000000 00000000 (tensor-count prefix indicating 255).
- llama-server --version reports version 10050 (b15ca938a), built with AppleClang 21.0.0.21000099 for Darwin arm64.
- The terminal command exited with code 0 and no error output.

## Concepts
- GGUF format
- llama-server
- Ollama model blobs
- binary header inspection

## Files
- `~/.ollama/models/blobs/sha256-dde5aa3fc5ffc17176b5e8bdc82f587b24b2678c6c66101bf7da77af9f7ccdff`

_Importance: 2 · Confidence: 1_
