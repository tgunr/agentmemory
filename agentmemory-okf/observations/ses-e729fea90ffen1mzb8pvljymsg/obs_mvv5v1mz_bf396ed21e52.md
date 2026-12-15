---
type: CommandRun
title: Git commit for Apple Foundation Model support
description: Staging and committing changes to system prompt, transport, and custom model provider
resource: agentmemory://observation/obs_mvv5v1mz_bf396ed21e52
tags: ["Apple Foundation Model", "chat completions transport", "system prompt optimization", "HTTP 400 error handling", "commandrun"]
timestamp: 2026-10-30T16:02:40.519Z
source: agentmemory
session_id: ses_e729fea90ffeN1MzB8pVLJYmsG
importance: 6
confidence: 1
---
# Summary

The agent committed changes to fix compatibility issues with the Apple Foundation Model. Specifically, it removed reasoning-related parameters that cause 400 errors and optimized the system prompt for the model's small context window.

## Facts
- Added support for Apple Foundation Model (fm serve) on localhost:8001
- Modified chat_completions transport and custom profile to skip reasoning parameters (extra_body.reasoning, reasoning_effort) to prevent HTTP 400 errors
- Implemented a minimal system prompt to accommodate Apple FM's limited ~128-256 token window
- Synchronized changes with upstream fork commits 8f6a94e8e2 and af4b7b9584

## Concepts
- Apple Foundation Model
- chat completions transport
- system prompt optimization
- HTTP 400 error handling

## Files
- `agent/system_prompt.py`
- `agent/transports/chat_completions.py`
- `plugins/model-providers/custom/__init__.py`

_Importance: 6 · Confidence: 1_
