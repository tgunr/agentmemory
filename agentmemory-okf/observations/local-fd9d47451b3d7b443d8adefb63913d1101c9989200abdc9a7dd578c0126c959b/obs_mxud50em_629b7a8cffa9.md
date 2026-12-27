---
type: CommandRun
title: Agentmemory compression retry log and source check
description: Diagnosed why a post_tool_call observation was retained for compression retry
resource: agentmemory://observation/obs_mxud50em_629b7a8cffa9
tags: ["agentmemory compression", "observation retention retry", "LLM compression", "terminal log debugging", "local LLM API check", "commandrun"]
timestamp: 2026-12-19T11:58:01.294464+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal diagnostic inspected agentmemory logs and source after an observation was retained for compression retry. It identified the warning source in compress.ts and also checked a local qwen3:8b completion endpoint, though the captured output showed no API response.

## Facts
- The command searched the newest /home/davec/data/agentmemory/compose-state/*/agentmemory-3111/logs/agentmemory.log and grep'd /opt/mcp/agentmemory/src for retained-for-compression-retry messages.
- Logs showed observation obs_mxud25qb_6d6af36f2e9e captured with hook post_tool_call and compress llm for session local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b, then warned Observation retained for compression retry.
- An earlier log entry also showed observation obs_mxud238e_1087b33a4d19 retained for compression retry in session local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755.
- Source grep found /opt/mcp/agentmemory/src/functions/compress.ts line 220 calling logger.warn("Observation retained for compression retry", { observationId, sessionId }).
- A curl POST to http://localhost:11434/v1/chat/completions with model qwen3:8b and max_tokens 5 was included as a local LLM check, but no response body appeared in the captured output.

## Concepts
- agentmemory compression
- observation retention retry
- LLM compression
- terminal log debugging
- local LLM API check

## Files
- `/opt/mcp/agentmemory/src/functions/compress.ts`

_Importance: 5 · Confidence: 1_
