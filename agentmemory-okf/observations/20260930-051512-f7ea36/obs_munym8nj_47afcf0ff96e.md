---
type: CommandRun
title: Searched for _get_usage usage in tui_gateway tests
description: Ran grep in ~/.hermes/hermes-agent to find tests mocking _get_usage
resource: agentmemory://observation/obs_munym8nj_47afcf0ff96e
tags: ["pytest monkeypatch mocking", "_get_usage stubbing in tests", "tui_gateway test suite", "commandrun"]
timestamp: 2026-09-30T10:25:46.828051+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 3
confidence: 1
---
# Summary

A terminal command was run to locate where _get_usage is referenced or mocked in the tui_gateway test suite. The search revealed that multiple tests use monkeypatch.setattr to replace _get_usage with a lambda returning an empty dict, indicating _get_usage is a server-side utility used to fetch agent usage data and is consistently stubbed out in tests.

## Facts
- Command searched tests/tui_gateway/ for "_get_usage" or "session.usage" references
- Five files matched the initial pattern search: test_compute_host_turn_protocol.py, test_none_agent_turn_guard.py, test_routing_provenance_reopen.py, test_relay_live_author.py, test_tui_gateway_server.py
- Eight test files monkeypatch _get_usage to return an empty dict: test_auto_continue.py:109, test_bot_mode_silence_delivery.py:23, test_composite_carrier_rewind.py:490, test_compress_session_cwd.py:18, test_compute_host_borrowed_lease.py:111, test_compute_host_turn_protocol.py:49, test_failed_turn_retention.py:91, test_goal_command.py:137
- No test_usage*.py file matched the "def test" grep pattern
- Working directory was /Users/davec/.hermes/hermes-agent; exit code 0

## Concepts
- pytest monkeypatch mocking
- _get_usage stubbing in tests
- tui_gateway test suite

## Files
- `tests/tui_gateway/test_auto_continue.py`
- `tests/tui_gateway/test_bot_mode_silence_delivery.py`
- `tests/tui_gateway/test_composite_carrier_rewind.py`
- `tests/tui_gateway/test_compress_session_cwd.py`
- `tests/tui_gateway/test_compute_host_borrowed_lease.py`
- `tests/tui_gateway/test_compute_host_turn_protocol.py`
- `tests/tui_gateway/test_failed_turn_retention.py`
- `tests/tui_gateway/test_goal_command.py`

_Importance: 3 · Confidence: 1_
