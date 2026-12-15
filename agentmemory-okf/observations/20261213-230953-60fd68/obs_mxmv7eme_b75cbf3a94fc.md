---
type: CommandRun
title: Inspect Hermes configuration and bot_relay directories
description: Diagnostic command to verify platform settings and directory structures
resource: agentmemory://observation/obs_mxmv7eme_b75cbf3a94fc
tags: ["system configuration", "bot_relay", "YAML configuration", "commandrun"]
timestamp: 2026-12-14T06:01:36.710169+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

The user executed a diagnostic script to inspect the Hermes system configuration and file structure. The output confirms that Telegram is enabled in the root config and identifies the specific subdirectories used by the bot_relay mechanism.

## Facts
- Root platforms config: telegram is enabled, discord is disabled
- gateway.platforms is None in config.yaml
- bot_relay directories exist at ~/.hermes/bot_relay and ~/.hermes/profiles/worker/bot_relay
- bot_relay contains subdirectories: claimed, outbox, replies, and roster.json

## Concepts
- system configuration
- bot_relay
- YAML configuration

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/bot_relay`
- `/Users/davec/.hermes/profiles/worker/bot_relay`

_Importance: 4 · Confidence: 1_
