---
type: Search
title: Search for prompt submission and session creation patterns
description: Searching desktop src for prompt/session handling logic
resource: agentmemory://observation/obs_mufmb5g4_66f37269ab20
tags: ["prompt submission", "session management", "gateway switching", "request routing", "search"]
timestamp: 2026-09-24T14:19:04.656556+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 5
confidence: 1
---
# Summary

The search identified various locations where prompt submission and session management occur. Key findings include the gateway switching logic and the routing of session requests, specifically how 'prompt.submit' is handled in tests and store logic.

## Facts
- Found 231 matches for patterns including prompt.submit, slash.exec, and session.create
- gateway-switch.ts contains logic regarding CWD and session.create related to gateway painting
- session-request-router.test.ts contains multiple tests for prompt.submit via requestForSessionProfile

## Concepts
- prompt submission
- session management
- gateway switching
- request routing

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/gateway-switch.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/session-request-router.test.ts`

_Importance: 5 · Confidence: 1_
