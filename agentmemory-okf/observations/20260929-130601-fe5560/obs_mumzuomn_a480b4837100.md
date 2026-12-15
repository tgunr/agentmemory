---
type: Search
title: Search for prompt.submit implementation and contracts
description: Locating code references for the prompt.submit method
resource: agentmemory://observation/obs_mumzuomn_a480b4837100
tags: ["RPC contracts", "deferred prompt submission", "session management", "prompt.submit", "search"]
timestamp: 2026-09-29T18:12:34.219392+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

The agent searched for occurrences of 'prompt.submit' to understand how user turns are submitted to live sessions. It identified the server-side waiting logic for deferred submissions and the specific contract definition in the contracts directory.

## Facts
- Found implementation details in /Users/davec/.hermes/hermes-agent/tui_gateway/server.py around lines 925-935
- Found contract definition in /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py at line 76
- The server.py implementation contains a function _wait_agent_for_prompt to handle deferred prompt.submit calls
- prompt.submit contract uses PromptSubmitParams and PromptSubmitResult

## Concepts
- RPC contracts
- deferred prompt submission
- session management
- prompt.submit

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py`

_Importance: 5 · Confidence: 1_
