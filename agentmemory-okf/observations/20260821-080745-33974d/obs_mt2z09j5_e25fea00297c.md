---
type: Search
title: Search for custom command dispatch/quick_commands in hermes_cli
description: Investigating whether hermes-agent has a quick_commands registry or dispatch mechanism
resource: agentmemory://observation/obs_mt2z09j5_e25fea00297c
tags: ["quick_commands", "command dispatch", "hermes_cli", "search"]
timestamp: 2026-08-21T13:13:49.116915+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

Searched the hermes_cli package for any custom command dispatch or quick_commands registry. Results show only tangential matches (route_identity, plugin entrypoint classification, provider auth routing) — no command-dispatch registry. The config.yaml quick_commands lookup output was truncated and its results are unavailable.

## Facts
- grep for "classify|route|optimize" in ~/.hermes/hermes-agent/hermes_cli/ returned mostly unrelated matches: route_identity.py (URL normalization), plugins.py (entrypoint classification), auth.py (provider routing)
- No dedicated quick_commands dispatch/registry mechanism found in hermes_cli directory
- Command also queried config.yaml for 'quick_commands' section but output was truncated before results

## Concepts
- quick_commands
- command dispatch
- hermes_cli

## Files
- `~/.hermes/hermes-agent/hermes_cli/route_identity.py`
- `~/.hermes/hermes-agent/hermes_cli/plugins.py`
- `~/.hermes/hermes-agent/hermes_cli/auth.py`

_Importance: 4 · Confidence: 1_
