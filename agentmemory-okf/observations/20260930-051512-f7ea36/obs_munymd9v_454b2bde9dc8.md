---
type: FileRead
title: Inspected TUI gateway server test file sections
description: Ran sed on tests/tui_gateway/test_tui_gateway_server.py lines 655-690 and 1240-1256
resource: agentmemory://observation/obs_munymd9v_454b2bde9dc8
tags: ["Python unit testing with pytest monkeypatch", "usage metrics and compression count tracking", "TUI gateway server session handling", "fileread"]
timestamp: 2026-09-30T10:25:52.816755+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 4
confidence: 1
---
# Summary

Read two sections of the TUI gateway server test suite to inspect how usage/compression metrics and session handling are tested. The tests use monkeypatching heavily to isolate server._get_usage behavior and verify compression counts and usage payload wrapping.

## Facts
- File path: ~/.hermes/hermes-agent/tests/tui_gateway/test_tui_gateway_server.py
- Lines 655-690 contain a mock _Agent class with run_conversation returning 'hi', fixed_info usage dict, and monkeypatch setup for server._ensure_session_db_row, _persist_branch_seed, _session_info, make_stream_renderer, render_message, and agent.title_generator
- Lines 1240-1256 contain test_get_usage_projects_live_compression_count parametrized with count values [0, 3] asserting server._get_usage(agent)['compressions'] == count
- Also visible: test_usage_ticker_emits_wrapped_usage_payload asserting the live ticker nests the snapshot under a "usage" key
- Earlier visible context includes a run_flag_off test using dashboard turn_isolation: False config and session handling with server.handle_request

## Concepts
- Python unit testing with pytest monkeypatch
- usage metrics and compression count tracking
- TUI gateway server session handling

## Files
- `~/.hermes/hermes-agent/tests/tui_gateway/test_tui_gateway_server.py`

_Importance: 4 · Confidence: 1_
