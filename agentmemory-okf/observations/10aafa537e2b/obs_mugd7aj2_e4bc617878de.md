---
type: FileRead
title: Read first 50 lines of moa_loop.py (1481 total lines)
description: /Users/davec/.hermes/hermes-agent/agent/moa_loop.py, 77870 bytes, truncated at line 50
resource: agentmemory://observation/obs_mugd7aj2_e4bc617878de
tags: ["Mixture-of-Agents runtime", "PII privacy filter regex", "agent.moa_loop", "fileread"]
timestamp: 2026-09-25T02:51:54.251968+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

Read the first 50 lines of moa_loop.py, a 1481-line Mixture-of-Agents runtime module. The visible portion establishes privacy filter regexes for email and phone PII in reference-model outputs, alongside imports from core agent modules. The read was truncated and more content remains at offset 51 onward.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/agent/moa_loop.py
- Total lines: 1481; file size: 77870 bytes; read was truncated at offset 50
- Module provides Mixture-of-Agents runtime helpers for /moa turns
- Imports include contextlib, functools, hashlib, json, logging, re, threading, time, ThreadPoolExecutor, dataclasses, SimpleNamespace
- Imports from agent modules: auxiliary_client, message_content, moa_alternation, transports, usage_pricing
- Defines _MOA_EMAIL_RE and _MOA_PHONE_RE privacy filter regexes for MoA advisor outputs
- Phone pattern requires explicit delimiters to avoid mangling line numbers, dates, SHAs, IPs, versions
- Central redactor agent.redact.redact_sensitive_text handles secret/credential shapes; MoA filter covers PII classes left alone (emails, formatted phones)

## Concepts
- Mixture-of-Agents runtime
- PII privacy filter regex
- agent.moa_loop

## Files
- `/Users/davec/.hermes/hermes-agent/agent/moa_loop.py`

_Importance: 3 · Confidence: 1_
