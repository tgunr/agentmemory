---
type: CommandRun
title: Extracted Kilo AI Gateway Usage & Billing docs from HTML
description: Ran python3 /tmp/strip.py < /tmp/usage-billing.html
resource: agentmemory://observation/obs_mtlp1b52_c5d25c844b19
tags: ["Kilo AI Gateway Usage & Billing", "microdollar precision billing", "balance management", "model allow lists", "HTML text extraction", "API billing", "commandrun"]
timestamp: 2026-09-03T15:42:19.042602+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 4
confidence: 1
---
# Summary

A strip.py script processed /tmp/usage-billing.html to extract plain-text documentation about the Kilo AI Gateway's usage and billing system. The content details microdollar-precision cost tracking, the request billing flow, balance management for individual and organization accounts, HTTP 402/403 error handling, allow list policies with wildcards, and data collection controls. This captures reference documentation for gateway billing and organizational cost controls.

## Facts
- Command executed: python3 /tmp/strip.py < /tmp/usage-billing.html
- Source file: /tmp/usage-billing.html (Kilo Code documentation HTML)
- Processing script: /tmp/strip.py extracted readable text from the HTML
- Kilo AI Gateway tracks usage with microdollar precision (1 USD = 1,000,000 microdollars)
- Billing flow: balance check, request execution, usage tracking, atomic balance update
- HTTP 402 returned when balance reaches zero for paid models; HTTP 403 for models not on organization allow list
- 5% payment-processing fee applies when purchasing Kilo credits; $1 purchased funds $1 of usage
- Free models tagged :free have zero cost; BYOK requests cost $0 on Kilo's side
- Organization accounts support shared balance, per-user daily limits, auto top-up, minimum balance alerts
- Model and provider allow lists support exact matches and wildcard patterns (e.g., anthropic/*, openai/gpt-5.2)
- Data collection controls can be set to allow or deny for organization members

## Concepts
- Kilo AI Gateway Usage & Billing
- microdollar precision billing
- balance management
- model allow lists
- HTML text extraction
- API billing

## Files
- `/tmp/usage-billing.html`
- `/tmp/strip.py`

_Importance: 4 · Confidence: 1_
