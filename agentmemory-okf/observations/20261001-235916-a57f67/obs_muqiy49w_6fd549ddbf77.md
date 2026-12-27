---
type: Search
title: Search for API request dump functions in Python files
description: Searched hermes-agent codebase for dump_request patterns
resource: agentmemory://observation/obs_muqiy49w_6fd549ddbf77
tags: ["API request dumping", "debug logging", "provider 4xx error handling", "search"]
timestamp: 2026-10-02T05:30:25.698081+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

A file search across Python files in /Users/davec/.hermes/hermes-agent located the dump_api_request_debug helper in agent_runtime_helpers.py, which extracts and logs API request bodies (minus transport keys) to debug provider 4xx errors. A corresponding test exists in test_run_agent_codex_responses.py. Results were truncated, indicating more matches exist beyond the first 20.

## Facts
- Search pattern: def .*dump.*request|_dump_request|request_dump"
- Found dump_api_request_debug at line 1432 in agent/agent_runtime_helpers.py
- Found test_dump_api_request_debug_reads_the_anthropic_client_and_messages_url at line 2027 in tests/agent/test_run_agent_codex_responses.py
- dump_api_request_debug strips transport keys (e.g., timeout) and dumps request body for debugging provider 4xx failures
- Total match count: 26 (lower bound), results truncated at 20 matches

## Concepts
- API request dumping
- debug logging
- provider 4xx error handling

## Files
- `/Users/davec/.hermes/hermes-agent/agent/agent_runtime_helpers.py`
- `/Users/davec/.hermes/hermes-agent/tests/agent/test_run_agent_codex_responses.py`

_Importance: 5 · Confidence: 1_
