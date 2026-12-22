---
type: CommandRun
title: Searched api_server configuration references across hermes_cli
description: grep for api_server with platform/enable/port/config keywords plus api_server.py inspection
resource: agentmemory://observation/obs_mxuwmnuu_1cf62125f428
tags: ["API server platform configuration", "gateway service writes", "ContextVar request profile", "api_server drain floor", "commandrun"]
timestamp: 2026-12-19T21:03:37.542926+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 5
confidence: 1
---
# Summary

A terminal search was run to locate all api_server configuration and platform references in the hermes_cli codebase. The grep surfaced config defaults, gateway service ownership, port-wait logic, and the api_server platform module itself, revealing how the OpenAI-compatible API server is configured, enabled, and drained. This matters for understanding the api_server platform lifecycle and where its configuration is read versus written.

## Facts
- Command ran in /home/davec/.hermes/hermes-agent, duration 209ms, status ok, no error
- Matches found in config_defaults.py lines 96, 682, 1599, 2102, 2178 where api_server platform config is defined
- api_server_config function defined at gateway_service_owner.py:337, delegates to gateway_service_writes.api_server_config
- _wait_for_api_server_port_free defined at gateway.py:3840, waits for configured api_server listen address to stop accepting
- gateway.py references _wait_for_api_server_port_free at lines 3325, 3840-3848, 5219, 5331
- gateway/platforms/api_server.py defines ContextVar _api_request_profile named "api_server_request_profile" default None
- api_server.py defines _STATIC_FEATURE_FLAGS including run_status, run_events_sse, run_stop, run_steer, session_chat, model_options
- gateway.py:3325 docstring mentions cron and api_server (/v1) drain floor in seconds

## Concepts
- API server platform configuration
- gateway service writes
- ContextVar request profile
- api_server drain floor

## Files
- `hermes_cli/config_defaults.py`
- `hermes_cli/gateway_launchd.py`
- `hermes_cli/gateway_migrate.py`
- `hermes_cli/gateway_profile_lifecycle.py`
- `hermes_cli/gateway.py`
- `hermes_cli/gateway_service_owner.py`
- `gateway/platforms/api_server.py`

_Importance: 5 · Confidence: 1_
