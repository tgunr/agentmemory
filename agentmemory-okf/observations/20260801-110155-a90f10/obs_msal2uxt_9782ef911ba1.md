---
type: CommandRun
title: Test hermes CLI with local llama3.2:3b via llamacpp provider failed on OpenRouter
description: Diagnostic run of ~/.local/bin/hermes chat targeting a local llama.cpp server on port 8081
resource: agentmemory://observation/obs_msal2uxt_9782ef911ba1
tags: ["hermes CLI chat provider selection", "llamacpp provider configuration", "OpenRouter API endpoint", "model ID validation (HTTP 400)", "hermes session resume", "commandrun"]
timestamp: 2026-08-01T16:26:22.619478+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

A diagnostic command tried to route hermes chat directly to a local llama.cpp server (port 8081) using the llamacpp provider, but the CLI silently used the custom/OpenRouter endpoint instead and rejected the model ID. This indicates the local provider name in hermes config is not "llamacpp", so the provider configuration likely needs fixing or the correct provider identifier must be discovered.

## Facts
- hermes chat usage: hermes chat [-h] [-q QUERY] [--image IMAGE] [-m MODEL] [-t TOOLSETS] [-s SKILLS] [--provider PROVIDER] [-v]
- --model (-m) accepts a model ID like anthropic/claude-sonnet-4; --provider defaults to auto and can be a built-in or a user-defined name from the providers: config section
- Passing --model llama3.2:3b --provider llamacpp produced provider "custom" with endpoint https://openrouter.ai/api/v1, i.e. the llamacpp provider was not selected and the request went to OpenRouter
- The request failed with HTTP 400: "llama3.2:3b is not a valid model ID" (non-retryable error, not a transient failure)
- hermes binary is at ~/.local/bin/hermes; command exited 0 despite the model error
- Session 20260801_112615_6d1743 (1 user message, 0 tool calls, 6s) can be resumed with hermes --resume 20260801_112615_6d1743 -p ai

## Concepts
- hermes CLI chat provider selection
- llamacpp provider configuration
- OpenRouter API endpoint
- model ID validation (HTTP 400)
- hermes session resume

## Files
- `~/.local/bin/hermes`

_Importance: 5 · Confidence: 1_
