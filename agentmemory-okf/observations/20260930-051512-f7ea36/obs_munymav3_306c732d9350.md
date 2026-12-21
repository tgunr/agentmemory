---
type: CommandRun
title: Grep _get_usage and test definitions in TUI gateway server tests
description: Ran grep on tests/tui_gateway/test_tui_gateway_server.py inside ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_munymav3_306c732d9350
tags: ["pytest", "monkeypatch", "_get_usage", "test discovery", "commandrun"]
timestamp: 2026-09-30T10:25:49.693258+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 3
confidence: 1
---
# Summary

Searched the test file for references to _get_usage and for test class/function definitions. Found _get_usage used directly at line 671 and mocked/overridden via monkeypatch in several tests between lines 1246 and 1413, plus a broader list of test functions spanning the file.

## Facts
- Line 671: usage = server._get_usage(_Agent())
- Line 1246: def test_get_usage_projects_live_compression_count(count)
- Line 1252: asserts server._get_usage(agent)["compressions"] == count
- Lines 1258-1413 show multiple monkeypatch overrides of server._get_usage in tests
- 20 test functions listed ranging from line 96 to line 946
- Command exit code was 0

## Concepts
- pytest
- monkeypatch
- _get_usage
- test discovery

## Files
- `tests/tui_gateway/test_tui_gateway_server.py`

_Importance: 3 · Confidence: 1_
