---
type: Search
title: Searched for session.mutate usage across hermes-agent
description: post_tool_call hook captured search_files results
resource: agentmemory://observation/obs_mvwciuq4_e23663e6dc5c
tags: ["session.mutate", "gateway API testing", "search"]
timestamp: 2026-10-31T11:56:55.176777+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 2
confidence: 1
---
# Summary

A search was performed across the hermes-agent codebase to find all usages of the session.mutate gateway method. The results show session.mutate is heavily used in both backend Python tests and frontend TypeScript tests, covering import, rename, model, reasoning, rewind operations, and payload assertions.

## Facts
- Searched pattern "session.mutate"|'session.mutate' in /Users/davec/.hermes/hermes-agent
- Found 30 total matches across 10 files
- Matches appear in Python CLI tests (test_gateway_agent.py, test_cli_gateway_model_scope.py, test_foreign_sessions.py, test_canonical_wire_contract.py)
- Matches appear in TypeScript UI test files (canonicalPickerDelete.test.tsx, canonicalRetryValidate.test.ts, canonicalCommandObserve.test.ts, orchestratorPromptSession.test.ts) and ui-tui/src/hooks/useSessionDelete.ts
- test_gateway_agent.py has the most matches (12 lines referencing session.mutate)
- canonicalPickerDelete.test.tsx tests ordering: session.detach must come after session.mutate

## Concepts
- session.mutate
- gateway API testing

## Files
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_gateway_agent.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_cli_gateway_model_scope.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_foreign_sessions.py`
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_canonical_wire_contract.py`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/hooks/useSessionDelete.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/__tests__/canonicalPickerDelete.test.tsx`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/__tests__/canonicalRetryValidate.test.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/__tests__/canonicalCommandObserve.test.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/__tests__/orchestratorPromptSession.test.ts`

_Importance: 2 · Confidence: 1_
