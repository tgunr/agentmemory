---
type: CommandRun
title: Test Hugging Face API connectivity
description: Executing a raw HTTP GET request via netcat
resource: agentmemory://observation/obs_mxozdbfs_1b72c4c1edba
tags: ["HTTP 301 redirect", "Hugging Face API", "Authentication via Bearer token", "netcat networking", "commandrun"]
timestamp: 2026-12-15T17:33:43.336231+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 3
confidence: 1
---
# Summary

The user executed a manual network probe using netcat to verify API connectivity and token authentication. The request resulted in a 301 redirect, indicating the endpoint or protocol needs adjustment.

## Facts
- Command attempts to fetch the status of /api/models/gpt2 from huggingface.co
- Uses an Authorization Bearer token retrieved from ~/.hermes/.env
- The server returned an HTTP/1.1 301 Moved Permanently response

## Concepts
- HTTP 301 redirect
- Hugging Face API
- Authentication via Bearer token
- netcat networking

## Files
- `~/.hermes/.env`

_Importance: 3 · Confidence: 1_
