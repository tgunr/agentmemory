---
type: Search
title: 8000-char budget and state patterns found across Python codebase
description: search_files for state/char and 8000-char patterns in *.py under /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mv2ixkno_f3901476f622
tags: ["context compression", "8000-char budget", "proactive pruning", "state management", "search"]
timestamp: 2026-10-10T15:03:14.386444+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A codebase search revealed that 8000 characters is a recurring budget/limit used for context pruning, session compression, reasoning extraction, and tool result tail extraction. The pattern appears consistently across agent compression logic, CLI billing state handling, and test files, indicating 8000 chars is a established threshold for bounding content size throughout the system.

## Facts
- 30 total matches found across 13 Python files
- proactive_prune_min_result_chars defaults to 8000 in agent/context_compressor.py (lines 2904, 2929), tui_gateway/session_compression.py (line 79), and agent/agent_init.py (line 1559)
- extract_content_or_reasoning called with max_reasoning_chars=8000 in agent/context_compressor.py line 4039
- _extract_output_tail in tools/delegate_tool_results.py line 50 defaults max_chars to 8000
- state.charge_presets referenced in tui_gateway/billing_view.py lines 102-103 and hermes_cli/cli_billing_mixin.py lines 787-1062
- 8000-char injection budget mentioned in tests/cron/test_context_from_response_extraction.py line 4
- Output clipping at 8000-char budget documented in tests/cron/test_cron_context_from.py line 155

## Concepts
- context compression
- 8000-char budget
- proactive pruning
- state management

## Files
- `/Users/davec/.hermes/hermes-agent/agent/context_compressor.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_compression.py`
- `/Users/davec/.hermes/hermes-agent/agent/agent_init.py`
- `/Users/davec/.hermes/hermes-agent/tools/delegate_tool_results.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/billing_view.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_billing_mixin.py`
- `/Users/davec/.hermes/hermes-agent/tests/cron/test_cron_context_from.py`
- `/Users/davec/.hermes/hermes-agent/tests/cron/test_context_from_response_extraction.py`

_Importance: 5 · Confidence: 1_
