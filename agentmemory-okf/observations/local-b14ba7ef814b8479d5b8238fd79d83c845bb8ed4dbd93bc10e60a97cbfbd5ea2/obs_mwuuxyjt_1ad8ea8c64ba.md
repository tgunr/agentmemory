---
type: CommandRun
title: Kilo AI gateway compression via terminal curl
description: POST to kilo.ai chat completions for AgentMemory compression documentation
resource: agentmemory://observation/obs_mwuuxyjt_1ad8ea8c64ba
tags: ["Kilo AI gateway", "AgentMemory compression", "API key from .env", "XML compression output", "commandrun"]
timestamp: 2026-11-24T15:36:43.049234+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

A terminal curl command authenticated with an API key from ~/.hermes/.env called the Kilo AI gateway to compress an observation about AgentMemory compression failures. The gateway returned valid XML documenting that the root cause was an incorrect Kilo gateway model configuration and that a configuration fix needs documentation. The request completed successfully with HTTP 200 and minimal token cost.

## Facts
- Terminal command extracted KILOCODE_API_KEY from ~/.hermes/.env and called https://api.kilo.ai/api/gateway/v1/chat/completions
- Request used model kilo-auto/small, routed to google/gemma-4-26b-a4b-it, with system prompt enforcing XML-only compression output
- Response status ok, HTTP 200 in 2.451716s, total command duration 14963ms, exit code 0
- LLM returned valid compression XML with summary and key_points about AgentMemory compression failures caused by incorrect Kilo gateway model configuration
- Usage: 92 prompt tokens, 75 completion tokens, 167 total, cost $0.000058

## Concepts
- Kilo AI gateway
- AgentMemory compression
- API key from .env
- XML compression output

## Files
- `~/.hermes/.env`

_Importance: 4 · Confidence: 1_
