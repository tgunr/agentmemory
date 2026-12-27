---
type: CommandRun
title: Hermes gateway plugin import failures detected in logs
description: Terminal command checked agent logs and gateway status on macOS
resource: agentmemory://observation/obs_mxm9rlio_7259bbe5901a
tags: ["Hermes gateway plugin loading failure", "Python import error", "macOS Hermes app", "commandrun"]
timestamp: 2026-12-13T20:01:27.216404+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A terminal command inspected Hermes agent logs and gateway status. It revealed two plugin loading failures (telegram-platform and email-platform) caused by missing symbol imports in shared platform modules, while the Hermes app and gateway remain running on macOS. This indicates a dependency or version mismatch in the plugin system.

## Facts
- Command found 2 occurrences of "Failed to load user provider plugin google" in ~/.hermes/logs/agent.log
- Line 1704: Failed to load plugin 'telegram-platform' due to missing import 'mark_live_gate_baseline' from 'gateway.platforms._shared'
- Line 1706: Failed to load plugin 'email-platform' due to missing import 'hash_for_log' from 'gateway.platforms.helpers'
- Hermes app process running: PID 24443 at /Applications/Hermes.app/Contents/MacOS/Hermes
- Gateway status: running (PID 27429), manually not as a system service

## Concepts
- Hermes gateway plugin loading failure
- Python import error
- macOS Hermes app

## Files
- `~/.hermes/logs/agent.log`
- `/Users/davec/.hermes/hermes-agent/gateway/platforms/_shared.py`
- `/Users/davec/.hermes/hermes-agent/gateway/platforms/helpers.py`

_Importance: 5 · Confidence: 1_
