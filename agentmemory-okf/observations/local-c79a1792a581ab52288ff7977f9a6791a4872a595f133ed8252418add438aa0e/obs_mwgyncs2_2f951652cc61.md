---
type: CommandRun
title: Read lines 105-115 of gateway/session_controls.py
description: Inspecting _profile_home_for and move_session_rows in Hermes agent gateway
resource: agentmemory://observation/obs_mwgyncs2_2f951652cc61
tags: ["profile resolution", "session controls", "Hermes agent gateway", "commandrun"]
timestamp: 2026-11-14T22:11:40.270686+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 2
confidence: 1
---
# Summary

The agent read lines 105-115 of gateway/session_controls.py to inspect the _profile_home_for helper and the start of move_session_rows. This shows how profile names are resolved to HERMES_HOME directories and how invalid profile arguments are converted into invalid_params errors rather than server faults.

## Facts
- Function _profile_home_for(name: str) -> Path resolves a profile NAME to its HERMES_HOME directory
- It imports get_profile_dir from hermes_cli.profiles and raises RuntimeStoreError('invalid_params', field='to_profile', ...) on resolver failure
- Function move_session_rows(source_home, target_home, session_key: str, to_profile: str) -> dict: is defined immediately after
- File path: /Users/davec/.hermes/hermes-agent/gateway/session_controls.py, lines 105-115
- Command exit code was 0 with no error

## Concepts
- profile resolution
- session controls
- Hermes agent gateway

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/session_controls.py`

_Importance: 2 · Confidence: 1_
