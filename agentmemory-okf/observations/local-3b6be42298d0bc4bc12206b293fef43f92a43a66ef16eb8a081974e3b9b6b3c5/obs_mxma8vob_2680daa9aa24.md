---
type: Search
title: Search for load_platform_config_strict and discord platform references
description: Exploring hermes-agent gateway and CLI code for platform config and discord usage
resource: agentmemory://observation/obs_mxma8vob_2680daa9aa24
tags: ["platform configuration", "discord adapter", "gateway reconcile", "search"]
timestamp: 2026-12-13T20:14:53.531836+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

A grep search located the definition of load_platform_config_strict in gateway/run_platform_reconcile.py and enumerated all discord platform string references across gateway, hermes_cli, and relay modules. This maps the touchpoints for any platform-config or discord-related changes.

## Facts
- load_platform_config_strict is defined in gateway/run_platform_reconcile.py at line 241
- Discord platform string referenced in gateway/channel_directory.py (lines 96, 145, 234, 487)
- Discord referenced in gateway/run.py line 468, gateway/config.py line 252, gateway/session.py lines 280-281, gateway/run_voice.py line 275, gateway/webhook_targets.py line 7
- Discord referenced in gateway/relay subsystem: link.py, adapter_discord_interaction.py, adapter.py, __init__.py, ws_transport.py
- Discord referenced in hermes_cli/console_engine.py line 622 and hermes_cli/platform_actions.py lines 81-82
- gateway/platforms/api_server.py line 1979 lists discord among allowed platforms

## Concepts
- platform configuration
- discord adapter
- gateway reconcile

## Files
- `gateway/run_platform_reconcile.py`
- `gateway/channel_directory.py`
- `gateway/run.py`
- `gateway/config.py`
- `gateway/session.py`
- `gateway/run_voice.py`
- `gateway/webhook_targets.py`
- `gateway/platforms/api_server.py`
- `hermes_cli/console_engine.py`
- `hermes_cli/platform_actions.py`

_Importance: 3 · Confidence: 1_
