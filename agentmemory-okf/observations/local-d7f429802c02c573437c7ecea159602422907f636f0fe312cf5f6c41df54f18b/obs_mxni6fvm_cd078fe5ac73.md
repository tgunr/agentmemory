---
type: Search
title: Search for credential-like patterns in .hermes directory
description: Regex search for potential tokens or secrets
resource: agentmemory://observation/obs_mxni6fvm_cd078fe5ac73
tags: ["regex search", "credential scanning", "secret detection", "search"]
timestamp: 2026-12-14T16:44:42.850868+00:00
source: agentmemory
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
importance: 4
confidence: 1
---
# Summary

The agent performed a regex search across the .hermes directory to identify patterns resembling credentials or tokens. While 18 matches were found, several files were omitted from the output due to security filtering.

## Facts
- Pattern used: [0-9]{8,10}:AA[A-Za-z0-9_-]{30,}
- Total matches found: 18
- Matches found in /Users/davec/.hermes/webui/sessions/7fdc3902cca3.json
- Matches found in /Users/davec/.hermes/hermes-agent/tests/gateway/test_weak_credential_guard.py
- Matches found in /Users/davec/.hermes/hermes-agent/tests/gateway/test_telegram_error_redaction.py

## Concepts
- regex search
- credential scanning
- secret detection

## Files
- `/Users/davec/.hermes/webui/sessions/7fdc3902cca3.json`
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_weak_credential_guard.py`
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_telegram_error_redaction.py`

_Importance: 4 · Confidence: 1_
