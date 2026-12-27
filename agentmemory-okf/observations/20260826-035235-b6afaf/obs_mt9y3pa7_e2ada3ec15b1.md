---
type: CommandRun
title: Grep for model picker functions in hermes_cli
description: Searched model_switch.py for three specific function definitions
resource: agentmemory://observation/obs_mt9y3pa7_e2ada3ec15b1
tags: ["Python function definition lookup", "hermes_cli model switching", "commandrun"]
timestamp: 2026-08-26T10:22:53.116108+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

A terminal grep searched the Hermes CLI model_switch.py file for three function definitions related to model fetching and custom provider probing. Two matches were found: _fetch_picker_live_models at line 286 and _can_probe_custom_provider at line 2651. The cached_fetch_api_models function did not match the search pattern, suggesting it may not exist or may be named differently.

## Facts
- Command: grep -n "def _fetch_picker_live_models|def cached_fetch_api_models|def _can_probe_custom" /Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py
- Found def _fetch_picker_live_models at line 286
- Found def _can_probe_custom_provider at line 2651
- def cached_fetch_api_models not found (no match for that exact pattern)
- Exit code 0, no errors

## Concepts
- Python function definition lookup
- hermes_cli model switching

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py`

_Importance: 3 · Confidence: 1_
