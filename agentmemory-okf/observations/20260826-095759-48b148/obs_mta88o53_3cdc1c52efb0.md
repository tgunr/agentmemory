---
type: CommandRun
title: Shut down ollama/llama processes and verified ports
description: post_tool_call terminal hook output
resource: agentmemory://observation/obs_mta88o53_3cdc1c52efb0
tags: ["process management", "port checking", "ollama", "llm server shutdown", "commandrun"]
timestamp: 2026-08-26T15:06:40.242633+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

Ran a cleanup command to terminate ollama/llama processes (PIDs 85201 and 1345), then verified they were gone, confirmed port 11434 was closed, and confirmed TQ remains up on port 8000. This matters because it confirms the LLM backend was fully stopped while the TQ service on :8000 stayed alive as expected.

## Facts
- Killed PIDs 85201 and 1345 (ollama/llama processes)
- No remaining ollama/llama-server processes found after kill
- TCP port 11434 is closed (ollama no longer listening)
- TCP port 8000 still serving (TQ expected alive, confirmed via /v1/models)
- Command exit code: 0

## Concepts
- process management
- port checking
- ollama
- llm server shutdown

## Files
- `/proc`

_Importance: 5 · Confidence: 1_
