---
type: Search
title: Searched run.py for connection and reconnect patterns
description: Searched /Users/davec/.hermes/hermes-agent/gateway/run.py for connect/reconnect/enabled patterns
resource: agentmemory://observation/obs_mtbl433v_237775eacec4
tags: ["connection timeout configuration", "reconnect watcher logic", "feature flag / config gate", "search"]
timestamp: 2026-08-27T13:54:48.376139+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 4
confidence: 1
---
# Summary

A file content search was run on gateway/run.py matching connection, reconnect, and enabled patterns. The search surfaced timeout constants for Telegram connection (180s default, 45s initial cold-start cap) and adapter disconnect (5s), plus a compression progress notices feature gate. Results were truncated at 237 total matches.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/gateway/run.py
- Pattern: Connecting to |failed to connect|reconnect|platforms_to_connect|should.*connect|enabled
- _TELEGRAM_CONNECT_TIMEOUT_SECS_DEFAULT = 180.0 (line 89)
- _TELEGRAM_INITIAL_CONNECT_TIMEOUT_SECS_DEFAULT = 45.0 (line 96)
- _ADAPTER_DISCONNECT_TIMEOUT_SECS_DEFAULT = 5.0 (line 97)
- _gateway_compression_progress_notices_enabled() defined at line 357
- Issue references in comments: #85993, #46621, #52995, #69550
- Results truncated; hint suggests offset=50 or narrower pattern

## Concepts
- connection timeout configuration
- reconnect watcher logic
- feature flag / config gate

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 4 · Confidence: 1_
