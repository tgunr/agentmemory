---
type: file_edit
title: Added Kilo usage feed test for kilocode sessions
description: test_tui_gateway_server.py — patched via post_tool_call hook
resource: agentmemory://observation/obs_munymioj_d330021736eb
tags: ["pytest", "provider usage feed", "graceful degradation", "file_edit"]
timestamp: 2026-09-30T10:25:59.825487+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 5
confidence: 1
---
# Summary

A patch inserted a new test after line 1250 in test_tui_gateway_server.py. The test covers Kilo provider usage feed injection into the usage payload, confirms other providers get no key, and verifies graceful degradation on corrupt JSON. This documents expected server._get_usage behavior for Kilo sessions.

## Facts
- Added test function test_get_usage_attaches_kilo_feed_for_kilocode_sessions to /Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_tui_gateway_server.py
- Test verifies _get_usage attaches provider_usage and provider_usage_url for kilocode provider sessions only
- Non-Kilo providers (e.g., anthropic) must omit provider_usage key entirely
- Missing or corrupt kilo_usage_status.json degrades to omission, never raises an error
- Lint status: ok; patch applied successfully

## Concepts
- pytest
- provider usage feed
- graceful degradation

## Files
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_tui_gateway_server.py`

_Importance: 5 · Confidence: 1_
