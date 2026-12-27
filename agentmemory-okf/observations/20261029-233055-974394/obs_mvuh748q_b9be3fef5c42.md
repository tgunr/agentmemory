---
type: Search
title: List tests directory and search for contract-related tests
description: Exploring test layout for contract coverage in hermes-agent
resource: agentmemory://observation/obs_mvuh748q_b9be3fef5c42
tags: ["contract tests", "test discovery", "hermes-agent test suite", "search"]
timestamp: 2026-10-30T04:32:13.367111+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 2
confidence: 1
---
# Summary

A terminal exploration enumerated the test suite layout and located files referencing "contracts". Results highlight contract-focused tests in pm and platform modules plus several tool-level contract/guard tests, giving a map of where contract behavior is exercised.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent
- Command listed first 40 entries under tests/
- Command grepped for "contracts" across tests/ and returned matching files
- Contract-related tests found under tests/pm/ (test_stage_only.py, test_plugin_survival_contract.py, test_pm_bionic.py, test_build_operations.py)
- Platform contract test found at tests/hermes_platform/test_declaration.py
- Additional contract-relevant tool tests include plugin_guard_block_reason, computer_use, delegation, mcp, and browser process tree tests

## Concepts
- contract tests
- test discovery
- hermes-agent test suite

## Files
- `tests/pm/test_stage_only.py`
- `tests/pm/test_plugin_survival_contract.py`
- `tests/pm/test_pm_bionic.py`
- `tests/pm/test_build_operations.py`
- `tests/hermes_platform/test_declaration.py`

_Importance: 2 · Confidence: 1_
