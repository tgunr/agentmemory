---
type: discovery
title: Investigate max_turns configuration and usage
description: Searching codebase and config for tool-calling iteration limits
resource: agentmemory://observation/obs_mxosyzcm_6a5c1c176858
tags: ["tool-calling iterations", "configuration precedence", "max_turns", "CLI argument precedence", "discovery"]
timestamp: 2026-12-15T14:34:36.790773+00:00
source: agentmemory
session_id: local-0a51e9fb6842eefe47b3205b1c3e33d2f2d291e0b0147cb8d82a5873906e4bd8
importance: 5
confidence: 1
---
# Summary

The agent performed a grep search across the hermes_cli package and inspected the local config.yaml to understand how the agent's turn limits are governed. This reveals the logic for determining how many tool iterations are allowed before a turn concludes.

## Facts
- The term "max_turns" is used across several files in hermes_cli to control maximum tool-calling iterations per conversation turn.
- Implementation found in _parser.py, cli_agent_setup_mixin.py, cli_commands_mixin.py, and cli_init_mixin.py.
- The precedence for max_turns is: CLI argument > config file > env var > default.
- The current ~/.hermes/config.yaml has agent.max_turns set to '100'.

## Concepts
- tool-calling iterations
- configuration precedence
- max_turns
- CLI argument precedence

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/hermes-agent/hermes_cli/_parser.py`
- `~/.hermes/hermes-agent/hermes_cli/cli_agent_setup_mixin.py`
- `~/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py`
- `~/.hermes/hermes-agent/hermes_cli/cli_init_mixin.py`

_Importance: 5 · Confidence: 1_
