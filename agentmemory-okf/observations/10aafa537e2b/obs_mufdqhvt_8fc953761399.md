---
type: Search
title: Search tests for GatewayInboundMixin and _hm_dispatch_idle_commands
description: Located test files referencing inbound mixin and idle command dispatch
resource: agentmemory://observation/obs_mufdqhvt_8fc953761399
tags: ["GatewayInboundMixin", "idle command dispatch", "gateway tests", "search"]
timestamp: 2026-09-24T10:19:04.068419+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

A grep across the test suite found three test files referencing GatewayInboundMixin or _hm_dispatch_idle_commands: interrupt issuer attribution, skill slash offloop, and reaped eviction interrupt tests. These are the primary test entry points for inbound gateway behavior.

## Facts
- tests/agent/test_interrupt_issuer_attribution.py references GatewayInboundMixin at lines 69 and 90
- tests/gateway/test_skill_slash_offloop.py uses _hm_dispatch_idle_commands at lines 54 and 58
- tests/gateway/test_reaped_eviction_interrupts_run.py imports from gateway.run_inbound at line 13
- Command searched in ~/.hermes/hermes-agent directory

## Concepts
- GatewayInboundMixin
- idle command dispatch
- gateway tests

## Files
- `tests/agent/test_interrupt_issuer_attribution.py`
- `tests/gateway/test_skill_slash_offloop.py`
- `tests/gateway/test_reaped_eviction_interrupts_run.py`

_Importance: 3 · Confidence: 1_
