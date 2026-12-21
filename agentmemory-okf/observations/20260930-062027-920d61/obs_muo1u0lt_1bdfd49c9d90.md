---
type: FileRead
title: Read MoA runtime helper module moa_loop.py
description: /Users/davec/.hermes/hermes-agent/agent/moa_loop.py
resource: agentmemory://observation/obs_muo1u0lt_1bdfd49c9d90
tags: ["Mixture-of-Agents", "PII redaction", "privacy filter", "filtro de privacidade", "fileread"]
timestamp: 2026-09-30T11:55:48.364495+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

Read the first portion of moa_loop.py, which provides MoA runtime helpers including privacy filtering for reference model outputs. The module redacts PII (emails and delimited phone numbers) from advisor outputs before they appear in UI blocks, trace files, or aggregator prompts, complementing the central secret redactor.

## Facts
- File implements Mixture-of-Agents runtime helpers for /moa turns
- Contains _redact_reference_text which chains agent.redact.redact_sensitive_text with MoA-specific email and phone regex patterns
- MoA email pattern: \\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}\\b
- MoA phone pattern requires explicit delimiters to avoid matching dates, IPs, SHAs, versions
- Imports include agent.auxiliary_client.call_llm, agent.moa_alternation, agent.transports, agent.usage_pricing.CanonicalUsage
- Uses ThreadPoolExecutor and futures.wait for concurrent reference model calls

## Concepts
- Mixture-of-Agents
- PII redaction
- privacy filter
- filtro de privacidade

## Files
- `/Users/davec/.hermes/hermes-agent/agent/moa_loop.py`

_Importance: 5 · Confidence: 1_
