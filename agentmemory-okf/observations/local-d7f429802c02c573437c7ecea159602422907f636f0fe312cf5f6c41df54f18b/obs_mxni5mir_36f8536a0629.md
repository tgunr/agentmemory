---
type: Search
title: Search for patterns in .hermes directory
description: Regex pattern search for credential-like strings
resource: agentmemory://observation/obs_mxni5mir_36f8536a0629
tags: ["regex pattern matching", "credential guarding", "error redaction", "environment backup", "search"]
timestamp: 2026-12-14T16:44:04.803044+00:00
source: agentmemory
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
importance: 4
confidence: 1
---
# Summary

The agent performed a regex search across the .hermes directory to identify files containing specific credential patterns. The search returned several backup environment files and relevant test cases for credential guarding and Telegram error redaction.

## Facts
- Searched directory: /Users/davec/.hermes
- Regex pattern used: [0-9]{8,10}:AA[A-Za-z0-9_-]{30,}
- Found 18 total matches
- Identified multiple .env.bak files and test files related to credential guarding and error redaction

## Concepts
- regex pattern matching
- credential guarding
- error redaction
- environment backup

## Files
- `/Users/davec/.hermes/.env.bak-20261023T122922Z`
- `/Users/davec/.hermes/.env.bak-telegram-20261214-102011`
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_weak_credential_guard.py`
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_telegram_error_redaction.py`

_Importance: 4 · Confidence: 1_
