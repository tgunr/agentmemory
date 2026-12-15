---
type: discovery
title: System Configuration and Database Schema Discovery
description: Inspecting hermes config and SQLite state databases
resource: agentmemory://observation/obs_mxmva9jr_b1ef70a4f82f
tags: ["SQLite schema", "configuration management", "turboquant", "state management", "discovery"]
timestamp: 2026-12-14T06:03:50.103162+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The agent executed shell commands to inspect the core Hermes configuration and the schema of the local SQLite state databases. This provides visibility into how turboquant models are managed and how session/message data is structured in the cc and ai profiles.

## Facts
- Root config at $HOME/.hermes/config.yaml contains turboquant entries and platform settings (telegram enabled, discord disabled).
- Turboquant commands use tq_switch.sh with various model parameters (8, 14, 27).
- Profiles/cc/state.db contains tables such as sessions, messages, and hosted_rooms.
- Profiles/ai/state.db contains a subset of cc tables including async_delegations and gateway_routing.

## Concepts
- SQLite schema
- configuration management
- turboquant
- state management

## Files
- `$HOME/.hermes/config.yaml`
- `$HOME/.hermes/profiles/cc/state.db`
- `$HOME/.hermes/profiles/ai/state.db`

_Importance: 5 · Confidence: 1_
