---
type: CommandRun
title: Grep self.provider usage and view TUI status rule tests
description: Ran grep on agent Python files and sed on a React test file in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_munyl4fn_5eb230784347
tags: ["LLM provider detection and configuration", "React component testing with status bar metrics", "appChromeStatusRule tests", "commandrun"]
timestamp: 2026-09-30T10:24:54.703805+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 4
confidence: 1
---
# Summary

The agent searched for self.provider references in the Hermes agent Python code and inspected a TUI React test file. The grep reveals provider-based branching logic in run_agent.py for LM Studio, Copilot, and timeout configuration. The test file shows StatusRule component tests covering performance metrics display, conditional hiding, and field visibility filtering.

## Facts
- run_agent.py uses self.provider at lines 484, 569, 579, 618, and 656
- Line 484 checks if provider is not "lmstudio"; line 656 checks for copilot/github providers
- Lines 569/579 call get_provider_request_timeout and get_provider_stale_timeout with self.provider and self.model
- ui-tui/src/__tests__/appChromeStatusRule.test.tsx lines 420-470 contain StatusRule perf read-out tests
- Tests assert rendering of cache hit (◎ 87%), latency (◷ 3.2s), and tps (↑ 50 t/s) on wide terminals
- Tests verify self-hiding when server omits metrics keys and honor statusBarFields visibility filter

## Concepts
- LLM provider detection and configuration
- React component testing with status bar metrics
- appChromeStatusRule tests

## Files
- `~/.hermes/hermes-agent/run_agent.py`
- `~/.hermes/hermes-agent/ui-tui/src/__tests__/appChromeStatusRule.test.tsx`

_Importance: 4 · Confidence: 1_
