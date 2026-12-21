---
type: Search
title: max_turns default configuration discovery across codebase
description: grep for max_turns defaults in hermes-agent Python files
resource: agentmemory://observation/obs_mur8ttja_df13e4c19923
tags: ["max_turns configuration default resolution", "agent configuration layering", "search"]
timestamp: 2026-10-02T17:34:55.169933+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 5
confidence: 1
---
# Summary

A grep for max_turns defaults revealed the default is not a single literal but resolved through multiple layers: setup_quick.py injects 90, goals.py uses DEFAULT_MAX_TURNS, config.py falls back to DEFAULT_CONFIG['agent']['max_turns'], and cli_init_mixin.py defines CLI>config>env>default priority. This matters because the effective default depends on code path and config state.

## Facts
- batch_runner.py:901 documents max_turns default as 10
- hermes_cli/setup_quick.py:197 sets config agent.max_turns default to 90
- hermes_cli/config.py:3003 resolves cfg_max_turns from config agent.max_turns falling back to DEFAULT_CONFIG['agent']['max_turns']
- hermes_cli/goals.py uses DEFAULT_MAX_TURNS constant in multiple function signatures and GoalManager default_max_turns
- hermes_cli/cli_init_mixin.py:207 shows resolution priority: CLI arg > config agent.max_turns > config root max_turns
- evals/desktop_bug_campaign/persistence_live.py hardcodes agent.max_turns to 1

## Concepts
- max_turns configuration default resolution
- agent configuration layering

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/setup_quick.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/goals.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_init_mixin.py`
- `/Users/davec/.hermes/hermes-agent/batch_runner.py`

_Importance: 5 · Confidence: 1_
