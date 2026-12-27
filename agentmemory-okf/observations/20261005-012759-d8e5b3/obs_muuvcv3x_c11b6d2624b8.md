---
type: FileRead
title: Read MoA loop runtime helper header
description: First 60 of 1492 lines in /Users/davec/.hermes/hermes-agent/agent/moa_loop.py
resource: agentmemory://observation/obs_muuvcv3x_c11b6d2624b8
tags: ["Mixture of Agents", "MoA runtime", "privacy filter", "PII redaction", "Python regular expressions", "reference-model context", "fileread"]
timestamp: 2026-10-05T06:28:53.753192+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 3
confidence: 1
---
# Summary

A read of the MoA runtime helper returned only its header and privacy-redaction setup. The module supports /moa turns by collecting reference-model context while leaving normal tool calling and turn termination to the agent loop. The key design detail is a layered redaction strategy: central secret redaction plus narrow, delimiter-aware email and phone regexes to avoid corrupting code-review-shaped text.

## Facts
- moa_loop.py is a Python module of Mixture-of-Agents runtime helpers for /moa turns; its docstring says the slash command marks one user turn MoA-enabled while the normal agent loop still owns tool calling and turn termination, and the module gathers reference-model context before each model iteration.
- The file has 1492 lines and is 78334 bytes; this read returned lines 1-60 only and was truncated, with continuation at offset=61.
- It defines moa.privacy_filter modes '', display, and full; this filter handles PII classes left alone by agent.redact, especially emails and formatted phone numbers that can appear in advisor/reference outputs.
- Sensitive secrets and credential shapes are handled by the central redactor agent.redact.redact_sensitive_text, including API-key prefixes, JWTs, private keys, DB connection strings, and E.164 phone numbers; the MoA filter does not reimplement those.
- Advisor/reference outputs can echo PII into labelled reference blocks in the UI, saved MoA trace files, and, in full mode, the guidance block injected into the aggregator prompt, noted as issue #59959.
- _MOA_EMAIL_RE matches standard email addresses. _MOA_PHONE_RE matches only delimited formatted North American numbers: optional +1/1 country code, parenthesized area code or 555-/555. separator, then three digits, a separator, and four digits, with lookarounds preventing leading or trailing word characters, dots, plus signs, or hyphens.
- The phone pattern is intentionally designed not to match undelimited 10-digit runs, dates, times, hex IDs, dotted quads, IPs, SHAs, or versions; international E.164 numbers are already masked by the central redactor.
- _redact_reference_text redacts secrets with the central redactor and then applies MoA PII patterns; force=True makes the privacy filter its own opt-in independent of the global setting.

## Concepts
- Mixture of Agents
- MoA runtime
- privacy filter
- PII redaction
- Python regular expressions
- reference-model context

## Files
- `/Users/davec/.hermes/hermes-agent/agent/moa_loop.py`

_Importance: 3 · Confidence: 1_
