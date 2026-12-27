---
type: Search
title: Error handling patterns in api_server.py
description: grep search for error_response functions and error codes
resource: agentmemory://observation/obs_mxuchhog_06a5cecdc999
tags: ["error handling", "_error_response", "_openai_error", "API error codes", "gateway auth error", "search"]
timestamp: 2026-12-19T11:39:43.936873+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

A terminal grep command searched api_server.py for error handling patterns, revealing _openai_error and _error_response functions plus dozens of error code usages across the file. The search identified the central error handling architecture with OpenAI-compatible error responses and platform-specific error codes for auth, validation, and server errors.

## Facts
- Searched /home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py for error handling patterns
- _openai_error function at line 709 creates OpenAI-style error responses with err_type param
- _error_response function at line 715 is the central error handler used throughout the file
- Error codes found: missing_message, body_too_large, invalid_content_length, gateway_draining, gateway_auth_failed, invalid_platform, platform_unavailable, platform_http_events_unsupported, invalid_platform_event_authorization, invalid_json, invalid_request, server_error, platform_event_dispatch_failed, missing_model, model_lock_unavailable, model_options_failed, session_db_unavailable
- Gateway auth error at line 1379-1380 returns "Invalid gateway API key (API_SERVER_KEY)" with type "gateway_auth_error" and code "gateway_auth_failed"
- Tool call completed successfully (status: ok, duration: 122ms)

## Concepts
- error handling
- _error_response
- _openai_error
- API error codes
- gateway auth error

## Files
- `/home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py`

_Importance: 5 · Confidence: 1_
