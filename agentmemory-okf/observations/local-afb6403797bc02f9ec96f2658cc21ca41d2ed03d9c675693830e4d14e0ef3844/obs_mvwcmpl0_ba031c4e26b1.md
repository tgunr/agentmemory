---
type: discovery
title: Inspect HermesCLI class definition
description: Searching for HermesCLI implementation in cli.py
resource: agentmemory://observation/obs_mvwcmpl0_ba031c4e26b1
tags: ["Mixin pattern", "REPL", "CLI implementation", "Python class inheritance", "discovery"]
timestamp: 2026-10-31T11:59:55.137670+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 5
confidence: 1
---
# Summary

The user performed a grep on cli.py to examine the structure and initialization of the HermesCLI class. This reveals the heavy use of mixins to compose CLI functionality and the configuration parameters available during instantiation.

## Facts
- HermesCLI is a complex class inheriting from numerous mixins including CLIInitMixin, CLITuiRuntimeMixin, and CLIAgentSetupMixin.
- The class is an interactive REPL for the Hermes Agent.
- The __init__ method accepts parameters for model, toolsets, provider, reasoning, api_key, base_url, max_turns, run_budget, verbose, and compact.
- Class definition starts on line 880 of cli.py.

## Concepts
- Mixin pattern
- REPL
- CLI implementation
- Python class inheritance

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
