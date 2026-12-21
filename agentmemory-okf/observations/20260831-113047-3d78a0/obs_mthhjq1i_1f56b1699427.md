---
type: Error
title: Memory write blocked by hermes_env threat pattern
description: post_tool_call hook for memory tool
resource: agentmemory://observation/obs_mthhjq1i_1f56b1699427
tags: ["threat detection", "memory exfiltration prevention", "prompt injection", "API key management", "error"]
timestamp: 2026-08-31T17:01:36.530178+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

A post_tool_call memory write action was rejected because the content matched the 'hermes_env' threat pattern. The system prevents storing environment file paths or API key material in memory to block exfiltration and prompt injection. The attempted entry contained Abacus.ai API configuration including key location, endpoint, authentication header, and project names.

## Facts
- Memory "add" action was blocked; output success=false
- Threat pattern matched: 'hermes_env'
- Blocked content referenced ~/.hermes/.env ABACUS_API_KEY with s2_ prefix
- Abacus.ai endpoint: https://api.abacus.ai/api/v1/, auth header 'apiKey: KEY'
- Projects mentioned: "AI Vault", "chatllm-teams" (CHAT_LLM)
- System blocks memory entries that could inject into system prompt or exfiltrate secrets

## Concepts
- threat detection
- memory exfiltration prevention
- prompt injection
- API key management

## Files
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
