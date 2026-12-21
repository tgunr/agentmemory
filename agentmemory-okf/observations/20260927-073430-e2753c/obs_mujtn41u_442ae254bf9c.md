---
type: CommandRun
title: Replayed request dump and inspected JSON structure
description: curl to localhost:8001/v1/chat/completions returned 400 invalid request format
resource: agentmemory://observation/obs_mujtn41u_442ae254bf9c
tags: ["LLM chat completions API request validation", "JSON request dump inspection", "function calling / tools schema", "commandrun"]
timestamp: 2026-09-27T12:55:24.732962+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 5
confidence: 1
---
# Summary

A terminal command replayed a saved request dump against a local LLM chat/completions endpoint, which rejected it with a 400 invalid_request_error about incorrect format. A subsequent Python inspection of /tmp/kilo-req-dump.json revealed the payload contains 484 tools and two messages: a very large system message (111k chars) and a user message with list-type content. This suggests the malformed request may be related to the tool schema or content structure rather than missing fields.

## Facts
- curl POST to http://localhost:8001/v1/chat/completions with --data-binary @/tmp/kilo-req-dump.json returned error: Invalid request: The data couldn't be read because it isn't in the correct format
- Top-level JSON keys: model, max_tokens, messages, tools, tool_choice, stream, stream_options
- Number of tools in dump: 484
- Number of messages: 2
- Message 1: role=system, content type=str, length=111061 characters
- Message 2: role=user, content type=list, length=2
- Request dump file path: /tmp/kilo-req-dump.json

## Concepts
- LLM chat completions API request validation
- JSON request dump inspection
- function calling / tools schema

## Files
- `/tmp/kilo-req-dump.json`

_Importance: 5 · Confidence: 1_
