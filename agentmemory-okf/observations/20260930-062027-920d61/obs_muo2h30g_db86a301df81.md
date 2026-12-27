---
type: Search
title: Found config value coercion logic in config.py
description: Searched for auto-coercion patterns in hermes_cli config module
resource: agentmemory://observation/obs_muo2h30g_db86a301df81
tags: ["config value coercion", "auto-coercion", "hermes config set", "search"]
timestamp: 2026-09-30T12:13:44.699060+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 4
confidence: 1
---
# Summary

Searched config.py for coercion-related patterns and discovered the auto-coercion mechanism used by ``hermes config set``. The core logic lives in _coerce_config_set_value, which conservatively converts strings to bool/None/int/float/list/dict while leaving string-typed settings untouched, and set_config_value applies similar coercion when writing config keys.

## Facts
- Function _coerce_config_set_value at line 3379 auto-coerces ``hermes config set`` strings to bool/None/int/float/list/dict
- String-typed settings per DEFAULT_CONFIG are preserved verbatim so enum values like approvals.mode="off" do not become booleans
- Function set_config_value at line 3611 also auto-coerces values to bool/int/float when setting configuration keys
- Search matched 26 total occurrences across files; key matches were in /Users/davec/.hermes/hermes-agent/hermes_cli/config.py at lines 3374-3385 and 3606-3617

## Concepts
- config value coercion
- auto-coercion
- hermes config set

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 4 · Confidence: 1_
