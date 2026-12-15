---
type: Error
title: Failed to start background model pull
description: Terminal command rejected due to shell-level backgrounding
resource: agentmemory://observation/obs_muygdh87_5c1f41c9a07f
tags: ["background process management", "ollama model pull", "process tracking", "error"]
timestamp: 2026-10-07T18:40:32.885109+00:00
source: agentmemory
session_id: 0f34d0593386
importance: 3
confidence: 1
---
# Summary

The attempt to pull LLM weights in the background failed because the command used nohup and shell redirection. The terminal tool requires background processes to be managed via its own API parameters rather than shell-level backgrounding to ensure process tracking.

## Facts
- Attempted to pull 'llama3.2:3b' and 'qwen3-embedding' using nohup and shell redirection.
- Command failed because it used shell-level background wrappers (nohup/&).
- The terminal tool requires commands to be sent without wrappers, using the tool's built-in background=true parameter instead.

## Concepts
- background process management
- ollama model pull
- process tracking

## Files
- `/tmp/ollama-pull.log`

_Importance: 3 · Confidence: 1_
