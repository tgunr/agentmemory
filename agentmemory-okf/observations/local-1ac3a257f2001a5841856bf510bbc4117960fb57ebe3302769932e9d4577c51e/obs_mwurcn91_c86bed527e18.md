---
type: Search
title: Grepped agent.log for BYOK model permission errors
description: Repeated 403 byok_error: model not available in subscription tier
resource: agentmemory://observation/obs_mwurcn91_c86bed527e18
tags: ["BYOK", "HTTP 403", "model permission error", "subscription tier restriction", "smart approvals escalation", "title generation fallback", "log analysis", "search"]
timestamp: 2026-11-24T13:56:09.781643+00:00
source: agentmemory
session_id: local-1ac3a257f2001a5841856bf510bbc4117960fb57ebe3302769932e9d4577c51e
importance: 5
confidence: 1
---
# Summary

A grep of the Hermes agent log surfaced a recurring 403 byok_error stating the API key lacks permission for the model because it is not available in the subscription tier. The error affects both the title generator and the smart-approvals LLM call, with the approvals path logging failures after 1.7s–3.0s and escalating. This indicates a misconfigured model selection or insufficient API key tier rather than a network fault.

## Facts
- Command: grep -rin "not available in your subscription tier|does not have permission to access this model" /Users/davec/.hermes/logs/agent.log | head -40
- Many hits with "Error code: 403" and "error_type: 'byok_error'"
- Message: "[BYOK] Your API key does not have permission to access this model. Please check your API key permissions. Provider message: This model is not available in your subscription tier"
- Failures come from two call sites: agent.title_generator (WARNING "Title generation failed") and tools.approval ("Smart approvals: LLM call failed after 1.7s/3.0s ... escalating")
- Log line numbers seen: 3117, 3572, 3986, 4112, 4451, 5431 (07:02–07:54 UTC timestamps on 2026-11-24); output truncated after line 5432 ERROR agent.chat_completi...
- The same BYOK 403 recurs over ~52 minutes, so it is a persistent config/entitlement issue, not a transient blip

## Concepts
- BYOK
- HTTP 403
- model permission error
- subscription tier restriction
- smart approvals escalation
- title generation fallback
- log analysis

## Files
- `/Users/davec/.hermes/logs/agent.log`

_Importance: 5 · Confidence: 1_
