---
type: FileRead
title: Read Usage & Billing docs from kilo_llms.txt
description: Read lines 29502-29561 of 32738 from /tmp/kilo_llms.txt
resource: agentmemory://observation/obs_mudyqw8m_d82b9c4fdf3a
tags: ["Usage & Billing", "microdollar precision", "balance management", "BYOK requests", "HTTP 402 insufficient balance", "organization shared balance", "fileread"]
timestamp: 2026-09-23T10:31:42.259327+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 2
confidence: 1
---
# Summary

Read a section of the Kilo AI Gateway documentation file at /tmp/kilo_llms.txt covering Usage & Billing. The content explains microdollar-precision cost tracking, the four-step billing flow, free/BYOK models, balance management for individual and organization accounts, and the HTTP 402 insufficient balance response. The read was truncated and more content remains at offset 29562.

## Facts
- Kilo AI Gateway tracks usage with microdollar precision (1 USD = 1,000,000 microdollars)
- Billing flow: balance check, request execution, usage tracking, atomic balance update
- Cost factors: input tokens, output tokens, cache write tokens, cache hit tokens
- Free models tagged :free have zero cost but usage is tracked
- BYOK requests cost $0 on Kilo's side; user pays provider directly
- 5% payment-processing fee applies when purchasing Kilo credits; $1 credit funds $1 of usage
- Insufficient balance returns HTTP 402 with buyCreditsUrl metadata
- Organization accounts support shared balance, per-user daily limits, and auto top-up
- File is 1,409,995 bytes, 32,738 total lines, read was truncated

## Concepts
- Usage & Billing
- microdollar precision
- balance management
- BYOK requests
- HTTP 402 insufficient balance
- organization shared balance

## Files
- `/tmp/kilo_llms.txt`

_Importance: 2 · Confidence: 1_
