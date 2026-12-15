---
type: CommandRun
title: Search for server request handlers and contract generation instructions
description: Investigating TUI gateway request dispatching and contract regeneration process
resource: agentmemory://observation/obs_mwwl4hua_dd67b28c6155
tags: ["JSON-RPC dispatch", "contract generation", "TUI gateway", "gateway contracts", "commandrun"]
timestamp: 2026-11-25T20:37:24.178185+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 4
confidence: 0.9
---
# Summary

The agent executed grep commands to locate how the TUI gateway handles server requests and to find the specific command for regenerating gateway contracts. This provides the necessary context for understanding the request lifecycle and how to update contract tests.

## Facts
- Found usages of `server.dispatch` and `server.handle_request` in `tests/tui_gateway/test_billing_profile_scope.py` and `tests/tui_gateway/test_busy_compression_demotion.py`
- `tests/tui_gateway/contracts/test_generated.py` contains instructions to regenerate contracts using `.venv/bin/python scripts/gen_gateway_contracts.py`

## Concepts
- JSON-RPC dispatch
- contract generation
- TUI gateway
- gateway contracts

## Files
- `tests/tui_gateway/test_billing_profile_scope.py`
- `tests/tui_gateway/test_busy_compression_demotion.py`
- `tests/tui_gateway/contracts/test_generated.py`
- `scripts/gen_gateway_contracts.py`

_Importance: 4 · Confidence: 0.9_
