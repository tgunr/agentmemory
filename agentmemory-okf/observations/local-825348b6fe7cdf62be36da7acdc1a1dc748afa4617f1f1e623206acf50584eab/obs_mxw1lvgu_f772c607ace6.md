---
type: FileRead
title: Read test_ollama_api_key_1276.py Ollama API key tests
description: Tool read_file returned full file content (60 lines, 2142 bytes)
resource: agentmemory://observation/obs_mxw1lvgu_f772c607ace6
tags: ["Ollama API key bearer authentication", "provider config api_key_source", "secret redaction in error messages", "provider-specific API key isolation", "fileread"]
timestamp: 2026-12-20T16:10:45.006883+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

Read a test file verifying that OLLAMA_API_KEY is sent as Authorization: Bearer to the ollama provider while OPENAI_COMPATIBLE_API_KEY is never leaked to Ollama. The tests assert header behavior, config key source mapping, vendor-specific key isolation, and secret redaction in error output.

## Facts
- File path: /Users/davec/Work/freefall/tests/test_ollama_api_key_1276.py
- Tests cover OLLAMA_API_KEY reaching ollama vendor as Bearer authorization header
- OPENAI_COMPATIBLE_API_KEY must never be sent to Ollama; each key goes only to its own vendor
- Test functions: test_ollama_api_key_is_sent_as_bearer, test_a_key_for_another_server_never_goes_to_ollama, test_stock_ollama_sends_no_key, test_ollamas_key_goes_to_ollama_only, test_ollama_still_needs_no_key_and_errors_hide_it
- Config().api_key_source("ollama") returns "OLLAMA_API_KEY" or None; _key_vendor returns None for ollama spec
- Redaction hides real key values in error messages ([REDACTED_SECRET] in headers)
- Related tests exist in test_providers.py, test_doctor_local_servers.py, test_redact.py from public #1283 and #1285

## Concepts
- Ollama API key bearer authentication
- provider config api_key_source
- secret redaction in error messages
- provider-specific API key isolation

## Files
- `/Users/davec/Work/freefall/tests/test_ollama_api_key_1276.py`

_Importance: 3 · Confidence: 1_
