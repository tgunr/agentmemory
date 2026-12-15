---
type: Search
title: Regex search for credentials in file content
description: Searching /Users/davec/.hermes for specific pattern matches
resource: agentmemory://observation/obs_mxnifds2_058bae4fdfa6
tags: ["regex pattern matching", "credential scanning", "gateway testing", "search"]
timestamp: 2026-12-14T16:51:40.034383+00:00
source: agentmemory
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
importance: 4
confidence: 1
---
# Summary

The agent performed a content-based search using a regex pattern likely targeting specific credential formats. The search identified four files within the gateway test directories that contain these patterns.

## Facts
- Pattern used: [0-9]{8,10}:AA[A-Za-z0-9_-]{30,}
- Total matches found: 4
- Matches are located in gateway test files

## Concepts
- regex pattern matching
- credential scanning
- gateway testing

## Files
- `/Users/davec/.hermes/hermes-agent/.kilo/worktrees/foil-mailman/tests/gateway/test_weak_credential_guard.py`
- `/Users/davec/.hermes/hermes-agent/.kilo/worktrees/foil-mailman/tests/gateway/test_telegram_error_redaction.py`
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_weak_credential_guard.py`
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_telegram_error_redaction.py`

_Importance: 4 · Confidence: 1_
