---
type: file_edit
title: Update port in turboquant-mlx documentation
description: Correcting local API endpoint port from 8080 to 8000
resource: agentmemory://observation/obs_mt927p11_34f9faaa1ffe
tags: ["API endpoint configuration", "smoke testing", "local development server", "file_edit"]
timestamp: 2026-08-25T19:30:11.696980+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 3
confidence: 0.9
---
# Summary

The documentation for turboquant-mlx was updated to reflect the correct local server port. The port was changed from 8080 to 8000 for both health checks and chat completions smoke tests.

## Facts
- Changed health check URL from http://localhost:8080/health to http://localhost:8000/health
- Changed completions smoke-test URL from http://localhost:8080/v1/chat/completions to http://localhost:8000/v1/chat/completions

## Concepts
- API endpoint configuration
- smoke testing
- local development server

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/local-model-providers/references/turboquant-mlx.md`

_Importance: 3 · Confidence: 0.9_
