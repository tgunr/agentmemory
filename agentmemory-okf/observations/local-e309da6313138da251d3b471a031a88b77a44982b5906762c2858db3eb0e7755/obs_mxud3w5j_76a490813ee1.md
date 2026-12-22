---
type: CommandRun
title: Grep of Hermes error logs reveals repeated 503 provider failures
description: Terminal command searched ~/.hermes/logs/errors.log for provider/quota/rate errors
resource: agentmemory://observation/obs_mxud3w5j_76a490813ee1
tags: ["HTTP 503 Service Unavailable", "provider auto-recovery retry", "LLM API error handling", "streaming failure before delivery", "kilo.ai gateway", "commandrun"]
timestamp: 2026-12-19T11:57:09.127194+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

A terminal grep of the Hermes error log surfaced repeated 503 errors from the Kilo AI gateway for model subquadratic/subq-savant-1.4. The provider is overloaded, triggering auto-recovery retry cycles and streaming failures before delivery. This indicates an external provider availability issue affecting chat completion reliability.

## Facts
- Command: grep -a -E 'provider|kilocode|429|402|503|502|quota|rate' ~/.hermes/logs/errors.log | tail -30
- Task ID: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
- Provider: custom, base_url=https://api.kilo.ai/api/gateway, model=subquadratic/subq-savant-1.4
- Repeated HTTP 503 Service Unavailable errors with message "Service temporarily unavailable. Retry after 5s."
- Errors include openai.InternalServerError and streaming failures before delivery
- Auto-recovery cycles logged (1/5, 2/5) with 5s retry delays in agent.conversation_loop
- Command completed successfully in 298ms, status ok, no error

## Concepts
- HTTP 503 Service Unavailable
- provider auto-recovery retry
- LLM API error handling
- streaming failure before delivery
- kilo.ai gateway

## Files
- `~/.hermes/logs/errors.log`

_Importance: 5 · Confidence: 1_
