---
type: Search
title: Session search reveals API server listen address config logic
description: session_search around message 308711 in local session
resource: agentmemory://observation/obs_mxyjtpdw_f40c97aa256f
tags: ["session search", "config precedence over environment variables", "API server listen address", "search"]
timestamp: 2026-12-22T10:16:15.812095+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 4
confidence: 1
---
# Summary

A session_search scrolled around message 308711 in a local session titled "Display key". The surfaced history revealed Python code for listen_address() showing config.yaml takes precedence over environment variables for API server host/port, referencing bug fix #91547. It also surfaced a hermes-agent skill description for the Nous Research framework.

## Facts
- Tool: session_search with around_message_id 308711, window 4, mode scroll
- Session ID: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
- Session meta: Dec 19 2026 02:53 PM, model subquadratic/subq-savant-1.5, title "Display key"
- Discovered listen_address() prefers config.yaml platforms.api_server over env fallbacks API_SERVER_HOST/API_SERVER_PORT
- References issue #91547 regarding env-only reading missing config.yaml port
- MAX_REQUEST_BYTES = 10_000_000 (10 MB) for long agent conversations
- Hermes Agent skill view returned: open-source AI agent framework by Nous Research

## Concepts
- session search
- config precedence over environment variables
- API server listen address

_Importance: 4 · Confidence: 1_
