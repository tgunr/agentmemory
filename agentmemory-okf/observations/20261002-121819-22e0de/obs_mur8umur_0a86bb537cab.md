---
type: CommandRun
title: Verify Hermes worker profile configuration
description: Checking config values for the worker profile in /Users/davec/.hermes
resource: agentmemory://observation/obs_mur8umur_0a86bb537cab
tags: ["CLI configuration", "Hermes worker profile", "configuration management", "commandrun"]
timestamp: 2026-10-02T17:35:33.168542+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 4
confidence: 1
---
# Summary

The user executed a terminal command to inspect the Hermes configuration specifically for the 'worker' profile. This was done to determine if the worker profile uses different settings compared to the default profile, particularly regarding goals and kanban settings.

## Facts
- The 'worker' profile shows specific timeout settings: gateway_timeout=1800, gateway_turn_lease_timeout=5
- The 'worker' profile has max_turns set to 20
- Other values like max_turns (in the first block), budget_warning_ratio, and run_budget_seconds are null

## Concepts
- CLI configuration
- Hermes worker profile
- configuration management

## Files
- `/Users/davec/.hermes`

_Importance: 4 · Confidence: 1_
