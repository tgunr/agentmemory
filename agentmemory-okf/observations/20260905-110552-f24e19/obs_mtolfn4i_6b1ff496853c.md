---
type: Error
title: Command execution blocked by safety parser
description: Attempted to compare Hugging Face cache blobs via complex one-liner
resource: agentmemory://observation/obs_mtolfn4i_6b1ff496853c
tags: ["command execution blocklist", "Hugging Face cache management", "shell command parsing", "error"]
timestamp: 2026-09-05T16:24:47.819722+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

The agent attempted to run a complex shell pipeline to compare shared and local Hugging Face model blobs for Qwen3.5-4B-MLX-4bit. The command triggered a security block for being an oversized one-liner, requiring the agent to switch to executing the saved script file instead.

## Facts
- Command was rejected due to being an oversized/unparseable inline payload (hardline blocklist).
- The blocked script was saved to /Users/davec/.hermes/cache/blocked-scripts/blocked-1788625487-2781cf62.sh
- Recovery method requires executing the saved script via bash rather than retrying the inline command.

## Concepts
- command execution blocklist
- Hugging Face cache management
- shell command parsing

## Files
- `/Users/davec/.hermes/cache/blocked-scripts/blocked-1788625487-2781cf62.sh`

_Importance: 3 · Confidence: 1_
