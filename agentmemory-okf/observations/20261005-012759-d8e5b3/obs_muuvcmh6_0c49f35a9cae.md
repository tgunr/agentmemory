---
type: Search
title: Search moa_loop.py definitions and classes
description: Structural listing of 20 Python definitions in the MOA loop module
resource: agentmemory://observation/obs_muuvcmh6_0c49f35a9cae
tags: ["Python function and class discovery", "privacy redaction", "MOA reference loop", "cache control", "reference execution and pricing", "search"]
timestamp: 2026-10-05T06:28:42.568044+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 3
confidence: 1
---
# Summary

The search returned a structural inventory of moa_loop.py, covering privacy redaction, cached preset resolution, reference accounting, slot runtime configuration, cache control, and reference pricing/trimming. This mapping is useful for locating the implementation details of the multi-agent reference loop without reading the full file.

## Facts
- Search path was /Users/davec/.hermes/hermes-agent/agent/moa_loop.py with pattern ^def |^class |^    def , limit 20, and content output mode.
- Top-level redaction/privacy helpers found: _redact_reference_text at line 57, _moa_privacy_mode at line 72, _redact_reference_outputs at line 79, _redact_message_content at line 84, _redact_trace_messages at line 98, and _redact_trace_accounting at line 108.
- _resolve_preset_cached is at line 123 and class _RefAccounting is at line 157.
- Slot/config helpers: _slot_label at line 217, _slot_reasoning_config at line 223, _aggregator_reasoning_config at line 232, and _slot_runtime at line 249.
- Payload/cache helpers: _merge_slot_extra_body at line 284, _agent_cache_opts at line 293, _with_cache_disabled at line 298, and _maybe_apply_moa_cache_control at line 303.
- Reference execution helpers: _price_reference_response at line 346, _run_reference at line 367, _reference_context_length at line 418, and _trim_messages_for_reference at line 443 whose signature is truncated in the result.

## Concepts
- Python function and class discovery
- privacy redaction
- MOA reference loop
- cache control
- reference execution and pricing

## Files
- `/Users/davec/.hermes/hermes-agent/agent/moa_loop.py`

_Importance: 3 · Confidence: 1_
