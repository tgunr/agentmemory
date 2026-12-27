---
type: Search
title: Search for min_switch_reset_seconds usage
description: Located definition, cooldown logic, and tests for fallback reset threshold
resource: agentmemory://observation/obs_mxudi4ci_dd09c50f2ce0
tags: ["fallback cooldown", "config schema validation", "rate limit reset threshold", "search"]
timestamp: 2026-12-19T12:08:12.930810+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 3
confidence: 1
---
# Summary

A repository-wide grep identified all implementations and tests related to the opt-in fallback.min_switch_reset_seconds behavior. The search confirms the setting is surfaced in config schema, used by fallback cooldown logic, and exercised by validation tests.

## Facts
- Found in 7 Python files: agent/fallback_cooldown.py, agent/turn_recovery.py, hermes_cli/web_server_config.py, hermes_cli/config_schema.py, hermes_cli/config_defaults.py, tests/hermes_cli/test_config_schema.py, tests/agent/test_provider_reset_cooldown.py.
- agent/fallback_cooldown.py uses FallbackSection.from_config(load_config()).min_switch_reset_seconds and logs staying on primary when reset delay is below threshold.
- hermes_cli/config_schema.py defines min_switch_reset_seconds as a float field with validation/problem reporting.
- Tests cover parsing valid values, booleans, negative values, and huge integers.

## Concepts
- fallback cooldown
- config schema validation
- rate limit reset threshold

## Files
- `agent/fallback_cooldown.py`
- `agent/turn_recovery.py`
- `hermes_cli/web_server_config.py`
- `hermes_cli/config_schema.py`
- `hermes_cli/config_defaults.py`
- `tests/hermes_cli/test_config_schema.py`
- `tests/agent/test_provider_reset_cooldown.py`

_Importance: 3 · Confidence: 1_
