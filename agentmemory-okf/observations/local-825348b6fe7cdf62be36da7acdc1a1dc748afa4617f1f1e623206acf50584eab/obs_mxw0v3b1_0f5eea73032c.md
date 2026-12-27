---
type: CommandRun
title: Test Kilo AI gateway auth and chat completions endpoint
description: Heval with httpx probing /key and /chat/completions against api.kilo.ai with valid and invalid Bearer tokens
resource: agentmemory://observation/obs_mxw0v3b1_0f5eea73032c
tags: ["Kilo AI API gateway", "API authentication and token validation", "chat completions endpoint", "httpx client", "endpoint routing", "commandrun"]
timestamp: 2026-12-20T15:49:55.453644+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A diagnostic probe was run against the Kilo AI gateway to verify endpoint paths and token validation. The /key endpoint is not valid for this API version, while /chat/completions works correctly with a valid API key and correctly rejects invalid tokens with 401. This confirms gateway routing and auth behavior for provider configuration.

## Facts
- POST /key returns 400 with error_type invalid_path; the gateway only accepts paths /chat/completions, /responses, /messages, /models/<mo...> (message truncated in output).
- POST /chat/completions with valid Bearer token returns HTTP 200 and a chat.completion object with id 01a29425-1220-71bb-875b-58428e43caf6 and model google/gemma-4-26b-a4b-it.
- POST /chat/completions with invalid token kilo-bad-000 returns HTTP 401 with error code INVALID_TOKEN and error_type authentication_required ("Your authentication token is invalid. Please sign in again.").
- Command ran via heredoc with PYTHONPATH cleared using /Users/davec/Work/freefall/.venv/bin/python; exit code 0 and auto-approved by a previously saved 'always' approval for script execution via heredoc.

## Concepts
- Kilo AI API gateway
- API authentication and token validation
- chat completions endpoint
- httpx client
- endpoint routing

_Importance: 5 · Confidence: 1_
