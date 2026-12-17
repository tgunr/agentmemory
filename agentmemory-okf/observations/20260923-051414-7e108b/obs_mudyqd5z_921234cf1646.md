---
type: CommandRun
title: Search for billing and credits references
description: Grep results from /tmp/kilo_llms.txt
resource: agentmemory://observation/obs_mudyqd5z_921234cf1646
tags: ["credit-based billing", "BYOK (Bring Your Own Key)", "usage-based metering", "managed infrastructure", "commandrun"]
timestamp: 2026-09-23T10:31:17.540619+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 3
confidence: 1
---
# Summary

The user searched the documentation file for keywords related to billing, credits, and invoices. The results outline the credit consumption model, how to top up, and the distinction between Kilo credits and BYOK usage.

## Facts
- Kilo Code uses a credit-based system for AI model usage.
- Users can add credits at app.kilo.ai.
- New accounts receive $5 credits every 30 days until the first payment.
- Usage is measured in whole seconds with no minimum usage charge, but a $5 minimum balance is required to launch a container.
- BYOK (Bring Your Own Key) users pay for cloud compute even if inference is covered by their own keys.
- Kilo Cloud handles managed infrastructure including billing, but DoltHub databases remain user-owned.

## Concepts
- credit-based billing
- BYOK (Bring Your Own Key)
- usage-based metering
- managed infrastructure

## Files
- `/tmp/kilo_llms.txt`

_Importance: 3 · Confidence: 1_
