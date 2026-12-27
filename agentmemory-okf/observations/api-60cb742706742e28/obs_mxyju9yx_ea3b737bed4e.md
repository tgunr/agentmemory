---
type: CommandRun
title: API server authentication and chat endpoint verification
description: Tested capabilities and chat completions endpoints at 10.1.2.1:8642 with and without API key
resource: agentmemory://observation/obs_mxyju9yx_ea3b737bed4e
tags: ["API authentication", "Bearer token", "chat completions endpoint", "HTTP status codes", "commandrun"]
timestamp: 2026-12-22T10:16:42.489529+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 5
confidence: 1
---
# Summary

A terminal command verified that the Hermes API server enforces Bearer token authentication on /v1/capabilities (200 with key, 401 without) and that the /v1/chat/completions endpoint functions correctly, returning a "pong" completion for a "ping" message. The API key was read from /home/davec/.hermes/.env.

## Facts
- Command extracted API_SERVER_KEY from /home/davec/.hermes/.env and tested the API server at 10.1.2.1:8642
- GET /v1/capabilities with Bearer key returned HTTP 200; without key returned HTTP 401
- POST /v1/chat/completions with key returned a "pong" response for input "ping" using model "hermes"
- Chat completion usage: 19984 prompt tokens, 4 completion tokens, 19988 total tokens
- Command completed successfully with exit code 0 and no error; duration 8019ms

## Concepts
- API authentication
- Bearer token
- chat completions endpoint
- HTTP status codes

## Files
- `/home/davec/.hermes/.env`

_Importance: 5 · Confidence: 1_
