---
type: Search
title: Search for 'owner_unavailable' pattern in hermes-agent
description: Searched /Users/davec/.hermes/hermes-agent; found 105 matches across test and source files
resource: agentmemory://observation/obs_mxly48aw_d34f53cc074c
tags: ["owner_unavailable error handling", "gateway owner unreachable", "503 error responses", "search"]
timestamp: 2026-12-13T14:35:21.224199+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 4
confidence: 1
---
# Summary

A file search for the string 'owner_unavailable' returned 105 matches across the hermes-agent codebase. The error string appears in both source code (agent/runtime_session_store.py raises WorkerPersistenceError) and multiple test files verifying 503 responses and error details containing 'owner_unavailable'. This indicates 'owner_unavailable' is a canonical error signal used when the gateway owner is unreachable or unavailable.

## Facts
- Tool: search_files, pattern: owner_unavailable, path: /Users/davec/.hermes/hermes-agent
- Total matches: 105, status: ok, duration: 400ms
- Match in tests/cron/test_canonical_cron.py lines 12-23: GatewayClientError('owner_unavailable') raised in unavailable context manager
- Match in agent/runtime_session_store.py line 147: raises WorkerPersistenceError('owner_unavailable') when discovery not ready and endpoint absent
- Match in tests/hermes_cli/test_session_mutation_standalone.py lines 74-82: asserts 503 detail starts with 'owner_unavailable: starting: Exclusive maintenance refused'
- Match in tests/hermes_cli/test_web_server_session_owner_forward.py lines 129-134: asserts exc.detail starts with 'owner_unavailable: {reason_code or state}: '

## Concepts
- owner_unavailable error handling
- gateway owner unreachable
- 503 error responses

## Files
- `/Users/davec/.hermes/hermes-agent/tests/cron/test_canonical_cron.py`
- `/Users/davec/.hermes/hermes-agent/agent/runtime_session_store.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_session_mutation_standalone.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_web_server_session_owner_forward.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_gateway_runtime_home_identity.py`

_Importance: 4 · Confidence: 1_
