---
type: discovery
title: Ollama context window repeatedly clamped to 65536 in agent logs
description: Searched ~/.hermes/logs for 65536/65,536 references
resource: agentmemory://observation/obs_mvw8fefq_7150faf0dcb3
tags: ["Ollama num_ctx clamping", "compressor window", "preflight compression", "上下文窗口限制", "discovery"]
timestamp: 2026-10-31T10:02:15.635628+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 5
confidence: 1
---
# Summary

A grep of the Hermes agent logs revealed that the compressor window is repeatedly being clamped from much larger Ollama num_ctx values (1,000,000 or 256,000) down to 65,536. Preflight and Pre-API compression triggers fire when token counts exceed the 32,768 threshold against a 65,536 context, indicating the effective context ceiling is 65536 despite larger model capabilities.

## Facts
- agent.log lines 600, 656, 730, 1092, 3598, 3986, 4051, 4095 show compressor window clamped from Ollama num_ctx 1000000 -> 65536
- agent.log lines 3090, 3094, 3156 show compressor window clamped from Ollama num_ctx 256000 -> 65536
- agent.log line 3365: Preflight compression ~53,606 tokens >= 32,768 threshold (model kilo-auto/efficient, ctx 65,536)
- agent.log line 3765: Pre-API compression ~38,519 request tokens >= 32,768 threshold (context=65,536, attempt=1/3)
- Log entries span 2026-10-30 18:17 to 2026-10-31 04:58

## Concepts
- Ollama num_ctx clamping
- compressor window
- preflight compression
- 上下文窗口限制

## Files
- `/Users/davec/.hermes/logs/agent.log`

_Importance: 5 · Confidence: 1_
